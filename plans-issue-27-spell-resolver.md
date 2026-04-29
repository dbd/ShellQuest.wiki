# Issue 27: Spell Resolver — Attack-Roll & Direct-Damage Spells (IntentCast)

## Context

No spell casting resolver exists. This issue establishes the full resolver structure
and implements two of the five spell handler paths. The other three are stubbed so
the dispatch shape is locked in and new handlers slot in without touching existing code.

**Implemented in this issue:**
- `AttackRoll` — roll D20 to hit, damage on hit (fire bolt)
- `DirectDamage` — auto-hit all targets, no roll (magic missile)

**Stubbed (return nil, implemented in later issues):**
- `Area` — `spec.TargetingSpec.TargetMode == targeting.Area`: collect targets from `Pos`, saving throw damage
- `Effect` — `spec.Effect != ""`: apply effect, optional save gate
- `Healing` — `spec.Healing == true`: restore HP, supports bonus-granting features

Issue #30 (fire bolt + magic missile) exercises the two implemented paths.

Resolver structure (all handlers receive the save result):
```
for each targetID in intent.TargetIDs:
    if spec.SavingThrow != nil → roll save, emit SavingThrow event
    if spec.AttackRoll         → handleAttackRoll(...)   // implemented
    if spec.DirectDamage       → handleDirectDamage(...) // implemented
    if spec.Effect != ""       → handleEffectSpell(...)  // stub
    if spec.Healing            → handleHealing(...)      // stub

// AoE has no TargetIDs — targets collected from Pos after the loop
if intent.Pos != zero && TargetMode == Area → handleAoE(...) // stub
```

A spell can set multiple flags and hit multiple handlers per target. Save is rolled
once per target and threaded through all handlers.

Key design decisions settled in planning:
- `IntentCast` carries `ClassKey` (caller selects which class the spell is cast from; UI shows duplicate spells per class so the player sees the distinction)
- `TargetIDs []types.ActorID` (not a single DefenderID); `Pos types.Pos` for AoE
- Spellcasting ability read from `classspec.Lookup(intent.ClassKey).SpellcastingProfile.Ability`
- Spell knowledge validated via `caster.SpellClass(spellKey)` returning `[]ClassKey`, checking `intent.ClassKey` is in the list
- New `Caster` interface + `CasterLookup` in `resolve.Ctx` (follows Hoarder/Reactor pattern)
- Base spell damage rolled directly in resolver (`spec.DamageDice` + level scaling + cantrip caster-level scaling), then all normal damage hooks run
- Cantrip caster-level scaling: `spec.Scaling.DicePerCasterLevel[totalLevel]` (`dice.Die`), rolled if non-zero
- Spell-level scaling for levelled spells: roll all `dice.Die` in `spec.Scaling.DicePerSpellLevel[slotLevel]` (`dice.Dice`)
- `Attack{}` emitted only because `spec.AttackRoll == true`; other handlers do not emit it
- `SavingThrow` changed to `*types.SavingThrow` on `SpellSpec` to allow nil check; `Healing bool` added
- `SlotsMax` and `EffectiveCasterLevel` removed from `SpellSlotState` — computed at query time via `rules.MaxSpellSlots`
- `var GlobalRegistry *registry.Registry` + `init()` added to registry package as step 0

---

## Files to Create

| File | Purpose |
|------|---------|
| `internal/domain/events/spells.go` | SpellCast, SpellSlotUsed events |
| `internal/domain/resolve/spell.go` | ResolveCastIntent |
| `internal/domain/resolve/spell_test.go` | tests for spell resolver |
| `internal/domain/state/reduce_spell.go` | reduceSpellSlotUsed |

## Files to Modify

| File | Change |
|------|--------|
| `internal/domain/types/spells.go` | remove SlotsMax, EffectiveCasterLevel from SpellSlotState |
| `internal/domain/specs/spell/spec.go` | change SavingThrow to `*types.SavingThrow`; add `Healing bool` |
| `internal/domain/registry/registry.go` | add GlobalRegistry var + init |
| `internal/domain/intent/intents.go` | add IntentCast |
| `internal/domain/resolve/resolve.go` | add Caster interface, CasterLookup to Ctx |
| `internal/domain/rules/rules.go` | add SpellAttackBonus |
| `internal/domain/state/actor.go` | add TotalLevel() method |
| `internal/domain/state/reduce.go` | add SpellSlotUsed dispatch case |
| `internal/game/route.go` | add IntentCast case |
| `internal/game/game.go` | add CasterLookup to resolveCtx |
| `internal/testutil/actor.go` | add SpellClass, SpellSlotsRemaining, TotalLevel methods + builders |

---

## Step-by-Step Implementation

### Step 0a: `internal/domain/specs/spell/spec.go` — SavingThrow pointer + Healing flag ✓

Change:
```go
SavingThrow types.SavingThrow
```
to:
```go
SavingThrow *types.SavingThrow
Healing     bool
```

Nil `SavingThrow` means no save required. Any existing spec literals that set
`SavingThrow` will need to use `&types.SavingThrow{...}`.

### Step 0c: `internal/domain/types/spells.go` — trim SpellSlotState ✓

Remove `EffectiveCasterLevel` and `SlotsMax`; keep only `SlotsCurrent`:

```go
type SpellSlotState struct {
    SlotsCurrent [10]int // slot level -> remaining slots
}
```

Max slots are always computed via `rules.MaxSpellSlots(actor)`. Verify no direct
reads of `SlotsMax` or `EffectiveCasterLevel` elsewhere (grep confirms they are
unused field accesses today — the struct is only set/loaded whole).

### Step 0d: `internal/domain/registry/registry.go` — GlobalRegistry ✓

Add below the existing `New()` function:

```go
var GlobalRegistry *Registry

func init() {
    GlobalRegistry = New()
    GlobalRegistry.Spells.RegisterAll()
    // classes and species RegisterAll() added when those registries exist
}
```

`SpellRegistry.RegisterAll()` already exists (currently empty); it will be
populated when spell specs are added in later issues.

### Step 1: `internal/domain/intent/intents.go` — IntentCast ✓

```go
type IntentCast struct {
    CasterID  types.ActorID
    TargetIDs []types.ActorID
    Pos       types.Pos
    SpellKey  types.SpellKey
    ClassKey  types.ClassKey
    SlotLevel int // 0 = cantrip
}

func (IntentCast) Name() string { return "IntentCast" }
```

### Step 2: `internal/domain/events/spells.go` — new events ✓

```go
package events

import "github.com/dbd/ShellQuest/internal/domain/types"

const TypeSpellCast = "TypeSpellCast"

type SpellCast struct {
    CasterID  types.ActorID
    SpellKey  types.SpellKey
    SlotLevel int
}

func (SpellCast) EventKind() string { return TypeSpellCast }

const TypeSpellSlotUsed = "TypeSpellSlotUsed"

type SpellSlotUsed struct {
    CasterID types.ActorID
    Level    int
}

func (SpellSlotUsed) EventKind() string { return TypeSpellSlotUsed }
```

### Step 3: `internal/domain/resolve/resolve.go` — Caster interface + CasterLookup ✓

Add after the existing `Reactor` interface:

```go
type Caster interface {
    Combatant
    SpellClass(key types.SpellKey) ([]types.ClassKey, bool)
    SpellSlotsRemaining() [10]int
    TotalLevel() int
}
```

Add to `Ctx`:

```go
CasterLookup func(id types.ActorID) (Caster, bool)
```

### Step 4: `internal/domain/rules/rules.go` — SpellAttackBonus ✓

```go
func SpellAttackBonus(actor Stater, ability types.Stat) int {
    return actor.Stats().Modifier(ability) + actor.ProficiencyBonus()
}
```

`Stater` is the existing interface already used by `AttackBonus` and `SavingThrowBonus`.

### Step 5: `internal/domain/state/actor.go` — TotalLevel ✓

```go
func (a *Actor) TotalLevel() int {
    total := 0
    for _, c := range a.classes {
        total += c.Level
    }
    return total
}
```

### Step 6: `internal/domain/state/reduce_spell.go` — reducer ✓

```go
package state

import "github.com/dbd/ShellQuest/internal/domain/events"

func reduceSpellSlotUsed(s *State, e events.SpellSlotUsed) []events.Event {
    a := actorFor(s, e.CasterID)
    if a == nil {
        return nil
    }
    if e.Level > 0 && e.Level < len(a.spellSlotState.SlotsCurrent) {
        a.spellSlotState.SlotsCurrent[e.Level]--
    }
    return nil
}
```

### Step 7: `internal/domain/state/reduce.go` — dispatch case ✓

Add to the switch in `Reduce()`:

```go
case events.SpellSlotUsed:
    return reduceSpellSlotUsed(s, ev)
```

### Step 8: `internal/domain/resolve/spell.go` — resolver ✓

**Phase 1: Validation** ✓
1. `ctx.CasterLookup(intent.CasterID)` — error if not found
2. `rules.HasAction(caster)` — error if out of actions
3. `caster.SpellClass(intent.SpellKey)` — error if spell not known via `intent.ClassKey`
4. `registry.GlobalRegistry.Spells.Get(intent.SpellKey)` — error if spec not found
5. `classspec.Lookup(intent.ClassKey)` — error if class unknown
6. Validate spec is non-empty: error if none of `AttackRoll`, `DirectDamage`, `SavingThrow != nil`, `Effect != ""`, `Healing` are set
7. If `intent.SlotLevel > 0`: error if `caster.SpellSlotsRemaining()[intent.SlotLevel] == 0`

**Phase 2: Base events** ✓

```go
evts := []events.Event{
    events.TurnBudgetSpent{ActorID: intent.CasterID, Cost: types.CostAction},
    events.SpellCast{CasterID: intent.CasterID, SpellKey: intent.SpellKey, SlotLevel: intent.SlotLevel},
}
if intent.SlotLevel > 0 {
    evts = append(evts, events.SpellSlotUsed{CasterID: intent.CasterID, Level: intent.SlotLevel})
}
```

**Phase 3: Damage roll helper (inline)**

Compute base spell damage (called per target on hit, or for direct-damage before the loop):

```go
// Roll spec.DamageDice
base := 0
for _, d := range spec.DamageDice {
    base += d.Roll(ctx.RNG)
}
// Cantrip caster-level scaling (spec.Scaling.ByCasterLevel)
if spec.Scaling.ByCasterLevel {
    if d := spec.Scaling.DicePerCasterLevel[caster.TotalLevel()]; d != 0 {
        base += d.Roll(ctx.RNG)
    }
}
// Spell-level scaling for upcasting (spec.Scaling.BySpellLevel)
if spec.Scaling.BySpellLevel && intent.SlotLevel > 0 {
    for _, d := range spec.Scaling.DicePerSpellLevel[intent.SlotLevel] {
        base += d.Roll(ctx.RNG)
    }
}
```

**Phase 4: Per-target loop**

For each `targetID` in `intent.TargetIDs`:
1. `ctx.CombatantLookup(targetID)` — log to sink and `continue` on not found
2. Append `events.Targeted{SourceActorID: intent.CasterID, TargetActorID: targetID}`
3. Roll save once if applicable:
```go
var saved bool
if spec.SavingThrow != nil {
    saved, evts = rollSpellSave(ctx, caster, defender, spec.SavingThrow, evts)
}
```
4. Dispatch to handlers — multiple may fire for the same target:
```go
if spec.AttackRoll {
    evts = append(evts, handleAttackRoll(ctx, caster, defender, intent, spec, classSpec, saved)...)
}
if spec.DirectDamage {
    evts = append(evts, handleDirectDamage(ctx, caster, defender, intent, spec, saved)...)
}
if spec.Effect != "" {
    // stub — implemented in later issue
}
if spec.Healing {
    // stub — implemented in later issue
}
```

After the per-target loop, handle AoE separately — AoE spells provide a `Pos` and
have no `TargetIDs`; the handler collects its own targets from the area:

```go
if intent.Pos != (types.Pos{}) && spec.TargetingSpec.TargetMode == targeting.Area {
    // stub — implemented in later issue
    // will: collect actors in area from intent.Pos, roll save per actor,
    // apply damage (HalfDamage on success) and/or effects
}
```

**`handleAttackRoll` internals:**
- `hooks.NewAttackCtx(caster, defender, ctx.RNG)` → `actx`
- `executeBeforeAttack` — return nil for this target if cancelled
- Resolve defender AC (`ArmorClassCtx` pattern from `attack.go`)
- `newRollContext(types.RollTypeAttack, ...)` → `rollCtx`
- `rollCtx.StatModifier = rules.SpellAttackBonus(caster, classSpec.SpellcastingProfile.Ability)`
- `rollCtx.FlatBonus = actx.HitBonus`; `rollCtx.DC = defenderAC`
- `rollCtx.RollD20()`; transfer results to `actx`
- Append `events.Attack{AttackerID: intent.CasterID, DefenderID: targetID}` (hit or miss)
- If `actx.Hit`: roll damage (Phase 3), run damage hooks, append `DealDamage`

**`handleDirectDamage` internals:**
- Roll damage (Phase 3)
- Run damage hooks
- Append `DealDamage`

**Damage hook sequence (both handlers):**
- Build `dctx`; set `dctx.BaseDamage` from Phase 3 roll; `dctx.DamageType = spec.DamageType`
- `executeOnHit` (attack handler only)
- `executeBeforeDamage` — features like Hex add bonus dice here
- `executeModifyDamage(ctx, dctx, caster, defender)`
- `executeAfterDamage(ctx, dctx, caster)`
- Concentration check on defender (same pattern as `attack.go`)
- Append `events.DealDamage{..., Amount: dctx.ActualDamage, DamageType: finalType}`

### Step 9: `internal/game/route.go` — dispatch ✓

```go
case intent.IntentCast:
    evts, err = resolve.ResolveCastIntent(g.resolveCtx(), v)
```

### Step 10: `internal/game/game.go` — CasterLookup in resolveCtx ✓

```go
CasterLookup: func(id types.ActorID) (resolve.Caster, bool) {
    a, ok := g.state.Actor(id)
    return a, ok
},
```

### Step 11: `internal/testutil/actor.go` — extend for Caster interface

Existing `SpellSlots [10]int` and `WithSpellSlots` are already present. Add:

```go
SpellClasses map[types.SpellKey][]types.ClassKey
```

Add methods:

```go
func (a *Actor) SpellClass(key types.SpellKey) ([]types.ClassKey, bool) {
    cs, ok := a.SpellClasses[key]
    return cs, ok
}
func (a *Actor) TotalLevel() int {
    total := 0
    for _, l := range a.Classes {
        total += l
    }
    return total
}
```

Add builder:

```go
func (a *Actor) WithSpellClass(key types.SpellKey, class types.ClassKey) *Actor {
    if a.SpellClasses == nil {
        a.SpellClasses = map[types.SpellKey][]types.ClassKey{}
    }
    a.SpellClasses[key] = append(a.SpellClasses[key], class)
    return a
}
```

---

## Test Plan

Tests in `internal/domain/resolve/spell_test.go`. Use `testutil.Actor` + `rand.NewFixed` for deterministic rolls.

1. **AttackHit** — attack-roll spell, roll 20, one target: emits TurnBudgetSpent + SpellCast + Targeted + Attack + DealDamage (in order)
2. **AttackMiss** — roll 1 (miss): emits TurnBudgetSpent + SpellCast + Targeted + Attack; no DealDamage
3. **SlotConsumed** — levelled spell (`SlotLevel > 0`): SpellSlotUsed in events; cantrip (`SlotLevel 0`): no SpellSlotUsed
4. **NoSlotAvailable** — `SpellSlotsRemaining[level] == 0`: returns error, no events
5. **SpellNotKnown** — SpellKey absent from actor's SpellClasses: returns error
6. **WrongClassKey** — SpellKey known via ClassA, intent sends ClassB: returns error
7. **OutOfActions** — no action budget: returns error
8. **MultiTarget** — two TargetIDs, roll 20 both: one TurnBudgetSpent + one SpellCast + two Targeted + two Attack + two DealDamage
9. **DirectDamage** — `spec.DirectDamage = true`: no Attack event, DealDamage emitted for each target
10. **CantripScaling** — `ByCasterLevel = true`, `DicePerCasterLevel[5] = dice.D10`, level 5 actor: additional die rolled and reflected in DealDamage amount
11. **SpellLevelScaling** — `BySpellLevel = true`, `DicePerSpellLevel[2] = dice.Dice{dice.D6}`, SlotLevel 2: extra die added to damage
12. **StubHandlers** — spell with only `Effect != ""` set: base events emitted, no additional events (stub returns nil), no error

Run with `make test`.
