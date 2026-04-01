# Events & Intent

Packages: `internal/domain/events`, `internal/domain/intent`

## Purpose

These two packages define the domain pipeline's input and output types. Intents express what an actor wants to do. Events are the pipeline's output — they are applied to state by reducers.

**Critical distinction:** `domain/events.Event` is not the same as `trace.Event`. Domain events drive state changes. Trace events are observability-only. Never substitute one for the other. See [Trace & Rand](pkg-trace).

---

## Two Event Systems

| System | Type | Purpose | Mechanism |
|--------|------|---------|-----------|
| Domain events | `events.Event` | State changes, reaction windows | Returned by resolver as `[]events.Event`; applied via `state.Reduce` |
| Trace events | `trace.Event` | UI log, debug output | Emitted through `trace.Sink`; never affect state |

A resolver call can do both: return `[]events.Event` and log to `Sink`. These are orthogonal.

---

## internal/domain/events

All events implement `Event` (a single `EventKind() string` method). The kind string is for logging; reducers use type switches.

**Combat:** `Attack` (emitted on hit AND miss — the reducer is a no-op on miss, but the event opens reaction windows like Shield), `DealDamage`, `HitPointsChanged`, `ActorDied`.

**Effects:** `ApplyEffect`, `ExpireEffect`, `TickEffects` (emitted at end of turn to drive `effect.Manager.Tick()`).

**Features:** `GrantFeature`, `RemoveFeature`, `ActivateFeature`.

**Items:** `EquipItem`, `UnequipItem`, `DisposeItem`, `GrantItem`.

**Turn:** `TurnStarted`, `TurnEnded`, `TurnBudgetSpent` (carries the `ActionCost` and optional distance).

**Reactions:** `Negate` (emitted when a reaction cancels an action, e.g., Shield).

**Move:** `Move` (carries from-pos and to-pos; position lives on the world, not the actor).

---

## internal/domain/intent

All intents implement `Intent` (a single `Name() string` method for logging).

**Routed through `game.Route()`:**
- `IntentAttack` — attacker, defender, optional disadvantage flag, optional cost override.
- `IntentActivate` — actor ID + feature instance ID to activate.
- `IntentMove` — actor ID + target position.
- `IntentEquip` — actor ID + item instance ID.
- `IntentReact` — all IDs and positions needed for reaction resolution plus trigger type and chosen feature.
- `IntentEndTurn` — closes the turn, emits `TurnEnded` + `TickEffects`.
- `IntentReroll` — player's response to an `EventReroll` prompt; carries `Accepted bool`.

**Used internally by resolvers (not routed directly):**
`IntentEffect`, `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant` — returned in `ActivationResult` / `ReactionResult` and converted to domain events by the resolver.

---

## What Is Missing

- **Spell intents** — no `IntentCast`; the spell resolver is not yet started.
- **More combat events** — no `SavingThrow`, `ConcentrationCheck`, or death save events yet.

---

## Next Steps

- Add `IntentCast` when `resolve_spell.go` is implemented.
- Add `SavingThrow` event for spells and effects that call for saves.
