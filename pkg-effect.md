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

The effect manager maintains the `All []*types.Effect` slice and exposes query and mutation methods. Key operations:

- **Add** — appends an effect pointer; effects with `Concentration: true` first call `RemoveConcentration()`.
- **Remove / RemoveByFeatureSource / RemoveByActorSource / RemoveConcentration** — various removal variants; all return the count removed.
- **Has / Get / GetAll** — query by `EffectType`; `Get` and `GetAll` return pointers into the slice.
- **Tick** — decrements duration on each effect; returns value copies of those that expired and removes them from the slice.
- **Extend** — increases duration for all effects of a given type by a fixed amount.
- **IsConcentrating** — true if any effect has the concentration flag.

---

## FeatureTypeKeyForEffect (`feature.go`)

`FeatureTypeKeyForEffect(t types.EffectType) (types.FeatureKey, bool)` is the authoritative mapping from an effect type to the behavior feature key it spawns. The reducer calls this after adding an effect to determine whether a feature needs to be created.

Current mappings:
- `types.EffectRaging` → `types.FeatureRaging`

All other effect types have no feature mapping — they apply the condition data but spawn no behavior feature.

---

## Effects Never Implement Hook Interfaces

The `types.Effect` struct is a plain value type with no hook methods. Behavioral modifications come from features spawned in response to effects — the feature implements the hook, the effect tracks duration and owns the spawn/despawn lifecycle. The two are connected only by `FeatureTypeKeyForEffect` and the `EffectSrcID` field on feature instances.

---

## Effects Influencing Rules Passively

Some effects influence rules-level queries without going through hooks. For example, the `rules` package queries `actor.HasEffect(t)` directly for condition checks like Restrained, Prone, or Charmed — these are condition checks, not hook dispatches.

---

## What Is Missing

- **Most condition behaviors** — Charmed, Poisoned, Frightened, Restrained, etc. have no `FeatureTypeKeyForEffect` mapping and no corresponding feature implementations.
- **Concentration check** — no saving throw triggered when a concentrating actor takes damage.

---

## Next Steps

- Implement `FeatureTypeKeyForEffect` mappings for conditions like Charmed and Poisoned.
- Implement the corresponding passive features for those conditions.
- Add concentration check (Constitution saving throw) when a concentrating actor takes damage.
