# Feature

Package: `internal/domain/feature` (including `class/`, `effects/`, and `species/` subdirectories)

## Purpose

Features implement all behavioral modifications — damage bonuses, AC modifiers, activated abilities, reactions. They are the concrete hook implementations. Features are never applied directly; they are spawned by reducers in response to events (`GrantFeature`, `ApplyEffect`).

**Key invariants:**
- Features implement hook interfaces from `internal/domain/hooks`.
- Features never implement effect lifecycle — that belongs to `internal/domain/effect`.
- Effects never implement hook interfaces — only features do.
- `Activate` must be pure; side effects go through `ActivationResult` and `Use()`.

---

## Feature Interface

```go
type Feature interface {
    Type()     types.FeatureKey
    ID()       types.FeatureInstanceID
    Name()     string
    Priority() int
}
```

`Priority()` determines dispatch order when multiple features implement the same hook (higher runs first). Hook interfaces are additional — a feature implements whichever hooks apply to it.

---

## Manager

The feature manager holds the canonical `All []Feature` slice plus pre-indexed hook caches (one slice per hook interface). Caches are rebuilt on every `Add` or `Remove` via type assertions — no per-dispatch assertion overhead.

Key methods beyond the hook accessors: `Has(id)` by instance ID, `HasType(key)` by feature key, `Get(id)`, `Remove(id) bool`, `Rebuild()`, `Saveables()` (returns features that implement `types.Saveable`). Caches are never serialized; they are reconstructed on load by re-adding each feature from the `All` slice.

---

## Registry

The feature registry (`Registry`) maps `types.FeatureKey` to a `Factory func(params map[string]any, ctx Ctx) (Feature, error)`. Factories are responsible for generating their own instance ID. `NewWithParams(key, params, ctx)` creates a feature instance from a key and optional params map — used by reducers to spawn features without knowing concrete types.

`feature.RegisterAll`, `class.RegisterAll`, `effects.RegisterAll`, and `species.RegisterAll` each register their factories into a shared registry, called by `state_factory.go` during startup.

---

## Class Features (`class/`)

### Rage

The Barbarian's Rage. Implements `Activatable` and `OnRest`. `CanActivate` checks remaining uses. `Activate` (pure) returns an `ActivationResult` declaring an `IntentEffect{EffectType: EffectRaging, Duration: 1}` to be applied. `Use()` increments the used counter. `OnRest` resets the use count from the barbarian level table. Implements `types.Saveable` via `ToParams()`.

### RecklessAttack

The Barbarian's Reckless Attack. Implements `Activatable`. `Activate` (pure) returns an `ActivationResult` that applies the `EffectRecklessAttacking` effect. Once applied, the actor has advantage on melee attack rolls until the end of the turn — but all attacks against the actor also have advantage until their next turn. Implements `types.Saveable`.

### UnarmoredDefense

Implements `ModifyAC`. When the actor has no armor equipped, adds the Constitution modifier to AC. Used by both Barbarian and Monk. Implements `types.Saveable`.

---

## Effect Features (`effects/`)

### Raging

Spawned automatically when `EffectRaging` is applied (via `effect.FeatureTypeKeyForEffect`). Passive — no activation. Implements `ModifyIncomingDamage` (halves bludgeoning/piercing/slashing damage), `ModifyAttackDamage` (adds rage bonus scaled by class level), and `Dispel` (signals rage should end if the actor neither attacked nor was attacked this turn). Implements `types.Saveable`.

### RecklessAttacking

Spawned automatically when `EffectRecklessAttacking` is applied. Implements `BeforeRoll` — sets advantage on rolls of type `RollTypeAttack`. Active only for the duration of the effect.

---

## Base Features (`feature/`)

### OpportunityAttack

Implements `Reaction` with trigger `TriggerAfterMove`. When an enemy leaves the actor's threatened area, `React` returns a `ReactionResult` with an `IntentAttack` at `CostReaction`. Registered in `feature.RegisterAll`. Implements `types.Saveable`.

---

## Species Features (`species/`)

### Lucky

Implements `AfterRoll`. When the raw roll is 1, calls `ctx.ShouldReroll("Lucky")` to ask the controller whether to accept a reroll. If yes, triggers `ctx.RollCtx.Reroll()`. Registered in `species.RegisterAll`.

---

## What Is Missing

- **Most class features** — Second Wind, Action Surge, etc. are not implemented.
- **Raging dispel wiring** — `Raging.Dispel()` exists but `OnTurnEnd` is not dispatched by the game server.
- **Sneak Attack** — not started.

---

## Next Steps

- Wire `OnTurnEnd` dispatch in the game server so `Raging.Dispel()` is called.
- Implement `Second Wind` (bonus action heal).
