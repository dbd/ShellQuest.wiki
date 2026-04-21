# Weapon TargetSpec — Let weapons own their targeting spec

## Context

`model.go` manually constructs a `targeting.TargetSpec` when the player presses A, using
`caf.Weapon.RangeNormal.Tiles()` / `RangeLong.Tiles()`. This is wrong for two reasons:

1. Melee range (`Reach`) is a separate field not returned by `wpn.Range()`, so melee weapons
   silently get range 0, letting only self (dist=0) pass `CanTarget`.
2. Nothing stops callers from constructing specs incorrectly — the weapon itself should own
   the spec so nothing ever has to derive it.

The fix: introduce `targeting.SpecProvider`, implement it on `WeaponItem`, carry the result
in `WeaponSnapshot`, and have `model.go` use it directly.

---

## Step 1 — `internal/domain/targeting/targeting.go`: add SpecProvider

```go
type SpecProvider interface {
    TargetSpec() TargetSpec
}
```

No other changes to this file.

---

## Step 2 — Fix weapon reach values

`Reach: 1` (1 ft → 0 tiles) in both weapon templates is wrong. Standard melee reach is 5 ft.

- `internal/domain/items/weapon/unarmed_strike.go`: `Reach: 1` → `Reach: 5`
- `internal/domain/items/weapon/dagger.go`: `Reach: 1` → `Reach: 5`

---

## Step 3 — `internal/domain/items/interfaces.go`: add TargetSpec to Weapon

Add `TargetSpec() targeting.TargetSpec` to the `Weapon` interface. Requires importing
`targeting` (no cycle: `items → targeting → types, world`).

---

## Step 4 — `internal/domain/items/weapon.go`: implement TargetSpec()

```go
func (i *WeaponItem) TargetSpec() targeting.TargetSpec {
    w := i.spec.Weapon
    spec := targeting.TargetSpec{
        Mode:        targeting.TargetActor,
        Filter:      targeting.FilterEnemies,
        RequiresLOS: true,
    }
    if w.Tags.Has(types.AttackMelee) {
        r := types.FeetToTiles(w.Reach)
        if r > spec.RangeNormal {
            spec.RangeNormal = r
        }
    }
    if w.Tags.Has(types.AttackRanged) || w.Tags.Has(types.AttackThrown) {
        if n := types.FeetToTiles(w.RangeNormal); n > spec.RangeNormal {
            spec.RangeNormal = n
        }
        if l := types.FeetToTiles(w.RangeLong); l > spec.RangeLong {
            spec.RangeLong = l
        }
    }
    return spec
}
```

Tags.Has is already nil-safe (returns false on nil map). No guard needed.

---

## Step 5 — `internal/game/snapshot.go`: add TargetSpec to WeaponSnapshot

Keep `RangeNormal`/`RangeLong` (other code may still use them). Add:

```go
type WeaponSnapshot struct {
    ...
    TargetSpec targeting.TargetSpec  // World is zero; client injects before use
}
```

In `Game.Snapshot()`, after building `ws`:

```go
ws.TargetSpec = wpn.TargetSpec()
```

---

## Step 6 — `internal/client/client.go`: inject World in ValidTargets

`ValidTargets` already takes a `TargetSpec`. Add world injection at the top:

```go
func (c *Client) ValidTargets(spec targeting.TargetSpec) []TargetItem {
    spec.World = *c.frame.Map.World
    ...
}
```

---

## Step 7 — `internal/ui/tui/model.go`: use weapon's TargetSpec

Replace the two manual `targeting.TargetSpec{...}` constructions (in `Update` and `View`)
with:

```go
spec := m.cl.CurrentActorFrame().Weapon.TargetSpec
```

No other changes to model.go.

---

## Critical files

| Step | File |
|------|------|
| 1 | `internal/domain/targeting/targeting.go` |
| 2 | `internal/domain/items/weapon/unarmed_strike.go`, `dagger.go` |
| 3 | `internal/domain/items/interfaces.go` |
| 4 | `internal/domain/items/weapon.go` |
| 5 | `internal/game/snapshot.go` |
| 6 | `internal/client/client.go` |
| 7 | `internal/ui/tui/model.go` |

## Verification

1. `make test` passes
2. `make build` compiles
3. Manual: stand next to goblin, press A → goblin appears in list; stand far away → empty list
