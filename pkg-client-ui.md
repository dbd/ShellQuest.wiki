# Client & UI

Packages: `internal/client`, `internal/ui/tui`

## Purpose

The client package handles communication with the game server via the in-process channel protocol. The TUI package renders the game state using the Bubbletea framework. Together they form the player-facing interface: the client translates player input into commands sent to the server, and the TUI renders the snapshots received back.

---

## internal/client

### Client (`client.go`)

```go
type Client struct {
    playerIds    map[types.ActorID]struct{}
    cmds         chan<- game.Command
    evts         <-chan game.ServerEvent
    currentActor types.ActorID
    frame        *Frame
    Sink         trace.Sink
}

func New(playerIDs []types.ActorID, cmds chan<- game.Command, evts <-chan game.ServerEvent, sink trace.Sink) *Client
```

`New` constructs a client and immediately sends `CommandJoin` to the server to receive the initial snapshot.

### Sending Commands

```go
func (c *Client) Attack(target types.ActorID) error
func (c *Client) EndTurn() error
func (c *Client) React(featureID types.FeatureInstanceID) error
func (c *Client) Move(dir Direction) error
func (c *Client) IsPlayerTurn() bool
```

All `Send*` methods gate on `IsPlayerTurn()` (or `ReactionPending`) before sending. `React` also clears the `ReactionPending` flag and resets `ReactionOptions`.

### Receiving Frames

```go
type ActorFrame struct {
    Name               string
    HP, MaxHP          int
    Dead               bool
    IsPlayerControlled bool
    WeaponName         string
    ArmorName          string
}

type MapFrame struct {
    Width, Height int
    ActorPos      map[types.ActorID]types.Pos
    Glyphs        [][]rune
}

type Frame struct {
    Actors          []ActorFrame
    Map             MapFrame
    Log             []trace.Event
    NeedsInput      bool
    Round           int
    Mode            string
    ReactionPending bool
    ReactionOptions []game.ReactionOption
    ReactionTrigger types.ReactionTrigger
}

func (c *Client) Next() *Frame
```

`Next()` blocks on `c.evts`, type-switches on `EventSnapshot` vs `EventReaction`, and returns the updated `*Frame`. For `EventReaction`, it additionally sets `ReactionPending = true` and populates `ReactionOptions`/`ReactionTrigger`.

### Snapshot → Frame Conversion

`applySnapshot` performs the translation from server data to UI data:

1. Sets `currentActor` and `Round`/`Mode` from `snap.Combat` or `snap.Exploration`.
2. Builds `[]ActorFrame` from `snap.Actors` in initiative/exploration order.
3. Builds `MapFrame.Glyphs` (a `[][]rune` grid):
   - Start with a grid of `·` (middle dot) floor glyphs.
   - No walls are rendered (wall data is not in `WorldSnapshot`).
   - Place `@` for local player actors, `E` for enemies, `x` for dead.
4. Appends `snap.LogEvents` to `frame.Log`.

---

## internal/ui/tui

The TUI is built with the [Bubbletea](https://github.com/charmbracelet/bubbletea) library. The root model drives a three-panel layout.

### Root Model (`model.go`)

```go
type Model struct {
    cl            *client.Client
    v             tea.View
    frame         *client.Frame
    width, height int
    rctx          RenderCtx
    sink          trace.Sink
}

func NewModel(cl *client.Client) Model
```

**Key bindings (normal mode):**
- `w` / `a` / `s` / `d` — move (up / left / down / right)
- `A` (shift) — attack (hardcoded target: `ActorID(2)`)
- `.` — end turn
- `q` / `Ctrl+C` — quit

**Key bindings (reaction pending):**
- `enter` — confirm selected reaction
- `q` — skip reaction (sends `InvalidFeatureInstanceID`)
- arrow keys — navigate reaction list

**`waitForFrame` command:** `func waitForFrame(cl *client.Client) tea.Cmd` — a Bubbletea `tea.Cmd` that calls `client.Next()` and returns the frame as a `frameMsg`. Used in `Init()` and returned from `Update` after each frame to keep the loop going.

**Three-panel layout:**

```
+-----------+------------------+-----------+
|           |                  |           |
| Sidebar   |    Map View      |  Logs     |
|           |                  |           |
+-----------+------------------+-----------+
```

(The layout uses equal-width side panels for sidebar and logs, wider center for map.)

### Reaction Picker (`reactions.go`)

When `frame.ReactionPending` is true, the model overlays a popup on top of the normal three-panel layout. The popup renders via `renderReactionsPicker`:

```go
func renderReactionsPicker(ctx RenderCtx, width, height int) string
```

It shows "Select a reaction" as a header and renders a bubbletea `list.Model` populated with `[]game.ReactionOption` items. `ReactionOption` implements `list.Item` directly (`Title()`, `Description()`, `FilterValue()`), so no adapter is needed.

While the popup is visible, the normal move/attack/end-turn keys are suppressed in `Update`. Only the reaction-specific bindings are active:
- `enter` — calls `client.React(selectedItem.FeatureInstanceID)`
- `q` — calls `client.React(types.InvalidFeatureInstanceID)` to skip

After either key, `frame.ReactionPending` is cleared and the normal layout resumes on the next frame.

---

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

- **Targeting mode** — player attack hardcodes `ActorID(2)`; no cursor-based target selection. The player cannot choose who to attack.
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
