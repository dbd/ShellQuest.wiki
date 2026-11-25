# Resolve

Packages: `internal/domain/resolve`, `internal/domain/roll`

## Purpose

The resolve package translates intents into domain events. It is the pipeline's execution engine: it consults hooks, rolls dice, validates preconditions, and returns the `[]events.Event` slice that the game server applies to state. It never mutates state directly.

The roll package provides d20 resolution primitives and initiative sorting, shared across resolvers.

---

## Resolve Context (`resolve.go`)

`Ctx` is the dependency bundle passed to every resolver function. It carries an injected `RNG` (satisfied by `internal/rand.RNG`), a `trace.Sink` for debug logging, a `*world.World` for spatial queries, and lookup functions: `CombatantLookup`, `ActivatorLookup`, `HoarderLookup`, `ReactorLookup`, `CasterLookup` (each returning a typed interface), and `ActorPosLookup`.

### Resolve Interfaces

The resolve package defines its own minimal actor interfaces to avoid depending on `*state.Actor` directly:

- **`Combatant`** — extends `types.Combatant` with `Hooks()`, equipment/inventory queries, and `rules.Equipper`. Used by attack and damage resolution.
- **`Activator`** — embeds `hooks.ActivationActor` and `hooks.TurnActor`, plus `Stats()`, `TurnBudget()`, `HasAnyEffect()` and `Hooks()`. Used by feature activation and by `CanActivate`.
- **`TurnEnder`** — `types.ActorIdentity`, `hooks.TurnActor`, `TurnBudget()` and `Hooks()`. Used by `ResolveEndTurnIntent`.
- **`Hoarder`** — extends `types.ActorIdentity` with `Equipment()` and `Inventory()`. Used for equip/inventory queries.
- **`Reactor`** — extends `types.ActorIdentity` with `Hooks()`, `HasEffect()`, and `TurnBudget()`. Used by reaction resolution.

`Hooks() []hooks.Feature` is the only hook accessor. Resolvers filter it with `hooks.Of[hooks.X]`, fetching once per actor per flow and passing the slice to helpers (see [Hooks](pkg-hooks.md#discovery-ofgo)).
- **`Caster`** — extends `types.Progressor` with spellcasting queries (`SpellClass`, `PreparedSpells`, `SpellSlotsRemaining`). Used by spell resolution.

All are satisfied by `*state.Actor`. Resolver tests use real actors (see Testing below).

---

## Route (`route.go`)

`Route(ctx, intent)` maps an intent to its resolver and returns that resolver's events.
Unknown intent types return `ErrUnknownIntent`. **Rule:** `Route` is a stateless mapping. It
never applies events, never collects reactions and never decides what runs next; that
scheduling belongs to `game` (`game.Route` calls it with `g.resolveCtx()`). Phase 5's
continuation routing follows the same rule.

---

## Testing

Resolver tests build real `*state.Actor`s with `dummies.Actor()` and a `resolve.Ctx` whose
lookups read a real `*state.State`. The helpers are in `helpers_test.go` and are described in
[Testutil](pkg-testutil.md#resolver-test-helpers-internaldomainresolvehelpers_testgo):

- Assertions are event-shaped: the events are the resolver's contract.
- Behavioral cases (resources spent, damage applied, slots used, effects applied) also run
  through `route`, which applies the events and their follow-ups, and then check the state.
- Error and cancel paths inject `testutil` stub hooks through `dummies.Actor().Feature`.
  Hook-error tests require the stub's own error with `wantHookErr`.

---

## ResolveAttackIntent (`attack.go`)

Full pipeline for a melee or ranged weapon attack:

1. Actor lookup — resolve attacker and defender via `CombatantLookup`.
2. `BeforeAttack` hooks — dispatch to attacker's hooks; each may set advantage, etc.
3. d20 roll — `roll.Context.RollD20()`.
4. AC comparison — compare roll to defender's AC via `rules.AC(defender)`.
5. `OnHit` hooks — if hit, dispatch to attacker's hooks.
6. Damage phase — roll weapon damage dice if hit; dispatch `BeforeDamageHooks`, `ModifyAttackingDamageHooks`.
7. `ModifyIncomingDamageHooks` — dispatch to defender.
8. Event construction — returns `events.Attack` (regardless of hit/miss), `events.TurnBudgetSpent`, and `events.DealDamage` (only if hit).

**Default cost:** If `IntentAttack.Cost` is zero, the resolver defaults to `CostAction`.

---

## ResolveCastIntent (`spell.go`)

Full pipeline for casting a spell:

1. Look up caster via `CasterLookup`.
2. Look up `SpellSpec` from `registry.GlobalRegistry.Spells`.
3. Validate action economy (action, bonus action, or reaction cost).
4. Validate spell is known by the requested class and prepared.
5. Validate slot availability (slot-level > 0).
6. Validate target count and uniqueness constraints from `TargetingSpec`.
7. Emit base events: `TurnBudgetSpent`, `SpellCast`, `SpellSlotUsed`.
8. For area spells, resolve targets via `world.ActorsInArea`.
9. For each target: emit `Targeted`, run saving throw if `spec.SavingThrow != nil` (emits `SavingThrow`), then dispatch to `handleSpellAttackRoll` or `handleDirectDamage` or `handleMove` per the spec flags.

**`SpellSpec` flags** drive what handlers run: `AttackRoll`, `DirectDamage`, `Healing`, `Effect`, `Move`. Multiple flags can be true simultaneously.

**Stubs:** `Healing` and `Effect` dispatch paths are present but not yet implemented.

---

## ResolveActivateIntent (`activate.go`)

Pipeline for activating a feature (e.g. Rage, Second Wind, Level Up):

1. Actor lookup via `ActivatorLookup`.
2. Find `Activatable` by `FeatureInstanceID` in `hooks.Of[hooks.Activatable](actor.Hooks())`.
3. Call `resolve.CanActivate(actor, activatable)` — if error, return error with no events.
4. Build the `ActivationCtx` (`TurnCtx` from the actor's `TurnBudget`, RNG) and wire the actor's controller (via `ControllerLookup`) as `Prompter` — features that need player input (e.g. class choice on level-up) call `ctx.Prompter.Prompt()`.
5. Call `Activate(ctx)` — pure; returns `ActivationResult`.
6. Build events: `TurnBudgetSpent`, `ActivateFeature`, `ApplyEffect` for each effect, `HealDamage` for each heal, `ClassLevelGained` for each `LevelUpIntent` (rolling `hitDie + CON modifier`, floor 1), and if `result.Dispel` is true, `ExpireEffect{SpawnedFeatureID: feat.ID()}` to immediately remove the activating feature from state.

### CanActivate

`CanActivate(actor Activator, a hooks.Activatable) error` is the single availability check, used by the resolver and by `game`'s snapshot:

1. **Budget:** `rules.CanPay(actor, a.ActivationSpec(actor).Cost)` maps Action, Bonus Action, Reaction and Attack to `HasAction` / `HasBonusAct` / `HasReaction` / `HasAttack`. Free and unset costs always pass. Fails with "cannot activate: cost … not available this turn".
2. **Feature:** the feature's own `CanActivate`, with the same `ActivationCtx` the resolver builds.

It takes no `Ctx`: it neither rolls nor prompts. Because of the budget check, a second Bonus Action activation in one turn (Second Wind twice, or Rage then Extend Rage) is rejected.

---

## ResolveMoveIntent (`move.go`)

Validates that the target position is adjacent (Chebyshev distance ≤ 1), then emits `TurnBudgetSpent{CostMovement}` and `Move{FromPos, TargetPos}`.

---

## ResolveEquipIntent / ResolveUnequipIntent (`item.go`)

`ResolveEquipIntent` looks up the actor via `HoarderLookup`, validates the item is in inventory, unequips the current weapon or armor if one is already equipped, then emits `EquipItem`.

`ResolveUnequipIntent` validates the item is currently equipped, then emits `UnequipItem`.

Both events carry the item itself (`Item types.Item`), taken from the inventory the resolver just validated; for a swap, the `UnequipItem` carries the currently equipped item. Observers read it with `items.AsArmor` / `items.AsWeapon`.

---

## ResolveReactIntent (`reaction.go`)

Dispatches reaction hooks for the reacting actor:

1. Look up reactor and attacker; look up both positions.
2. Build `hooks.ReactionCtx` and `rules.ReactionCtx` (trigger, positions).
3. For each reaction hook: call `React`, check `rules.CanReact`.
   - If `res.Negate`: emit `events.Negate` + `TurnBudgetSpent{CostReaction}` and return.
   - For each `IntentAttack` in `res.AttackIntent`: call `ResolveAttackIntent` with `Cost = CostReaction`.

---

## ResolveEndTurnIntent (`turn.go`)

Looks up the actor via `TurnEnderLookup` and builds `hooks.TurnCtx` from its `TurnBudget` (`UsedAttack`, `UsedMovement`); the intent carries only `TargetActorID`. Emits `events.TurnEnded` and `events.TickEffects`, dispatches `OnTurnEnd`, then `Dispel`, and appends an `ExpireEffect` for each `DispelResult` with a feature ID. No dice rolls.

---

## roll Package (`roll/roll.go`)

`roll.Context` carries all state for a single d20 roll: type, `RollerID`, advantage/disadvantage flags, stat modifier, flat bonus, bonus dice, DC, raw roll, total, `Success`, `Rerolled`, `RerolledTrigger`. `RollD20()` writes results back in-place.

`roll.BeforeRoll`, `roll.ModifyRoll`, `roll.AfterRoll` are **function types** (`func(ctx *Context)`). Features return these from their hook methods; the resolver collects and invokes them against the roll context.

`SortedInititiave` (note: the function name has a typo) rolls initiative for a list of actors and returns IDs sorted descending — used by `game.StartCombat`.

---

## Authoritative Pipeline Stages

The attack pipeline as implemented in `rollAttack` + `rollDamage` (both in `utils.go`):

| Step | Description | Status |
|------|-------------|--------|
| 1 | `BeforeAttack` hooks | Done |
| 2 | `ModifyAC` hooks (resolve defender AC) | Done |
| 3 | `BeforeRoll` hooks (collected into `roll.Context`) | Done |
| 4 | d20 roll (`RollD20` invokes Before/Modify/After hooks internally) | Done |
| 5 | `ModifyRoll` hooks | Done (inside `RollD20`) |
| 6 | `AfterRoll` hooks | Done (inside `RollD20`) |
| 7 | AC comparison / hit determination | Done |
| 8 | `OnHit` hooks | Done |
| 9 | `BeforeDamage` hooks | Done |
| 10 | `ModifyAttackingDamage` / `ModifyIncomingDamage` hooks | Done |
| 11 | `AfterDamage` hooks | Done |
| 12 | Concentration check (if target is concentrating) | Done |
| 13 | Emit events | Done |
| 14 | Reaction broadcast | Done — `game.Server.processEvents` / `collectReactions` |

---

## What Is Missing

- **Healing and Effect spell paths** — stubs in `ResolveCastIntent`; `spec.Healing` and `spec.Effect` branches are present but not implemented.
- **`OnTurnStart` dispatch** — no resolver or reducer dispatches `hooks.OnTurnStart`; the interface exists but the dispatch point does not.

---

## Next Steps

- Implement Healing and Effect spell paths in `ResolveCastIntent`.
- Add `OnTurnStart` dispatch (either in `reduceTurnStarted` or a new `ResolveStartTurnIntent`).
