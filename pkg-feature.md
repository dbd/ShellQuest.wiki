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
    types.Saveable // ToParams() types.Params
}
```

Hook interfaces are additive — a feature implements whichever it needs, and declares each one with a compile-time assertion beside its type (`var _ hooks.ModifyAC = (*UnarmoredDefense)(nil)`). Dispatch follows feature-list order; there is no priority.

Every feature is saveable; forgetting `ToParams` is a compile error. Stateless features still save `id` (and `class` where they have one). `Weapon` and `Armor` have an `id`-only `ToParams` but are never saved — they are derived from the equipped item.

---

## Manager

The feature manager holds an ordered list of features and nothing else: `Add(f)`, `Remove(id) bool`, `Has(id)` by instance ID, `HasType(key)` by feature key, `Get(id)`, `GetType(key)` (the first feature with that key), `All()`. `state.Actor.FeatureOfType(key)` exposes `GetType` outside `state`. It has no hook index. Resolvers discover hooks with `hooks.Of` over `actor.Hooks()` (see [Hooks](pkg-hooks.md#discovery-ofgo)).

---

## Registry

The feature registry (`Registry`) maps `types.FeatureKey` to a `Factory func(params map[string]any, ctx Ctx) (Feature, error)`. `NewWithParams(key, params, ctx)` creates a feature instance from a key and optional params map — used by reducers to spawn features without knowing concrete types. Every call returns a fresh instance.

`Ctx{OwnerID, ClassKey, CastInstanceID, ID}` is the creation context:
- `OwnerID` — the actor that owns the feature.
- `ClassKey` — the class that granted it, carried on `GrantFeature.ClassKey` and `ApplyEffect.ClassKey` (and from there on `IntentEffect.ClassKey`, so an effect feature like Raging inherits Rage's class). Class-scoped features use it for `actor.ClassLevel(f.classKey)`.
- `CastInstanceID` — the spell cast that spawned it, carried on `ApplyEffect.CastInstanceID`. `Concentrating` takes it from here, so it always matches its effect without anything in `FeatureParams`.
- `ID` — the instance ID to reuse; set from `FeatureSpec.ID` on load. `Ctx.InstanceID()` allocates a new ID when it is zero.

The class, species and effect packages register each feature from a spec whose `newFunc` is the feature's constructor, `NewX(ctx feature.Ctx) feature.Feature`. The factory builds the instance from ctx, then applies saved params with `types.ApplyParams`; each param's `Default` is the field's current value, so a missing param keeps what ctx set and a present one wins.

`feature.RegisterAll`, `class.RegisterAll`, `effects.RegisterAll`, and `species.RegisterAll` each register their factories during startup.

---

## Hook Categories and Dispatch Points

Features implement one or more of the following hook interfaces. Each dispatch site filters the actor's hooks with `hooks.Of[hooks.X](hs)`, where `hs` is fetched once per actor per flow.

### Combat Hooks — dispatched from `resolve/utils.go`

**`BeforeAttack`** — dispatched before the attack roll via `executeBeforeAttack`. Can set advantage/disadvantage or cancel the attack. Example: RecklessAttack sets advantage on the attacker.

**`ModifyAC`** — dispatched from `rollAttack` before the AC is computed. Receives `*ArmorClassCtx` to mutate. Example: UnarmoredDefense adds the CON modifier when no armor is equipped.

**`OnHit`** — dispatched via `executeOnHit` when the attack lands. Can add damage riders. Example: Sneak Attack would add dice here.

**`BeforeDamage`** — dispatched via `executeBeforeDamage` before damage is rolled.

**`ModifyAttackingDamage` / `ModifyIncomingDamage`** — dispatched via `executeModifyDamage`. `ModifyAttackingDamage` on the attacker (e.g. Rage bonus damage); `ModifyIncomingDamage` on the defender (e.g. resistance — never a central list, always declared here by the feature).

**`AfterDamage`** — dispatched via `executeAfterDamage` after final damage is calculated.

**`ConcentrationCheck`** — dispatched from `rollDamage` over `hooks.Of[hooks.ConcentrationCheck](targetHooks)`. At most one matches, because `effect.Manager` allows one concentration effect. The feature sets the Constitution save modifier on `*ConcentrationCheckCtx`. If the check fails, `rollDamage` appends an `ExpireEffect` event.

### Roll Hooks — dispatched via `newRollContext` in `resolve/utils.go`

**`BeforeRoll` / `ModifyRoll` / `AfterRoll`** — collected during `newRollContext` by filtering each actor's `Hooks()` with `hooks.Of` and calling the hook method with a `*hooks.RollContext`. The returned `roll.BeforeRoll`, `roll.ModifyRoll`, `roll.AfterRoll` function values are appended to `roll.Context.BeforeHooks`, `ModifyHooks`, `AfterHooks`. `RollD20()` invokes them in order within the roll itself.

`hooks.RollContext` carries:
- `RollCtx *roll.Context` — the in-progress roll; features call `rctx.SetAdvantage()`, `rctx.AddFlatBonus()`, `rctx.Reroll()`, etc.
- `Actor hooks.RollActor` — identity, class level, resource access.
- `Prompter types.Prompter` — the actor's controller, injected via `ctx.ControllerLookup`. Used to ask the controller a yes/no question before consuming a limited resource on a reroll.

The `RerolledTrigger` string on `roll.Context` prevents a feature from prompting twice on the same roll — check it equals your feature key before prompting.

### Turn Hooks — dispatched from `ResolveEndTurnIntent`

**`OnTurnEnd`** — dispatched via `hooks.Of[hooks.OnTurnEnd]` in `ResolveEndTurnIntent`. Nothing implements it yet.

**`Dispel`** — dispatched via `hooks.Of[hooks.Dispel]` in `ResolveEndTurnIntent`. Example: Raging's maintenance check fires here. Returns a `DispelResult`; if `FeatureInstanceID` is set, the resolver appends an `ExpireEffect` event.

### Observers — dispatched from `state.Reduce`

**`OnEvent`** — called with every applied event, after its reducer runs, on every actor's features. Handlers change only state the feature owns and return follow-up events; they never roll, prompt or route intents. See [Hooks](pkg-hooks) for the full rules.

### Raging maintenance (SRD 5.2.1)

Rage lasts until the end of the Barbarian's next turn, and each later turn extends it by an attack roll or a Bonus Action. `Raging` owns one saved flag, `extended`:

- `NewRaging` sets `extended = true`, so Rage survives the turn it starts on.
- `OnEvent`: the owner's `TurnStarted` clears it; an `Attack` by the owner sets it. Anything on other actors' turns, such as an opportunity attack, is cleared by the next `TurnStarted` before it can count.
- `OnEvent`: the owner's `EquipItem` of Heavy armor (`items.AsArmor(ev.Item)`) returns `ExpireEffect` at once, without waiting for the end of the turn.
- `OnEvent`: the owner's death (`ActorDied`) or the owner becoming Incapacitated returns `ExpireEffect` at once. Incapacitated is an `ApplyEffect` on the owner of any effect in `rules.ActionBlockingEffects` (Incapacitated, Paralyzed, Petrified, Stunned, Unconscious), confirmed with `ctx.Owner.HasEffect`. The check is `ownerIncapacitated` in `feature/effects/utils.go`. Dropping to 0 HP leaves you Unconscious, which is Incapacitated.
- `Activatable` ("Extend Rage", `CostBonusAction`, no `ResourceRage`): `CanActivate` refuses while `extended` is already true; `Use` sets it.
- `Dispel` at end of turn ends Rage when `extended` is false.
- `Rage.CanActivate` refuses while the actor has `EffectRaging` or wears Heavy armor, so Rage and Extend Rage are never offered together.

Any attack roll counts for now (hostility needs a rework), and forced saves don't extend Rage yet: `events.SavingThrow` has no source actor.

### Concentrating

`EffectConcentrating → FeatureConcentrating`. The feature carries the `castInstanceID` of the spell it concentrates on, from `Ctx.CastInstanceID` (saved params win on load).

- `ConcentrationCheck` — the Constitution save after damage. It rolls, so it stays in the resolver (`rollDamage`), which appends `ExpireEffect{EffectConcentrating, CastInstanceID}` on a failure.
- `OnEvent` — the owner's death or becoming Incapacitated returns `ExpireEffect{EffectConcentrating, CastInstanceID}`, through the same `ownerIncapacitated` helper `Raging` uses.

Either way, expiring the concentration effect makes the reducer emit `DispelEffects{CastInstanceID}`, which expires that cast's effects on every actor.

Not yet: casting a second concentration spell ending the first (casting doesn't start concentration yet), and dropping concentration voluntarily (Concentrating would become activatable).

**`ModifyActionUsage`** / **`ModifyMovementUsage`** — a feature that covers an action, or movement, beyond the turn's own. Both embed `Usable`: the check is side-effect-free and the cover is spent through `Use`. Example: Extra Attack covers an attack, for free, while it has made fewer extra attacks than the Attack actions taken this turn (a count, so a second Attack action from Action Surge gets its own). `Use` counts the extra attack, and `OnEvent` resets the count on its owner's `TurnStarted`. Dash, which every actor has, is activatable for an action, once a turn. Once activated and base movement is spent, it covers up to the actor's speed in tiles. It counts only the tiles it covered, so another movement cover doesn't use up Dash's. Its `Use` runs for the activation and for each covered tile: the first sets `activated`, the rest count tiles. Both reset on its owner's `TurnStarted`.

### Activation — dispatched from `ResolveActivateIntent`

**`Activatable`** — embeds `Usable`; four methods:
- `ActivationSpec(actor)` — display metadata for UI/AI; no side effects.
- `CanActivate(ctx)` — returns `error` if unavailable. Called speculatively, after the resolver has checked the cost against the turn budget.
- `Activate(ctx)` — **pure**: returns `ActivationResult` describing what should happen.
- `Use(ctx *UseCtx)` — called by the reducer after the `ActivateFeature` event to spend the use.

`ActivationResult` fields: `ApplyEffects`, `HealIntent`, `FeatureGrantIntent`, `LevelUpIntents`, `Log`, `Cost`, `Dispel`, `Cancel`.

The player controller lists every activatable through `controller.ActivationOptions`, each marked with the reason `rules.ActivationEligibility` (cost, then `CanActivate`) gives for why it can't be used right now; the resolver runs the same check and refuses with the same reason.

`Dispel: true` instructs `ResolveActivateIntent` to emit `ExpireEffect` for the activating feature immediately after processing, removing it from state without waiting for end of turn. Use this for one-shot features that should disappear as soon as they are consumed (e.g. `LevelUpAvailable`).

### Class Resources

Features that have limited daily uses share a resource model via `types.Resource` (`{Uses, Used}`) stored on the actor by `types.ResourceKey`. `Use()` increments `Used`; `OnRest` resets `Uses` from `rules.ResourceCapacity(key, classLevel)`. Pools are created when the class level that grants them is gained (`grantClassLevel` in `state`): a new pool starts with `Used = 0`, and each level-up raises `Uses` to the new capacity without refilling `Used`. Multiple features can share one pool. Example: `SecondWind` activation and `TacticalMind`'s `AfterRoll` reroll both draw from `ResourceSecondWind`.

The feature that consumes a resource spends it directly through the actor's pool at the moment it's used, so the pool is always authoritative: Tactical Mind spends a `ResourceSecondWind` use (`Used++`) in `AfterRoll` when its reroll passes, and a later roll or prompt in the same action already sees the spend. Second Wind spends through `Use`, which the reducer calls on `ActivateFeature`. If resolution errors later, its events are dropped but the spend stays.

### Reactions — dispatched from `ResolveReactIntent`

**`Reaction`** — three methods (see [Hooks](pkg-hooks.md#reaction)):
- `ReactionSpecs(ctx)` — contextual choices, each with trigger, display metadata, and an optional `Spell` key.
- `CanReact(ctx)` — the feature's own conditions, as a player-facing error.
- `React(ctx)` — returns `ReactionResult`.

`ReactionResult.Next` is the work the reaction schedules, already paid for by the reaction. `Cancel: true` skips the reaction.

- `OpportunityAttack` (`TriggerLeavesReach`) returns an `IntentAttack` with no cost. Every actor has one.
- `SpellReaction` casts a spell whose casting time is a reaction (Shield, `TriggerHitByAttack`): it returns an `IntentCast` with no cost, as the class and at the slot level the reactor chose, targeting the reactor for a self-targeted spell. Every actor has one generic instance with no saved spell key. It discovers choices from prepared spells with `CostReaction`; each choice shares the feature ID and carries its own spell key. The intent carries the selected spell, class, and slot, which are validated before the reaction is spent. Version-1 saves containing per-spell instances retain the first instance ID and discard duplicate instances on restore.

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

- **`OnTurnStart`** — the interface exists but nothing dispatches it; `reduceTurnStarted` does not call it.
- **`BeforeAction` / `AfterAction`** — defined in interfaces but dispatched nowhere.
- **`OnRest`** — several features implement it (Rage, Second Wind, Action Surge reset uses here) but no rest intent or game-loop trigger exists yet.
- **`OnKill`** — defined but not dispatched after `ActorDied`.
- **Most condition features** — Charmed, Frightened, Poisoned, Restrained, etc. have no `FeatureTypeKeyForEffect` mapping and no feature implementations.

---

## Next Steps

- Add a rest intent and dispatch `OnRest` hooks.
- Dispatch `OnTurnStart` hooks from `reduceTurnStarted` or a new `ResolveStartTurnIntent`.
- Wire `OnKill` dispatch after `ActorDied` reduction.
- Add condition features for Charmed, Poisoned, Frightened, Restrained.
