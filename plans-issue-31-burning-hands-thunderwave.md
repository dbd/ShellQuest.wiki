# Issue 31 — Burning Hands & Thunderwave

## Context

Two level-1 AOE spells. Thunderwave is the focus; Burning Hands is a pure spec addition (the cone pipeline already works via `IntentCast.Pos` → `TilesInArea(AreaCone)`).

Thunderwave requires:
1. Fix `TilesInArea(AreaCube)` — currently uses center as the bottom-left corner; with `CasterOrigin=true` it must be the geometric center (3×3 for 15 ft).
2. `events.Pushed` — semantically distinct from `events.Move` so future OA reactions can skip forced movement (SRD: teleport-style moves don't provoke OA).
3. `SpellMove` struct on `SpellSpec` — generic push/pull/teleport descriptor, scales to Arms of Hadar, Dimension Door, etc. No condition field; save-gating uses `SavingThrow.HalfMove` (same pattern as `HalfDamage`).
4. `TargetSpec.ExcludeCaster bool` — opt-in; not all AOE spells exclude the caster (e.g. Mass Heal, Mass Cure Wounds target the caster).

---

## Steps

### Step 1: `internal/domain/types/pos.go`

Add `MoveDirection` alongside `AreaShape`:

```go
type MoveDirection int

const (
    MoveAway     MoveDirection = iota // push away from caster
    MoveToward                        // pull toward caster
    MoveExplicit                      // use IntentCast.Pos as destination
)
```

### Step 2: `internal/domain/types/stats.go`

Add `HalfMove bool` to `SavingThrow` alongside `HalfDamage`:

```go
type SavingThrow struct {
    Stat       Stat
    Difficulty int
    HalfDamage bool
    HalfMove   bool // on save success: half push distance; false = no push on success
}
```

### Step 3: `internal/domain/specs/spell/spec.go`

Add `SpellMove` struct and `Move *SpellMove` to `SpellSpec`. No `OnSaveFail` field — the save result drives movement through `SavingThrow.HalfMove`, same as `HalfDamage`.

```go
type SpellMove struct {
    Direction types.MoveDirection
    Distance  types.DistanceTiles // ignored when Direction=MoveExplicit
    Teleport  bool                // true = ignore impassable tiles (SRD teleport, avoids OA)
}
```

Add to `SpellSpec`:
```go
Move *SpellMove
```

### Step 4: `internal/domain/targeting/targeting.go`

Add `ExcludeCaster bool` to `TargetSpec` alongside `Filter`, `UniqueTargets`, `AllowDead`:

```go
ExcludeCaster bool
```

### Step 5: `internal/domain/events/move.go`

Add `events.Pushed` with same fields as `events.Move`:

```go
const TypePushed = "TypePushed"

type Pushed struct {
    TargetActorID types.ActorID
    TargetPos     types.Pos
    FromPos       types.Pos
}

func (Pushed) EventKind() string { return TypePushed }
```

### Step 6: `internal/domain/state/reduce_move.go`

Add `reducePushed`. Identical to `reduceMove` — repositions actor via `PlaceActor`. No `TurnBudgetSpent` emitted; forced movement does not consume the target's movement budget.

```go
func reducePushed(s *State, ev events.Pushed) []events.Event {
    err := s.World.PlaceActor(ev.TargetActorID, ev.TargetPos)
    if err != nil {
        s.Sink.Emit(&trace.EventRaw{Lvl: trace.Debug, Name: "push failed"})
    }
    return nil
}
```

### Step 7: `internal/domain/state/reduce.go`

Add dispatch case for `events.Pushed`:

```go
case events.Pushed:
    return reducePushed(s, ev)
```

### Step 8: `internal/domain/world/query.go`

Fix `TilesInArea` for `AreaCube` when `CasterOrigin=true`. Currently `center` is treated as the bottom-left corner in all cases. When `CasterOrigin` is set, center the cube geometrically on `origin`:

```go
case types.AreaCube:
    l := int(area.Length)
    if area.CasterOrigin {
        half := l / 2
        for y := center.Y - half; y <= center.Y+half; y++ {
            for x := center.X - half; x <= center.X+half; x++ {
                tiles = append(tiles, types.Pos{X: x, Y: y})
            }
        }
    } else {
        // existing corner-based logic — unchanged
        for y := center.Y; y > center.Y-l; y-- {
            for x := center.X; x < center.X+l; x++ {
                tiles = append(tiles, types.Pos{X: x, Y: y})
            }
        }
    }
```

For a 15-ft cube (Length=3): `half=1` → 3×3 grid centered on caster.

### Step 9: `internal/domain/world/query_test.go` (new file)

```
TestTilesInArea_CubeOriginCentered
```
Caster at (5,5), `AreaCube{CasterOrigin: true, Length: 3}`. Assert (5,5), (4,4), (6,6) included; (7,7) excluded. Tile count == 9.

### Step 10: `internal/domain/resolve/spell.go`

Two additions inside `ResolveCastIntent`:

**A. After `ActorsInArea`, filter out caster when `ExcludeCaster` is set:**

```go
if spec.TargetingSpec.ExcludeCaster {
    targets = slices.DeleteFunc(targets, func(id types.ActorID) bool {
        return id == i.CasterID
    })
}
```

**B. After the `DirectDamage` block, handle `spec.Move`:**

```go
if spec.Move != nil {
    dist := spec.Move.Distance
    if spec.SavingThrow != nil && saved {
        if !spec.SavingThrow.HalfMove {
            dist = 0
        } else {
            dist /= 2
        }
    }
    evts = append(evts, computeMove(cPos, tPos, spec.Move, i.Pos, dist, targetID))
}
```

**`computeMove` private helper:**

```go
func computeMove(cPos, tPos types.Pos, m *spell.SpellMove,
    explicitPos types.Pos, dist types.DistanceTiles,
    targetID types.ActorID) events.Pushed
```

- `MoveExplicit`: destination = `explicitPos`.
- `MoveAway`: `dx = sign(tPos.X-cPos.X)`, `dy = sign(tPos.Y-cPos.Y)`.
- `MoveToward`: direction flipped.
- Walk `dist` steps; if `!m.Teleport`, stop at first tile where `!world.IsPassable`.
- Always return `events.Pushed` — even when `dist==0` or immediately blocked (`TargetPos==FromPos`). Downstream reactions may key off the event.
- Edge case `dx==0 && dy==0`: return `events.Pushed{TargetPos: tPos, FromPos: tPos}`.

`sign(n)` helper: -1, 0, or 1.

Note: `computeMove` needs the world to check passability — pass `ctx.World` as a parameter.

### Step 11: `internal/domain/resolve/spell_test.go`

Add Thunderwave-style tests. Register a test spec in `init()` using `SpellMove`, `ExcludeCaster`, and the cube `AreaSpec`:

```
TestResolveCastIntent_PushOnFail        — fail save → events.Pushed with TargetPos 2 tiles away
TestResolveCastIntent_NoPushOnSave      — save + HalfMove=false → events.Pushed with TargetPos==FromPos
TestResolveCastIntent_PushHalfOnSave    — save + HalfMove=true → events.Pushed with TargetPos 1 tile away
TestResolveCastIntent_PushBlockedByWall — wall 1 tile away → events.Pushed with TargetPos==FromPos
TestResolveCastIntent_ExcludesCaster    — caster in AOE area → no events.Targeted for caster
```

### Step 12: `internal/domain/specs/spell/levelOne/thunderwave.go` (new file)

```go
func Thunderwave() spell.SpellSpec {
    return spell.SpellSpec{
        Level:        1,
        Key:          types.SpellThunderwave,
        Name:         "Thunderwave",
        DamageDice:   dice.Dice{dice.D8, dice.D8},
        DamageType:   types.DamageThunder,
        Duration:     types.DurationInstaneous,
        CastTime:     types.DurationInstaneous,
        School:       types.SpellSchoolEvocation,
        DirectDamage: true,
        SavingThrow:  &types.SavingThrow{Stat: types.Constitution, HalfDamage: true, HalfMove: false},
        Move: &spell.SpellMove{
            Direction: types.MoveAway,
            Distance:  types.DistanceFeet(10).Tiles(), // 2
            Teleport:  false,
        },
        Scaling: types.Scaling{
            BySpellLevel: true,
            DicePerSpellLevel: [10]dice.Dice{
                2: {dice.D8}, 3: {dice.D8}, 4: {dice.D8}, 5: {dice.D8},
                6: {dice.D8}, 7: {dice.D8}, 8: {dice.D8}, 9: {dice.D8},
            },
        },
        TargetingSpec: targeting.TargetSpec{
            Mode:          targeting.TargetArea,
            ExcludeCaster: true,
            LOEExempt:     true,
            AreaSpec: types.AreaSpec{
                Shape:        types.AreaCube,
                CasterOrigin: true,
                Length:       types.DistanceFeet(15).Tiles(), // 3
            },
        },
    }
}
```

### Step 13: `internal/domain/specs/spell/levelOne/thunderwave_test.go` (new file)

Validate key spec fields: `Level==1`, `DamageType==DamageThunder`, `SavingThrow.Stat==Constitution`, `SavingThrow.HalfDamage==true`, `SavingThrow.HalfMove==false`, `Move.Direction==MoveAway`, `Move.Distance==2`, `Move.Teleport==false`, `AreaSpec.Shape==AreaCube`, `AreaSpec.CasterOrigin==true`, `ExcludeCaster==true`.

### Step 14: `internal/domain/specs/spell/levelOne/burninghands.go` (new file)

No pipeline changes needed. `IntentCast.Pos` is already the cone direction target in `ResolveCastIntent` (`ActorsInArea(cPos, i.Pos, spec.TargetingSpec.AreaSpec)`).

```go
func BurningHands() spell.SpellSpec {
    return spell.SpellSpec{
        Level:        1,
        Key:          types.SpellBurningHands,
        Name:         "Burning Hands",
        DamageDice:   dice.Dice{dice.D6, dice.D6, dice.D6},
        DamageType:   types.DamageFire,
        Duration:     types.DurationInstaneous,
        CastTime:     types.DurationInstaneous,
        School:       types.SpellSchoolEvocation,
        DirectDamage: true,
        SavingThrow:  &types.SavingThrow{Stat: types.Dexterity, HalfDamage: true},
        Scaling: types.Scaling{
            BySpellLevel: true,
            DicePerSpellLevel: [10]dice.Dice{
                2: {dice.D6}, 3: {dice.D6}, 4: {dice.D6}, 5: {dice.D6},
                6: {dice.D6}, 7: {dice.D6}, 8: {dice.D6}, 9: {dice.D6},
            },
        },
        TargetingSpec: targeting.TargetSpec{
            Mode:      targeting.TargetArea,
            LOEExempt: true,
            AreaSpec: types.AreaSpec{
                Shape:  types.AreaCone,
                Length: types.DistanceFeet(15).Tiles(), // 3
            },
        },
    }
}
```

### Step 15: `internal/domain/specs/spell/levelOne/burninghands_test.go` (new file)

Validate key spec fields: `Level==1`, `DamageType==DamageFire`, `SavingThrow.Stat==Dexterity`, `SavingThrow.HalfDamage==true`, `AreaSpec.Shape==AreaCone`, `AreaSpec.Length==3`.

### Step 16: `internal/domain/registry/spell_registry.go`

Add to `RegisterAll`:
```go
r.MustRegister(levelone.Thunderwave())
r.MustRegister(levelone.BurningHands())
```

---

## Verification

```
make test   # all existing + new tests pass
make lint   # no new lint errors
```
