# Resolve

Packages: `internal/domain/resolve`, `internal/domain/roll`

## Purpose

The resolve package translates intents into domain events. It is the pipeline's execution engine: it consults hooks, rolls dice, validates preconditions, and returns the `[]events.Event` slice that the game server applies to state. It never mutates state directly.

The roll package provides d20 resolution primitives and initiative sorting, shared across resolvers.

---

## Resolve Context (`resolve.go`)

### RNG Interface

```go
type RNG interface {
    Roll(sides int) int
}
```

The resolver receives a concrete `internal/rand.RNG` from the game layer.

### Combatant Interface

```go
type Combatant interface {
    types.Combatant
    rules.Equipper
    Equipment() types.ActorEquipment
    Inventory() types.Inventory
    BeforeAttackHooks() []hooks.BeforeAttack
    OnHitHooks() []hooks.OnHit
    BeforeDamageHooks() []hooks.BeforeDamage
    ModifyAttackingDamageHooks() []hooks.ModifyAttackingDamage
    ModifyIncomingDamageHooks() []hooks.ModifyIncomingDamage
    AfterDamageHooks() []hooks.AfterDamage
}
```

Extends `types.Combatant` with hook accessors and item queries. Hook methods are listed directly (not via a manager interface) so the resolve package does not depend on `feature` or `effect` packages. `rules.Equipper` provides `EquippedArmor()` and `EquippedWeapon()`.

### Activator Interface

```go
type Activator interface {
    types.Progressor
    ActivatablesHooks() []hooks.Activatable
}
```

Used by `ResolveActivateIntent` to look up activatable features on the acting actor.

### Hoarder Interface

```go
type Hoarder interface {
    types.ActorIdentity
    Equipment() types.ActorEquipment
    Inventory() types.Inventory
}
```

Used by `ResolveEquipIntent` for item/inventory queries without needing full combat capability.

### Reactor Interface

```go
type Reactor interface {
    types.ActorIdentity
    ReactionHooks() []hooks.Reaction
    HasEffect(e types.EffectType) bool
    TurnBudget() types.TurnBudget
}
```

Used by `ResolveReactIntent` to dispatch reaction hooks.

### Ctx

```go
type Ctx struct {
    RNG             RNG
    Sink            trace.Sink
    CombatantLookup func(id types.ActorID) (Combatant, bool)
    ActivatorLookup func(id types.ActorID) (Activator, bool)
    HoarderLookup   func(id types.ActorID) (Hoarder, bool)
    ActorPosLookup  func(id types.ActorID) (types.Pos, bool)
    ReactorLookup   func(id types.ActorID) (Reactor, bool)
}
```

- `CombatantLookup` — retrieves a full `Combatant` by ID (for attack/damage resolution).
- `ActivatorLookup` — retrieves an `Activator` by ID (for feature activation).
- `HoarderLookup` — retrieves a `Hoarder` by ID (for equip/inventory queries).
- `ActorPosLookup` — retrieves spatial position (backed by `world.World`).
- `ReactorLookup` — retrieves a `Reactor` by ID (for reaction resolution).
- `Sink` — for debug logging via `trace.Event`; never affects correctness.

---

## ResolveAttackIntent (`attack.go`)

Full pipeline for a melee or ranged weapon attack:

1. Actor lookup — resolve attacker and defender via `CombatantLookup`.
2. `BeforeAttack` hooks — dispatch to attacker's `BeforeAttackHooks()`; each hook may modify `AttackCtx` (e.g., set `Advantage`).
3. d20 roll — `roll.ExecuteD20(ctx)` with a `roll.Context` built from the intent.
4. AC comparison — compare roll to defender's AC via `rules.AC(defender)`.
5. `OnHit` hooks — if hit, dispatch to attacker's `OnHitHooks()`.
6. Damage phase — roll weapon damage dice if hit; dispatch `BeforeDamageHooks()`, `ModifyAttackingDamageHooks()`.
7. `ModifyIncomingDamageHooks()` — dispatch to defender.
8. Event construction — builds and returns:
   - `events.Attack{AttackerID, DefenderID}` — emitted regardless of hit/miss
   - `events.TurnBudgetSpent{Cost: CostAction}` (defaults to `CostAction` if intent `Cost` is zero)
   - `events.TurnBudgetSpent{Cost: CostAttack}`
   - `events.DealDamage{...}` (only if hit)

**Weapon damage dice:** The resolver calls `attacker.EquippedWeapon()` to find the equipped weapon and reads its damage dice. If no weapon is equipped, it falls back to an unarmed strike (1+STR modifier).

**Default cost:** If `IntentAttack.Cost` is zero (the `ActionCost` zero-value sentinel), the resolver defaults to `CostAction`. This allows the AI to send simple attack intents without specifying the cost.

---

## ResolveActivateIntent (`activate.go`)

Pipeline for activating a feature (e.g., Rage):

1. Actor lookup via `ActivatorLookup`.
2. Find `Activatable` by `FeatureInstanceID` in actor's `ActivatablesHooks()` cache.
3. Call `CanActivate(ctx)` — if error is non-nil, return error (no events).
4. Call `Activate(ctx)` — pure; returns `ActivationResult`.
5. Build events:
   - `events.TurnBudgetSpent{Cost: result.Cost}`
   - `events.ActivateFeature{TargetID, FeatureInstanceID}`
   - For each `effectType` in `result.ApplyEffects`: `events.ApplyEffect{TargetID, effectType, ...}`

The `Activate` call is the only read from the feature. All state changes happen through the returned events applied by reducers.

---

## ResolveMoveIntent (`move.go`)

1. Look up actor position via `ActorPosLookup`.
2. Validate adjacency: target position must be in `types.Adjacent8(currentPos)`.
3. Build events:
   - `events.TurnBudgetSpent{Cost: CostMovement, Distance: 1}`
   - `events.Move{TargetActorID, FromPos: currentPos, TargetPos: targetPos}`

Diagonal movement costs 1 tile (simplified — Chebyshev distance). More complex movement costs (difficult terrain, etc.) are not yet implemented.

---

## ResolveEquipIntent (`item.go`)

1. Look up actor via `HoarderLookup`.
2. Validate that `ItemInstanceID` is in actor's inventory.
3. Check if the item's equipment slot is occupied — if so, emit `UnequipItem` first.
4. Emit `EquipItem{TargetID, ItemID}`.

---

## ResolveReactIntent (`reaction.go`)

Dispatches reaction hooks for the reacting actor and produces the resulting events.

1. Look up `reactor` and `attacker` via `ReactorLookup`.
2. Look up both positions via `ActorPosLookup`.
3. Build `hooks.ReactionCtx` (trigger, actor IDs) and `rules.ReactionCtx` (trigger, positions).
4. For each hook in `reactor.ReactionHooks()`:
   - Call `h.React(&hctx)` — returns `ReactionResult`.
   - If `res.Cancel`: skip this hook.
   - Call `rules.CanReact(attacker, reactor, rctx)` — if false: skip this hook.
   - If `res.Negate`: emit `events.Negate{SourceActorID, Reason}` + `events.TurnBudgetSpent{Cost: CostReaction}` and return immediately.
   - For each `IntentAttack` in `res.AttackIntent`: resolve via `ResolveAttackIntent` with `Cost = CostReaction`.

Events returned:
- **Negate path**: `events.Negate` + `events.TurnBudgetSpent{CostReaction}`
- **Counter-attack path**: all events from `ResolveAttackIntent` (with reaction cost)
- **No reaction**: empty slice (reactor declined or no hooks fired)

**Note:** `ResolveReactIntent` is called by `game.Route` when the player or AI sends an `IntentReact`. The upstream collection of *which* actors are eligible to react (iterating all actors, filtering by `ReactionHooks()` and trigger) is handled by `Server.collectReactions` — that code runs before routing and builds the `IntentReact` values that eventually reach this resolver.

---

## ResolveEndTurnIntent (`turn.go`)

The simplest resolver — emits the two events that close a turn:

```go
func ResolveEndTurnIntent(ctx Ctx, i intent.IntentEndTurn) ([]events.Event, error) {
    return []events.Event{
        events.TurnEnded{ActorID: i.TargetActorID},
        events.TickEffects{ActorID: i.TargetActorID},
    }, nil
}
```

- `events.TurnEnded` — signals the server turn loop to call `AdvanceTurn()`.
- `events.TickEffects` — triggers `reduceTickEffects` in the state reducer, which calls `effect.Manager.Tick()` and handles effect expiry inline.

The `ctx` parameter is unused — no lookups or dice rolls are needed.

---

## roll Package (`roll/roll.go`)

### ExecuteD20

```go
func ExecuteD20(ctx *Context) *Result
```

Performs a complete d20 roll including advantage/disadvantage and forced-reroll handling. Takes a `*Context` (built by callers via `NewContext`/`NewContextWithDecider`) and returns `*Result`.

### Context

```go
type Context struct {
    Actor        Roller
    Type         Type
    Tags         types.Tags
    Rng          Rng
    Decider      Decider
    DC           int
    StatModifier int
    FlatBonus    int
    Advantage    bool
    Disadvantage bool
    RawRoll      int
    Rerolled     bool
    BonusDice    []int
    ForceReroll  bool
    Cancel       bool
    CancelReason string
}

func NewContext(a Roller, rollType Type, rng Rng) *Context
func NewContextWithDecider(a Roller, rollType Type, rng Rng, decider Decider) *Context
```

Hooks may call `ctx.SetAdvantage()`, `ctx.SetDisadvantage()`, `ctx.AddFlatBonus(n)`, or `ctx.SetForceReroll()` before `ExecuteD20` is called.

### Roller / InitiativeRoller

```go
type Roller interface {
    types.ActorIdentity  // ID()
}

type InitiativeRoller interface {
    types.ActorIdentity  // ID()
    Stats() types.Stats
}
```

### Initiative

```go
func Initiative(a InitiativeRoller, rng Rng) int
func SortedInititiave(as []InitiativeRoller, rng Rng) []types.ActorID
```

`SortedInititiave` (note the typo in the name) is used by `game.StartCombat` to establish turn order. It rolls `Initiative` for each actor and returns IDs sorted descending.

### Decider / AutoDecider

```go
type Decider interface {
    ShouldReroll(reason string) bool
}

type AutoDecider struct{}  // always returns true
```

The Decider pattern allows the game server to present optional rerolls (e.g., Luck) to the player or handle them automatically. Currently `AutoDecider` is used everywhere.

### Roll Type and Result

```go
type Type int  // TypeAbilityCheck, TypeAttack, TypeSavingThrow, TypeSkillCheck, TypeInitiative

type Result struct {
    Actor        Roller
    Type         Type
    Tags         types.Tags
    RawRoll      int
    Rerolled     bool
    Natural1     bool
    Natural20    bool
    StatModifier int
    BonusDice    int   // sum of bonus dice
    FlatBonus    int
    Advantage    bool
    Disadvantage bool
    Total        int
    DC           int
    Success      bool
}
```

---

## Authoritative Pipeline Stages

The README documents a 12-step attack pipeline. The current implementation covers approximately steps 1–8. The missing steps are:

| Step | Description | Status |
|------|-------------|--------|
| 1 | BeforeAttack hooks | Done |
| 2 | BeforeRoll hooks | Missing — caches exist, not wired |
| 3 | d20 roll | Done |
| 4 | ModifyRoll hooks | Missing |
| 5 | AfterRoll hooks | Missing |
| 6 | AC comparison | Done |
| 7 | OnHit hooks | Done |
| 8 | Damage resolution | Done (basic) |
| 9 | Emit events | Done |
| 10 | Reaction broadcast | Done — handled by `game.Server.processEvents` / `collectReactions` |
| 11 | Spell effects | Missing — resolve_spell.go not started |
| 12 | AfterDamage hooks | Missing |

---

## What Is Missing

- **`resolve_spell.go`** — not started; no spell casting resolution.
- **BeforeRoll / ModifyRoll / AfterRoll** — hook caches exist in the feature manager but are not dispatched in `ResolveAttackIntent`.
- **`AfterDamage` hooks** — not dispatched.
- **Saving throw resolver** — needed for spell effects and concentration checks.
- **Area-of-effect targeting** — no multi-target resolution.

---

## Next Steps

- Wire `BeforeRoll`/`ModifyRoll`/`AfterRoll` into `ResolveAttackIntent` between steps 2–5.
- Implement `resolve_spell.go` starting with attack-roll spells (Fire Bolt) and save spells (Burning Hands).
- Wire `AfterDamage` hooks into `ResolveAttackIntent`.
