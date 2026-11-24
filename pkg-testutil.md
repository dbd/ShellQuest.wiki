# Testutil

Package: `internal/testutil`

## Purpose

The testutil package provides test doubles and builders that satisfy domain interfaces without requiring a full `*state.State` or `*game.Game`. It is used exclusively in tests — it is never imported by production code.

---

## Core Rule

`internal/testutil` is never imported by production packages. It is a test-only dependency. If a production package imports testutil, the import cycle detector (or a linter rule) should flag it.

---

## Actor Stub (`actor.go`)

The main export is a configurable actor stub with exported fields (ActorID, BaseStats, HP, Classes, Feats, Effects, Budget, Equipment, Inventory, Armor, Weapon) and a fluent `With*` builder API.

Interfaces satisfied: `types.Combatant`, `resolve.Combatant` (all hook accessor methods and equipment/inventory queries), `rules.Mover`, `rules.Equipper`.

`NewMockActor(id)` creates an actor with empty `MockFeatureManager` and `MockEffectManager`. Builders — `WithStats`, `WithClasses`, `WithFeature`, `WithMovement`, `WithTurnBudget`, `WithArmor`, `WithWeapon`, `WithProfBonus` — return the same `*Actor` for chaining.

Prefer `testutil.Actor` over defining local actor wrapper types in individual test files.

---

## Feature Helpers (`features.go`)

`NoopFeature(key)` returns a feature that implements only the base `Feature` interface — useful for testing HasFeature checks.

`HookFeature(key, hooks...)` returns a feature that implements whichever hook interfaces are passed in — useful for testing hook dispatch without implementing a full feature struct.

---

## Item Helpers (`items.go`)

`TestWeapon(key, damage, damageType)` and `TestArmor(key, baseAC)` construct minimal `Weapon` and `Armor` implementations for resolver tests.

---

## Mock Managers (`managers.go`)

`MockFeatureManager` is an ordered `[]hooks.Feature`: `Add(f)` appends and `Hooks()` returns a copy. `testutil.Actor.Hooks()` delegates to it, and `WithFeature(f hooks.Feature)` adds to it, so a test injects hook behavior by adding a stub that implements the hook. `MockEffectManager` implements `effect.Manager`.

---

## RNG Test Doubles (`rng.go`)

`FixedRNG` always returns the same value regardless of sides — use when you need a specific roll outcome (always hit, always miss, specific damage).

`SeqRNG` returns values from a pre-set sequence in order — use when multiple dice rolls need different values:

```go
rng := &testutil.SeqRNG{values: []int{20, 8}}
// first Roll() → 20 (hit), second Roll() → 8 (damage)
```

Both satisfy `resolve.RNG`, `hooks.RNG`, and `dice.rng` interfaces.

---

## World Builder (`world/simple_dungeon.go`)

`SimpleDungeon()` creates a small rectangular dungeon (approximately 10×10 tiles) with border walls and open interior, no actors placed. Used in integration tests that require spatial context: move resolution, LOS checks, AI targeting.

---

## Import Cycle Note

Tests in `internal/domain/hooks` use `package hooks_test` (external test package) rather than `package hooks`. This avoids an import cycle since testutil transitively imports hooks. When writing tests for a package that testutil depends on, use the `_test` package suffix to break the cycle.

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
