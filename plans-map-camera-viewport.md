# Map Camera / Viewport

## Context

The map is 60×60 tiles and is rendered in full each frame. On terminals shorter than 60 rows the bottom of the map is clipped — the player can walk off the visible area. This adds a camera that centers on the player every frame, clamped to the map boundary, so the map panel always shows the region around the player regardless of terminal size.

Darkvision is 60ft = 12 tiles, so centering on the player is the natural framing — the visible area tracks what the player can see.

## Design

- Camera always centers on the player each frame
- Viewport fills the map panel (no tile cap — whatever the terminal gives)
- Camera clamps to map boundary — near edges the player drifts off-center
- No dead zone, no flags, no state beyond `camX, camY`

## Files to change

| File | Change |
|---|---|
| `internal/client/client.go` | Add `PlayerPos() (types.Pos, bool)` method |
| `internal/ui/tui/model.go` | Add `camX, camY int` to `Model`; add `updateCamera()` method; call it on `frameMsg` and `WindowSizeMsg` |
| `internal/ui/tui/mapview.go` | Accept `camX, camY int` params; render the viewport slice using world coordinates |

---

## Step-by-step

### 1. `internal/client/client.go` — expose player position

```go
func (c *Client) PlayerPos() (types.Pos, bool) {
    if _, ok := c.playerIds[c.currentActor]; !ok {
        return types.Pos{}, false
    }
    pos, ok := c.frame.Map.ActorPos[c.currentActor]
    return pos, ok
}
```

### 2. `internal/ui/tui/model.go` — camera state + update logic

Add to `Model`:

```go
camX, camY int
```

Add helper:

```go
func (m *Model) updateCamera() {
    if m.frame == nil {
        return
    }

    h := m.height - 2
    w := m.width - 6
    sideW := w / 4
    mapW := w - sideW*2
    viewW := mapW - 2
    viewH := h - 2
    if viewW <= 0 || viewH <= 0 {
        return
    }

    p, ok := m.cl.PlayerPos()
    if !ok {
        return
    }
    mw := m.frame.Map.Width
    mh := m.frame.Map.Height

    m.camX = max(0, min(p.X-viewW/2, mw-viewW))
    m.camY = max(0, min(p.Y-viewH/2, mh-viewH))
}
```

Call `m.updateCamera()` at the end of both the `frameMsg` and `WindowSizeMsg` cases in `Update`.

Pass camera coords into `renderMap` from `View()`:

```go
renderMap(m.rctx, mapW, h, m.camX, m.camY)
```

### 3. `internal/ui/tui/mapview.go` — viewport-aware rendering

```go
func renderMap(ctx RenderCtx, width, height, camX, camY int) string {
    var b strings.Builder
    m := ctx.frame.Map

    viewW := width - 2
    viewH := height - 2

    for dy := 0; dy < viewH; dy++ {
        worldY := camY + dy
        if worldY >= len(m.Glyphs) {
            break
        }
        row := m.Glyphs[worldY]
        for dx := 0; dx < viewW; dx++ {
            worldX := camX + dx
            if worldX >= len(row) {
                break
            }
            if m.World != nil && m.World.IsOpaque(types.Pos{X: worldX, Y: worldY}) {
                b.WriteString(GetWallBorderCharacter(m.World, worldX, worldY))
            } else {
                b.WriteString(getGlyphStyle(row[worldX]))
            }
        }
        b.WriteByte('\n')
    }
    return MapBorderStyle.Width(width).Height(height).Render(b.String())
}
```

`RenderCtx` is unchanged.

---

## Verification

```
make build
make test
make lint
```

Manual smoke-test:
1. Start the game: `go run ./cmd/spsq/...`
2. Verify player (`@`) is centered in the map panel on load
3. Walk in any direction — map scrolls one tile per step, player stays centered
4. Walk to a map corner — camera clamps, player drifts toward the map-boundary edge
5. Resize the terminal — viewport fills the new panel size, player re-centers
