# v3 Phase 4 — Owned state and Rage maintenance

Part of [v3 Foundations](v3-foundations.md), Phase 4.

## Context

`Raging` saves a `targeted`/`attacked` pair that nothing ever writes. Its `Dispel` reads
`TurnCtx.UsedAttack` / `WasTargeted`, which the server fills by overwriting the
controller's `IntentEndTurn` in `newEndTurnIntent` (`game/server.go`). `WasTargeted`
comes from `controller.TurnCtx.LastTargeterID`, which isn't saved, and `Targeted` events
from reaction attacks are never recorded because the turn loop only scans the top-level
events.

The current behavior also doesn't match SRD 5.2.1:

- Rage ends at the end of the turn it's activated unless the barbarian also attacked.
  The SRD says Rage lasts until the end of the barbarian's *next* turn.
- Being attacked keeps Rage going. The SRD (5.2.1) dropped that condition.
- Donning Heavy armor doesn't end Rage.
- There's no Bonus Action extension.

The SRD 5.2.1 rule: Rage lasts until the end of your next turn. On that turn you extend it
for another round by making an attack roll against an enemy, forcing an enemy to make a
saving throw, or taking a Bonus Action to extend it. It ends early if you don Heavy armor
or have the Incapacitated condition. It lasts at most 10 minutes.

Phase 4 adds a general `OnEvent` observer hook, moves Rage maintenance onto state that
`Raging` owns, and writes down the owned-state rules. This replaces the roadmap's
earlier approach (an Opportunity Attack `used` flag, `TurnCtx.UsedOpportunityAttack`, and
moving `Dispel` above `OnTurnEnd`). That approach followed the 2014 "since your last turn"
rule, under which an opportunity attack on an enemy's turn kept Rage going. Under 5.2.1
it doesn't.

### Decisions

- **`OnEvent` is a general passive observer, not a reaction.** `hooks.Reaction` is a
  player-chosen D&D reaction: `collectReactions` offers it to the controller, it is gated by
  `rules.CanReact` (reaction unspent, positions) and costs `CostReaction`. Rage maintenance
  must be invisible and free, so it gets its own hook.
- **`hooks` imports `events`.** `events` imports only `types`, so there is no cycle. The
  handler receives the event itself and type-switches on it.
- **Dispatched from `state.Reduce` to every actor.** After an event's own reducer runs,
  every actor's `OnEvent` features see it and filter by owner. That's fine at the current
  actor counts. Revisit if there are hundreds of actors with observers.
- **Dispatch order is deterministic.** `State.Actors` is a map, so dispatch sorts actor IDs
  ascending, then walks each actor's features in feature-list order. The reducer's own
  follow-ups come first, then each observer's follow-ups in dispatch order.
- **Handlers are reducer code.** They may change state the feature owns and return
  follow-up events. They never roll, prompt or route intents. This keeps the Phase 5 rule
  that events never trigger resolver calls.
- **An observed event is an instruction that was processed, not proof it changed
  anything.** Reducers can do nothing without reporting it (unknown actor, item not in
  inventory). A handler whose decision depends on the outcome reads the resulting state
  through `EventOwner`. Equip events are the exception: `EquipItem.Item` /
  `UnequipItem.Item` is the item the resolver validated against the inventory, so
  `Raging` trusts it for the Heavy armor check.
- **Activation checks the turn budget, and only available options are offered.**
  `ResolveActivateIntent` emits `TurnBudgetSpent` today without checking the budget, so
  Rage and Second Wind can already be activated twice in one turn. The resolver rejects
  an activation whose cost isn't available. The snapshot lists an `Activatable` only if
  it passes both the budget check and `CanActivate`, so unavailable options are hidden,
  not shown and then failed.
- **A mode transition starts a new turn.** `StartCombat` and `StartExploration` set a new
  order but emit no `TurnStarted`, so a raging actor who goes first carries `extended`
  over from the previous mode. Both now apply `TurnStarted` for the first actor in the new
  order. The interrupted turn gets no `TurnEnded` and no `Dispel`.
- **Resource pools stay authoritative.** The feature that consumes a resource decrements
  the actor's pool directly when it spends it (Tactical Mind in `AfterRoll`), and doesn't
  defer the spend to an event. Resource pools are not "shared world state" in the
  events-only sense, even when several features share one pool.
- **Any attack roll counts as "an attack roll against an enemy" for now.** Hostility needs
  a rework first.
- **An attack whose resolution errors doesn't count.** Only applied events reach `OnEvent`,
  so an action whose events were dropped never extends Rage.
- **Extension resets at turn start, not turn end.** `Raging` clears `extended` on the
  owner's `TurnStarted`. Anything that happens on other actors' turns (such as an
  opportunity attack) is cleared before it could count. `NewRaging` starts with
  `extended = true`, so Rage survives the turn it's activated.
- **The Bonus Action extension is `Raging` being `Activatable`.** It costs no `ResourceRage`.
  `Rage.CanActivate` refuses while the actor already has `EffectRaging`, so only one of
  the two is ever offered.
- **Out of scope:**
  - Conditions cleanup alongside `OnKill` and death saves. (Incapacitated and death ending
    Rage were first listed here; `EffectIncapacitated` turned out to exist, so Step 8 does
    both.)
  - The 10-minute cap and the `Effect.Ticks` defect (Foundations defect row 73).
  - Rage damage applying only to Strength attacks.
  - Forced saves extending Rage. `events.SavingThrow` has no source actor, and a raging
    barbarian can't cast spells, so nothing can trigger it yet.

---

## Step 1 — `hooks/interfaces.go`, `hooks/ctx.go`, `state/reduce.go`: the `OnEvent` hook ✅ Done

```go
type OnEvent interface {
	Feature
	OnEvent(ctx *EventCtx) []events.Event
}

type EventCtx struct {
	Event events.Event
	Owner EventOwner
}
```

`EventOwner` is a small interface over the owning actor: `types.ActorIdentity` plus what
Step 2 needs (`HasEffect`, and a query for whether the equipped armor is Heavy). Add
methods only when a handler needs them.

- Rename the current switch in `state.Reduce` to `reduceEvent`. `Reduce` calls it, then
  calls `OnEvent` on every actor's features (`hooks.Of[hooks.OnEvent](a.Hooks())`) and
  appends what they return to the reducer's follow-ups. `game.Apply` already prepends
  follow-ups (`game/apply.go:19`), so they apply before the rest of the queue.
- Actors are visited in ascending `ActorID` order (sort the keys of `State.Actors`), and
  features in feature-list order. The returned slice is the reducer's follow-ups, then
  the observers' follow-ups in that order.
- The rules go in the hook's doc comment: no rolls, no prompts, no intents; change only
  owned state; return events. The event is an instruction that was processed, not
  proof that state changed, so read the resulting state when the outcome matters.

Tests (`state`): a stub `OnEvent` feature sees each applied event once; its returned events
are returned from `Reduce`; a feature on another actor also sees the event. With observers
on several actors and a reducer that has its own follow-ups (`ExpireEffect` of
`EffectConcentrating` → `DispelEffects`, `state/reduce_effect.go:87`), the returned sequence is the reducer's follow-ups,
then the observers' in ascending actor-ID order. Run that test repeatedly (`-count`) so
any map-order dependence shows up.

## Step 2 — `feature/effects/raging.go`: Rage upkeep through `OnEvent` ✅ Done

- Replace the saved `targeted`/`attacked` with one saved `extended bool`. `NewRaging` sets
  it to `true`. Saved params win on load, so a save mid-turn keeps the current value.
- `OnEvent` handles:
  - `TurnStarted` with `ActorID == owner`: `extended = false`.
  - `Attack` with `AttackerID == owner`: `extended = true`.
  - `EquipItem` with `TargetID == owner` when `items.AsArmor(ev.Item)` is Heavy
    (`types.ArmorCategoryHeavy`): return `ExpireEffect{TargetID: owner, SpawnedFeatureID: f.id, Reason: "donned heavy armor"}`.
- `Dispel` returns a result when `!extended`, reason "rage not extended".

`EquipItem` and `UnequipItem` carry the item itself (`Item types.Item`) instead of
`ItemID`, so any observer can inspect what was equipped without another lookup. The
resolver fills it from the inventory item it validated (for a swap, the currently
equipped item). Reducers still equip and unequip by `ev.Item.ID()` from the actor's own
inventory, and do nothing for a nil item. `items.AsArmor` / `items.AsWeapon` return the
item as `items.Armor` / `items.Weapon`. `EventOwner` stays `types.ActorIdentity`.

Tests (`effects`): each `OnEvent` case above, `Dispel` with `extended` true and false, and a
`ToParams` round trip of `extended`.

## Step 3 — `feature/effects/raging.go`, `feature/class/rage.go`, `hooks/ctx.go`: Bonus Action extension ✅ Done

As built:

- `ActivationCtx.Actor` is `hooks.ActivationActor` (`types.Classer` + `HasEffect` +
  `EquippedArmor`); `resolve.Activator` embeds it and adds `HasAnyEffect` for the
  budget queries.
- The cost check is `rules.CanPay(actor, cost)`, mapping Action / Bonus Action /
  Reaction / Attack to the existing `Has*` queries; free and unset costs always pass.
- `resolve.CanActivate(actor, a)` takes no `Ctx`: it neither rolls nor prompts, so
  it needs no RNG or controller. It checks `ActivationSpec(actor).Cost`, then the
  feature's `CanActivate`, both with the same `ActivationCtx` the resolver builds.
- `Raging.CanActivate` also refuses while `extended` is already true, so Extend Rage
  isn't offered on the turn Rage starts or after an attack.
- `testutil.MockEffectManager.Has` is nil-safe, so a bare `testutil.Actor` has no
  effects, as `Effects()` already assumed.

Planned:

- `Raging` implements `hooks.Activatable`:
  - `ActivationSpec`: "Extend Rage", self-target, `CostBonusAction`.
  - `CanActivate`: no resource check.
  - `Activate`: returns only the cost.
  - `Use`: sets `extended = true`. `Use` runs from `reduceActivateFeature`, so the
    extension goes through the normal activate path.
- `ActivationCtx.Actor` gains `HasEffect(types.EffectType) bool` (`state.Actor` has it at
  `state/actor.go:78`). Widen the field's interface and the resolver's `Activator`.
- `Rage.CanActivate` returns an error when the actor already has `EffectRaging`, and when
  the actor wears Heavy armor.
- **Budget check (`resolve/activate.go`).** Before calling `Activate`, the resolver checks
  the spec's cost against the turn budget with the existing `rules` queries
  (`HasAction`, `HasBonusAct`, `HasReaction`, `rules/rules.go:225`). If the cost isn't
  available it returns an error and emits nothing. Put the check in a small helper,
  `resolve.CanActivate(ctx, actor, a) error` (budget, then the feature's `CanActivate`),
  that builds the same `ActivationCtx` the resolver does.
- **Snapshot filtering (`game/snapshot.go:170`).** List an `Activatable` only when
  `resolve.CanActivate` returns nil. The UI then never shows Rage and Extend Rage
  together, and never shows an option the budget can't pay for.

Tests:
- Activating Raging spends a Bonus Action, not `ResourceRage`, and sets `extended`.
- With the Bonus Action already spent, activating Raging returns an error, emits no
  events, and leaves `extended` false.
- Rage can't be activated while raging or in Heavy armor.
- A second Bonus Action activation in the same turn (for example Second Wind twice) is
  rejected.
- Snapshot: while raging, only Extend Rage is listed; after the Bonus Action is spent,
  neither is.

## Step 4 — `resolve/turn.go`, `intent/intents.go`, `game/server.go`, `controller/controller.go`: remove server-built turn flags ✅ Done

As built, beyond the list below:

- `resolve.TurnEnder` gains `TurnBudget()`.
- `AdvanceTurn` no longer rebuilds the previous actor's `controller.TurnCtx`; that only
  existed to clear `LastTargeterID`. Its two tests and the `Targeted` tracking tests are
  deleted, along with the `newArmedModeGame` helper only they used.
- `events.Targeted` stays: the attack and spell resolvers still emit it.
- The old `newEndTurnIntent` rewrite also forced `TargetActorID` to the current actor.
  That guarantee is kept by `endTurnFor(actor, emitted)` in both turn loops, which
  replaces any `IntentEndTurn` with `IntentEndTurn{TargetActorID: actor}`.
  `TestTurnLoops_EndTurnPinnedToCurrentActor` covers combat and exploration.
- New `testutil.StubDispel` records the `TurnCtx` it receives;
  `TestResolveEndTurnIntent_TurnCtxFromBudget` uses it.

Planned:

- `ResolveEndTurnIntent` builds `TurnCtx` from `actor.TurnBudget()`, the same way
  `ResolveActivateIntent` does (`UsedAttack`, `UsedMovement`). `TurnEnderLookup` gains
  `TurnBudget()` if it doesn't have it.
- Delete `IntentEndTurn.Attacked/Targeted/Moved`, `Server.newEndTurnIntent` and its call
  sites, `controller.TurnCtx.LastTargeterID`, the `events.Targeted` bookkeeping in
  `runCombatTurn` / `runExplorationTurn`, and `hooks.TurnCtx.WasTargeted`.
- The `OnTurnEnd` / `Dispel` order in `ResolveEndTurnIntent` stays as it is.

Tests: update `resolve/turn_test.go` and the server tests that build `IntentEndTurn` with
flags.

## Step 5 — `game/combat.go`, `game/exploration.go`, `game/server.go`: mode transitions start a turn ✅ Done

As built:

- Loading never calls `StartCombat` / `StartExploration` (mode and order restore from
  `Game` params), so the new `TurnStarted` only fires on a new game or a mode change.
- `TestModeStart_StartsFirstActorsTurn` (`game/mode_test.go`) spends both actors'
  Bonus Action, starts each mode, and checks only the first actor's budget resets.
- `TestRunExplorationTurn_AttackStartsCombat` now queues only the attack and fails on
  a timeout if the exploration loop keeps running.
- `NewGame` with no `Sink` panics on the first trace emit (`MultiSink` holds a nil
  sink). `save_test.go`'s `setupCombatGame` now passes `trace.NopSink{}`, since
  `StartCombat` emits. `NewGame` itself is unchanged.

Planned:

- `StartCombat` and `StartExploration` apply `TurnStarted` for the first actor in the new
  order (`TurnNumber: 1` in combat), through `g.Apply`, so observers and the turn-budget
  reset see it.
- `runExplorationTurn` returns after `StartCombat`, so the outer loop runs the first
  combat turn. Today it keeps looping with the exploration actor while the game is
  already in combat mode.
- The interrupted exploration turn gets no `TurnEnded`, so no `Dispel` runs for it.

Tests (`game`): `StartCombat` and `StartExploration` emit `TurnStarted` for the first
actor and reset that actor's budget; an `Attack` during exploration hands control to the
first combat actor.

## Step 6 — `resolve` and `game` scenario tests: Rage end to end ✅ Done

As built:

- `resolve/rage_scenario_test.go`: `TestRageScenario_Maintenance`,
  `TestRageScenario_OpportunityAttackDoesNotExtend`, `TestRageScenario_ArmorWhileRaging`
  (Heavy ends Rage, Light keeps it). Turns start with an explicit `TurnStarted`. The Bonus
  Action extension, with and without a Bonus Action left, is covered in `activate_test.go`
  (Step 3).
- `game/rage_scenario_test.go`: `TestRageScenario_ExplorationToCombat`, through
  `runExplorationTurn` and `AdvanceTurn`.
- `adapters/save`: `TestRestoreKeepsRageExtension` (`extended` true and false). It exposed
  that saving failed for any actor with an effect, and for any actor with armor in the
  inventory: `encoding/json` can't write `types.Tags`. This dated back to `ba27094`. Fixed
  in this step:
  - Every tag type is a string type whose value is its key, and `String()` returns it.
    `ItemCategory`, `WeaponCategory`, `WeaponMastery` and `ArmorCategory` moved off
    `iota` (`tag.item.category.*`, `tag.weapon.category.*`, `tag.weapon.mastery.*`,
    `tag.armor.category.*`); `Skill` and `SavingThrowProficiency` return their keys.
    `TagFromString` covers every constant through `tagsByKey`, guarded by a test that
    parses the package source.
  - The save adapter writes tags as key lists (`effectEntry`, `itemTemplateEntry`) and
    rebuilds them with `TagFromString`; an unknown key fails `Reconstruct`. The domain
    has no save-specific code.
  - `ApplyParams` gained a `HintItemTemplate` case, and `WeaponItem` gained the `"spec"`
    param armor already had, so a homebrew weapon or armor loads as saved rather than as
    its registry template.
  - The UI shows raw keys for item categories until display names (`Name()`) are added.

Planned:

Using the Phase 3 driver and a `dummies` Barbarian:

- Rage, end turn without attacking: Rage is still active.
- Next turn, attack, end turn: Rage is still active.
- Next turn, no attack, end turn: Rage expires.
- Rage, end turn, opportunity attack on an enemy's turn, own turn without attacking, end
  turn: Rage expires.
- Bonus Action extension instead of an attack keeps Rage, and `ResourceRage.Used` doesn't
  change.
- With the Bonus Action already spent, the extension is rejected and Rage expires at the
  end of the turn.
- Equipping Heavy armor while raging expires Rage right away.
- Save and reconstruct mid-rage after the extension (`extended == true`): the next end of
  turn keeps Rage, same as without the save.
- Save and reconstruct mid-rage before any extension (`extended == false`): the next end
  of turn expires Rage, same as without the save.
- Exploration to combat (`game`): a raging Barbarian attacks during exploration, which
  starts combat. When the Barbarian's first combat turn starts, `extended` is false. A
  turn without an attack ends Rage, and a turn with one keeps it.

## Step 7 — docs ✅ Done

As built, beyond the list below:

- README Invariant 1 is retitled "Every Piece of State Has One Mutation Path". The Feature
  Instance Data invariant, the Features section, the Domain Event payload rule and the
  Hooks section now match it.
- `pkg-controller.md` (no `LastTargeterID`), `pkg-events-intent.md` (`IntentEndTurn`,
  `EquipItem.Item`, `Targeted`), `pkg-items.md` (`AsArmor` / `AsWeapon`, `"spec"`),
  `pkg-types.md` (tag keys, `TagFromString`) and `pkg-save.md` (tag conversion) are
  updated too.
- `v3-foundations.md` gains defect rows for the activation budget and `types.Tags` saving.

Planned:

- `docs/README.md`: rewrite Invariant 1 with the owned-state rules:
  - Shared world state (HP, position, effect and feature lists, equipment, XP) changes
    only through events and reducers.
  - State owned by one feature changes through the owner's pointer, including from
    `OnEvent`.
  - Resources are spent by the consuming feature, directly through the actor's pool, at
    the moment they're used, so the pool is always authoritative. Tactical Mind
    decrementing `ResourceSecondWind` in `AfterRoll` is the rule, not an exception: a
    later roll or prompt in the same action already sees the spend. Second Wind's spend
    through `Use` from `reduceActivateFeature` follows the same rule. The only cost is the
    accepted limitation in Foundations Decisions: an error later in resolution drops
    the events but keeps the spend.
- `docs/README.md` Invariant 5 ("Events contain IDs and values — never full objects"):
  add the carve-out that an event may carry a domain object the resolver already
  validated, for observers to read (`EquipItem.Item`, `UnequipItem.Item`). Reducers still
  change state through the actor by ID.
- `v3-foundations.md`: update the Phase 4 roadmap row and defect row 74; fix "Action Surge
  owns `used/uses`" (it uses the actor's `ResourceActionSurge` pool).
- `pkg-hooks.md` (`OnEvent`, the handler rules, the processed-not-proof contract),
  `pkg-feature.md` (Raging), `pkg-state.md` (`Reduce` dispatch and its order),
  `pkg-resolve.md` (activation budget check, `resolve.CanActivate`), `pkg-game.md`
  (removed turn flags, snapshot filtering, `TurnStarted` on mode transitions).

## Step 8 — Concentration on `OnEvent` ✅ Done

Found while planning:

- Casting never starts concentration: `ResolveCastIntent` never allocates a
  `CastInstanceID` or applies `EffectConcentrating`, no spell spec sets `Concentration`,
  and spell effects are stubs. Concentration exists only when applied directly (tests).
- `Concentrating.castInstanceID` was set only from `FeatureParams`, which nothing passed,
  so it was 0 while its effect held the spell's ID. A failed concentration save then
  emitted `DispelEffects{0}`, which expires every effect that didn't come from a spell, on
  every actor.
- `EffectIncapacitated` exists (Hideous Laughter applies it), so Rage can end on it too.

As built:

- `EventOwner` gains `HasEffect`.
- `ownerIncapacitated(ctx)` in `feature/effects/utils.go` reports the owner's
  `ActorDied`, or an `ApplyEffect` on the owner of any effect in
  `rules.ActionBlockingEffects` that the owner now has (checked on the owner, since the
  event alone isn't proof). It returns the reason ("died" / "incapacitated"). It isn't in
  an `incapacitated.go`: that name is left for an Incapacitated feature, which `OnKill`
  and death saves (`OnTurnStart`) will need.
- `rules.ActionBlockingEffects` gains `EffectPetrified`, so it lists Incapacitated and
  every condition that includes it (Paralyzed, Petrified, Stunned, Unconscious).
- `Concentrating` implements `OnEvent` with it, returning
  `ExpireEffect{EffectConcentrating, CastInstanceID}`. `Raging` uses it to return
  `ExpireEffect{SpawnedFeatureID}`.
- `feature.Ctx` gains `CastInstanceID`; `reduceApplyEffect` passes
  `ev.CastInstanceID`. `NewConcentrating` sets its field from it, and the param's
  `Default` is now the field, so a missing param keeps it and a saved one wins. The
  field stays: a voluntary drop (Concentrating as an activatable) will need it.
- `reduceDispelEffects` does nothing for cast ID 0.
- The concentration save after damage rolls, so it stays in `resolve/utils.go`.

Tests:
- `effects` (`utils_test.go`, `concentrating_test.go`): `TestOwnerIncapacitated` (each
  `ActionBlockingEffects` entry ends it; Prone and an Incapacitated event the owner
  doesn't have don't), `TestRaging_OnEvent_Incapacitated`, `TestConcentrating_OnEvent`,
  `TestConcentrating_CastInstanceIDFromCtx` (ctx, saved param wins, save keeps it).
- `state`: `TestConcentrationEnds` — death, Incapacitated, Stunned and a failed save each end
  concentration and the cast's effects and keep effects from no cast;
  `TestReduceDispelEffects_NoCastIsNoop`. With the ctx and guard fixes reverted, all
  of them fail.

Out of scope:
- A second concentration spell ending the first. Needs casting to start concentration
  first; plan it with spell effects.
- Dropping concentration voluntarily (Concentrating as an `Activatable`).

---

## Critical Files

| Step | File | Change |
|------|------|--------|
| 1 | `internal/domain/hooks/interfaces.go`, `ctx.go` | `OnEvent`, `EventCtx`, `EventOwner` |
| 1 | `internal/domain/state/reduce.go` | `reduceEvent` + `OnEvent` dispatch in actor-ID order |
| 2, 3 | `internal/domain/feature/effects/raging.go` | `extended`, `OnEvent`, `Activatable` |
| 3 | `internal/domain/feature/class/rage.go` | refuse while raging or in Heavy armor |
| 3 | `internal/domain/hooks/ctx.go`, `internal/domain/resolve/resolve.go` | `HasEffect` on the activation actor |
| 3 | `internal/domain/resolve/activate.go`, `internal/domain/rules/rules.go` | budget check (`rules.CanPay`); `resolve.CanActivate` helper |
| 3 | `internal/game/snapshot.go` | list only available activations |
| 4 | `internal/domain/resolve/turn.go`, `internal/domain/intent/intents.go` | `TurnCtx` from `TurnBudget()`; drop intent flags |
| 4 | `internal/game/server.go`, `internal/domain/controller/controller.go` | drop `newEndTurnIntent`, `LastTargeterID` |
| 5 | `internal/game/combat.go`, `exploration.go`, `server.go` | `TurnStarted` on mode transitions; exploration turn returns on combat start |
| 6 | `internal/domain/types/tags.go`, `items.go`, `skill.go`, `stats.go`, `param.go` | tag types are string keys; `TagFromString` covers all; `HintItemTemplate` |
| 6 | `internal/adapters/save/save.go`, `internal/domain/items/weapon.go` | tags saved as keys; weapon `"spec"` |
| 8 | `internal/domain/feature/effects/utils.go`, `concentrating.go`, `raging.go` | `ownerIncapacitated`; Concentrating `OnEvent`; Rage ends on death / Incapacitated |
| 8 | `internal/domain/rules/rules.go` | `EffectPetrified` in `ActionBlockingEffects` |
| 8 | `internal/domain/feature/registry.go`, `internal/domain/state/reduce_effect.go`, `internal/domain/hooks/ctx.go` | `Ctx.CastInstanceID`; `DispelEffects{0}` guard; `EventOwner.HasEffect` |
| 7 | `docs/README.md`, `docs/plans/v3-foundations.md`, `docs/pkg-*.md` | owned-state rules |

## Verification

- `make test` passes after every step.
- `make build` compiles clean.
- Manual smoke test: start `spsq` with a Barbarian. Rage and end the turn without
  attacking: Rage stays. Next turn, attack: Rage stays. Next turn, do nothing: Rage ends.
  Rage again and use the extend option on the next turn: Rage stays and no Rage use is
  spent. Save mid-rage, restart with `--load`, and confirm the same outcome.
