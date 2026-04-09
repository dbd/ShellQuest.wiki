# Controller

Package: `internal/domain/controller`

## Purpose

The controller package defines the per-actor decision interface. Each actor in the game has a controller that produces intents on demand. The game server calls the controller during that actor's turn to get what it wants to do next.

**Key constraint:** `controller` does NOT import `game`. The dependency is one-way: `game → controller`. This prevents circular imports and keeps the controller interface stable and independently testable.

### Why controller is in domain

`controller` lives in `domain/` rather than alongside `game` because its interface carries **functional** dependencies: `Reroll` (and future mid-resolution decision methods) directly affect game outcomes. This is categorically different from `trace`, where removing every `Sink.Emit` call would not change game state. Functional dependencies must be explicit in the import graph.

---

## Controller Interface (`controller.go`)

```go
type Controller interface {
    ID() types.ActorID
    NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
    Reroll(reason string) bool
}
```

`NextIntent` is called repeatedly during an actor's turn until it returns `nil, nil` (pass/done) or the turn budget is exhausted. `Reroll` is called during dice resolution when a feature (e.g., Lucky) requests a decision from the controlling player or AI.

`ControllerCtx` carries a `trace.Sink` for logging. `TurnCtx` carries the actor ID, a `*state.State` read-only view, and a `*registry.Registry` for spec lookups. Controllers must not mutate either.

---

## PlayerController (`player.go`)

`PlayerController.NextIntent` is a sentinel — it returns `nil, nil`. The game server reads from the `cmds` channel directly when it is the player's turn rather than calling `NextIntent`.

`Reroll` delegates to `RerollFunc`, a plain `func(string) bool` field wired by the server after construction. `NewServer` iterates controllers, finds `*PlayerController` instances, and sets `pc.RerollFunc = s.sendReroll`. `sendReroll` sends an `EventReroll` to the client and blocks on `s.intents` for an `IntentReroll` response. `PlayerController` itself never imports `game` types — the callback is injected externally.

---

## AIController (`ai.go`)

`AIController.Reroll` always returns `true` — the AI always accepts rerolls.

`NextIntent` uses a distance-based combat strategy:
1. Call `world.ClosestActors` to get candidates sorted by Chebyshev distance, ties broken by ActorID — fully deterministic.
2. Walk candidates: skip dead actors; pick the first one where `targeting.FilterEnemies.Allows(rules.RelationBetween(actor, candidate))` is true.
3. Gate on `rules.HasAction(actor) && rules.HasAttack(actor)` — return nil if either is exhausted.
4. Check distance to target: if within melee range (`distance <= 1`), emit `IntentAttack`. Otherwise return nil.

### Known Issues

- **No movement** — the AI does not emit `IntentMove` to close distance; it passes immediately when no target is in range.
- **No exploration behavior** — only acts in combat.

---

## Dependency Constraint

```
game      → domain/controller
resolve   → domain/controller  (for ControllerLookup)
controller ↛ game
```

`TurnCtx` uses `*state.State` and `*registry.Registry` directly so controller tests can run without instantiating a full `Game`.

---

## What Is Missing

- **AI movement** — AI should emit `IntentMove` to close distance when no target is in range.
- **Exploration AI** — no wandering, patrolling, or area awareness.
- **Reaction controller** — AI reaction is handled in `Server.collectReactions`, bypassing the controller interface.

---

## Next Steps

- Add `IntentMove` generation: if no target in range, find the nearest enemy and move one tile toward it.
- Implement proper `PlayerController` blocking via a `chan intent.Intent` passed in at construction.
