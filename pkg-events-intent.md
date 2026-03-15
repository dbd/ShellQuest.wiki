# Events & Intent

Packages: `internal/domain/events`, `internal/domain/intent`

## Purpose

These two packages define the domain pipeline's input and output types. Intents express what an actor wants to do. Events are the pipeline's output — they are applied to state by reducers.

**Critical distinction:** `domain/events.Event` is not the same as `trace.Event`. Domain events drive state changes. Trace events are observability-only. Never substitute one for the other. See [Trace & Rand](pkg-trace) for the trace system.

---

## Two Event Systems

| System | Type | Purpose | Mechanism |
|--------|------|---------|-----------|
| Domain events | `events.Event` | State changes, reaction windows | Returned by resolver as `[]events.Event`; applied via `state.Reduce` |
| Trace events | `trace.Event` | UI log, debug output | Emitted through `trace.Sink`; never affect state |

A resolver call can do both: return domain events and log to `Sink`. These are orthogonal. A `Sink` is never a substitute for returning `[]events.Event`.

---

## internal/domain/events

### Event Interface

```go
type Event interface {
    EventKind() string
}
```

All domain events implement this interface. The kind string is used for logging and diagnostics, not for dispatch (reducers use type switches).

### Combat Events (`combat.go`)

```go
type Attack struct {
    AttackerID  types.ActorID
    DefenderID  types.ActorID
    Hit         bool
    Damage      int
    DamageType  types.DamageType
    // additional fields for reaction window context
}

type DealDamage struct {
    TargetID   types.ActorID
    Amount     int
    DamageType types.DamageType
}

type HitPointsChanged struct {
    ActorID types.ActorID
    OldHP   int
    NewHP   int
}

type ActorDied struct {
    ActorID types.ActorID
}
```

**`events.Attack` is emitted on both hit and miss.** On a miss the reducer is a no-op, but the event is still emitted so the controller can open reaction windows (e.g., Shield spell). This is intentional — reaction windows are driven by events, not outcomes.

### Effect Events (`effects.go`)

```go
type ApplyEffect struct {
    TargetID   types.ActorID
    EffectType types.EffectType
    Duration   types.Duration
    // source, concentration flag, etc.
}

type ExpireEffect struct {
    TargetID         types.ActorID
    EffectInstanceID int64
}
```

### Feature Events (`feature.go`)

```go
type GrantFeature struct {
    TargetID   types.ActorID
    FeatureKey types.FeatureKey
    // source class, level, etc.
}

type RemoveFeature struct {
    TargetID          types.ActorID
    FeatureInstanceID types.FeatureInstanceID
}

type ActivateFeature struct {
    TargetID          types.ActorID
    FeatureInstanceID types.FeatureInstanceID
}
```

### Item Events (`items.go`)

```go
type EquipItem struct {
    TargetID types.ActorID
    ItemID   types.ItemInstanceID
}

type UnequipItem struct {
    TargetID types.ActorID
    ItemID   types.ItemInstanceID
}
```

### Move Events (`move.go`)

```go
type Move struct {
    ActorID types.ActorID
    From    types.Pos
    To      types.Pos
}
```

### Turn Events (`turn.go`)

```go
type TurnStarted struct {
    ActorID types.ActorID
}

type TurnEnded struct {
    ActorID types.ActorID
}

type TurnBudgetSpent struct {
    ActorID  types.ActorID
    Cost     types.ActionCost
    Distance types.DistanceTiles  // non-zero for CostMovement
}
```

### Naming Convention

All events use present-tense names: `Attack`, `Move`, `GrantFeature`. They are pipeline instructions applied by reducers, not historical records. The past tense is avoided to prevent confusion with audit logs or event store semantics.

---

## internal/domain/intent

### Intent Interface

```go
type Intent interface {
    Intent() string
}
```

Intents are plain structs. The `Intent()` method returns a string label for logging.

### All Intent Types

```go
type IntentAttack struct {
    AttackerID   types.ActorID
    DefenderID   types.ActorID
    BaseDamage   int
    DamageType   types.DamageType
    Cost         types.ActionCost  // defaults to CostAction if zero
    Advantage    bool
    Disadvantage bool
}

type IntentEffect struct {
    TargetID   types.ActorID
    EffectType types.EffectType
    Duration   types.Duration
}

type IntentDamage struct {
    TargetID   types.ActorID
    Amount     int
    DamageType types.DamageType
}

type IntentCapabilities struct {
    ActorID types.ActorID
}

type IntentFeatureGrant struct {
    TargetID   types.ActorID
    FeatureKey types.FeatureKey
}

type IntentActivate struct {
    TargetActorID     types.ActorID
    FeatureInstanceID types.FeatureInstanceID
}

type IntentMove struct {
    TargetActorID types.ActorID
    TargetPos     types.Pos
}

type IntentEquip struct {
    TargetActorID types.ActorID
    ItemInstanceID types.ItemInstanceID
}
```

Intents flow into `game.Route()`, which dispatches to the appropriate resolver in `internal/domain/resolve`. Resolvers return `[]events.Event`.

---

## What Is Missing

- **Reaction intents** — no `IntentReact` or `IntentShield` yet; needed for the reaction pipeline.
- **Spell intents** — no `IntentCast`; the spell resolver is not yet started.
- **More combat events** — no `SavingThrow`, `ConcentrationCheck`, `Death save` events yet.
- **Condition-specific events** — no events for individual condition application beyond `ApplyEffect`.

---

## Next Steps

- Add `IntentCast` when `resolve_spell.go` is implemented.
- Add `IntentReact` and the reaction pipeline post-step-8 broadcast.
- Add `SavingThrow` event for spells and effects that call for saves.
