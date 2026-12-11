# State

Package: `internal/domain/state`

## Purpose

The state package owns the authoritative in-memory representation of a game instance. Shared world state (HP, position, effect and feature lists, equipment, XP) changes only through `Reduce(state, event)` — nothing outside this package calls mutation methods on `Actor` directly. State owned by a single feature (such as `Raging.extended`) and resource pools change through the owning or consuming feature; see README Invariant 1.

---

## State Struct

`State` holds the actor map, the feature behavior registry (factory for constructing feature instances by key), the `Area *area.Area` (authoritative actor positions), an `AreaSpec types.AreaGenerationSpec` (the spec used to generate the area — stored so save/load can regenerate it deterministically from spec + seed), and the injected `trace.Sink`. Constructed via `Factory.NewState(cfg)`, which returns an error when `cfg.Area` is nil; there is no default map.

---

## Actor

`Actor` is an opaque struct. Externally it exposes read-only accessors: HP/MaxHP, IsDead, Stats, Movement (feet), TurnBudget, ProficiencyBonus, ClassLevel, XP, CR, SpellSlotsRemaining, Equipment, Inventory, EquippedWeapon/EquippedArmor, Features/Effects lists, HasFeature/HasEffect/HasAnyEffect queries, `Groups() []faction.Group` (the actor's faction memberships), and two views of its features:

- `Features() []feature.Feature` — the full feature contract (`Type`, `Name`, `ToParams`), for code inside `state`, save and anything that needs more than hooks.
- `Hooks() []hooks.Feature` — the same features, in the same order, as hook providers for `hooks.Of`. It returns a fresh slice each call, so callers never hold the manager's storage. Resolvers and `game` use this; `testutil.Actor` implements it too, because `testutil` can't import `feature`.

Mutation methods (`applyDamage`, `addFeature`, `useAction`, etc.) are unexported — only reducers inside this package can call them. This is the package's core invariant.

`Actor` implements `types.Saveable` via `ToParams()`, which covers all serializable fields (`id`, `name`, `hp`, `classes`, `features`, `effects`, `inventory`, `equipment`, `groups`, etc.). Groups are serialized as `[]types.GroupKey` strings and reconstructed via `faction.Lookup` on load. Used by `internal/adapters/save`.

The `features` param saves every feature as `feature.FeatureSpec{Type, ID, Params}`, skipping `FeatureWeapon` and `FeatureArmor` by type key: those are derived from the equipped items.

---

## Actor Construction

`Factory.NewActor(params)` is the single entry point for new and loaded actors:

1. `applyActorParams` applies `Actor.ToParams()` and builds effects, features (via the registry, with `Ctx{OwnerID, ID: spec.ID}` so saved IDs are kept), inventory and then equipment. Each equipped slot goes through `equipItem`, the helper `reduceEquipItem` also uses, which adds the weapon or armor feature and sets the item's granted-feature reference. An equipment ID not in the inventory leaves the slot empty.
2. Defaults: Opportunity Attack and Dash if missing; Unarmed Strike added to the inventory if missing, and equipped only when it was just added and the weapon slot is empty.
3. Grants: `grantClassLevel` for each class level 1..n, then species and background grants and background proficiency.

Because loading runs steps 2 and 3 too, each must skip what is already present (`HasType` for features, inventory key for Unarmed Strike, existing proficiency effects for backgrounds). Feature dedup is by type only.

`ProficiencyBonus()` sums total class levels and maps to the standard D&D proficiency table.

---

## Reducer Architecture

`Reduce(s *State, e events.Event) []events.Event` runs two passes and returns their follow-up events:

1. `reduceEvent` — a type-switch over every domain event type, delegating to a `reduceXxx` function in one of the `reduce_*.go` files.
2. `observe` — calls `OnEvent` on every actor's features (`hooks.Of[hooks.OnEvent](a.Hooks())`). Actors are visited in ascending `ActorID` order (`State.Actors` is a map, so the keys are sorted) and features in feature-list order.

The returned slice is the reducer's follow-ups first, then each observer's in dispatch order. `game.Apply` prepends them to its queue, so they apply before the rest of the batch. Observers see every event, including events about other actors, and filter by owner themselves.

The key reducers:

**`reduceApplyEffect`** — the Effect → Feature bootstrap. When an `ApplyEffect` arrives, it consults `effect.FeatureTypeKeyForEffect` to determine whether a behavior feature should be spawned alongside the effect. If so, it constructs the feature via the registry with `Ctx{OwnerID, ClassKey: ev.ClassKey, CastInstanceID: ev.CastInstanceID}`, adds it with its `EffectSrcID` linked, and adds the effect. This is how `EffectRaging → FeatureRaging` works.

**`reduceExpireEffect` / `reduceDispelEffects`** — expiring `EffectConcentrating` returns `DispelEffects{CastInstanceID}`, which returns an `ExpireEffect` for every effect from that cast on every actor. `DispelEffects` with cast ID 0 does nothing: 0 marks every effect that didn't come from a spell.

**`reduceTickEffects`** — called by the `TickEffects` event (emitted at end of turn). Calls `actor.tickEffects()` to advance durations and get expired effects, then for each expired effect removes any associated feature and the effect itself.

**`reduceActivateFeature`** — finds the feature by ID in `hooks.Of[hooks.Activatable](a.Hooks())` and calls `Use()`. This is the only place `Use()` is called; `Activate()` itself is pure.

**`reduceTurnStarted`** — resets `actionEconomy` to a zero `TurnBudget` and emits a `TurnStartedEvent` trace event.

**`reduceTurnBudgetSpent`** — dispatches to the appropriate `use*` method based on `ev.Cost` (`useAction`, `useBonusAction`, `useAttack`, `useReaction`, `useMovement`).

**`reduceMove`** — calls `s.Area.PlaceActor` (positions live on the area, not the actor).

**`reduceEquipItem`** — calls `equipItem` with `ev.Item.ID()`: looks up the item in the actor's own inventory, spawns a weapon or armor feature, sets the item's granted-feature reference, and links the item on the corresponding `ActorEquipment` field (`Weapon` or `Armor`). A nil `ev.Item`, or an item not in the inventory, does nothing. `reduceUnequipItem` mirrors it.

**`reduceGrantFeature`** — looks up the feature factory by `ev.Key`, constructs it via the registry with any supplied `ev.Params` and `Ctx{OwnerID: ev.TargetID, ClassKey: ev.ClassKey}`, and adds it to the actor. Used for level-up grants and any other unconditional feature additions.

**`reduceDealDamage`** — applies damage to the target actor. If the actor transitions from alive to dead as a result, emits `ActorDied`.

**`reduceActorDied`** — awards XP to all living actors that are hostile to the dead actor. Splits `rules.XPForCR(dead.CR())` evenly (integer division) among recipients. Emits one `XpGained` per recipient. No-op if the dead actor has CR 0 or no living hostile recipients exist.

**`reduceXpGained`** — adds the XP amount to the actor, then computes `rules.LevelForXP(newTotal) - rules.LevelForXP(oldTotal)` to determine how many levels were crossed. Emits one `GrantFeature{Key: FeatureLevelUpAvailable}` per level crossed.

**`reduceClassLevelGained`** — increments `actor.classes[ev.ClassKey].Level`, applies `ev.HPGain` to `maxHp`, looks up the class spec, and calls `grantClassLevel`. That creates any missing resource pools for the class (`Used = 0`), sets every pool's `Uses` to `rules.ResourceCapacity` for the new level without touching `Used`, and returns `GrantFeature{ClassKey}` events for the features in the matching `LevelGrant.GrantFeatures` entry. `NewActor` uses the same helper for levels 1..n.

---

## FeatureManager and EffectManager

Both are plain ordered slices with no derived indexes. The feature manager has no hook index; hooks are found with `hooks.Of` over `actor.Hooks()`. On load, features are re-added from the saved list in order, so dispatch order survives save/load. Derived weapon and armor features are re-added last.

---

## Save / Load

Designed for snapshot serialization: simple types only, keys instead of specs, per-turn state (TurnBudget) serialized as-is and reset via events at turn boundaries. See [Save & Savedata](pkg-save) for details.

---

## What Is Missing

- **`OnTurnStart` dispatch** — hooks and manager cache exist but `reduceTurnStarted` does not call them.
- **Rest mechanics** — `OnRest` hooks exist on several features but no rest intent or game-loop trigger drives them.
