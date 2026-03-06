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
- `effect.go` — `EffectType` (15 conditions), `Effect` struct, `Effect.Tick() bool`
- `duration.go` — `Duration` enum, `Tick` counter, `Duration.Ticks()`
- `distance.go` — `DistanceFeet`, `DistanceTiles`, converters, `TileSize = 5`
- `pos.go` — `Pos`, `Adjacent8`, `Adjacent4`, `IsAdjacent8`
- `faction.go` — `FactionID`, `Allegiance`
- `interfaces.go` — `ActorIdentity`, `Combatant` (read-only: `ID`, `IsDead`, `ClassLevel`, `Stats`, `Modifier`), `Progressor`, `AttackerProgressor`
- `feature_key.go` — `FeatureKey` + 100+ class feature constants
- `class_key.go` — `ClassKey` + 12 class constants
- `spell_key.go` — `SpellKey` + 200+ spell constants
- `spells.go` — `SpellSlotTable`, `SpellSlotState`, `CasterProgression`, `SpellcastingProfile`

### `internal/domain/dice/`
- `die.go` — `Die` type, D4–D100 constants, local `RNG` interface, `Die.Roll()`, `Die.RollN()`, `RepeatDie()`

### `internal/domain/hooks/`
- `rng.go` — local `RNG` interface (`Roll(sides int) int`)
- `roll.go` — `RollCtx` interface (satisfied structurally by `*roll.Context`), `RollResult` interface (satisfied structurally by `*roll.Result`), `BeforeRoll`, `ModifyRoll`, `AfterRoll` hook interfaces
- `interfaces.go` — `BeforeAction`, `AfterAction`, `ModifyTurnBudget`, `BeforeAttack`, `OnHit`, `BeforeDamage`, `AfterDamage`, `ModifyDamage`, `OnTurnStart`, `OnTurnEnd`, `OnRest`, `OnKill`, `BeforeTarget`, `Activatable`
- `ctx.go` — `ActionCtx`, `AttackCtx`, `DamageCtx` (with `DamageType`), `TurnCtx`, `RestCtx`, `KillCtx`, `TargetCtx`, `ActivationCtx`, `ActivationSpec`, `ActivationResult`
- `constructors.go` — `NewActionCtx`, `NewAttackCtx`, `NewDamageCtx`, `NewDamageCtxFromAttack`, `NewTurnCtx`, `NewRestCtx`, `NewKillCtx`

### `internal/domain/roll/`
- `roll.go` — `Roller` interface, `Rng`, `Type` enum, `Result` (satisfies `hooks.RollResult`), `Decider`/`AutoDecider`, `Context` (satisfies `hooks.RollCtx`), `ExecuteD20` — pure dice math; caller is responsible for dispatching `BeforeRoll`/`ModifyRoll`/`AfterRoll`

### `internal/domain/effect/`
- `manager.go` — `Manager` with full lifecycle: `Add` (handles concentration eviction), `Remove`, `RemoveByIndex`, `RemoveByFeatureSource`, `RemoveByActorSource`, `RemoveConcentration`, `Has`, `Get`, `GetAll`, `All`, `Count`, `Tick() []types.Effect`, `IsConcentrating`, `Extend`

### `internal/domain/feature/`
- `feature.go` — `Feature` interface: `Type() FeatureKey`, `ID() FeatureInstanceID`, `Name() string`, `Priority() int`
- `manager.go` — `Manager` with pre-indexed hook caches (`BeforeAttack`, `OnHit`, `ModifyDamage`, `BeforeDamage`, `AfterDamage`, `BeforeRoll`, `ModifyRoll`, `AfterRoll`, etc.), `Add`, `Remove`, `Rebuild`, `Has`

### `internal/domain/events/`
All events implement `EventKind() string`.
- `event.go` — `Event` interface
- `combat.go` — `Attack` (emitted unconditionally; reducer no-op; controller uses for reaction windows), `DamageDealt`, `HitPointsChanged`
- `effects.go` — `EffectApplied`, `EffectExpired`
- `feature.go` — `FeatureGranted`, `FeatureRemoved`
- `turn.go` — `TurnStarted`, `TurnEnded`, `TurnBudgetSpent`

### `internal/domain/intent/`
- `intents.go` — `IntentAttack` (`AttackerID`, `DefenderID`, `BaseDamage`, `DamageType`), `IntentEffect`, `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant`

### `internal/domain/rules/`
- `rules.go` — `AC(actor)` — base 10 + DEX modifier; `Actor` interface (local, `Stats()` only)

### `internal/domain/resolve/`
- `resolve.go` — `RNG` interface, `Combatant` interface (`types.Combatant + Features() feature.Manager`), `Ctx` (`RNG`, `Sink`, `ActorLookup func(ActorID) (Combatant, bool)`)
- `attack.go` — `ResolveAttackIntent`: full pipeline — actor lookup, `BeforeAttack` hooks, d20 roll via `roll.ExecuteD20`, `OnHit` hooks, damage phase (`BeforeDamage`/`ModifyDamage`/`AfterDamage`); returns `[]events.Event{Attack, DamageDealt?}`
- `attack_test.go` — hit, miss, and end-to-end reduce tests (uses `testutil.Actor`)

### `internal/domain/state/`
- `state.go` — `State { Actors map[ActorID]*Actor }`, `Actor(id) (*Actor, bool)`
- `factory.go` — `Factory` struct (skeleton; future registry fields)
- `state_factory.go` — `Factory.NewState(StateConfig) (*State, error)`; `StateConfig` stub for save/load
- `actor.go` — `Actor` struct; exported read methods: `ID`, `HP`, `MaxHP`, `IsDead`, `HasFeature`, `HasEffect`, `Features() feature.Manager`, `Effects() effect.Manager`; **unexported** mutation methods: `applyDamage`, `addFeature`, `removeFeature`, `addEffect`, `removeEffect`, `tickEffects`
- `actor_factory.go` — `ActorConfig`, `Factory.NewActor(ActorConfig) (*Actor, error)`
- `class.go` — `ClassProgress { Class ClassKey; Level int }`
- `reduce.go` — `Reduce(s *State, e events.Event)` dispatch; `actorFor` nil-guard helper
- `reduce_combat.go` — `reduceDamageDealt` → `applyDamage`; `reduceHitPointsChanged` no-op
- `reduce_effect.go` — `reduceEffectApplied` → `addEffect`; `reduceEffectExpired` → `removeEffect`
- `reduce_feature.go` — `reduceFeatureRemoved` → `removeFeature`; `reduceFeatureGranted` TODO
- `reduce_turn.go` — all stubs (needs Actor action budget fields)

### `internal/domain/specs/class/`
- `spec.go` — `LevelGrant`, `ClassSpec`
- `barbarian.go` — Barbarian progression (levels 1–3 stubbed)

### `internal/domain/registry/`
- `registry.go` — `Registry` struct, `New()` initialises and registers builtins
- `class_registry.go` — `ClassRegistry`: `Register`, `Get`, `RegisterAll`

### `internal/domain/targeting/`
- `filter.go` — `Filter` bitmask, `Relation` enum, `Filter.Allows`
- `targeting.go` — `TargetMode`, `TargetSpec`

---

## Skeleton / Blocked

| Item | Blocked By |
|------|-----------:|
| `state.reduceFeatureGranted` | Feature registry (construct feature from `FeatureKey`) |
| `state.reduceTurnStarted/Ended/BudgetSpent` | Actor action budget fields not yet on `Actor` |
| `resolve` BeforeRoll/ModifyRoll/AfterRoll dispatch | Hook caches exist in `feature.Manager`; dispatch not yet wired into the attack pipeline |
| `feature` builtins | `feature.Feature` interface exists; no concrete implementations yet |
| `effect` builtins | `effect.Manager` exists; no concrete effect implementations yet |
| `state.Factory` registry fields | Species + feature registries |

---

## Not Started

- `internal/domain/progression/` — chargen, level-up, grants
- `internal/controller/` — turn loop, event application, RNG injection
- `internal/adapters/` — UI, save/load, net

---

## Next Up

First end-to-end path (`AttackIntent → events → Reduce → HP`) is complete and tested.

Candidates for next slice:
1. **One concrete feature** — implement `feature.Feature` that hooks `ModifyDamage` (e.g. a flat +2 damage rider); proves the hook dispatch pipeline works with a real feature
2. **Actor action budget** — add action/bonus/reaction fields to `Actor`; unblock `reduce_turn.go` stubs
3. **BeforeRoll/ModifyRoll/AfterRoll dispatch** — wire roll hooks into `ResolveAttackIntent` between `NewContext` and `ExecuteD20`
