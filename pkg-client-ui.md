# Client & UI

Packages: `internal/client`, `internal/ui/tui`

## Purpose

The client package handles communication with the game server via the in-process channel protocol. The TUI package renders the game state using the Bubbletea framework. Together they form the player-facing interface: the client translates player input into commands sent to the server, and the TUI renders the snapshots received back.

---

## internal/client

### Client (`client.go`)

`Client` holds the player actor IDs, the `cmds`/`evts` channels, the current actor ID, a current `Frame`, and a `Sink` for logging. `New(playerIDs, cmds, evts, sink)` constructs it and immediately sends `CommandJoin` to receive the initial snapshot.

### Sending Commands

`Attack(target)`, `EndTurn()`, `React(featureID)`, and `Move(dir)` all gate on `IsPlayerTurn()` (or `ReactionPending`) before sending. `React` also clears `ReactionPending` and resets `ReactionOptions`.

### Receiving Frames

`Frame` is the UI-facing view: a slice of actor summaries (name, HP, dead, player-controlled, weapon/armor names), a `MapFrame` (width/height, actor positions, glyph grid), a log slice, turn info (round, mode), and reaction state (pending flag, options, trigger type).

`Next()` blocks on `c.evts`, type-switches on `EventSnapshot` vs `EventReaction`, and returns the updated `*Frame`. For `EventReaction`, it sets `ReactionPending = true` and populates the options.

### Snapshot → Frame Conversion

`applySnapshot` translates server data to UI data: sets current actor and round/mode, builds actor summaries in initiative order, builds the glyph grid (floors as `·`, player actors as `@`, enemies as `E`, dead as `x`), and appends `snap.LogEvents` to the log. Walls are not rendered — wall data is not in `WorldSnapshot`.

---

## internal/ui/tui

The TUI is built with [Bubbletea](https://github.com/charmbracelet/bubbletea). The root `Model` drives a three-panel layout: sidebar (actor list), map view (glyph grid), and log panel.

### Root Model (`model.go`)

`NewModel(cl)` constructs the model. `Init()` starts the `waitForFrame` command which calls `client.Next()` in a goroutine and returns the frame as a `frameMsg` — keeping the Bubbletea loop running.

**Key bindings (normal mode):** `w`/`a`/`s`/`d` move; `A` (shift) attacks (hardcoded target `ActorID(2)`); `.` ends turn; `q`/Ctrl+C quit.

**Key bindings (reaction pending):** `enter` confirms selected reaction; `q` skips; arrow keys navigate the list.

### Three-Panel Layout

```
+-----------+------------------+-----------+
|           |                  |           |
| Sidebar   |    Map View      |  Logs     |
|           |                  |           |
+-----------+------------------+-----------+
```

### Reaction Picker (`reactions.go`)

When `frame.ReactionPending` is true, a popup overlays the normal layout. It renders a Bubbletea `list.Model` populated with `[]game.ReactionOption` items — `ReactionOption` implements `list.Item` directly, so no adapter is needed. Normal keys are suppressed while the popup is visible.

### Sidebar, Map View, Log Panel

- **Sidebar** — lists actors in initiative/insertion order with name, HP, and equipped items.
- **Map View** — renders the glyph grid from `frame.Grid`. Clamps height to available viewport to avoid overflow.
- **Log Panel** — viewport-based scrollable log; newest entries at the bottom.

---

## What Is Missing

- **Targeting mode** — attack hardcodes `ActorID(2)`; no cursor-based target selection.
- **Spell UI** — no interface for casting spells, selecting spell slots, or viewing spell list.
- **Inventory / equipment UI** — no inventory screen.
- **Activation UI** — no way to trigger features like Rage from the keyboard.
- **Map scrolling** — large dungeons will be clipped.
- **Fog of war rendering** — all tiles are always shown.

---

## Next Steps

- Implement targeting cursor mode: `f` enters a targeting state where WASD moves a cursor; Enter confirms and sends `Attack` with the selected `DefenderID`.
- Add `r` keybinding to trigger Rage (`IntentActivate` for the Rage feature).
- Display attack roll results and damage in the log panel.
- Add map viewport scrolling for larger dungeons.
