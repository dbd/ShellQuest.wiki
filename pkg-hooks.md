# Hooks

Package: `internal/domain/hooks`

## Purpose

The hooks package defines all behavioral interfaces that features implement. It is the extension point for the domain: resolvers call hooks before and after each pipeline stage, features implement the hooks that apply to them, and the feature manager dispatches to the right set.

**Key invariants:**
- Hooks never import `state` — they receive pre-computed values, never look up actor state themselves.
- Hooks never import `internal/rand` — they use the local `hooks.RNG` interface.
- Effects never implement hook interfaces — only features do.

---

## Local RNG Interface (`rng.go`)

```go
type RNG interface {
    Roll(sides int) int
}
```

This mirrors the interface in `internal/rand` and `internal/domain/dice` without importing either. Hook contexts that need dice (e.g., damage rolls) carry an `RNG` field. The resolver injects the concrete `rand.RNG` before calling hooks.

Having a local interface keeps the hooks package dependency-free — it can be imported by features, resolvers, and tests without pulling in the concrete RNG implementation.

---

## Roll Hooks (`roll.go`)

These hooks wrap every d20 roll. They are cached in the feature manager but not yet wired into the attack pipeline.

```go
type RollCtx struct {
    RNG    RNG
    // roll parameters
}

type RollResult struct {
    Value int
    // modifiers applied
}

type BeforeRoll interface {
    BeforeRoll(ctx RollCtx) RollCtx
}

type ModifyRoll interface {
    ModifyRoll(ctx RollCtx, result RollResult) RollResult
}

type AfterRoll interface {
    AfterRoll(ctx RollCtx, result RollResult)
}
```

---

## All Hook Interfaces (`interfaces.go`)

### Base

```go
type Feature interface {
    ID() types.FeatureInstanceID
}
```

All hook interfaces embed `Feature` implicitly (by convention — they are checked by type assertion).

### Turn Lifecycle

```go
type OnTurnStart interface {
    OnTurnStart(ctx TurnCtx) []events.Event
}

type OnTurnEnd interface {
    OnTurnEnd(ctx TurnCtx) []events.Event
}

type OnRest interface {
    OnRest(ctx RestCtx) []events.Event
}
```

### Action Hooks

```go
type BeforeAction interface {
    BeforeAction(ctx ActionCtx) ActionCtx
}

type AfterAction interface {
    AfterAction(ctx ActionCtx)
}

type ModifyTurnBudget interface {
    ModifyTurnBudget(budget types.TurnBudget) types.TurnBudget
}
```

### Attack & Damage Hooks

```go
type BeforeAttack interface {
    BeforeAttack(ctx AttackCtx) AttackCtx
}

type OnHit interface {
    OnHit(ctx AttackCtx) AttackCtx
}

type BeforeDamage interface {
    BeforeDamage(ctx DamageCtx) DamageCtx
}

type AfterDamage interface {
    AfterDamage(ctx DamageCtx)
}

type ModifyDamage interface {
    ModifyDamage(ctx DamageCtx) DamageCtx
}

type ModifyIncomingDamage interface {
    ModifyIncomingDamage(ctx DamageCtx) DamageCtx
}

type ModifyAttackingDamage interface {
    ModifyAttackingDamage(ctx DamageCtx) DamageCtx
}
```

### Kill & Targeting

```go
type OnKill interface {
    OnKill(ctx KillCtx) []events.Event
}

type BeforeTarget interface {
    BeforeTarget(ctx TargetCtx) TargetCtx
}
```

### Activation & Dispel

```go
type Activatable interface {
    ID() types.FeatureInstanceID
    Name() string
    Cost() types.ActionCost
    CanActivate(ctx ActivationCtx) (bool, string)
    Activate(ctx ActivationCtx) ActivationResult
    Use()
}

type Dispel interface {
    Dispel(ctx DispelResult) []events.Event
}
```

---

## Context Types (`ctx.go`)

### ActionCtx

```go
type ActionCtx struct {
    ActorID types.ActorID
    // read-only combat context
}
```

### AttackCtx

```go
type AttackCtx struct {
    RNG         RNG
    AttackerID  types.ActorID
    DefenderID  types.ActorID
    Advantage   bool
    Disadvantage bool
    // roll results filled in as pipeline progresses
}
```

### DamageCtx

```go
type DamageCtx struct {
    RNG        RNG
    AttackerID types.ActorID
    DefenderID types.ActorID
    Amount     int
    DamageType types.DamageType
    // source attack for reaction context
}

func NewDamageCtxFromAttack(attackCtx AttackCtx, amount int, dt types.DamageType) DamageCtx
```

### ActivationCtx and ActivationResult

```go
type ActivationCtx struct {
    RNG     RNG
    ActorID types.ActorID
    // actor read-only snapshot for CanActivate checks
}

type ActivationSpec struct { ... }

type ActivationResult struct {
    ApplyEffects []types.EffectType  // effects the resolver will emit ApplyEffect events for
    Log          string
    Cost         types.ActionCost
    Cancel       bool
    CancelReason string
}
```

The `ApplyEffects` field is how features trigger effects without directly mutating state. `Activate` is pure: it returns what should happen, and the resolver turns `ApplyEffects` entries into `ApplyEffect` domain events. The reducer then applies those events and spawns the corresponding behavior features.

### TurnCtx, RestCtx, KillCtx, TargetCtx, DispelResult

Supporting context types for their respective hook interfaces. Each carries the minimum read-only state the hook needs.

### Constructors (`constructors.go`)

Helper functions: `NewActionCtx`, `NewAttackCtx`, `NewDamageCtx`, `NewDamageCtxFromAttack`, `NewTurnCtx`, `NewRestCtx`, `NewKillCtx`. These ensure all context fields are populated consistently before dispatch.

---

## Activatable Purity Requirement

`Activate(ctx ActivationCtx) ActivationResult` must be pure. It may not mutate any state. Side effects (spending uses, applying effects) happen through:
1. `Use()` — called by the reducer (`reduceActivateFeature`) after the event is applied.
2. `ActivationResult.ApplyEffects` — the resolver emits `ApplyEffect` events; the reducer calls `addEffect` + `addFeature`.

This keeps the pipeline deterministic and allows `CanActivate` to be called speculatively (e.g., for UI greying out) without consequences.

---

## What Is Missing

- `OnRest` and `OnKill` hooks are defined but not yet wired into any game loop.
- `BeforeRoll`/`ModifyRoll`/`AfterRoll` caches exist in the feature manager but are not called from the attack pipeline.
- No reaction hooks yet (`OnTargeted`, `AfterHit`, `AfterLeaveThreat`, etc.).

---

## Next Steps

- Wire `BeforeRoll`/`ModifyRoll`/`AfterRoll` into `ResolveAttackIntent` in the resolve package.
- Add reaction hook interfaces (`AfterTargeted`, `AfterDamage`) for Shield, Opportunity Attack, etc.
- Wire `OnTurnEnd` dispatch in the game server turn loop (needed for Raging dispel).
