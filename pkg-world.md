# World

Package: `internal/domain/world`

## Purpose

The world package manages spatial state: the tile map, actor positions, line of sight, and spatial queries. It is part of authoritative state — `State.World` is a `*world.World` that persists across turns and is included in snapshots.

---

## World Struct (`world.go`)

```go
type World struct {
    ID      types.AreaID
    Width   int
    Height  int
    Opaque  map[types.Pos]struct{}   // tiles that block line of sight
    Blocked map[types.Pos]struct{}   // tiles that block movement
    ActorPos map[types.ActorID]types.Pos  // actor → position
    Occupant map[types.Pos]types.ActorID  // position → actor (inverse index)
}
```

`ActorPos` and `Occupant` are inverses of each other and are kept in sync by all placement operations. `Blocked` and `Opaque` are independent — a wall is both; a creature's space is blocked but not opaque.

### Construction

```go
func New(width, height int) *World        // auto-generates AreaID
func NewSimpleWorld() *World              // hardcoded 20×20, walls on border
```

`NewSimpleWorld` creates a rectangular 20×20 room for testing and initial demos. `New` auto-generates an `AreaID` via `types.NewAreaID()`.

### Tile Modification

```go
func (w *World) SetWall(p types.Pos)
func (w *World) SetFloor(p types.Pos)
func (w *World) SetVoid(p types.Pos)   // removes from all maps
func (w *World) ClearTile(p types.Pos) // removes blocked/opaque flags, keeps position valid
func (w *World) Bounds() (width, height int)
```

Walls set both `Blocked` and `Opaque`. Floors clear both. Void removes the tile from the navigable space entirely.

---

## Query API (`query.go`)

```go
func (w *World) InBounds(p types.Pos) bool
func (w *World) IsPassable(p types.Pos) bool   // !Blocked[p]
func (w *World) IsOpaque(p types.Pos) bool     // Opaque[p]
func (w *World) PosOf(id types.ActorID) (types.Pos, bool)
func (w *World) ActorAt(p types.Pos) (types.ActorID, bool)
func (w *World) ActorsInArea(center types.Pos, radius int) []types.ActorID
```

`ActorsInArea` returns all actors within a Chebyshev radius — used for AOE targeting and AI awareness.

---

## Spatial Queries (`distance.go`)

```go
func (w *World) Distance(start, end types.Pos) types.DistanceTiles  // Chebyshev distance
func (w *World) IsAdjacent(start, end types.Pos) bool               // Distance == 1
func (w *World) InRange(start types.Pos, radius int) []types.Pos    // all positions within radius
```

All are methods on `*World`. Chebyshev distance means diagonal moves cost the same as cardinal moves. This matches standard D&D 5e grid movement. `InRange` returns all in-bounds positions within the Chebyshev radius, not a bool.

---

## Line of Sight (`los.go`)

```go
func (w *World) HasLineOfSight(from, to types.Pos) bool
```

Implemented using Bresenham's line algorithm. Walks tiles along the line between `from` and `to`; returns false if any intermediate tile is `Opaque`. The endpoints themselves are not checked for opacity.

Used by the AI controller to verify that a target is visible before attacking. Not yet integrated into the resolver for ranged attack validation.

---

## Placement (`place.go`)

All placement operations return errors — callers must handle placement failures.

```go
func (w *World) PlaceActor(id types.ActorID, p types.Pos) error
func (w *World) MoveActor(id types.ActorID, to types.Pos) error
func (w *World) RemoveActor(id types.ActorID) error
func (w *World) Swap(a, b types.ActorID) error
```

`MoveActor` validates that the destination is passable and not occupied. It updates both `ActorPos` and `Occupant` atomically. The reducer `reduceMoveActor` calls `World.MoveActor` after a `Move` event is applied.

`Swap` exchanges two actors' positions — intended for teleportation or forced movement effects.

---

## Integration with State

The `World` is stored directly on `State` as `*world.World`. Position is not stored on `Actor` — it is always queried from `World`. This avoids position duplication and ensures a single source of truth for spatial state.

The game provides `ActorPosLookup` to resolvers directly as `g.state.World.PosOf`:

```go
ctx.ActorPosLookup = g.state.World.PosOf
```

---

## Test Support (`testutil/world/simple_dungeon.go`)

```go
func SimpleDungeon() *world.World
```

Creates a small rectangular dungeon for integration tests. Used in tests that need spatial context (move resolution, LOS checks, AI targeting).

---

## Debug Output (`print.go`)

```go
func (w *World) Print() string
```

Renders the world as ASCII art for debugging. Walls are `#`, floors are `.`, actors are `@`. Not used in production UI — the TUI has its own renderer.

---

## What Is Missing

- **Pathfinding** — no A* or similar algorithm; the AI cannot navigate around obstacles and will fail to move if the direct path is blocked.
- **Area transitions** — no multi-area support; `AreaID` exists on `World` but there is no mechanism for moving between areas.
- **Terrain effects** — no difficult terrain, no terrain-based movement cost modifiers.
- **Fog of war** — no per-actor visibility tracking; all actors can "see" all positions.
- **Room/region abstraction** — `World` is a flat tile grid; no higher-level room or zone concept.

---

## Next Steps

- Implement A* pathfinding so the AI can navigate around obstacles.
- Add fog of war as a per-actor `Visible map[types.Pos]bool` updated each turn by LOS sweeps.
- Add area transition support: `ExitTile` type, area loading, actor transfer between worlds.
