# Core Design: Shell Quest

## Purpose

This document defines the **authoritative architecture** for the project. All new work MUST conform to these rules. If code conflicts with this document, the code must be updated or this document must be revised first.

### Primary Goals

- One execution model for **attacks, spells, items, movement, interactions, reactions**
- Deterministic, testable domain logic
- Strict package boundaries (no cycles; stable `types` and `state`)
- Clean save/load and future multiplayer support
- Multi-PC single-player support
- **Features = behavior**
- **Effects = lifecycle**

---

# Non-Negotiable Invariants

## 1) State Changes Only Through Events and Reducers

The authoritative world state is `domain/state.State`.

The only legal mutation path:

```
Resolve(Intent) -> []Event
Reduce(State, Event) -> State
```

No other package may mutate state.

---

## 2) One Intent Pipeline for All Verbs

All verbs go through the same resolution stages:

- Attack
- Cast Spell
- Use Item
- Move
- Interact
- Reactions

### Authoritative Stages

1. Validate (legality, resources, targeting)
2. Resolve (rolls/saves/outcomes)
3. Emit Events (facts)
4. Reduce (pure state transition)

There is no separate "spell engine" or "attack engine".

---

## 3) Effects Are Lifecycle; Features Are Behavior

### Effects
- Temporary state attached to actors
- Have duration and optional concentration
- Tick and expire
- Modify rules while present (passive — read by `rules/` queries)
- Spawn features on the actor when applied
- Emit events on tick and expiry
- **Never participate in the hooks system**

### Features
- Provide modifiers
- Provide hooks
- Grant intent options
- Emit events
- React to events

A feature may apply an effect.
Features do not tick.

---

## 4) Domain Has Zero UI / Transport / Storage Knowledge

Domain packages MUST NOT import:

- UI packages
- lipgloss
- Network DTOs
- Save/load adapters

---

## 5) Content Is Keyed

Intents reference content by key:

- `SpellKey`
- `ItemKey`
- `FeatureKey`
- `EffectKey`
- `SpeciesKey`
- `ClassKey`

Resolvers look up specs via registries.

Events contain IDs and values — never full objects.

---

# Authoritative Package Tree

```
internal/
  rand/
    rand.go       // RNG interface, Standard, Fixed, NewSeeded

  trace/
    trace.go      // Event interface, EventRaw, Sink interface, Level, Scope/EventName constants
    sinks.go      // NopSink, CaptureSink, FileSink, RingBufferSink, MultiSink, spanSink

  testutil/
    actor.go      // Actor stub; satisfies resolve.Combatant, rules.TurnActor; With* builders
    managers.go   // MockFeatureManager (type-asserts hook interfaces), MockEffectManager
    features.go   // test feature helpers
    items.go      // test item helpers
    rng.go        // FixedRNG, FixedRNGVal, SeqRNG test helpers

  domain/
    types/
      id.go           // ActorID, FeatureInstanceID, ItemInstanceID, EffectInstanceID, and other ID types; NextID()
      interfaces.go   // Combatant, AttackerProgressor, Progressor, ActorIdentity and other cross-cutting interfaces
      stats.go        // Stats, Stat constants (Strength, Dexterity…), Modifier()
      action.go       // ActionCost, TurnBudget, CostAction/CostAttack/CostBonusAction/CostReaction/CostMovement
      tags.go         // Tags bitset
      items.go        // ItemInstanceID, Inventory, ActorEquipment, ItemType constants
      effect.go       // Effect struct, EffectType constants, EffectInstanceID
      feature_key.go  // FeatureKey constants
      class_key.go    // ClassKey constants
      spell_key.go    // SpellKey type and constants
      spells.go       // SpellSourceKey, SpellSlotState
      reaction.go     // ReactionTrigger constants
      pos.go          // Pos (row/col), IsAdjacent8()
      distance.go     // DistanceFeet, DistanceTiles, conversion helpers
      duration.go     // Tick type, duration helpers
      faction.go      // GroupKey type and named GroupKey constants
      utils.go        // misc small helpers

    dice/
      die.go      // Die type + local RNG interface (never imports rand)

    state/
      state.go              // State struct (Actors, Features, World, Sink), Actor() getter
      factory.go            // Factory struct
      actor.go              // Actor struct; read methods exported, mutation methods unexported
      actor_factory.go      // ActorConfig, Factory.NewActor()
      state_factory.go      // Factory.NewState(); extended for save/load
      class.go              // ClassProgress struct
      events.go             // typed trace events emitted by state (TurnStartedEvent)
      reduce.go             // Reduce(s, e) dispatch; only package that calls Actor mutation methods
      reduce_combat.go
      reduce_effect.go
      reduce_feature.go
      reduce_item.go
      reduce_move.go
      reduce_turn.go

    events/
      events.go
      turn.go
      combat.go
      effects.go
      feature.go
      items.go
      move.go

    intent/
      intents.go    // all intent types in one file (Intent interface, IntentAttack, IntentActivate, IntentMove, IntentReact, IntentEndTurn, IntentEquip, IntentEffect, IntentDamage, IntentCapabilities, IntentFeatureGrant)

    specs/
      class/
        spec.go       // ClassSpec interface
        barbarian.go  // BarbariamSpec — SRD Barbarian class spec
      // planned: spell/, item/, feature/, effect/, species/ subdirectories

    faction/
      group.go    // Group interface (Key, Name, IsHostileTo); StaticGroup concrete type; New constructor; Lookup(GroupKey) (Group, bool)
      groups.go   // builtin Group vars (Goblin, Bandit, Guard, Adventurer, Townsfolk, Neutral, Undead, Beast, Civilized); Lookup switch

    registry/
      registry.go         // Registry struct; holds sub-registries; currently wraps ClassRegistry
      class_registry.go   // ClassRegistry — maps ClassKey → ClassSpec
      // planned: spell_registry.go, item_registry.go, feature_registry.go, effect_registry.go, species_registry.go

    items/
      interfaces.go   // Weapon, Armor, Equipable, Consumable item interfaces
      item.go         // BaseItem, NewItem(), ItemTemplate
      weapon.go       // BaseWeapon
      armor.go        // BaseArmor
      registry.go     // ItemRegistry — maps ItemKey → ItemTemplate factory
      weapon/
        dagger.go     // Dagger item definition

    rules/
      rules.go    // derived-value queries (AC, Has*, CanReact); Factioner interface (ID, Groups); RelationBetween; IsHostile
      // planned: attack bonus, save DC, resistances, advantage, proficiency

    targeting/
      targeting.go  // TargetMode, TargetSpec
      filter.go     // Filter, Relation

    hooks/
      rng.go        // local RNG interface (Roll(sides int) int)
      interfaces.go
      ctx.go
      constructors.go

    feature/
      feature.go        // Feature interface (Type, ID, Name, Priority)
      manager.go        // Manager interface + concrete manager; all hook slices pre-indexed via Rebuild()
      registry.go       // Registry: Factory map; NewWithParams()
      weapon.go         // weapon-related feature helpers
      armor.go          // armor-related feature helpers
      class/
        rage.go         // Rage — Activatable; returns ApplyEffect{EffectRaging}
        register.go     // RegisterAll(r *Registry)
      effects/
        raging.go       // Raging — ModifyIncomingDamage, ModifyAttackingDamage, Dispel
        register.go     // RegisterAll(r *Registry)

    effect/
      manager.go        // Manager interface + concrete manager; Add, Remove, Tick, Has, Get, Extend, etc.
      feature.go        // FeatureTypeKeyForEffect — authoritative effect→feature key mapping

    world/
      world.go      // World struct (Width, Height, Tiles, ActorPos); PosOf(); AddActor()
      place.go      // Place struct, tile types
      distance.go   // distance calculations between positions
      los.go        // line-of-sight queries
      path.go       // A* pathfinding; World.Path(from, to, passable) []Pos
      query.go      // spatial query helpers (adjacency, range checks)
      print.go      // debug ASCII rendering of the world

    procedural/
      world/
        world.go          // WorldGenerationSpec, WorldGenerator, GeneratedWorld; Generate() entry point
        cellularAutomata.go // CellularAutomataGenerate — random seed + CA smoothing passes
        spaces.go         // Space, Neighbor; flood-fill detection, wall-distance transform, ConnectSpaces

    roll/
      roll.go       // Context, ExecuteD20(), RollResult; TypeAttack; SortedInitiative()

    resolve/
      resolve.go        // RNG interface; Combatant/Activator/Hoarder/Reactor resolver interfaces; Ctx (RNG, Sink, lookup funcs per interface)
      attack.go         // ResolveAttackIntent — full hook pipeline; emits Attack + TurnBudgetSpent(action) + TurnBudgetSpent(attack) + DealDamage?
      activate.go       // ResolveActivateIntent — CanActivate → Activate (pure) → TurnBudgetSpent? + ActivateFeature + ApplyEffect per effect
      item.go           // ResolveEquipIntent — validates item equipability; emits UnequipItem? + EquipItem
      move.go           // ResolveMoveIntent — validates adjacency; emits TurnBudgetSpent(movement) + Move
      reaction.go       // ResolveReactIntent — dispatches ReactionHooks; emits Negate or AttackIntent events
      turn.go           // ResolveEndTurnIntent — emits TurnEnded + TickEffects
      events.go         // ReactedEvent — typed trace event for reaction logging

    // planned: progression/ (chargen.go, levelup.go, grants.go)

    controller/
      controller.go   // Controller interface (ID(); NextIntent(); Reroll(reason string) bool); ControllerCtx; TurnCtx
      ai.go           // AIController — deterministic target selection via ClosestActors + FilterEnemies; Reroll returns true
      player.go       // PlayerController — stub; Reroll delegates to injected callback from server

  game/
    game.go           // Game struct, Config, NewGame, resolveCtx, lookup helpers (CombatantLookup, ActivatorLookup, HoarderLookup, ReactorLookup)
    apply.go          // Apply([]Event) — iterates events through state.Reduce
    route.go          // Route(intent) — dispatches to resolvers
    combat.go         // CombatState, StartCombat, EndCombat
    exploration.go    // ExplorationState, StartExploration, EndExploration
    turn.go           // CurrentActor(), AdvanceTurn() — emits TurnStarted, advances index/round
    server.go         // Server, Run loop, processEvents (reaction dispatch), collectReactions, runCombatTurn, runExplorationTurn
    command.go        // Command/ServerEvent interfaces; CommandIntent, CommandJoin, EventSnapshot, EventReaction, ReactionOption
    events.go         // RouteError — typed trace event for routing errors
    snapshot.go       // Snapshot, ActorSnapshot, CombatSnapshot, ExplorationSnapshot, WorldSnapshot

  // planned: adapters/ (ui/view/, save/, net/)

cmd/
  spsq/          // main game binary
  printworld/    // dev tool: generates and renders a world to the terminal with space colors and wall-distance digits
  logtail/       // dev tool: tails trace log output
```

---

# Dependency Rules (Strict)

### Hard Constraints

- `rand` → stdlib only, optionally dice
- `testutil` → `types`, `hooks`, `items`, `dice` (test helper; never imported by production code)
- `types` → stdlib, `dice`
- `dice` → stdlib only (local `RNG` interface; never imports `rand`)
- `state` → `types`, `faction`, `feature`, `feature/class`, `feature/effects`, `effect`, `events`
- `events` → `types`
- `intent` → `types`
- `specs/*` → `types`
- `registry` → `specs/*`, `types`
- `faction` → `types`
- `rules` → `types`, `faction`, `targeting`
- `trace` → stdlib only
- `targeting` → `types`
- `hooks` → `types`, `targeting`, `intent`
- `feature` → `types`, `events`, `hooks`, `registry`
- `effect` → `types`, `events`, `registry`
- `resolve` → `intent`, `state`, `events`, `types`, `registry`, `rules`, `feature`, `effect`, `hooks`, `dice`, `items`, `roll`
- `progression` → `types`, `state`, `events`, `registry` (planned)
- `controller` → `types`, `state`, `registry`, `intent`, `rules`, `targeting`, `trace` (read-only TurnCtx; no game import — avoids cycle)
- `resolve` → `intent`, `state`, `events`, `types`, `registry`, `rules`, `feature`, `effect`, `hooks`, `dice`, `items`, `roll`, `controller`
- `procedural/world` → `domain/world`, `types`, `rand`
- `game` → domain/*, `trace`, `rand`; injects `rand.RNG` and `trace.Sink` into `resolve.Ctx`
- `adapters` → `game`, domain (planned)
- **Domain must never import adapters**
- **Only `game` (and `procedural/*`) injects a concrete `rand.RNG` — core domain packages never import `internal/rand` directly**

Cycles are a design failure.

---

# Core Concepts

## State

`domain/state` is authoritative.

`state.Actor` lives here.

`State` fields:

- `Actors map[ActorID]*Actor` — authoritative actor map
- `Features feature.Registry` — feature factory registry; consulted by reducers when effects spawn features
- `World *world.World` — spatial state (actor positions, tile map)
- `Sink trace.Sink` — observability sink injected by `game`

Each `Actor` contains:

- Identity (`ActorID`, name, groups)
- Progression (`ClassLevels`)
- Resources (HP, spell slots, movement speed, action economy `TurnBudget`)
- Inventory/equipment references
- `features feature.Manager` — active feature instances with pre-indexed hook caches
- `effects effect.Manager` — active effect instances with lifecycle caches

`State` does NOT contain behavior.

### feature.Manager

`feature.Manager` is an interface holding all active feature instances with pre-indexed hook caches for performance:

```
Manager interface {
    Add(f Feature); Remove(id) bool; Has(id) bool; Get(id) (Feature, bool); Rebuild()
    All() []Feature
    // action
    BeforeActionHooks() []hooks.BeforeAction; AfterActionHooks() []hooks.AfterAction
    // attack
    BeforeAttackHooks() []hooks.BeforeAttack; OnHitHooks() []hooks.OnHit
    BeforeDamageHooks() []hooks.BeforeDamage; AfterDamageHooks() []hooks.AfterDamage
    ModifyAttackingDamageHooks() []hooks.ModifyAttackingDamage
    ModifyIncomingDamageHooks() []hooks.ModifyIncomingDamage
    // turn
    OnTurnStartHooks() []hooks.OnTurnStart; OnTurnEndHooks() []hooks.OnTurnEnd
    ModifyTurnBudgetHooks() []hooks.ModifyTurnBudget
    // targeting / activation / reaction
    BeforeTargetHooks() []hooks.BeforeTarget
    ActivatablesHooks() []hooks.Activatable; ReactionHooks() []hooks.Reaction
    // roll
    BeforeRollHooks() []hooks.BeforeRoll; ModifyRollHooks() []hooks.ModifyRoll; AfterRollHooks() []hooks.AfterRoll
}
```

The concrete `manager` struct pre-indexes features by hook interface on every `Add`/`Remove` via `Rebuild()`. Caches are derived state — never serialized.

### effect.Manager

`effect.Manager` is an interface for the actor's active effects:

```
Manager interface {
    Add(e *types.Effect)
    Remove(effectType EffectType) int
    RemoveByIndex(index int)
    RemoveByFeatureSource(source FeatureInstanceID) int
    RemoveByActorSource(source ActorID) int
    RemoveConcentration() int
    Has(effectType EffectType) bool
    Get(effectType EffectType) *types.Effect
    GetAll(effectType EffectType) []*types.Effect
    All() []*types.Effect
    Count() int
    Tick() []types.Effect      // decrements durations; returns copies of expired effects
    IsConcentrating() bool
    Extend(effectType EffectType, additionalDuration int) int
}
```

### Feature Instance Data

Each concrete feature struct carries only simple-type instance data relevant to its behavior. All features expose the `feature.Feature` interface (`ID()`, `Type()`, `Name()`, `Priority()`). Additional per-feature fields (e.g. `uses int`, `classKey ClassKey`) live on the concrete struct.

Invariants:
- No complex objects or behavior-carrying types in instance fields
- Use counts and other mutable state are mutated via methods called by the reducer (e.g. `f.Use()` on `ActivateFeature` event), never directly by resolvers
- Cross-package references are by ID only — never by holding pointers to other features or effects

---

## Intent

An Intent is a request to perform an action.

- Data only
- Stable
- Key-based

---

## Domain Event (`internal/domain/events.Event`)

A domain event is a pipeline instruction — a validated decision about what should change.

- Immutable
- Small payload (IDs and values — never full objects or specs)
- Returned by resolvers as `[]events.Event`
- Fed into `state.Reduce()` by the controller — drives all state changes
- Also used by the controller to open reaction windows (e.g. `events.Attack` unconditionally triggers Shield/reaction opportunities even on a miss)

### Naming Convention

Events use **present-tense verb phrases** (`DealDamage`, `ApplyEffect`, `GrantFeature`) — not past-tense. They describe what the reducer is instructed to do, not a historical fact. The event being in the pipeline IS the authoritative decision; the reducer materialises it into state.

`events.Attack` is a valid domain event regardless of hit/miss — the reducer is a no-op for it, but the controller uses it to broadcast reaction-opportunity windows.

**Domain events are never "emitted" through a `trace.Sink`.** The resolver returns them as a value.

---

## Trace Event (`internal/trace.Event`) — Observability Only

`trace.Event` and `trace.Sink` are **purely for observability**: UI log feeds, debug output, file logs. They are a completely separate channel from the domain event pipeline.

- Nothing in `internal/domain` depends on `trace` for correctness
- `resolve.Ctx` carries a `trace.Sink` so the resolver can write **debug log entries** — this is optional instrumentation, not domain communication
- A resolver call may both return `[]events.Event` (domain) AND write to `ctx.Sink` (observability) — these are orthogonal and never substitutes for each other
- The UI reads trace events from a `RingBufferSink`; it does not read `internal/domain/events`

**Rule: if it drives state or triggers reactions → `internal/domain/events`. If it informs a human or debug tool → `trace.Sink`.**

---

## Reducer

Reducers apply events to state. Reduce logic lives in `domain/state/reduce*.go` — inside the
state package — so that `Actor` mutation methods can be **unexported**. Only code in the `state`
package may call `applyDamage`, `addEffect`, `removeEffect`, `addFeature`, `removeFeature`, or
`tickEffects`. All other packages treat `Actor` as read-only via its exported getter methods.

- No randomness
- No validation
- May consult `State.Features` (the feature registry) to construct feature instances when an effect spawns one — this is the one permitted registry access, and the registry lives on State itself

---

## Rules

Derived queries and calculations:

- AC
- Attack bonus
- Save DC
- Resistances
- Advantage/disadvantage
- Action economy

Rules are read-only. Effects influence rule queries passively (e.g. Charmed effect causes `rules.AC` to return a modified value) without participating in hooks.

### Action Economy

Action economy has two concerns kept deliberately separate:

- **Usage** — tracked on `Actor.actionEconomy types.TurnBudget` (event-reduced; reset by `TurnStarted`, incremented by `TurnBudgetSpent`). Only `ActionsUsed`, `AttacksUsed`, `BonusActionUsed`, `ReactionUsed`, `MovementUsed` — no capacity fields.
- **Capacity** — derived at query time by `rules.MaxActions`, `rules.MaxAttacks`, `rules.MaxMovement`. Features and effects will modify these when Extra Attack, Haste, etc. are implemented.

`rules.Has*` functions (`HasAction`, `HasAttack`, `HasBonusAct`, `HasReaction`, `HasMovement`) combine derived capacity with stored usage. The controller calls these to gate what options are presented to the player — the resolver validates again as defense-in-depth. `rules.CanReact` is a separate function that additionally checks trigger geometry (e.g. `TriggerAfterMove` requires the initiator to be moving away from the reactor).

---

## Hooks

Hook interfaces live in `domain/hooks`. They define the signatures the resolver dispatches into features.

- **Hooks never import `state`**
- **Hooks receive pre-computed values as parameters — they never look up actor state themselves**
- The resolver builds the call context and pushes derived values into hooks
- Only features implement hook interfaces — effects do not
- Hook contexts that require dice rolling carry a `hooks.RNG` field (local interface: `Roll(sides int) int`). The resolver injects the concrete `rand.RNG` at construction time. Hooks never import `internal/rand` directly.

---

## Features

Behavior providers. Implement one or more hook interfaces from `domain/hooks`.

May:

- Modify validation
- Modify resolution
- Add damage
- Apply effects (which may in turn spawn features)
- React to events

Must emit events instead of mutating state.
Do not import `state`.

### Activatable Features

Features that can be triggered by a player or AI implement `hooks.Activatable`:

```go
type Activatable interface {
    Feature
    ActivationSpec(a types.ActorIdentity) ActivationSpec
    CanActivate(ctx *ActivationCtx) error
    Activate(ctx *ActivationCtx) (ActivationResult, error)
    Use()
}
```

**`Activate()` must be pure** — it returns an `ActivationResult` describing what should happen but mutates nothing. The resolver emits an `ActivateFeature` event; the reducer calls `f.Use()` to record the use. This preserves the invariant that all state changes go through events.

`ActivationResult.ApplyEffects` lists effects to apply. The resolver emits `ApplyEffect` events for each; it does not know or care what features those effects spawn.

---

## Effects

Lifecycle handlers. Applied to actors by features or spells.

May:

- Modify rules while present (read passively by `rules/` queries)
- Tick
- Expire
- Emit events
- Spawn features on the actor when applied

Effects **never** implement hook interfaces.
Effects influence the game through `rules/` — not through pipeline dispatch.

`effect.Manager.Tick()` decrements durations, removes expired effects, and returns `[]types.Effect` copies of everything that expired. The caller uses those values to produce the appropriate events (`ExpireEffect`, `RemoveFeature`, etc.) — `Tick()` never emits events directly.

---

## Feature–Effect Relationship

Effects are the **source of truth**; features are the **behavioral consequence**.

Example flows:

```
feature.Rage.Activate()   // pure — no mutations
  → resolver emits: ActivateFeature{rageID}, ApplyEffect{EffectRaging}
  → reduceActivateFeature: finds Rage on actor, calls f.Use()
  → reduceApplyEffect: adds effect; consults effect.FeatureTypeKeyForEffect(EffectRaging)
      → constructs FeatureRaging via State.Features registry, calls a.addFeature(raging)

spell.CharmPerson resolves
  → resolver emits: ApplyEffect{EffectCharmed, target}
  → reduceApplyEffect: adds effect + spawns FeatureCharmed on target
```

When `EffectCharmed` expires (via `TickEffects` event):
- `reduceTickEffects` calls `actor.tickEffects()` which returns expired effect copies
- For each expired effect that has a `FeatureInstanceID`, the reducer calls `a.removeFeature(id)` directly
- No orphaned features, no dangling references

### Effect → Feature Mapping

`effect.FeatureTypeKeyForEffect(EffectType) (FeatureKey, bool)` is the authoritative mapping from effect types to the behavior features they spawn. It lives in `internal/domain/effect/feature.go`. The reducer consults it — the resolver never needs to know about it.

Cross-referencing is done entirely by ID — never by holding references to objects.

---

# Unified Resolver Pipeline

Authoritative ordering:

1. Build context (read-only)
2. Validate base intent
3. Feature hooks: `BeforeValidate`
4. Final validation
5. Feature hooks: `BeforeResolve`
6. Resolve (dice rolls, saves)
7. Feature hooks: `AfterResolve`
8. Emit events
9. Broadcast reaction-opportunity events (`AfterTargeted`, `AfterDamage`, `AfterLeaveThreatRange`, `AfterCast`, etc.)
10. Collect reaction intents from eligible actors (one reaction per actor per trigger)
11. Process each reaction through a full pipeline pass (steps 1–8)
12. Reduce (outside resolver)

The reaction dispatch loop (steps 9–11) lives in `game/server.go` (`processEvents` + `collectReactions`), not in the resolver — resolvers are stateless and only handle steps 1–8 for a single intent.

---

## Reactions

Reactions are **event-driven response windows**, not pipeline interrupts.

- After each domain event is reduced, `Server.processEvents` calls `reactionCtxFor(ev)` to check whether the event opens a reaction window (`Attack` → `TriggerAfterAttack`; `DealDamage` → `TriggerAfterDamage`; `Move` → `TriggerAfterMove`)
- `Server.collectReactions` then iterates all actors, checks `ReactionHooks()` and `rules.CanReact`, and collects eligible reactions
- For player actors the server sends an `EventReaction` over the event channel and waits for a `CommandIntent` reply; for AI actors it constructs `IntentReact` directly
- Each collected reaction is routed through `game.Route(IntentReact)` → `ResolveReactIntent`, which dispatches `ReactionHooks`, then emits `Negate` or attack events
- Returned reaction events are prepended to the processing stack so they are applied before the next pending event

---

# Content Model

## SRD Compliance

All game mechanics, features, spells, effects, conditions, and rules **must strictly comply with the D&D SRD 5.2.1**. Do not invent mechanics, abilities, or interactions that are not explicitly stated in the SRD. If a mechanic is not in the SRD, it does not belong in the codebase.

---

## Specs Are Data Only

All content specs live in:

```
domain/specs/*
```

They do not execute logic.

### Examples

- `SpellSpec`
- `FeatureSpec`
- `EffectSpec`
- `SpeciesSpec`
- `ClassSpec`

---

## Invariants vs Variable Content

**Invariants** (spells, features, effects, species, classes) are fully defined by their spec. The UI can render them directly from the registry by key — a `SpellKey` is enough to display name, range, damage, components, etc.

**Items are variable.** An item's tags and attributes are set at instantiation time by modifying the `ItemTemplate` before passing it to `NewItem()`. Two items with the same `ItemKey` can differ (e.g. a cursed sword vs a normal sword, or a weapon with a situational property added). The UI and resolvers **must read the actual item from the actor's inventory** to know its full state — the registry template is only the default starting point.

---

## Behavior Location

- Feature behavior → `domain/feature`
- Effect lifecycle → `domain/effect`

Example:

- Sneak Attack → feature handler
- Rage → feature applies Rage effect
- Rage effect → lifecycle handler, spawns Raging feature on actor
- Charmed → effect spawns Charmed feature; feature provides behavioral hooks

---

# Save / Load

State is persisted as a **snapshot**.

- `state.State` is serialized directly
- All state fields are simple types or structs of simple types
- Keys (`FeatureKey`, `EffectKey`, etc.) are stored — never full spec objects
- On load, factories reconstruct `[]feature.Feature` and `[]effect.Effect` from keys + instance data
- Cached hook/lifecycle slices are rebuilt by calling `feature.Manager.Add` / `effect.Manager.Add` for each loaded instance — never deserialized directly
- Ephemeral per-turn data (`UsedThisTurn bool`) is reset at turn boundaries via events, not at load time

---

# Progression

_(planned — `internal/domain/progression/` does not yet exist)_

Level-up and character creation should emit events:

- `GrantFeature`
- `SpellLearned`
- `ResourceMaxIncreased`

Reducers apply them.

---

# Game and Controller Responsibilities

## `internal/game` — global orchestration

`game.Game` owns:

- Authoritative `*state.State`
- Turn order and initiative (`CombatState`, `ExplorationState`)
- Dispatching intents to resolvers via `Route(intent)`
- Injecting `rand.RNG` into `resolve.Ctx`
- Constructing and injecting `trace.Sink` (always a `MultiSink` wrapping the caller-supplied sink and an internal `CaptureSink` for the UI bridge)
- Applying reducers via `Apply([]events.Event)`
- Building snapshots for UI and save adapters
- Holding a `Controller` per actor

`game.Server` drives the game loop:

- `Run()` alternates `runCombatTurn` / `runExplorationTurn` based on mode
- `processEvents` applies each event, then calls `collectReactions` to handle any reaction windows opened by that event
- Player reactions arrive via a `CommandIntent` channel; AI reactions are constructed directly
- Snapshots and `EventSnapshot` / `EventReaction` server events are pushed to the UI after each turn step

Domain remains pure.

## `internal/domain/controller` — per-actor action manager

`Controller` is the interface between the game loop and an actor's decision-making:

```go
type Controller interface {
    ID() types.ActorID
    NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
    Reroll(reason string) bool
}

type ControllerCtx struct {
    Sink trace.Sink
}
```

Two implementations:

- **`AIController`** — iterates available actions from `TurnCtx`, scores them, returns the chosen intent immediately; `Reroll` returns true
- **`PlayerController`** — stub; the game `Server` drives player turns by reading intents from a `CommandIntent` channel rather than calling `NextIntent`; `Reroll` delegates to an injected callback provided by the server

`TurnCtx` is a read-only view (`ActorID`, `*state.State`, `*registry.Registry`). Controllers never mutate state; they only produce intents.

### Why controller is in domain

`controller` lives in `domain/` — not alongside `game` — because its interface carries **functional** dependencies: `Reroll` directly affects roll outcomes and therefore game state. This is categorically different from `trace`, where every `Sink.Emit` call could be removed with no change to game results. Functional dependencies must be explicit in the import graph. Hiding them behind a local interface in `resolve` (the way `Combatant` is defined locally) would be architecturally dishonest.

`controller` does **not** import `game` — the dependency flows one way: `game` → `domain/controller`.

---

# Snapshot / View Layer

_(planned — `adapters/ui/view` does not yet exist)_

UI view structs will live in:

```
adapters/ui/view
```

In the meantime, `game.Snapshot` and its sub-structs (`ActorSnapshot`, `CombatSnapshot`, `ExplorationSnapshot`, `WorldSnapshot`) serve as the data contract between the game loop and the UI. These live in `internal/game/snapshot.go`.

View structs derive from:

- state
- registry
- rules

Domain tests must not depend on view structs.

---

# Trace System

All observability — debug output, UI log feed, file logs — goes through `internal/trace`.

## Sink Interface

```go
type Sink interface {
    Emit(Event)
    BeginSpan(e Event) (span Sink, end func(fields map[string]any))
    Close() error
}
```

Domain packages that need to emit traces receive a `trace.Sink` injected by the controller. They never import concrete sink types or construct sinks themselves.

## Two-Tier Event Pattern

### Typed Events — UI-visible game facts

Domain packages define typed event structs for game-meaningful facts. These implement `trace.Event` and return `true` from `SendToBridge()`, routing them to the UI via the `RingBufferSink`.

```go
sink.Emit(&AttackRollEvent{
    ActionID:  ctx.ActionID,
    Attacker:  attacker.ID(),
    Defender:  defender.ID(),
    Roll:      rollResult.RawRoll,
    Mod:       rollCtx.StatModifier + rollCtx.FlatBonus,
    Total:     rollResult.Total,
    AC:        defenderAC,
    Hit:       ctx.Hit,
    Natural20: rollResult.Natural20,
    Advantage: rollResult.Advantage,
})
```

Typed event structs embed the required `trace.Event` methods and set `SendToBridge() bool { return true }`.

### `EventRaw` — Debug and internal instrumentation

`EventRaw` is for pipeline phases, hook counts, and internal traces that should never reach the UI. `SendToBridge()` returns `false`.

```go
sink.Emit(&trace.EventRaw{
    Lvl:  trace.Debug,
    Scp:  trace.ScopeCombat,
    Name: trace.EventHookPhase,
    Fields: map[string]any{
        "phase":      "BeforeAttack",
        "hook_count": len(attacker.Features.BeforeAttack),
    },
})
```

Use `EventRaw` while prototyping. Once an event is stable and UI-relevant, promote it to a typed struct.

## Spans

Use spans to group related events (e.g. a full attack resolution):

```go
span, end := sink.BeginSpan(&trace.EventRaw{
    Lvl:  trace.Debug,
    Scp:  trace.ScopeCombat,
    Name: trace.EventAttackRollStart,
})
defer end(map[string]any{"hit": ctx.Hit, "roll": ctx.RollTotal})

// Events emitted on `span` are automatically stamped with the span ID
span.Emit(...)
```

Child spans nest by setting `ParentSpanID` from the parent span's ID.

## Levels and Scopes

| Level | Use |
|---|---|
| `Debug` | Internal pipeline phases, hook counts, roll details (`EventRaw`) |
| `Info`  | Meaningful game events visible in the UI log (typed events) |
| `Warn`  | Unexpected but recoverable states |
| `Error` | Failures that break expected flow |

Predefined scope constants: `ScopeCombat`, `ScopeSpell`, `ScopeAction`, `ScopeMovement`, `ScopeHook`, `ScopeAI`, `ScopeGame`.

## Sinks

| Sink | Purpose |
|---|---|
| `NopSink` | Production default — discards everything |
| `FileSink` | Writes JSON Lines to a file |
| `RingBufferSink` | Fixed-size circular buffer; UI polls `Recent(n)` or `Filter(scope, level)` |
| `MultiSink` | Fans out to multiple sinks (e.g. file + ring buffer) |
| `CaptureSink` | In-memory capture for tests |

## UI Bridge

`SendToBridge()` controls routing:
- Typed events return `true` — they flow through the `RingBufferSink` to the UI view layer
- `EventRaw` returns `false` — stays server-side (file log only)

---

# Testing Strategy

## Domain Tests

- Tests live in the same package as the code they test (`package foo`, not `package foo_test`) — this gives direct access to unexported types and avoids artificial indirection
- Exception: `hooks/constructors_test.go` stays `package hooks_test` to avoid an import cycle (`hooks` test → `testutil` → `hooks`)
- Assert events
- Assert final state
- Use `testutil.FixedRNGVal` or `testutil.SeqRNG` for deterministic dice
- Use `trace.NewCaptureSink()` to assert trace events or verify hook phases fired
- Avoid full ActorView comparisons

## Reducer Tests

- Deterministic
- Preserve invariants

## Optional

- Golden log tests at adapter layer
- `CaptureSink.Filter(scope, level)` for targeted trace assertions

---

# Stop Signs (Architecture Violations)

- `controller` importing `game` (cycle: game → controller → game)
- `state` importing `resolve`
- Code outside `domain/state` calling Actor mutation methods (`applyDamage`, `addEffect`, etc.) — they are intentionally unexported; all state mutation goes through `state.Reduce`
- Features mutating state directly
- `Activate()` mutating feature state (e.g. incrementing a use counter) — must be pure; use count is updated via `ActivateFeature` event → reducer calls `f.Use()`
- Reducers rolling dice
- UI types in state
- Events carrying full objects or specs
- Separate spell engine
- Hooks importing `state`
- Hooks looking up actor state directly (hooks receive pre-computed values)
- Effects implementing hook interfaces
- `FeatureInstance` holding complex objects or behavior
- Domain packages importing `internal/rand` directly (only `game` injects `rand.RNG`)
- Direct `math/rand` usage anywhere outside `internal/rand`
- Domain packages constructing concrete sinks (`FileSink`, `RingBufferSink`, etc.) — only `controller` builds sinks
- Using `fmt.Println` or `log.*` instead of `sink.Emit()`
- Using `EventRaw` for game facts that belong in the UI — promote to a typed event struct
- Confusing `trace.Event` with `internal/domain/events.Event` — they are completely separate channels; `trace` is observability, `events` drives state and reactions
- Emitting domain outcomes through `trace.Sink` instead of returning them in `[]events.Event`
- Using `trace.Sink` as a substitute for returning domain events from the resolver

---

# Minimum Vertical Slice

1. AttackIntent
2. CastSpellIntent (attack-roll + save spell)
3. One condition effect with duration (spawns a feature)
4. One passive feature modifier
5. One reactive feature rider
6. Item that applies effect or casts spell
7. Level-up via progression events

If something does not fit this model, fix the model.

---

# Glossary

- **Key** — stable content identifier
- **Instance ID** — runtime identity
- **Intent** — requested action
- **Event** — fact
- **Reducer** — state transition
- **Feature** — behavior provider; implements hook interfaces
- **Effect** — lifecycle state; spawns features when applied
- **feature.Manager** — actor's active features with pre-indexed hook caches (formerly called FeatureSet in design notes)
- **EffectManager** — actor's active effects with lifecycle caches
- **Hook** — interface implemented by features for pipeline dispatch
- **Game** — `internal/game.Game`; owns global state, turn order, and orchestrates the game loop
- **Controller** — `internal/domain/controller.Controller`; per-actor decision-maker; AI or player
- **TurnCtx** — read-only view of state passed to a Controller each turn (`ActorID`, `*state.State`, `*registry.Registry`)
- **ControllerCtx** — per-call context passed alongside TurnCtx; carries `trace.Sink`
- **RNG** — randomness interface; only `internal/rand` implements it; injected by `game` into `resolve.Ctx`
- **Sink** — `trace.Sink`; receives emitted trace events; injected by `game`; domain never constructs one
- **Span** — grouped trace events sharing a SpanID; created via `sink.BeginSpan()`
- **SendToBridge** — `trace.Event` method; `true` means the event reaches the UI ring buffer

---

This document is authoritative. Any architectural change must update this file first.
