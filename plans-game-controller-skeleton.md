# Plan: Game and Controller Skeletons

## Goal

Implement the initial `internal/game` and `internal/controller` packages as skeletons:
enough structure and wiring to run a minimal turn loop with two actors, one player-controlled
and one AI-controlled, exchanging attack intents.

This does **not** include UI rendering, save/load, or net adapters.

---

## Architecture: Client-Server

The game is explicitly client-server, even for local single-player.

```
┌─────────────────────────────────┐     Command      ┌──────────────────────────────────┐
│  Client (TUI / future net)      │ ──────────────►  │  Server (game loop goroutine)    │
│                                 │                  │                                  │
│  Reads snapshots / events       │ ◄──────────────  │  Runs Game, resolvers, reducers  │
└─────────────────────────────────┘    ServerEvent   └──────────────────────────────────┘
```

**Local single-player**: server runs in one goroutine, client in another. They communicate
via a pair of Go channels (`chan Command`, `chan ServerEvent`).

**Future network**: a net adapter goroutine reads commands from a connection and writes to
the same `chan Command` the server already consumes. No changes to game logic required.

---

## Command Flow

```
Client                        Server goroutine
  │                                │
  │  Command{ActorID, Intent}      │
  │ ──────────────────────────►    │  ← server blocks here reading cmds (player turn)
  │                                │    or calls ctrl.NextIntent (AI turn)
  │                          Route(intent) → resolve → Apply(events)
  │                          AdvanceTurn
  │                                │
  │    ServerEvent{Snapshot}       │
  │ ◄──────────────────────────    │
```

The server runs indefinitely. `game.combat` and `game.exploration` determine which phase
is active; the server dispatches accordingly. Only `ServerCtx.Cancel` exits the loop.

---

## Package Responsibilities

| Package | Role |
|---|---|
| `internal/game` | `Game` (state, resolvers, reducers), `Server` (command intake, event output, perpetual turn loop), `CombatState` / `ExplorationState` (phase state) |
| `internal/controller` | `Controller` interface + `TurnCtx` + `ControllerCtx`; `AIController`; `PlayerController` |
| `adapters/net/` *(future)* | Reads commands from wire, writes to `chan Command`; reads `chan ServerEvent`, writes to wire |
| `cmd/dnt-tui/` | Wires channels, spawns goroutines, runs TUI client loop |

Dependency direction: `game` → `controller`. `controller` never imports `game`.

---

## Current Status

### `internal/controller/`

#### `controller.go` ✓
- `Controller` interface: `NextIntent(ControllerCtx, TurnCtx) (intent.Intent, error)`
- `ControllerCtx{Sink trace.Sink}`, `TurnCtx{ActorID, State, Registry}` — correct

#### `player.go` ✓
- Value receiver on `NextIntent`, returns `nil, nil` — correct sentinel behaviour
- `NewPlayer` returns `*PlayerController`; server type-switches on `*PlayerController`

#### `ai.go` — non-determinism intentionally deferred
- Finds first non-self actor, returns `IntentAttack` — correct shape
- Iterates `turn.State.Actors` (a `map`) — random order. Sorting deferred until
  `internal/domain/targeting` and `rules/` exist; those packages will own AI target selection.

---

### `internal/game/`

#### `command.go` ✓
#### `route.go` ✓ — type switch to resolvers; server calls `Apply` after, not `Route` itself
#### `combat.go` ✓ — `StartCombat`, `EndCombat` stubs

#### `turn.go` ✓ — `CurrentActor()` and `AdvanceTurn()` extracted here; both are mode-aware:
- `CurrentActor()`: returns `combat.order[combat.index]` or `exploration.order[exploration.index]`
- `AdvanceTurn()`: emits `TurnEnded` + `TickEffects`, advances index (wraps), emits `TurnStarted`;
  combat tracks round, exploration does not

#### `game.go` ✓
- `AddController(id, ctrl controller.Controller)` type-switches on `*controller.AIController`
  / `*controller.PlayerController` (pointer types, matching what `NewAI`/`NewPlayer` return).
- `ActorLookup` is a `Game` method returning `(resolve.Combatant, bool)` ✓

#### `apply.go` ✓
- `Apply` — calls `state.Reduce` for each event ✓
- `TickEffects()` dead code removed ✓

#### `server.go` ✓
- Perpetual loop dispatches on `g.mode` (CombatMode / ExplorationMode) ✓
- `runCombatTurn` and `runExplorationTurn` both type-switch on controller:
  `*PlayerController` reads from `cmds`; `*AIController` calls `NextIntent` directly ✓
- `runExplorationTurn` additionally scans emitted events for `"Engage"` kind to trigger
  `EndExploration` + `StartCombat(allCombatants())` before applying ✓
- Both turn runners call `AdvanceTurn()` at the end ✓

#### `snapshot.go` ✓
- Populates actors from live state ✓
- `MaxHP: a.MaxHP()` ✓
- `g.combat` / `g.exploration` accessed only inside mode-guarded switch ✓
- `Mode` field carried in snapshot for client use ✓

#### `mode.go` ✓
- `Mode` enum: `CombatMode`, `ExplorationMode`
- `checkTransition()`: combat→exploration when all enemies dead; calls `EndCombat` +
  `StartExploration(playerIDs)` ✓
- `allEnemiesDead()`, `allCombatants()`, `allEnemies()` — uses `rules.IsHostile()` ✓

#### `exploration.go` ✓
- `StartExploration` ✓ — calls `roll.SortedInitiative`, sets `g.exploration`
- `EndExploration` ✓ (typo fixed)

---

### `state/reduce.go` ✓ — `events.TickEffects` wired to `reduceTickEffects`

### `state/reduce_effect.go` ✓
- `reduceTickEffects` implemented: calls `actor.tickEffects()`, removes expired features
  and effects entirely within the state package. No game-layer cascade needed.

### `internal/domain/roll/roll.go` ✓
- `SortedInitiative(as []InitiativeRoller, rng Rng) []ActorID` — d20 + DEX, sorted
  descending (stable, tie-breaks by ActorID). Used by both `StartCombat` and
  `StartExploration`.

---

### `cmd/spsq/` ✓ (stub implemented)

`spsq` = single-player ShellQuest. Wires channels, builds game state, registers controllers,
starts the server goroutine, and runs a stub client loop.

Wiring summary:
- `state.Factory` constructs `State` and `Actor` values; actors added via `s.AddActor`
- `g.AddController(id, controller.NewPlayer(id))` / `g.AddController(id, controller.NewAI(id))`
  — pass pointers; `AddController` type-switches on `*PlayerController`/`*AIController`
- `g.StartCombat(participants)` — stub starts directly in combat to exercise player/AI dispatch
- `cmds` unbuffered — server blocks on it only for player turns; AI turns call `NextIntent` directly
- `evts` buffered (1) — server never blocks after emitting a snapshot
- Server goroutine: `srv.Run(game.ServerCtx{})`, errors logged to `trace.FileSink`
- Event drain goroutine: `for range evts {}` — replace with TUI renderer
- Main loop (stub player input): `cmds <- game.Command{ActorID: ba.ID(), Intent: IntentAttack{...}}`
  blocks until server reads (i.e. player's turn), so it naturally gates on turn order

---

## Remaining Work

This plan is complete. Deferred items tracked in `docs/PROGRESS.md`.

---

## Open Design Questions

### 1. Phase transitions — resolved ✓

`game/mode.go` implements `checkTransition()`, called from `Server.Run` after each turn.

- **Combat → Exploration**: `allEnemiesDead()` post-turn check → `EndCombat()` + `StartExploration(playerIDs)` ✓
- **Exploration → Combat**: `runExplorationTurn` checks for `"Engage"` event kind, calls
  `EndExploration()` + `StartCombat(allCombatants())` — intent-driven, not a post-turn check ✓

### 2. Controller type storage — resolved ✓

`AddController` stores `*PlayerController` / `*AIController` (pointers via `NewAI`/`NewPlayer`).
`runCombatTurn` and `mode.go` both switch on pointer types (`*controller.PlayerController`,
`*controller.AIController`). Consistent throughout.

### 3. `CombatSnapshot` nil safety — resolved ✓

`Snapshot()` uses a `switch g.mode` guard — `s.Combat` is only populated in `CombatMode`,
`s.Exploration` only in `ExplorationMode`. `Snapshot.Mode` tells the client which fields
are valid.

### 4. `reduceTurnEnded` stub

No known game logic required there yet. Leave until a need is identified.

---

## What This Skeleton Excludes

- Reactions (placeholder comment in `route.go`)
- Spell / item / move resolvers (`Route` returns `ErrUnknownIntent` for those)
- Full AI action scoring
- TUI rendering
- Save / load
- Net adapter
