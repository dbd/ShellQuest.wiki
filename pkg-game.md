# Game & Server

Package: `internal/game`

## Purpose

The game package is the orchestration layer. It owns the authoritative `*state.State`, coordinates turn order, dispatches intents to resolvers, applies resulting events, and broadcasts snapshots to connected clients. It imports domain, controller, trace, and adapters — nothing imports it except the main binary and the client UI.

---

## Game Struct (`game.go`)

`Game` holds `*state.State`, the injected `rand.RNG` (its position is saved as the `rng_state` game param and restored when `NewGame` applies `Config.Params`), a `trace.Sink` (wrapped in a `MultiSink` with an internal `CaptureSink`), the feature behavior registry, a map of actor IDs to controllers, a map of actor IDs to cached `TurnCtx` values, the current mode, and combat/exploration state.

`State` is passed to `NewGame` separately from the `Config` struct. `NewGame` wraps the provided `Sink` in a `MultiSink` together with a `CaptureSink` for snapshot log draining.

`AddController(actorID, controller)` maps an actor to its controller and caches its `TurnCtx`.

`Game` provides lookup closures that the resolve package needs — `CombatantLookup`, `ActivatorLookup`, `HoarderLookup`, `ReactorLookup`, `CasterLookup`, `TurnEnderLookup`, and `ControllerLookup` all wrap `g.state.Actors[id]` since `*state.Actor` satisfies all resolve interfaces. `ActorPosLookup` is provided directly as `g.state.World.PosOf`.

---

## Server (`server.go`)

The `Server` wraps `Game` with a communication layer. It holds the `cmds` and `events` channels, a `playerInputs` map (one `chan intent.Intent` per player actor), a `sync.RWMutex`, and a cached `Snapshot`.

`NewServer(g, cmds, evs)` constructs the server. For each `*PlayerController` it creates a dedicated `chan intent.Intent` and wires `pc.RerollFunc = s.sendReroll`. `Run(ctx ServerCtx)` starts the event loop goroutine and enters the turn loop.

### Turn Loop

The turn loop calls `runCombatTurn` or `runExplorationTurn` based on mode, then calls `checkTransition()` and rebuilds the snapshot. Both turn runners share the same structure:

1. Build `ControllerCtx` with `Emit`, `Done`, and `NextIntent` callbacks:
   - `Emit` captures the intent into a local variable.
   - `NextIntent` blocks on `s.playerInputs[actor]` (player) or is never called (AI, which calls `Emit` directly in `Act`).
2. Call `ctrl.Act(cctx, tctx)` — works identically for AI and player; no separate path.
3. `endTurnFor(actor, emitted)` pins an emitted `IntentEndTurn` to the current actor (`IntentEndTurn{TargetActorID: actor}`), so a controller can't end someone else's turn. The intent carries no turn flags: `ResolveEndTurnIntent` reads the actor's `TurnBudget`.
4. Route the intent to get events; call `processEvents`.
5. Scan returned events: `TurnEnded` → call `AdvanceTurn` and return.
6. `runExplorationTurn` additionally watches for `events.Attack` → calls `EndExploration` + `StartCombat` and returns, so the outer loop runs the first combat turn. The interrupted exploration turn gets no `TurnEnded`, so no `Dispel` runs for it.

### processEvents

`processEvents(evts)` applies events one at a time via `game.Apply`, checking after each event whether it opens a reaction window (`reactionCtxFor`). Reactions collected by `collectReactions` are prepended to the stack so they apply before the next pending event.

### collectReactions

Iterates turn order, checking each actor's `hooks.Of[hooks.Reaction](actor.Hooks())` and `rules.CanReact`. For player actors it pushes an `EventReaction` to the events channel before blocking on `NextIntent`. For AI actors it calls `ctrl.React` directly. The same `ControllerCtx` callback pattern applies to both.

### Event Loop (goroutine)

A separate goroutine reads from `s.cmds`:
- `CommandIntent` — routes the intent to the correct `playerInputs[actorID]` channel for the turn loop.
- `CommandJoin` — sends the cached `s.snap` to the events channel.
- `CommandSave` — queued onto `saveReqs` (buffered; a full queue drops the request with an error event). The event loop never saves and never blocks on the queue, because it also forwards the player intents a pending reaction or prompt waits on.

### Saves at Action Boundaries

Saves read live state, so they run only on the turn-loop goroutine via `saveNow(path)`, which calls `save.SaveState` with current state, world, worldSpec, game params, and ID counters. The turn loop takes queued saves at action boundaries only:
- `handleSaves()` before each `ctrl.Act`.
- `nextActionIntent(actor)` — the player's action `NextIntent` — `select`s on `playerInputs[actor]` and `saveReqs`, saving and continuing to wait.

Reaction and prompt waits (`collectReactions`, `sendPrompt`) read `playerInputs` directly and are not boundaries; a save requested during one is taken at the next boundary.

---

## Command / ServerEvent Protocol (`command.go`)

Commands flow client → server; server events flow server → client. In-process channel protocol only.

**Commands:** `CommandJoin`, `CommandIntent{ActorID, Intent}`, `CommandSave{Path}`.

**Server events:** `EventSnapshot`, `EventReaction{ReactionOptions, Trigger}`, `EventReroll{Trigger}`.

`ReactionOption` implements `list.Item` (`Title`, `Description`, `FilterValue`) for direct use in the TUI list.

---

## Snapshot (`snapshot.go`)

`Snapshot` contains: `Actors` map (name, HP, dead, groups, equipped weapon/armor), `Mode`, `CombatSnapshot` (order, current actor, round), `ExplorationSnapshot` (order, current), `WorldSnapshot` (world spec + actor positions), and `LogEvents` (trace events drained from `CaptureSink` each turn filtered by `SendToBridge()`).

Each actor's `ActivateableFeatures` lists only the activatables that pass `resolve.CanActivate` (turn budget, then the feature's `CanActivate`). An option the resolver would reject is hidden, not shown and then failed: while raging only Extend Rage is listed, and once the Bonus Action is spent neither is.

Snapshots are built under `sync.RWMutex` and cached in `s.snap`.

---

## Mode (`mode.go`)

Two modes: `CombatMode` and `ExplorationMode`.

`checkTransition()` is called after each turn. If in `CombatMode` and all hostile actors are dead, it transitions to `ExplorationMode`.

Exploration → combat transition happens inside `runExplorationTurn`: when an `events.Attack` event is returned by the resolver, the server calls `EndExploration` + `StartCombat` with all combatants, then returns.

`allEnemies()` uses `rules.IsHostile` for faction checks.

---

## Turn Management (`turn.go`)

In combat mode, `AdvanceTurn()` increments an index into the initiative order, wrapping back to 0 increments the round counter, and applies `TurnStarted` for the new current actor (`TurnNumber` is the round). In exploration mode, it wraps an index across all actors with no round counter and applies `TurnStarted` the same way.

---

## Apply and Route (`apply.go`, `route.go`)

`Apply(events)` works through a queue, calling `state.Reduce(g.state, e)` for each event and prepending the follow-ups it returns (from reducers and `OnEvent` observers), so they apply before the rest of the batch.

`Route(intent)` calls `resolve.Route(g.resolveCtx(), intent)` and returns the events without applying them. The intent→resolver switch lives in `resolve` (see `pkg-resolve.md`); `game` owns everything about when to route and what happens to the events: `Apply`, reaction windows in `processEvents`, turn order and save boundaries. Unknown intents return `resolve.ErrUnknownIntent`.

---

## Exploration and Combat State (`exploration.go`, `combat.go`)

`StartCombat` calls `roll.SortedInititiave` to establish turn order, sets `g.mode = CombatMode`, and applies `TurnStarted{TurnNumber: 1}` for the first actor in the order.

`StartExploration` calls `roll.SortedInititiave`, sets `g.mode = ExplorationMode`, and applies `TurnStarted` for the first actor. Called automatically when transitioning out of combat.

A mode transition starts a new turn, so the first actor's budget resets and observers such as `Raging` see the turn start. Only the first actor's turn starts; everyone else's starts when `AdvanceTurn` reaches them. Loading never calls these (mode and order restore from `Game` params), so a load doesn't start a turn.

Both `EndCombat` and `EndExploration` are stubs with no cleanup logic yet.

---

## Trace Events (`events.go`)

`RouteError` is a `trace.Event` with `SendToBridge() = true` — routing errors are player-visible in the log. Emitted via `g.sink.Emit(NewRouteError(err))` whenever `Route()` returns an error.

---

## What Is Missing

- **`EndCombat` / `EndExploration`** — stubs; no cleanup logic.
- **Concentration check dispatch** — `DealDamage` events against a concentrating actor should trigger `ConcentrationCheck`.
- **`NewGame` with no `Sink`** — panics on the first trace emit, because `MultiSink` holds the nil sink. Tests pass `trace.NopSink{}`.

---

## Next Steps

- Implement `EndCombat` with state cleanup (reset reactions, clear concentration, etc.).
- Wire concentration check after `DealDamage` reduction when the target is concentrating.
