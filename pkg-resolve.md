# Resolve

Packages: `internal/domain/resolve`, `internal/domain/roll`

## Purpose

The resolve package translates intents into domain events. It is the pipeline's execution engine: it consults hooks, rolls dice, validates preconditions, and returns the `[]events.Event` slice that the game server applies to state. It never mutates state directly.

The roll package provides d20 resolution primitives and initiative sorting, shared across resolvers.

---

## Resolve Context (`resolve.go`)

`Ctx` is the dependency bundle passed to every resolver function. It carries an injected `RNG` (satisfied by `internal/rand.RNG`), a `trace.Sink` for debug logging, and five lookup functions: `CombatantLookup`, `ActivatorLookup`, `HoarderLookup`, `ReactorLookup` (each returning a typed interface), and `ActorPosLookup` (backed by `world.World.PosOf`).

### Resolve Interfaces

The resolve package defines its own minimal actor interfaces to avoid depending on `*state.Actor` directly:

- **`Combatant`** — extends `types.Combatant` with hook accessors (`BeforeAttackHooks`, `OnHitHooks`, `BeforeDamageHooks`, `ModifyAttackingDamageHooks`, `ModifyIncomingDamageHooks`, `AfterDamageHooks`), equipment/inventory queries, and `rules.Equipper`. Used by attack and damage resolution.
- **`Activator`** — extends `types.Progressor` with `ActivatablesHooks()`. Used by feature activation.
- **`Hoarder`** — extends `types.ActorIdentity` with `Equipment()` and `Inventory()`. Used for equip/inventory queries.
- **`Reactor`** — extends `types.ActorIdentity` with `ReactionHooks()`, `HasEffect()`, and `TurnBudget()`. Used by reaction resolution.

All four are satisfied by `*state.Actor` and by `testutil.Actor`.

---

## ResolveAttackIntent (`attack.go`)

Full pipeline for a melee or ranged weapon attack:

1. Actor lookup — resolve attacker and defender via `CombatantLookup`.
2. `BeforeAttack` hooks — dispatch to attacker's hooks; each may set advantage, etc.
3. d20 roll — `roll.Context.RollD20()` with a context built from the intent.
4. AC comparison — compare roll to defender's AC via `rules.AC(defender)`.
5. `OnHit` hooks — if hit, dispatch to attacker's hooks.
6. Damage phase — roll weapon damage dice if hit; dispatch `BeforeDamageHooks`, `ModifyAttackingDamageHooks`.
7. `ModifyIncomingDamageHooks` — dispatch to defender.
8. Event construction — returns `events.Attack` (emitted regardless of hit/miss), `events.TurnBudgetSpent` (action + attack costs), and `events.DealDamage` (only if hit).

**Default cost:** If `IntentAttack.Cost` is zero (the `ActionCost` zero-value sentinel), the resolver defaults to `CostAction`. This allows simple attack intents without specifying cost.

---

## ResolveActivateIntent (`activate.go`)

Pipeline for activating a feature (e.g., Rage):

1. Actor lookup via `ActivatorLookup`.
2. Find `Activatable` by `FeatureInstanceID` in actor's `ActivatablesHooks()` cache.
3. Call `CanActivate(ctx)` — if error, return error with no events.
4. Call `Activate(ctx)` — pure; returns `ActivationResult`.
5. Build events: `TurnBudgetSpent`, `ActivateFeature`, and `ApplyEffect` for each effect in the result.

---

## ResolveMoveIntent (`move.go`)

Validates that the target position is in `types.Adjacent8(currentPos)`, then emits `TurnBudgetSpent{CostMovement}` and `Move{FromPos, TargetPos}`. Diagonal movement costs 1 tile (Chebyshev distance).

---

## ResolveEquipIntent (`item.go`)

Looks up the actor via `HoarderLookup`, validates the item is in inventory, unequips the current weapon or armor if one is already equipped, then emits `EquipItem`.

---

## ResolveReactIntent (`reaction.go`)

Dispatches reaction hooks for the reacting actor:

1. Look up reactor and attacker; look up both positions.
2. Build `hooks.ReactionCtx` and `rules.ReactionCtx` (trigger, positions).
3. For each reaction hook: call `React`, check `rules.CanReact`.
   - If `res.Negate`: emit `events.Negate` + `TurnBudgetSpent{CostReaction}` and return immediately.
   - For each `IntentAttack` in `res.AttackIntent`: call `ResolveAttackIntent` with `Cost = CostReaction`.

The upstream collection of eligible reactors (which actors can react to which trigger) is handled by `Server.collectReactions`, not by this resolver.

---

## ResolveEndTurnIntent (`turn.go`)

The simplest resolver — emits `events.TurnEnded` and `events.TickEffects`. No lookups or dice rolls needed. `TickEffects` drives `reduceTickEffects` which advances effect durations and removes expired effects.

---

## roll Package (`roll/roll.go`)

`roll.Context` carries all state for a single d20 roll: type, advantage/disadvantage flags, stat modifier, flat bonus, bonus dice, raw roll, total, and result fields. `RollD20()` is a method on `Context` that writes results back in-place — there is no separate result struct.

`NewContext(rollType, rng)` constructs a context. Mutation helpers (`SetAdvantage`, `SetDisadvantage`, `AddFlatBonus`, `Reroll`, `IsCancelled`) are called by hooks. `Context` does not carry an actor reference.

Reroll support goes through `hooks.RollCtx.ShouldReroll` (a callback injected by the resolver) rather than a `Decider` interface. There is no `AutoDecider`.

`SortedInititiave` (note the typo) rolls initiative for a list of actors and returns IDs sorted descending — used by `game.StartCombat`.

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
