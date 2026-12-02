# v3 Foundations

## Context

v3 is a **refactor of v2, not a rewrite**. The execution model stays: intent → resolve →
events → reduce, hooks as interfaces + context structs, features = behavior, effects =
lifecycle, prompts inside resolution, saving only at action boundaries, reaction events
prepended to the processing stack. Save/load is implemented and enabled, and `ToParams`
stays the single persistence mechanism for actors, features, items and `Game`. v3 fixes
defects inside feature construction and restore, and moves content definitions to data.
Everything else (`world`, `procedural`, `dice`, `trace`, `faction`, `targeting`, `rules`,
most of `controller`, the UI) is untouched except at call sites.

**Policy: v2 save compatibility is not a goal.** If a v3 change makes old saves load
wrong, bump `savedata.CurrentVersion` instead of writing a migration.

### Decisions already made

- **Localized state, not a single central state.** State lives as close to its only user as
  possible. A feature that is the sole reader/writer of something owns it (`Raging` owns
  `extended`). State shared by more than one feature moves up to the actor as a resource
  pool (Second Wind and Tactical Mind share `ResourceSecondWind`; Action Surge uses the
  actor's `ResourceActionSurge` pool). Turn-scoped values reach hooks as fields on
  `hooks.TurnCtx`, filled from existing state (`TurnBudget`). Add fields when a feature
  needs them, not ahead of time. Owned state is mutated directly through the owner's
  pointer, and pools are spent by the consuming feature when used, so availability is
  always authoritative. Shared world state (HP, position, an actor's effect and feature
  lists, equipment, XP) still changes only through events and reducers. README
  Invariant 1 was rewritten with these rules in Phase 4.
- **Content definitions load at runtime from disk** (Phase 6), validated at startup.
- **One generic spell-reaction feature per actor** (Phase 6 Step 0), like Opportunity
  Attack. It holds no spell key: it offers the actor's prepared spells that cost a
  reaction and match the trigger, and the reaction intent carries the chosen spell. So
  adding a reaction spell to the content needs no new feature. Version-1 saves that
  hold one instance per spell keep the first instance's ID and drop the rest on load;
  the save version stays 1.
- **Events are instructions.** A reaction's events apply, as a nested operation, before
  the triggering action's follow-ups. The README glossary says so ("Event — instruction").
  `events.Negate` was deleted in Phase 5: a reaction changes an outcome by changing state
  before the follow-up resolves.
- **Resolution and interruption (Phase 5).**
  - Events stay reducer-only instructions and never trigger resolver calls. A resolver
    returns a `Result{Events, Next}`: events to apply now and **follow-up intents** in
    `Next`, resolved later through `Route` like any intent. There is no separate
    continuation type and no `resolve.Continue`. Every applied event is offered as a
    reaction window; the controllers decide whether it opens one for their actor.
  - Any action with an interruption point is split into stages at that point, and nothing
    after the split is rolled, prompted or queued until the window closes. Attack splits
    into attack → attack roll (`IntentAttack` → `IntentAttackRoll`); cast splits into
    cast → effect (5b). New interruptible actions follow the same pattern.
  - `game.Apply` drives operations depth-first; the call stack is the operation frame. It
    reduces a result's events, opens their windows and resolves each chosen reaction as a
    nested operation, then applies the follow-ups as nested operations. Resolvers never
    call `game`.
  - Each operation has an explicit `OperationID`, carried on `events.Attack`, and an
    interruption targets that operation.
  - Committed stays committed. Interrupting stops future stages; it never removes events
    already applied. No dropping queued events by action ID.
  - Follow-ups re-check through the normal actor lookups, like any resolver: a reaction
    may have killed or moved an actor.
  - Prompts stay synchronous. Saving waits until the outer action and all nested reactions
    finish (Phase 1 Step 6).
  - Resource costs keep the "spend close to the consumer" rule. There's no general
    reservation system.
- **Spend resources as close to the consumer as possible.** Roll hooks such as Tactical
  Mind spend directly when they fire. **Known, accepted limitation:** if resolution returns
  an error after a roll hook has spent, the spend stays and the action's events are dropped.
  Revisit only if it shows up in practice.

### v2 defects that motivate the order

| Defect | Where | Fixed in |
|---|---|---|
| Factory returns one shared `spec.base` instance; every actor's Rage is the same pointer | `feature/class/register.go:52`, `feature/species/register.go:41` | Phase 1, Step 1 ✅ |
| Class grants never pass a class key; Second Wind / Tactical Mind default to bogus `"class.SecondWind"` / `"class.TacticalMind"`, so `ClassLevel()` returns 0 | `state/reduce_progression.go:57`, feature `ToParams` defaults | Phase 1, Step 2 ✅ |
| `reduceClassLevelGained` never initializes the class's `Resources`, so a Fighter who levels into the class has no Second Wind pool | `state/reduce_progression.go` | Phase 1, Step 3 ✅ |
| Load relied on rerunning grants because stateless features and equipment weren't saved or restored | `state/actor_factory.go`, `state/actor.go`, `adapters/save/save.go` | Phase 1, Step 4 ✅ |
| Game RNG state not saved (only the seed), so dice restart from the seed after load | `rand/rand.go`, `game/game.go` | Phase 1, Step 5 ✅ |
| `CommandSave` runs on the `eventLoop` goroutine and reads live state mid-`processEvents` | `game/server.go` | Phase 1, Step 6 ✅ |
| Actor forwards 22 hook accessors; `testutil` mirrors them (16 + 19) | `state/actor.go`, `testutil/actor.go`, `testutil/managers.go` | Phase 2 ✅ |
| `RecklessAttack.Use` took `hooks.UseCtx` by value, so Reckless Attack never implemented `Activatable` and was never offered | `feature/class/recklessAttack.go` | Phase 2, Step 3 ✅ (found by the compile-time assertion) |
| `ResolveActivateIntent` left `ActivationCtx.Turn` nil, so activating Reckless Attack panicked in `CanActivate` | `resolve/activate.go` | Phase 2 ✅ (`Activator` gains `TurnBudget()` and `Movement()`; `Turn` filled from the budget) |
| `ResolveActivateIntent` dropped `IntentEffect.Duration`, so every activated effect, Rage included, expired at the first end-of-turn tick | `resolve/activate.go`, `intent/intents.go` | Phase 2 ✅ (`Duration` is `types.Duration` and passed through; Rage is `DurationIndefinite` and ends only through `Dispel`; Action Surge and Reckless Attack are `DurationInstaneous`) |
| `reduceApplyEffect` never sets `Effect.Ticks` from `Duration.Ticks()`, so any duration other than Indefinite expires at the first `TickEffects`. Latent: nothing applies a 1-minute or longer effect yet | `state/reduce_effect.go`, `types/effect.go` | Not scheduled; fix before the first timed spell effect |
| `Raging.targeted/attacked` saved but never written; `Dispel` reads server-built flags + unsaved `LastTargeterID` | `feature/effects/raging.go`, `game/server.go:373` | Phase 4 ✅ (`Raging` owns a saved `extended` flag maintained through `OnEvent`; server-built turn flags and `LastTargeterID` removed) |
| Activation never checked the turn budget, so Rage or Second Wind could be activated twice in one turn | `resolve/activate.go` | Phase 4 ✅ (`resolve.CanActivate`: `rules.CanPay`, then the feature's `CanActivate`; the snapshot lists only what passes) |
| `Concentrating.castInstanceID` set only from `FeatureParams`, so it was 0; a failed concentration save then emitted `DispelEffects{0}`, expiring every non-spell effect on every actor. Latent: casting never starts concentration | `feature/effects/concentrating.go`, `state/reduce_effect.go` | Phase 4, Step 8 ✅ (`feature.Ctx.CastInstanceID`; `DispelEffects{0}` does nothing) |
| Groups lost on load: JSON gives `[]any`, which `HintGroups` rejects, so nothing is hostile and combat ends at the first `checkTransition` (found in the Phase 4 smoke test) | `adapters/save/save.go` | Phase 4 ✅ (`entryToParams` converts `groups`; an unknown group is a load error) |
| `types.Tags` can't be written by `encoding/json`, so saving any actor with an effect or with armor failed; item templates were saved but never loaded | `adapters/save/save.go`, `types/param.go` | Phase 4 ✅ (the save adapter writes tags as keys; every tag round-trips through `String()` / `TagFromString`; `HintItemTemplate` loads saved weapon and armor templates) |
| Tactical Mind spends inside `AfterRoll`; an error later in resolution drops the events but keeps the spend | `feature/class/tactical_mind.go`, `game/server.go` (`if err != nil { continue }`) | Accepted limitation (see Decisions) |
| Hit-dependent hooks and prompts run inside `ResolveAttackIntent` before any reaction, so a reaction can't change the hit | `resolve/attack.go`, `resolve/utils.go` | Phase 5 ✅ (`IntentAttack` rolls and returns the window; `IntentAttackRoll` re-checks the roll against current AC and runs `OnHit` and damage) |

---

## Roadmap

Each phase ends with `make test` green and gets its own detailed plan once the previous
phase lands. Only Phase 1 is detailed below.

| Phase | Review point | Goal | Exit criteria |
|---|---|---|---|
| 1 ✅ | 1 (structure), 2 | Fix feature construction (fresh instances, class key, level-up resources); save every feature and equipment so loading needs no special path; persist RNG state; save on the simulation thread | Two actors have independent feature instances; save → load → next action behaves identically, including RNG |
| 2 ✅ | 3 | Resolver gets hooks by type with `hooks.Of` over one `Hooks()` accessor, not actor forwarding methods. See [v3-phase2-hooks.md](v3-phase2-hooks.md) | Adding a hook touches the hook interface, the implementing feature and the dispatch site |
| 3 ✅ | 6 | Tests build small real states via factories; trim `testutil.Actor` / mock managers to what's still needed. See [v3-phase3-test-factories.md](v3-phase3-test-factories.md) | Resolver tests for attack/activate/reaction use `state.Factory`; mock actor no longer mirrors hook accessors |
| 4 ✅ | 5 | Owned-state rules written down and applied: spend close to the consumer; one mutation path per piece of state. Rage maintenance per SRD 5.2.1 through a general `OnEvent` observer hook dispatched from `state.Reduce`; `Raging` owns a saved `extended` flag; Heavy armor ends Rage; Bonus Action extension; activation checks the turn budget and the snapshot lists only available activations; server-built turn flags removed; mode transitions start a turn. See [v3-phase4-owned-state.md](v3-phase4-owned-state.md), which superseded the earlier Opportunity Attack `used` flag approach (that followed the 2014 rule). Concentration and Rage end on the owner's death or Incapacitated through `OnEvent` (Step 8) | Rage lasts through the turn it starts on, is extended by an attack roll or a Bonus Action on later turns, and ends otherwise; an opportunity attack on an enemy's turn doesn't extend it; Heavy armor ends it at once; same results after save/load mid-rage; README Invariant 1 rewritten |
| 5 ✅ | 4 | Staged resolution, proven with Shield (see Decisions → Resolution and interruption). The design must also cover Counterspell (5b), which exercises nesting and interruption harder than attacks do. `ResolveAttackIntent` rolls and decides the hit, then returns `events.Attack` (the attack's window) plus an `IntentAttackRoll` follow-up instead of running hit-dependent hooks. `OnHit` moves out of `rollAttack()`. After reactions apply, `game.Apply` routes the follow-up to `ResolveAttackRollIntent`, which re-checks the **original** roll against current defenses. Only a hit that stands runs `OnHit`, the damage hooks, the concentration check and their consequences. Shield applies `Shielded`, whose feature adds +5 through `ModifyAC` until the start of the defender's next turn; it changes defenses and doesn't negate. Spell attacks follow the same split (`IntentSpellAttack`). Every applied event is offered as a window; the specific triggers are `TriggerHitByAttack` (Shield), `TriggerLeavesReach` (Opportunity Attack) and `TriggerTookDamage`. README glossary fixed. Nested reaction UI is out of scope. See [v3-phase5-staged-resolution.md](v3-phase5-staged-resolution.md) | Shield prevents hit-dependent hooks and damage without rerolling the attack (total below AC+5); the hit stands when the total ≥ AC+5 or Shield is declined; no prompt from the prevented damage or concentration work fires for a hit Shield turned into a miss (a Lucky prompt on the attack roll itself, before the window, is still allowed); Shield's AC bonus applies to later attacks until the defender's next turn; the window opens once per attack |
| 5b | 4 | Counterspell on the Phase 5 operation stack. Needs Wizard progression and spell content up to level 5 first. Beginning a cast opens a casting reaction window before spell effects run. Counterspell resolves as a nested cast and forces the target caster's CON save; on a failure the targeted cast is interrupted and its effects never run. Counterspell can target Counterspell. An interrupted Counterspell never forces its save. Split `ResolveCastIntent`: the first stage returns `TurnBudgetSpent` and `SpellCast` plus the casting window. A follow-up intent in `Next` returns the per-target saves and effects (`resolve/spell.go`), so nothing is rolled or prompted for a countered spell. Slot timing is then just where `SpellSlotUsed` sits: in the first stage (slot lost on interrupt) or in the follow-up (slot kept). Pick the side that matches the SRD 5.2.1 text | A counterspelled cast has no effect and its action is spent; slot outcome matches the SRD 5.2.1 text; a successful save lets the cast continue; Counterspell targeting Counterspell interrupts only the identified cast; nested operations resolve before their parents |
| 6 ✅ | 1 (content) | Items, species, backgrounds, classes and spells load from validated files on disk, referencing Go mechanics by key; no Go file defines one. Resource capacity tables and other balance values that live in feature code stay in Go. Done ahead of 5b. See [v3-phase6-content-catalogs.md](v3-phase6-content-catalogs.md) | The existing supported definitions load from disk and can be corrected without a rebuild; a save that refers to content the directory does not supply fails before anything is restored |

### Proof slice (must pass before porting the rest of the catalog)

Built up across Phases 1–5. Phase 6 moved the definitions that already existed to disk
before Phase 5b; that is a change of where they live, not a port of new content. The
Counterspell item below is still outstanding, and new catalog content waits on it.

- Optional reroll accepted and declined (Lucky / Tactical Mind with scripted prompts).
- A reaction (Shield) changes a pending attack outcome without hit-dependent hooks running.
- Counterspell interrupts a cast, and Counterspell against Counterspell interrupts only the identified cast (Phase 5b).
- Second Wind and Tactical Mind share and recover `ResourceSecondWind`.
- Rage modifies damage and expires using its own saved activity.
- Save/load between actions preserves subsequent behavior, including the next dice rolls.
- Two actors with the same feature keep independent instances.

If hook discovery or event timing is still awkward after this slice, that is the evidence
for a deeper `resolve` / `game/server` redesign, scoped to those packages only.

---

## Phase 1 — Construction fixes and complete saves ✅ Done

Save and load already work end to end (`CommandSave`, `save.SaveState`, `--load` →
`save.Load` → `save.Reconstruct`, covered by `TestLoadRoundtrip_Snapshot`). `ToParams` stays
the persistence mechanism for actors, features, items and `Game`. Phase 1 fixes the defects
inside that model; it does not replace it.

## Step 1 — `internal/domain/feature/class/register.go`, `internal/domain/feature/species/register.go`: fresh instance per call ✅ Done

Replace `spec.base any` and `newFunc func() *feature.Feature` with a single
`newFunc func() feature.Feature` that returns a new zero struct (`func() feature.Feature { return &Rage{} }`).
The factory calls `spec.newFunc()`, then `ApplyParams` only if the feature is `Saveable`.
Stateless features (e.g. `UnarmoredDefense`) are valid and assign their own ID in
`newFunc`. Mirror
`feature/effects/register.go`, which already constructs a fresh value per call.
(Step 2 replaces these closures with each feature's `NewX(ctx)` constructor.)

Add `TestRegistryReturnsDistinctInstances` to `internal/domain/feature/register_test.go`:
register all class, species and effect factories, call `NewWithParams(key, nil, Ctx{OwnerID: 1})`
twice per key, and assert distinct pointers and distinct `ID()`s.

Tests pass: behavior-preserving except for removing the aliasing; the new test fails before this change.

## Step 2 — `feature/registry.go`, feature `ToParams`, `events/feature.go`, `state/reduce_*.go`: creation context carries the class key ✅ Done

- `feature.Ctx` gains `ClassKey types.ClassKey` (zero unless granted by a class) and
  `ID types.FeatureInstanceID` (the saved ID on restore, zero on a fresh grant);
  `Ctx.InstanceID()` returns `ID` or allocates a new one.
- Each feature's `NewX(ctx feature.Ctx) feature.Feature` constructor is the spec's
  `newFunc`. It sets ID, owner and class from `ctx`; the factory then calls `ApplyParams`
  if the feature is `Saveable`. Saved params therefore win on load, and `ctx` supplies
  the values on a fresh grant. Replace the `params["actorID"]` injection
  (`registry.go:61`, `reduce_effect.go:29`) with `ctx.OwnerID`.
- Fix the bogus `ToParams` defaults: `"id"`, `"class"` and `"actorID"` default to the
  field's current value (set by the constructor), so a missing param keeps the `ctx` value.
- `FeatureSpec.ID` is written on save and read back by `save.Reconstruct`;
  `applyActorParams` passes it as `Ctx.ID`, so restore allocates no throwaway IDs.
- `events.GrantFeature` and `events.ApplyEffect` gain `ClassKey types.ClassKey`. The
  existing `Params` / `FeatureParams` maps stay. `intent.IntentEffect` gets `ClassKey`;
  `Rage.Activate` sets it from `f.classKey`.
- `reduceGrantFeature` / `reduceApplyEffect` pass `feature.Ctx{OwnerID, ClassKey}`.

Test: a Fighter granted Second Wind through `ClassLevelGained` has `ClassKey() == ClassFighter`
and `ClassLevel()` > 0.

Tests pass: params still apply on top of ctx; saved games keep their stored class value.

## Step 3 — `internal/domain/state/reduce_progression.go`: grants and resources on level-up ✅ Done

Add `func grantClassLevel(a *Actor, spec class.ClassSpec, level int) []events.GrantFeature`
(typed so `NewActor` can apply grants without a type assertion; the reducer converts). It
returns `GrantFeature{ClassKey: spec.Key}` for that level's grants, and both
`reduceClassLevelGained` and `NewActor` use it. Resource handling moves here from
`actor_factory.go:118-126`:
- Create any missing pool listed in `spec.Resources` with `Used = 0`.
- Update `Uses` (capacity) for the new level. Capacity tables currently live in each
  feature's `OnRest`; move them to a per-resource capacity function keyed by `ResourceKey`
  and class level.
- **Never reset `Used` on an existing pool.** Leveling up must not replenish resources.

Tests: a Fighter who levels into the class has an initialized `ResourceSecondWind`. A
Fighter at level 1 with one Second Wind spent levels to 2, and `Used` is still 1.

Tests pass: new actors get the same resources as before; level-up gains pools it was missing.

## Step 4 — `internal/domain/state/actor_factory.go`, `internal/adapters/save/save.go`: save everything, one entry point ✅ Done

`NewActor` stays the single entry point for new and saved actors; `save.Reconstruct`
keeps calling it. A separate `RestoreActor` was tried and dropped: once every feature
and the equipment are saved, the only thing it skipped was the grants, and those
already skip what's present.

- Applying params (ApplyParams, then building effects, features, inventory and equipment
  from params) is split into `func (f *Factory) applyActorParams(a *Actor, params map[string]any) error`.
- `NewActor` = `applyActorParams` + Opportunity Attack, Unarmed Strike and its weapon
  feature, `grantClassLevel` for levels 1..n, species and background grants, proficiency.
- **Rule:** loading runs these defaults and grants too, so each must skip what's already
  present (`HasType` for features, inventory key for Unarmed Strike, existing
  proficiency effects for backgrounds). Unarmed Strike is equipped only when it was just
  added, so an actor saved with an empty weapon slot loads with an empty slot. `grantClassLevel` sets `Uses` to the level's
  capacity and never touches `Used`. Dedup is by feature type only; checking the class
  key too would need `ClassKey()` on `Feature` or the manager tracking the granting class,
  and isn't needed until a feature can legitimately be granted twice.
- **Every feature is saveable.** `feature.Feature` embeds `types.Saveable`, so a feature
  without `ToParams` is a compile error. `SaveableFeature` and `Manager.Saveables()` are
  gone. Stateless features (e.g. `UnarmoredDefense`) save `id` and `class` like any other
  and restore through the same factory path as a fresh grant, with `Ctx.ID` from Step 2.
- **Weapon and armor features are derived, not saved.** The `features` getter skips
  `FeatureWeapon` and `FeatureArmor` by type key, consistent with the item-type switch in
  `ResolveEquipIntent`. They implement an `id`-only `ToParams` to satisfy the interface.
  Saving them would not simplify load: the factory can't resolve `itemID` to the live
  item, and the equipment slots would become a second source of truth.
- Equipment goes through `equipItem(a, itemID)`, extracted from `reduceEquipItem`.
  `applyActorParams` calls it for each equipped slot after inventory is built, so both
  create and restore re-derive the weapon/armor feature and update the item's
  granted-feature reference (`SetGrantedFeature`). Derived features get new IDs on
  restore; nothing may hold a weapon or armor feature ID across an action boundary. An
  equipment ID not found in inventory leaves the slot empty.
- Fixed while here: `entryToParams` decoded equipment with lowercase `weapon`/`armor`
  keys, but `ActorEquipmentSpec` has no JSON tags, so equipment was never restored. Old
  `NewActor` masked this by re-equipping Unarmed Strike.

Tests: `TestRestoreDoesNotRerunGrants` (grants rerun on load but must change nothing): save and reconstruct a Human Fighter with one
Second Wind spent. Asserts the same saved feature IDs, `Used == 1`, exactly one
Resourceful, and an equipped weapon whose granted-feature reference points at the
re-derived weapon feature. `TestRestoreKeepsStatelessFeatures`: save and reconstruct a
Barbarian; asserts exactly one `UnarmoredDefense` with the same ID,
`ClassKey() == ClassBarbarian`, and the same `ModifyAC` hooks.
`TestRestoreKeepsEmptyWeaponSlot`: unequip Unarmed Strike, save and reconstruct; asserts
the weapon slot stays empty, no weapon feature, and Unarmed Strike still in inventory.
`TestNewActor_WithEquipment` now asserts the weapon feature and granted-feature reference;
`TestNewActor_EquipmentNotInInventory_LeavesSlotEmpty` covers a dangling equipment ID.

## Step 5 — `internal/rand/rand.go`, `internal/game/game.go`: persist RNG state ✅ Done

Before this step only `rng_seed` was saved, so the dice sequence restarted from the seed
after a load.

- `rand.Standard` keeps the `*random.PCG` alongside `src`. `MarshalState() ([]byte, error)`
  and `RestoreState([]byte) error` delegate to `PCG.MarshalBinary` / `UnmarshalBinary`.
  Both are on the `rand.RNG` interface; `Fixed` saves its index as 8 bytes.
- The state lives in the game block, not a separate `SaveFile` field: `Game.ToParams()`
  has `rng_state`, a hex string (a `[]byte` would come back from JSON as base64).
  `Get` marshals `g.rng`; `Set` restores it and skips an empty string. `NewGame` sets
  `g.rng` before applying `cfg.Params`, and both mains already pass the loaded game
  params, so `SaveState`, `server.go`, `savedata` and the mains are unchanged.
- A save without `rng_state` falls back to the seed as before.

Test: `TestSaveLoadPreservesRNG`: advance a seeded RNG, save and reconstruct, build a game
with a fresh RNG from the same seed plus the loaded params, and assert the next 10 rolls
match the original.

## Step 6 — `internal/game/server.go`: take saves on the simulation thread at action boundaries ✅ Done

Before this step `eventLoop` handled `CommandSave` on its own goroutine and read live
`s.game.state` while the turn loop could be in the middle of `processEvents`. Params and
RNG state read that way could be inconsistent.

- `Server` has `saveReqs chan CommandSave`, buffered to `saveQueueSize` (8). `eventLoop`
  forwards `CommandSave` onto it with a non-blocking send instead of saving; a full queue
  drops the request with an error event. It must never block: `eventLoop` also forwards
  the player intents a pending reaction or prompt waits on, so blocking on a save the turn
  loop won't take until the next boundary would deadlock.
- The turn loop handles saves only at action boundaries, which means one of these:
  - Before calling `ctrl.Act` for the next step: `handleSaves()` drains the queue
    without blocking.
  - While a player controller waits for its next **action** intent: `NextIntent` in
    `runCombatTurn` / `runExplorationTurn` is `nextActionIntent(actor)`, which `select`s on
    both `s.playerInputs[actor]` and `s.saveReqs`; on a save request it saves and keeps
    waiting.
- Reaction and prompt waits (`collectReactions`' `NextIntent`, `sendPrompt` / `sendReroll`)
  are **not** boundaries. They don't read `saveReqs`, so a request made during one is
  handled at the next boundary.
- The save body (ID counters, `game.ToParams` flattening, `SaveState`) is
  `func (s *Server) saveNow(path string)`, called only from the turn-loop goroutine.

Tests (`game/server_test.go`):
- `TestSaveDeferredPastPendingReaction`: request a save while Alice's OA prompt is pending;
  asserts nothing is saved until the reaction resolves, the request is still queued after
  `processEvents`, and the next boundary takes it.
- `TestRunCombatTurn_SavesBeforeAct`, `TestRunCombatTurn_SavesWhileWaitingForPlayerAction`.
- `TestEventLoop_CommandSave_QueuesForTurnLoop` (replaces `TestEventLoop_CommandSave`),
  `TestEventLoop_CommandSave_FullQueueDoesNotBlock`.

The save output is unchanged; only the thread and timing change.

## Step 7 — docs ✅ Done

- Updated `docs/README.md` "Save / Load" and "Feature Instance Data", plus `docs/pkg-save.md`,
  `docs/pkg-feature.md` and `docs/pkg-state.md`: `Feature` embeds `Saveable`,
  `Ctx{OwnerID, ClassKey, ID}` and `NewX(ctx)` constructors, resource pools via
  `grantClassLevel` / `rules.ResourceCapacity`, one `NewActor` entry point with idempotent
  defaults and grants, weapon/armor derived from equipment, RNG state persistence, saves at
  action boundaries.
- Also updated `docs/pkg-game.md` (save queue, action boundaries, `rng_state`). Removed two
  stale "What Is Missing" entries from `pkg-save.md` (load flow and inventory reconstruction
  both exist) and added the unsaved shield slot.

---

## Critical Files

| Step | File | Change |
|------|------|--------|
| 1 | `internal/domain/feature/class/register.go`, `feature/species/register.go` | fresh instance per factory call |
| 2 | `internal/domain/feature/registry.go` | `Ctx.ClassKey`, `Ctx.ID`; ctx applied before params |
| 2 | `internal/domain/feature/{class,species,effects}/*.go` | `NewX(ctx)` constructors used as `newFunc` |
| 2 | `internal/domain/state/actor.go`, `actor_factory.go`, `internal/adapters/save/save.go` | `FeatureSpec.ID` saved and passed as `Ctx.ID` |
| 2 | `internal/domain/feature/class/*.go` | fix placeholder `"class"` defaults |
| 2 | `internal/domain/events/feature.go`, `effects.go` | add `ClassKey` |
| 2 | `internal/domain/state/reduce_feature.go`, `reduce_effect.go` | pass `Ctx{OwnerID, ClassKey}` |
| 3 | `internal/domain/state/reduce_progression.go` | `grantClassLevel` (grants + resource init) |
| 4 | `internal/domain/state/actor_factory.go` | split `applyActorParams` out of `NewActor`; equip via `equipItem` |
| 4 | `internal/domain/state/reduce_item.go` | `equipItem` extracted from `reduceEquipItem` |
| 4 | `internal/domain/feature/feature.go`, `manager.go`, `actor.go` | `Feature` embeds `Saveable`; save all features except weapon/armor |
| 4 | `internal/adapters/save/save.go` | fix `Weapon`/`Armor` equipment decode keys |
| 5 | `internal/rand/rand.go`, `internal/game/game.go` | RNG `MarshalState`/`RestoreState`; `rng_state` game param |
| 6 | `internal/game/server.go` | queue `CommandSave`; `saveNow` on the turn loop |
| 7 | `docs/README.md`, `docs/pkg-{save,feature,state}.md` | document the changes |

## Verification

- `make test` passes after every step.
- `make build` compiles clean.
- New tests: distinct instances (Step 1), class key (Step 2), resources on level-up (Step 3),
  restore does not rerun grants (Step 4), RNG continues its sequence after load (Step 5), save
  deferred past a pending reaction (Step 6).
- Manual smoke test: start `spsq` with a Fighter and a Barbarian, use Second Wind once and
  Rage once, save, then restart with `--load`. Second Wind and Rage each show one use spent,
  saved features keep their IDs, and the Human has one Resourceful.
