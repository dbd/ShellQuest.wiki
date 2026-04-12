# Plan: A* Pathfinding (Issue #22)

## Context
The AI has no pathfinding capability. This adds `Path` to the `world` package so any caller
can find the shortest route between two tiles, respecting walls and actor positions.

Design decisions:
- Occupants block traversal (not just `Blocked` tiles)
- `Path` returns the full path excluding start, including destination (`[]types.Pos`)
- `nil` if unreachable or `from == to`

---

## Step 1 — `internal/domain/world/path.go` + `path_test.go`

**New file: `world/path.go`**

```go
func (w *World) Path(from, to types.Pos) []types.Pos
```

Algorithm:
- A* with Chebyshev heuristic (`max(|dx|, |dy|)` — consistent with `world.Distance`)
- Each step costs 1 (cardinal and diagonal equal under Chebyshev)
- A tile is traversable if: `w.InBounds(p) && w.IsPassable(p) && w.Occupant[p] == 0`
- Neighbors via `p.Adjacent8()` (deterministic fixed order from `types/pos.go`)
- Tie-breaking on equal f-cost: `(Y, X)` ascending for full determinism
- Use `container/heap` from stdlib for the priority queue

**New file: `world/path_test.go`**

Tests:
- Straight path, no obstacles
- Path around a wall
- Unreachable destination (fully enclosed)
- `from == to` returns nil
- Destination adjacent to start returns single-element slice

---

## Critical files

| File | Change |
|------|--------|
| `internal/domain/world/path.go` | New — A* implementation |
| `internal/domain/world/path_test.go` | New — path tests |

---

## Verification

```
make test    # world package tests pass, all tests green
make build   # no compile errors
```
