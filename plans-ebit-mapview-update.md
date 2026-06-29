# ebit mapview update

Port four missing mapview features from `internal/ui/tui/mapview.go` into `internal/ui/ebit/mapview.go`: camera offset, cursor overlay, AoE highlight overlay, and neighbor-aware wall tile selection using `dungeon.png`.

`dungeon.png` is a 4×4 grid of 16×16 tiles. The cardinal-neighbor bitmask (N=1, E=2, S=4, W=8) maps directly to tile index, so tile 0 = no neighbors, tile 15 = all four. `drawTile` indexes a horizontal strip; a 2D variant is needed for the dungeon sheet.

---

### ~~Step 1: `internal/ui/ebit/render.go`~~ ✓ DONE

Add `TilePickPending`, `CursorPos`, `HighlightedTiles` to `RenderCtx`.

### ~~Step 2: `internal/ui/ebit/game.go`~~ ✓ DONE

Add `camX`, `camY int` to `Game`.

### ~~Step 3: `internal/ui/ebit/game.go`~~ ✓ DONE

Add `updateCamera()` method.

### ~~Step 4: `internal/ui/ebit/game.go`~~ ✓ DONE

Call `updateCamera()` in `Update()` after storing a new frame.

### ~~Step 5: `internal/ui/ebit/game.go`~~ ✓ DONE

In `Draw()`, zero out `TilePickPending`, `CursorPos`, `HighlightedTiles` on `rctx` before calling `renderMap`.

---

## Step 6: `internal/ui/ebit/assets.go`

Add `dungeon.png` to the embed directive:

```go
//go:embed assets/sprites/sprites.png assets/sprites/borders.png assets/sprites/dungeon.png assets/fonts/PixelifySans-Regular.ttf
var assetFS embed.FS
```

## Step 7: `internal/ui/ebit/sprites.go`

Add `loadDungeon()`, `drawDungeonTile()`, and the 16 wall tile constants.

`drawDungeonTile` computes row/col from the tile ID for 2D sheet indexing:

```go
func loadDungeon() (*eb.Image, error) {
    f, err := assetFS.Open("assets/sprites/dungeon.png")
    if err != nil {
        return nil, err
    }
    img, _, err := image.Decode(f)
    if err != nil {
        return nil, err
    }
    return eb.NewImageFromImage(img), f.Close()
}

func drawDungeonTile(dst, sheet *eb.Image, id tileID, px, py int, scale float64) {
    col := int(id) % 4
    row := int(id) / 4
    x0 := col * tileSize
    y0 := row * tileSize
    sub := sheet.SubImage(image.Rect(x0, y0, x0+tileSize, y0+tileSize)).(*eb.Image)
    op := &eb.DrawImageOptions{}
    op.GeoM.Scale(scale, scale)
    op.GeoM.Translate(float64(px), float64(py))
    dst.DrawImage(sub, op)
}
```

Add wall tile constants. Bitmask value = tile index, so no lookup table is needed:

```go
const (
    dungeonWall0    tileID = 0  // 0000 isolated
    dungeonWallN    tileID = 1  // 0001
    dungeonWallE    tileID = 2  // 0010
    dungeonWallNE   tileID = 3  // 0011
    dungeonWallS    tileID = 4  // 0100
    dungeonWallNS   tileID = 5  // 0101 vertical
    dungeonWallES   tileID = 6  // 0110
    dungeonWallNES  tileID = 7  // 0111
    dungeonWallW    tileID = 8  // 1000
    dungeonWallNW   tileID = 9  // 1001
    dungeonWallEW   tileID = 10 // 1010 horizontal
    dungeonWallNEW  tileID = 11 // 1011
    dungeonWallSW   tileID = 12 // 1100
    dungeonWallNSW  tileID = 13 // 1101
    dungeonWallESW  tileID = 14 // 1110
    dungeonWallNESW tileID = 15 // 1111 cross
)
```

## Step 8: `internal/ui/ebit/render.go`

Add `dungeonSheet *eb.Image` to `RenderCtx`:

```go
type RenderCtx struct {
    hasFrame         bool
    frame            client.Frame
    face             *text.GoTextFace
    sheet            *eb.Image
    dungeonSheet     *eb.Image
    borders          *eb.Image
    scale            float64
    logScroll        int
    sidebarImg       *eb.Image
    mapImg           *eb.Image
    logImg           *eb.Image
    TilePickPending  bool
    CursorPos        types.Pos
    HighlightedTiles map[types.Pos]bool
}
```

## Step 9: `internal/ui/ebit/game.go`

In `NewGame`, call `loadDungeon()` and store in `rctx`:

```go
dungeon, err := loadDungeon()
if err != nil {
    return nil, err
}
```

Add to the `RenderCtx` literal:

```go
dungeonSheet: dungeon,
```

## Step 10: `internal/ui/ebit/mapview.go`

Add `wallTileID`. The bitmask maps directly to tile index:

```go
func wallTileID(world *domain_world.World, x, y int) tileID {
    mask := 0
    if world.IsOpaque(types.Pos{X: x, Y: y - 1}) {
        mask |= 1
    }
    if world.IsOpaque(types.Pos{X: x + 1, Y: y}) {
        mask |= 2
    }
    if world.IsOpaque(types.Pos{X: x, Y: y + 1}) {
        mask |= 4
    }
    if world.IsOpaque(types.Pos{X: x - 1, Y: y}) {
        mask |= 8
    }
    return tileID(mask)
}
```

## Step 11: `internal/ui/ebit/mapview.go`

Replace `renderMap` with a version that accepts `camX`, `camY`, translates world coords to viewport coords, uses `drawDungeonTile` for walls, and adds AoE highlight and cursor passes:

```go
func renderMap(ctx RenderCtx, camX, camY int) {
    ctx.mapImg.Clear()
    mw := ctx.mapImg.Bounds().Dx()
    mh := ctx.mapImg.Bounds().Dy()
    drawNineSlice(ctx.mapImg, ctx.borders, 0, 0, mw, mh, ctx.scale)
    if !ctx.hasFrame || ctx.frame.Map.World == nil {
        return
    }

    world := ctx.frame.Map.World
    ts := int(math.Round(float64(tileSize) * ctx.scale))
    cs := int(math.Round(float64(borderSlice) * ctx.scale))
    innerRight := mw - cs
    innerBottom := mh - cs

    // tile pass
    for y := 0; y < world.Height; y++ {
        vy := y - camY
        if vy < 0 {
            continue
        }
        for x := 0; x < world.Width; x++ {
            vx := x - camX
            if vx < 0 {
                continue
            }
            px := cs + vx*ts
            py := cs + vy*ts
            if px+ts > innerRight || py+ts > innerBottom {
                continue
            }
            if world.IsOpaque(types.Pos{X: x, Y: y}) {
                drawDungeonTile(ctx.mapImg, ctx.dungeonSheet, wallTileID(world, x, y), px, py, ctx.scale)
            } else {
                drawTile(ctx.mapImg, ctx.sheet, tileFloor, px, py, ctx.scale)
            }
        }
    }

    // glyph pass
    for y, row := range ctx.frame.Map.Glyphs {
        vy := y - camY
        if vy < 0 {
            continue
        }
        for x, g := range row {
            if g == '·' {
                continue
            }
            vx := x - camX
            if vx < 0 {
                continue
            }
            px := cs + vx*ts
            py := cs + vy*ts
            if px+ts > innerRight || py+ts > innerBottom {
                continue
            }
            switch g {
            case '@':
                drawTile(ctx.mapImg, ctx.sheet, tilePlayer, px, py, ctx.scale)
            case 'E':
                drawTile(ctx.mapImg, ctx.sheet, tileEnemy, px, py, ctx.scale)
            case 'x':
                drawTile(ctx.mapImg, ctx.sheet, tileDead, px, py, ctx.scale)
            }
        }
    }

    // AoE highlight pass
    for pos, highlighted := range ctx.HighlightedTiles {
        if !highlighted {
            continue
        }
        vx := pos.X - camX
        vy := pos.Y - camY
        if vx < 0 || vy < 0 {
            continue
        }
        px := float32(cs + vx*ts)
        py := float32(cs + vy*ts)
        if int(px)+ts > innerRight || int(py)+ts > innerBottom {
            continue
        }
        vector.FillRect(ctx.mapImg, px, py, float32(ts), float32(ts),
            color.RGBA{R: 0x5F, G: 0xFF, B: 0xFF, A: 0x60}, true)
    }

    // cursor pass
    if ctx.TilePickPending {
        vx := ctx.CursorPos.X - camX
        vy := ctx.CursorPos.Y - camY
        if vx >= 0 && vy >= 0 {
            px := float32(cs + vx*ts)
            py := float32(cs + vy*ts)
            if int(px)+ts <= innerRight && int(py)+ts <= innerBottom {
                vector.FillRect(ctx.mapImg, px, py, float32(ts), float32(ts),
                    color.RGBA{R: 0xFF, G: 0xFF, B: 0xFF, A: 0x80}, true)
            }
        }
    }
}
```

Update `game.go` `Draw()` to pass `camX`/`camY`:

```go
renderMap(g.rctx, g.camX, g.camY)
```

Update imports in `mapview.go`:

```go
import (
    "image/color"
    "math"

    "github.com/dbd/ShellQuest/internal/domain/types"
    domain_world "github.com/dbd/ShellQuest/internal/domain/world"
    "github.com/hajimehoshi/ebiten/v2/vector"
)
```

---

## Verification

```
make build-internal   # compiles without error
make lint             # no new lint errors
```

Run the game and verify:
- Map scrolls to keep the player centered as they move.
- Wall tiles render with teal edge variants based on their neighbors.
