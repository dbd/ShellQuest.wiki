# Hooks

Package: `internal/domain/hooks`

## Purpose

The hooks package defines all behavioral interfaces that features implement. It is the extension point for the domain: resolvers call hooks before and after each pipeline stage, features implement the hooks that apply to them, and the feature manager dispatches to the right set.

**Key invariants:**
- Hooks never import `state` — they receive pre-computed values, never look up actor state themselves.
- Hooks never import `internal/rand` — they use the local `hooks.RNG` interface.
- Effects never implement hook interfaces — only features do.
- All hook method signatures use pointer-receiver contexts and return `error`.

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

`RollCtx` and `RollResult` are interfaces, not structs. Hook methods have no return value.

```go
type RollCtx interface {
    SetAdvantage()
    SetDisadvantage()
    AddFlatBonus(bonus int)
    SetForceReroll()
    GetRawRoll() int
    IsCancelled()
}

type RollResult interface {
    TotalRoll() int
    IsNatural20() bool
    IsNatural1() bool
}

type BeforeRoll interface{ BeforeRoll(ctx RollCtx) }
type ModifyRoll interface{ ModifyRoll(ctx RollCtx) }
type AfterRoll interface{ AfterRoll(result RollResult) }
```

---

## Base Interface

```go
type Feature interface {
    ID() types.FeatureInstanceID
}
```

All hook interfaces embed `Feature` explicitly.

---

## All Hook Interfaces (`interfaces.go`)

### Turn Lifecycle

```go
type OnTurnStart interface {
    Feature
    OnTurnStart(ctx *TurnCtx) error
}

type OnTurnEnd interface {
    Feature
    OnTurnEnd(ctx *TurnCtx) error
}

type OnRest interface {
    Feature
    OnRest(ctx *RestCtx) error
}

type ModifyTurnBudget interface {
    Feature
    ModifyTurnBudget(ctx *TurnCtx) error
}
```

### Action Hooks

```go
type BeforeAction interface {
    Feature
    BeforeAction(ctx *ActionCtx) error
}

type AfterAction interface {
    Feature
    AfterAction(ctx *ActionCtx) error
}
```

### Attack & Damage Hooks

```go
type BeforeAttack interface {
    Feature
    BeforeAttack(ctx *AttackCtx) error
}

type OnHit interface {
    Feature
    OnHit(ctx *AttackCtx) error
}

type BeforeDamage interface {
    Feature
    BeforeDamage(ctx *DamageCtx) error
}

type AfterDamage interface {
    Feature
    AfterDamage(ctx *DamageCtx) error
}

type ModifyIncomingDamage interface {
    Feature
    ModifyIncomingDamage(ctx *DamageCtx) error
}

type ModifyAttackingDamage interface {
    Feature
    ModifyAttackingDamage(ctx *DamageCtx) error
}
```

### Kill & Targeting

```go
type OnKill interface {
    Feature
    OnKill(ctx *KillCtx) error
}

type BeforeTarget interface {
    Feature
    BeforeTarget(ctx *TargetCtx) error
}
```

### Activation & Dispel

```go
type Activatable interface {
    Feature
    ActivationSpec(a types.ActorIdentity) ActivationSpec
    CanActivate(ctx *ActivationCtx) error
    Activate(ctx *ActivationCtx) (ActivationResult, error)
    Use()
}

type Dispel interface {
    Feature
    Dispel() DispelResult
}
```

Note: `CanActivate` returns `error` (not `(bool, string)`). `Activate` returns `(ActivationResult, error)`. `Dispel()` takes no arguments and returns `DispelResult` (not `[]events.Event`).

### Reactions

```go
type Reaction interface {
    Feature
    ReactionSpec() ReactionSpec
    React(ctx *ReactionCtx) (ReactionResult, error)
}
```

---

## Context Types (`ctx.go`)

### ActionCtx

```go
type ActionCtx struct {
    Actor types.ActorIdentity
    Type  types.ActionType

    ConsumeAction   bool
    ConsumeBonus    bool
    ConsumeReaction bool
    MoveCost        int

    TargetActor types.ActorID
    TargetPos   types.Pos
    Tags        types.Tags

    ActivationKey types.FeatureInstanceID
    SelectionKey  string

    SpellKey     string
    SpellLevel   int
    SpellSource  types.SpellSourceKey
    SpellTargets []types.ActorID

    Cancel       bool
    CancelReason string
}
```

### AttackCtx

```go
type AttackCtx struct {
    Attacker types.AttackerProgressor  // Attacker + Progressor; features may need ClassLevel
    Defender types.Combatant           // Minimal interface: ID(), IsDead()
    Tags     types.Tags
    Rng      RNG
    ActionID uint64

    Cancel       bool
    CancelReason string

    HitBonus     int
    ExtraAttacks int
    Advantage    bool
    Disadvantage bool

    RollTotal int
    Hit       bool
    RawRoll   int
    Natural20 bool

    Data map[string]any
}
```

### DamageCtx

```go
type DamageCtx struct {
    Attacker types.AttackerProgressor
    Defender types.Combatant
    Tags     types.Tags
    Rng      RNG

    BaseDamage int
    Damage     int
    DamageType types.DamageType

    Cancel       bool
    ConvertTo    types.DamageType
    Advantage    bool
    Disadvantage bool

    ActualDamage int
    Natural20    bool

    Data map[string]any
}
```

### TurnCtx

```go
type TurnActor interface {
    ID() types.ActorID
    BaseMove() types.DistanceFeet
}

type TurnCtx struct {
    Actor              TurnActor
    Turn               int
    MovePoints         types.DistanceTiles  // BaseMove / 5; feet to tiles
    ActionPoints       int
    AttackActionPoints int
    BonusActionPoints  int
    CanAct             bool
    CanReact           bool
    CanMove            bool
}
```

### RestCtx

```go
type RestCtx struct {
    Actor    types.Progressor
    LongRest bool
}
```

### KillCtx

```go
type KillCtx struct {
    Killer types.ActorIdentity
    Victim types.ActorIdentity
}
```

### TargetCtx

```go
type TargetCtx struct {
    Source types.ActorIdentity
    Target types.ActorIdentity

    Cancel       bool
    CancelReason string
}
```

### ActivationSpec

```go
type ActivationSpec struct {
    Key           types.FeatureInstanceID
    Name          string
    Cost          types.ActionCost
    Target        targeting.TargetSpec
    Description   string
    Tags          types.Tags
    PendingChoice bool
}
```

### ActivationCtx

```go
type ActivationCtx struct {
    Actor  types.Progressor
    Turn   *TurnCtx
    Action *ActionCtx
    RNG    RNG
    Params map[string]any
}
```

### ActivationResult

```go
type ActivationResult struct {
    ApplyEffects       []intent.IntentEffect
    DirectDamage       []intent.IntentDamage
    CapabilitiesIntent []intent.IntentCapabilities
    FeatureGrantIntent []intent.IntentFeatureGrant
    Log                []string
    Cost               types.ActionCost
    Cancel             bool
    CancelReason       string
}
```

`ApplyEffects` is `[]intent.IntentEffect` — not `[]types.EffectType`. The resolver turns these into `ApplyEffect` domain events; the reducer then applies those events and spawns the corresponding behavior features.

### ReactionSpec

```go
type ReactionSpec struct {
    Trigger           types.ReactionTrigger
    FeatureInstanceID types.FeatureInstanceID
    Name              string
    Description       string
    Tags              types.Tags
}
```

### ReactionCtx

```go
type ReactionCtx struct {
    Trigger          types.ReactionTrigger
    ReactorActorID   types.ActorID
    InitiatorActorID types.ActorID
    InitiatorFromPos types.Pos
}
```

### ReactionResult

```go
type ReactionResult struct {
    ApplyEffects       []intent.IntentEffect
    DirectDamage       []intent.IntentDamage
    CapabilitiesIntent []intent.IntentCapabilities
    FeatureGrantIntent []intent.IntentFeatureGrant
    AttackIntent       []intent.IntentAttack

    RequiresLOS bool
    Range       types.DistanceFeet

    Negate       bool
    NegateReason string

    Cancel       bool
    CancelReason string
}
```

### DispelResult

```go
type DispelResult struct {
    InstanceID types.FeatureInstanceID
    Reason     string
}
```

---

## Constructors (`constructors.go`)

Helper functions that ensure all context fields are populated consistently before dispatch:

- `NewActionCtx(a types.ActorIdentity, actionType types.ActionType) *ActionCtx`
- `NewAttackCtx(attacker types.AttackerProgressor, defender types.Combatant, rng RNG) *AttackCtx`
- `NewDamageCtx(attacker types.AttackerProgressor, defender types.Combatant, baseDamage int, rng RNG) *DamageCtx`
- `NewDamageCtxFromAttack(attackCtx *AttackCtx, baseDamage int) *DamageCtx` — copies Advantage, Disadvantage, Natural20, Tags, and Data from the attack context.
- `NewTurnCtx(a TurnActor, turn int) *TurnCtx` — converts `a.BaseMove()` feet to tiles via `types.ToTiles`.
- `NewRestCtx(a types.Progressor, longRest bool) *RestCtx`
- `NewKillCtx(killer, victim types.ActorIdentity) *KillCtx`

---

## Activatable Purity Requirement

`Activate(ctx *ActivationCtx) (ActivationResult, error)` must be pure. It may not mutate any state. Side effects (spending uses, applying effects) happen through:
1. `Use()` — called by the reducer (`reduceActivateFeature`) after the `ActivateFeature` event is applied.
2. `ActivationResult.ApplyEffects` — the resolver emits `ApplyEffect` events; the reducer calls `addEffect` + `addFeature`.

This keeps the pipeline deterministic and allows `CanActivate` to be called speculatively (e.g., for UI greying out) without consequences.

---

## What Is Missing

- `OnRest` and `OnKill` hooks are defined but not yet wired into any game loop.
- `BeforeRoll`/`ModifyRoll`/`AfterRoll` caches exist in the feature manager but are not called from the attack pipeline.

---

## Next Steps

- Wire `BeforeRoll`/`ModifyRoll`/`AfterRoll` into `ResolveAttackIntent` in the resolve package.
- Wire `OnTurnEnd` dispatch in the game server turn loop (needed for Raging dispel).
