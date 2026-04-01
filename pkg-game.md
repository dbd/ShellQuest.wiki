# Game & Server

Package: `internal/game`

## Purpose

The game package is the orchestration layer. It owns the authoritative `*state.State`, coordinates turn order, dispatches intents to resolvers, applies resulting events, and broadcasts snapshots to connected clients. It imports domain, controller, and trace — nothing imports it except the main binary.

---

## Game Struct (`game.go`)

`Game` holds `*state.State`, the injected `rand.RNG`, a `trace.Sink` (wrapped in a `MultiSink` with an internal `CaptureSink`), the feature behavior registry, a map of actor IDs to controllers, and the current combat/exploration state.

`State` is passed to `NewGame` separately from the `Config` struct. `NewGame` wraps the provided `Sink` in a `MultiSink` together with a `CaptureSink` for snapshot log draining.

`Game` provides lookup closures that the resolve package needs — `CombatantLookup`, `ActivatorLookup`, `HoarderLookup`, and `ReactorLookup` all wrap `g.state.Actors[id]` since `*state.Actor` satisfies all four resolve interfaces. `ActorPosLookup` is provided directly as `g.state.World.PosOf`.

`AddController(actorID, controller)` maps an actor to its controller. The server calls `NextIntent` on it each turn.

---

## Server (`server.go`)

The `Server` wraps `Game` with a communication layer. It holds the `cmds` and `events` channels, an internal `intents` bridge channel, a `sync.RWMutex`, and a cached `Snapshot`.

`NewServer(g, cmds, evs)` constructs the server. `Run(ctx ServerCtx)` starts the event loop goroutine and blocks in the turn loop until `ctx.Cancel` is true.

The `intents` channel is an internal bridge: the event loop goroutine forwards `CommandIntent` values from `cmds` to `intents`, which the turn loop reads when blocked on player input.

### Event Loop

The event loop goroutine reads from `s.cmds`:
- `CommandJoin`: sends the current cached `s.snap` to `s.events`.
- `CommandIntent`: forwards to `s.intents` for the turn loop.
- `CommandSave`: triggers `save.SaveState` directly.

### Turn Execution

**Combat turn:** Gets the current actor's controller. For `PlayerController` (sentinel), blocks reading from `s.cmds` for the player's `CommandIntent`. For `AIController`, calls `NextIntent`. If intent is nil, skips turn. Routes intent → gets events → applies. Repeats until the actor has no more actions or passes.

**Exploration turn:** Similar but without initiative — actors cycle in order.

---

## Command / ServerEvent Protocol (`command.go`)

Commands flow client → server over the `cmds` channel; server events flow server → client over the `events` channel. This is an in-process channel protocol — not a network protocol.

**Commands:** `CommandJoin` (client join, server replies with current snapshot), `CommandIntent` (wraps an `intent.Intent` for the turn loop), `CommandSave` (triggers `save.SaveState` with a path; handled by the event loop directly).

**Server events:** `EventSnapshot` (normal snapshot after a turn), `EventReaction` (snapshot + reaction options — client must respond with `CommandIntent{IntentReact}`), `EventReroll` (snapshot + trigger reason — client responds with `CommandIntent{IntentReroll{Accepted: bool}}`), `EventModifyRoll` (defined, not yet wired).

`EventReroll` is sent by the server's `sendReroll` method when a feature (e.g., Lucky) calls `ShouldReroll`. The server blocks on `s.intents` for the `IntentReroll` response.

`ReactionOption` implements the bubbletea `list.Item` interface (`Title()`, `Description()`, `FilterValue()`) for direct use in the TUI list.

---

## Snapshot (`snapshot.go`)

A `Snapshot` contains the full renderable state at a point in time: an `Actors` map (name, HP, dead, equipped weapon/armor), `Mode`, `CombatSnapshot` (initiative order, current actor, round), `ExplorationSnapshot` (order, current), `WorldSnapshot` (dimensions and actor positions), and `LogEvents` (trace events drained from the `CaptureSink` each turn).

Snapshots are built under `sync.RWMutex` and cached in `s.snap`. `CommandJoin` responses use the cached snapshot — new clients get an immediate state view without waiting for the next turn.

**Log draining:** `Snapshot()` calls `g.capture.Events` to collect trace events emitted during the turn, filters by `SendToBridge()`, then calls `g.capture.Reset()`. The collected events are attached to `Snapshot.LogEvents` for display in the client log panel.

---

## Mode (`mode.go`)

Two modes: `CombatMode` and `ExplorationMode`. `checkTransition()` is called after each turn — if in combat and all enemies are dead, it transitions to exploration. Exploration → combat transition happens inside `runExplorationTurn` when an attack event appears.

`allEnemies()` uses `rules.IsHostile` for faction checks.

---

## Turn Management (`turn.go`)

In combat mode, `AdvanceTurn()` increments an index into the initiative order; wrapping back to 0 increments the round counter. In exploration mode, it wraps an index across all actors with no round counter.

---

## Apply and Route (`apply.go`, `route.go`)

`Apply(events)` iterates the slice and calls `state.Reduce(g.state, e)` for each event.

`Route(intent)` type-switches on the intent and delegates to the appropriate resolver function (`ResolveAttackIntent`, `ResolveActivateIntent`, `ResolveMoveIntent`, `ResolveReactIntent`, `ResolveEndTurnIntent`). Returns `ErrUnknownIntent` for unrecognized types.

---

## Exploration State (`exploration.go`)

`StartExploration` calls `roll.SortedInititiave` to establish actor order, sets `g.mode = ExplorationMode`. No round counter — exploration has no concept of rounds. `checkTransition` calls `StartExploration` with all `PlayerController` actors when transitioning out of combat.

---

## Combat State (`combat.go`)

`StartCombat` calls `roll.SortedInititiave` to establish turn order, sets `g.mode = CombatMode`. It does not emit any events; `TurnStarted` is emitted by the first `AdvanceTurn()` call.

---

## Trace Events (`events.go`)

`RouteError` is a `trace.Event` that wraps a routing error with `SendToBridge() = true` — routing errors are player-visible (e.g., "can't attack: no action remaining"). The server emits one via `g.sink.Emit(NewRouteError(err))` whenever `Route()` returns an error.

---

## What Is Missing

- **`EndCombat`** — stub; no cleanup logic.
- **`EndExploration`** — stub.
- **Spell routing** — `Route()` has no case for `IntentCast`.
- **`OnTurnEnd` dispatch** — needed for Raging dispel and other end-of-turn features.
- **`EventModifyRoll` handling** — `EventModifyRoll` is defined but no client flow is wired for it yet.

---

## Next Steps

- Dispatch `OnTurnEnd` hooks from the turn loop (needed for Raging dispel).
- Implement `EndCombat` with proper state cleanup.
- Add `IntentCast` case to `Route()` once `resolve_spell.go` exists.
