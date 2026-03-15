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

Each turn:
  → Manager (effect) .Tick() → returns []types.Effect (expired)
  → caller emits ExpireEffect + RemoveFeature events for each

ExpireEffect event
  → reduceExpireEffect
    → Manager.Remove(effectID)
    → RemoveByFeatureSource(effectID) on feature manager
```

---

## Manager (`manager.go`)

```go
type Manager interface {
    Add(e types.Effect)
    Remove(id int64)
    RemoveByIndex(i int)
    RemoveByFeatureSource(effectID int64)
    RemoveByActorSource(actorID types.ActorID)
    RemoveConcentration()
    Has(t types.EffectType) bool
    Get(t types.EffectType) (types.Effect, bool)
    GetAll(t types.EffectType) []types.Effect
    All() []types.Effect
    Count() int
    Tick() []types.Effect  // returns expired effects
    IsConcentrating() bool
    Extend(id int64, ticks int)
}
```

### Tick()

```go
func (m *manager) Tick() []types.Effect
```

`Tick()` decrements the duration counter on each effect. Effects that reach zero duration are removed from the manager and returned as a slice of copies. The **caller** — the game server's turn loop — receives this slice and is responsible for emitting:
- `ExpireEffect{TargetID, EffectInstanceID}` for each expired effect.
- `RemoveFeature{TargetID, FeatureInstanceID}` for each feature whose `EffectSrcID` matches the expired effect.

This separation keeps `Tick()` pure — it mutates the manager's internal state but produces no events itself.

**This loop is not yet wired in the game server.** Effects do not currently expire.

### RemoveByFeatureSource

```go
func (m *manager) RemoveByFeatureSource(effectID int64)
```

Removes all features from the feature manager whose `EffectSrcID` matches the expired effect's ID. This is how feature cleanup is linked to effect expiry — no explicit list of "features spawned by this effect" needs to be maintained.

### Concentration Tracking

```go
func (m *manager) IsConcentrating() bool
func (m *manager) RemoveConcentration()
```

An actor can only concentrate on one effect at a time. `RemoveConcentration()` removes the current concentration effect. This is called when a new concentration effect is applied or when the actor takes damage and fails a concentration check (check not yet implemented).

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

- **Effect expiry loop** — `effect.Manager.Tick()` is not called in the game server turn loop; effects never expire.
- **Most condition behaviors** — Charmed, Poisoned, Frightened, Restrained, etc. have no `FeatureTypeKeyForEffect` mapping and no corresponding feature implementations.
- **Concentration check** — no saving throw triggered when a concentrating actor takes damage.
- **`RemoveByFeatureSource`** — this method exists on the effect Manager but the wiring from effect expiry → feature cleanup is not implemented in the game server.

---

## Next Steps

- Wire `game.TickEffects()` into the game server turn loop to call `actor.Effects().Tick()` and emit `ExpireEffect` + `RemoveFeature` events.
- Implement `FeatureTypeKeyForEffect` mappings for conditions like Charmed and Poisoned.
- Implement the corresponding passive features for those conditions.
- Add concentration check (Constitution saving throw) when a concentrating actor takes damage.
