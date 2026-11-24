# Feature

Package: `internal/domain/feature` (including `class/`, `effects/`, and `species/` subdirectories)

## Purpose

Features implement all behavioral modifications: damage bonuses, AC modifiers, activated abilities, reactions, roll manipulation. They are the concrete hook implementations. Features are never applied directly; they are spawned by reducers in response to events (`GrantFeature`, `ApplyEffect`).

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
    types.Saveable // ToParams() types.Params
}
```

`Priority()` determines dispatch order when multiple features implement the same hook (higher runs first). Hook interfaces are additive — a feature implements whichever it needs.

Every feature is saveable; forgetting `ToParams` is a compile error. Stateless features still save `id` (and `class` where they have one). `Weapon` and `Armor` have an `id`-only `ToParams` but are never saved — they are derived from the equipped item.

---

## Manager

The feature manager holds the canonical `All []Feature` slice plus pre-indexed hook caches (one slice per hook interface). Caches are rebuilt on every `Add` or `Remove` via type assertions — no per-dispatch assertion overhead.

Key methods beyond the hook accessors: `Has(id)` by instance ID, `HasType(key)` by feature key, `Get(id)`, `Remove(id) bool`, `Rebuild()`, `All()`. Caches are never serialized; they are reconstructed on load by re-adding each feature from the `All` slice.

---

## Registry

The feature registry (`Registry`) maps `types.FeatureKey` to a `Factory func(params map[string]any, ctx Ctx) (Feature, error)`. `NewWithParams(key, params, ctx)` creates a feature instance from a key and optional params map — used by reducers to spawn features without knowing concrete types. Every call returns a fresh instance.

`Ctx{OwnerID, ClassKey, ID}` is the creation context:
- `OwnerID` — the actor that owns the feature.
- `ClassKey` — the class that granted it, carried on `GrantFeature.ClassKey` and `ApplyEffect.ClassKey` (and from there on `IntentEffect.ClassKey`, so an effect feature like Raging inherits Rage's class). Class-scoped features use it for `actor.ClassLevel(f.classKey)`.
- `ID` — the instance ID to reuse; set from `FeatureSpec.ID` on load. `Ctx.InstanceID()` allocates a new ID when it is zero.

The class, species and effect packages register each feature from a spec whose `newFunc` is the feature's constructor, `NewX(ctx feature.Ctx) feature.Feature`. The factory builds the instance from ctx, then applies saved params with `types.ApplyParams`; each param's `Default` is the field's current value, so a missing param keeps what ctx set and a present one wins.

`feature.RegisterAll`, `class.RegisterAll`, `effects.RegisterAll`, and `species.RegisterAll` each register their factories during startup.

---

## Hook Categories and Dispatch Points

Features implement one or more of the following hook interfaces. The manager pre-indexes all features by interface so resolvers access the correct slice directly.

### Combat Hooks — dispatched from `resolve/utils.go`

**`BeforeAttack`** — dispatched before the attack roll via `executeBeforeAttack`. Can set advantage/disadvantage or cancel the attack. Example: RecklessAttack sets advantage on the attacker.

**`ModifyAC`** — dispatched from `rollAttack` before the AC is computed. Receives `*ArmorClassCtx` to mutate. Example: UnarmoredDefense adds the CON modifier when no armor is equipped.

**`OnHit`** — dispatched via `executeOnHit` when the attack lands. Can add damage riders. Example: Sneak Attack would add dice here.

**`BeforeDamage`** — dispatched via `executeBeforeDamage` before damage is rolled.

**`ModifyAttackingDamage` / `ModifyIncomingDamage`** — dispatched via `executeModifyDamage`. `ModifyAttackingDamage` on the attacker (e.g. Rage bonus damage); `ModifyIncomingDamage` on the defender (e.g. resistance — never a central list, always declared here by the feature).

**`AfterDamage`** — dispatched via `executeAfterDamage` after final damage is calculated.

**`ConcentrationCheck`** — dispatched from `rollDamage` via `target.ConcentrationHook()` when the target is concentrating. The feature sets the Constitution save modifier on `*ConcentrationCheckCtx`. If the check fails, `rollDamage` appends an `ExpireEffect` event.

### Roll Hooks — dispatched via `newRollContext` in `resolve/utils.go`

**`BeforeRoll` / `ModifyRoll` / `AfterRoll`** — collected during `newRollContext` by iterating each actor's hook caches and calling the hook method with a `*hooks.RollContext`. The returned `roll.BeforeRoll`, `roll.ModifyRoll`, `roll.AfterRoll` function values are appended to `roll.Context.BeforeHooks`, `ModifyHooks`, `AfterHooks`. `RollD20()` invokes them in order within the roll itself.

`hooks.RollContext` carries:
- `RollCtx *roll.Context` — the in-progress roll; features call `rctx.SetAdvantage()`, `rctx.AddFlatBonus()`, `rctx.Reroll()`, etc.
- `Actor hooks.RollActor` — identity, class level, resource access.
- `Prompter types.Prompter` — the actor's controller, injected via `ctx.ControllerLookup`. Used to ask the controller a yes/no question before consuming a limited resource on a reroll.

The `RerolledTrigger` string on `roll.Context` prevents a feature from prompting twice on the same roll — check it equals your feature key before prompting.

### Turn Hooks — dispatched from `ResolveEndTurnIntent`

**`OnTurnEnd`** — dispatched via `actor.OnTurnEndHooks()` in `ResolveEndTurnIntent`. Example: Raging's dispel check fires here.

**`Dispel`** — dispatched via `actor.DispelHooks()` in `ResolveEndTurnIntent`. Returns a `DispelResult`; if `FeatureInstanceID` is set, the resolver appends an `ExpireEffect` event.

**`ModifyTurnBudget`** — dispatched when computing available actions. Can grant extra actions.

### Activation — dispatched from `ResolveActivateIntent`

**`Activatable`** — four methods:
- `ActivationSpec(actor)` — display metadata for UI/AI; no side effects.
- `CanActivate(ctx)` — returns `error` if unavailable. Called speculatively.
- `Activate(ctx)` — **pure**: returns `ActivationResult` describing what should happen.
- `Use(ctx *UseCtx)` — called by the reducer after the `ActivateFeature` event to spend the use.

`ActivationResult` fields: `ApplyEffects`, `DirectDamage`, `HealIntent`, `FeatureGrantIntent`, `CapabilitiesIntent`, `LevelUpIntents`, `Log`, `Cost`, `Dispel`, `Cancel`.

`Dispel: true` instructs `ResolveActivateIntent` to emit `ExpireEffect` for the activating feature immediately after processing, removing it from state without waiting for end of turn. Use this for one-shot features that should disappear as soon as they are consumed (e.g. `LevelUpAvailable`).

### Class Resources

Features that have limited daily uses share a resource model via `types.Resource` (`{Uses, Used}`) stored on the actor by `types.ResourceKey`. `Use()` increments `Used`; `OnRest` resets `Uses` from `rules.ResourceCapacity(key, classLevel)`. Pools are created when the class level that grants them is gained (`grantClassLevel` in `state`): a new pool starts with `Used = 0`, and each level-up raises `Uses` to the new capacity without refilling `Used`. Multiple features can share one pool. Example: `SecondWind` activation and `TacticalMind`'s `AfterRoll` reroll both draw from `ResourceSecondWind`.

### Reactions — dispatched from `ResolveReactIntent`

**`Reaction`** — two methods:
- `ReactionSpec()` — trigger type and display metadata.
- `React(ctx)` — returns `ReactionResult`.

`ReactionResult` fields: `Negate` (e.g. Shield), `AttackIntent` (e.g. Opportunity Attack), effect/damage intents. `Cancel: true` skips the reaction.

---

## Progression Features

`LevelUpAvailable` is granted by `reduceXpGained` whenever the actor's XP total crosses a level threshold (one feature per level crossed). It is an activatable feature with `CostFree` that the player triggers at will through the normal intent pipeline.

`Activate()` calls `ctx.Prompter.Prompt()` to present all registered class names and blocks until the player selects one. It returns `ActivationResult{LevelUpIntents: [{ActorID, ClassKey}], Dispel: true}`. The `Dispel: true` flag causes `ResolveActivateIntent` to emit `ExpireEffect` for the feature immediately, removing it from state before any subsequent intent is processed — preventing multiple activations of the same level-up token.

`ResolveActivateIntent` handles each `IntentLevelUp` by looking up the class spec, rolling `hitDie + CON modifier (min 1)`, and emitting `ClassLevelGained{ActorID, ClassKey, HPGain}`. `reduceClassLevelGained` then increments the class level, applies the HP gain, and fans out `GrantFeature` events for the new level's grants.

---

## Effect-Spawned Features

When an effect is applied, the reducer consults `effect.FeatureTypeKeyForEffect` and spawns the corresponding feature via the registry. The feature's `EffectSrcID` links it to its parent effect — when the effect expires, the feature is removed automatically.

Effect-spawned features implement the same hook interfaces as any other feature. The distinction is provenance, not capability. Example: `EffectRaging → FeatureRaging`; the Raging feature implements `ModifyIncomingDamage` (resistance) and `ModifyAttackingDamage` (rage damage bonus).

---

## What Is Missing

- **`OnTurnStart`** — the interface, manager cache, and `actor.OnTurnStartHooks()` all exist but nothing dispatches them; `reduceTurnStarted` does not call them.
- **`BeforeAction` / `AfterAction`** — defined in interfaces and cached by the manager but dispatched nowhere.
- **`OnRest`** — several features implement it (Rage, Second Wind, Action Surge reset uses here) but no rest intent or game-loop trigger exists yet.
- **`OnKill`** — defined and cached but not dispatched after `ActorDied`.
- **Most condition features** — Charmed, Frightened, Poisoned, Restrained, etc. have no `FeatureTypeKeyForEffect` mapping and no feature implementations.

---

## Next Steps

- Add a rest intent and dispatch `OnRest` hooks.
- Dispatch `OnTurnStart` hooks from `reduceTurnStarted` or a new `ResolveStartTurnIntent`.
- Wire `OnKill` dispatch after `ActorDied` reduction.
- Add condition features for Charmed, Poisoned, Frightened, Restrained.
