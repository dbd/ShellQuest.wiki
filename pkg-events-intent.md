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

All domain events implement this interface. Each event type returns a typed string constant (e.g., `TypeAttack = "TypeAttack"`). The kind string is used for logging and diagnostics, not for dispatch (reducers use type switches).

### Combat Events (`combat.go`)

```go
type Attack struct {
    AttackerID types.ActorID
    DefenderID types.ActorID
}

type DealDamage struct {
    AttackerID types.ActorID
    DefenderID types.ActorID
    Amount     int
    DamageType types.DamageType
}

type HitPointsChanged struct {
    ActorID types.ActorID
    Delta   int
    NewHP   int
}

type ActorDied struct {
    ActorID types.ActorID
}
```

**`events.Attack` is emitted on both hit and miss.** The reducer is a no-op; the event is still emitted so the controller can open reaction windows (e.g., Shield spell). Reaction windows are driven by events, not outcomes.

### Effect Events (`effects.go`)

```go
type ApplyEffect struct {
    TargetID        types.ActorID
    SourceActorID   types.ActorID
    SourceFeatureID types.FeatureInstanceID
    EffectType      types.EffectType
}

type ExpireEffect struct {
    TargetID        types.ActorID
    SourceActorID   types.ActorID
    SourceFeatureID types.FeatureInstanceID
    EffectType      types.EffectType
}

type TickEffects struct {
    ActorID types.ActorID
}
```

**`TickEffects`** is emitted by `ResolveEndTurnIntent`. The reducer calls `EffectManager.Tick()` and removes expired effects along with any features they spawned, all inline.

### Feature Events (`feature.go`)

```go
type GrantFeature struct {
    TargetID     types.ActorID
    SourceActorID types.ActorID
    InstanceID   types.FeatureInstanceID
    Key          types.FeatureKey
}

type RemoveFeature struct {
    TargetID   types.ActorID
    InstanceID types.FeatureInstanceID
}

type ActivateFeature struct {
    TargetID      types.ActorID
    SourceActorID types.ActorID
    InstanceID    types.FeatureKey
    Key           types.FeatureKey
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

type DisposeItem struct {
    TargetID types.ActorID
    ItemID   types.ItemInstanceID
}

type GrantItem struct {
    TargetID types.ActorID
    ItemID   types.ItemInstanceID
}
```

### Move Events (`move.go`)

```go
type Move struct {
    TargetActorID types.ActorID
    TargetPos     types.Pos
    FromPos       types.Pos
}
```

### Turn Events (`turn.go`)

```go
type TurnStarted struct {
    ActorID    types.ActorID
    TurnNumber int
}

type TurnEnded struct {
    ActorID    types.ActorID
    TurnNumber int
}

type TurnBudgetSpent struct {
    ActorID  types.ActorID
    Cost     types.ActionCost
    Distance types.DistanceTiles  // non-zero for CostMovement
}
```

### Reaction Events

```go
type Negate struct {
    SourceActorID types.ActorID
    Reason        string
}
```

**`Negate`** is emitted by `ResolveReactIntent` when a reaction negates an action (e.g., Shield spell blocks an attack).

### Naming Convention

All events use present-tense names: `Attack`, `Move`, `GrantFeature`. They are pipeline instructions applied by reducers, not historical records. Past tense is avoided to prevent confusion with audit logs or event store semantics.

---

## internal/domain/intent

### Intent Interface

```go
type Intent interface {
    Name() string
}
```

Intents are plain structs. The `Name()` method returns a string label for logging.

### All Intent Types

```go
type IntentAttack struct {
    AttackerID   types.ActorID
    DefenderID   types.ActorID
    BaseDamage   int
    DamageType   types.DamageType
    Cost         types.ActionCost  // defaults to CostAction if zero
    Disadvantage bool
    // additional fields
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
    TargetActorID  types.ActorID
    ItemInstanceID types.ItemInstanceID
}

type IntentReact struct {
    ReactorActorID    types.ActorID
    InitiatorActorID  types.ActorID
    ReactorPos        types.Pos
    InitiatorPos      types.Pos
    InitiatorFromPos  types.Pos
    Trigger           types.ReactionTrigger
    FeatureInstanceID types.FeatureInstanceID
}

type IntentEndTurn struct {
    TargetActorID types.ActorID
}
```

The following intents exist but are used internally by `ActivationResult` / `ReactionResult`, not directly routed through `game.Route()`:

```go
type IntentEffect struct { ... }
type IntentDamage struct { ... }
type IntentCapabilities struct { ... }
type IntentFeatureGrant struct { ... }
```

Intents flow into `game.Route()`, which dispatches to the appropriate resolver in `internal/domain/resolve`. Resolvers return `[]events.Event`.

---

## What Is Missing

- **Spell intents** — no `IntentCast`; the spell resolver is not yet started.
- **More combat events** — no `SavingThrow`, `ConcentrationCheck`, or death save events yet.
- **Condition-specific events** — no events for individual condition application beyond `ApplyEffect`.

---

## Next Steps

- Add `IntentCast` when `resolve_spell.go` is implemented.
- Add `SavingThrow` event for spells and effects that call for saves.
