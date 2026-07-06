# ebitenui Panel Integration

## Context

The ebit UI currently draws three panels (sidebar, map, log) by manually blitting
pixel-positioned text and sprites into fixed `*eb.Image` buffers, using hardcoded
constants for layout math. This approach won't scale: the sidebar is gaining more
stat rows, a hotbar with button + sprite widgets is planned, and popup pickers
(spell / target / location) are coming. All of those need real widget primitives —
hit-testing, layout, retained state.

This branch converts the three panel shells and `renderPlayerStats` to ebitenui's
retained-mode widget tree. The existing `renderMap` tile-drawing code is preserved
and wrapped in a custom `MapWidget`. A custom `SpriteText` widget is introduced so
sprite-icon stat lines work in the widget tree and can be reused in the log panel
later. Border drawing is delegated to ebitenui via a shared `newPanelNineSlice`
helper, making popup panels trivial to add later.

Scope: sidebar panel, map panel, log panel shells + `renderPlayerStats`. No new
features; log keeps its existing scrolling logic. Hotbar and popup panels are
explicitly out of scope.

---

## Step 1 — `go.mod`: add ebitenui dependency ✅ Done

```
go get github.com/ebitenui/ebitenui
go mod tidy
```

Import paths used throughout:
```go
"github.com/ebitenui/ebitenui"
euimage "github.com/ebitenui/ebitenui/image"
"github.com/ebitenui/ebitenui/widget"
```

Tests pass: dependency-only change, nothing in the package has changed yet.

---

## Step 2 — `internal/ui/ebit/widget.go` (new file): panel helpers + SpriteText widget ✅ Done

### `newPanelNineSlice`

Converts the existing `borders.png` (loaded via `loadBorders()`) into ebitenui's
`*euimage.NineSlice`. Corner size is 16 px, matching `bordersDef.TopLeft.{W,H}`.

```go
func newPanelNineSlice(img *eb.Image) *euimage.NineSlice {
    w, h := img.Bounds().Dx(), img.Bounds().Dy()
    return euimage.NewNineSlice(img, [3]int{16, w - 32, 16}, [3]int{16, h - 32, 16})
}
```

### `newPanel`

Reusable factory for any bordered container — sidebar, log, and future popups all
call this.

```go
func newPanel(ns *euimage.NineSlice, layout widget.Layouter, opts ...widget.ContainerOpt) *widget.Container {
    base := []widget.ContainerOpt{
        widget.ContainerOpts.BackgroundImage(ns),
        widget.ContainerOpts.Layout(layout),
    }
    return widget.NewContainer(append(base, opts...)...)
}
```

### `SpriteText` widget

Minimum custom widget interface: `HasWidget`, `PreferredSizer`, `Locateable`,
`Validate`, `Renderer`, `Updater`.

Implemented as `SpriteTextWidget` / `NewSpriteTextWidget` — draws the icon and text
inline in `Render` (icon-scale + text-offset math, equivalent to the old
`drawIconText` helper) rather than calling a shared function, since that function is
going away once sidebar's manual stat rendering is deleted (Step 6).

Tests pass: new file, no existing code changed.

---

## Step 3 — `internal/ui/ebit/render.go`: remove panel image fields from RenderCtx ✅ Done

Remove `sidebarImg` and `logImg`. Keep `mapImg` — it remains the intermediate tile
buffer drawn into by `renderMap` and blitted by `MapWidget`.

```go
type RenderCtx struct {
    hasFrame         bool
    frame            client.Frame
    face             *text.GoTextFace
    sheet            *eb.Image
    dungeonSheet     *eb.Image
    borders          *eb.Image
    ui               *eb.Image
    stats            *eb.Image
    scale            float64
    logScroll        int
    mapImg           *eb.Image          // kept: tile buffer
    TilePickPending  bool
    CursorPos        types.Pos
    HighlightedTiles map[types.Pos]bool
}
```

Tests pass: compile errors will surface every call site that referenced the removed
fields; fix them in subsequent steps.

---

## Step 4 — split `sprites.go` into a pure-data package, and the ebitenui widget
## helpers into a `components` package ✅ Done

`sprites.go` currently mixes generic sprite-sheet primitives (the `Sprite` region
type, nine-slice/blit drawing functions) with per-sheet data (one sprite-region
table + loader per PNG). It's already the largest file in the package and every new
sheet (hotbar icons, popup art, ...) makes it bigger. Splitting the data out — one
file per sheet, into its own package — also happens to be exactly what lets the new
widget-helpers package avoid depending on `ebit` at all: `Sprite` moves to a package
that has zero knowledge of `ebit`, so both `ebit` and the widget helpers can depend
on it without a cycle.

### `internal/ui/ebit/sprite` (new package) — ✅ Done

Pure data: type defs + per-sheet region tables only. No functions (besides the
unexported `Sprite.rect()` shape conversion), no asset loading, no drawing. No
dependency on `ebit`, `RenderCtx`, `components`, or domain `types`.

| File | Contents |
|------|----------|
| `sprites.go` | `Sprite` (+ `rect()`), `Variant`, `FloorSprites`, `CeilingSprites`, `WallSprites`, `TerrainSheet`, `CharacterSheet`, `StatsSheet`, `UiSheet`, `NineSliceSheet` (renamed from `NineSlice` — avoids reading as the same type as ebitenui's `euimage.NineSlice` once both appear in widget code) |
| `border.go` | `var DefaultBorder = NineSliceSheet{...}` (was `bordersDef`) |
| `dungeon.go` | `var DungeonTerrain = TerrainSheet{...}` (was `dungeonTerrain`) |
| `actors.go` | `var Characters = CharacterSheet{...}` (was `charsDef`) |
| `stats.go` | `var Stats = StatsSheet{...}` (was `statsDef`) |
| `ui.go` | `UiSheet` var stays commented out, unchanged |

Built, matches the table above: builds standalone, `go vet` clean, `gofmt` clean,
genuinely pure data. The `DungeonTerrarin` typo is fixed (`DungeonTerrain`) and the
stray empty `draw.go` stays deleted — draw functions belong in `components`, not
here (see below).

Asset loading (`loadSheet`, `loadBorders`, `loadDungeon`, `loadUi`, `loadStats`)
**stays in `ebit`**, unchanged — the loaders only decode a PNG into `*eb.Image` and
never touch `Sprite`/`NineSliceSheet`, so there's no reason to move them. The PNGs
stay under `internal/ui/ebit/assets/sprites/`.

Delete `internal/ui/ebit/sprites.go` (its type defs and per-sheet vars are now in
`sprite`; its `drawSprite`/`drawNineSlice`/`drawIconText` funcs move to
`components`, see below). `text.go`'s `drawText` moves the same place; `text.go`
keeps `loadFontFace` and `renderLine` (updated to call `components.DrawText`).

### `internal/ui/ebit/components` (new package) — ✅ Done

ebitenui widget glue *and* the generic `*eb.Image` drawing primitives that both
widgets and `ebit`'s remaining manual-render code (`tiles.go`, `mapview.go`) need.
Named `components` (not `widgets`) to avoid colliding with the imported
`ebitenui/widget` package. No dependency on `ebit` itself — only on `sprite` (for
the `Sprite`/`NineSliceSheet` types) and stdlib/ebiten/ebitenui. Lives under
`internal/ui/ebit/` rather than `internal/ui/` — `internal/ui` holds one full
client per package (`ebit`, `tui`), and `components` is ebitenui/`sprite`-specific,
so nesting it under `ebit` correctly signals it isn't shared with `tui`.

| File | Contents |
|------|----------|
| `panel.go` | `NewPanelNineSlice`, `NewPanel` (exported, moved from `widget.go`) |
| `draw.go` | `DrawSprite`, `DrawNineSlice`, `DrawText`, `DrawIconText` (moved from `ebit/sprites.go` and `ebit/text.go`, exported, operating on `sprite.Sprite`/`sprite.NineSliceSheet`) |
| `spritetext.go` | `SpriteTextWidget` (moved as-is — already only touches its own fields, `sprite.Sprite`, local `DrawSprite`/`DrawText`, no `RenderCtx`) |
| `map.go` | `MapWidget` (moved, see below) |

Builds, vets, and `gofmt`s clean standalone; matches the table and the
closure-based `MapWidget` design below exactly.

`MapWidget` currently holds a `*RenderCtx` pointer directly — that's an `ebit`-only
type, so it can't come along unchanged. Replace the direct dependency with two
closures supplied by `ebit`, so `components` never needs to know what a
`RenderCtx` is:

```go
type MapWidget struct {
    w    *widget.Widget
    rect image.Rectangle
    size func() (int, int)
    draw func(screen *eb.Image, at image.Point)
}

func NewMapWidget(size func() (int, int), draw func(screen *eb.Image, at image.Point)) *MapWidget {
    return &MapWidget{w: widget.NewWidget(), size: size, draw: draw}
}

func (m *MapWidget) GetWidget() *widget.Widget     { return m.w }
func (m *MapWidget) PreferredSize() (int, int)     { return m.size() }
func (m *MapWidget) SetLocation(r image.Rectangle) { m.rect = r; m.w.Rect = r }
func (m *MapWidget) Validate()                     {}
func (m *MapWidget) Render(screen *eb.Image) {
    m.w.Render(screen)
    m.draw(screen, m.rect.Min)
}
func (m *MapWidget) Update(upd *widget.UpdateObject) { m.w.Update(upd) }
```

`ebit` (Step 8) constructs the closures inline in `NewGame`, capturing `&g.rctx`,
`&g.camX`, `&g.camY` — the `hasFrame`/`TilePickPending`/`renderMap` logic that used
to live in `MapWidget.Render` moves into that closure body, unchanged otherwise.

Delete `internal/ui/ebit/widget.go` (fully absorbed above).

### Update remaining callers in `ebit` — ✅ Done

Rename at every call site (package now required):

| Old (`ebit`, unexported) | New |
|---|---|
| `Sprite` | `sprite.Sprite` |
| `bordersDef` | `sprite.DefaultBorder` |
| `dungeonTerrain` | `sprite.DungeonTerrain` |
| `charsDef` | `sprite.Characters` |
| `statsDef` | `sprite.Stats` |
| `drawSprite` | `components.DrawSprite` |
| `drawNineSlice` | `components.DrawNineSlice` |
| `drawText` | `components.DrawText` |
| `drawIconText` | `components.DrawIconText` |
| `loadSheet`, `loadBorders`, `loadDungeon`, `loadUi`, `loadStats` | unchanged — stay in `ebit` |

Affected files: `tiles.go` (`Sprite`, `charsDef`, `dungeonTerrain`, `drawSprite`),
`mapview.go` (`bordersDef`, `drawNineSlice`, `drawSprite`), `sidebar.go`
(`bordersDef`, `statsDef`, `drawIconText`, `drawNineSlice`, `drawText`, `Sprite`
params on `renderStatLine`/`renderStatPair`), `logs.go` (`bordersDef`,
`drawNineSlice`, `drawText`), `text.go` (`drawText` → `components.DrawText` inside
`renderLine`), `game.go` (`bordersDef` in `updateCamera` only — `load*` calls are
unaffected since the loaders didn't move).

Done: `tiles.go`, `mapview.go`, `sidebar.go`, `logs.go`, `text.go`, `game.go` all
use qualified `sprite.*`/`components.*` now — grep confirms zero leftover
unqualified `bordersDef`/`statsDef`/`charsDef`/`dungeonTerrain`/`drawSprite`/
`drawNineSlice`/`drawText`/`drawIconText` anywhere in the package. `go build
./...` still fails, but only on the pre-existing `sidebarImg`/`logImg` references
from Step 3 (`sidebar.go`, `logs.go`, `game.go`) — that failure is expected and
gets resolved by Steps 6–8, not this step.

---

## Step 5 — `internal/ui/components/mapwidget.go`: MapWidget

Covered above in Step 4 — `MapWidget` is defined there directly since its
closure-based design is inseparable from the package split. This step is the
`ebit`-side follow-up: confirm `renderMap` in `mapview.go` is unchanged (it's still
called from inside the closure `ebit` builds in Step 8, not from `components`).

Tests pass: `MapWidget` compiles standalone in `components`; `renderMap` itself is
unchanged.

---

## Step 6 — `internal/ui/ebit/sidebar.go`: replace renderSidebar / renderPlayerStats

### `sidebarWidgets` struct

Holds references to all mutable widgets so they can be updated each frame without
rebuilding the tree.

```go
type sidebarWidgets struct {
    name           *widget.Label
    classContainer *widget.Container   // children rebuilt per frame
    str, dex       *components.SpriteTextWidget
    con, int_      *components.SpriteTextWidget
    wis, cha       *components.SpriteTextWidget
    hp             *widget.Label
    weapon         *widget.Label
    mode           *widget.Label
    round          *widget.Label
    actorContainer *widget.Container   // children rebuilt per frame
}
```

### `newSidebarContainer`

```go
func newSidebarContainer(
    ns *euimage.NineSlice,
    face *text.GoTextFace,
    statsSheet *eb.Image,
    scale float64,
) (*widget.Container, sidebarWidgets)
```

Builds the container via `components.NewPanel(ns, ...)`. Layout: vertical
`RowLayout` with padding equal to the border inset (16 px × scale) plus 4 scaled
pixels, spacing 0.

Divider between name/classes and stats: a `Container` with a 2 px min height and
`euimage.NewNineSliceColor(color.RGBA{218, 200, 182, 255})` as background.

Stat pair rows (STR/DEX, CON/INT, WIS/CHA): each pair lives in a horizontal
`RowLayout` container holding two `components.SpriteTextWidget`s side by side,
built via `components.NewSpriteTextWidget(statsSheet, sprite.Stats.Str, face, scale)`
(etc.) — the icon argument is now `sprite.Stats.Str` rather than the old
`statsDef.Str`.

### `updateSidebarWidgets`

```go
func updateSidebarWidgets(sw *sidebarWidgets, frame client.Frame, face *text.GoTextFace)
```

Called from `Game.Update` after the frame is stored. Updates:
- `sw.name.Label`, `sw.hp.Label`, `sw.weapon.Label`
- `sw.mode.Label`, `sw.round.Label`
- Each `SpriteTextWidget.Text` for stat pairs (e.g. `fmt.Sprintf("STR %d", a.Stats.Str)`)
- Rebuilds `classContainer` children from `a.Classes` via `RemoveChildren` + re-add
- Rebuilds `actorContainer` children from `frame.Actors` (preserving the `>` prefix
  for the current actor and `hpColor` for each row)

Delete: `renderSidebar`, `renderPlayerStats`, `renderStatLine`, `renderStatPair`,
and with them the last call site for `components.DrawIconText` — it can be deleted
from `internal/ui/components/draw.go` in this step too, since nothing calls it once
these four functions are gone.

Tests pass: all deleted functions were unexported; no callers outside this file.

---

## Step 7 — `internal/ui/ebit/logs.go`: replace renderLogs

### `logWidgets` type

```go
type logWidgets struct {
    labels []*widget.Label
}
```

### `newLogContainer`

Pre-allocates `maxLogLines = 30` hidden `widget.Label` widgets in a vertical
`RowLayout` inside a panel container built via `components.NewPanel`. Returns the
container + `logWidgets`.

```go
func newLogContainer(ns *euimage.NineSlice, face *text.GoTextFace, maxLines int) (*widget.Container, logWidgets)
```

Each label starts hidden via `widget.WidgetOpts.Visibility(widget.Visibility_Hide)`.

### `updateLogWidgets`

```go
func updateLogWidgets(lw *logWidgets, frame client.Frame, scroll int)
```

Calls existing `buildLogLines(frame)`, computes the visible window (same math as
current `renderLogs`), then for each pre-allocated label: sets text and color for
visible rows, hides the rest. Color is applied via `label.Color.Idle = clr` and a
relayout request.

`buildLogLines`, `logLine`, `actorName` are unchanged.

Delete: `renderLogs`.

Tests pass: `buildLogLines` is unchanged; only rendering path changes.

---

## Step 8 — `internal/ui/ebit/game.go`: wire ebitenui into the game loop

### `Game` struct additions

```go
type Game struct {
    // ... existing fields ...
    ui *ebitenui.UI
    sw sidebarWidgets
    lw logWidgets
}
```

### `NewGame`

Replace the per-panel `eb.NewImage` calls with the ebitenui tree build:

```go
panelNS := components.NewPanelNineSlice(borders)
s := deviceScale()
h := int(math.Round(float64(ScreenHeight-2*panelGap) * s))

sidebarC, sw := newSidebarContainer(panelNS, face, statsSheet, s)

mapSize := func() (int, int) {
    b := g.rctx.mapImg.Bounds()
    return b.Dx(), b.Dy()
}
mapDraw := func(screen *eb.Image, at image.Point) {
    if !g.rctx.hasFrame {
        return
    }
    g.rctx.TilePickPending = false
    g.rctx.CursorPos = types.Pos{}
    g.rctx.HighlightedTiles = nil
    renderMap(g.rctx, g.camX, g.camY)
    op := &eb.DrawImageOptions{}
    op.GeoM.Translate(float64(at.X), float64(at.Y))
    screen.DrawImage(g.rctx.mapImg, op)
}
mapWidget := components.NewMapWidget(mapSize, mapDraw)
mapC := components.NewPanel(panelNS, widget.NewAnchorLayout())
mapC.AddChild(mapWidget)

logC, lw := newLogContainer(panelNS, face, 30)

root := widget.NewContainer(
    widget.ContainerOpts.Layout(widget.NewRowLayout(
        widget.RowLayoutOpts.Direction(widget.DirectionHorizontal),
        widget.RowLayoutOpts.Spacing(panelGap),
        widget.RowLayoutOpts.Padding(widget.NewInsetsSimple(panelGap)),
    )),
)
root.AddChild(sidebarC, mapC, logC)

g.ui = &ebitenui.UI{Container: root}
g.sw = sw
g.lw = lw
```

`mapImg` is still created in `RenderCtx` at its existing size — it's the tile buffer,
not a panel surface. `sidebarImg` and `logImg` are removed from the initializer.
`camX`/`camY` stay plain `int` fields on `Game` (not pointers) — the closure
captures `g` itself, so `MapWidget` no longer needs `*int`s the way the original
direct-field design implied.

### `Update`

```go
func (g *Game) Update() error {
    if fp := g.latestFrame.Load(); fp != nil {
        g.cl.SetFrame(fp)
        g.rctx.frame = *fp
        g.rctx.hasFrame = true
        g.updateCamera()
        updateSidebarWidgets(&g.sw, g.rctx.frame, g.rctx.face)
        updateLogWidgets(&g.lw, g.rctx.frame, g.rctx.logScroll)
    }
    // PageUp/PageDown scroll keys unchanged
    g.ui.Update()
    return g.handleInput(g.rctx.frame)
}
```

### `Draw`

```go
func (g *Game) Draw(screen *eb.Image) {
    screen.Fill(colorBackground)
    g.ui.Draw(screen)
}
```

All manual blit calls (`sidebarOp`, `mapOp`, `logOp`) are removed.

Tests pass: the manual render path is fully replaced.

---

## Step 9 — `internal/ui/ebit/layout.go`: remove obsolete derived constant

Remove `mapW` (it was only needed for `eb.NewImage` sizing; ebitenui fills the
remaining horizontal space). Keep `tileSize`, `ScreenWidth`, `ScreenHeight`,
`panelGap`, `sidebarW`, `logW`, `tileZoom`, and `deviceScale`.

Tests pass: only `mapW` had no callers after Step 8 removed the last reference.

---

## Critical Files

| Step | File | Change |
|------|------|--------|
| 1 | `go.mod` / `go.sum` | add ebitenui |
| 2, 4 | `internal/ui/ebit/widget.go` | created in Step 2, moved to `internal/ui/components` in Step 4 |
| 3 | `internal/ui/ebit/render.go` | remove `sidebarImg`, `logImg` from `RenderCtx` |
| 4 | `internal/ui/ebit/sprite/*.go` (new package) | `sprites.go` types/data split one-file-per-sheet, exported, pure data only |
| 4 | `internal/ui/ebit/components/*.go` (new package) | `NewPanelNineSlice`/`NewPanel`/`SpriteTextWidget`/`MapWidget` + `DrawSprite`/`DrawNineSlice`/`DrawText`/`DrawIconText`, exported, no `ebit` dependency |
| 4 | `internal/ui/ebit/{tiles,mapview,sidebar,logs,text,game}.go` | call sites updated to `sprite.*` / `components.*` |
| 5 | `internal/ui/ebit/components/map.go` | `MapWidget` (closure-based, see Step 4) |
| 6 | `internal/ui/ebit/sidebar.go` | replace render funcs with widget factory + updater |
| 7 | `internal/ui/ebit/logs.go` | replace `renderLogs` with widget factory + updater |
| 8 | `internal/ui/ebit/game.go` | add `ui`, `sw`, `lw` to `Game`; rewrite `NewGame`, `Update`, `Draw` |
| 9 | `internal/ui/ebit/layout.go` | remove `mapW` |

---

## Verification

```
go test ./...
go build ./...
```

Manual smoke test:
1. `go run ./cmd/espsq` — game launches without panic
2. Three panels render with the nine-slice border (no regression on border appearance)
3. Sidebar shows player name, divider line, STR/DEX/CON/INT/WIS/CHA rows with sprite
   icons, HP, weapon name
4. Log panel shows colored combat lines; PageUp/PageDown still scrolls
5. Map renders tile sprites and actor sprites at the correct position; camera follows
   the player
