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
    Remove(id types.FeatureInstanceID) bool   // returns bool
    Has(id types.FeatureInstanceID) bool      // takes FeatureInstanceID
    Get(id types.FeatureInstanceID) (Feature, bool)  // takes FeatureInstanceID
    Rebuild()
    All() []Feature
    // action
    BeforeActionHooks() []hooks.BeforeAction
    AfterActionHooks() []hooks.AfterAction
    // attack
    BeforeAttackHooks() []hooks.BeforeAttack
    OnHitHooks() []hooks.OnHit
    ModifyAttackingDamageHooks() []hooks.ModifyAttackingDamage
    ModifyIncomingDamageHooks() []hooks.ModifyIncomingDamage
    BeforeDamageHooks() []hooks.BeforeDamage
    AfterDamageHooks() []hooks.AfterDamage
    // turn
    OnTurnStartHooks() []hooks.OnTurnStart
    OnTurnEndHooks() []hooks.OnTurnEnd
    ModifyTurnBudgetHooks() []hooks.ModifyTurnBudget
    // targeting / activation / reaction
    BeforeTargetHooks() []hooks.BeforeTarget
    ActivatablesHooks() []hooks.Activatable
    ReactionHooks() []hooks.Reaction
    // roll
    BeforeRollHooks() []hooks.BeforeRoll
    ModifyRollHooks() []hooks.ModifyRoll
    AfterRollHooks() []hooks.AfterRoll
}
```

All hook getter methods are named `XxxHooks()`. `Has` and `Get` take `FeatureInstanceID`, not `FeatureKey`.

The manager struct holds:
- `All []Feature` — the canonical list, the only part that is serialized.
- Pre-indexed hook caches — slices of features cast to their hook interfaces, rebuilt on every `Add` or `Remove`.

### Rebuild Pattern

```
Add(f) → append to All → Rebuild()
Remove(id) → filter All → Rebuild()

Rebuild() → for each f in All:
    if f implements OnHit          → append to onHitCache
    if f implements BeforeAttack   → append to beforeAttackCache
    ... etc
```

Caches are derived state. They are never serialized. On load, calling `Add` for each feature in the `All` slice reconstructs them.

---

## Registry (`registry.go`)

```go
type Registry struct { ... }
type GrantSpec struct { Type types.FeatureKey; Params map[string]any; Unique bool }
type Ctx struct { OwnerID types.ActorID }
type Factory func(id types.FeatureInstanceID, params map[string]any, ctx Ctx) (Feature, error)

func NewRegistry() *Registry
func (r *Registry) RegisterFactory(t types.FeatureKey, f Factory) error
func (r *Registry) NewWithParams(t types.FeatureKey, id types.FeatureInstanceID, params map[string]any, ctx Ctx) (Feature, error)
```

The factory signature takes `(id types.FeatureInstanceID, params map[string]any, ctx Ctx)`. When `reduceApplyEffect` needs to spawn a behavior feature (e.g., `FeatureRaging`), it calls `registry.NewWithParams(...)`. This decouples the reducer from concrete feature types.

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
    id       types.FeatureInstanceID
    classKey types.ClassKey
    used     int    // how many times used this rest
    uses     int    // how many uses available (set by OnRest)
}

func (f *Rage) Type() types.FeatureKey        { return types.FeatureRage }
func (f *Rage) ID() types.FeatureInstanceID   { return f.id }
func (f *Rage) Name() string                  { return "Rage" }
func (f *Rage) Priority() int                 { return 0 }
func (f *Rage) ClassKey() types.ClassKey      { return f.classKey }
func (f *Rage) ActivationSpec(a types.ActorIdentity) hooks.ActivationSpec { ... }
func (f *Rage) Cost() types.ActionCost        { return types.CostBonusAction }
func (f *Rage) CanActivate(ctx *hooks.ActivationCtx) error { ... }  // returns error
func (f *Rage) Activate(ctx *hooks.ActivationCtx) (hooks.ActivationResult, error) { ... }
func (f *Rage) OnRest(ctx *hooks.RestCtx) error { ... }  // sets f.uses from level table
func (f *Rage) Use() { f.uses -= 1 }
```

`CanActivate` returns `error` (not `(bool, string)`). `Activate` returns `(hooks.ActivationResult, error)`. `ActivationResult.ApplyEffects` is `[]intent.IntentEffect`. `Activate` is pure — it declares what should happen. The resolver emits `TurnBudgetSpent{CostBonusAction}`, `ActivateFeature`, and `ApplyEffect{EffectRaging}`. The reducers apply each event in order.

### Registration (`class/register.go`)

```go
func RegisterAll(r *feature.Registry) {
    r.RegisterFactory(types.FeatureRage, func(id types.FeatureInstanceID, params map[string]any, ctx feature.Ctx) (feature.Feature, error) {
        return NewRage(id, ...), nil
    })
}
```

Called by `state_factory.go` during `NewState`.

---

## Effect Features (`effects/`)

### Raging (`effects/raging.go`)

The Raging feature is spawned automatically when `EffectRaging` is applied. It is passive — no activation. It implements three hooks:

```go
func (r *Raging) ModifyIncomingDamage(ctx *hooks.DamageCtx) error { ... }
func (r *Raging) ModifyAttackingDamage(ctx *hooks.DamageCtx) error { ... }
func (r *Raging) Dispel() hooks.DispelResult { ... }
```

Hook methods return `error`. `Dispel()` takes no arguments and returns `hooks.DispelResult` (not `[]events.Event`). It checks whether the actor attacked or was attacked this turn; if not, it signals that the rage should end.

`Dispel` is the enforcement mechanism for rage's "must attack or be attacked each turn" rule. It is called by `OnTurnEnd` dispatch — but that dispatch is not yet wired in the game server.

### Registration (`effects/register.go`)

```go
func RegisterAll(r *feature.Registry) {
    r.RegisterFactory(types.FeatureRaging, func(id types.FeatureInstanceID, params map[string]any, ctx feature.Ctx) (feature.Feature, error) {
        return NewRaging(id, ...), nil
    })
}
```

---

## What Is Missing

- **Most class features** — only Rage is implemented; Second Wind, Action Surge, Reckless Attack, etc. are not.
- **Reaction features** — Shield, Opportunity Attack, Counterspell are not implemented.
- **Raging dispel wiring** — `Raging.Dispel()` exists but `OnTurnEnd` is not dispatched by the game server turn loop.
- **Sneak Attack** — not started.

---

## Next Steps

- Wire `OnTurnEnd` dispatch in the game server so `Raging.Dispel()` is called.
- Implement `Reckless Attack` (grants advantage on melee attacks, grants enemies advantage until next turn).
- Implement `Second Wind` (bonus action heal).
