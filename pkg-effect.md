# Effect

Package: `internal/domain/effect`

## Purpose

The effect package manages the lifecycle of conditions applied to actors: tracking duration, ticking toward expiry, and signaling which behavior features should be removed when an effect expires. Effects themselves are pure data — they never implement hook interfaces.

**Key invariants:**
- Effects never implement hook interfaces — features spawned by effects do.
- `Tick()` does not emit events — it returns expired effects and the caller produces events.
- Features spawned by an effect are linked by `EffectSrcID` — expiry removes them automatically.

---

## Effect Lifecycle

```
ApplyEffect event
  → reduceApplyEffect
    → Manager.Add(effect)
    → FeatureTypeKeyForEffect(type) → spawn behavior feature via registry
    → feature.Manager.Add(feature)

Each turn (via TickEffects domain event, emitted by ResolveEndTurnIntent):
  → reduceTickEffects
    → actor.tickEffects()
      → effect.Manager.Tick() → returns []types.Effect (expired copies)
    → for each expired effect:
        → RemoveFeature where EffectSrcID matches (if FeatureInstanceID is set)
        → Remove effect directly
```

Expiry is handled inline in `reduceTickEffects` — no separate `ExpireEffect` events are emitted for the tick path.

---

## Manager (`manager.go`)

The effect manager maintains the `All []*types.Effect` slice and exposes query and mutation methods:

- **Add** — appends an effect pointer; concentration effects first call `RemoveConcentration()`.
- **Remove / RemoveByFeatureSource / RemoveByActorSource / RemoveConcentration** — various removal variants; all return the count removed.
- **Has / Get / GetAll** — query by `EffectType`.
- **Tick** — decrements duration on each effect; returns value copies of expired effects and removes them from the slice.
- **Extend** — increases duration for all effects of a given type.
- **IsConcentrating** — true if any effect has the concentration flag.

---

## FeatureTypeKeyForEffect (`feature.go`)

`FeatureTypeKeyForEffect(t types.EffectType) (types.FeatureKey, bool)` is the authoritative mapping from an effect type to the behavior feature key it spawns. The reducer calls this after adding an effect.

Current mappings:
- `EffectRaging` → `FeatureRaging` — grants damage bonus and bludgeoning/piercing/slashing resistance
- `EffectRecklessAttacking` → `FeatureRecklessAttacking` — sets advantage on the actor's attack rolls
- `EffectConcentrating` → `FeatureConcentrating` — handles Constitution saving throws when the concentrating actor takes damage

All other effect types have no feature mapping — they apply condition data but spawn no behavior feature.

---

## Effects Never Implement Hook Interfaces

`types.Effect` is a plain value type with no hook methods. Behavioral modifications come exclusively from features spawned in response to effects. The two are connected only by `FeatureTypeKeyForEffect` and the `EffectSrcID` field on the spawned feature instance. Cross-referencing is done entirely by ID — never by holding references to objects.

---

## Effects Influencing Rules Passively

Some effects influence rules-level queries without going through hooks. The `rules` package queries `actor.HasEffect(t)` directly for condition checks like Restrained, Prone, or Charmed — these are condition checks, not hook dispatches.

---

## What Is Missing

- **Most condition behaviors** — Charmed, Poisoned, Frightened, Restrained, etc. have no `FeatureTypeKeyForEffect` mapping and no corresponding feature implementations.
- **Starting concentration** — casting a spell never applies `EffectConcentrating` or allocates a `CastInstanceID` yet, so concentration only exists when something applies the effect directly. Once it exists, the damage save (`rollDamage`), death and Incapacitated end it (see [Feature](pkg-feature)).

---

## Next Steps

- Add `FeatureTypeKeyForEffect` mappings for conditions like Charmed and Poisoned.
- Wire concentration check dispatch in the damage pipeline.
