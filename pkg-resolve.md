# Resolve

Packages: `internal/domain/resolve`, `internal/domain/roll`

## Purpose

The resolve package translates intents into domain events. It is the pipeline's execution engine: it consults hooks, rolls dice, validates preconditions, and returns a `Result{Events, Next}`: the decided changes, and the follow-up intents to resolve after them. `game.Apply` reduces the events, opens their reaction windows, then applies the follow-ups. It never mutates state directly.

The roll package provides d20 resolution primitives and initiative sorting, shared across resolvers.

---

## Resolve Context (`resolve.go`)

`Ctx` is the dependency bundle passed to every resolver function. It carries an injected `RNG` (satisfied by `internal/rand.RNG`), a `trace.Sink` (the operation's span), the `OperationID` of the operation being resolved, an `Area *area.Area` for spatial queries, and lookup functions: `CombatantLookup`, `ActivatorLookup`, `HoarderLookup`, `ReactorLookup`, `CasterLookup`, `TurnActorLookup` (each returning a typed interface), and `ControllerLookup` (prompts go to the actor's controller).

### Resolve Interfaces

The resolve package defines its own minimal actor interfaces to avoid depending on `*state.Actor` directly:

- **`Combatant`** — extends `types.Combatant` with `Hooks()`, equipment/inventory queries, and `rules.Equipper`. Used by attack and damage resolution.
- **`Activator`** — embeds `hooks.ActivationActor` and `hooks.TurnActor`, plus `Stats()`, `TurnBudget()`, `HasAnyEffect()`, `IsDead()` and `Hooks()`. Used by feature activation and `rules.ActivationEligibility`.
- **`TurnActor`** — `types.ActorIdentity`, `hooks.TurnActor` and `Hooks()`. Used by `ResolveStartTurnIntent`, `ResolveEndTurnIntent` and `ResolveMoveIntent`.
- **`Hoarder`** — extends `types.ActorIdentity` with `Equipment()` and `Inventory()`. Used for equip/inventory queries.
- **`Reactor`** — embeds `hooks.ReactionActor`, plus `Hooks()`, `HasAnyEffect()`, `IsDead()`, `TurnBudget()`, `SpellSlotsRemaining()` and `PreparedSpells()`: what `rules.ReactionEligibility` needs. Used by reaction resolution.

`Hooks() []hooks.Feature` is the only hook accessor. Resolvers filter it with `hooks.Of[hooks.X]`, fetching once per actor per flow and passing the slice to helpers (see [Hooks](pkg-hooks.md#discovery-ofgo)).
- **`Caster`** — extends `types.Progressor` with spellcasting queries (`SpellClass`, `PreparedSpells`, `SpellSlotsRemaining`). Used by spell resolution.

All are satisfied by `*state.Actor`. Resolver tests use real actors (see Testing below).

---

## Route (`route.go`)

`Route(ctx, intent)` maps an intent to its resolver and returns that resolver's `Result`.
Unknown intent types return `ErrUnknownIntent`. **Rule:** `Route` is a stateless mapping. It
never applies events, never collects reactions and never decides when the follow-ups in
`Next` run; that scheduling belongs to `game.Apply`, which calls it with
`g.resolveCtx(span, opID)`.

A resolver error discards that call's whole result: no events, no follow-ups.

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

A weapon attack resolves in two stages, so a reaction (Shield) can answer the roll before the
hit is final:

1. **`ResolveAttackIntent`** — looks up attacker and defender and pays for the attack
   (`payAttack`), then `rollAttack`. Paying:
   - A zero `IntentAttack.Cost` was already paid for, such as by a reaction: no budget event.
   - A free cover from `rules.ActionCover(attacker, ActionAttack)`, such as Extra Attack, pays
     first: the budget event is `useFeature`, an `ActivateFeature` for the cover, whose
     reducer calls its `Use`.
   - Otherwise the action pays: `rules.PayError(attacker, CostAction)`, then
     `TurnBudgetSpent{CostAction, ActionAttack}`. A refusal is returned as the error.

   `rollAttack`:
   - `BeforeAttack` hooks (may cancel), `ModifyAC` on the defender, and the d20 roll
     (`roll.Context.RollD20()` with its Before/Modify/After hooks) against `rules.AC`.
   - The roller decides the hit: `Roll.DC` is the AC, and `Roll.Success` is the hit (a
     natural 20 hits, a natural 1 misses).
   - Returns the budget event, `Targeted` and `events.Attack{OperationID, Roll}` (hit or
     miss), with `IntentAttackRoll` in `Next`. No damage is rolled.
2. **`ResolveAttackRollIntent`** (`OriginInternal`) — runs after the attack's window. It
   recomputes the defender's AC, `ModifyAC` included, and decides the hit again from the same
   roll, so a +5 from Shield cast in the window turns it into a miss. On a hit it runs `OnHit`
   and `rollDamage` (`BeforeDamage`, `ModifyAttackingDamage` / `ModifyIncomingDamage`,
   `AfterDamage`, `DealDamage`, then the concentration check). A dead or missing defender
   resolves to nothing.

**Cost:** `IntentAttack.Cost` is a slice naming everything the attacker pays, chosen by the
controller: an Attack action is `[CostAction, CostAttack]`. An empty cost means already paid
(an Opportunity Attack's attack — the reaction paid). The server refuses an attack sent as an
action with an empty cost or containing `CostFree`.

Spell attacks share `rollAttack`: a cast with `spec.AttackRoll` schedules `IntentSpellAttack`
per target, and `ResolveSpellAttackIntent` rolls it with no cost.

---

## ResolveCastIntent (`spell.go`)

Full pipeline for casting a spell:

1. Look up caster via `CasterLookup`.
2. Look up `SpellSpec` from `registry.GlobalRegistry.Spells`.
3. Validate the cost (`castCost`): it must be `[spec.Cost]` and payable. An empty cost was paid
   by whatever scheduled the cast — a reaction spell's `IntentCast`.
4. Validate spell is known by the requested class and prepared.
5. Validate slot availability (slot-level > 0).
6. Validate target count and uniqueness constraints from `TargetingSpec`.
7. Emit base events: `TurnBudgetSpent` for each cost, `SpellCast`, `SpellSlotUsed`.
8. For AoE spells, resolve targets via `ctx.Area.ActorsInAoE` with the spec's `TargetingSpec.AoE`.
9. For each target: run the saving throw if `spec.SavingThrow != nil` (emits `SavingThrow`), then per the spec flags schedule `IntentSpellAttack` (`AttackRoll`), or emit `Targeted` and `handleDirectDamage` / `handleMove`, and `ApplyEffect` for `spec.Effect` unless the target saved.

**`SpellSpec` flags** drive what handlers run: `AttackRoll`, `DirectDamage`, `Healing`, `Effect`, `Move`. Multiple flags can be true simultaneously.

**Stub:** the `Healing` path is present but not yet implemented.

---

## ResolveActivateIntent (`activate.go`)

Pipeline for activating a feature (e.g. Rage, Second Wind, Level Up):

1. Actor lookup via `ActivatorLookup`.
2. Find `Activatable` by `FeatureInstanceID` in `hooks.Of[hooks.Activatable](actor.Hooks())`.
3. Run `rules.ActivationEligibility(actor, activatable)` (the cost, then the feature's `CanActivate`) — if error, return "cannot activate: …" with no events. The controller's `ActivationOptions` lists the same reason.
4. Build the `ActivationCtx` with `hooks.NewActivationCtx(actor)`, add the RNG, and wire the actor's controller (via `ControllerLookup`) as `Prompter` — features that need player input (e.g. class choice on level-up) call `ctx.Prompter.Prompt()`.
5. Call `Activate(ctx)` — pure; returns `ActivationResult`.
6. Build events: `TurnBudgetSpent`, `ActivateFeature`, `ApplyEffect` for each effect, `HealDamage` for each heal, `ClassLevelGained` for each `LevelUpIntent` (rolling `hitDie + CON modifier`, floor 1), and if `result.Dispel` is true, `ExpireEffect{SpawnedFeatureID: feat.ID()}` to immediately remove the activating feature from state.

Because of the budget check, a second Bonus Action activation in one turn (Second Wind twice, or Rage then Extend Rage) is rejected.

---

## ResolveMoveIntent (`move.go`)

Looks the mover up with `TurnActorLookup` and validates that the target position is adjacent (Chebyshev distance ≤ 1). If `rules.MovementCover` finds a feature covering the tile (Dash, once base movement is spent), the budget event is `useFeature` for it; otherwise `TurnBudgetSpent{CostMovement}`. Then `Move{FromPos, TargetPos}`. No move is refused for lack of movement.
---

## ResolveEquipIntent / ResolveUnequipIntent (`item.go`)

`ResolveEquipIntent` looks up the actor via `HoarderLookup`, validates the item is in inventory, unequips the current weapon or armor if one is already equipped, then emits `EquipItem`.

`ResolveUnequipIntent` validates the item is currently equipped, then emits `UnequipItem`.

Both events carry the item itself (`Item types.Item`), taken from the inventory the resolver just validated; for a swap, the `UnequipItem` carries the currently equipped item. Observers read it with `items.AsArmor` / `items.AsWeapon`.

---

## ResolveReactIntent (`reaction.go`)

Resolves the reaction a controller chose in a window. The server has already pinned
`ReactorActorID` and `Event`.

1. Look up the reactor via `ReactorLookup` and find the selected `hooks.Reaction` by
   `FeatureInstanceID`.
2. Build the `hooks.ReactionCtx` with `hooks.NewReactionCtx(i.Event, reactor, lookup)`, and
   copy the reactor's choices for a reaction spell: `ClassKey` and `SlotLevel`.
3. Run `rules.ReactionEligibility` — the same check `controller.ReactionOptions` used. A
   trigger that doesn't match is refused ("doesn't answer this event"); an unmet requirement
   is refused with the reason the option listed.
4. Call `React`. A cancel adds nothing.
5. Return `TurnBudgetSpent{CostReaction}` and the reaction's `Next`: an Opportunity Attack's
   `IntentAttack` with no cost, or a reaction spell's `IntentCast` with no cost. `game.Apply`
   resolves them as nested operations.

---

## ResolveEndTurnIntent (`turn.go`)

Looks up the actor via `TurnEnderLookup` and builds `hooks.TurnCtx` from its `TurnBudget` (`UsedAttack`, `UsedMovement`); the intent carries only `TargetActorID`. Emits `events.TurnEnded` and `events.TickEffects`, dispatches `OnTurnEnd`, then `Dispel`, and appends an `ExpireEffect` for each `DispelResult` with a feature ID. No dice rolls.

---

## roll Package (`roll/roll.go`)

`roll.Context` carries all state for a single d20 roll. It embeds `types.RollOutcome` — the plain result data (type, `RollerID`, advantage/disadvantage, stat modifier, bonus, DC, raw roll, total, natural 1/20, `Success`, `Rerolled`, `RerolledTrigger`) — and adds the RNG and the hook functions. `RollD20()` writes results back in-place. `Snapshot()` returns the `types.RollOutcome`, which is what events and intents carry.

`roll.BeforeRoll`, `roll.ModifyRoll`, `roll.AfterRoll` are **function types** (`func(ctx *Context)`). Features return these from their hook methods; the resolver collects and invokes them against the roll context.

`SortedInititiave` (note: the function name has a typo) rolls initiative for a list of actors and returns IDs sorted descending — used by `game.StartCombat`.

---

## Authoritative Pipeline Stages

The attack pipeline as implemented in `rollAttack` (`IntentAttack` / `IntentSpellAttack`) and
`ResolveAttackRollIntent` + `rollDamage` (`IntentAttackRoll`):

| Step | Description | Stage |
|------|-------------|-------|
| 1 | `BeforeAttack` hooks | attack |
| 2 | `ModifyAC` hooks (resolve defender AC) | attack |
| 3 | `BeforeRoll` hooks (collected into `roll.Context`) | attack |
| 4 | d20 roll (`RollD20` invokes Before/Modify/After hooks internally) | attack |
| 5 | `ModifyRoll` hooks | attack (inside `RollD20`) |
| 6 | `AfterRoll` hooks | attack (inside `RollD20`) |
| 7 | Hit decided by the roller: `Roll.DC` = AC, `Roll.Success` = hit | attack |
| 8 | `events.Attack` reaction window | `game.Apply` |
| 9 | `ModifyAC` again, hit decided from the same roll | attack roll |
| 10 | `OnHit` hooks | attack roll |
| 11 | `BeforeDamage` hooks | attack roll |
| 12 | `ModifyAttackingDamage` / `ModifyIncomingDamage` hooks | attack roll |
| 13 | `AfterDamage` hooks | attack roll |
| 14 | Concentration check (if target is concentrating) | attack roll |
| 15 | `DealDamage` reaction window | `game.Apply` |

---

## What Is Missing

- **Healing spell path** — stub in `ResolveCastIntent`; the `spec.Healing` branch is present but not implemented.

---

## Next Steps

- Implement the Healing spell path in `ResolveCastIntent`.
