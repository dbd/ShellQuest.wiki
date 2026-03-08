# Implementation Progress

Current build status: `make build-internal` passes. `make test` passes.

---

## Done

### `internal/rand/`
- `rand.go` — `RNG` interface, `Standard` (stdlib PCG), `Fixed` (deterministic test values)

### `internal/trace/`
- `trace.go` — `Level`, `EventType`, `Event` interface, `EventRaw`, `Sink` interface, scope/event name constants
- `sinks.go` — `NopSink`, `CaptureSink`, `FileSink`, `RingBufferSink`, `MultiSink`, `spanSink`

### `internal/testutil/`
- `actor.go` — `Actor` mock satisfying `types.Combatant`, `types.Progressor`, `types.AttackerProgressor`; imports `types` only. Embed in test-local wrappers to satisfy interfaces that require additional methods (e.g. `resolve.Combatant`).

### `internal/domain/types/`
Full D&D type system. All stdlib-only.
- `ids.go` — `ActorID`, `FeatureInstanceID`, `ClassInstanceID`, `SpellID`; atomic counter generators
- `stats.go` — `Stat` enum, `Stats` struct, `Get(Stat)`, `Modifier(Stat)`
- `action.go` — `ActionType`, `ActionCost`
- `tags.go` — `Tag` interface, `Tags` map, `DamageType` (12 types), `WeaponSkill`, `AttackType`
- `effect.go` — `EffectType` (15 conditions + `EffectRaging`), `Effect` struct, `Effect.Tick() bool`
- `duration.go` — `Duration` enum, `Tick` counter, `Duration.Ticks()`
- `distance.go` — `DistanceFeet`, `DistanceTiles`, converters, `TileSize = 5`
- `pos.go` — `Pos`, `Adjacent8`, `Adjacent4`, `IsAdjacent8`
- `faction.go` — `FactionID`, `Allegiance`
- `interfaces.go` — `ActorIdentity`, `Combatant` (read-only: `ID`, `IsDead`, `ClassLevel`, `Stats`, `Modifier`), `Progressor`, `AttackerProgressor`
- `feature_key.go` — `FeatureKey` + 100+ class feature constants including `FeatureRaging`
- `class_key.go` — `ClassKey` + 12 class constants
- `spell_key.go` — `SpellKey` + 200+ spell constants
- `spells.go` — `SpellSlotTable`, `SpellSlotState`, `CasterProgression`, `SpellcastingProfile`

### `internal/domain/dice/`
- `die.go` — `Die` type, D4–D100 constants, local `RNG` interface, `Die.Roll()`, `Die.RollN()`, `RepeatDie()`

### `internal/domain/hooks/`
- `rng.go` — local `RNG` interface (`Roll(sides int) int`)
- `roll.go` — `RollCtx` interface, `RollResult` interface, `BeforeRoll`, `ModifyRoll`, `AfterRoll` hook interfaces
- `interfaces.go` — `Feature` (base: `ID()`), `BeforeAction`, `AfterAction`, `ModifyTurnBudget`, `BeforeAttack`, `OnHit`, `BeforeDamage`, `AfterDamage`, `ModifyDamage`, `ModifyIncomingDamage`, `ModifyAttackingDamage`, `OnTurnStart`, `OnTurnEnd`, `OnRest`, `OnKill`, `BeforeTarget`, `Activatable` (`ActivationSpec`, `CanActivate`, `Activate`, `Use`), `Dispel`
- `ctx.go` — `ActionCtx`, `AttackCtx`, `DamageCtx`, `TurnCtx`, `RestCtx` (`Actor types.Progressor`), `KillCtx`, `TargetCtx`, `DispelResult`, `ActivationCtx`, `ActivationSpec`, `ActivationResult`
- `constructors.go` — `NewActionCtx`, `NewAttackCtx`, `NewDamageCtx`, `NewDamageCtxFromAttack`, `NewTurnCtx`, `NewRestCtx`, `NewKillCtx`

### `internal/domain/roll/`
- `roll.go` — `Roller` interface, `Rng`, `Type` enum, `Result`, `Decider`/`AutoDecider`, `Context`, `ExecuteD20`

### `internal/domain/effect/`
- `manager.go` — `Manager` with full lifecycle: `Add`, `Remove`, `RemoveByIndex`, `RemoveByFeatureSource`, `RemoveByActorSource`, `RemoveConcentration`, `Has`, `Get`, `GetAll`, `All`, `Count`, `Tick() []types.Effect`, `IsConcentrating`, `Extend`
- `feature.go` — `FeatureTypeKeyForEffect(EffectType) (FeatureKey, bool)` — authoritative mapping; reducer consults this to spawn behavior features when an effect is applied

### `internal/domain/feature/`
- `feature.go` — `Feature` interface: `Type() FeatureKey`, `ID() FeatureInstanceID`, `Name() string`, `Priority() int`
- `manager.go` — `Manager` with pre-indexed hook caches (`BeforeAttack`, `OnHit`, `ModifyDamage`, `ModifyIncomingDamage`, `ModifyAttackingDamage`, `BeforeDamage`, `AfterDamage`, `BeforeRoll`, `ModifyRoll`, `AfterRoll`, `Activatables`, `Dispel`, etc.), `Add`, `Remove`, `Rebuild`, `Has`
- `registry.go` — `Registry`: `Factory` type, `RegisterFactory`, `NewWithParams`

### `internal/domain/feature/class/`
- `rage.go` — `Rage`: `Activatable`; `CanActivate` checks remaining uses; `Activate` is **pure** (no mutations) — returns `ActivationResult{ApplyEffects: [{EffectRaging}]}`; `Use()` decrements uses (called by reducer on `ActivateFeature`); `OnRest` resets uses by level
- `register.go` — `RegisterAll(*feature.Registry)` — registers `FeatureRage` factory

### `internal/domain/feature/effects/`
- `raging.go` — `Raging`: passive feature spawned by `EffectRaging`; implements `ModifyIncomingDamage` (halves B/P/S damage), `ModifyAttackingDamage` (adds rage bonus by barbarian level), `Dispel` (ends rage if actor didn't attack or get attacked)
- `register.go` — `RegisterAll(*feature.Registry)` — registers `FeatureRaging` factory

### `internal/domain/events/`
All events implement `EventKind() string`. Events use **present-tense** names — they are pipeline instructions, not historical facts.
- `event.go` — `Event` interface
- `combat.go` — `Attack`, `DealDamage`, `HitPointsChanged`, `ActorDied`
- `effects.go` — `ApplyEffect`, `ExpireEffect`
- `feature.go` — `GrantFeature`, `RemoveFeature`, `ActivateFeature`
- `turn.go` — `TurnStarted`, `TurnEnded`, `TurnBudgetSpent`

### `internal/domain/intent/`
- `intents.go` — `IntentAttack`, `IntentEffect`, `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant`, `IntentActivate` (`TargetActorID`, `FeatureInstanceID`)

### `internal/domain/rules/`
- `rules.go` — `AC(actor)` — base 10 + DEX modifier

### `internal/domain/resolve/`
- `resolve.go` — `RNG` interface, `Combatant` interface (`types.Combatant + Features() feature.Manager`), `Ctx` (`RNG`, `Sink`, `ActorLookup`)
- `attack.go` — `ResolveAttackIntent`: actor lookup → `BeforeAttack` hooks → d20 roll → `OnHit` hooks → damage phase (`BeforeDamage`/`ModifyDamage`/`AfterDamage`); returns `[]events.Event{Attack, DealDamage?}`
- `activate.go` — `ResolveActivateIntent`: actor lookup → `findActivatable` → `CanActivate` → `Activate` (pure) → emits `ActivateFeature` + `ApplyEffect` per effect
- `attack_test.go` — hit, miss, end-to-end reduce tests
- `activate_test.go` — happy path (events), no-uses guard, end-to-end reduce test (`HasEffect(EffectRaging)`)

### `internal/domain/state/`
- `state.go` — `State { Actors map[ActorID]*Actor; Features feature.Registry }`, `Actor(id) (*Actor, bool)`
- `factory.go` — `Factory` struct
- `state_factory.go` — `Factory.NewState(StateConfig)` — initialises `State.Features` by calling `featureclass.RegisterAll` + `featureeffects.RegisterAll`; all feature factories available to the reducer immediately
- `actor.go` — `Actor` struct; exported: `ID`, `HP`, `MaxHP`, `IsDead`, `HasFeature`, `HasEffect`, `Features()`, `Effects()`; **unexported** mutations: `applyDamage`, `addFeature`, `removeFeature`, `addEffect`, `removeEffect`, `tickEffects`
- `actor_factory.go` — `ActorConfig`, `Factory.NewActor`
- `class.go` — `ClassProgress`
- `reduce.go` — `Reduce(s, e)` dispatch; handles `DealDamage`, `ApplyEffect`, `ExpireEffect`, `GrantFeature`, `RemoveFeature`, `ActivateFeature`, `ActorDied`, `HitPointsChanged`, turn events
- `reduce_combat.go` — `reduceDealDamage` → `applyDamage`
- `reduce_effect.go` — `reduceApplyEffect` → `addEffect` + consults `effect.FeatureTypeKeyForEffect` → constructs feature via `State.Features` registry → `addFeature`; `reduceExpireEffect` → `removeEffect`
- `reduce_feature.go` — `reduceRemoveFeature` → `removeFeature`; `reduceActivateFeature` → finds feature by ID in `Activatables`, calls `f.Use()`; `reduceGrantFeature` TODO (used for level-up grants)
- `reduce_turn.go` — stubs (needs Actor action budget fields)
- `reduce_effect_test.go` — verifies `ApplyEffect{EffectRaging}` → actor has `EffectRaging` + `FeatureRaging`

### `internal/domain/specs/class/`
- `spec.go` — `LevelGrant`, `ClassSpec`
- `barbarian.go` — Barbarian progression (levels 1–3 stubbed)

### `internal/domain/registry/`
- `registry.go` — `Registry` struct, `New()`
- `class_registry.go` — `ClassRegistry`: `Register`, `Get`, `RegisterAll`

### `internal/domain/targeting/`
- `filter.go` — `Filter` bitmask, `Relation` enum, `Filter.Allows`
- `targeting.go` — `TargetMode`, `TargetSpec`

---

## Skeleton / Blocked

| Item | Blocked By |
|------|-----------:|
| `state.reduceGrantFeature` | Used for level-up grants; effect-spawned features bypass this via `reduceApplyEffect` |
| `state.reduceTurnStarted/Ended/BudgetSpent` | Actor action budget fields not yet on `Actor` |
| `resolve` BeforeRoll/ModifyRoll/AfterRoll dispatch | Hook caches exist; not yet wired into attack pipeline |
| Effect expiry → `RemoveFeature` | Controller needs to emit `RemoveFeature` for features whose `EffectSrcID` matches expired effect |

---

## Not Started

- `internal/domain/progression/` — chargen, level-up, grants
- `internal/controller/` — turn loop, event application, RNG injection
- `internal/adapters/` — UI, save/load, net

---

## Next Up

Two end-to-end paths are complete and tested:
1. `AttackIntent → events → Reduce → HP decremented`
2. `ActivateIntent(Rage) → events → Reduce → EffectRaging + FeatureRaging on actor`

Candidates for next slice:
1. **Effect expiry** — wire `effect.Manager.Tick()` into the controller; emit `ExpireEffect` + `RemoveFeature` for features whose source effect expired
2. **Actor action budget** — add action/bonus/reaction fields to `Actor`; unblock `reduce_turn.go` stubs
3. **Raging dispel** — `Raging.Dispel()` tracks whether actor attacked or was attacked this turn; needs `OnTurnEnd` hook to check and emit `ExpireEffect` if dispel condition met
4. **BeforeRoll/ModifyRoll/AfterRoll dispatch** — wire roll hooks into `ResolveAttackIntent`
