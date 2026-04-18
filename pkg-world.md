# World

Package: `internal/domain/world`

## Purpose

The world package manages spatial state: the tile map, actor positions, line of sight, and spatial queries. It is part of authoritative state — `State.World` is a `*world.World` that persists across turns and is included in snapshots.

---

## World Struct (`world.go`)

`World` holds the area ID, width/height, and four maps: `Opaque` (tiles that block LOS), `Blocked` (tiles that block movement), `ActorPos` (actor → position), and `Occupant` (position → actor, the inverse index). `ActorPos` and `Occupant` are kept in sync by all placement operations. A wall is both blocked and opaque; a creature's space is blocked but not opaque.

`New(width, height)` auto-generates an `AreaID`. `NewSimpleWorld()` creates a hardcoded 20×20 room with walls on the border.

---

## Tile Modification

`SetWall(p)`, `SetFloor(p)`, `SetVoid(p)`, and `ClearTile(p)` modify tile flags. Walls set both `Blocked` and `Opaque`; floors clear both; void removes the tile from navigable space entirely.

---

## Query API (`query.go`)

`InBounds`, `IsPassable`, `IsOpaque`, `PosOf(actorID)`, `ActorAt(pos)`, and `ActorsInArea(center, radius)` are read-only queries. `ActorsInArea` returns all actors within a Chebyshev radius — used for AOE targeting and AI awareness.

---

## Spatial Queries (`distance.go`)

`Distance(start, end)` returns Chebyshev distance. `IsAdjacent(start, end)` returns true when distance is 1. `InRange(start, radius)` returns all in-bounds positions within the radius. Chebyshev distance means diagonal moves cost the same as cardinal moves, matching standard D&D 5e grid movement.

---

## Line of Sight (`los.go`)

`HasLineOfSight(from, to)` uses Bresenham's line algorithm: walks tiles along the line and returns false if any intermediate tile is opaque. Endpoints are not checked. Used by the AI before attacking; not yet integrated into the resolver for ranged attack validation.

---

## Pathfinding (`path.go`)

`World.Path(from, to, passable)` is an A* implementation using Chebyshev heuristic. Explores 8-directional neighbors. When `passable` is true, skips non-passable tiles and occupied actor positions. Returns the ordered path of positions (not including `from`), or an error if no path exists. Not yet wired into AI movement.

---

## Placement (`place.go`)

`PlaceActor`, `MoveActor`, `RemoveActor`, and `Swap` all return errors. `MoveActor` validates that the destination is passable and not occupied, then updates both `ActorPos` and `Occupant`. `Swap` exchanges two actors' positions for teleportation or forced movement.

---

## Integration with State

Position is not stored on `Actor` — it is always queried from `World`. The game provides `ActorPosLookup` to resolvers directly as `g.state.World.PosOf`.

---

## Test Support

`testutil/world/simple_dungeon.go` provides `SimpleDungeon()` — a small rectangular dungeon for integration tests that need spatial context.

---

## Debug Output (`print.go`)

`World.Print()` renders the world as ASCII art (`#` walls, `.` floors, `@` actors). Not used in the production TUI — the TUI has its own renderer.

---

## What Is Missing

- **Area transitions** — no multi-area support; `AreaID` exists but there is no mechanism for moving between areas.
- **Terrain effects** — no difficult terrain or movement cost modifiers.
- **Fog of war** — no per-actor visibility tracking.
- **AI pathfinding** — `Path` exists but is not yet wired into AI movement; the AI still cannot navigate around obstacles.

---

## Next Steps

- Wire `Path` into AI movement so actors navigate around obstacles.
- Add fog of war as a per-actor `Visible map[types.Pos]bool` updated each turn by LOS sweeps.
- Add area transition support: `ExitTile` type, area loading, actor transfer between worlds.
