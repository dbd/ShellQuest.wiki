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
- `actor.go` — `Actor` stub satisfying `types.Combatant`, `resolve.Combatant`, `rules.TurnActor`; imports `types`, `feature`, `effect`. Use `With*` builder methods (`WithStats`, `WithClasses`, `WithFeature`, `WithMovement`, `WithTurnBudget`) to configure. Do not define local actor wrapper types in tests.

### `internal/domain/types/`
Full D&D type system. All stdlib-only.
- `ids.go` — `ActorID`, `FeatureInstanceID`, `ClassInstanceID`, `SpellID`; atomic counter generators
- `stats.go` — `Stat` enum, `Stats` struct, `Get(Stat)`, `Modifier(Stat)`
- `action.go` — `ActionType`, `ActionCost` (`CostAction`–`CostAttack`; starts at `iota+1` so zero value is unset), `TurnBudget` struct (`ActionsUsed`, `AttacksUsed`, `BonusActionUsed`, `ReactionUsed`, `MovementUsed DistanceTiles`)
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
- `ctx.go` — `ActionCtx`, `AttackCtx`, `DamageCtx`, `TurnCtx`, `RestCtx` (`Actor types.Progressor`), `KillCtx`, `TargetCtx`, `DispelResult`, `ActivationCtx`, `ActivationSpec`, `ActivationResult` (`ApplyEffects`, `Log`, `Cost ActionCost`, `Cancel`, `CancelReason`)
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
- `rage.go` — `Rage`: `Activatable`; `Cost() ActionCost` returns `CostBonusAction`; `CanActivate` checks remaining uses; `Activate` is **pure** — returns `ActivationResult{Cost: f.Cost(), ApplyEffects: [{EffectRaging}]}`; `Use()` decrements uses (called by reducer on `ActivateFeature`); `OnRest` resets uses by level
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
- `turn.go` — `TurnStarted`, `TurnEnded`, `TurnBudgetSpent` (`ActorID`, `Cost`, `Distance DistanceTiles`)

### `internal/domain/intent/`
- `intents.go` — `IntentAttack` (`AttackerID`, `DefenderID`, `BaseDamage`, `DamageType`, `Cost ActionCost`), `IntentEffect`, `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant`, `IntentActivate` (`TargetActorID`, `FeatureInstanceID`), `IntentMove` (`TargetActorID`, `TargetPos`)

### `internal/domain/rules/`
- `rules.go` — `Actor`, `TurnActor`, `Mover` interfaces; `AC(actor)`; `MaxActions`, `MaxAttacks`, `MaxMovement` (capacity stubs; will iterate features/effects for Extra Attack etc.); `CanAct`, `CanAttack`, `CanBonusAct`, `CanReact`, `CanUseMovement` query functions for pre-resolver UX gating

### `internal/domain/resolve/`
- `resolve.go` — `RNG` interface, `Combatant` interface (`types.Combatant + Features() feature.Manager + Effects() effect.Manager`), `Ctx` (`RNG`, `Sink`, `ActorLookup`, `ActorPosLookup`)
- `attack.go` — `ResolveAttackIntent`: actor lookup → `BeforeAttack` hooks → d20 roll → `OnHit` hooks → damage phase; emits `Attack`, `TurnBudgetSpent(action)`, `TurnBudgetSpent(attack)`, `DealDamage?`; defaults `Cost` to `CostAction` if unset
- `activate.go` — `ResolveActivateIntent`: actor lookup → `findActivatable` → `CanActivate` → `Activate` (pure) → emits `TurnBudgetSpent` (if `result.Cost > 0`) + `ActivateFeature` + `ApplyEffect` per effect
- `move.go` — `ResolveMoveIntent`: validates adjacency via `ActorPosLookup`, emits `TurnBudgetSpent{CostMovement}` + `Move`
- `attack_test.go` — hit (4 events), miss (3 events), end-to-end reduce; uses `testutil.Actor` directly
- `activate_test.go` — happy path (3 events: budget + activate + effect), no-uses guard, end-to-end reduce; uses `testutil.Actor` directly

### `internal/domain/state/`
- `state.go` — `State { Actors map[ActorID]*Actor; Features feature.Registry }`, `Actor(id) (*Actor, bool)`
- `factory.go` — `Factory` struct
- `state_factory.go` — `Factory.NewState(StateConfig)` — initialises `State.Features` by calling `featureclass.RegisterAll` + `featureeffects.RegisterAll`; all feature factories available to the reducer immediately
- `actor.go` — `Actor` struct; exported: `ID`, `HP`, `MaxHP`, `IsDead`, `HasFeature`, `HasEffect`, `Features()`, `Effects()`, `Stats()`, `Movement()`, `TurnBudget()`; **unexported** mutations: `applyDamage`, `addFeature`, `removeFeature`, `addEffect`, `removeEffect`, `tickEffects`, `useAction`, `useAttack`, `useBonusAction`, `useReaction`, `useMovement`
- `actor_factory.go` — `ActorConfig`, `Factory.NewActor`
- `class.go` — `ClassProgress`
- `reduce.go` — `Reduce(s, e)` dispatch; handles `DealDamage`, `ApplyEffect`, `ExpireEffect`, `GrantFeature`, `RemoveFeature`, `ActivateFeature`, `ActorDied`, `HitPointsChanged`, turn events
- `reduce_combat.go` — `reduceDealDamage` → `applyDamage`
- `reduce_effect.go` — `reduceApplyEffect` → `addEffect` + consults `effect.FeatureTypeKeyForEffect` → constructs feature via `State.Features` registry → `addFeature`; `reduceExpireEffect` → `removeEffect`
- `reduce_feature.go` — `reduceRemoveFeature` → `removeFeature`; `reduceActivateFeature` → finds feature by ID in `Activatables`, calls `f.Use()`; `reduceGrantFeature` TODO (used for level-up grants)
- `reduce_turn.go` — `reduceTurnStarted` resets `actionEconomy` to `TurnBudget{}`; `reduceTurnBudgetSpent` dispatches to `useAction`/`useAttack`/`useBonusAction`/`useReaction`/`useMovement` by cost type
- `reduce_effect_test.go` — verifies `ApplyEffect{EffectRaging}` → actor has `EffectRaging` + `FeatureRaging`
- `reduce_turn_test.go` — verifies `TurnStarted` resets budget; `TurnBudgetSpent` increments correct field for each cost type; unknown actor is no-op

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
| `resolve` BeforeRoll/ModifyRoll/AfterRoll dispatch | Hook caches exist; not yet wired into attack pipeline |
| Effect expiry → `RemoveFeature` | Controller needs to emit `RemoveFeature` for features whose `EffectSrcID` matches expired effect |
| `rules.Can*` wired into controller/UI | Functions exist; controller not yet built |

---

### `internal/controller/`
- `controller.go` — `Controller` interface, `ControllerCtx`, `TurnCtx`
- `player.go` — `PlayerController`: sentinel; `NextIntent` returns `nil, nil`; server reads `cmds` directly
- `ai.go` — `AIController`: iterates actors, returns `IntentAttack` for first non-self target
  - **Note:** map iteration is non-deterministic; AI target selection deferred to `targeting` + `rules`

### `internal/game/`
- `command.go` — `Command` interface (`Type() command`); `CommandIntent{ActorID, Intent}`; `CommandJoin{}`; `ServerEvent{Snapshot}`
- `game.go` — `Game`, `Config`, `NewGame`, `AddController` (type-switches on `*PlayerController`/`*AIController`), `ActorLookup`
- `server.go` — `Server` with `eventLoop` demux goroutine (routes `CommandIntent` to internal channel, responds to `CommandJoin` with cached snapshot); `snapshot()` updates cache under `sync.RWMutex`; `runCombatTurn`, `runExplorationTurn` read from internal intents channel
- `turn.go` — `CurrentActor()` and `AdvanceTurn()` mode-aware; combat tracks round; exploration wraps index
- `combat.go` — `CombatState`, `StartCombat` (calls `roll.SortedInitiative`), `EndCombat` stub
- `exploration.go` — `ExplorationState`, `StartExploration` (calls `roll.SortedInitiative`), `EndExploration` stub
- `mode.go` — `Mode` enum, `checkTransition()`, `allEnemiesDead()`, `allCombatants()`, `allEnemies()` (uses `rules.IsHostile`)
- `apply.go` — `Apply` delegates to `state.Reduce` for each event
- `route.go` — `Route` dispatches `IntentAttack` → `ResolveAttackIntent`, `IntentActivate` → `ResolveActivateIntent`, `IntentMove` → `ResolveMoveIntent`
- `snapshot.go` — `Snapshot`, `ActorSnapshot`, `WorldSnapshot`, `CombatSnapshot`, `ExplorationSnapshot`; mode-gated population; drains and resets `CaptureSink` each turn

### `internal/client/`
- `client.go` — `Client`; `New` sends `CommandJoin` on construction; `Next()` blocks on server events; `Attack`, `Wait`, `Move(Direction)`; `applySnapshot` builds `Frame` including glyph grid from `WorldSnapshot.ActorPos`

### `internal/ui/tui/`
- `model.go` — bubbletea root model; `waitForFrame` cmd; WASD movement; attack/wait/quit key bindings; three-panel layout
- `sidebar.go` — actors in initiative order with HP, weapon, armor; `[P]` tag on player-controlled
- `mapview.go` — renders glyph grid with height clamping
- `logs.go` — viewport-based log panel

### `cmd/spsq/`
- `main.go` — wires `state.Factory`, actors, `Game`, controllers, channels; starts server goroutine; runs bubbletea TUI

### `internal/domain/roll/`
- `InitiativeRoller` interface, `Initiative()`, `SortedInitiative()` added — shared by combat and exploration

---

## Not Started

- `internal/domain/progression/` — chargen, level-up, grants
- `internal/adapters/` — UI, save/load, net

---

## Next Up

Vertical stack, in order:

1. **AI target selection** — `controller/ai.go` map iteration is non-deterministic; wire `targeting` + `rules` packages for proper target selection
2. **UI attack targeting** — `model.go` hardcodes `types.ActorID(2)` as attack target; proper flow needs a targeting mode where the player selects from available targets exposed by the client
3. **Effect expiry** — emit `ExpireEffect` + `RemoveFeature` for features whose source effect expired; `effect.Manager.Tick()` already returns expired effects
4. **Raging dispel** — `Raging.Dispel()` needs `OnTurnEnd` hook to check attack/attacked-this-turn and emit `ExpireEffect`
5. **BeforeRoll/ModifyRoll/AfterRoll dispatch** — wire roll hooks into `ResolveAttackIntent`
