# Client & UI

Packages: `internal/client`, `internal/ui/tui`

## Purpose

The client package translates player input into game commands and converts server snapshots into a UI-ready `Frame`. The TUI package renders that `Frame` using the Bubbletea framework. They communicate with the game server exclusively via the `Command`/`ServerEvent` channel pair.

---

## internal/client

### Client (`client.go`)

`Client` holds the player actor IDs, the `cmds`/`evts` channels, the current actor ID, a current `Frame`, a cached `*world.World`, and a `Sink` for logging. `New(playerIDs, cmds, evts, sink)` constructs it and immediately sends `CommandJoin` to receive the initial snapshot.

### Frame

`Frame` is the UI-facing view:

```go
type Frame struct {
    Actors               []ActorFrame
    ActorMap             map[types.ActorID]ActorFrame
    Map                  MapFrame
    Log                  []trace.Event
    NeedsInput           bool         // true when it is the local player's turn
    CurrentActorFrame    ActorFrame
    Round                int
    Mode                 string       // "Combat" or "Exploration"
    ReactionPending      bool
    TargetingPending     bool
    SpellSelectPending   bool
    TargetingOptions     []TargetItem
    SpellOptions         []SpellItem
    ReactionOptions      []types.FeatureOption
    ReactionActorID      types.ActorID
    PromptCtx            types.PromptCtx
    PromptActorID        types.ActorID
    PromptPending        bool
    FeatureSelectPending bool
    FeatureOptions       []FeatureItem
    Registry             *registry.Registry
    Debug                bool
}
```

Options are `types.FeatureOption` values built by the player controller; the client only carries them. `FeatureItem` wraps one for a Bubbletea list: an unavailable option shows "Unavailable: <reason>" as its description and can't be chosen.

`MapFrame` carries the glyph grid, width/height, actor positions, and a live `*world.World` pointer for spatial queries. The client caches the world and regenerates it from the `WorldGenerationSpec` only when the spec changes — regeneration uses `pcg_world.WorldGenerator` with the saved seed.

### Sending Commands

`Attack(targetID)`, `Cast(...)`, `Activate(featureID)`, `Equip` / `Unequip`, `EndTurn()`, `React(featureID, classKey, slotLevel)`, `PromptResponse(prompt)`, `Move(dir)`, `MoveXY(dx, dy)`, and `Save()` are the outbound command methods. All but `Save` send a `CommandIntent` with the appropriate intent; `Save` sends `CommandSave{Path: "saves/save.json"}`.

- `Attack` names the whole cost: `[CostAction, CostAttack]`. The server refuses an attack sent as an action with no cost.
- `React` answers the pending window. For a reaction spell, `classKey` and `slotLevel` are the player's choices; otherwise they're zero. `React(types.InvalidFeatureInstanceID, "", 0)` declines. Answering clears `ReactionPending` and `ReactionOptions`.

`sendIntent` gates on `IsPlayerTurn() || frame.ReactionPending` before sending.

### Target Selection

`ValidTargets(spec targeting.TargetSpec) []TargetItem` consults `rules.CanTarget` to filter actors that satisfy the target spec (relation, range, LOS). Returns `[]TargetItem` sorted by proximity. `TargetItem` implements `list.Item` (`Title`, `Description`, `FilterValue`) for direct use in the Bubbletea list component.

### Receiving Frames

`Next()` blocks on `c.evts`, type-switches on the server event, then returns the updated `*Frame`:

- `EventSnapshot` builds a frame from the snapshot.
- `EventReaction` sets `ReactionPending`, `ReactionOptions` and `ReactionActorID`. A new one replaces any reaction still pending.
- `EventPrompt` sets `PromptPending`, `PromptCtx` and `PromptActorID`.
- `EventActions` stores the actor's activation options. They are kept per actor, replaced on each push, and set on each `ActorFrame.ActivatableFeatures` (`applyActivationOptions`), including on frames built from later snapshots.

### Snapshot → Frame Conversion

`applySnapshot` translates server snapshot to UI state: sets current actor and mode, builds `ActorFrame` slices in initiative order, regenerates the glyph grid (floors as `·`, player actors as `@`, enemies as `E`, dead as `x`), and appends `snap.LogEvents` to the log.

---

## internal/ui/tui

The TUI is built with [Bubbletea](https://github.com/charmbracelet/bubbletea). The root `Model` drives a three-panel layout: sidebar (actor list), map view (glyph grid), and log panel.

### Root Model (`model.go`)

`NewModel(cl)` constructs the model. `Init()` starts the `waitForFrame` command which calls `client.Next()` in a goroutine and returns the frame as a `frameMsg`.

**Key bindings (normal mode):** `w`/`a`/`s`/`d` move; `f` enters targeting mode; `.` ends turn; `q`/Ctrl+C quit.

**Key bindings (targeting mode):** arrow keys cycle through `frame.TargetingOptions`; `enter` sends `Attack` with the selected target; `Esc` exits targeting.

**Key bindings (reaction pending):** `enter` confirms the selected reaction; for a reaction spell it opens a slot picker instead (`1`-`9` picks a level the reactor has a slot for, `q` back), then a class picker (`1`-`9`, `q` back) when several classes have the spell prepared; `q` skips; arrow keys navigate the list. An unavailable option logs its reason.

### Three-Panel Layout

```
+-----------+------------------+-----------+
|           |                  |           |
| Sidebar   |    Map View      |  Logs     |
|           |                  |           |
+-----------+------------------+-----------+
```

### Reaction Picker (`reactions.go`)

When `frame.ReactionPending` is true, a popup overlays the normal layout. It renders a Bubbletea `list.Model` populated with `client.FeatureItems(frame.ReactionOptions)`, unavailable options shown with their reason. Normal keys are suppressed while the popup is visible. While a reaction spell's slot or class is being chosen, that picker replaces the list.

### Target Picker (`targets.go`)

When `frame.TargetingPending` is true, a target list popup is shown. It renders `frame.TargetingOptions` (populated by `client.ValidTargets`) as a Bubbletea list. Selecting an item sends `client.Attack(targetID)`.

### Sidebar, Map View, Log Panel

- **Sidebar** — lists actors in initiative order with name, HP, and equipped items.
- **Map View** — renders the glyph grid from `frame.Map.Glyphs`. Uses `tui.GetWallBorderCharacter` for box-drawing wall tiles from the cached world.
- **Log Panel** — viewport-based scrollable log; newest entries at the bottom.

---

## What Is Missing

- **Spell UI** — no interface for casting spells, selecting spell slots, or viewing spell list.
- **Inventory / equipment UI** — no inventory screen.
- **Activation UI** — no way to trigger features like Rage from the keyboard.
- **Map scrolling** — large dungeons will be clipped.
- **Fog of war rendering** — all tiles are always shown.

---

## Next Steps

- Add `r` keybinding to trigger Rage (`IntentActivate` for the Rage feature).
- Display attack roll results and damage in the log panel using typed trace events.
- Add map viewport scrolling for larger dungeons.
