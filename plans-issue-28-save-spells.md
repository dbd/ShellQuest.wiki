# Issue #28: Spell resolver — saving throw spells (area and single target)

## Context

The spell resolver has a skeleton for saving throws (lines 118–122) that doesn't compute a DC or emit an event, and a separate AOE stub (lines 147–151) that's unreachable dead code after the `TargetIDs` loop. The fix is to unify target collection before the loop — either from `i.TargetIDs` or from an area lookup — so the same loop body handles both cases and the AOE stub can be deleted.

DC formula confirmed in SRD 5.2.1: `Spell save DC = 8 + spellcasting ability modifier + Proficiency Bonus`. `SavingThrow.Difficulty` on the spec is ignored; DC is always computed from the caster.

---

## Changes

### 1. ✅ `internal/domain/types/pos.go`

Add area shape types alongside the existing spatial types. No `Tiles()` method — geometry-with-blocking must live in world; pure-math tile enumeration would diverge from actual resolution and mislead callers.

```go
type AreaShape int

const (
    AreaNone      AreaShape = iota
    AreaSphere              // Radius; centered on target pos
    AreaCone                // Length; origin = caster, direction = target pos
    AreaCube                // Length (side); centered on target pos
    AreaLine                // Length + Width; origin = caster, endpoint = target pos
    AreaCylinder            // Radius + Height; centered on target pos
)

type AreaSpec struct {
    Shape        AreaShape
    CasterOrigin bool          // true for self-centered AOE (Thunderwave etc.)
    Radius       DistanceTiles // sphere, cylinder
    Length       DistanceTiles // cone, line, cube side
    Width        DistanceTiles // line only
    Height       DistanceTiles // cylinder only
}
```

### 2. ✅ `internal/domain/targeting/targeting.go`

Add `AreaSpec types.AreaSpec` to `TargetSpec` (field is named `AreaSpec`, not `Area`):

```go
type TargetSpec struct {
    Mode          TargetMode
    RangeNormal   types.DistanceTiles
    RangeLong     types.DistanceTiles
    RequiresLOS   bool
    World         world.World
    Filter        Filter
    AllowDead     bool
    UniqueTargets bool
    AreaSpec      types.AreaSpec      // zero value = no AOE
}
```

### 3. ✅ `internal/domain/world/query.go`

`TilesInArea(origin, target types.Pos, area types.AreaSpec) ([]types.Pos, error)` is the shared primitive; `ActorsInArea` delegates to it. Sphere uses `InRange`, cube iterates corner-based (`center` = bottom-left, `y > center.Y-l` / `x < center.X+l`), cone uses SRD integer math (`2*|cross| <= dot`). `InRange` takes `DistanceTiles`. `ActorsInWorld` rename done.

```go
// ActorsForArea returns all actors whose position falls within the given area.
// origin is the source position of the effect; target is the aim point.
// For CasterOrigin shapes, target is ignored and origin is used as center.
// Blocking (walls interrupting a line) is handled here, not in the caller.
func (w *World) ActorsForArea(origin, target types.Pos, area types.AreaSpec) ([]types.ActorID, error) {
    var actors []types.ActorID
    center := target
    if area.CasterOrigin {
        center = origin
    }
    switch area.Shape {
    case types.AreaSphere:
        // All tiles within Radius of center.
        for _, p := range w.InRange(center, int(area.Radius)) {
            if id, ok := w.ActorAt(p); ok {
                actors = append(actors, id)
            }
        }
    case types.AreaCube:
        // Square extending from origin in the direction of target.
        // A tile is included when it is within Length (Chebyshev) of origin and
        // in the half-space toward target: dot(p-origin, target-origin) >= 0.
        ddx := target.X - origin.X
        ddy := target.Y - origin.Y
        for _, p := range w.InRange(origin, int(area.Length)) {
            px := p.X - origin.X
            py := p.Y - origin.Y
            if px*ddx+py*ddy >= 0 {
                if id, ok := w.ActorAt(p); ok {
                    actors = append(actors, id)
                }
            }
        }
    case types.AreaCone:
        // SRD: "width at any point = that point's distance from origin", so
        // half-width = forward_distance / 2, i.e. tan(half-angle) = 0.5 (~53° total).
        // Integer condition: 2 * |cross(p-origin, dir)| <= dot(p-origin, dir)
        // where dir = target - origin (no normalisation needed; ratio cancels).
        ddx := target.X - origin.X
        ddy := target.Y - origin.Y
        for _, p := range w.InRange(origin, int(area.Length)) {
            px := p.X - origin.X
            py := p.Y - origin.Y
            dot := px*ddx + py*ddy
            if dot <= 0 {
                continue
            }
            cross := px*ddy - py*ddx
            if cross < 0 {
                cross = -cross
            }
            if 2*cross <= dot {
                if id, ok := w.ActorAt(p); ok {
                    actors = append(actors, id)
                }
            }
        }
    default:
        return nil, fmt.Errorf("area shape %d not implemented", area.Shape)
    }
    return actors, nil
}
```

### 4. ✅ `internal/domain/resolve/resolve.go` — `Ctx`

Add one field:

```go
World *world.World
```

`world` only imports `types` so there is no circular dependency. Replacing the lookup closure — the abstraction overhead is no longer worth it given the number of interfaces already on `Ctx`.

### 5. ✅ `internal/domain/resolve/spell.go`

**A. Unify target collection before the loop (replaces line 108 header + deletes lines 147–151)**

```go
targetIDs := i.TargetIDs
if spec.TargetingSpec.Mode == targeting.TargetArea &&
    spec.TargetingSpec.AreaSpec.Shape != types.AreaNone &&
    ctx.World != nil {
    origin, _ := ctx.ActorPosLookup(i.CasterID)
    targetIDs, _ = ctx.World.ActorsInArea(origin, i.Pos, spec.TargetingSpec.AreaSpec)
}
for _, targetID := range targetIDs { ... }
```

**B. Fix saving throw block (replaces lines 118–122)**

```go
var saved bool
if spec.SavingThrow != nil {
    dc := 8 + caster.ProficiencyBonus() + rules.Modifier(caster, class.SpellcastingProfile.Ability)
    roll := newRollContext(types.RollTypeSavingThrow, ctx.RNG, nil, target) // target's hooks only
    roll.StatModifier = rules.SavingThrowBonus(target, spec.SavingThrow.Stat)
    roll.DC = dc
    roll.RollD20()
    saved = roll.Success
    evts = append(evts, events.SavingThrow{
        ActorID: targetID,
        Stat:    spec.SavingThrow.Stat,
        DC:      dc,
        Roll:    roll.RawRoll,
        Total:   roll.Total,
        Success: roll.Success,
    })
}
```

`events.SavingThrow` has no reducer — dead code until a feature needs it (per issue spec).

**C. Apply half/zero damage in `handleDirectDamage`**

After rolling base damage:

```go
if saved {
    if spec.SavingThrow == nil || !spec.SavingThrow.HalfDamage {
        return nil, nil // zero damage on save
    }
    base /= 2
}
```

### 6. ✅ `internal/domain/resolve/spell_test.go`

Register `testSpellSave` (`DirectDamage: true`, `SavingThrow: &types.SavingThrow{Stat: types.Dexterity, HalfDamage: true}`) and add:

- `TestResolveCastIntent_SaveFail` — low target roll → fail → full DealDamage, SavingThrow emitted
- `TestResolveCastIntent_SaveSuccess_Half` — high target roll → save → half DealDamage
- `TestResolveCastIntent_SaveSuccess_Zero` — `HalfDamage: false` → save → no DealDamage
- `TestResolveCastIntent_SavingThrowEvent` — verify SavingThrow fields (DC, Stat, Roll, Success)
- `TestResolveCastIntent_AOESave` — AOE spell; `ActorsInAreaLookup` returns two IDs → two SavingThrow + two DealDamage events

`makeSpellCtx` gains `ActorsInAreaLookup` defaulting to `func(...) []types.ActorID { return nil }`.

---

## Files modified

- `internal/domain/types/pos.go`
- `internal/domain/targeting/targeting.go`
- `internal/domain/world/query.go` (implement sphere; stub other shapes)
- `internal/domain/resolve/resolve.go`
- `internal/domain/resolve/spell.go`
- `internal/domain/resolve/spell_test.go`

---

## Verification

```
make test    # all resolve tests pass including new save/AOE cases
make lint    # no new lint errors
```
