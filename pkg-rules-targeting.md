# Rules & Targeting

Packages: `internal/domain/rules`, `internal/domain/targeting`

## Purpose

The rules package computes derived values from actor state — AC, action capacity, and whether an actor can take specific actions. The targeting package defines how targets are selected and filtered for abilities. Neither package mutates state.

---

## internal/domain/rules

### Interfaces (`rules.go`)

The rules package defines three interfaces to avoid importing `*state.Actor` directly:

```go
type Actor interface {
    types.Combatant
    HasEffect(t types.EffectType) bool
    Features() feature.Manager
}

type TurnActor interface {
    Actor
    TurnBudget() types.TurnBudget
}

type Mover interface {
    TurnActor
    Movement() types.DistanceTiles
}
```

These interfaces are implemented by `*state.Actor` and by `testutil.Actor` — allowing tests to construct minimal stubs without the full state package.

### AC Query

```go
func AC(actor Actor) int
```

Computes the actor's armor class. The current implementation is a stub — it consults the equipped armor (if any) via the Actor's equipment and applies DEX modifier up to the armor's max DEX bonus. Feature-based AC modifications (Unarmored Defense, Shield of Faith, etc.) are not yet wired.

### Action Capacity

```go
func MaxActions(actor TurnActor) int
func MaxAttacks(actor TurnActor) int
func MaxMovement(actor Mover) types.DistanceTiles
```

These return the maximum number of actions/attacks/movement for the current turn. Currently stubs that return baseline values (1 action, 1 attack, base speed from stats). They are designed to iterate the actor's feature manager for modifiers like Extra Attack and Haste, but that iteration is not yet implemented.

### Can* Predicates

```go
func CanAct(actor TurnActor) bool
func CanAttack(actor TurnActor) bool
func CanBonusAct(actor TurnActor) bool
func CanReact(actor TurnActor) bool
func CanUseMovement(actor Mover) bool
```

Each predicate checks two things:
1. **Usage** — has the resource been spent? (`actor.TurnBudget().ActionsUsed < MaxActions(actor)`)
2. **Capacity** — does any condition prevent the action? (`!actor.HasEffect(Incapacitated)`, etc.)

These are used by:
- **Controllers** — UI/AI gates to prevent issuing illegal intents.
- **Resolvers** — defense-in-depth validation (the resolver rejects intents even if the controller fails to gate them).

The split between usage tracking (on `TurnBudget`) and capacity (derived by `rules.Max*`) keeps the TurnBudget struct simple — it only counts what was spent, not what is allowed.

### IsHostile

```go
func IsHostile(a, b types.ActorIdentity) bool
```

Used by `game.allEnemies()` and mode transition checks to determine faction relationships.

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
- **Condition effects on capacity** — `CanAct` checks for `Incapacitated` but other conditions (Paralyzed, Stunned, Petrified) may not be fully covered.
- **`rules.Can*` wired into AI** — the AI controller is supposed to gate intents through these predicates but does not currently do so reliably.

---

## internal/domain/targeting

### Filter (`filter.go`)

```go
type Relation int

const (
    RelationSelf  Relation = 1 << iota
    RelationAlly
    RelationEnemy
    RelationAny
)

type Filter struct {
    Relation Relation
    // additional filter bits: alive, has_effect, in_range, etc.
}

func (f Filter) Allows(actor types.ActorIdentity, target types.ActorIdentity, allegiance func(a, b types.ActorIdentity) Relation) bool
```

`Filter` is a bitmask describing which targets are valid for an ability. `Allows` is the predicate used when building target lists.

### TargetMode and TargetSpec (`targeting.go`)

```go
type TargetMode int

const (
    TargetModeSingle TargetMode = iota
    TargetModeMulti
    TargetModeArea
    TargetModeSelf
)

type TargetSpec struct {
    Mode    TargetMode
    Filter  Filter
    Range   types.DistanceTiles
    Count   int  // for multi-target
    Radius  types.DistanceTiles  // for area
}
```

`TargetSpec` fully describes who can be targeted and how. It is intended to be attached to `ActivationSpec` for abilities and to spell specs.

---

## What Is Missing in Targeting

- **Not wired to resolver** — `TargetSpec` is defined but not used by any current resolver; `ResolveAttackIntent` and `ResolveActivateIntent` do not validate targets through it.
- **Not wired to AI** — the AI controller does not use `TargetSpec` or `Filter` for target selection; it does raw distance comparisons.
- **Not wired to UI** — the player client does not present a targeting mode using `TargetSpec`; attack hardcodes the first enemy.
- **Range validation** — move resolver checks adjacency but attack resolver does not validate weapon range against distance.

---

## Next Steps

- Implement `rules.AttackBonus(actor)` using STR/DEX modifier and proficiency bonus by level.
- Wire `rules.CanAttack` and `rules.CanBonusAct` gates into the AI controller.
- Wire `TargetSpec` into `ResolveAttackIntent` and `ResolveActivateIntent` for range and relation validation.
- Wire `TargetSpec` into the UI for targeting cursor mode.
- Add `rules.HasResistance(actor, damageType)` as a proper resistance query (rather than hard-coding in features).
