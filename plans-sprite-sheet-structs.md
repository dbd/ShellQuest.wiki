# Sprite Sheet Struct Refactor

## Context

`DungeonSheet` and the `BaseTiles`/`WallTiles` maps have been replaced with typed grouped structs (`TerrainSheet`, `FloorSprites`, `CeilingSprites`, `WallSprites`) in sprites.go. `dungeonTerrain` is already defined. tiles.go still references the deleted `WallTiles` and `dungeonDef.Wall` and needs to be finished.

---

### ~~1. New types + var — `internal/ui/ebit/sprites.go`~~ ✅

`Variant`, `FloorSprites`, `CeilingSprites`, `WallSprites`, `TerrainSheet`, and `dungeonTerrain` are all in place.

---

### 2. Restore simplified `WallTiles` + finish `baseTileForPos` — `internal/ui/ebit/tiles.go`

Bring back `WallTiles` but with values from `dungeonTerrain.Ceiling` and without the face-top entries (SW/S/SE) — those are now detected by the south-neighbour look-ahead in code. Also remove `BaseTiles`; floor is handled directly in `baseTileForPos`.

```go
var (
	mN  = types.MaskN
	mE  = types.MaskE
	mS  = types.MaskS
	mW  = types.MaskW
	mNE = types.MaskNE
	mNW = types.MaskNW
	mSE = types.MaskSE
	mSW = types.MaskSW

	WallTiles = map[types.TileKey]Sprite{
		// surrounded
		{Type: types.TileWall, Mask: mN | mE | mS | mW | mNW | mNE | mSW | mSE}: dungeonTerrain.Ceiling.C,
		// inner corners
		{Type: types.TileWall, Mask: mN | mE | mS | mW | mNW | mNE | mSW}: dungeonTerrain.Ceiling.ISE,
		{Type: types.TileWall, Mask: mN | mE | mS | mW | mNW | mNE | mSE}: dungeonTerrain.Ceiling.ISW,
		{Type: types.TileWall, Mask: mN | mE | mS | mW | mNW | mSW | mSE}: dungeonTerrain.Ceiling.INE,
		{Type: types.TileWall, Mask: mN | mE | mS | mW | mNE | mSW | mSE}: dungeonTerrain.Ceiling.INW,
		// ceiling edges (cardinal bits only)
		{Type: types.TileWall, Mask: mS | mE}:      dungeonTerrain.Ceiling.NW,
		{Type: types.TileWall, Mask: mS | mE | mW}: dungeonTerrain.Ceiling.N,
		{Type: types.TileWall, Mask: mS | mW}:      dungeonTerrain.Ceiling.NE,
		{Type: types.TileWall, Mask: mN | mE | mS}: dungeonTerrain.Ceiling.W,
		{Type: types.TileWall, Mask: mN | mW | mS}: dungeonTerrain.Ceiling.E,
	}
)
```

`baseTileForPos` with three code paths before the map:

```go
func baseTileForPos(ctx RenderCtx, pos types.Pos) Sprite {
	tile := ctx.frame.Map.World.Tiles[pos]
	t := dungeonTerrain

	// Non-wall
	if tile.Type != types.TileWall {
		for _, v := range t.Floor.Variants {
			if tile.Variant > v.Min && tile.Variant < v.Max {
				return v.Sprite
			}
		}
		return t.Floor.Default
	}

	cmask := tile.Mask & (types.MaskN | types.MaskE | types.MaskS | types.MaskW)

	// Face-body: south is floor
	if cmask&types.MaskS == 0 {
		return t.Wall.Face
	}

	south := ctx.frame.Map.World.Tiles[pos.AddXY(0, 1)]

	// Face-top: south neighbour's south is floor.
	// Inner corner sprites only belong in the ceiling branch — the same 8-bit mask
	// can match an inner corner entry AND a face-top edge tile, so no map lookup here.
	if south.Mask&types.MaskS == 0 {
		eMask := tile.Mask&types.MaskSE != 0
		wMask := tile.Mask&types.MaskSW != 0
		if eMask && !wMask {
			return t.Ceiling.SW
		} else if !eMask && wMask {
			return t.Ceiling.SE
		}
		return t.Ceiling.S
	}

	// Ceiling tiles: use full mask for all-4-cardinal so inner corner entries match.
	lookupMask := cmask
	if cmask == types.MaskC {
		lookupMask = tile.Mask
	}
	if s, ok := WallTiles[types.TileKey{Type: tile.Type, Mask: lookupMask}]; ok {
		return s
	}
	return t.Wall.Face
}
```

---

## Files to Modify

| File | Change |
|---|---|
| `internal/ui/ebit/tiles.go` | Restore `WallTiles` with `dungeonTerrain.Ceiling` values (no face-top entries); update `baseTileForPos` |

---

## Verification

```bash
make build
```

Manual with `debugMask = true`:
- Ceiling interior left-edge tiles show `W` sprite
- Face-top row shows `SW`/`S`/`SE`
- Face-body (southernmost wall tile before floor) shows `Wall.Face`
- Inner corners render correctly at concave corners
