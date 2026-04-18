# Procedural World Generation

Package: `internal/domain/procedural/world`

## Purpose

Generates playable dungeon maps at runtime using configurable algorithms. The output is a `domain_world.World` (the same authoritative world type used at runtime) plus spatial metadata: detected open spaces, wall-distance maps, and center points. A separate `GeneratedWorld` type wraps those results and carries the corridor-carving logic that connects isolated spaces.

---

## Entry Point (`world.go`)

`WorldGenerationSpec` holds the parameters: `Width`, `Height`, `FillRatio` (fraction of tiles seeded as walls before smoothing), `Iterations` (CA smoothing passes), and `Algo` (currently only `WorldCellularAutomata`).

`WorldGenerator.Generate()` runs the selected algorithm, identifies disconnected floor spaces, merges their wall-distance maps, then calls `ConnectSpaces` to ensure all spaces are reachable. It returns a `GeneratedWorld`.

`GeneratedWorld` carries:
- `World` — the fully constructed `*domain_world.World`
- `Spaces` — slice of identified `Space` values
- `WallDistance` — merged `map[types.Pos]int` across all spaces (used by `printworld` to render depth)
- `Rng` — the RNG instance used, so the caller can re-seed or inspect the seed

---

## Cellular Automata (`cellularAutomata.go`)

`CellularAutomataGenerate()` runs in three phases:

1. **Border walls** — hard walls are stamped on all four edges.
2. **Random seed** — `FillRatio × Width × Height` interior tiles are randomly set to wall.
3. **Smoothing** — for each iteration, every tile is re-evaluated against its 8 neighbors:
   - 5 or more wall neighbors → becomes (or stays) wall
   - 6 or more floor neighbors → becomes floor
   - Border walls are re-stamped after each pass to prevent edge erosion.

The result is cave-like organic rooms with occasional isolated pockets.

---

## Space Detection and Wall Distances (`spaces.go`)

### `identifySpaces`

A flood-fill pass (8-directional BFS) labels every contiguous passable region as a distinct `Space`. Each space gets an integer ID assigned in scan order.

### `Space.wallDistances`

A multi-pass distance transform: tiles adjacent to any impassable tile are assigned distance 1; each subsequent pass propagates `min(neighbor_distance) + 1` outward. The result is `WallDistances map[types.Pos]int`. Tiles with the maximum distance are collected as `Centers` — the deepest points of the space, used as corridor endpoints.

### `Neighbor` and `ConnectSpaces`

`ConnectSpaces` runs a two-pass connectivity algorithm:

**First pass** — for every space, find the nearest other space (by center-to-center Chebyshev distance) and carve a corridor. `Neighbor.connect` walks from `StartPos` toward `EndPos` with an 81% probability of taking the next step along the Bresenham line (`types.Pos.Path`) and 19% of wandering to a random adjacent tile. This produces slightly organic corridors rather than straight lines.

**Second pass** — a reachability check walks the connection graph (treating each space's nearest connection as a directed edge) to find spaces that do not have a path back to space 0. Disconnected clusters are bridged by finding the nearest already-connected space among all neighbors and carving an additional corridor.

---

## Debug Tool (`cmd/printworld`)

`cmd/printworld/main.go` renders a generated world to the terminal using lipgloss true-color output:

- Wall tiles use `tui.GetWallBorderCharacter` for box-drawing characters (same renderer as the in-game TUI).
- Floor tiles show their `WallDistance` value as a digit.
- Each space is colored with a distinct ANSI color so disconnected regions are visually obvious.
- The seed is printed at the bottom, enabling reproduction of any specific map.

Parameters (hardcoded in `main`): 60×60, 40% fill ratio, 6 smoothing iterations.

---

## What Is Missing

- **Algorithm variety** — only cellular automata is implemented; BSP rooms, drunkard's walk, and prefab-splice algorithms are planned.
- **Seeding from spec** — the RNG seed is set by the caller; there is no deterministic seed embedded in `WorldGenerationSpec`.
- **Actor placement** — `GeneratedWorld` does not yet place actors or items; that is left to the caller.
- **Area metadata** — spaces are detected but not annotated (room type, biome, threat level).
- **Integration with game startup** — generation is standalone; the game server still calls `NewSimpleWorld()` for the hardcoded room.

---

## Next Steps

- Wire `WorldGenerator` into game startup so the server generates a fresh dungeon rather than using `NewSimpleWorld`.
- Expose seed in `WorldGenerationSpec` so maps are fully reproducible from save data.
- Add actor and item placement driven by space centers and `WallDistance` values (place enemies near centers, loot near walls).
