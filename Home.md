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

## 1) Every Piece of State Has One Mutation Path

The authoritative world state is `domain/state.State`. Each piece of state has exactly one way to change, chosen by who owns it.

**Shared world state** — HP, position, an actor's effect and feature lists, equipment, inventory, XP — changes only through events and reducers:

```
Resolve(Intent) -> Result{Events []Event, Next []Intent}
Reduce(State, Event) -> []Event   // follow-ups, applied before the rest of the batch
```

`Events` are the decided changes. `Next` holds follow-up intents (an attack's attack roll, a reaction's attack or spell), which `game.Apply` resolves later against the state the events and their reaction windows leave behind.

No package outside `state` may mutate it.

**State owned by one feature** — a value only that feature reads and writes, such as `Raging.extended` — changes through the owner's pointer. That includes from `OnEvent`, which runs inside `Reduce`. It is saved through the feature's `ToParams`.

**Resources** (`types.Resource` pools on the actor, which several features may share) are spent by the consuming feature, directly through the actor's pool, at the moment they are used, so the pool is always authoritative. Tactical Mind spending `ResourceSecondWind` in `AfterRoll` is the rule, not an exception: a later roll or prompt in the same action already sees the spend. Second Wind spends through `Use`, which the reducer calls on `ActivateFeature`. The accepted cost: if resolution errors later, the events are dropped but the spend stays.

Turn facts (attacked, moved this turn) are read from the actor's `TurnBudget` where they're needed, never built by the server or carried on intents.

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
3. Emit Events (decided changes) and follow-up intents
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

Events contain IDs and values — never full objects. One carve-out: an event may carry a domain object the resolver already validated, for `OnEvent` observers to read without another lookup (`EquipItem.Item`, `UnequipItem.Item`). Reducers still change state through the actor by ID.

---

# Authoritative Package Tree

```
internal/
  rand/           // RNG interface, Standard, Fixed, NewSeeded

  trace/          // Event interface, EventRaw, Sink interface, levels, scopes, all sink types

  savedata/       // Wire format only: SaveFile, IDCounters, ActorEntry, AreaSpecDTO (no domain types)

  testutil/       // Test stubs: Actor, MockFeatureManager, MockEffectManager, FixedRNG, SeqRNG
                  //   fixtures/ holds the Go content definitions tests register as the global registry

  domain/
    types/        // Stable primitives: IDs, Stats, ActionCost, TurnBudget, Tags, keys, Pos, Distance, Duration
    dice/         // Die type + local RNG interface (never imports rand)

    state/        // Authoritative state: State, Actor, Reduce; Actor mutation methods are unexported
    events/       // Domain pipeline events: Attack, DealDamage, ApplyEffect, GrantFeature, Move, etc.
    intent/       // Intent types: IntentAttack, IntentActivate, IntentMove, IntentReact, IntentEndTurn, etc.

    specs/        // Spec structs only; the definitions are JSON under content/
      class/      // ClassSpec, LevelGrant
      spell/      // SpellSpec, SpellMove
      species/    // SpeciesSpec
      background/ // BackgroundSpec

    faction/      // Group interface, builtin groups (Goblin, Bandit, Adventurer…), Lookup
    registry/     // Registry set (classes, spells, species, backgrounds, items); GlobalRegistry;
                  //   LoadDir reads and checks a content directory

    items/        // Weapon, Armor, Equipable, Consumable interfaces; BaseItem, BaseWeapon, BaseArmor; ItemRegistry
    rules/        // Derived-value queries: AC, SavingThrowBonus, Has*, PayError, Triggered,
                  //   ReactionEligibility, ActivationEligibility, RelationBetween, IsHostile
    targeting/    // TargetMode, TargetSpec, Filter, Relation

    hooks/        // Hook interfaces only; never imports state; receives pre-computed values
    feature/      // Feature interface, Manager (ordered feature list), Registry; class/ and effects/ subdirs
    effect/       // Effect Manager, FeatureTypeKeyForEffect mapping

    area/         // Area struct, tiles, LOS, A* pathfinding, spatial and AoE queries; Space (flood-fill, wall distances)
    procedural/
      area/       // Generator, GeneratedArea, ConnectSpaces, post processors; uses domain/area.Space for placement
      gridgen/    // Grid generators: CellularAutomata on a types.Grid[bool]

    roll/         // roll.Context, ExecuteD20(), SortedInitiative()
    resolve/      // Unified intent pipeline: Route, Result{Events, Next}; ResolveAttackIntent,
                  //   ResolveAttackRollIntent, ResolveCastIntent, ResolveActivateIntent, ResolveMoveIntent,
                  //   ResolveEquipIntent, ResolveReactIntent, ResolveEndTurnIntent; resolve.Ctx

    controller/   // Controller interface (Act/React/Prompt/IsPlayer); AIController; PlayerController;
                  //   ControllerCtx (Emit/Done/NextIntent callbacks); TurnCtx; ActivationOptions, ReactionOptions

  game/           // Game (owns state, RNG, turn order, controllers; Apply drives operations and reaction
                  //   windows); Server (run loop, pinning, mode transitions); Snapshot; Command/ServerEvent types

  adapters/
    save/         // SaveState, Reconstruct, Save, Load — converts between live state and savedata DTOs

  ui/
    tui/          // BubbleTea TUI: model, render, map view, sidebar, log feed, targeting, reactions, reroll

content/          // Item, species, background, class and spell definitions as JSON; read at startup

cmd/
  spsq/           // Main game binary
  espsq/          // Ebitengine game binary
  printarea/      // Dev tool: generate and render an area
  logtail/        // Dev tool: tail trace log output
```

---

# Dependency Rules (Strict)

### Hard Constraints

- `rand` → stdlib only
- `savedata` → stdlib only (no domain types — wire format only)
- `testutil` → `types`, `hooks`, `items`, `dice` (test helper; never imported by production code)
- `types` → stdlib, `dice`
- `dice` → stdlib only (local `RNG` interface; never imports `rand`)
- `state` → `types`, `faction`, `feature`, `feature/class`, `feature/effects`, `effect`, `events`
- `events` → `types`
- `intent` → `types`
- `specs/*` → `types`
- `registry` → `specs/*`, `items`, `types`
- `faction` → `types`
- `rules` → `types`, `faction`, `targeting`, `items`, `specs/class`
- `trace` → stdlib only
- `targeting` → `types`
- `hooks` → `types`, `targeting`, `intent`
- `feature` → `types`, `events`, `hooks`, `registry`
- `effect` → `types`, `events`, `registry`
- `resolve` → `intent`, `state`, `events`, `types`, `registry`, `rules`, `feature`, `effect`, `hooks`, `dice`, `items`, `roll`, `controller`
- `progression` → `types`, `state`, `events`, `registry` (planned)
- `controller` → `types`, `state`, `registry`, `intent`, `rules`, `targeting`, `hooks`, `trace`
- `procedural/area` → `domain/area`, `procedural/gridgen`, `types`, `rand`
- `procedural/gridgen` → `types`, `rand`
- `game` → `domain/*`, `trace`, `rand`, `savedata`; injects `rand.RNG` and `trace.Sink` into `resolve.Ctx`
- `adapters/save` → `state`, `area`, `types`, `registry`, `feature`, `effect`, `faction`, `savedata`, `rand`, `procedural/area`
- `ui/tui` → `game` (type assertions on log event structs only), `trace`, `types`; communicates via `Command`/`ServerEvent` channels
- **Domain must never import adapters or ui**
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
- `Area *area.Area` — spatial state (actor positions, tile map)
- `AreaSpec types.AreaGenerationSpec` — the spec the area was generated from, so save/load can regenerate it
- `Sink trace.Sink` — observability sink injected by `game`

Each `Actor` contains:

- Identity (`ActorID`, name, groups)
- Progression (`ClassLevels`)
- Resources (HP, spell slots, movement speed, action economy `TurnBudget`)
- Inventory/equipment references
- `knownSpells map[SpellKey]SpellSpec` — per-actor spell copies with `Prepared` state; reduces to `map[SpellKey]bool` on save
- `concentrating SpellKey` — active concentration spell; zero value means none
- `features feature.Manager` — active feature instances, in order
- `effects effect.Manager` — active effect instances with lifecycle caches

`State` does NOT contain behavior.

### feature.Manager

`feature.Manager` is an interface holding the actor's active feature instances as an ordered list:

```
Manager interface {
    Add(f Feature); Remove(id) bool
    Has(id) bool; HasType(key) bool; Get(id) (Feature, bool)
    All() []Feature
}
```

The manager has no hook index. Resolvers fetch an actor's providers once with `hs := actor.Hooks()` (a fresh `[]hooks.Feature`) and filter by type at each dispatch site with `hooks.Of[hooks.X](hs)`. Adding a hook touches only the hook interface, the implementing feature (plus its `var _ hooks.X = (*F)(nil)` assertion) and the dispatch site.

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

Each concrete feature struct carries only simple-type instance data relevant to its behavior. All features expose the `feature.Feature` interface (`ID()`, `Type()`, `Name()`, `ToParams()`). `Feature` embeds `types.Saveable`, so every feature is saveable — a feature with no state still saves its `id` (and `class` where it has one). Additional per-feature fields (e.g. `uses int`, `classKey ClassKey`) live on the concrete struct.

Features are constructed through the registry as `NewX(ctx feature.Ctx)`, where `Ctx{OwnerID, ClassKey, CastInstanceID, ID}` carries creation context: the owning actor, the class that granted the feature (set by `GrantFeature.ClassKey` / `ApplyEffect.ClassKey`), the spell cast that spawned it (`ApplyEffect.CastInstanceID`), and the instance ID to reuse on load (`Ctx.InstanceID()` allocates a new ID when it is zero). The factory applies ctx first, then saved params; saved params win. Class-scoped features read their level with `actor.ClassLevel(f.classKey)`, never a hardcoded class.

Invariants:
- No complex objects or behavior-carrying types in instance fields
- State the feature owns is mutated through the feature itself: from the reducer (`f.Use()` on an `ActivateFeature` event) or from its own `OnEvent` handler. Resolvers never mutate it. Resource pools are the exception covered by Invariant 1: the consuming feature spends them when used.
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
- Small payload (IDs and values — never full objects or specs, except the validated item on `EquipItem` / `UnequipItem`; see Invariant 5). Plain data such as `types.RollOutcome` is allowed; interfaces and mutable objects such as `roll.Context` are not
- Returned by resolvers in `Result.Events`
- Fed into `state.Reduce()` by `game` — drives all shared-state changes; `Reduce` then passes each event to every `OnEvent` feature
- Also offered by `game.Apply` to every actor's controller as a possible reaction window (e.g. `events.Attack` carries the roll, so a hit opens Shield's `TriggerHitByAttack` window before the damage is resolved)

### Naming Convention

Events use **present-tense verb phrases** (`DealDamage`, `ApplyEffect`, `GrantFeature`) — not past-tense. They describe what the reducer is instructed to do, not a historical fact. The event being in the pipeline IS the authoritative decision; the reducer materialises it into state.

`events.Attack` is a valid domain event regardless of hit/miss — the reducer is a no-op for it. It carries the attack's `OperationID` and `Roll` (a `types.RollOutcome` whose `DC` is the AC rolled against and whose `Success` is the hit), so a reaction can answer the roll before the follow-up `IntentAttackRoll` decides the damage.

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
- SavingThrowBonus (stat modifier + proficiency bonus for saving throws)
- Resistances
- Advantage/disadvantage
- Action economy

Rules are read-only. Effects influence rule queries passively (e.g. Charmed effect causes `rules.AC` to return a modified value) without participating in hooks.

`SavingThrowBonus(actor Stater, stat types.Stat) int` is the authoritative function for all saving throw modifier lookups. It accounts for stat modifier, proficiency bonus, and will later incorporate spell/feature modifiers without changing call sites. `Stater` requires `Stats()` and `ProficiencyBonus()`.

`MaxSpellSlots(actor Classer) [10]int` computes the actor's maximum spell slots per level by summing effective caster levels across all classes (`FullCaster` = level, `HalfCaster` = ceil(level/2)) and indexing `types.SpellSlotTable`. It uses `registry.GlobalRegistry.Classes.Get(key)` to look up class specs. Warlock pact magic slots are handled separately (not yet implemented).

### Action Economy

Action economy has two concerns kept deliberately separate:

- **Usage** — tracked on `Actor.actionEconomy types.TurnBudget` (event-reduced; reset by `TurnStarted`, incremented by `TurnBudgetSpent`). Only `ActionsUsed`, `AttacksUsed`, `BonusActionUsed`, `ReactionUsed`, `MovementUsed` — no capacity fields.
- **Capacity** — derived at query time by `rules.MaxActions`, `rules.MaxAttacks`, `rules.MaxMovement`. Features and effects will modify these when Extra Attack, Haste, etc. are implemented.

`rules.Has*` functions (`HasAction`, `HasAttack`, `HasBonusAct`, `HasReaction`, `HasMovement`) combine derived capacity with stored usage, and `rules.PayError` gives the readable reason a cost can't be paid.

Controllers build option lists with reasons: `controller.ActivationOptions` and `controller.ReactionOptions` list every option, each marked with why it can't be chosen right now. Both use the same side-effect-free checks the resolvers use, `rules.ActivationEligibility` and `rules.ReactionEligibility` (trigger via `rules.Triggered`, then the reaction budget, a reaction spell's slot, then the feature's `CanReact`), so a list and the resolver can't disagree. The resolver is the authority: it runs the check again on the option chosen and refuses it with the same reason.

---

## Hooks

Hook interfaces live in `domain/hooks`. They define the signatures the resolver dispatches into features.

- **Hooks never import `state`**
- **Hooks receive pre-computed values as parameters — they never look up actor state themselves**
- The resolver builds the call context and pushes derived values into hooks
- Only features implement hook interfaces — effects do not
- Hook contexts that require dice rolling carry a `hooks.RNG` field (local interface: `Roll(sides int) int`). The resolver injects the concrete `rand.RNG` at construction time. Hooks never import `internal/rand` directly.
- `OnEvent` is the one hook dispatched from `state.Reduce` rather than a resolver: every actor's `OnEvent` features see each applied event, in ascending actor-ID order, then feature-list order. Handlers are reducer code: they change only state the feature owns and return follow-up events, and never roll, prompt or route intents. An observed event is an instruction that was processed, not proof it changed anything.

---

## Features

Behavior providers. Implement one or more hook interfaces from `domain/hooks`.

May:

- Modify validation
- Modify resolution
- Add damage
- Apply effects (which may in turn spawn features)
- Observe events (`OnEvent`)

Must emit events instead of mutating shared state; may change state they own (Invariant 1).
Do not import `state`.

### Activatable Features

Features that can be triggered by a player or AI implement `hooks.Activatable`:

```go
type Activatable interface {
    Usable // Feature plus Use(ctx *UseCtx)
    ActivationSpec(a types.ActorIdentity) ActivationSpec
    CanActivate(ctx *ActivationCtx) error
    Activate(ctx *ActivationCtx) (ActivationResult, error)
}
```

**`Activate()` must be pure** — it returns an `ActivationResult` describing what should happen but mutates nothing. The resolver emits an `ActivateFeature` event; the reducer calls `Use` on the `hooks.Usable` feature it names to record the use. This preserves the invariant that all state changes go through events.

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
8. Return `Result{Events, Next}`
9. Reduce the events (outside resolver)
10. Offer each event to every actor in turn order as a reaction window, applying each chosen reaction as a nested operation
11. Resolve the follow-ups in `Next`, each as a nested operation

Steps 9–11 live in `game.Apply`, not in the resolver — resolvers are stateless and only handle steps 1–8 for a single intent.

---

## Reactions

Reactions are **event-driven response windows**, not pipeline interrupts.

- `game.Apply` reduces all of a result's events, then offers each one, in order, to every actor in turn order through `g.react`. `g.react` is the server's passthrough: it calls `ctrl.React(ctx, turn, ev)` and pins the reactor and the event on the `IntentReact` that comes back, refusing any other kind of intent
- The controller decides whether `ev` opens a window for its actor: `controller.ReactionOptions` builds a `hooks.ReactionCtx` with `hooks.NewReactionCtx` and checks each `hooks.Reaction` with `rules.ReactionEligibility`. The triggers are `TriggerLeavesReach` (Opportunity Attack), `TriggerHitByAttack` (Shield) and `TriggerTookDamage`. The AI takes the first available option; the player is asked only when one is available
- A chosen reaction is applied at once as a nested operation (`IntentReact` → `ResolveReactIntent`), so a later reactor sees what an earlier one did. `ResolveReactIntent` finds the selected feature, runs `rules.ReactionEligibility` again, spends the reaction and returns the feature's `Next`: an Opportunity Attack's `IntentAttack` (no cost — the reaction paid) or a reaction spell's `IntentCast`
- A reaction changes the outcome by changing state before the follow-up resolves. Shield applies `Shielded` (+5 AC through `ModifyAC`) in the attack's window, and the `IntentAttackRoll` follow-up recomputes AC, so the same roll misses. There is no "negate" event

---

# Content Model

## SRD Compliance

All game mechanics, features, spells, effects, conditions, and rules **must strictly comply with the D&D SRD 5.2.1**. Do not invent mechanics, abilities, or interactions that are not explicitly stated in the SRD. If a mechanic is not in the SRD, it does not belong in the codebase.

---

## Specs Are Data Only

The spec structs live in:

```
domain/specs/*
```

They do not execute logic. `ClassSpec`, `SpellSpec`, `SpeciesSpec` and `BackgroundSpec` exist; items use `types.ItemTemplate`.

The definitions are not Go. They are JSON files under `content/`, read at startup by `registry.LoadDir` and checked for typing and existence. A definition refers to mechanics by key: a class grants `feature.barbarian.rage`, and the Go feature registered under that key supplies the behavior. Adding or correcting a definition needs no rebuild; a new key or a new mechanic does. See [Content catalogs](content-catalogs.md).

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

`internal/savedata` defines the wire format (`SaveFile`, `IDCounters`, `ActorEntry`, `AreaSpecDTO`) using only stdlib types and JSON tags. It has no domain imports.

`internal/adapters/save` owns the conversion between live state and those DTOs:

- `SaveState` — serializes live `*state.State` + area to a `SaveFile` and writes it to disk
- `Reconstruct` — rebuilds `*state.State` from a loaded `SaveFile`: checks that every saved reference resolves against the loaded content and registered features, then restores ID counters, regenerates the area from the saved spec+seed, and reconstructs actors via the factory
- `Save` / `Load` — raw JSON marshal/unmarshal with version check

Save/load rules:
- All state fields are simple types or structs of simple types
- Keys (`FeatureKey`, `EffectKey`, etc.) are stored — never full spec objects. Weapon and armor items are the exception: they store their template, because items are variable content
- A save that refers to content the loaded directory does not supply fails to load, with every missing reference listed, before anything is restored
- On load, factories reconstruct `[]feature.Feature` and `[]effect.Effect` from keys + instance data
- Cached hook/lifecycle slices are rebuilt by calling `feature.Manager.Add` / `effect.Manager.Add` for each loaded instance — never deserialized directly
- Ephemeral per-turn data (`UsedThisTurn bool`) is reset at turn boundaries via events, not at load time
- Every feature is saved with its instance ID and restored with the same ID, except weapon and armor features: those are derived from the equipped items and rebuilt on load (new IDs, item's granted-feature reference updated). Nothing may hold a weapon or armor feature ID across an action boundary
- New and loaded actors both go through `state.Factory.NewActor`. Its default features (Opportunity Attack, Unarmed Strike) and class, species and background grants run on load too, so each must skip what is already present. Unarmed Strike is equipped only when it was just added
- The game RNG's position is saved as the `rng_state` game param, so a load continues the dice sequence rather than restarting from `rng_seed`
- Saves are taken on the turn-loop goroutine at action boundaries only (before a controller acts, or while a player chooses an action) — never mid-resolution or during a reaction or prompt

---

# Progression

Progression logic lives across `rules`, `state`, `feature`, and `resolve` — there is no standalone `progression/` package.

**XP and leveling flow:**

1. `reduceDealDamage` emits `ActorDied` when damage kills an actor.
2. `reduceActorDied` computes `rules.XPForCR(dead.CR())`, splits it evenly among living hostile actors, and emits one `XpGained` per recipient.
3. `reduceXpGained` adds the XP to the actor and emits one `GrantFeature{LevelUpAvailable}` per level threshold crossed (via `rules.LevelForXP`).
4. `reduceGrantFeature` constructs the `LevelUpAvailable` feature and adds it to the actor.
5. The player activates it via `IntentActivate` → `ResolveActivateIntent`, which calls `ctx.Prompter.Prompt()` so the player chooses a class.
6. `ResolveActivateIntent` rolls `hitDie + CON modifier (floor 1)` and emits `ClassLevelGained{ActorID, ClassKey, HPGain}`.
7. `reduceClassLevelGained` increments the class level, applies the HP gain, and fans out `GrantFeature` events for the new level's grants from the class spec's `Progression` table.
8. `LevelUpAvailable.Activate()` sets `Dispel: true` on `ActivationResult`, causing `ResolveActivateIntent` to emit `ExpireEffect` for the feature immediately — preventing double activation within the same turn.

---

# Game and Controller Responsibilities

## `internal/game` — global orchestration

`game.Game` owns:

- Authoritative `*state.State`
- Turn order and initiative (`CombatState`, `ExplorationState`)
- Mode (`CombatMode` / `ExplorationMode`) and mode transitions
- Driving each intent as one operation with `Apply(sink, intent)`: route it to its resolver, reduce the events, open their reaction windows, then apply the follow-ups (see Unified Resolver Pipeline)
- Injecting `rand.RNG` into `resolve.Ctx`
- Constructing and injecting `trace.Sink` (always a `MultiSink` wrapping the caller-supplied sink and an internal `CaptureSink` for the UI bridge)
- Building snapshots for UI and save adapters
- Holding a `Controller` per actor

`game.Server` drives the game loop:

- `Run()` alternates `runCombatTurn` / `runExplorationTurn` based on mode
- Each action is read from the actor's controller, refused unless it is a controller intent (and, for an attack, paid for), pinned to the actor, and applied with `Game.Apply` under the turn's span
- `react` is the game's reaction passthrough (`g.react`); the server only pins and refuses, it decides nothing about eligibility
- After each turn, `checkTransition()` fires — if all hostile actors are dead, the server transitions from `CombatMode` to `ExplorationMode`
- Snapshots and `EventSnapshot` / `EventReaction` server events are pushed to the UI after each turn step

Domain remains pure.

## `internal/domain/controller` — per-actor action manager

`Controller` is the interface between the game loop and an actor's decision-making:

```go
type Controller interface {
    ID() types.ActorID
    Act(ctx ControllerCtx, turn TurnCtx) error
    React(ctx ControllerCtx, turn TurnCtx, ev events.Event) error
    Prompt(prompt *types.PromptCtx)
    IsPlayer() bool
}

type ControllerCtx struct {
    Sink       trace.Sink
    Emit       func(intent.Intent)   // deliver the chosen intent to the server
    Done       func()                // signal that the actor is finished with this turn step
    NextIntent func() intent.Intent  // block until the server delivers an intent (player only)
}
```

Both AI and player controllers use the same `Act`/`React` + `ControllerCtx` route — there is no separate path for player intents. The difference is implementation: `AIController` computes the intent and calls `ctx.Emit` immediately; `PlayerController` calls `ctx.NextIntent()` to block until the server delivers one from the player input channel.

`TurnCtx` is a read-only view (`ActorID`, `*state.State`, `*registry.Registry`). Controllers never mutate state; they only produce intents.

Two implementations:

- **`AIController`** — iterates available actions from `TurnCtx`, calls `ctx.Emit(intent)` + `ctx.Done()`; takes the first available reaction; `Prompt` answers yes
- **`PlayerController`** — sends the activation options through `ActionsFunc`, then calls `ctx.NextIntent()` to receive the intent from the server's player input channel; in a window with an available reaction it sends the options through `ReactionFunc` and waits for the answer; `Prompt` delegates to `PromptFunc`, which sends an `EventPrompt` to the UI and waits for `IntentPromptResponse`

### Why controller is in domain

`controller` lives in `domain/` because `Prompt` answers (Lucky, Tactical Mind) and reaction choices directly affect roll outcomes and therefore game state. This is categorically different from `trace`, where every `Sink.Emit` call could be removed with no change to game results. Functional dependencies must be explicit in the import graph.

`controller` does **not** import `game` — the dependency flows one way: `game` → `domain/controller`.

---

## `internal/ui/tui` — terminal UI

The TUI is a BubbleTea model. It communicates with the game server exclusively via the `Command`/`ServerEvent` channel pair — it never calls game methods directly.

The one permitted exception: `ui/tui` may import `game` solely to perform type assertions on `ServerEvent` subtypes for display in the log sidebar. It must not call any `game` functions or access game state through any other path.

---

# Snapshot / View Layer

`game.Snapshot` and its sub-structs (`ActorSnapshot`, `CombatSnapshot`, `ExplorationSnapshot`, `AreaSnapshot`) are the data contract between the game loop and the UI. These live in `internal/game/snapshot.go`.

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
- Domain packages constructing concrete sinks (`FileSink`, `RingBufferSink`, etc.) — only `game` builds sinks
- Using `fmt.Println` or `log.*` instead of `sink.Emit()`
- Using `EventRaw` for game facts that belong in the UI — promote to a typed event struct
- Confusing `trace.Event` with `internal/domain/events.Event` — they are completely separate channels; `trace` is observability, `events` drives state and reactions
- Emitting domain outcomes through `trace.Sink` instead of returning them in `[]events.Event`
- Using `trace.Sink` as a substitute for returning domain events from the resolver
- `ui/tui` calling game methods or accessing game state beyond type assertions on `ServerEvent` subtypes
- `savedata` importing domain types — it is wire format only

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
- **Event** — instruction: a decided change the reducer applies; also offered as a reaction window
- **Operation** — one intent applied by `game.Apply`, with its reaction windows and follow-ups nested under it; identified by an `OperationID`
- **Reducer** — state transition
- **Feature** — behavior provider; implements hook interfaces
- **Effect** — lifecycle state; spawns features when applied
- **feature.Manager** — actor's active features as an ordered list; hooks are found with `hooks.Of` (formerly called FeatureSet in design notes)
- **EffectManager** — actor's active effects with lifecycle caches
- **Hook** — interface implemented by features for pipeline dispatch
- **Game** — `internal/game.Game`; owns global state, turn order, and orchestrates the game loop
- **Controller** — `internal/domain/controller.Controller`; per-actor decision-maker; AI or player; uses `Act`/`React` + `ControllerCtx` callbacks
- **TurnCtx** — read-only view of state passed to a Controller each turn (`ActorID`, `*state.State`, `*registry.Registry`)
- **ControllerCtx** — per-call context passed alongside TurnCtx; carries `Sink`, `Emit`, `Done`, `NextIntent` callbacks
- **RNG** — randomness interface; only `internal/rand` implements it; injected by `game` into `resolve.Ctx`
- **Sink** — `trace.Sink`; receives emitted trace events; injected by `game`; domain never constructs one
- **Span** — grouped trace events sharing a SpanID; created via `sink.BeginSpan()`
- **SendToBridge** — `trace.Event` method; `true` means the event reaches the UI ring buffer
- **SavingThrowBonus** — `rules.SavingThrowBonus(actor, stat)` — authoritative saving throw modifier query; accounts for stat modifier, proficiency, and future feature/spell modifiers

---

This document is authoritative. Any architectural change must update this file first.
