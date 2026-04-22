# World

Package: `internal/domain/world`

## Purpose

The world package manages spatial state: the tile map, actor positions, line of sight, pathfinding, and spatial queries. It is part of authoritative state — `State.World` is a `*world.World` that persists across turns and is included in snapshots.

---

## World Struct (`world.go`)

`World` holds the area ID, width/height, and four maps: `Opaque` (tiles that block LOS), `Blocked` (tiles that block movement), `ActorPos` (actor → position), and `Occupant` (position → actor, the inverse index). `ActorPos` and `Occupant` are kept in sync by all placement operations.

`New(width, height)` auto-generates an `AreaID`. `NewSimpleWorld()` creates a hardcoded 20×20 room with walls on the border.

---

## Tile Modification

`SetWall(p)`, `SetFloor(p)`, `SetVoid(p)`, and `ClearTile(p)` modify tile flags. Walls set both `Blocked` and `Opaque`; floors clear both.

---

## Query API (`query.go`)

`InBounds`, `IsPassable`, `IsOpaque`, `PosOf(actorID)`, `ActorAt(pos)` are the core read-only queries.

`ActorsInArea() []ActorID` returns all actors currently placed in the world (no radius filtering — returns everyone).

`ClosestActors(target ActorID) ([]ActorID, error)` returns all other actors sorted by Chebyshev distance to `target`, ties broken by `ActorID` — fully deterministic. Used by the AI controller for target selection.

---

## Spatial Queries (`distance.go`)

`Distance(start, end Pos) DistanceTiles` — Chebyshev distance.

`ActorDistance(start, end ActorID) DistanceTiles` — distance between two actors by looking up their positions. Used by the client for range display.

`IsAdjacent(start, end Pos)` — true when Chebyshev distance is 1.

`InRange(start Pos, radius int) []Pos` — all in-bounds positions within the radius.

Chebyshev distance means diagonal moves cost the same as cardinal moves, matching standard D&D 5e grid movement.

---

## Line of Sight (`los.go`)

`HasLineOfSight(from, to Pos)` uses Bresenham's line algorithm: walks tiles along the line and returns false if any intermediate tile is opaque. Endpoints are not checked. Used by `rules.CanTarget` for LOS validation.

---

## Pathfinding (`path.go`)

`World.Path(from, to Pos) ([]Pos, error)` is an A* implementation using Chebyshev heuristic. Explores 8-directional neighbors, skipping impassable tiles and occupied actor positions. Returns the ordered path of positions (not including `from`). Used by `AIController` to navigate toward targets when out of attack range.

---

## Placement (`place.go`)

`PlaceActor`, `MoveActor`, `RemoveActor`, and `Swap` all return errors. `MoveActor` validates the destination is passable and unoccupied, then updates both `ActorPos` and `Occupant`. `Swap` exchanges two actors' positions.

---

## Space (`space.go`)

`Space` is a detected contiguous region of passable tiles with spatial metadata used for world generation and actor/loot placement. It lives in `domain/world` — not in `procedural/world` — because the spatial data it computes is useful at runtime (e.g., placing actors in room centers).

`Space.FloodFill(w, start, visited)` performs an 8-directional BFS from `start` to enumerate all tiles in the contiguous region into `Space.Tiles`.

`Space.ComputeWallDistances(w)` runs a multi-pass distance transform: tiles adjacent to impassable tiles get distance 1, then each pass propagates `min(neighbor)+1` outward. Results are stored in `Space.WallDistances`. Tiles with the maximum distance are collected as `Space.Centers` — the deepest points of the room, used as corridor endpoints and preferred actor spawn locations.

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

---

## Next Steps

- Add fog of war as a per-actor `Visible map[types.Pos]bool` updated each turn by LOS sweeps.
- Add area transition support: `ExitTile` type, area loading, actor transfer between worlds.
