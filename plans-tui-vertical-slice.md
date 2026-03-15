# Plan: Vertical Slice — Bubble Tea TUI

## Status
Complete. Actors, map, movement, quit, and server join/snapshot flow all work. Log panel renders but is empty (no structured trace events emitted yet — expected).

---

## Architecture

```
[game.Server] --ServerEvent--> [client.Client] --Frame--> [ui.Model]
[ui.Model]    --intent-->      [client.Client] --Command-> [game.Server]
```

**Layer responsibilities:**
- **Game server**: authoritative state, intent resolution, emits `game.ServerEvent` (snapshot + logs)
- **Client** (`internal/client`): translates `game.ServerEvent` → `client.Frame`; builds intents from named methods; routes commands to the correct player-controlled actor. Networking seam lives here.
- **UI** (`internal/ui/tui`): renders `client.Frame`, calls client methods on key input. Zero game or domain knowledge. Swappable for ebitengine or any other renderer.

**Multiple player-controlled actors from the start.** `client.New` takes `[]types.ActorID` — the full set of player-controlled actors (a party). `Frame.NeedsInput` gates key handling; `client.IsPlayerTurn()` guards command dispatch.

---

## Implemented

### `internal/game/command.go`
- `Command` interface with `Type() command`
- `CommandIntent{ActorID, Intent}` — player submits an intent
- `CommandJoin{}` — client announces itself; server responds with cached snapshot immediately

### `internal/game/server.go`
- `eventLoop` goroutine fans out `cmds`: forwards `CommandIntent` to internal `intents` channel, responds to `CommandJoin` with cached snapshot
- `snapshot()` helper updates `snap` under `sync.RWMutex`; only called from main goroutine so `Snapshot()` never races with state mutation
- `Run` calls `snapshot()` before the loop to prime the cache; `runCombatTurn`/`runExplorationTurn` read from `s.intents`

### `internal/game/snapshot.go`
- `ActorSnapshot`: ID, Name, HP, MaxHP, Dead, WeaponName, ArmorName
- `WorldSnapshot`: Width, Height, `ActorPos map[ActorID]Pos`
- `CombatSnapshot`: Order, Current, Round
- `ExplorationSnapshot`: Order, Current
- `Snapshot.LogEvents []trace.Event` — copied from capture and reset each turn

### Movement
- `internal/domain/events/move.go` — `Move{TargetActorID, TargetPos}`
- `internal/domain/intent/intents.go` — `IntentMove{TargetActorID, TargetPos}`
- `internal/domain/resolve/move.go` — validates adjacency via `ActorPosLookup`, emits `TurnBudgetSpent{CostMovement}` + `Move`
- `internal/domain/state/reduce_move.go` — `reduceMove` calls `World.PlaceActor`
- `internal/game/route.go` — `IntentMove` case routes to `ResolveMoveIntent`

### `internal/client/client.go`
- `New` sends `CommandJoin{}` immediately on construction
- `Move(dir Direction) error` — translates direction to target pos from last snapshot
- `Attack(target ActorID) error`, `Wait() error`, `IsPlayerTurn() bool`
- `applySnapshot`: resets actors slice, builds glyph grid from `WorldSnapshot.ActorPos`, appends log entries

### `internal/ui/tui/`
- `model.go` — `waitForFrame` cmd pattern; WASD → `cl.Move`; `A` → attack (hardcoded target); `.` → wait; `q`/ctrl+c → quit
- `sidebar.go` — actors in initiative order, `[P]` tag, weapon/armor for player-controlled
- `mapview.go` — renders glyphs with height clamping to prevent layout overflow
- `logs.go` — viewport-based, shows last N entries fitting panel height

### `cmd/spsq/main.go`
- `client.New([]types.ActorID{ba.ID()}, cmds, evts, csink)`
- `tea.NewProgram(m, tea.WithAltScreen()).Run()`

---

## Known Issues
- `frame.Log` always empty — expected until structured `trace.Event` types are defined and emitted from resolvers.
- Duplicate `q`/`ctrl+c` case in `model.go` — second is unreachable.
- `logCap` on `Client` never set — log grows unbounded across turns.
- `reduce_move.go` emits a debug `EventRaw` with wrong scope/message on `PlaceActor` error — leftover scaffolding.
- `snapshot.go` ExplorationMode branch emits a debug `EventRaw` with wrong message ("build CombatMode snap") — leftover scaffolding.
