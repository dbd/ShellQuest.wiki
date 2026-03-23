# Effect

Package: `internal/domain/effect`

## Purpose

The effect package manages the lifecycle of conditions applied to actors: tracking duration, ticking toward expiry, and signaling which behavior features should be removed when an effect expires. Effects themselves are pure data — they never implement hook interfaces.

**Key invariants:**
- Effects never implement hook interfaces — features spawned by effects do.
- `Tick()` does not emit events — it returns expired effects and the caller produces events.
- Features spawned by an effect are linked by `EffectSrcID` — expiry removes them.

---

## Effect Lifecycle

Effects move through a fixed lifecycle:

```
ApplyEffect event
  → reduceApplyEffect
    → Manager.Add(effect)
    → FeatureTypeKeyForEffect(type) → spawn behavior feature via registry
    → Manager (feature) .Add(feature)

Each turn (via TickEffects domain event, emitted by ResolveEndTurnIntent):
  → reduceTickEffects
    → actor.tickEffects()
      → Manager (effect) .Tick() → returns []types.Effect (expired copies)
    → for each expired effect:
        → RemoveFeature where EffectSrcID matches (if FeatureInstanceID is set)
        → Remove effect directly
```

Expiry is handled inline in the `reduceTickEffects` reducer — no separate `ExpireEffect` events are emitted for the tick path.

---

## Manager (`manager.go`)

```go
type Manager interface {
    Add(effect *types.Effect)                              // pointer
    RemoveByIndex(index int)
    Remove(effectType types.EffectType) int                // by EffectType string, returns count removed
    RemoveByFeatureSource(source types.FeatureInstanceID) int  // by FeatureInstanceID, returns count removed
    RemoveByActorSource(source types.ActorID) int
    RemoveConcentration() int                              // returns count removed
    Has(effectType types.EffectType) bool
    Get(effectType types.EffectType) *types.Effect         // returns pointer
    GetAll(effectType types.EffectType) []*types.Effect    // returns pointer slice
    All() []*types.Effect                                  // returns pointer slice
    Count() int
    Tick() []types.Effect                                  // returns value copies of expired effects
    IsConcentrating() bool
    Extend(effectType types.EffectType, additionalDuration int) int
}
```

`Add` takes a pointer. `Remove` takes `EffectType` (not `int64`) and returns the count removed. `RemoveByFeatureSource` takes `types.FeatureInstanceID` (not `int64`). `Get`, `GetAll`, and `All` return pointers.

### Tick()

```go
func (m *manager) Tick() []types.Effect
```

`Tick()` decrements the duration counter on each effect. Effects that reach zero duration are removed from the manager and returned as value copies. The `reduceTickEffects` reducer receives this slice and handles feature cleanup and effect removal inline.

### RemoveByFeatureSource

```go
func (m *manager) RemoveByFeatureSource(source types.FeatureInstanceID) int
```

Removes all effects whose associated feature source matches the given `FeatureInstanceID`. Returns the count of effects removed.

### Concentration Tracking

```go
func (m *manager) IsConcentrating() bool
func (m *manager) RemoveConcentration() int
```

An actor can only concentrate on one effect at a time. `RemoveConcentration()` removes the current concentration effect and returns the count removed. This is called when a new concentration effect is applied or when the actor takes damage and fails a concentration check (check not yet implemented).

### Extend

```go
func (m *manager) Extend(effectType types.EffectType, additionalDuration int) int
```

Extends the duration of all effects matching the given `EffectType` by `additionalDuration` ticks. Returns the count of effects extended.

---

## FeatureTypeKeyForEffect (`feature.go`)

```go
func FeatureTypeKeyForEffect(t types.EffectType) (types.FeatureKey, bool)
```

This is the authoritative mapping from an effect type to the behavior feature key it spawns. It lives in the effect package because the effect package owns the effect→feature relationship.

The reducer (`reduceApplyEffect`) calls this function after adding the effect to determine whether a behavior feature needs to be created. If a mapping exists, the reducer constructs the feature via the state's `feature.Registry` and adds it to the actor.

Current mappings:
- `types.EffectRaging` → `types.FeatureRaging`

All other effect types currently have no feature mapping — they apply the condition data but spawn no behavior.

---

## Effects Never Implement Hook Interfaces

This invariant is enforced by design. The `types.Effect` struct is a plain value type with no methods beyond `Tick() bool`. There is no interface for effects to implement hooks.

Behavioral modifications come from **features** that are spawned in response to effects. The feature implements the hook. The effect tracks duration and owns the spawn/despawn lifecycle.

This separation means:
- Effect duration logic is in one place (effect manager).
- Behavioral logic is in one place (feature implementations).
- The two are connected only by `FeatureTypeKeyForEffect` and the `EffectSrcID` field on feature instances.

---

## Effects Influencing Rules Passively

Some effects influence rules-level queries (AC, movement speed, etc.) without going through hooks. For example, whether an actor is wearing armor affects AC. The `rules` package queries `actor.HasEffect(t)` directly for condition checks like Restrained, Prone, or Charmed. These are not hook dispatches — they are condition checks.

---

## What Is Missing

- **Most condition behaviors** — Charmed, Poisoned, Frightened, Restrained, etc. have no `FeatureTypeKeyForEffect` mapping and no corresponding feature implementations.
- **Concentration check** — no saving throw triggered when a concentrating actor takes damage.
- **Most conditions have no feature mapping** — only `EffectRaging` is mapped to a behavior feature.

---

## Next Steps

- Implement `FeatureTypeKeyForEffect` mappings for conditions like Charmed and Poisoned.
- Implement the corresponding passive features for those conditions.
- Add concentration check (Constitution saving throw) when a concentrating actor takes damage.
