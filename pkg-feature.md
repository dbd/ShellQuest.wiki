# Feature

Package: `internal/domain/feature` (including `class/` and `effects/` subdirectories)

## Purpose

Features implement all behavioral modifications — damage bonuses, AC modifiers, activated abilities. They are the concrete hook implementations. Features are never applied directly; they are spawned by reducers in response to events (`GrantFeature`, `ApplyEffect`).

**Key invariants:**
- Features implement hook interfaces from `internal/domain/hooks`.
- Features never implement effect lifecycle — that belongs to `internal/domain/effect`.
- Effects never implement hook interfaces — only features do.
- The `Activate` method on `Activatable` features must be pure.

---

## Feature Interface (`feature.go`)

```go
type Feature interface {
    Type()     types.FeatureKey
    ID()       types.FeatureInstanceID
    Name()     string
    Priority() int
}
```

All features implement this base interface. Hook interfaces are additional — a feature implements the hooks relevant to it. The manager discovers which hooks a feature implements via type assertions during `Rebuild()`.

`Priority()` determines dispatch order when multiple features implement the same hook. Higher priority features are called first.

---

## Manager (`manager.go`)

```go
type Manager interface {
    Add(f Feature)
    Remove(id types.FeatureInstanceID)
    Has(key types.FeatureKey) bool
    Get(key types.FeatureKey) (Feature, bool)
    All() []Feature
    // hook cache accessors:
    OnHit()                  []hooks.OnHit
    BeforeAttack()           []hooks.BeforeAttack
    ModifyDamage()           []hooks.ModifyDamage
    ModifyIncomingDamage()   []hooks.ModifyIncomingDamage
    ModifyAttackingDamage()  []hooks.ModifyAttackingDamage
    OnTurnStart()            []hooks.OnTurnStart
    OnTurnEnd()              []hooks.OnTurnEnd
    Activatables()           []hooks.Activatable
    // ... and so on for all hook types
}
```

The manager struct holds:
- `All []Feature` — the canonical list, the only part that is serialized.
- Pre-indexed hook caches — slices of features cast to their hook interfaces, rebuilt on every `Add` or `Remove`.

### Rebuild Pattern

```
Add(f) → append to All → Rebuild()
Remove(id) → filter All → Rebuild()

Rebuild() → for each f in All:
    if f implements OnHit     → append to onHitCache
    if f implements BeforeAttack → append to beforeAttackCache
    ... etc
```

Caches are derived state. They are never serialized. On load, calling `Add` for each feature in the `All` slice reconstructs them.

---

## Registry (`registry.go`)

```go
type Registry struct {
    factories map[types.FeatureKey]FactoryFunc
}

type FactoryFunc func(params FeatureParams) Feature

func (r *Registry) Register(key types.FeatureKey, fn FactoryFunc)
func (r *Registry) NewWithParams(key types.FeatureKey, params FeatureParams) (Feature, bool)
```

The registry maps feature keys to factory functions. When `reduceApplyEffect` needs to spawn a behavior feature (e.g., `FeatureRaging`), it calls `state.Features.NewWithParams(key, params)`. This decouples the reducer from concrete feature types.

---

## Built-in Equipment Features

### Armor Feature (`armor.go`)

A passive feature that contributes to AC calculation. Added when armor is equipped; removed when unequipped. Reads from the equipped armor's properties to compute AC contribution.

### Weapon Feature (`weapon.go`)

A passive feature associated with the equipped weapon. Provides access to weapon damage dice and damage type for the attack resolver.

---

## Class Features (`class/`)

### Rage (`class/rage.go`)

```go
type Rage struct {
    id        types.FeatureInstanceID
    usesMax   int
    usesLeft  int
}

func (r *Rage) Type() types.FeatureKey   { return types.FeatureRage }
func (r *Rage) Cost() types.ActionCost   { return types.CostBonusAction }

func (r *Rage) CanActivate(ctx hooks.ActivationCtx) (bool, string) {
    // returns false if usesLeft == 0 or already raging (has EffectRaging)
}

func (r *Rage) Activate(ctx hooks.ActivationCtx) hooks.ActivationResult {
    // pure — returns ActivationResult{
    //   Cost: CostBonusAction,
    //   ApplyEffects: []types.EffectType{types.EffectRaging},
    // }
}

func (r *Rage) Use() {
    r.usesLeft--  // called by reduceActivateFeature, not by Activate
}
```

`Activate` is pure. It declares what should happen (`ApplyEffects: [EffectRaging]`). The resolver emits `TurnBudgetSpent{CostBonusAction}`, `ActivateFeature`, and `ApplyEffect{EffectRaging}`. The reducers apply each event in order.

### Registration (`class/register.go`)

```go
func RegisterAll(r *feature.Registry) {
    r.Register(types.FeatureRage, func(p feature.FeatureParams) feature.Feature {
        return NewRage(p)
    })
}
```

Called by `state_factory.go` during `NewState`.

---

## Effect Features (`effects/`)

### Raging (`effects/raging.go`)

The Raging feature is spawned automatically when `EffectRaging` is applied. It is passive — no activation. It implements three hooks:

```go
func (r *Raging) ModifyIncomingDamage(ctx hooks.DamageCtx) hooks.DamageCtx {
    // halves damage for Bludgeoning, Piercing, Slashing
}

func (r *Raging) ModifyAttackingDamage(ctx hooks.DamageCtx) hooks.DamageCtx {
    // adds rage damage bonus based on barbarian level
}

func (r *Raging) Dispel(ctx hooks.DispelResult) []events.Event {
    // checks if actor attacked or was attacked this turn
    // if not: returns ExpireEffect event to end the rage
}
```

`Dispel` is the enforcement mechanism for rage's "must attack or be attacked each turn" rule. It is called by `OnTurnEnd` dispatch — but that dispatch is not yet wired in the game server.

### Registration (`effects/register.go`)

```go
func RegisterAll(r *feature.Registry) {
    r.Register(types.FeatureRaging, func(p feature.FeatureParams) feature.Feature {
        return NewRaging(p)
    })
}
```

---

## Species Features (`feature/species/`)

This directory exists but contains no files. It is the planned location for racial/species features (e.g., Darkvision, Lucky, Fey Ancestry).

---

## What Is Missing

- **Species features** — `feature/species/` is empty; no racial features implemented.
- **Most class features** — only Rage is implemented; Second Wind, Action Surge, Reckless Attack, etc. are not.
- **Reaction features** — Shield, Opportunity Attack, Counterspell are not implemented.
- **Raging dispel wiring** — `Raging.Dispel()` exists but `OnTurnEnd` is not dispatched by the game server turn loop.
- **Sneak Attack** — not started.

---

## Next Steps

- Wire `OnTurnEnd` dispatch in the game server so `Raging.Dispel()` is called.
- Implement `Reckless Attack` (grants advantage on melee attacks, grants enemies advantage until next turn).
- Implement `Second Wind` (bonus action heal).
- Add species features directory population (Darkvision as first species feature).
