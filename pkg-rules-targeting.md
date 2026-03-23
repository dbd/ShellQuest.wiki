# Rules & Targeting

Packages: `internal/domain/rules`, `internal/domain/targeting`

## Purpose

The rules package computes derived values from actor state — AC, action capacity, and whether an actor can take specific actions. The targeting package defines how targets are selected and filtered for abilities. Neither package mutates state.

---

## internal/domain/rules

### Interfaces (`rules.go`)

The rules package defines minimal interfaces to avoid importing `*state.Actor` directly:

```go
type Actor interface {
    Stats() types.Stats
}

type TurnActor interface {
    TurnBudget() types.TurnBudget
}

type Mover interface {
    TurnActor
    Movement() types.DistanceFeet
}

type Equipper interface {
    EquippedArmor() items.Armor
    EquippedWeapon() items.Weapon
    Stats() types.Stats
}

type Stater interface {
    Stats() types.Stats
}

type Factioner interface{}  // faction system not yet implemented

type Reactor interface {
    TurnBudget() types.TurnBudget
    HasEffect(e types.EffectType) bool
}
```

These interfaces are implemented by `*state.Actor` and by `testutil.Actor`.

### ReactionCtx

```go
type ReactionCtx struct {
    Trigger          types.ReactionTrigger
    InitiatorPos     types.Pos
    InitiatorFromPos types.Pos
    ReactorPos       types.Pos
    Range            types.DistanceFeet
    RequiresLOS      bool
    Sink             trace.Sink
}
```

Passed to `CanReact` to describe the triggering event's spatial context.

### AC Query

```go
func AC(actor Equipper) int
```

Computes armor class from equipped armor base AC plus DEX modifier. Feature-based AC modifications (Unarmored Defense, Shield of Faith) are not yet wired.

### Action Capacity

```go
func MaxActions(actor TurnActor) int
func MaxAttacks(actor TurnActor) int
func MaxMovement(actor Mover) types.DistanceFeet
```

Currently stubs returning baseline values (1 action, 1 attack, actor's base movement speed). They are designed to consult feature hooks for modifiers like Extra Attack, but that is not yet implemented.

### Has* Predicates

```go
func HasAction(actor TurnActor) bool
func HasAttack(actor TurnActor) bool
func HasBonusAct(actor TurnActor) bool
func HasReaction(actor TurnActor) bool
func HasMovement(actor Mover) bool
```

Each checks whether the resource has been spent vs. capacity. For example:
- `HasAction`: `MaxActions(actor) >= actor.TurnBudget().ActionsUsed + 1`
- `HasAttack`: `MaxAttacks(actor) >= actor.TurnBudget().AttacksUsed + 1`
- `HasBonusAct`: `!actor.TurnBudget().BonusActionUsed`
- `HasReaction`: `!actor.TurnBudget().ReactionUsed`

Used by **controllers** (gates before issuing intents) and **resolvers** (defense-in-depth validation).

### CanReact

```go
func CanReact(attacker, reactor Reactor, ctx ReactionCtx) bool
```

Checks whether `reactor` can react to an event initiated by `attacker`, given the spatial context in `ctx`. Currently only `TriggerAfterMove` is handled — it checks that the initiator was previously adjacent to the reactor and has moved away, and that the reactor is not Disengaged and has their reaction available.

### IsHostile

```go
func IsHostile(source, target Factioner) bool
```

Stub — always returns `true`. Used by `game.allEnemies()`. Faction system not yet implemented.

### Modifier

```go
func Modifier(actor Stater, stat types.Stat) int
```

Convenience wrapper around `actor.Stats().Modifier(stat)`.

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
- **Resistances** — no `rules.HasResistance(actor, damageType)` function; Raging resistance is hard-coded in the Raging feature's `ModifyIncomingDamage` hook rather than going through a resistance query.
- **Advantage tracking** — no `rules.HasAdvantage(attacker, defender)` that aggregates conditions; resolvers check `IntentAttack.Advantage` field directly.
- **Proficiency** — no proficiency bonus calculation; needed for attack bonus and save DC.
- **Faction system** — `Factioner` is an empty interface; `IsHostile` always returns true.
- **Condition effects on capacity** — Has* predicates do not check conditions like Incapacitated, Paralyzed, Stunned.

---

## internal/domain/targeting

### Filter (`filter.go`)

```go
type Filter int

const (
    FilterHostile  Filter = 1 << iota  // target enemies
    FilterFriendly                     // target allies
    FilterNeutral
    FilterSelf
    FilterDead
)

// Common combinations
const (
    FilterEnemies = FilterHostile
    FilterAllies  = FilterFriendly | FilterSelf
    FilterAny     = FilterHostile | FilterFriendly | FilterNeutral | FilterSelf
)

func (f Filter) Allows(relation Relation) bool
func (f Filter) AllowsDead() bool
```

`Filter` is a bitmask. `Allows(relation)` returns whether the filter permits targeting an actor with that relationship to the caster.

### Relation

```go
type Relation int

const (
    RelationUnknown  Relation = iota
    RelationSelf
    RelationFriendly
    RelationHostile
    RelationNeutral
)
```

### TargetMode and TargetSpec (`targeting.go`)

```go
type TargetMode int

const (
    TargetNone  TargetMode = iota
    TargetSelf
    TargetActor
    TargetTile
    TargetArea
)

type TargetSpec struct {
    Mode        TargetMode
    Range       int
    RequiresLOS bool
    Filter      Filter
}
```

`TargetSpec` describes valid targeting for an ability. It is intended to be attached to `ActivationSpec` and spell specs.

---

## What Is Missing in Targeting

- **Not wired to resolver** — `TargetSpec` is defined but not used by any current resolver; `ResolveAttackIntent` and `ResolveActivateIntent` do not validate targets through it.
- **Not wired to AI** — the AI controller does not use `TargetSpec` or `Filter` for target selection; it does raw distance comparisons.
- **Not wired to UI** — the player client does not present a targeting mode using `TargetSpec`; attack hardcodes the first enemy.
- **Range validation** — move resolver checks adjacency but attack resolver does not validate weapon range against distance.

---

## Next Steps

- Implement `rules.AttackBonus(actor)` using STR/DEX modifier and proficiency bonus by level.
- Wire `TargetSpec` into `ResolveAttackIntent` and `ResolveActivateIntent` for range and relation validation.
- Wire `TargetSpec` into the UI for targeting cursor mode.
- Add `rules.HasResistance(actor, damageType)` as a proper resistance query (rather than hard-coding in features).
- Implement the faction system so `IsHostile` uses actual allegiance data.
