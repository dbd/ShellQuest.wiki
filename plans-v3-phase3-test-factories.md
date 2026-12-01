# v3 Phase 3 — Resolver tests on real states

Part of [v3 Foundations](v3-foundations.md), Phase 3.

## Context

Resolver tests build actors from `testutil.Actor`, a second implementation of the actor
that has to match `state.Actor` by hand. It already doesn't match:

- `GetResource` returns one pool for every key.
- Proficiency bonus is set directly instead of being derived from level.
- Weapons are stubs instead of real items.
- Actors have no Opportunity Attack and no Unarmed Strike, which every real actor gets
  from `NewActor`.

Phases 4 and 5 add owned feature state, turn flags and staged resolution, and their
tests need to run against the real actor. Phase 3 moves the resolver tests onto
`state.Factory` actors and adds the test infrastructure that Phase 5 builds on.

The Foundations exit criterion "mock actor no longer mirrors hook accessors" was already
met in Phase 2: `testutil.Actor` has a single `Hooks()`. The remaining criterion is
"resolver tests for attack/activate/reaction use `state.Factory`".

### Decisions

- **Scope is `resolve` only.** `state` imports `feature/*`, `rules` and `hooks`, so the
  internal tests in those packages can't use `state`. They keep `testutil.Actor`, trimmed
  to what they still use. `roll` tests stay as they are.
- **Real actors include the defaults.** Every `NewActor` actor has Opportunity Attack and
  an equipped Unarmed Strike. Tests accept this and their expectations change to match.
  The factory gets no flag to skip default grants.
- **Stub hooks go through a test feature registry.** Error and cancel paths still use the
  `testutil` stubs (`StubOnHit{Err}`, `StubBeforeAttack{Cancel}`, `stubReaction`,
  `StubActivatable`, ...). The builder registers a factory on the test's
  `state.Factory.FeatureRegistry` that returns the preconfigured stub, then grants it
  through the `features` param. Production code gets no test seam; `state.Actor.addFeature`
  stays unexported.
- **The actor builder lives in `testutil/dummies`.** `cmd/` is debug code, not a production
  entry point, so dummies is shared debug and test setup. The existing presets
  (`NewWizard`, `NewBarbarian`, `NewFighter`, `NewGoblin`) are rewritten on top of the
  builder and keep their signatures. `dummies` imports `state`, not `resolve`, so resolve
  tests can use it.
- **Assertions.** Event-shape assertions stay as the resolver's contract. Behavioral cases
  (Rage resource spent, damage applied, slot used, effect applied) also run the events
  through `state.Reduce` and check the resulting state.
- **Routing moves into `resolve`.** `resolve.Route(ctx Ctx, i intent.Intent) ([]events.Event, error)`
  holds the intent→resolver switch that is in `game.Route` today. **Rule:** `Route` is a
  stateless mapping. It never applies events, never collects reactions and never sees
  the pending-operation stack. Everything about *when* and *what next* stays in `game`
  (`Apply`, `processEvents`, reaction windows, turn order, saves at action boundaries, and
  the Phase 5 stack). `game` still builds `Ctx`, and resolvers still never call `game`.
  Phase 5 added no `resolve.Continue`: resolvers return follow-up intents in
  `Result.Next`, and those go through `Route` like any intent.
- **Scenario driver in `resolve/helpers_test.go`.** It calls `Route` and then applies the
  events the way `game.Apply` does: reduce each event and prepend its follow-ups (such as
  `ActorDied`). It does **not** collect reactions, which need turn order and controllers
  that live in `game`. Phase 5 extends the driver with the reaction window and
  continuations. The driver has to live in resolve's own test files, because a
  testutil package that imports `resolve` would create a cycle.
- **`TestResolveReactIntent_Negate` is migrated unchanged.** Phase 5 deletes it along with
  `events.Negate`.
- **RNG stubs stay.** `testutil.FixedRNGVal` / `SeqRNG` aren't part of the actor.

---

## Step 1 — `internal/domain/resolve/route.go`, `internal/game/route.go`: move `Route` into `resolve` ✅ Done

- New `resolve/route.go` with `func Route(ctx Ctx, i intent.Intent) ([]events.Event, error)`
  and `var ErrUnknownIntent`. It contains the switch from `game/route.go` and nothing else.
  Its doc comment states the rule: it maps an intent to a resolver and never applies events.
- `game.Route` becomes `return resolve.Route(g.resolveCtx(), i)`. Remove its doc comment's
  false claim that it "applies the resulting events". Callers in `server.go` don't change.
- Any `game.ErrUnknownIntent` references move to `resolve.ErrUnknownIntent`.

Test: `resolve/route_test.go` checks that an unknown intent type returns
`ErrUnknownIntent` and that one known intent reaches its resolver (an `IntentEndTurn` for
a missing actor returns the resolver's not-found error, not `ErrUnknownIntent`).

Tests pass: behavior unchanged.

## Step 2 — `internal/testutil/dummies`: typed actor builder ✅ Done

As built: `Feature(f)` always registers `f.Type()` and fails `Build` on any already
registered key (the registry can't compare factories), and the stub's own `ID()` goes into
its `FeatureSpec`. `Build` deep-copies the class map (resource pools, spell lists) so two
builds from one builder share nothing. `CR` was added for the presets. `dummies.NewActor`
had no callers and was deleted.

```go
b := dummies.Actor().
	ID(1).
	HP(20).                             // sets hp and maxHp
	Stats(types.Stats{Str: 16}).
	Class(types.ClassBarbarian, 3).
	ResourceUsed(types.ClassBarbarian, types.ResourceRage, 1).
	Feature(&testutil.StubOnHit{StubFeature: testutil.StubFeature{FeatureKey: "test.onhit"}, Err: errBoom})
actor, err := b.Build(fac)
```

- `ActorBuilder` builds the `map[string]any` passed to `fac.NewActor`, so tests never type
  param keys. Methods are added as the migrated tests need them. The expected set is:
  - `ID`, `Name`, `HP`, `MoveSpeed`, `Stats`, `Groups`, `Species`
  - `Class(key, level)`, `KnownSpells(class, ...)`, `PreparedSpells(class, ...)`,
    `ResourceUsed(class, key, used)`
  - `SpellSlots([10]int)`, `Budget(types.TurnBudget)`, `Inventory(...items.Item)`
  - `FeatureSpec(key, params)` for registered features (Concentrating) and
    `Feature(f feature.Feature)` for stubs
- `ResourceUsed` writes `ClassProgress.Resources[key].Used`. `grantClassLevel` sets `Uses`
  and never touches `Used` (Phase 1 Step 3), so the spent count survives `NewActor`.
- `Feature(f)` at `Build`: register a factory for `f.Type()` on `fac.FeatureRegistry` that
  returns `f`, then add `feature.FeatureSpec{Type: f.Type(), ID: f.ID()}` to the `features`
  param. A key that is already registered is a `Build` error, so each stub in a test needs
  its own `FeatureKey`. Saved features are restored before `NewActor` adds
  its defaults, so stubs dispatch before Opportunity Attack.
- `Build(fac *state.Factory) (*state.Actor, error)`.
- Rewrite `NewWizard`, `NewBarbarian`, `NewFighter` and `NewGoblin` with the builder.

Tests (`dummies/actors_test.go`):
- A built Barbarian 3 has Rage with `ClassKey() == ClassBarbarian`, and its Rage pool
  respects `ResourceUsed`.
- A stub passed to `Feature` shows up in `hooks.Of` over `Hooks()`.
- Each preset builds without error.

## Step 3 — `internal/domain/resolve/helpers_test.go`: state-backed `Ctx` and driver ✅ Done

As built: the old per-file helpers are deleted as each file migrates in Step 4, not here,
because unmigrated tests still use them. `route_test.go` covers the helpers:
`TestStateCtx_UnknownActor`, and `TestRouteDriver_AppliesFollowUps` (lethal attack →
`ActorDied` → XP for the hostile attacker, proving follow-ups of follow-ups apply).

```go
func newTestState(t *testing.T) (*state.Factory, *state.State)
func addActor(t *testing.T, fac *state.Factory, s *state.State, b *dummies.ActorBuilder, pos types.Pos) *state.Actor
func stateCtx(s *state.State, rng RNG) Ctx
func applyEvents(s *state.State, evts []events.Event)
func route(t *testing.T, s *state.State, ctx Ctx, i intent.Intent) []events.Event
```

- `newTestState`: `state.NewFactory(nil, nil, nil)` + `NewState`. The test gets its own
  factory, so stub registrations don't leak between tests.
- `addActor`: `Build`, `s.AddActor`, `s.World.PlaceActor`.
- `stateCtx`: every lookup reads `s.Actors`, the same as `game.Game`'s lookups.
  `World: s.World`, `Sink: trace.NopSink{}`. `ControllerLookup` returns `nil, false`.
  Tests that need a controller override the field.
- `applyEvents`: copy of `game.Apply` without the sink. Reduce each event and prepend the
  follow-ups `state.Reduce` returns.
- `route`: `Route(ctx, i)`, `t.Fatal` on error, `applyEvents`, return the events.
- Step 4 deletes the per-file helpers this replaces, each with its file's migration: `makeCtx` / `newActor` (attack), `rageCtx` /
  `newRageActor` (activate), `makeReactCtx` (reaction), `makeSpellCtx` / `newSpellCaster` /
  `newSpellTarget` (spell). `makeMoveCtx` stays: move tests only use positions.

## Step 4 — migrate resolver tests ✅ Done

As built:
- **Three tests were passing for the wrong reason.** The real-state versions now check
  that each one fails at the step it is named for:
  - `Rage_NoUses` activated a random feature ID, so its error was "feature not found".
    It now activates the real Rage with every use spent and checks for the no-uses error.
  - `ItemNotEquipable` ignored the `NewActor` error, and the rope never reached the
    inventory, so the error was "not in inventory". The test now asserts the rope is
    present first.
  - Hook-error tests (attack, activate, reaction) now require `errors.Is(err, errHook)`
    via `wantHookErr` in `helpers_test.go`.
- **Production fix in `items`** (the rope couldn't be in a real inventory):
  - `Item.Key()` returns the item's own `key` when set and falls back to `spec.Key`.
    Templates are constants, so a generated item may carry its own key. `NewItem` used to
    leave the key empty, so `Key()` returned `""`.
  - The `"key"` param stays. Its default is now `""` instead of `item.invalid`, so params
    without a key leave the fallback in place.
  - New `items.Registry.RegisterTemplate(tmpl)` registers a factory for a plain item
    template. The test registers its rope with it. Production has no plain-item content
    to register yet, and `reduceGrantItem` is still a no-op.
- **Added:**
  - `TestResolveReactIntent_OpportunityAttack`: the reactor's real OA fires when the
    initiator leaves its reach.
  - `NoHooks_ReturnsEmpty` became `NoReactionApplies`.
  - The lethal-damage case lives in `route_test.go` (`TestRouteDriver_AppliesFollowUps`).
- **Shared helpers** added to `helpers_test.go`: `featureID`, `newTestStateIn` (custom
  world), `errHook` / `wantHookErr`.
- **Expected values that changed:**
  - Attack damage is +1 from the real Unarmed Strike.
  - Spell save DC is 13, from the level 1 Wizard's +2 proficiency.
  - Default targets have CON 10.
- The commented-out `ReplacesArmor` test in `equip_test.go` is kept unchanged.

One file at a time, `make test` green after each. Assertions stay event-shaped. Where a
test noted "→ Reduce" below, it also goes through `route` and checks state.

- **`activate_test.go`**
  - Rage actors are `Class(ClassBarbarian, n)`; the Rage ID comes from `Features()`.
  - `Rage_NoUses` uses `ResourceUsed` equal to capacity.
  - `Rage_ReduceEffect` → Reduce: Raging applied, one Rage use spent.
  - `RecklessAttack` uses `Budget`.
  - `StubActivatable` tests use `Feature`.
  - The `testActivateLevelUpClass` registration stays.
  - `MissingActivatorLookup` keeps a hand-built `Ctx` with a nil lookup.
- **`turn_test.go`**: a plain built actor.
- **`reaction_test.go`**: `stubReaction` goes through `Feature`. Every reactor also has a real
  Opportunity Attack:
  - The "no hooks" test becomes "no reaction applies". Use a trigger or positions where
    OA's `CanReact` is false; rename to match.
  - `Negate` and `HookCancels`: assert on the stub's events by type, not total count, where
    OA can also fire.
- **`attack_test.go`**
  - Actors use the real equipped Unarmed Strike. Recompute expected damage and totals from
    the real weapon and stats; the old stub weapon dealt a flat 1.
  - Hook stubs go through `Feature`; Concentrating goes through `FeatureSpec`.
  - `ReduceHP` → Reduce through `route`, replacing its hand-built half-mock setup.
  - Add a lethal-damage case → Reduce: `ActorDied` follow-up applied.
- **`spell_test.go`**
  - Casters are `Class(ClassWizard, n)` with `KnownSpells`, `PreparedSpells` and `SpellSlots`.
  - Proficiency is now derived from level: level 1 is +2, not the old hard-coded +3.
    Recompute attack totals and save DCs, or pick the level that gives the bonus the
    test needs.
  - Cantrip-scaling tests (`Level11Scales`, `Level17Scales`) set the class level.
  - `SlotConsumed` → Reduce: slot count drops.
  - `SaveFail` → Reduce: HP drops.
- **`equip_test.go`**: replace the hand-built `HoarderLookup` with `stateCtx`, and use
  `Inventory` on the builder.

After this step `grep -n testutil.Actor internal/domain/resolve` finds nothing, and neither does
`grep -n NewMockActor internal/domain/resolve`.

## Step 5 — `internal/testutil`: trim the mock ✅ Done

As built:
- **Deleted:**
  - fields `SpellClasses`, `PreparedSpellsList`, `Equip`, `Inv`
  - builders `WithWeapon`, `WithClasses`, `WithPreparedSpells`, `WithSpellClass`
  - methods `SpellClass`, `PreparedSpells`, `TotalLevel`, `Equipment`, `Inventory`
    (no remaining interface needs them)
- **Kept:**
  - `Weapon` / `EquippedWeapon`, because `rules.Equipper` requires them.
  - `WithFeature` and `MockFeatureManager`, though no test calls `WithFeature` now:
    they are how a `feature/*` or `rules` test would put a hook on the mock.
- **`GetResource` is per key:** `Resources map[ResourceKey]*Resource`, with
  `WithResource(key, r)`. The `feature/class` tests pass `ResourceRage`,
  `ResourceSecondWind` (Second Wind and Tactical Mind) and `ResourceActionSurge`.
  All still pass, so the shared-pool mock wasn't hiding a wrong key.
- The type's doc comment now says when to use the mock and when to use `dummies.Actor()`.

- Delete the `testutil.Actor` fields and `With*` builders that only resolve used. Confirm
  each with grep at step time. Expected: `Weapon` / `WithWeapon`, `PreparedSpellsList` /
  `WithPreparedSpells`, `SpellClasses` / `WithSpellClass`, `Equip`, `Inv`, plus any method
  that no remaining `resolve`-free interface requires. Remove the
  `resolve.Combatant` mention from the type's doc comment.
- `Resource *types.Resource` becomes `Resources map[types.ResourceKey]*types.Resource`.
  `GetResource(key)` looks up by key and returns nil when the key is missing.
  `WithResource(key, r)` takes the key. Update the `feature/class` tests (Rage, Action
  Surge, Second Wind, Tactical Mind) to pass the resource each feature reads.
- Stub features, stub items, `MockFeatureManager`, `MockEffectManager`, the RNG stubs and
  `Prompter` stay.

Tests pass: the `feature/class` tests get the same pools under their real keys.

## Step 6 — docs ✅ Done

As built:
- `pkg-testutil.md` was rewritten. The old one described helpers that no longer existed
  (`NoopFeature`, `HookFeature`, `TestWeapon`).
- `pkg-resolve.md`:
  - New Route and Testing sections.
  - Dropped the claim that `testutil.Actor` satisfies the resolve interfaces.
- `pkg-items.md` documents the item key fallback and `RegisterTemplate`.

- `docs/pkg-testutil.md`:
  - When to use `dummies.Actor()` vs `testutil.Actor`: resolve and anything above it
    uses real actors; `feature/*`, `rules`, `hooks` and `roll` use the mock because of
    the import cycle.
  - Registering stubs through `Feature`.
  - The trimmed mock and `GetResource` by key.
- `docs/pkg-resolve.md`: `Route` and its statelessness rule; the test helpers and driver.
- `docs/pkg-game.md`: `game.Route` delegates to `resolve.Route`.
- `docs/plans/v3-foundations.md`: mark Phase 3 ✅, link this plan.

---

## Critical Files

| Step | File | Change |
|---|---|---|
| 1 | `internal/domain/resolve/route.go` | new: `Route`, `ErrUnknownIntent` |
| 1 | `internal/game/route.go` | delegate to `resolve.Route` |
| 2 | `internal/testutil/dummies/builder.go`, `actors.go` | typed `ActorBuilder`; presets rebuilt on it |
| 3 | `internal/domain/resolve/helpers_test.go` | `newTestState`, `addActor`, `stateCtx`, `applyEvents`, `route` |
| 4 | `internal/domain/resolve/{activate,turn,reaction,attack,spell,equip}_test.go` | real actors |
| 5 | `internal/testutil/actor.go` | delete resolve-only fields; resources by key |
| 5 | `internal/domain/feature/class/*_test.go` | `WithResource(key, r)` |
| 6 | `docs/pkg-{testutil,resolve,game}.md`, `docs/plans/v3-foundations.md` | document |

## Verification

- `make test` passes after every step, and after each migrated file in Step 4.
- `make build` compiles clean, including both mains with the rebuilt dummies presets.
- `grep -rn 'testutil\.Actor\|NewMockActor' internal/domain/resolve` returns nothing.
- `grep -rn 'switch.*intent\.' internal/game` finds no intent→resolver switch; it lives in
  `resolve.Route`.
- Manual smoke test: run `spsq` and check that the debug dungeon spawns the same Wizard,
  Barbarian, Fighter and Goblin as before; cast a spell, Rage and attack.
