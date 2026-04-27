# Issue 27: Spell Resolver — Attack-Roll Spells (IntentCast)

## Prerequisites

**Blocked by:** #66 — ClassProgress refactor (move ClassProgress to
`types/`, add `KnownSpells []types.SpellKey` to ClassProgress, add flat
`PreparedSpells []types.SpellKey` to Actor, remove standalone `knownSpells`
from Actor, add `Actor.SpellClass(key) (ClassKey, bool)`).

This plan assumes that refactor is done. The Caster interface below depends
on `types.ClassProgress` and `Actor.SpellClass`.

---

## Context

No spell casting resolver exists. This implements the attack-roll path only:
spells where `SpellSpec.AttackRoll == true`. The spell system infrastructure
(SpellSpec, SpellSlotState, SpellcastingProfile, classspec) already exists;
this wires it into the intent pipeline.

Key design decisions settled in planning:
- IntentCast carries SlotLevel (0 = cantrip), TargetIDs, Pos (no ClassKey)
- Spellcasting ability derived from `caster.SpellClass(spellKey)` → ClassKey
  → `classspec.Lookup(classKey).SpellcastingProfile.Ability`
- New `Caster` interface + `CasterLookup` in resolve.Ctx (follows
  HoarderLookup/ReactorLookup pattern)
- Spell damage dice rolled directly in resolver, BaseDamage set before
  BeforeDamage hooks run (so features like Hex can still add bonus dice)
- One attack roll per TargetID in the loop
- Cantrip scaling via `spec.Scaling.ByCasterLevel` and
  `spec.Scaling.DicePerCasterLevel[totalLevel]` (type is `dice.Dice`, roll directly)
- `Attack{}` is emitted because `spec.AttackRoll == true`, not for all targeted spells;
  future save-based/utility resolvers must not emit it

---

## Files to Create

| File | Purpose |
|------|---------|
| `internal/domain/events/spells.go` | SpellCast, SpellSlotUsed events |
| `internal/domain/resolve/spell.go` | ResolveSpellIntent |
| `internal/domain/resolve/spell_test.go` | tests for spell resolver |
| `internal/domain/state/reduce_spell.go` | reduceSpellSlotUsed |

## Files to Modify

| File | Change |
|------|--------|
| `internal/domain/intent/intents.go` | add IntentCast |
| `internal/domain/resolve/resolve.go` | add Caster interface, CasterLookup to Ctx |
| `internal/domain/rules/rules.go` | add SpellAttackBonus |
| `internal/domain/state/reduce.go` | add SpellSlotUsed dispatch case |
| `internal/game/route.go` | add IntentCast case |
| `internal/game/game.go` | add CasterLookup to resolveCtx |
| `internal/testutil/actor.go` | add SpellClass, SpellSlotsRemaining methods + builders |

---

## Step-by-Step Implementation

### 1. `internal/domain/intent/intents.go` — IntentCast

```go
type IntentCast struct {
    CasterID  types.ActorID
    SpellKey  types.SpellKey
    SlotLevel int // 0 = cantrip
    TargetIDs []types.ActorID
    Pos       types.Pos
}

func (IntentCast) Name() string { return "IntentCast" }
```

### 2. `internal/domain/events/spells.go` — new events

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

### 3. `internal/domain/resolve/resolve.go` — Caster interface + CasterLookup

Add after the existing `Reactor` interface:

```go
type Caster interface {
    Combatant
    SpellClass(key types.SpellKey) (types.ClassKey, bool)
    SpellSlotsRemaining() [10]int
    TotalLevel() int // sum of all class levels, for cantrip scaling
}
```

Add to `Ctx`:
```go
CasterLookup func(id types.ActorID) (Caster, bool)
```

### 4. `internal/domain/rules/rules.go` — SpellAttackBonus

```go
func SpellAttackBonus(actor Stater, ability types.Stat) int {
    return actor.Stats().Modifier(ability) + actor.ProficiencyBonus()
}
```

`Stater` is the existing interface already used by `AttackBonus` and
`SavingThrowBonus`.

### 6. `internal/domain/state/reduce_spell.go` — reducer

```go
package state

import "github.com/dbd/ShellQuest/internal/domain/events"

func reduceSpellSlotUsed(s *State, e events.SpellSlotUsed) *State {
    actor, ok := s.actors[e.CasterID]
    if !ok {
        return s
    }
    if e.Level > 0 && e.Level < 10 {
        actor.spellSlotState.SlotsCurrent[e.Level]--
    }
    return s
}
```

### 7. `internal/domain/state/reduce.go` — dispatch case

Add to the switch in `Reduce()`:

```go
case events.SpellSlotUsed:
    return reduceSpellSlotUsed(s, v)
```

### 8. `internal/domain/resolve/spell.go` — resolver

Three phases:

**Phase 1: Validation**
- `ctx.CasterLookup(intent.CasterID)` — error if not found
- `rules.HasAction(caster)` — error if out of actions
- `caster.SpellClass(intent.SpellKey)` — error if spell not known (returns false)
- `spellregistry.Lookup(intent.SpellKey)` — get SpellSpec from registry
- `classspec.Lookup(classKey)` — get class spec for spellcasting ability
- If `intent.SlotLevel > 0`: error if `caster.SpellSlotsRemaining()[intent.SlotLevel] == 0`
- Check `spec.AttackRoll == true` (this resolver only handles the attack-roll path)

**Phase 2: Base events**
```go
evts := []events.Event{
    events.TurnBudgetSpent{ActorID: intent.CasterID, Cost: types.CostAction},
    events.SpellCast{CasterID: intent.CasterID, SpellKey: intent.SpellKey, SlotLevel: intent.SlotLevel},
}
if intent.SlotLevel > 0 {
    evts = append(evts, events.SpellSlotUsed{CasterID: intent.CasterID, Level: intent.SlotLevel})
}
```

**Phase 3: Per-target attack loop**

For each `targetID` in `intent.TargetIDs`:
1. `ctx.CombatantLookup(targetID)` — skip on not found, log to sink
2. Emit `Targeted{SourceActorID: intent.CasterID, TargetActorID: targetID}`
3. Create `hooks.AttackCtx` via `hooks.NewAttackCtx(caster, defender, ctx.RNG)`
4. `executeBeforeAttack` — skip target if cancelled
5. Resolve defender AC (same ArmorClassCtx pattern as attack resolver)
6. Create `rollCtx` via `newRollContext(types.RollTypeAttack, ...)`
7. `rollCtx.StatModifier = rules.SpellAttackBonus(caster, classSpec.SpellcastingProfile.Ability)`
8. `rollCtx.FlatBonus = actx.HitBonus`
9. `rollCtx.RollD20()`
10. Transfer roll results to `actx`
11. Emit `Attack{AttackerID: intent.CasterID, DefenderID: targetID}` (hit or miss —
    only because `spec.AttackRoll == true`; not appropriate for save-based spells)

If `actx.Hit`:
- Roll spell base damage:
  - Cantrip scaling: if `spec.Scaling.ByCasterLevel`, use `caster.TotalLevel()`
    to index `spec.Scaling.DicePerCasterLevel[totalLevel]` (`dice.Dice`, rolled
    directly) and add to base; roll `spec.DamageDice` for base
  - Non-cantrip: roll `spec.DamageDice` for base
- Set `dctx.BaseDamage` from rolled value; `dctx.DamageType = spec.DamageType`
- `executeBeforeDamage(ctx, dctx, caster)` — features like Hex add bonus dice
- `executeModifyDamage(ctx, dctx, caster, defender)`
- `executeAfterDamage(ctx, dctx, caster)`
- Emit `DealDamage{AttackerID: intent.CasterID, DefenderID: targetID, Amount: dctx.ActualDamage, DamageType: finalType}`
- Concentration check on defender (same pattern as attack.go lines 168-185)

### 9. `internal/game/route.go` — dispatch

```go
case intent.IntentCast:
    evts, err = resolve.ResolveSpellIntent(g.resolveCtx(), v)
```

### 10. `internal/game/game.go` — CasterLookup in resolveCtx

Add alongside `CombatantLookup`:

```go
CasterLookup: func(id types.ActorID) (resolve.Caster, bool) {
    a, ok := g.state.Actor(id)
    return a, ok
},
```

`state.Actor` implements Caster once the ClassProgress prereq lands (it will
have `SpellClass`, `SpellSlotsRemaining`, `TotalLevel`, and all Combatant
methods).

### 11. `internal/testutil/actor.go` — extend for Caster interface

Add fields and implement the three methods added by the prereq:

```go
SpellSlots   [10]int
SpellClasses map[types.SpellKey]types.ClassKey
```

Add methods:
```go
func (a *Actor) SpellSlotsRemaining() [10]int { return a.SpellSlots }
func (a *Actor) SpellClass(key types.SpellKey) (types.ClassKey, bool) {
    c, ok := a.SpellClasses[key]
    return c, ok
}
func (a *Actor) TotalLevel() int {
    total := 0
    for _, l := range a.Classes {
        total += l
    }
    return total
}
```

Add builders:
```go
func (a *Actor) WithSpellSlots(slots [10]int) *Actor
func (a *Actor) WithSpellClass(key types.SpellKey, class types.ClassKey) *Actor
```

---

## Test Plan

Tests in `internal/domain/resolve/spell_test.go`:

1. **Hit** — attack-roll spell, roll 20, one target, hit: emits
   TurnBudgetSpent + SpellCast + Targeted + Attack + DealDamage
2. **Miss** — roll 1, one target: emits TurnBudgetSpent + SpellCast +
   Targeted + Attack; no DealDamage
3. **SlotConsumed** — leveled spell (SlotLevel > 0): emits SpellSlotUsed;
   cantrip (SlotLevel 0): no SpellSlotUsed
4. **NoSlotAvailable** — SpellSlotsRemaining[level] == 0: returns error
5. **SpellNotKnown** — SpellKey absent from KnownSpells: returns error
6. **OutOfActions** — no action budget: returns error
7. **MultiTarget** — two TargetIDs, roll 20: two Targeted + two Attack + two
   DealDamage events, one TurnBudgetSpent
8. **CantripScaling** — ByCasterLevel=true, level 5 actor: verifies extra
   dice rolled

Run with `make test`.
