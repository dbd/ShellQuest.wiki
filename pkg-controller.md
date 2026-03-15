# Controller

Package: `internal/controller`

## Purpose

The controller package defines the per-actor decision interface. Each actor in the game has a controller that produces intents on demand. The game server calls the controller during that actor's turn to get what it wants to do next.

**Key constraint:** `controller` does NOT import `game`. The dependency is one-way: `game → controller`. This prevents circular imports and keeps the controller interface stable and independently testable.

---

## Controller Interface (`controller.go`)

```go
type Controller interface {
    NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
}
```

`NextIntent` is called repeatedly during an actor's turn until it returns `nil, nil` (pass/done) or the turn budget is exhausted. A single turn may involve multiple intents (e.g., move then attack).

### ControllerCtx

```go
type ControllerCtx struct {
    Sink trace.Sink
}
```

Currently just a `Sink` for logging. Planned to include cancellation context for timeouts.

### TurnCtx

```go
type TurnCtx struct {
    ActorID  types.ActorID
    State    *state.State       // read-only view of game state
    Registry *registry.Registry // content specs
}
```

The controller receives a `*state.State` and `*registry.Registry` for read-only inspection. It must not mutate either. The controller uses the state to inform its decisions (HP, position, turn budget) and the registry to look up class specs.

---

## PlayerController (`player.go`)

```go
type PlayerController struct{}

func (p *PlayerController) NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error) {
    return nil, nil  // sentinel
}
```

`PlayerController` is a sentinel. It always returns `nil, nil`. The game server does not call `NextIntent` for player actors — instead, the server reads from the `cmds` channel directly when it is the player's turn.

This is a known design gap. The intended architecture would have `PlayerController` block on `Send()` from the game server (as described in the project memory). The current implementation shortcuts this by having the server distinguish player actors and handle them directly without going through the controller interface.

---

## AIController (`ai.go`)

```go
type AIController struct {
    ActorID types.ActorID
}

func (ai *AIController) NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
```

The AI controller uses a simple distance-based combat strategy:

1. Get the actor's position from `turn.State.World`.
2. Iterate all other actors in the state.
3. For each potential target:
   - If `IsAdjacent`: emit `IntentAttack` (melee).
   - If within weapon normal range: emit `IntentAttack`.
   - If within weapon long range: emit `IntentAttack{Disadvantage: true}`.
   - Otherwise: return nil (cannot reach).

### Known Issues

- **Map iteration is non-deterministic** — iterating `state.Actors` (a `map`) for target selection produces different results each call. In combat with multiple enemies, the AI may switch targets randomly.
- **`rules.Can*` not gated** — the AI does not check `rules.CanAttack()` before issuing an `IntentAttack`. If the actor has already used its action, the resolver will reject the intent but the AI will still attempt it.
- **No movement** — the AI does not emit `IntentMove` to close distance; if no target is adjacent or in range, it passes immediately.
- **No exploration behavior** — the AI has no exploration strategy; it only acts in combat.

---

## Dependency Constraint

```
game → controller    (game imports controller)
controller ↛ game    (controller never imports game)
```

The `TurnCtx` uses `*state.State` and `*registry.Registry` directly rather than going through game-level types. This means controller tests can be written without instantiating a full `Game`.

---

## What Is Missing

- **PlayerController proper blocking** — player controller should block on a channel send from the server; currently the server bypasses it entirely.
- **`rules.Can*` gating in AI** — AI should call `rules.CanAttack(actor)` before issuing attack intents.
- **Deterministic target selection** — AI should use `targeting.Filter` and a deterministic ordering (e.g., nearest, lowest HP) instead of map iteration.
- **AI movement** — AI should emit `IntentMove` to close distance when no target is in range.
- **Exploration AI** — no wandering, patrolling, or area awareness in exploration mode.
- **Reaction controller** — no mechanism for non-active controllers to respond to reaction triggers.

---

## Next Steps

- Wire `rules.CanAttack(actor)` check into `AIController.NextIntent` before issuing attack intents.
- Implement deterministic target selection: sort candidates by distance (Chebyshev), break ties by ActorID for determinism.
- Add `IntentMove` generation in the AI: if no target in range, find the nearest enemy and move one tile toward it.
- Implement proper `PlayerController` blocking via a `chan intent.Intent` passed in at construction, sent to by the server when the player submits a command.
