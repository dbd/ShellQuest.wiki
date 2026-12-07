# Testutil

Packages: `internal/testutil`, `internal/testutil/dummies`, `internal/testutil/fixtures`, `internal/testutil/world`

## Purpose

Test doubles and builders for domain tests. Production packages never import
`internal/testutil`. `testutil/dummies` is also imported by the debug mains in `cmd/`,
which are mechanic-testing harnesses, not a production entry point.

---

## Content Fixtures (`fixtures/`)

Tests do not read `content/`. `fixtures` holds static Go definitions, one per file, and
its `init` registers them in a new registry set and assigns it to
`registry.GlobalRegistry`:

| Kind | Definitions |
|---|---|
| Classes | `Barbarian()`, `Fighter()`, `Wizard()` |
| Species | `Human()` |
| Spells | `FireBolt()`, `BurningHands()`, `MagicMissile()`, `Shield()`, `Thunderwave()` |
| Items | `TemplateUnarmedStrike()`, `TemplateDagger()`, `TemplateLongsword()`, `TemplateLeather()`, `TemplatePlate()` |

`registry` has no `init` of its own, so a test package that builds a real actor or
resolves a spell must import `fixtures`, with a blank import when it uses none of the
definitions by name. Without it `GlobalRegistry` is nil and the test panics.

The fixtures are a separate copy from the shipped JSON and can differ from it: the
fixture Wizard lists only the five fixture spells, and there are no backgrounds. Only
`registry`'s `TestLoadDir_*` tests load the real `content/` directory.

---

## Which Actor to Use

| Test package | Actor | Why |
|---|---|---|
| `resolve`, `controller`, `game`, `save`, anything above `state` | real `*state.Actor` via `dummies.Actor()` | Same defaults, grants, resources and hooks as the game |
| `feature/*`, `rules`, `roll`, `hooks` | `testutil.Actor` | `state` imports these packages, so their internal tests can't build a real actor |

Real actors always come with Opportunity Attack and an equipped Unarmed Strike, as
`state.Factory.NewActor` grants them. Tests expect them rather than working around them.

---

## Actor Builder (`dummies/builder.go`)

`dummies.Actor()` returns an `ActorBuilder`. Each method sets one actor param with the type
`NewActor` expects, so tests never write param keys:

```go
a, err := dummies.Actor().
	HP(20).
	Stats(types.Stats{Str: 16, Dex: 10, Con: 14, Int: 8, Wis: 10, Cha: 8}).
	Class(types.ClassBarbarian, 3).
	ResourceUsed(types.ClassBarbarian, types.ResourceRage, 1).
	Feature(&testutil.StubOnHit{StubFeature: testutil.StubFeature{FeatureKey: "test.onhit"}, Err: err}).
	Build(fac)
```

- Identity and basics: `ID`, `Name`, `HP` (sets current and max), `CR`, `MoveSpeed`,
  `Stats`, `Groups`, `Species`.
- Classes: `Class(key, level)`, `KnownSpells`, `PreparedSpells`.
  `ResourceUsed(class, key, used)` marks spent uses; `NewActor` sets the capacity from the
  class level and never resets `Used`.
- Turn and spells: `SpellSlots`, `Budget`.
- Items: `Inventory(items...)` adds items, rebuilt by the factory's item registry with
  their IDs kept. Plain items need their template registered first:
  `fac.ItemRegistry.RegisterTemplate(tmpl)`.
- Features:
  - `FeatureSpec(key, params)` grants a registered feature (e.g. Concentrating).
  - `Feature(f)` grants a preconfigured stub. `Build` registers a factory for `f.Type()`
    on `fac.FeatureRegistry` that returns `f`. Each stub needs a `FeatureKey` not already
    registered, so give every stub in a test its own key. Stubs dispatch before
    Opportunity Attack.
- `Build(fac)` deep-copies its class data, so building twice from one builder gives
  independent actors.

Use a fresh `state.Factory` per test so stub registrations don't leak.

`dummies.NewWizard`, `NewBarbarian`, `NewFighter` and `NewGoblin` are presets built on
the builder; the debug mains use them.

---

## Actor Stub (`actor.go`)

`testutil.Actor` is a configurable stub with exported fields and `With*` builders, for the
packages that can't use real actors (see the table above). It satisfies `types.Combatant`,
`rules.Equipper`, `rules.Mover`, `hooks.TurnActor` and the roll interfaces.

`NewMockActor(id)` creates an actor with an empty `MockFeatureManager` and
`MockEffectManager`. The builders are `WithStats`, `WithProfBonus`, `WithArmor`,
`WithMovement`, `WithTurnBudget`, `WithGroups`, `WithSpellSlots`, `WithProfs`,
`WithFeature` and `WithResource(key, r)`. Each returns the same `*Actor` for chaining.

`GetResource(key)` returns the pool set for that key, or nil when there is none.

Prefer `testutil.Actor` over defining local actor wrapper types in individual test files.

---

## Stub Features (`features.go`)

`StubFeature{FeatureID, FeatureKey}` implements `feature.Feature` (`ID`, `Type`, `Name`,
`ToParams`). Hook stubs embed it, return a configured `Err`, and some set `Cancel`:

- `StubBeforeAttack`, `StubOnHit`
- `StubBeforeDamage`, `StubAfterDamage`
- `StubModifyAttackingDamage`, which can also set `ConvertTo`
- `StubModifyIncomingDamage`
- `StubActivatable`

They work on both actors: `WithFeature` on the mock, `dummies.Actor().Feature` on a real one.

---

## Stub Items (`items.go`)

`StubWeaponItem` and `StubArmorItem` are minimal `items.Weapon` / `items.Armor`
implementations for mock-actor tests. Real-actor tests use real items
(`items.NewWeapon(*fixtures.TemplateDagger())`) or the default Unarmed Strike.

---

## Mock Managers (`managers.go`)

`MockFeatureManager` is an ordered `[]hooks.Feature`: `Add(f)` appends and `Hooks()` returns
a copy. `testutil.Actor.Hooks()` delegates to it. `MockEffectManager` implements the subset of
`effect.Manager` the mock needs.

---

## RNG Test Doubles (`rng.go`)

- `FixedRNG` always returns 1.
- `FixedRNGVal{Val}` always returns `Val`; use it for a fixed outcome (always hit, always miss).
- `SeqRNG{Vals}` returns `Vals` in order and repeats the last one when exhausted; use it
  when rolls need different values:

```go
rng := &testutil.SeqRNG{Vals: []int{20, 1}}
// first Roll() → 20 (hit), second Roll() → 1 (concentration check fails)
```

All satisfy `resolve.RNG`, `hooks.RNG` and `dice.RNG`.

---

## Prompter (`prompter.go`)

`NewPrompter().WithChoice(i).WithYes(b)` answers every prompt with a fixed choice, for
reroll and prompt tests.

---

## Area Builder (`world/dungeon.go`)

Package `TestWorld`. `NewDungeon()` builds a 20×20 `*area.Area` with walls on the border and
floor inside. `state.NewState` requires an area, so tests pass
`StateConfig{Area: TestWorld.NewDungeon()}`.

---

## Resolver Test Helpers (`internal/domain/resolve/helpers_test.go`)

These live in resolve's own test files, because a testutil package that imports `resolve`
would create a cycle:

- `newTestState(t)` / `newTestStateIn(t, area)`: a fresh factory and state.
- `addActor(t, fac, s, builder, pos)`: build, add and place an actor.
- `stateCtx(s, rng)`: a `resolve.Ctx` whose lookups read `s.Actors`, as `game.Game`'s do.
- `drive(s, ctx, intent)`: resolves an intent the way `game.Apply` does, with no reaction
  windows: applies the result's events, then the follow-ups in `Next`, each nested
  operation finishing before the next. Returns every event applied and only the intent's
  own resolver error. Reaction windows are tested end to end in `game`.
- `route(t, s, ctx, intent)`: `drive`, failing the test on an error.
- `eventsOf(res, err)`: a resolver's events, for event-shaped assertions on one stage.
- `applyEvents(s, evts)`: reduces each event and applies its reducer follow-ups first, as
  `game.Apply` does.
- `featureID(t, actor, key)`: the instance ID of the actor's only feature of that type.
- `errHook` / `wantHookErr(t, err)`: hook-error tests require the stub's own error, so
  they can't pass on an unrelated failure.

---

## Import Cycle Note

Tests in `internal/domain/hooks` use `package hooks_test` (external test package) rather than
`package hooks`. This avoids an import cycle since testutil transitively imports hooks. When
writing tests for a package that testutil depends on, use the `_test` package suffix to break
the cycle.

---

## What Is Missing

- No area builder beyond `NewDungeon`; multi-room or corridor dungeons require manual
  construction.
- No mock `trace.Sink`; tests use `trace.NopSink`.
