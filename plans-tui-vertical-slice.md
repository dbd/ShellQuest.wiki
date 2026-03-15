# Plan: Vertical Slice — Bubble Tea TUI

## Status
Core TUI skeleton is implemented and functional. Actors and map render correctly. Quit works. Log panel renders but is empty (no structured trace events emitted yet — expected). Movement and targeting remain.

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

**Multiple player-controlled actors from the start.** `client.New` takes `[]types.ActorID` — the full set of player-controlled actors (a party). `Frame.NeedsInput` gates key handling; `client.IsPlayerTurn()` guards command dispatch. Adding a second player controller requires only passing an additional ID to `client.New`.

---

## Implemented

### `internal/game/game.go`
- Added `capture *trace.CaptureSink` field
- `NewGame` wraps external sink in `MultiSink(externalSink, capture)`

### `internal/game/snapshot.go`
- `ActorSnapshot`: ID, Name, HP, MaxHP, Dead, WeaponName, ArmorName
- `WorldSnapshot`: Width, Height, `ActorPos map[ActorID]Pos` (position is a world relation, not on the actor)
- `CombatSnapshot`: Order, Current, Round, PlayerTarget
- `Snapshot.LogEvents []trace.Event` — drained and reset from capture each turn
- `Snapshot()` populates all of the above

### `internal/client/client.go`
- `ActorFrame`: Name, HP, MaxHP, Dead, IsPlayerControlled, WeaponName, ArmorName
- `MapFrame`: Width, Height, `Glyphs [][]rune` (`@` player-controlled, `E` other, `x` dead, `·` empty)
- `LogEntry`: Scope, Kind
- `Frame`: Actors (initiative order), Map, Log, NeedsInput, Round, Mode
- `Client.Next()` blocks on `<-evts`, applies snapshot, returns frame
- `Client.Attack(target ActorID) error` — builds `IntentAttack`, sends via `send()`
- `Client.Wait() error` — sends nil intent
- `Client.IsPlayerTurn() bool`
- `applySnapshot`: resets `frame.Actors` before repopulating (bug fix), builds glyph grid from `WorldSnapshot.ActorPos`, appends log entries

### `internal/ui/tui/model.go`
- `waitForFrame` tea.Cmd pattern — blocks on `cl.Next()` in goroutine
- `q`/`ctrl+c` handled before `NeedsInput` gate (always quits)
- Turn-gated keys: `A` (attack, currently hardcoded target), `.` (wait)
- Layout: sidebar 25%, map 50%, log 25%

### `internal/ui/tui/sidebar.go`
- Lists all actors in initiative order
- `[P]` tag on player-controlled actors
- Shows weapon/armor for player-controlled actors only

### `internal/ui/tui/mapview.go`
- Renders `frame.Map.Glyphs` row by row with space separation

### `internal/ui/tui/logs.go`
- Shows last N log entries fitting panel height
- Format: `[scope] kind`

### `cmd/spsq/main.go`
- `client.New([]types.ActorID{ba.ID()}, cmds, evts)`
- `ui.NewModel(cl)` → `tea.NewProgram(..., tea.WithAltScreen()).Run()`

---

## Remaining: Movement

Movement has no intent type yet. Two pieces needed:

### 1. `internal/domain/intent/` — add move intent
Define `IntentMove` with actor ID and destination or direction. Design decision needed: absolute position or directional delta?

### 2. `internal/game/` — route move intent
`Game.Route()` needs a case for `IntentMove` → movement resolver → `[]events.Event`.

### 3. `internal/client/client.go` — add `Move` method
```go
func (c *Client) Move(dir Direction) error
```
`Direction` is a client-level type (Up/Down/Left/Right) that the client translates to a target position using the actor's current position from the last snapshot.

### 4. `internal/ui/tui/model.go` — wire movement keys
Arrow keys / WASD → `cl.Move(dir)` when `NeedsInput`.

---

## Remaining: Targeting

Attack currently passes a hardcoded `types.ActorID(2)` from the UI — this is a placeholder.

The proper flow when implemented:
1. UI enters a targeting mode (player presses `A`)
2. Client exposes `Targets() []TargetFrame` — available targets from the last snapshot filtered by the current actor's weapon range (this filtering is game logic; client calls into domain rules)
3. UI renders target list or map cursor; player selects
4. UI calls `cl.Attack(selectedTarget)` with the chosen target

`PlayerTarget` on `CombatSnapshot` (game-resolved default) exists for a simple auto-target path, but full targeting is a separate slice.

---

## Known Issues
- `frame.Log` always empty — expected until structured `trace.Event` types are defined and emitted from resolvers. `trace.EventRaw` is debug-only and must not appear in `Snapshot.LogEvents`.
- Duplicate `q`/`ctrl+c` case in `model.go` (lines 41-43 and 48-49) — the second is unreachable, can be cleaned up.
- `logCap` on `Client` is zero (never set in `New`) — log will grow unbounded until capped.
- `Attack` takes `types.ActorID` parameter (target from UI) rather than routing through `PlayerTarget` — intentional placeholder until targeting is implemented.
