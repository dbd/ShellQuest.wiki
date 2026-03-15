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
    Features feature.Registry   // behavior factory registry
    World    *world.World        // spatial state
}

func (s *State) Actor(id types.ActorID) (*Actor, bool)
```

`Features` is the behavior registry — it holds factories for constructing feature instances by key. It is initialized once in `NewState` and does not change at runtime.

`World` is authoritative spatial state — actor positions are tracked here, not on the `Actor` struct.

### Actor Struct (`actor.go`)

Exported read accessors:

```go
func (a *Actor) ID() types.ActorID
func (a *Actor) HP() int
func (a *Actor) MaxHP() int
func (a *Actor) IsDead() bool
func (a *Actor) HasFeature(key types.FeatureKey) bool
func (a *Actor) HasEffect(t types.EffectType) bool
func (a *Actor) Features() feature.Manager
func (a *Actor) Effects() effect.Manager
func (a *Actor) Stats() types.Stats
func (a *Actor) Movement() types.DistanceTiles
func (a *Actor) TurnBudget() types.TurnBudget
func (a *Actor) Inventory() []items.Item
func (a *Actor) Equipment() map[slot]items.Item
func (a *Actor) EquippedWeapon() (items.Weapon, bool)
```

All mutation methods are **unexported**:

```go
func (a *Actor) applyDamage(amount int)
func (a *Actor) addFeature(f feature.Feature)
func (a *Actor) removeFeature(id types.FeatureInstanceID)
func (a *Actor) addEffect(e types.Effect)
func (a *Actor) removeEffect(id int64)
func (a *Actor) tickEffects() []types.Effect
func (a *Actor) useAction()
func (a *Actor) useAttack()
func (a *Actor) useBonusAction()
func (a *Actor) useReaction()
func (a *Actor) useMovement(d types.DistanceTiles)
```

Unexported mutation methods enforce the invariant: only code inside the `state` package can change actor state. External callers must send events through the pipeline, which drives reducers, which call these methods.

### Factory (`factory.go`, `actor_factory.go`, `state_factory.go`)

```go
type Factory struct{}

type StateConfig struct { ... }
type ActorConfig struct { ... }

func (f Factory) NewState(cfg StateConfig) *State
func (f Factory) NewActor(cfg ActorConfig) *Actor
```

`NewState` initializes `State.Features` by calling `featureclass.RegisterAll` and `featureeffects.RegisterAll`. This means every new game starts with the full behavior registry populated.

`NewActor` builds an `Actor` from config — stats, HP, class instances, starting inventory.

---

## Reducer Architecture (`reduce.go` and reduce_*.go)

The top-level `Reduce` function dispatches on event type:

```go
func Reduce(s *State, e events.Event) {
    switch e := e.(type) {
    case events.DealDamage:      reduceDealDamage(s, e)
    case events.ApplyEffect:     reduceApplyEffect(s, e)
    case events.ExpireEffect:    reduceExpireEffect(s, e)
    case events.GrantFeature:    reduceGrantFeature(s, e)
    case events.RemoveFeature:   reduceRemoveFeature(s, e)
    case events.ActivateFeature: reduceActivateFeature(s, e)
    case events.ActorDied:       reduceActorDied(s, e)
    case events.HitPointsChanged: ...
    case events.EquipItem:       reduceEquipItem(s, e)
    case events.UnequipItem:     reduceUnequipItem(s, e)
    case events.Move:            reduceMoveActor(s, e)
    case events.TurnStarted:     reduceTurnStarted(s, e)
    case events.TurnEnded:       ...
    case events.TurnBudgetSpent: reduceTurnBudgetSpent(s, e)
    }
}
```

### reduceApplyEffect — Effect → Feature Bootstrap

This is the most important reducer. When an `ApplyEffect` event arrives:

1. `addEffect` adds the `types.Effect` to the actor's `EffectManager`.
2. Consults `effect.FeatureTypeKeyForEffect(effectType)` to find the corresponding behavior feature key.
3. If a mapping exists, constructs a feature via `State.Features.NewWithParams(key, ...)`.
4. Calls `addFeature` to add it to the actor's `FeatureManager` and rebuild caches.

This is how `EffectRaging → FeatureRaging` bootstrap works: applying the Raging effect automatically spawns the Raging feature that implements `ModifyIncomingDamage`, `ModifyAttackingDamage`, and `Dispel`.

### reduceActivateFeature — Use() Dispatch

```go
func reduceActivateFeature(s *State, e events.ActivateFeature) {
    actor := s.Actor(e.TargetID)
    // find feature by ID in actor's Activatables cache
    f := actor.Features().FindActivatable(e.FeatureInstanceID)
    f.Use()  // the one place Activate side-effects are applied
}
```

`Use()` is the only place `Activatable.Use()` is called. The `Activate` method itself is pure — it returns `ActivationResult` without mutating state. The resolver emits the `ActivateFeature` event, the reducer finds the feature and calls `Use()`.

### reduceGrantFeature — Level-Up Grants

`reduceGrantFeature` is a TODO. It is needed for level-up grants (granting a class feature to an actor). Effect-spawned features bypass this via `reduceApplyEffect`. This is the key missing piece for progression.

### reduceTurnStarted

Resets `TurnBudget` on the actor — `ActionsUsed`, `AttacksUsed`, `BonusActionUsed`, `ReactionUsed`, `MovementUsed` all reset to zero. This ensures per-turn economy starts clean.

### reduceTurnBudgetSpent

Dispatches to the appropriate `use*` method based on `event.Cost`:
- `CostAction` → `useAction()`
- `CostAttack` → `useAttack()`
- `CostBonusAction` → `useBonusAction()`
- `CostReaction` → `useReaction()`
- `CostMovement` → `useMovement(event.Distance)`

### reduceMoveActor

Calls `state.World.MoveActor(actorID, from, to)` — spatial position is updated on the world, not on the actor struct.

---

## FeatureManager and EffectManager

Both follow the Manager interface pattern: a backing slice (`All []Feature` or `All []Effect`) plus pre-indexed hook caches.

**Feature Manager caches** are rebuilt on every `Add` or `Remove` call (`Rebuild()`). The caches index features by the hook interfaces they implement (e.g., `OnHit []OnHit`, `ModifyDamage []ModifyDamage`). This avoids per-hook type assertion overhead during dispatch.

**Caches are never serialized.** On save/load, only the `All` slice is persisted. Caches are reconstructed by calling `Add` for each feature in the slice, which triggers `Rebuild()`.

---

## Save / Load

The state is designed for snapshot serialization:
- All fields are simple types (no interfaces in the serialized form).
- Keys are stored, not specs — specs are re-looked-up from registries on load.
- `UsedThisTurn` and similar per-turn state reset via events at turn boundaries, not at load time.
- Caches (`FeatureManager` hook caches, `EffectManager` lifecycle caches) are rebuilt from `All` slices after deserialization.

No save/load adapter exists yet — this describes the intended design.

---

## What Is Missing

- **`reduceGrantFeature`** — needed for level-up; currently a stub.
- **Save/load adapters** — `internal/adapters/` package not started.
- **`HitPointsChanged` reducer** — exists but may need wiring to `ActorDied` detection.

---

## Next Steps

- Implement `reduceGrantFeature` for level-up feature grants.
- Implement save/load adapters (JSON or binary snapshot of State).
- Wire `ActorDied` check after `reduceDealDamage` if not already automatic.
