# Struct-Based Sprite Sheet Definitions

Replace implicit positional `tileID int` system with named struct fields per sheet.
Excludes character sprite changes (still 16×16).

## Files

- `internal/ui/ebit/sprites.go` — new types + draw function
- `internal/ui/ebit/mapview.go` — 3-tile wall logic
- `internal/ui/ebit/layout.go` — remove borderSlice
- `internal/ui/ebit/game.go` — update loaders

## New types

```go
type Sprite struct{ X, Y, W, H int }
type DungeonSheet struct{ Floor, WallTop, Wall Sprite }
type NineSlice struct{ TopLeft, Top, TopRight, Left, Center, Right, BottomLeft, Bottom, BottomRight Sprite }
type CharSheet struct{ Player, Enemy, Dead Sprite }
```

## Wall rendering

- Floor tile → drawSprite(dungeon.Floor)
- Wall tile → drawSprite(dungeon.WallTop)
- Wall tile with open tile to south → also drawSprite(dungeon.Wall) at py + scaledTileSize
