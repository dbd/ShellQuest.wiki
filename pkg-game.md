# Game & Server

Package: `internal/game`

## Purpose

The game package is the orchestration layer. It owns the authoritative `*state.State`, coordinates turn order, dispatches intents to resolvers, applies resulting events, and broadcasts snapshots to connected clients. It imports domain, controller, trace, and adapters — nothing imports it except the main binary and the client UI.

---

## Game Struct (`game.go`)

`Game` holds `*state.State`, the injected `rand.RNG` (its position is saved as the `rng_state` game param and restored when `NewGame` applies `Config.Params`), a `trace.Sink` (wrapped in a `MultiSink` with an internal `CaptureSink`), the feature behavior registry, a map of actor IDs to controllers, a map of actor IDs to cached `TurnCtx` values, the current mode, and combat/exploration state.

`State` is passed to `NewGame` separately from the `Config` struct. `NewGame` wraps the provided `Sink` in a `MultiSink` together with a `CaptureSink` for snapshot log draining.

`AddController(actorID, controller)` maps an actor to its controller and caches its `TurnCtx`.

`Game` provides lookup closures that the resolve package needs — `CombatantLookup`, `ActivatorLookup`, `HoarderLookup`, `ReactorLookup`, `CasterLookup`, `TurnActorLookup`, and `ControllerLookup` all wrap `g.state.Actors[id]` (or `g.controllers[id]`) since `*state.Actor` satisfies all resolve interfaces. `resolveCtx(sink, opID)` bundles them with the RNG, the world, the operation's span and its `OperationID`.

`g.react` is the `ReactFunc` that offers an applied event to one actor's controller. The server sets it to `Server.react`; with none set, `Apply` opens no windows.

---

## Server (`server.go`)

The `Server` wraps `Game` with a communication layer. It holds the `cmds` and `events` channels, a `playerInputs` map (one `chan intent.Intent` per player actor), a `sync.RWMutex`, and a cached `Snapshot`.

`NewServer(g, cmds, evs)` constructs the server. For each `*PlayerController` it creates a dedicated `chan intent.Intent` and wires the callbacks that reach the client: `PromptFunc` (`sendPrompt`: an `EventPrompt`, then waits for `IntentPromptResponse`), `ActionsFunc` (an `EventActions` with the actor's activation options) and `ReactionFunc` (an `EventReaction` with the reaction options). It sets `g.react = s.react`. `Run(ctx ServerCtx)` starts the event loop goroutine and enters the turn loop.

The server only pins and refuses: which options exist, whether a reaction is eligible and what an intent does are decided by the controllers and the resolvers.

### Turn Loop

The turn loop calls `runCombatTurn` or `runExplorationTurn` based on mode, then calls `checkTransition()` and rebuilds the snapshot. Each turn opens a `turn` span (`beginTurn`) that every operation of the turn nests under. Both turn runners repeat `act` until the turn ends:

1. `act` builds a `ControllerCtx` (`Emit` captures the intent; `NextIntent` is `nextActionIntent` for a player) and calls `ctrl.Act` — the same path for AI and player.
2. It refuses the wrong kind of intent for an action wait: anything that isn't `OriginController` (a reaction, a turn start, an internal stage such as `IntentAttackRoll`), and an `IntentAttack` with an empty cost or one containing `CostFree`. A refusal is logged as a `RouteError` and applies nothing.
3. It pins the intent to the acting actor with `WithActor`, so a controller can't act for someone else, then applies it with `Game.Apply` under the turn span. A resolver error is logged; only the controller's own error is returned.
4. `TurnEnded` among the applied events → `AdvanceTurn` and return.
5. `runExplorationTurn` additionally watches for `events.Attack` → calls `EndExploration` + `StartCombat` and returns, so the outer loop runs the first combat turn. The interrupted exploration turn gets no `TurnEnded`, so no `Dispel` runs for it.

### react

`react(sink, actorID, ev)` is the game's reaction passthrough. It calls `ctrl.React(cctx, turn, ev)`; the controller decides whether `ev` opens a window for its actor (see [Controller](pkg-controller.md)). Whatever comes back is refused unless it is an `IntentReact` (`OriginReaction`) naming a feature, and is pinned to the reactor and to `ev` before `Apply` applies it.

### Event Loop (goroutine)

A separate goroutine reads from `s.cmds`:
- `CommandIntent` — routes the intent to the correct `playerInputs[actorID]` channel for the turn loop.
- `CommandJoin` — sends the cached `s.snap` to the events channel.
- `CommandSave` — queued onto `saveReqs` (buffered; a full queue drops the request with an error event). The event loop never saves and never blocks on the queue, because it also forwards the player intents a pending reaction or prompt waits on.

### Saves at Action Boundaries

Saves read live state, so they run only on the turn-loop goroutine via `saveNow(path)`, which calls `save.SaveState` with current state, world, worldSpec, game params, and ID counters. The turn loop takes queued saves at action boundaries only:
- `handleSaves()` before each `ctrl.Act`.
- `nextActionIntent(actor)` — the player's action `NextIntent` — `select`s on `playerInputs[actor]` and `saveReqs`, saving and continuing to wait.

Reaction and prompt waits (`react`, `sendPrompt`) read `playerInputs` directly and are not boundaries; a save requested during one is taken at the next boundary.

---

## Command / ServerEvent Protocol (`command.go`)

Commands flow client → server; server events flow server → client. In-process channel protocol only.

**Commands:** `CommandJoin`, `CommandIntent{ActorID, Intent}`, `CommandSave{Path}`.

**Server events:**
- `EventSnapshot`.
- `EventActions{ActorID, Options}` — the actor's activation options (`[]types.FeatureOption`), sent before each of its actions. It replaces the options the client holds for that actor.
- `EventReaction{ActorID, ReactionOptions}` — asks the actor to choose a reaction; sent only when at least one option is available. It replaces any reaction prompt still pending. Unavailable options are listed with their reason.
- `EventPrompt{ActorID, Prompt}` — a feature's prompt (Lucky, Tactical Mind, level-up class choice).

---

## Snapshot (`snapshot.go`)

`Snapshot` contains: `Actors` map (name, HP, dead, groups, equipped weapon/armor), `Mode`, `CombatSnapshot` (order, current actor, round), `ExplorationSnapshot` (order, current), `WorldSnapshot` (world spec + actor positions), and `LogEvents` (trace events drained from `CaptureSink` each turn filtered by `SendToBridge()`).

The snapshot carries no activation list: the player controller sends the actor's options in `EventActions`.

Snapshots are built under `sync.RWMutex` and cached in `s.snap`.

---

## Mode (`mode.go`)

Two modes: `CombatMode` and `ExplorationMode`.

`checkTransition()` is called after each turn. If in `CombatMode` and all hostile actors are dead, it transitions to `ExplorationMode`.

Exploration → combat transition happens inside `runExplorationTurn`: when an `events.Attack` event is returned by the resolver, the server calls `EndExploration` + `StartCombat` with all combatants, then returns.

`allEnemies()` uses `rules.IsHostile` for faction checks.

---

## Turn Management (`turn.go`)

In combat mode, `AdvanceTurn()` increments an index into the initiative order, wrapping back to 0 increments the round counter, and applies `IntentStartTurn` for the new current actor as its own operation (`startTurn`; `TurnNumber` is the round). In exploration mode, it wraps an index across all actors with no round counter and starts the turn the same way.

---

## Apply (`apply.go`)

`Apply(sink, intent)` is the driver: it resolves one intent as one **operation** and returns every event applied under it.

1. Give the operation a new `OperationID` and open its span (named after the intent) in `sink`.
2. `resolve.Route` the intent with `g.resolveCtx(span, opID)`.
3. Reduce all of the result's events in order (`reduce` drains each event's reducer and `OnEvent` follow-ups depth-first; follow-ups open no windows). They happen at once, so every window sees all of them applied.
4. Offer each event, in order, to every actor in turn order through `g.react` (`window`). Each chosen reaction is applied as a nested operation before the next actor is offered the event, so a later reactor sees what an earlier one did.
5. Apply the follow-ups in `Result.Next` in order, each as a nested operation.

**Errors:** a resolver error discards that call's whole result. `Apply` returns only its own resolver's error; a nested operation's error ends only that operation and is recorded in its span.

**Returned events:** every event applied under the operation, in order — the result's events and their reducer follow-ups, then the reactions' events, then the follow-ups' events.

`Route(intent)` (`route.go`) resolves an intent without applying it, for callers that only need the result. The intent→resolver switch lives in `resolve` (see `pkg-resolve.md`); `game` owns everything about when to route and what happens to the result: `Apply`, reaction windows, turn order and save boundaries. Unknown intents return `resolve.ErrUnknownIntent`.

---

## Exploration and Combat State (`exploration.go`, `combat.go`)

`StartCombat` calls `roll.SortedInititiave` to establish turn order, sets `g.mode = CombatMode`, and starts the first actor's turn (`startTurn(1)`: `IntentStartTurn` applied as its own operation).

`StartExploration` calls `roll.SortedInititiave`, sets `g.mode = ExplorationMode`, and starts the first actor's turn the same way. Called automatically when transitioning out of combat.

A mode transition starts a new turn, so the first actor's budget resets and observers such as `Raging` see the turn start. Only the first actor's turn starts; everyone else's starts when `AdvanceTurn` reaches them. Loading never calls these (mode and order restore from `Game` params), so a load doesn't start a turn.

Both `EndCombat` and `EndExploration` are stubs with no cleanup logic yet.

---

## Trace Events (`events.go`)

`RouteError` is a `trace.Event` with `SendToBridge() = true` — routing errors are player-visible in the log. The server emits it on the turn's span when it refuses an intent or when `Apply` returns a resolver error.

---

## What Is Missing

- **`EndCombat` / `EndExploration`** — stubs; no cleanup logic.
- **`NewGame` with no `Sink`** — panics on the first trace emit, because `MultiSink` holds the nil sink. Tests pass `trace.NopSink{}`.

---

## Next Steps

- Implement `EndCombat` with state cleanup (reset reactions, clear concentration, etc.).
