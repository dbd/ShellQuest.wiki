# Procedural Generation

Packages: `internal/domain/procedural/area`, `internal/domain/procedural/gridgen`

## Purpose

Generates playable dungeon maps at runtime using configurable algorithms. `gridgen` produces and transforms `types.Grid` values; `procedural/area` turns a grid into a `*area.Area` (the same authoritative area type used at runtime) plus spatial metadata: detected open spaces, wall-distance maps, and center points. `GeneratedArea` wraps those results and carries the corridor-carving logic that connects isolated spaces.

Procedural code uses integer math only, so the same seed gives the same map on every platform.

---

## Entry Point (`procedural/area/area.go`)

`types.AreaGenerationSpec` (in `types/pcg.go`) holds the parameters: `Width`, `Height`, `FillRatio` (per mille of tiles seeded as walls before smoothing; `400` is 40%), `Iterations` (CA smoothing passes), `Algo` (currently only `AreaCellularAutomata`), `Seed`, and `PostProcessors`.

`Generator.Generate()` builds a `Grid[bool]` with the selected algorithm, copies it onto a new `Area` (`gridToArea`: solid cells become walls, the rest floor), identifies disconnected floor spaces, merges their wall-distance maps, then calls `ConnectSpaces` to ensure all spaces are reachable and runs the spec's post processors. It returns a `GeneratedArea`.

`GeneratedArea` carries:
- `Area` — the fully constructed `*area.Area`
- `Spaces` — slice of identified `Space` values
- `WallDistance` — merged `map[types.Pos]int` across all spaces (used by `printarea` to render depth)
- `Rng` — the RNG instance used, so the caller can re-seed or inspect the seed
- `PostProcessors` — the spec's post processors

---

## Cellular Automata (`procedural/gridgen/cellularAutomata.go`)

`CellularAutomata(g, fillRatio, iterations, rng)` fills the grid in place and returns it, so grid steps can be chained. `true` is solid. It runs in three phases:

1. **Border** — solid cells are stamped on all four edges.
2. **Random fill** — `Width × Height × fillRatio / 1000` cells that are not already solid are set solid.
3. **Smoothing** — for each iteration, every cell is re-evaluated against its 8 neighbors; a neighbor off the grid counts as solid:
   - 5 or more solid neighbors → becomes (or stays) solid
   - 6 or more open neighbors → becomes open
   - The border is re-stamped after each pass to prevent edge erosion.

The result is cave-like organic rooms with occasional isolated pockets.

---

## Space Detection and Wall Distances (`procedural/area/spaces.go`)

### `identifySpaces`

A flood-fill pass (`area.Space.FloodFill`, 8-directional BFS) labels every contiguous passable region as a distinct `Space`. Each space gets an integer ID assigned in scan order.

### Wall distances

`area.Space.ComputeWallDistances` runs a multi-pass distance transform: tiles adjacent to any impassable tile are assigned distance 1; each subsequent pass propagates `min(neighbor_distance) + 1` outward. The result is `WallDistances map[types.Pos]int`. Tiles with the maximum distance are collected as `Centers` — the deepest points of the space, used as corridor endpoints.

### `Neighbor` and `ConnectSpaces`

`ConnectSpaces` runs a two-pass connectivity algorithm:

**First pass** — for every space, find the nearest other space (by center-to-center Chebyshev distance) and carve a corridor. `Neighbor.connect` walks from `StartPos` toward `EndPos` with an 81% probability of taking the next step along the Bresenham line (`types.Pos.Path`) and 19% of wandering to a random adjacent tile. This produces slightly organic corridors rather than straight lines.

**Second pass** — a reachability check walks the connection graph (treating each space's nearest connection as a directed edge) to find spaces that do not have a path back to space 0. Disconnected clusters are bridged by finding the nearest already-connected space among all neighbors and carving an additional corridor.

---

## Post Processors (`procedural/area/postProcessors.go`)

Run after `ConnectSpaces`, in the order the spec lists them. `ThreeSideDelete` turns a wall into floor when it is open on three cardinal sides.

---

## Debug Tool (`cmd/printarea`)

`cmd/printarea/main.go` renders a generated area to the terminal using lipgloss true-color output:

- Wall tiles use `tui.GetWallBorderCharacter` for box-drawing characters (same renderer as the in-game TUI).
- Floor tiles show their `WallDistance` value as a digit.
- Each space is colored with a distinct ANSI color so disconnected regions are visually obvious.
- The seed is printed at the bottom, enabling reproduction of any specific map.

Parameters (hardcoded in `main`): 60×60, fill ratio 400 per mille, 6 smoothing iterations.

---

## What Is Missing

- **Algorithm variety** — only cellular automata is implemented; BSP rooms, drunkard's walk, and prefab-splice algorithms are planned.
- **Seeding from spec** — `AreaGenerationSpec` carries `Seed`, but `Generate` draws from the caller's `Rng`; callers (save, client, cmds) seed it with `rand.NewSeeded(spec.Seed)` themselves.
- **Actor placement** — `GeneratedArea` does not yet place actors or items; that is left to the caller.
- **Area metadata** — spaces are detected but not annotated (room type, biome, threat level).

---

## Next Steps

- Seed the generator from `Spec.Seed` itself rather than relying on each caller to pass a matching `Rng`.
- Add actor and item placement driven by space centers and `WallDistance` values (place enemies near centers, loot near walls).
