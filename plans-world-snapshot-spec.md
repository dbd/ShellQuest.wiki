# Plan: WorldSnapshot → WorldGenerationSpec

## Context

The world is now procedurally generated via `WorldGenerationSpec` + an RNG seed. The
client can regenerate an identical world from those two inputs alone, so the snapshot
no longer needs to carry tile data (Opaque/Blocked maps). Shrinking the snapshot also
lets the client render real walls (box-drawing characters) by regenerating the
`*world.World` locally instead of treating every non-actor tile as `'·'`.

The same principle extends to save files: `WorldDTO` (raw Opaque/Blocked arrays) is
replaced by a spec + seed, and actor positions are preserved separately.

---

## Changes

### ✅ 1. `WorldGenerationSpec` and `WorldAlgorithm` moved to `internal/domain/types`
**File:** `internal/domain/types/worldspec.go`

Moved out of `procedural/world` so `State`, `Game`, and `snapshot` can reference the
spec without importing the procedural package. `Seed uint64` added to the spec.
`procedural/world` now uses `types.WorldGenerationSpec` and `types.WorldCellularAutomata`.

---

### ✅ 2. `WorldSnapshot` — replace `Width`/`Height` with `Spec`
**File:** `internal/game/snapshot.go`

```go
type WorldSnapshot struct {
    Spec     types.WorldGenerationSpec
    ActorPos map[types.ActorID]types.Pos
}
```

`Snapshot()` reads `g.state.WorldSpec`. No `pcg_world` import in `game` package.

---

### ✅ 3. `WorldSpec` lives on `State`, threaded through `StateConfig`
**Files:** `internal/domain/state/state.go`, `internal/domain/state/state_factory.go`

`State.WorldSpec types.WorldGenerationSpec` — the spec lives alongside the world it
describes. `StateConfig` accepts both `World *world.World` (nil → `NewSimpleWorld()`)
and `WorldSpec`. `Game` has no spec field; `Snapshot()` reads `g.state.WorldSpec`.

---

### ✅ 4. `Space` moved to `internal/domain/world`
**Files:** `internal/domain/world/world.go`, `internal/domain/world/space.go`

`Space` (with `FloodFill` and `ComputeWallDistances` methods) lives in `domain/world`
since the world owns spaces. `World.Spaces []Space` field added. `pcg_world` keeps
only `Neighbor` (internal to the connection algorithm) and writes spaces to `w.Spaces`
after generation.

---

### ✅ 5. Wire world generation in `cmd/spsq/main.go`
**File:** `cmd/spsq/main.go`

New game path generates a 60×60 procedural world using the game's RNG (seed
consistent throughout), passes world and spec into `StateConfig`, and places actors
at `w.Spaces[0].Centers[0]` and `w.Spaces[len-1].Centers[0]`.

---

### ✅ 6. `savedata.go` — replace `WorldDTO` with `WorldSpecDTO`
**File:** `internal/savedata/savedata.go`

- Remove `WorldDTO` (Opaque/Blocked arrays).
- Add `WorldSpecDTO` with spec fields + actor positions:

```go
type WorldSpecDTO struct {
    Width      int             `json:"width"`
    Height     int             `json:"height"`
    FillRatio  float64         `json:"fill_ratio"`
    Iterations int             `json:"iterations"`
    Algo       string          `json:"algo"`
    Seed       uint64          `json:"seed"`
    ActorPos   []ActorPosEntry `json:"actor_pos"`
    Occupant   []OccupantEntry `json:"occupant"`
}
```

- Change `SaveFile.World` to `WorldSpecDTO`.
- Bump `CurrentVersion` to `2`.

---

### ✅ 7. `internal/adapters/save/save.go` — SaveState and Reconstruct
**File:** `internal/adapters/save/save.go`

**`SaveState`** — add `worldSpec types.WorldGenerationSpec` parameter.
Replace `WorldToDTO(w)` with `worldToSpecDTO(w, worldSpec)` — writes spec fields plus
`w.ActorPos` and `w.Occupant` (tile data discarded).

**`Reconstruct`** — return `types.WorldGenerationSpec` as second return value.
Regenerate world from spec+seed, apply saved actor positions, pass into `StateConfig`:

```go
spec := types.WorldGenerationSpec{...from sf.World...}
gen := pcg_world.WorldGenerator{Spec: spec, Rng: rand.NewSeeded(spec.Seed)}
gw, _ := gen.Generate()
// apply saved ActorPos / Occupant onto gw.World
s, err := fac.NewState(state.StateConfig{World: gw.World, WorldSpec: spec})
return s, spec, sf.Game, nil
```

Update `server.go` call site: pass `s.game.state.WorldSpec` to `save.SaveState`.
Update `cmd/spsq/main.go` load path: `Reconstruct` now returns the spec; wire into
`StateConfig`.

---

### ✅ 8. Client — cache generated world, add `World` to `MapFrame`
**File:** `internal/client/client.go`

- Add to `Client` struct:
  ```go
  cachedWorldSpec *types.WorldGenerationSpec
  cachedWorld     *domain_world.World
  ```
- In `applySnapshot`, compare incoming spec to cached. If different, regenerate:
  ```go
  gen := pcg_world.WorldGenerator{Spec: spec, Rng: rand.NewSeeded(spec.Seed)}
  gw, _ := gen.Generate()
  c.cachedWorld = gw.World
  ```
- Add `World *domain_world.World` to `MapFrame`.
- Keep building `Glyphs` for actor positions (unchanged logic).

---

### ✅ 9. TUI map rendering — render walls from `MapFrame.World`
**File:** `internal/ui/tui/mapview.go`

Update `renderMap`: for each tile position, if `World.IsOpaque(pos)` →
`GetWallBorderCharacter(World, x, y)`; otherwise → `Glyphs[y][x]`.
Iterate using `MapFrame.Width` / `MapFrame.Height`.

---

## Key files

| File | Status | Change |
|---|---|---|
| `internal/domain/types/worldspec.go` | ✅ done | `WorldGenerationSpec` + `WorldAlgorithm` + `Seed` |
| `internal/domain/world/world.go` | ✅ done | `Space` type + `World.Spaces []Space` |
| `internal/domain/world/space.go` | ✅ done | `FloodFill` + `ComputeWallDistances` methods |
| `internal/game/snapshot.go` | ✅ done | `WorldSnapshot` uses `types.WorldGenerationSpec` |
| `internal/domain/state/state.go` | ✅ done | `State.WorldSpec` |
| `internal/domain/state/state_factory.go` | ✅ done | `StateConfig.World` + `StateConfig.WorldSpec` |
| `cmd/spsq/main.go` | ✅ done | Generate world at startup, space-based placement |
| `internal/savedata/savedata.go` | ✅ done | `WorldSpecDTO`, bump version |
| `internal/adapters/save/save.go` | ✅ done | `SaveState` + `Reconstruct` |
| `internal/game/server.go` | ✅ done | Pass `state.WorldSpec` to `SaveState` |
| `internal/client/client.go` | ✅ done | Cache world, add `World` to `MapFrame` |
| `internal/ui/tui/mapview.go` | ✅ done | Render walls via `World.IsOpaque` |

---

## Verification

1. `make build` — confirms no import cycles or type errors.
2. Run `cmd/spsq` — world is 60×60 procedural cave, actors placed in different spaces.
3. Save with `S`, restart with `-load saves/save.json` — world regenerates identically,
   actor positions restore correctly.
4. Run `cmd/printworld` — unchanged.
5. `make test` — all tests pass.
6. After step 9: walls render as box-drawing characters, actors movable to any floor tile.
