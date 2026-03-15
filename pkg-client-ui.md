# Client & UI

Packages: `internal/client`, `internal/ui/tui`

## Purpose

The client package handles communication with the game server via the in-process channel protocol. The TUI package renders the game state using the Bubbletea framework. Together they form the player-facing interface: the client translates player input into commands sent to the server, and the TUI renders the snapshots received back.

---

## internal/client

### Client (`client.go`)

```go
type Client struct {
    cmds   chan<- game.Command
    events <-chan game.ServerEvent
}

func New(cmds chan<- game.Command) *Client
```

`New` constructs a client and immediately sends `CommandJoin` to the server to receive the initial snapshot. The reply channel is embedded in the command.

### Sending Commands

```go
func (c *Client) Attack()
func (c *Client) Wait()
func (c *Client) Move(dir Direction)
```

These methods construct the appropriate `CommandIntent` and send it over the `cmds` channel. `Attack()` currently hardcodes targeting the first enemy actor in the last snapshot — there is no target selection cursor.

### Receiving Frames

```go
type Frame struct {
    Actors  []ActorView
    Grid    [][]Glyph       // rendered glyph grid for the map
    Log     []string        // log lines from trace events
    Combat  *CombatView
}

func (c *Client) Next() Frame
```

`Next()` blocks on `c.events` and returns the next `Frame`. It calls `applySnapshot` internally to convert a `game.Snapshot` into a `Frame`.

### Snapshot → Frame Conversion

`applySnapshot` performs the translation from server data to UI data:

1. Builds `[]ActorView` from `snapshot.Actors`.
2. Converts `WorldSnapshot.ActorPos` into a glyph grid:
   - Start with a grid of floor glyphs based on `Width × Height`.
   - Place wall glyphs at all `WorldSnapshot.Walls` positions.
   - Place actor glyphs (`@` for player, `g` for goblin, etc.) at their positions.
3. Extracts log lines from `snapshot.Log` trace events.
4. Populates `CombatView` from `snapshot.Combat` if present.

---

## internal/ui/tui

The TUI is built with the [Bubbletea](https://github.com/charmbracelet/bubbletea) library. The root model drives a three-panel layout.

### Root Model (`model.go`)

```go
type model struct {
    client   *client.Client
    frame    client.Frame
    // sub-models for each panel
    sidebar  sidebarModel
    mapview  mapviewModel
    logs     logsModel
}
```

**Key bindings:**
- `W` / `A` / `S` / `D` — move (north / west / south / east)
- `f` — attack (sends `Attack()` to client; targets first enemy)
- `space` / `enter` — wait (pass turn)
- `q` / `Ctrl+C` — quit

**`waitForFrame` command:** A Bubbletea `tea.Cmd` that calls `client.Next()` in a goroutine. When a new frame arrives, it triggers a `tea.Msg` that updates the model and re-renders. This keeps the UI responsive — the render loop does not block on the server.

**Three-panel layout:**

```
+--------------------+----------+
|                    |          |
|    Map View        | Sidebar  |
|                    |          |
+--------------------+----------+
|    Log Panel                  |
+-------------------------------+
```

### Sidebar (`sidebar.go`)

Lists all actors in initiative order (during combat) or insertion order (exploration). For each actor:
- Name with `[P]` tag if player-controlled.
- Current HP / Max HP.
- Equipped weapon name (or "unarmed").
- Equipped armor name (or "unarmored").

Actors who are dead are shown with strikethrough or grayed style (implementation detail).

### Map View (`mapview.go`)

Renders the glyph grid from `frame.Grid`. Each cell is a `Glyph` with a character and optional style (color, bold). The map view clamps the rendered height to avoid overflowing the terminal — it uses the available viewport height.

Glyph assignments:
- `#` — wall
- `.` — floor
- `@` — player actor
- `g` — goblin (or other enemy glyph by actor type)

### Log Panel (`logs.go`)

A viewport-based scrollable log. Displays `frame.Log` lines, newest at the bottom. The viewport is updated each time a new frame arrives. Scroll keys allow reviewing earlier messages.

### Rendering (`render.go`)

Shared rendering utilities — style helpers, color definitions, box-drawing. Used by all three sub-models for consistent visual style.

---

## What Is Missing

- **Targeting mode** — player attack hardcodes the first enemy; no cursor-based target selection. The player cannot choose who to attack.
- **Spell UI** — no interface for casting spells, selecting spell slots, or viewing spell list.
- **Inventory / equipment UI** — no inventory screen; no way for the player to equip items from the UI.
- **Combat log detail** — attack roll results, damage numbers, and miss notifications from trace events are not consistently displayed in the log panel.
- **Activation UI** — no way to trigger features like Rage from the keyboard; the `f` key only attacks.
- **Map scrolling** — the map view does not scroll; large dungeons will be clipped.
- **Fog of war rendering** — all tiles are always shown; no fog of war visual.

---

## Next Steps

- Implement targeting cursor mode: pressing `f` enters a targeting state where WASD moves a cursor; Enter confirms the target and sends `Attack` with the selected `DefenderID`.
- Add `r` keybinding to trigger Rage (`IntentActivate` for the Rage feature).
- Display attack roll results and damage in the log panel using trace events from `snapshot.Log`.
- Add map viewport scrolling for larger dungeons.
