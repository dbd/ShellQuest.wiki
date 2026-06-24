# espsq — Ebitengine UI spike

## Context

`spsq` uses BubbleTea/Lipgloss for a terminal UI. `espsq` is a parallel binary that replaces the TUI with an Ebitengine window, consuming the same `client.Client` interface. The goal is to validate whether Ebitengine is worth adopting long-term before committing to it. The dungeon pane is sprite-only; panel and log panes are text-only. The two rendering modes (sprites, text) never mix within a pane.

---

## Step 0 — Assets

### Sprite sheet

Create `assets/sprites.png` manually. Sheet: 80×16 px, 5 tiles of 16×16 px laid out horizontally.

| idx | tile | construction |
|-----|------|-------------|
| 0 | floor | 16×16 solid fill |
| 1 | wall | 16×16 solid fill, distinct color |
| 2 | player | 16×16 transparent, 1px border forming 14×14 square inset at (1,1)→(14,14) |
| 3 | enemy | same border, different color |
| 4 | dead | same border, muted color |

### Font

Place a free monospace TTF at `assets/fonts/<name>.ttf`. Embed it alongside sprites in `internal/ui/ebiten/assets.go` via `//go:embed`.

### Ebitengine dependency

```
go get github.com/hajimehoshi/ebiten/v2
```

Add `build-espsq` to Makefile mirroring `build`:
```
build-espsq:
    $(GO) build -o espsq ./cmd/espsq
```

---

## Phase 0a — Text rendering

Goal: a window opens, font loads, hardcoded strings appear in the panel and log areas. No game data yet.

### The Ebitengine game loop

`ebiten.Game` is an interface with three methods. All behavior lives in a struct that implements it:

```go
type EbitenGame struct { ... }
func (g *EbitenGame) Update() error           { ... }
func (g *EbitenGame) Draw(screen *ebiten.Image) { ... }
func (g *EbitenGame) Layout(outsideW, outsideH int) (int, int) { ... }
```

- **`Update()`** — called 60× per second. Handle input and mutate game state here. Return `ebiten.Termination` to exit cleanly, any other non-nil error to crash.
- **`Draw(screen)`** — called each render frame. `screen` is the logical framebuffer sized to whatever `Layout()` returns. Never store `screen` past this call. Call `screen.Fill(c)` first to clear.
- **`Layout(outsideW, outsideH)`** — called when the window resizes. Return the *logical* pixel dimensions the game operates in; Ebitengine scales output to the physical window automatically (handles HiDPI/Retina). For a fixed layout, ignore the arguments and return constants.

### `cmd/espsq/main.go`

Window setup happens before `ebiten.RunGame`:

```go
func main() {
    ebiten.SetWindowSize(ScreenWidth, ScreenHeight)
    ebiten.SetWindowTitle("espsq")
    g, err := ui.NewEbitenGame()
    if err != nil {
        log.Fatal(err)
    }
    if err := ebiten.RunGame(g); err != nil && !errors.Is(err, ebiten.Termination) {
        log.Fatal(err)
    }
}
```

### Asset embedding

`//go:embed` paths must be relative to the source file and cannot use `..`. The cleanest pattern is a dedicated `internal/assets/` package that lives alongside the actual files:

```
internal/assets/
    assets.go        ← package assets; embed declarations
    sprites.png
    fonts/
        myfont.ttf
```

```go
// internal/assets/assets.go
package assets

import "embed"

//go:embed sprites.png fonts/myfont.ttf
var FS embed.FS
```

`internal/ui/ebiten/` imports `internal/assets` to read from `FS`.

### Font loading (`internal/ui/ebiten/text.go`)

Ebitengine text rendering uses `github.com/hajimehoshi/ebiten/v2/text/v2`. A `*text.GoTextFaceSource` is parsed once at startup (expensive); a `*text.GoTextFace` wraps it with a specific size and is cheap to create per draw call or reused.

```go
import (
    "bytes"
    "github.com/hajimehoshi/ebiten/v2/text/v2"
    "github.com/dbd/ShellQuest/internal/assets"
)

func loadFontFace(size float64) (*text.GoTextFace, error) {
    b, err := assets.FS.ReadFile("fonts/myfont.ttf")
    if err != nil {
        return nil, err
    }
    src, err := text.NewGoTextFaceSource(bytes.NewReader(b))
    if err != nil {
        return nil, err
    }
    return &text.GoTextFace{Source: src, Size: size}, nil
}

func DrawText(dst *ebiten.Image, s string, x, y int, face *text.GoTextFace, clr color.Color) {
    op := &text.DrawOptions{}
    op.GeoM.Translate(float64(x), float64(y))
    op.ColorScale.ScaleWithColor(clr)
    text.Draw(dst, s, face, op)
}
```

### Layout constants (`internal/ui/ebiten/layout.go`)

```go
const (
    TileSize     = 16
    ScreenWidth  = 1280
    ScreenHeight = 720
    DungeonW     = 800
    PanelH       = 360
)

var (
    DungeonRect = image.Rect(0, 0, DungeonW, ScreenHeight)
    PanelRect   = image.Rect(DungeonW, 0, ScreenWidth, PanelH)
    LogRect     = image.Rect(DungeonW, PanelH, ScreenWidth, ScreenHeight)
)
```

### `EbitenGame` at Phase 0a (`internal/ui/ebiten/game.go`)

```go
type EbitenGame struct {
    face *text.GoTextFace
}

func NewEbitenGame() (*EbitenGame, error) {
    face, err := loadFontFace(14)
    if err != nil {
        return nil, err
    }
    return &EbitenGame{face: face}, nil
}

func (g *EbitenGame) Update() error {
    if ebiten.IsKeyPressed(ebiten.KeyEscape) {
        return ebiten.Termination
    }
    return nil
}

func (g *EbitenGame) Draw(screen *ebiten.Image) {
    screen.Fill(color.RGBA{R: 15, G: 15, B: 20, A: 255})

    // placeholder panel
    for i, line := range []string{"HP: 20/20", "Class: Wizard", "Round: 1"} {
        DrawText(screen, line, PanelRect.Min.X+8, PanelRect.Min.Y+8+i*18, g.face, color.White)
    }

    // placeholder log
    for i, line := range []string{"Combat started.", "Bobert attacks Gorwin."} {
        DrawText(screen, line, LogRect.Min.X+8, LogRect.Min.Y+8+i*18, g.face, color.White)
    }
}

func (g *EbitenGame) Layout(outsideW, outsideH int) (int, int) {
    return ScreenWidth, ScreenHeight
}
```

### Files created in Phase 0a

- `internal/assets/assets.go` — embed declarations
- `internal/assets/sprites.png` — sprite sheet (moved from `assets/`)
- `internal/assets/fonts/<name>.ttf` — font (moved from `assets/fonts/`)
- `internal/ui/ebiten/game.go` — `EbitenGame` struct + loop methods
- `internal/ui/ebiten/text.go` — `loadFontFace`, `DrawText`
- `internal/ui/ebiten/layout.go` — constants and pane rects
- `cmd/espsq/main.go` — window setup, `ebiten.RunGame`

---

## Phase 0b — Sprite rendering

Load `assets/sprites.png` into `*ebiten.Image` at startup. Draw all 5 tiles in a row inside the dungeon area to verify sheet loading and sub-image extraction.

Key files:
- `internal/ui/ebiten/sprites.go` — `LoadSheet`, `TileID` constants (Floor=0, Wall=1, Player=2, Enemy=3, Dead=4), `DrawTile(dst *ebiten.Image, id TileID, px, py int)` using `SubImage(image.Rect(id*16, 0, id*16+16, 16))`

No world data yet. `cmd/espsq/main.go` calls `DrawTile` in a hardcoded loop.

---

## Phase 1 — Dungeon pane

Generate a world via `pcg_world.WorldGenerator` (same seed path as `spsq/main.go`) and render it into the dungeon pane using sprites only.

Render loop (two passes per frame):

**Pass 1 — terrain:**
```
for each (x, y) in [0, mapW) × [0, mapH):
    if world.IsOpaque(Pos{x, y}) → DrawTile(Wall, px, py)
    else                         → DrawTile(Floor, px, py)
```

**Pass 2 — actors:**
```
for each (x, y) where glyph != '·':
    switch glyph:
    case '@' → DrawTile(Player, px, py)
    case 'E' → DrawTile(Enemy, px, py)
    case 'x' → DrawTile(Dead, px, py)
```

`px = x * TileSize`, `py = y * TileSize`. Actor tiles are transparent in the interior so the floor from Pass 1 shows through.

New file: `internal/ui/ebiten/dungeon.go` — `DrawDungeon(dst *ebiten.Image, frame *client.MapFrame, paneRect image.Rectangle)` implementing both passes.

`cmd/espsq/main.go` at this stage: calls `pcg_world.WorldGenerator.Generate()`, builds a stub `client.MapFrame` with the world and empty `ActorPos`/`Glyphs`, calls `DrawDungeon`.

---

## Phase 2 — Three-pane layout

Wire all three panes together in a single window:
- Dungeon: left pane, sprite rendering from Phase 1
- Panel: right-top pane, actor stats via `DrawText`
- Log: right-bottom pane, log lines via `DrawText`

`layout.go` defines the three `image.Rectangle` pane rects derived from window size and `TileSize`. `Draw()` calls each pane's render function with its rect.

New files: `internal/ui/ebiten/panel.go`, `internal/ui/ebiten/log.go`

---

## Phase 3 — Wire to client.Client

Replace stub world/frame data with live `client.Client`, mirroring `cmd/spsq/main.go`'s setup (game server, controller wiring, channels).

**Event loop bridge** — `client.Next()` blocks; Ebitengine's `Update()` cannot. Bridge with a goroutine + `atomic.Pointer`:

```go
var latestFrame atomic.Pointer[client.Frame]
go func() {
    for {
        f := cl.Next()
        latestFrame.Store(f)
    }
}()
```

`Update()` reads `latestFrame.Load()` each tick. `Draw()` renders whatever frame is current.

`cmd/espsq/main.go` at this stage: identical game/state/controller setup to `spsq/main.go`, substitutes `ui.NewEbitenGame(cl)` for `ui.NewModel(cl)`, calls `ebiten.RunGame` instead of `tea.NewProgram(...).Run()`.

New file: `internal/ui/ebiten/input.go` — keyboard events → `cl.Move`, `cl.Attack`, `cl.EndTurn`, etc. modeled on `tui/input.go`.

---

## Phase 4 — Log scrolling + color spans

- Log pane tracks scroll offset; `Update()` handles scroll keys
- `trace.Event` carries a level field; map level → color for log lines
- `DrawText` extended to accept an optional color override per line

---

## Key files

| path | role |
|------|------|
| `internal/assets/assets.go` | `//go:embed` declarations |
| `internal/assets/sprites.png` | hand-authored sprite sheet |
| `internal/assets/fonts/<name>.ttf` | monospace font |
| `cmd/espsq/main.go` | entry point, mirrors spsq/main.go |
| `internal/ui/ebiten/game.go` | `EbitenGame`, `Update`/`Draw`/`Layout` |
| `internal/ui/ebiten/layout.go` | `TileSize`, pane rects |
| `internal/ui/ebiten/sprites.go` | sheet loading, `DrawTile` |
| `internal/ui/ebiten/text.go` | font face init, `DrawText` |
| `internal/ui/ebiten/dungeon.go` | two-pass map render |
| `internal/ui/ebiten/panel.go` | actor stats text render |
| `internal/ui/ebiten/log.go` | log line text render |
| `internal/ui/ebiten/input.go` | key → client intent dispatch |

---

## Verification

- **Step 0**: `assets/sprites.png` and font are in place; `go get github.com/hajimehoshi/ebiten/v2` succeeds
- **Phase 0a**: `make build-espsq && ./espsq` opens a window showing text in panel/log areas
- **Phase 0b**: window shows all 5 tiles rendered side by side in the dungeon area
- **Phase 1**: dungeon renders a generated cave map with walls and floor sprites
- **Phase 2**: window shows all three panes with correct geometry, no overdraw
- **Phase 3**: player can move (`hjkl` or arrows), combat resolves, panel/log update live
- **Phase 4**: log scrolls with PgUp/PgDn; error-level events appear in a distinct color
