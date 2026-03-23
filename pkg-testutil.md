# Testutil

Package: `internal/testutil`

## Purpose

The testutil package provides test doubles and builders that satisfy domain interfaces without requiring a full `*state.State` or `*game.Game`. It is used exclusively in tests — it is never imported by production code.

---

## Core Rule

`internal/testutil` is never imported by production packages. It is a test-only dependency. If a production package imports testutil, the import cycle detector (or a linter rule) should flag it.

---

## Actor Stub (`actor.go`)

The main export is a configurable actor stub that satisfies multiple interfaces:

```go
type Actor struct {
    // all fields exported for direct construction
    ActorID     types.ActorID
    BaseStats   types.Stats
    HP          int
    MaxHP       int
    Classes     map[types.ClassKey]int
    Feats       *MockFeatureManager
    Effs        *MockEffectManager
    BaseMoveSpd types.DistanceFeet
    Budget      types.TurnBudget
    Equip       types.ActorEquipment
    Inv         types.Inventory
    Armor       items.Armor
    Weapon      items.Weapon
}
```

Interfaces satisfied:
- `types.Combatant` — `ID()`, `IsDead()`, `Stats()`, `TurnBudget()`, `ClassLevel()`
- `resolve.Combatant` — additionally all hook accessor methods and `Equipment()`/`Inventory()`
- `rules.Mover` — `TurnBudget()`, `Movement()`
- `rules.Equipper` — `EquippedArmor()`, `EquippedWeapon()`, `Stats()`

### Constructor and Builders

```go
func NewMockActor(id types.ActorID) *Actor   // creates actor with empty MockFeatureManager and MockEffectManager

func (a *Actor) WithStats(s types.Stats) *Actor
func (a *Actor) WithClasses(c map[types.ClassKey]int) *Actor
func (a *Actor) WithFeature(f any) *Actor      // adds to MockFeatureManager
func (a *Actor) WithMovement(d types.DistanceFeet) *Actor
func (a *Actor) WithTurnBudget(b types.TurnBudget) *Actor
func (a *Actor) WithArmor(s items.Armor) *Actor
func (a *Actor) WithWeapon(s items.Armor) *Actor  // note: bug — sets Armor, not Weapon
```

Builders return the same `*Actor` for chaining:

```go
actor := testutil.NewMockActor(types.ActorID(1)).
    WithStats(types.Stats{STR: 16, CON: 15}).
    WithFeature(someHook)
```

Prefer `testutil.Actor` over defining local actor wrapper types in individual test files.

---

## Feature Helpers (`features.go`)

Helper functions for constructing test features:

```go
func NoopFeature(key types.FeatureKey) feature.Feature
func HookFeature(key types.FeatureKey, hooks ...interface{}) feature.Feature
```

`NoopFeature` returns a feature that implements only the base `Feature` interface — useful for testing HasFeature checks.

`HookFeature` returns a feature that implements whichever hook interfaces are passed in — useful for testing hook dispatch without implementing a full feature struct.

---

## Item Helpers (`items.go`)

```go
func TestWeapon(key types.ItemKey, damage []types.Die, dt types.DamageType) items.Weapon
func TestArmor(key types.ItemKey, baseAC int) items.Armor
```

Constructs minimal `Weapon` and `Armor` implementations for use in resolver tests.

---

## Mock Managers (`managers.go`)

```go
type MockFeatureManager struct {
    features []feature.Feature
    // hook cache fields
}

func (m *MockFeatureManager) Add(f feature.Feature)
func (m *MockFeatureManager) All() []feature.Feature
// ... all Manager interface methods
```

```go
type MockEffectManager struct {
    effects []types.Effect
}

func (m *MockEffectManager) Has(t types.EffectType) bool
// ... all Manager interface methods
```

Mock managers implement the `feature.Manager` and `effect.Manager` interfaces without the real rebuild logic. They are used to inject specific pre-configured hook behavior in resolver tests.

---

## RNG Test Doubles (`rng.go`)

```go
type FixedRNG struct{ Value int }
func (f FixedRNG) Roll(sides int) int { return f.Value }

func FixedRNGVal(v int) FixedRNG

type SeqRNG struct {
    values []int
    idx    int
}
func (s *SeqRNG) Roll(sides int) int  // returns next value in sequence, wraps around
```

`FixedRNG` always returns the same value regardless of `sides`. Use when you need a specific roll outcome (e.g., always hit, always miss, specific damage).

`SeqRNG` returns values from a pre-set sequence in order. Use when multiple dice rolls need different values:

```go
rng := &testutil.SeqRNG{values: []int{20, 8}}
// first Roll() → 20 (hit), second Roll() → 8 (damage)
```

Both satisfy `resolve.RNG`, `hooks.RNG`, and `dice.rng` interfaces — any interface requiring `Roll(sides int) int`.

---

## World Builder (`world/simple_dungeon.go`)

```go
func SimpleDungeon() *world.World
```

Creates a small rectangular dungeon (approximately 10×10 tiles) with:
- Walls on the border.
- Open floor in the interior.
- No actors placed (caller places them).

Used in integration tests that require spatial context: move resolution, LOS checks, AI targeting. Provides a minimal but valid `*world.World` without having to specify every tile.

---

## Import Cycle Note

Tests in `internal/domain/hooks` use `package hooks_test` (external test package) rather than `package hooks`. This avoids an import cycle:

```
hooks test → testutil → hooks    (cycle if using package hooks)
hooks_test → testutil → hooks    (ok — hooks_test is a separate package)
```

When writing tests for a package that testutil depends on transitively, use the `_test` package suffix to break the cycle.

---

## What Is Missing

- No world builder beyond `SimpleDungeon`; multi-room or corridor dungeons require manual construction.
- No full `State` builder — tests that need `*state.State` must use `state.Factory` directly.
- No mock `trace.Sink` — tests typically use `trace.NopSink` from the trace package itself.

---

## Next Steps

- Add `MultiRoomDungeon` builder to `testutil/world/` for AI movement tests.
- Add a `StateBuilder` helper that wraps `state.Factory` with sensible test defaults.
- Add `AssertEventsContain(t, events, expected)` helper for cleaner resolver test assertions.
