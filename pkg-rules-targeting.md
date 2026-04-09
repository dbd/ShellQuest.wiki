# Rules & Targeting

Packages: `internal/domain/rules`, `internal/domain/targeting`

## Purpose

The rules package computes derived values from actor state — AC, action capacity, and whether an actor can take specific actions. The targeting package defines how targets are selected and filtered for abilities. Neither package mutates state.

---

## internal/domain/rules

### Interfaces

The rules package defines minimal interfaces to avoid importing `*state.Actor` directly. Key interfaces: `Actor` (just `Stats()`), `TurnActor` (adds `TurnBudget()`), `Mover` (adds `Movement()`), `Equipper` (adds `EquippedArmor()`, `EquippedWeapon()`, `Stats()`), `Reactor` (adds `HasEffect()`), `Factioner` (adds `ID()` and `Groups() []faction.Group`).

All interfaces are satisfied by `*state.Actor` and by `testutil.Actor`.

### ReactionCtx

`ReactionCtx` carries the spatial context for a reaction trigger: the trigger type, initiator and reactor positions (including the initiator's prior position), range, whether LOS is required, and a `Sink` for logging. Passed to `CanReact`.

### AC Query

`AC(actor Equipper)` computes armor class from equipped armor base AC plus DEX modifier. Feature-based AC modifications (Unarmored Defense, Shield of Faith) are not yet wired.

### Action Capacity

`MaxActions`, `MaxAttacks`, and `MaxMovement` currently return baseline values (1 action, 1 attack, actor's base movement speed). They are designed to consult feature hooks for modifiers like Extra Attack, but that is not yet implemented.

### Has* Predicates

`HasAction`, `HasAttack`, `HasBonusAct`, `HasReaction`, and `HasMovement` check whether a resource has been spent vs. its capacity. Used by controllers (gates before issuing intents) and resolvers (defense-in-depth validation).

### CanReact

`CanReact(attacker, reactor Reactor, ctx ReactionCtx)` checks whether `reactor` can react given the spatial context. Currently only `TriggerAfterMove` is handled — it checks adjacency, disengaged status, and reaction availability.

### RelationBetween and IsHostile

`RelationBetween(source, target Factioner) targeting.Relation` computes the relationship between two actors: `RelationSelf` if IDs match, `RelationHostile` if any of source's groups lists target's groups as hostile, otherwise `RelationNeutral`. This is the shared entry point for all hostility checks — the AI uses it with `targeting.FilterEnemies`, and future spell resolvers will use it with their own filter.

`IsHostile(source, target Factioner) bool` is a convenience wrapper over `RelationBetween`.

---

## Action Economy Split

The action economy has two separate concerns:

| Concern | Where | Example |
|---------|-------|---------|
| Usage tracking | `types.TurnBudget` on `Actor` | `ActionsUsed int`, `BonusActionUsed bool` |
| Capacity | `rules.Max*` derived from features | Extra Attack adds 1 to `MaxAttacks` |

A single attack does NOT track "how many attacks are left" on the `TurnBudget`. It tracks "how many attacks have been used." The allowed count is derived separately by `MaxAttacks`. This means adding Extra Attack to a class only requires implementing the feature — the economy tracking is unchanged.

---

## What Is Missing in Rules

- **Attack bonus** — no `rules.AttackBonus(actor)` function; attacks currently use raw d20 with no modifier.
- **Save DC** — no spell save DC calculation.
- **Resistances** — no `rules.HasResistance(actor, damageType)` function; Raging resistance is hard-coded in the Raging feature's hook.
- **Proficiency** — no proficiency bonus calculation; needed for attack bonus and save DC.
- **RelationFriendly** — `RelationBetween` currently returns `RelationNeutral` for non-hostile pairs; `RelationFriendly` is not yet computed (requires explicit ally group relationships).
- **Condition effects on capacity** — Has* predicates do not check conditions like Incapacitated or Paralyzed.

---

## internal/domain/targeting

### Filter

`Filter` is a bitmask that controls which actors can be targeted relative to the caster. Constants cover `FilterHostile`, `FilterFriendly`, `FilterNeutral`, `FilterSelf`, and `FilterDead`, with common combinations like `FilterEnemies`, `FilterAllies`, and `FilterAny`. `Filter.Allows(relation)` returns whether the filter permits a target with that relationship.

### TargetSpec

`TargetSpec` describes valid targeting for an ability: a `TargetMode` (none, self, actor, tile, area), range in tiles, LOS requirement, and a `Filter`. It is intended to be attached to `ActivationSpec` and spell specs.

---

## What Is Missing in Targeting

- **Not wired to resolver** — `TargetSpec` is defined but not used by any current resolver; resolvers do not validate targets through it.
- **Not wired to AI via TargetSpec** — the AI uses `targeting.FilterEnemies` and `rules.RelationBetween` directly; full `TargetSpec` (range, LOS) is not yet consulted.
- **Not wired to UI** — the player client does not present a targeting mode using `TargetSpec`.
- **Range validation** — the attack resolver does not validate weapon range against distance.

---

## Next Steps

- Implement `rules.AttackBonus(actor)` using STR/DEX modifier and proficiency bonus by level.
- Wire `TargetSpec` into `ResolveAttackIntent` and `ResolveActivateIntent` for range and relation validation.
- Wire `TargetSpec` into the UI for targeting cursor mode.
- Add `rules.HasResistance(actor, damageType)` as a proper resistance query.
- Implement `RelationFriendly` — explicit ally group definitions or effect-based overrides.
