# State

Package: `internal/domain/state`

## Purpose

The state package owns the authoritative in-memory representation of a game instance. All mutation flows through `Reduce(state, event)` — nothing outside this package calls mutation methods on `Actor` directly.

---

## State Struct

`State` holds the actor map, the feature behavior registry (factory for constructing feature instances by key), the `*world.World` (authoritative actor positions), a `WorldSpec types.WorldGenerationSpec` (the spec used to generate the world — stored so save/load can regenerate it deterministically from spec + seed), and the injected `trace.Sink`. Constructed via `Factory.NewState(cfg)`.

---

## Actor

`Actor` is an opaque struct. Externally it exposes read-only accessors: HP/MaxHP, IsDead, Stats, Movement (feet), TurnBudget, ProficiencyBonus, ClassLevel, XP, CR, SpellSlotsRemaining, Equipment, Inventory, EquippedWeapon/EquippedArmor, Features/Effects lists, HasFeature/HasEffect/HasAnyEffect queries, `Groups() []faction.Group` (the actor's faction memberships), and all hook delegation methods (`BeforeAttackHooks()`, `OnHitHooks()`, etc. — one per hook category, delegating to the internal `feature.Manager`).

Mutation methods (`applyDamage`, `addFeature`, `useAction`, etc.) are unexported — only reducers inside this package can call them. This is the package's core invariant.

`Actor` implements `types.Saveable` via `ToParams()`, which covers all serializable fields (`id`, `name`, `hp`, `classes`, `features`, `effects`, `inventory`, `equipment`, `groups`, etc.). Groups are serialized as `[]types.GroupKey` strings and reconstructed via `faction.Lookup` on load. Used by `internal/adapters/save`.

`ProficiencyBonus()` sums total class levels and maps to the standard D&D proficiency table.

---

## Reducer Architecture

`Reduce(s *State, e events.Event)` is a type-switch over every domain event type, delegating to a `reduceXxx` function in one of the `reduce_*.go` files. The key reducers:

**`reduceApplyEffect`** — the Effect → Feature bootstrap. When an `ApplyEffect` arrives, it consults `effect.FeatureTypeKeyForEffect` to determine whether a behavior feature should be spawned alongside the effect. If so, it constructs the feature via the registry, adds it with its `EffectSrcID` linked, and adds the effect. This is how `EffectRaging → FeatureRaging` works.

**`reduceTickEffects`** — called by the `TickEffects` event (emitted at end of turn). Calls `actor.tickEffects()` to advance durations and get expired effects, then for each expired effect removes any associated feature and the effect itself.

**`reduceActivateFeature`** — finds the feature by ID in `ActivatablesHooks()` and calls `Use()`. This is the only place `Use()` is called; `Activate()` itself is pure.

**`reduceTurnStarted`** — resets `actionEconomy` to a zero `TurnBudget` and emits a `TurnStartedEvent` trace event.

**`reduceTurnBudgetSpent`** — dispatches to the appropriate `use*` method based on `ev.Cost` (`useAction`, `useBonusAction`, `useAttack`, `useReaction`, `useMovement`).

**`reduceMove`** — calls `s.World.PlaceActor` (positions live on the world, not the actor).

**`reduceEquipItem`** — looks up the item in inventory, spawns a weapon or armor feature, links its ID on the corresponding `ActorEquipment` field (`Weapon` or `Armor`).

**`reduceGrantFeature`** — looks up the feature factory by `ev.Key`, constructs it via the registry with any supplied `ev.Params`, and adds it to the actor. Used for level-up grants and any other unconditional feature additions.

**`reduceDealDamage`** — applies damage to the target actor. If the actor transitions from alive to dead as a result, emits `ActorDied`.

**`reduceActorDied`** — awards XP to all living actors that are hostile to the dead actor. Splits `rules.XPForCR(dead.CR())` evenly (integer division) among recipients. Emits one `XpGained` per recipient. No-op if the dead actor has CR 0 or no living hostile recipients exist.

**`reduceXpGained`** — adds the XP amount to the actor, then computes `rules.LevelForXP(newTotal) - rules.LevelForXP(oldTotal)` to determine how many levels were crossed. Emits one `GrantFeature{Key: FeatureLevelUpAvailable}` per level crossed.

**`reduceClassLevelGained`** — increments `actor.classes[ev.ClassKey].Level`, applies `ev.HPGain` to `maxHp`, looks up the class spec, and fans out `GrantFeature` events for any features listed in the matching `LevelGrant.GrantFeatures` entry.

---

## FeatureManager and EffectManager

Both use a backing `All` slice plus pre-indexed hook caches rebuilt on every `Add`/`Remove`. Caches are derived state — never serialized. On load, caches are reconstructed by re-adding all features from the deserialized `All` slice.

---

## Save / Load

Designed for snapshot serialization: simple types only, keys instead of specs, per-turn state (TurnBudget) serialized as-is and reset via events at turn boundaries. See [Save & Savedata](pkg-save) for details.

---

## What Is Missing

- **`OnTurnStart` dispatch** — hooks and manager cache exist but `reduceTurnStarted` does not call them.
- **Rest mechanics** — `OnRest` hooks exist on several features but no rest intent or game-loop trigger drives them.
