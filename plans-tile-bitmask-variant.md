# Plan: Tile Bitmask + Variant — World Generation & TUI

## Context

The TUI currently recomputes an 8-neighbor bitmask from scratch on every render frame, including a cycle-detection mechanism (`borderCache`, `wallBorderCycleFallback`) to handle T-junctions that recurse into each other's rendered character. The ebit renderer uses raw `IsOpaque` neighbor checks inline. Neither knows about `Tile`.

The goal is to make `Tile` the authoritative source: bitmask and variant computed once at generation time, stored on the tile, consumed by both UIs. Phase 1 settles the world state. Phase 2 simplifies the TUI.

Save/load is not a concern — the world is fully regenerated from seed on load, so `Tile` data will be recomputed automatically.

---

## Phase 1: World Generation ✓

### 1. Update `internal/domain/types/tile.go` ✓

Add mask bit constants and flesh out the struct:

```go
const (
    MaskN  = 1 << iota // 1
    MaskE              // 2
    MaskS              // 4
    MaskW              // 8
    MaskNE             // 16
    MaskSE             // 32
    MaskSW             // 64
    MaskNW             // 128
)

type Tile struct {
    Pos     Pos
    Type    TileType
    Mask    int
    Variant float32  // hash(seed, x, y) in [0,1) — renderer interprets via thresholds
    Opaque  bool
    Blocked bool
}
```

### 2. Replace Opaque/Blocked maps on World (`internal/domain/world/world.go`) ✓

Remove `Opaque map[Pos]struct{}` and `Blocked map[Pos]struct{}`. Add `Tiles map[Pos]Tile`.

Update mutators:
- `SetWall(p)` → `w.Tiles[p] = Tile{Pos: p, Type: TileWall, Opaque: true, Blocked: true}`
- `SetFloor(p)` → `w.Tiles[p] = Tile{Pos: p, Type: TileFloor}`
- `ClearTile(p)` → same as SetFloor
- `New()` → initialize `Tiles: make(map[Pos]Tile)`

Update queries in `internal/domain/world/query.go`:
- `IsOpaque(p)` → `t, ok := w.Tiles[p]; return !ok || t.Opaque` (out-of-bounds stays opaque)
- `IsBlocked(p)` → same pattern with `t.Blocked`

Add accessor:
- `TileAt(p Pos) Tile` → returns tile or zero-value with `Opaque: true` for out-of-bounds

### 3. Add tile mask + variant computation ✓

New file `internal/domain/world/tiles.go`:

```go
func ComputeAllTiles(w *World, seed uint64) {
    for pos, tile := range w.Tiles {
        tile.Mask = computeMask(w, pos)
        tile.Variant = computeVariant(seed, pos)
        w.Tiles[pos] = tile
    }
}

func computeMask(w *World, p types.Pos) int {
    // Adjacent8 order: NW, N, NE, W, E, SW, S, SE
    masks := [8]int{MaskNW, MaskN, MaskNE, MaskW, MaskE, MaskSW, MaskS, MaskSE}
    mask := 0
    for i, neighbor := range p.Adjacent8() {
        if w.IsOpaque(neighbor) {
            mask |= masks[i]
        }
    }
    return mask
}

func computeVariant(seed uint64, p Pos) float32 {
    h := fnv.New64a()
    binary.Write(h, binary.LittleEndian, seed)
    binary.Write(h, binary.LittleEndian, int64(p.X))
    binary.Write(h, binary.LittleEndian, int64(p.Y))
    return float32(h.Sum64()>>11) / float32(1<<53)
}
```

### 4. Call from `Generate()` (`internal/domain/procedural/world/world.go`) ✓

After all postprocessors have run, before returning:

```go
world.ComputeAllTiles(gw.World, g.Spec.Seed)
```

### 5. Fix compilation fallout ✓

Files that reference `w.Opaque` or `w.Blocked` directly (not via `IsOpaque`/`IsBlocked`):
- `internal/domain/world/space.go` — check for direct map access
- `internal/domain/world/los.go`, `path.go` — likely already use `IsOpaque`/`IsBlocked`
- `internal/domain/procedural/world/spaces.go`, `postProcessors.go` — use `SetWall`/`SetFloor`

---

## Phase 2: TUI Simplification ✓

### 1. Client layer — remove Glyphs, add Species (`internal/client/`) ✓

`MapFrame`: delete `Glyphs [][]rune`.

`ActorFrame`: add `Species types.SpeciesKey`.

`applySnapshot` in `client.go`:
- Delete the glyph-building loop entirely (the `glyphs := make(...)` block and everything in it).
- In the actor-frame-building loop, populate `Species` from `a.Species` (or equivalent snapshot field).

### 2. Replace recursive wall border computation (`internal/ui/tui/mapview.go`) ✓

Delete entirely:
- `borderCache` type
- `GetWallBorderCharacter`
- `wallBorderChar`
- `wallBorderCycleFallback`
- `computeWallBorderChar`

Add `wallCharFromMask(w *world.World, pos types.Pos) string`:
- Read `w.TileAt(pos).Mask` for the cardinal bits (`mask & 0xF`)
- For 3-way T-junction cases, resolve orientation by checking the neighbor's mask directly:
  - `case MaskN|MaskE|MaskS`: east neighbor horizontal? `w.TileAt(east).Mask & (MaskE|MaskW) == MaskE|MaskW` → MiddleLeft, else Left
  - `case MaskE|MaskS|MaskW`: south neighbor vertical? `w.TileAt(south).Mask & (MaskN|MaskS) == MaskN|MaskS` → MiddleTop, else Top
  - `case MaskS|MaskW|MaskN`: west neighbor horizontal? → MiddleRight, else Right
  - `case MaskW|MaskN|MaskE`: north neighbor vertical? → MiddleBottom, else Bottom
- For the all-4-cardinal case, use diagonal bits (`mask >> 4`) for corner/cross selection.
- No recursion. No cycle detection needed.

### 3. Update `renderMap` in TUI ✓

Replace the Glyphs iteration with two passes:

**Tile pass** — iterate `world.Tiles`:
- Wall tiles: `wallCharFromMask(world, pos)`
- Non-wall tiles: look up `map[types.TileType]string` (e.g. `TileFloor → "·"`, `TileGround → "."`)

**Actor pass** — iterate `frame.Map.ActorPos`:
- `actorID → frame.ActorMap[actorID]`
- Dead actor: dead sprite/char directly
- Live actor: look up `map[types.SpeciesKey]string`

### 4. Update `cmd/printworld` ✓

Replace `tui.GetWallBorderCharacter` call with `tui.WallTiles` map lookup using the tile's stored mask.

---

## Phase 3: ebit Sprite Map

### 1. Define sprite maps in ebit

```go
var tileSprites  map[types.TileKey]Sprite    // TileKey = {Type, Mask}
var actorSprites map[types.SpeciesKey]Sprite
```

Populated at init/startup. Multiple `TileKey` values can point to the same `Sprite` where the sheet doesn't have a dedicated variant.

### 2. Update tile pass (`internal/ui/ebit/mapview.go`)

Replace the 3-way `IsOpaque` switch with:
```go
tile := world.TileAt(types.Pos{X: x, Y: y})
sprite, ok := tileSprites[types.TileKey{Type: tile.Type, Mask: tile.Mask}]
if !ok {
    sprite = tileSprites[types.TileKey{Type: tile.Type}] // fallback: mask=0
}
drawSprite(ctx.mapImg, ctx.dungeonSheet, sprite, px, py, ctx.scale*tileZoom)
```

### 3. Update actor/glyph pass

Replace the Glyphs iteration with `frame.Map.ActorPos`:
- `actorID → frame.ActorMap[actorID]`
- Dead: dead sprite
- Live: `actorSprites[actorFrame.Species]`

Keep passes separate (tile → actor → AoE → cursor). Actor sprites are 16×32 and must overdraw the tile layer.

### 4. Sprite sheet mapping

`dungeon.png` (the larger sheet) likely has more wall variants than `dungeon-double.png`. Phase 3 starts by mapping the existing sprites in `dungeonDef` to `TileKey` entries, then expands as new sprites are added to the sheet. The `TileKey{Type: TileWall}` (mask=0) serves as the fallback for any unrepresented mask combination.

---

## Verification

```bash
go build ./...
go test ./...
```

Manual:
- Run TUI — wall box-drawing characters render correctly, T-junctions and diagonal cases look right
- Run ebit — world renders without regression, actors appear correctly
- Save, reload — map layout and tile visuals identical to pre-save
