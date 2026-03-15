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
    types.Combatant  // ID, Name, HP, MaxHP, Stats, ...
    Features()  feature.Manager
    Effects()   effect.Manager
    Inventory() []items.Item
    Equipment() map[slot]items.Item
}
```

This extends `types.Combatant` with the runtime managers needed for hook dispatch and item queries. The resolver accepts `Combatant`, not `*state.Actor` — this keeps the resolve package from depending on the state package directly.

### Ctx

```go
type Ctx struct {
    RNG            RNG
    Sink           trace.Sink
    ActorLookup    func(types.ActorID) (Combatant, bool)
    ActorPosLookup func(types.ActorID) (types.Pos, bool)
    HoarderLookup  func(types.ActorID) (Combatant, bool)
}
```

- `ActorLookup` — retrieves a full `Combatant` by ID.
- `ActorPosLookup` — retrieves spatial position (backed by `world.World`).
- `HoarderLookup` — retrieves an actor for inventory/equipment queries (same data, separate interface for intent clarity).
- `Sink` — for debug logging via `trace.Event`; never affects correctness.

---

## ResolveAttackIntent (`attack.go`)

Full pipeline for a melee or ranged weapon attack:

1. Actor lookup — resolve attacker and defender via `ActorLookup`.
2. `BeforeAttack` hooks — dispatch to attacker's `features.BeforeAttack()` cache; each hook may modify `AttackCtx` (e.g., set `Advantage`).
3. d20 roll — `roll.ExecuteD20(rng, advantage, disadvantage)`.
4. AC comparison — compare roll to defender's AC.
5. `OnHit` hooks — if hit, dispatch to attacker's `features.OnHit()` cache.
6. Damage phase — roll weapon damage dice if hit; dispatch `BeforeDamage`, `ModifyDamage`, `ModifyAttackingDamage` hooks.
7. `ModifyIncomingDamage` hooks — dispatch to defender's feature manager.
8. Event construction — builds and returns:
   - `events.Attack{..., Hit: bool, Damage: int}`
   - `events.TurnBudgetSpent{Cost: CostAction}` (defaults to `CostAction` if intent `Cost` is zero)
   - `events.TurnBudgetSpent{Cost: CostAttack}`
   - `events.DealDamage{...}` (only if hit)

**Weapon damage dice:** The resolver calls `attacker.EquippedWeapon()` to find the equipped weapon and reads its damage dice. If no weapon is equipped, it falls back to an unarmed strike (1+STR modifier).

**Default cost:** If `IntentAttack.Cost` is zero (the `ActionCost` zero-value sentinel), the resolver defaults to `CostAction`. This allows the AI to send simple attack intents without specifying the cost.

---

## ResolveActivateIntent (`activate.go`)

Pipeline for activating a feature (e.g., Rage):

1. Actor lookup via `ActorLookup`.
2. Find `Activatable` by `FeatureInstanceID` in actor's `features.Activatables()` cache.
3. Call `CanActivate(ctx)` — if false, return error (no events).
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
   - `events.Move{ActorID, From: currentPos, To: targetPos}`

Diagonal movement costs 1 tile (simplified — Chebyshev distance). More complex movement costs (difficult terrain, etc.) are not yet implemented.

---

## ResolveEquipIntent (`item.go`)

1. Look up actor via `HoarderLookup`.
2. Validate that `ItemInstanceID` is in actor's inventory.
3. Check if the item's equipment slot is occupied — if so, emit `UnequipItem` first.
4. Emit `EquipItem{TargetID, ItemID}`.

---

## roll Package (`roll/roll.go`)

### ExecuteD20

```go
func ExecuteD20(rng Rng, advantage, disadvantage bool) (roll int, natural20 bool, natural1 bool)
```

Rolls 1d20 or 2d20 (keep highest/lowest for advantage/disadvantage). Returns the final roll value and critical hit/fumble flags.

### Initiative

```go
type InitiativeRoller interface {
    RollInitiative(actorID types.ActorID) int
}

func Initiative(actors []types.ActorID, roller InitiativeRoller) map[types.ActorID]int
func SortedInitiative(actors []types.ActorID, roller InitiativeRoller) []types.ActorID
```

Used by `game.StartCombat` to establish turn order.

### Decider / AutoDecider

```go
type Decider interface {
    Decide(ctx Context) Result
}

type AutoDecider struct{}  // always applies the roll automatically
```

The Decider pattern allows the game server to present a roll result to the player for confirmation (e.g., inspiration reroll) or process it automatically. Currently `AutoDecider` is used everywhere.

### Roll Type and Result

```go
type Type int  // Attack, Damage, Save, Initiative, Skill, ...

type Result struct {
    Type    Type
    Natural int    // raw die result
    Total   int    // after modifiers
    // ...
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
| 10 | Reaction broadcast | Missing — resolve_reaction.go not started |
| 11 | Spell effects | Missing — resolve_spell.go not started |
| 12 | AfterDamage hooks | Missing |

---

## What Is Missing

- **`resolve_spell.go`** — not started; no spell casting resolution.
- **`resolve_reaction.go`** — not started; no reaction window processing.
- **BeforeRoll / ModifyRoll / AfterRoll** — hook caches exist in the feature manager but are not dispatched in `ResolveAttackIntent`.
- **`AfterDamage` hooks** — not dispatched.
- **Saving throw resolver** — needed for spell effects and concentration checks.
- **Area-of-effect targeting** — no multi-target resolution.

---

## Next Steps

- Wire `BeforeRoll`/`ModifyRoll`/`AfterRoll` into `ResolveAttackIntent` between steps 2–5.
- Implement `resolve_spell.go` starting with attack-roll spells (Fire Bolt) and save spells (Burning Hands).
- Implement the reaction pipeline: post-step-9 broadcast, collect reaction intents from controllers, process each through a bounded pipeline pass.
