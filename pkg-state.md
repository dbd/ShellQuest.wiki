# State

Package: `internal/domain/state`

## Purpose

The state package owns the authoritative in-memory representation of a game instance. All mutation flows through `Reduce(state, event)` — nothing outside this package calls mutation methods on `Actor` directly.

---

## Architecture

### State Struct (`state.go`)

```go
type State struct {
    Actors   map[types.ActorID]*Actor
    Features feature.Registry    // feature factory registry; initialized at NewState
    World    *world.World         // spatial state; actor positions tracked here
    Sink     trace.Sink           // observability sink injected by game
}

func (s *State) Actor(id types.ActorID) (*Actor, bool)
func (s *State) AddActor(a *Actor) error
```

`Features` is the behavior registry — it holds factories for constructing feature instances by key. It is initialized once in `NewState` and does not change at runtime.

`World` is authoritative spatial state — actor positions are tracked here, not on the `Actor` struct.

`Sink` is the observability sink. Reducers emit trace events through it (e.g., `TurnStartedEvent`).

### Actor Struct (`actor.go`)

Exported read accessors:

```go
func (a *Actor) ID() types.ActorID
func (a *Actor) Name() string
func (a *Actor) HP() int
func (a *Actor) MaxHP() int
func (a *Actor) IsDead() bool
func (a *Actor) HasFeature(f types.FeatureInstanceID) bool  // by instance ID, not key
func (a *Actor) HasEffect(e types.EffectType) bool
func (a *Actor) Features() []feature.Feature               // returns All() slice
func (a *Actor) Effects() []*types.Effect                  // returns All() slice
func (a *Actor) Stats() types.Stats
func (a *Actor) Movement() types.DistanceFeet              // feet, not tiles
func (a *Actor) TurnBudget() types.TurnBudget
func (a *Actor) Equipment() types.ActorEquipment
func (a *Actor) Inventory() types.Inventory
func (a *Actor) EquippedArmor() items.Armor                // returns nil if not equipped
func (a *Actor) EquippedWeapon() items.Weapon              // returns nil if not equipped
func (a *Actor) ClassLevel(class types.ClassKey) int
func (a *Actor) SpellSlotsRemaining() [10]int
```

Hook delegation methods — each delegates to the corresponding method on the internal `feature.Manager`:

```go
func (a *Actor) BeforeAttackHooks() []hooks.BeforeAttack
func (a *Actor) OnHitHooks() []hooks.OnHit
func (a *Actor) BeforeDamageHooks() []hooks.BeforeDamage
func (a *Actor) AfterDamageHooks() []hooks.AfterDamage
func (a *Actor) ModifyAttackingDamageHooks() []hooks.ModifyAttackingDamage
func (a *Actor) ModifyIncomingDamageHooks() []hooks.ModifyIncomingDamage
func (a *Actor) BeforeActionHooks() []hooks.BeforeAction
func (a *Actor) AfterActionHooks() []hooks.AfterAction
func (a *Actor) OnTurnStartHooks() []hooks.OnTurnStart
func (a *Actor) OnTurnEndHooks() []hooks.OnTurnEnd
func (a *Actor) ModifyTurnBudgetHooks() []hooks.ModifyTurnBudget
func (a *Actor) BeforeTargetHooks() []hooks.BeforeTarget
func (a *Actor) ActivatablesHooks() []hooks.Activatable
func (a *Actor) ReactionHooks() []hooks.Reaction
func (a *Actor) BeforeRollHooks() []hooks.BeforeRoll
func (a *Actor) ModifyRollHooks() []hooks.ModifyRoll
func (a *Actor) AfterRollHooks() []hooks.AfterRoll
```

Unexported mutation methods — only callable from within the `state` package:

```go
func (a *Actor) applyDamage(amount int)
func (a *Actor) addFeature(f feature.Feature)
func (a *Actor) removeFeature(f types.FeatureInstanceID) bool   // returns bool
func (a *Actor) addEffect(e types.Effect)                       // value, not pointer
func (a *Actor) removeEffect(e types.EffectType) int            // by EffectType, returns count removed
func (a *Actor) tickEffects() []types.Effect                    // returns expired effects
func (a *Actor) useAction()
func (a *Actor) useAttack()
func (a *Actor) useBonusAction()
func (a *Actor) useReaction()
func (a *Actor) useMovement(distance types.DistanceTiles)
```

Unexported mutation methods enforce the invariant: only code inside the `state` package can change actor state. External callers must send events through the pipeline, which drives reducers, which call these methods.

### class.go

```go
type ClassProgress struct {
    Class types.ClassKey
    Level int
}
```

Actor tracks a `map[types.ClassKey]ClassProgress` for multiclassing support.

### Factory (`factory.go`, `actor_factory.go`, `state_factory.go`)

```go
func (f Factory) NewState(cfg StateConfig) *State
func (f Factory) NewActor(cfg ActorConfig) *Actor
```

`NewState` initializes `State.Features` and sets up the `World` and `Sink`. `NewActor` builds an `Actor` from config — stats, HP, class levels, starting inventory.

---

## Reducer Architecture (`reduce.go` and `reduce_*.go`)

The top-level `Reduce` function dispatches on event type:

```go
func Reduce(s *State, e events.Event) {
    switch ev := e.(type) {
    case events.DealDamage:       reduceDealDamage(s, ev)
    case events.ActorDied:        reduceActorDied(s, ev)
    case events.HitPointsChanged: reduceHitPointsChanged(s, ev)
    case events.ApplyEffect:      reduceApplyEffect(s, ev)
    case events.ExpireEffect:     reduceExpireEffect(s, ev)
    case events.TickEffects:      reduceTickEffects(s, ev)
    case events.GrantFeature:     reduceGrantFeature(s, ev)
    case events.RemoveFeature:    reduceRemoveFeature(s, ev)
    case events.ActivateFeature:  reduceActivateFeature(s, ev)
    case events.TurnStarted:      reduceTurnStarted(s, ev)
    case events.TurnEnded:        reduceTurnEnded(s, ev)
    case events.TurnBudgetSpent:  reduceTurnBudgetSpent(s, ev)
    case events.EquipItem:        reduceEquipItem(s, ev)
    case events.UnequipItem:      reduceUnequipItem(s, ev)
    case events.DisposeItem:      reduceDisposeItem(s, ev)
    case events.GrantItem:        reduceGrantItem(s, ev)
    case events.Move:             reduceMove(s, ev)
    // events.Negate, events.Attack: no-op (not dispatched)
    }
}
```

### reduceApplyEffect — Effect → Feature Bootstrap

This is the most important reducer. When an `ApplyEffect` event arrives:

1. Constructs a `types.Effect` value with `Type`, `ActorSourceID`, and `FeatureSourceID` from the event.
2. Consults `effect.FeatureTypeKeyForEffect(ev.EffectType)` to find the corresponding behavior feature key.
3. If a mapping exists, constructs a feature via `s.Features.NewWithParams(featureKey, types.NewFeatureInstanceID(), nil, feature.Ctx{OwnerID: ev.TargetID})`.
4. Calls `a.addFeature(feature)` and sets `eff.FeatureInstanceID = feature.ID()`.
5. Calls `a.addEffect(eff)`.

This is how `EffectRaging → FeatureRaging` bootstrap works: applying the Raging effect automatically spawns the Raging feature that implements `ModifyIncomingDamage`, `ModifyAttackingDamage`, and `Dispel`.

### reduceTickEffects — Effect Expiry

```go
func reduceTickEffects(s *State, ev events.TickEffects) {
    exps := a.tickEffects()  // returns expired effects
    for _, exp := range exps {
        if exp.FeatureInstanceID >= types.InvalidFeatureInstanceID {
            a.removeFeature(exp.FeatureInstanceID)
        }
        a.removeEffect(exp.Type)
    }
}
```

Effect expiry is wired via the `TickEffects` domain event. `tickEffects()` advances durations and returns a slice of effects whose duration has reached zero. For each expired effect that has an associated feature (i.e., `FeatureInstanceID >= types.InvalidFeatureInstanceID`), the feature is also removed.

### reduceActivateFeature — Use() Dispatch

```go
func reduceActivateFeature(s *State, ev events.ActivateFeature) {
    for _, f := range a.ActivatablesHooks() {
        if f.ID() == ev.InstanceID {
            f.Use()
            break
        }
    }
}
```

`Use()` is the only place `Activatable.Use()` is called. The `Activate` method itself is pure — it returns `ActivationResult` without mutating state. The resolver emits the `ActivateFeature` event, the reducer finds the feature by iterating `ActivatablesHooks()` and calls `Use()`.

### reduceGrantFeature — Level-Up Grants

`reduceGrantFeature` is a TODO stub. It is needed for level-up grants (granting a class feature to an actor). Effect-spawned features bypass this via `reduceApplyEffect`.

### reduceCombat (`reduce_combat.go`)

- `reduceDealDamage`: calls `a.applyDamage(ev.Amount)` on the defender.
- `reduceActorDied`: no-op — `IsDead()` derives from `hp <= 0`, nothing to store.
- `reduceHitPointsChanged`: no-op — hp is authoritative via `DealDamage`/heal events; this event is informational.

### reduceTurnStarted

Resets `actionEconomy` to a zero `types.TurnBudget{}` on the actor. Emits a `TurnStartedEvent` trace event via `s.Sink`.

### reduceTurnEnded

Emits a trace event via `s.Sink`. No actor state changes currently.

### reduceTurnBudgetSpent

Dispatches to the appropriate `use*` method based on `ev.Cost`:
- `CostAction` → `useAction()`
- `CostBonusAction` → `useBonusAction()`
- `CostAttack` → `useAttack()`
- `CostReaction` → `useReaction()`
- `CostMovement` → `useMovement(ev.Distance)`

### reduceMove (`reduce_move.go`)

Calls `s.World.PlaceActor(ev.TargetActorID, ev.TargetPos)` — spatial position is updated on the world, not on the actor struct. Emits a trace event with from/to coordinates.

### reduceEquipItem / reduceUnequipItem (`reduce_item.go`)

- `reduceEquipItem`: looks up the item in the actor's inventory, type-asserts to `items.Equipable`, then for weapons constructs a `feature.NewWeapon` feature (or `feature.NewArmor` for armor), calls `a.addFeature`, stores the granted feature ID on the equipment, and sets `a.equipment.Weapon` or `a.equipment.Armor`.
- `reduceUnequipItem`: finds the equipment's granted feature, calls `a.removeFeature`, clears the granted feature ID, and nils the equipment slot.

---

## Trace Events (`events.go`)

The state package defines one typed trace event:

```go
type TurnStartedEvent struct {
    trace.EventRaw
    Actor types.ActorID
}
```

Emitted by `reduceTurnStarted` through `s.Sink`. Implements `trace.Event` and sets `SendToBridge() bool` to `true`.

---

## FeatureManager and EffectManager

Both follow the Manager pattern: a backing slice plus pre-indexed hook caches.

**Feature Manager caches** are rebuilt on every `Add` or `Remove` call. The caches index features by the hook interfaces they implement (e.g., `OnHitHooks []hooks.OnHit`, `ModifyAttackingDamageHooks []hooks.ModifyAttackingDamage`). This avoids per-hook type assertion overhead during dispatch.

**Caches are never serialized.** On save/load, only the `All` slice is persisted. Caches are reconstructed by calling `Add` for each feature in the slice, which triggers a rebuild.

---

## Save / Load

The state is designed for snapshot serialization:
- All fields are simple types (no interfaces in the serialized form).
- Keys are stored, not specs — specs are re-looked-up from registries on load.
- `UsedThisTurn` and similar per-turn state reset via events at turn boundaries, not at load time.
- Caches (`feature.Manager` hook caches, `effect.Manager` lifecycle caches) are rebuilt from `All` slices after deserialization.

No save/load adapter exists yet — this describes the intended design.

---

## What Is Missing

- **`reduceGrantFeature`** — needed for level-up; currently a stub (TODO comment in source).
- **Save/load adapters** — `internal/adapters/` package not started.

---

## Next Steps

- Implement `reduceGrantFeature` for level-up feature grants.
- Implement save/load adapters (JSON or binary snapshot of State).
- Wire `ActorDied` check after `reduceDealDamage` if not already automatic.
