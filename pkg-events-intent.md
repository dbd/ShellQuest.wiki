# Events & Intent

Packages: `internal/domain/events`, `internal/domain/intent`

## Purpose

These two packages define the domain pipeline's input and output types. Intents express what an actor wants to do. Events are the pipeline's output — they are applied to state by reducers.

**Critical distinction:** `domain/events.Event` is not the same as `trace.Event`. Domain events drive state changes. Trace events are observability-only. Never substitute one for the other. See [Trace & Rand](pkg-trace).

---

## Two Event Systems

| System | Type | Purpose | Mechanism |
|--------|------|---------|-----------|
| Domain events | `events.Event` | State changes, reaction windows, `OnEvent` observers | Returned by resolver as `[]events.Event`; applied via `state.Reduce`, which then passes each event to every `OnEvent` feature |
| Trace events | `trace.Event` | UI log, debug output | Emitted through `trace.Sink`; never affect state |

A resolver call can do both: return `[]events.Event` and log to `Sink`. These are orthogonal.

---

## internal/domain/events

All events implement `Event` (a single `EventKind() string` method). The kind string is for logging; reducers use type switches.

**Combat:**
- `Attack` — emitted on hit AND miss; reducer is a no-op on miss, but opens reaction windows (e.g. Shield).
- `DealDamage` — damage applied after a hit or effect; reducer adjusts HP and emits `ActorDied` if the actor transitions from alive to dead.
- `HealDamage` — HP restored to an actor; reducer adjusts HP.
- `HitPointsChanged` — net HP delta and resulting total after damage or healing.
- `ActorDied` — actor's HP reached zero; reducer awards XP to living hostile actors via `XpGained` events.
- `Targeted` — an actor was targeted by an attack or spell. The attack and spell resolvers emit it; nothing reads it today.
- `SavingThrow` — records a saving throw outcome (stat, DC, roll, total, success).

**Effects:** `ApplyEffect`, `ExpireEffect`, `TickEffects` (end-of-turn signal that drives `effect.Manager.Tick()`).

**Features:** `GrantFeature`, `RemoveFeature`, `ActivateFeature`.

**Progression:** `XpGained` (actor ID + amount; reducer checks for level threshold crossings and emits `GrantFeature{LevelUpAvailable}` per level gained), `ClassLevelGained` (actor ID + class key + HP gain; reducer increments class level, applies HP, fans out level-grant features).

**Spells:** `SpellCast` (actor, spell key, slot level), `SpellSlotUsed` (actor, spell key, slot level; emitted even for cantrips with `SlotLevel=0` for future tracking).

**Items:** `EquipItem`, `UnequipItem`, `DisposeItem`, `GrantItem`. `EquipItem` and `UnequipItem` carry `TargetID` and the item itself (`Item types.Item`), not just its ID, so `OnEvent` observers can inspect what was equipped (README Invariant 5 carve-out). Reducers still look the item up in the actor's inventory by `Item.ID()`.

**Turn:** `TurnStarted`, `TurnEnded`, `TurnBudgetSpent` (carries `ActionCost` and optional distance).

**Reactions:** `Negate` — emitted when a reaction cancels an action (e.g. Shield).

**Move:** `Move` — carries from-pos and to-pos; position lives on the world, not the actor.

---

## internal/domain/intent

All intents implement `Intent` (a single `Name() string` method for logging).

**Routed through `game.Route()`:**
- `IntentAttack` — attacker, defender, optional disadvantage flag, optional cost override.
- `IntentCast` — caster ID, spell key, class key, slot level, target IDs, optional area position.
- `IntentActivate` — actor ID + feature instance ID to activate.
- `IntentMove` — actor ID + target position.
- `IntentEquip` — actor ID + item instance ID.
- `IntentUnequip` — actor ID + item instance ID.
- `IntentReact` — all IDs and positions needed for reaction resolution, trigger type, and chosen feature.
- `IntentEndTurn` — `TargetActorID` only; closes the turn and emits `TurnEnded` + `TickEffects`. The server pins it to the current actor; turn facts come from the actor's `TurnBudget`, not the intent.
- `IntentReroll` — player's response to an `EventReroll` prompt; carries `Accepted bool`.

**Used internally by resolvers (not routed directly):**
`IntentEffect`, `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant`, `IntentHeal`, `IntentLevelUp` — returned in `ActivationResult` / `ReactionResult` and converted to domain events by the resolver. `IntentLevelUp{ActorID, ClassKey}` is returned by `LevelUpAvailable.Activate()` and handled by `ResolveActivateIntent` to emit `ClassLevelGained`.

---

## What Is Missing

- More combat events — no death save events yet.
- `ConcentrationCheck` event — concentration-breaking hits currently dispatch directly to the feature's `ConcentrationCheck` hook rather than emitting a domain event.

---

## Next Steps

- Add death save events and mechanics.
- Add a `ConcentrationCheck` domain event to make concentration breaks event-sourced.
