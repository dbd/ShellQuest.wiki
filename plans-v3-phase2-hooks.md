# v3 Phase 2 — Hook discovery by type

Part of [v3 Foundations](v3-foundations.md), Phase 2.

## Context

Resolvers get hooks through 22 forwarding methods on `state.Actor`
(`a.OnHitHooks()` → `a.features.OnHitHooks()`), and each one is mirrored on
`testutil.Actor` and `testutil.MockFeatureManager`. Today, adding a hook means editing:

- `hooks/interfaces.go`
- four places in `feature/manager.go`: the interface method, the struct field, `Rebuild`, and the accessor
- the `state.Actor` forwarder
- the resolve interface
- the `testutil.Actor` forwarder
- three places in `MockFeatureManager`

Phase 2 replaces all of that with one accessor and one generic filter. Afterwards,
adding a hook means writing the hook interface, the feature that implements it, and the
dispatch site. Nothing on the actor, the manager or the mocks changes.

### Decisions

- **Discovery by type.** `hooks.Of[H]` type-asserts over an actor's features at the
  dispatch site. There are no cached per-hook slices.
- **One hook accessor: `Hooks() []hooks.Feature`.** `state.Actor` and `testutil.Actor`
  both implement it, and the resolve interfaces declare it. `testutil` cannot import
  `feature`, because the internal tests in `feature`, `feature/class`, `feature/effects`
  and `feature/species` import `testutil`. `hooks.Feature` breaks that cycle.
  `Features() []feature.Feature` stays where the richer contract is needed (`state`,
  save tests).
- **`Hooks()` returns a fresh slice.** Callers never hold the manager's storage, which
  `Remove` shifts in place. `Of` separately captures the matching participants for a
  single dispatch, so features added or removed during a dispatch show up only in later dispatches.
- **`H` is constrained to `hooks.Feature`.** This rejects unrelated types such as `int`.
  It does not guarantee that `H` is a hook interface.
- **Only `Of`. No `First` or `One`.** Several features may implement the same hook. The
  limit of one concentration lives in gameplay rules: `effect.Manager.Add` removes any
  existing concentration effect before adding a new one (`domain/effect/manager.go:41`). So looping over
  `Of[hooks.ConcentrationCheck]` makes at most one concentration check.
- **Compile-time assertions.** Next to each implementation, add one line per hook the
  feature is meant to implement, for example `var _ hooks.ModifyIncomingDamage = (*Raging)(nil)`.
  These catch signature drift. Neither the old manager's runtime assertions nor the new
  `Of` does.
- **Delete `Priority()`.** Every feature returns 0 and the manager never reads it.
  Dispatch follows the order of the feature list. Saved features keep their order
  through save/load. Derived weapon and armor features are re-added last on load. That
  has no effect today because `Weapon` is the only `BeforeAttack` / `BeforeDamage`
  implementer, but hooks must not depend on where weapon or armor features sit in the order.
- **Keep the hook interfaces that are never dispatched** (`BeforeAction`, `AfterAction`,
  `OnTurnStart`, `ModifyTurnBudget`, `BeforeTarget`, `OnKill`) and their context structs.
  The `hooks` package stays the catalog of supported hooks. SRD 5.2.1 uses: Extra Attack and
  Flurry of Blows (`BeforeAction` / `AfterAction`), Heroic Rally (`OnTurnStart`), Fast
  Movement and Haste (`ModifyTurnBudget`), Sanctuary (`BeforeTarget`), Great Weapon
  Master and Hunter's Mark (`OnKill`). `OnRest` stays; it is implemented and gets
  dispatched once rests exist.
- **Testutil changes stay minimal.** Change only what the new interfaces force, and keep tests
  passing. Moving resolver tests onto `state.Factory` is Phase 3.
- **Every call site moves**, including `game` and `state`, not only `resolve`.

---

## Step 1 — `internal/domain/hooks/of.go`, `internal/domain/state/actor.go`: add `Of` and `Hooks()` ✅ Done

```go
// hooks/of.go
func Of[H Feature](providers []Feature) []H {
	var result []H
	for _, provider := range providers {
		if hook, ok := provider.(H); ok {
			result = append(result, hook)
		}
	}
	return result
}
```

```go
// state/actor.go
func (a *Actor) Hooks() []hooks.Feature {
	all := a.features.All()
	out := make([]hooks.Feature, 0, len(all))
	for _, f := range all {
		out = append(out, f)
	}
	return out
}
```

Purely additive. Nothing calls the new code yet.

Tests (`hooks/of_test.go`, package `hooks_test`): a mixed provider list returns only the
matching hooks, in order. A feature implementing two hooks appears in both results. An
empty or nil list returns an empty result.

## Step 2 — `resolve`, `game`, `state`: dispatch through `Of`, delete forwarding and caches ✅ Done

Found during implementation: `hooks.BeforeRoll`, `ModifyRoll` and `AfterRoll` did not
embed `hooks.Feature`, so they failed the `H Feature` constraint. They now embed it like
every other hook. All implementers (Lucky, Tactical Mind, Fey Ancestry, Reckless
Attacking) already had `ID()`.

**Resolve interfaces** (`resolve/resolve.go`). `Combatant`, `Activator`, `Reactor`,
`Roller` and `TurnEnder` drop their `*Hooks()` / `ConcentrationHook()` methods and gain
`Hooks() []hooks.Feature`.

**Dispatch sites.** Fetch an actor's hooks once with `hs := a.Hooks()`, then run every
`hooks.Of` call for that actor against `hs`. Don't call `Hooks()` inline inside each
`Of`. When a flow spans several helpers, the top-level function fetches `hs` once and
passes it down; the helpers take `[]hooks.Feature` instead of the actor.
- `resolve/utils.go`:
  - `newRollContextWith`: one `hs := a.Hooks()` per actor, used for BeforeRoll, ModifyRoll and AfterRoll.
  - `rollAttack`: fetches `attackerHooks` and `targetHooks` once each. `targetHooks` serves
    ModifyAC; `attackerHooks` is passed to `executeBeforeAttack` and `executeOnHit`.
  - `rollDamage`: fetches `attackerHooks` and `targetHooks` once each.
    - `attackerHooks` is passed to `executeBeforeDamage`, `executeModifyDamage` and `executeAfterDamage`.
    - `targetHooks` is passed to `executeModifyDamage` for ModifyIncomingDamage, and is
      used for the concentration check. The `ConcentrationHook() != nil` check becomes a
      loop over `Of[hooks.ConcentrationCheck](targetHooks)`, and each match builds its own roll context.
  - The `execute*` helpers take the prefetched `[]hooks.Feature` slices instead of the actor.
    They keep the actor only where trace output uses it.
- `resolve/turn.go`: one `hs := actor.Hooks()` serves both OnTurnEnd and Dispel.
- `resolve/reaction.go`: Reaction.
- `resolve/activate.go`: `findActivatable` iterates `Of[hooks.Activatable]` and keeps
  its `a.(feature.Feature)` assertion.
- `game/server.go:151`: Reaction. `game/snapshot.go:169`: Activatable.
- `state/reduce_feature.go:36`: Activatable, via `hooks.Of` over `a.Hooks()`.

**Delete:**
- The 22 hook forwarders on `state.Actor` (`state/actor.go:262-292`).
- From `feature.Manager` and `manager`:
  - every `*Hooks()` accessor, `ConcentrationHook()`, the per-hook fields, and `Rebuild()`
  - in `Add` and `Remove`, the calls to `Rebuild()`
- The manager keeps `Add`, `Remove`, `Has`, `HasType`, `Get` and `All`.
- `Priority()` from `feature.Feature`, from every feature, and from the tests that
  assert it is 0 (`feature/equipment_test.go`, `feature/opportunity_attack_test.go`,
  `feature/class/actionSurge_test.go`, `feature/class/recklessAttack_test.go`).

**Testutil (minimal):**
- `testutil.Actor` drops its hook forwarders and gets `Hooks() []hooks.Feature`.
- `MockFeatureManager` becomes an ordered `[]hooks.Feature`.
- `WithFeature(f any)` becomes `WithFeature(f hooks.Feature)`.
- Test stubs used as hooks already have `ID()`.

**Tests that read the old accessors:**
- `feature/feature_test.go:187+` (manager index counts): rewrite against `hooks.Of` over `m.All()`.
- `state/actor_test.go:149-168`: replace with one `Of` assertion. Drop the `_ =` accessor smoke calls.
- `adapters/save/save_test.go:347`: compare `len(hooks.Of[hooks.ModifyAC](r.Hooks()))`.
- `game/server_test.go:709`: `hooks.Of[hooks.Reaction](…Hooks())`.

Tests pass: behavior is unchanged. Hooks run in the same order, which is feature insertion order.

## Step 3 — feature files, docs: compile-time assertions and documentation ✅ Done

Found during implementation: the `RecklessAttack` assertion failed to compile.
`RecklessAttack.Use` took `hooks.UseCtx` by value instead of `*hooks.UseCtx`, so it never
implemented `Activatable`. The old `Rebuild` and the new `Of` both silently skipped it,
and Reckless Attack was never offered as an action. The signature is fixed. `Armor`
implements no hooks and has no assertion.

- For each feature in `feature/`, `feature/class/`, `feature/effects/` and `feature/species/`,
  add one `var _ hooks.X = (*F)(nil)` per hook it is meant to implement, placed beside the type.
  Example: `var _ hooks.ModifyIncomingDamage = (*Raging)(nil)`.
- Docs:
  - `docs/pkg-hooks.md`: `Of`, `Hooks()`, and how to add a hook (the interface, the implementation plus its assertion, the dispatch site).
  - `docs/pkg-feature.md`: the manager has no hook index and no `Priority`.
  - `docs/pkg-state.md`: `Hooks()` vs `Features()`.
  - `docs/README.md`: any section listing the actor's hook accessors.
- `docs/plans/v3-foundations.md`:
  - Mark Phase 2 ✅ and link this plan.
  - Change the exit criterion to "adding a hook touches the hook interface, the implementing feature and the dispatch site".
  - Mark the "Actor forwards 22 hook accessors" defect fixed.

---

## Critical Files

| Step | File | Change |
|---|---|---|
| 1 | `internal/domain/hooks/of.go` | new: `Of[H Feature]` |
| 1 | `internal/domain/state/actor.go` | `Hooks() []hooks.Feature` |
| 2 | `internal/domain/resolve/resolve.go` | interfaces use `Hooks()` |
| 2 | `internal/domain/resolve/{utils,turn,reaction,activate}.go` | dispatch via `hooks.Of` |
| 2 | `internal/game/server.go`, `internal/game/snapshot.go` | dispatch via `hooks.Of` |
| 2 | `internal/domain/state/reduce_feature.go` | dispatch via `hooks.Of` |
| 2 | `internal/domain/state/actor.go` | delete forwarders |
| 2 | `internal/domain/feature/manager.go`, `feature.go` | delete caches, accessors, `Rebuild`, `Priority` |
| 2 | `internal/testutil/{actor,managers}.go` | `Hooks()`; mock becomes a list |
| 3 | `internal/domain/feature/**` | compile-time hook assertions |
| 3 | `docs/pkg-{hooks,feature,state}.md`, `docs/README.md`, `docs/plans/v3-foundations.md` | document |

## Verification

- `make test` passes after every step.
- `make build` compiles clean.
- `grep -rn 'Hooks() \[\]hooks\.' internal` finds no per-hook accessors. Only `Hooks() []hooks.Feature` remains.
- Adding a hook needs no edits to the actor, manager or testutil. Check this by reading the Step 2 diff.
- Manual smoke test: in `spsq`, a Barbarian rages and attacks (Rage damage applies), and an
  opportunity attack triggers. Save and reload, then repeat.
