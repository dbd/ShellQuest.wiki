# Rules & Targeting

Packages: `internal/domain/rules`, `internal/domain/targeting`

## Purpose

The rules package computes derived values from actor state — AC, attack bonus, saving throw bonus, action capacity, and targeting validity. The targeting package defines how targets are selected and filtered for abilities. Neither package mutates state.

---

## internal/domain/rules

### Interfaces

The rules package defines minimal interfaces to avoid importing `*state.Actor` directly:

- **`Actor`** — `Stats()`
- **`TurnActor`** — `TurnBudget()`, `HasAnyEffect()`
- **`Mover`** — extends `TurnActor` with `Movement()`
- **`Equipper`** — `EquippedArmor()`, `EquippedWeapon()`, `EquippedShield()`, `Stats()`
- **`Stater`** — `Stats()`, `ProficiencyBonus()` — used by attack bonus and saving throw queries
- **`Reactor`** — `TurnBudget()`, `HasEffect()`, `HasAnyEffect()`
- **`Factioner`** — `ID()`, `Groups() []faction.Group`
- **`Targeter`** — `IsDead()`, `ID()`, `Groups()` — used by `CanTarget`

All interfaces are satisfied by `*state.Actor` and by `testutil.Actor`.

### ReactionCtx

`ReactionCtx` carries the spatial context for a reaction trigger: trigger type, initiator and reactor positions (including the initiator's prior position), range, LOS requirement, and a `Sink` for logging.

### Condition Effect Lists

Two package-level vars define which effects block which actions:

- **`ActionBlockingEffects`** — `[Incapacitated, Paralyzed, Petrified, Stunned, Unconscious]`: Incapacitated and every condition that includes it (SRD 5.2.1). `Raging` and `Concentrating` also end when their owner gains one (`effects.ownerIncapacitated`).
- **`MovementBlockingEffects`** — `[Grappled, Restrained]`

`Has*` predicates check these lists before comparing usage against capacity.

### AC Query

`AC(actor Equipper, actx ArmorClassCtx) int` computes armor class from an `ArmorClassCtx` (pre-populated base, bonus, and flag fields) plus the actor's DEX modifier. The context allows hooks to pre-set AC values (e.g., Shield of Faith sets the whole AC); if `actx.AC > 0` it is returned directly. Otherwise: equipped armor base AC (or 10 unarmored) + DEX modifier + bonus.

### Attack Bonus

`AttackBonus(actor Stater, tags types.Tags, proficient bool) int` computes the to-hit modifier:
- Uses STR modifier by default.
- Switches to DEX modifier if the weapon has the Finesse tag and DEX > STR.
- Uses DEX modifier for ranged weapons.
- Adds proficiency bonus if `proficient` is true.

### Saving Throw Bonus

`SavingThrowBonus(actor Stater, stat types.Stat) int` is the authoritative function for all saving throw modifier lookups. It returns the stat modifier plus proficiency bonus if the actor is proficient in that saving throw (queried via `Stats.IsProficient`). Additional sources (spell/feature modifiers) will be added here without changing call sites.

### Modifier

`Modifier(actor Stater, stat types.Stat) int` — convenience wrapper for `actor.Stats().Modifier(stat)`.

### Action Capacity

`MaxActions`, `MaxAttacks`, and `MaxMovement` currently return baseline values (1 action, 1 attack, actor's base movement speed). Designed to consult feature hooks for modifiers like Extra Attack when those features are implemented.

### Has* Predicates

`HasAction`, `HasAttack`, `HasBonusAct`, `HasReaction`, and `HasMovement` check action-blocking conditions first, then compare usage against derived capacity. Used by controllers (gates before issuing intents) and resolvers (defense-in-depth validation).

### CanReact

`CanReact(attacker, reactor Reactor, ctx ReactionCtx) bool` checks whether `reactor` can react given the spatial context. `TriggerAfterMove`: checks the reactor is not Disengaged, and that the initiator was adjacent before moving and is no longer adjacent.

### CanTarget

`CanTarget(attacker, target Targeter, spec targeting.TargetSpec) (bool, string)` validates a target against a `TargetSpec`: dead-check, relation filter, range check against both normal and long range, and LOS check (walking `aPos.Path(tPos)` for opaque tiles). Returns a reason string on failure. Used by the client for targeting UI and will be wired into resolvers for validation.

### RelationBetween and IsHostile

`RelationBetween(source, target Factioner) targeting.Relation` — `RelationSelf` if IDs match, `RelationHostile` if any group pair is hostile (checked bidirectionally), otherwise `RelationNeutral`.

`IsHostile(source, target Factioner) bool` is a convenience wrapper.

---

## Action Economy Split

| Concern | Where | Example |
|---------|-------|---------|
| Usage tracking | `types.TurnBudget` on `Actor` | `ActionsUsed int`, `BonusActionUsed bool` |
| Capacity | `rules.Max*` derived from features | Extra Attack adds 1 to `MaxAttacks` |

---

## What Is Missing in Rules

- **Save DC** — no spell save DC calculation.
- **Resistances** — there is intentionally no `rules.HasResistance` query. Resistances are declared directly by the feature that grants them (e.g., `Raging.ModifyIncomingDamage` halves the relevant damage types). Any future feature that grants resistance does the same — it declares the behavior in its hook. Tracking resistances on the actor as a central list would be the wrong model: effects manage lifecycle, features control behavior.
- **RelationFriendly** — `RelationBetween` returns `RelationNeutral` for non-hostile pairs; explicit ally relationships are not yet modeled.
- **Condition effects on capacity** — capacity modifiers for Haste, Extra Attack, etc. are not yet implemented.

---

## internal/domain/targeting

### Filter

`Filter` is a bitmask over `Relation` constants: `FilterHostile`, `FilterFriendly`, `FilterNeutral`, `FilterSelf`, `FilterDead`, and combinations like `FilterEnemies`, `FilterAllies`, `FilterAny`. `Filter.Allows(relation)` gates target selection.

### TargetSpec

`TargetSpec` describes valid targeting for an ability: `TargetMode` (none, self, actor, tile, area), `RangeNormal`, `RangeLong` (in tiles), `RequiresLOS`, `Filter`, `AllowDead`, and a `World` reference for spatial queries. Attached to `ActivationSpec` and weapon items. Consulted by `rules.CanTarget` and the client targeting UI.

---

## What Is Missing in Targeting

- **Not wired to resolver** — `TargetSpec` is not yet validated inside `ResolveAttackIntent` or `ResolveActivateIntent`; range and relation checks happen only at the UI layer.
- **Area-of-effect targeting** — no multi-target resolution.

---

## Next Steps

- Wire `CanTarget` validation into `ResolveAttackIntent` and `ResolveActivateIntent`.
- Implement `rules.SaveDC(actor Stater, stat types.Stat) int` for spell effects.
