# Area

Package: `internal/domain/area`

## Purpose

The area package manages spatial state: the tile map, actor positions, line of sight, pathfinding, and spatial queries. It is part of authoritative state — `State.Area` is a `*area.Area` that persists across turns and is included in snapshots.

---

## Area Struct (`area.go`)

`Area` holds the area ID, width/height, and these maps: `Tiles` (position → `types.Tile`, whose `Blocked` and `Opaque` flags drive movement and LOS), `ActorPos` (actor → position), and `Occupant` (position → actor, the inverse index). `ActorPos` and `Occupant` are kept in sync by all placement operations. `Spaces` holds the spaces found during generation.

`New(width, height)` auto-generates an `AreaID` and fills every tile with floor. The hardcoded 20×20 test room is `TestWorld.NewDungeon()` in [Testutil](pkg-testutil).

---

## Tile Modification

`SetWall(p)`, `SetFloor(p)`, `SetVoid(p)`, and `ClearTile(p)` replace the tile at `p`. Walls set both `Blocked` and `Opaque`; floors, void and cleared tiles clear both.

`UpdateTiles(seed)` computes each tile's wall mask and a seeded visual variant. Generation calls it once the map is final.

---

## Query API (`query.go`)

`InBounds`, `IsPassable`, `IsOpaque`, `PosOf(actorID)`, `ActorAt(pos)` are the core read-only queries. Out-of-bounds positions are opaque.

`Actors() []ActorID` returns all actors currently placed in the area (no radius filtering — returns everyone).

`ClosestActors(target ActorID) ([]ActorID, error)` returns all other actors sorted by Chebyshev distance to `target`, ties broken by `ActorID` — fully deterministic. Used by the AI controller for target selection.

`TilesInAoE(origin, target Pos, aoe AoESpec)` returns the tiles an area of effect covers, and `ActorsInAoE` the actors on them. Used by the cast resolver for area spells.

---

## Spatial Queries (`distance.go`)

`Distance(start, end Pos) DistanceTiles` — Chebyshev distance.

`ActorDistance(start, end ActorID) DistanceTiles` — distance between two actors by looking up their positions. Used by the client for range display.

`IsAdjacent(start, end Pos)` — true when Chebyshev distance is 1.

`InRange(start Pos, radius DistanceTiles) []Pos` — all in-bounds positions within the radius.

Chebyshev distance means diagonal moves cost the same as cardinal moves, matching standard D&D 5e grid movement.

---

## Line of Sight (`los.go`)

`HasLineOfSight(from, to Pos)` uses Bresenham's line algorithm: walks tiles along the line and returns false if any intermediate tile is opaque. Endpoints are not checked. Used by `rules.CanTarget` for LOS validation.

---

## Pathfinding (`path.go`)

`Area.Path(from, to Pos) ([]Pos, error)` is an A* implementation using Chebyshev heuristic. Explores 8-directional neighbors, skipping impassable tiles and occupied actor positions. Returns the ordered path of positions (not including `from`). Used by `AIController` to navigate toward targets when out of attack range.

---

## Placement (`place.go`)

`PlaceActor`, `MoveActor`, `RemoveActor`, and `Swap` all return errors. `MoveActor` validates the destination is passable and unoccupied, then updates both `ActorPos` and `Occupant`. `Swap` exchanges two actors' positions.

---

## Space (`space.go`)

`Space` is a detected contiguous region of passable tiles with spatial metadata used for area generation and actor/loot placement. It lives in `domain/area` — not in `procedural/area` — because the spatial data it computes is useful at runtime (e.g., placing actors in room centers).

`Space.FloodFill(ar, start, visited)` performs an 8-directional BFS from `start` to enumerate all tiles in the contiguous region into `Space.Tiles`.

`Space.ComputeWallDistances(ar)` runs a multi-pass distance transform: tiles adjacent to impassable tiles get distance 1, then each pass propagates `min(neighbor)+1` outward. Results are stored in `Space.WallDistances`. Tiles with the maximum distance are collected as `Space.Centers` — the deepest points of the room, used as corridor endpoints and preferred actor spawn locations.

---

## Integration with State

Position is not stored on `Actor` — it is always queried from `Area`. Resolvers read it through `resolve.Ctx.Area` (`ctx.Area.PosOf`).

---

## Test Support

`testutil/world/dungeon.go` provides `TestWorld.NewDungeon()` — a 20×20 walled room for tests that need spatial context. `state.NewState` requires an area, so tests pass this one.

---

## Debug Output (`print.go`)

`Area.Print(actorLabels)` renders the area as ASCII art (`#` walls, `·` floors, actors by their label rune or `@`). Not used in the production TUI — the TUI has its own renderer.

---

## What Is Missing

- **Area transitions** — no multi-area support; `AreaID` exists but there is no mechanism for moving between areas.
- **Terrain effects** — no difficult terrain or movement cost modifiers.
- **Fog of war** — no per-actor visibility tracking.

---

## Next Steps

- Add fog of war as a per-actor `Visible map[types.Pos]bool` updated each turn by LOS sweeps.
- Add area transition support: `ExitTile` type, area loading, actor transfer between areas.
