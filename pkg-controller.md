# Controller

Package: `internal/controller`

## Purpose

The controller package defines the per-actor decision interface. Each actor in the game has a controller that produces intents on demand. The game server calls the controller during that actor's turn to get what it wants to do next.

**Key constraint:** `controller` does NOT import `game`. The dependency is one-way: `game → controller`. This prevents circular imports and keeps the controller interface stable and independently testable.

---

## Controller Interface (`controller.go`)

```go
type Controller interface {
    ID() types.ActorID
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
type PlayerController struct {
    actorID types.ActorID
}

func NewPlayer(id types.ActorID) *PlayerController

func (c PlayerController) ID() types.ActorID { return c.actorID }
func (c PlayerController) NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error) {
    return nil, nil  // sentinel
}
```

`PlayerController` is a sentinel. It always returns `nil, nil`. The game server does not call `NextIntent` for player actors — instead, it reads from the `cmds` channel directly when it is the player's turn.

This is a known design gap. The intended architecture would have `PlayerController` block on a channel send from the server. The current implementation shortcuts this by having the server distinguish player actors and handle them directly without going through the controller interface.

---

## AIController (`ai.go`)

```go
type AIController struct {
    actorID types.ActorID
}

func NewAI(id types.ActorID) *AIController

func (c AIController) ID() types.ActorID { return c.actorID }
func (c AIController) NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
```

The AI controller uses a simple distance-based combat strategy:

1. Find self and target by iterating `turn.State.Actors`.
2. Gate on `rules.HasAction(actor) && rules.HasAttack(actor)` — return nil if either is exhausted.
3. Check distance to target:
   - If `distance == 1`: emit `IntentMove` (bug — should be `IntentAttack`; the distance==1 branch moves instead of attacks).
   - If `distance <= 1`: emit `IntentAttack` (unreachable given the check above).
   - If within weapon normal range: emit `IntentAttack`.
   - If within weapon long range: emit `IntentAttack{Disadvantage: true}`.
   - Otherwise: return nil (cannot reach).

### Known Issues

- **Map iteration is non-deterministic** — iterating `state.Actors` (a `map`) for target selection produces different results each call. In combat with multiple enemies, the AI may switch targets randomly.
- **Melee distance bug** — at `distance == 1` the AI emits `IntentMove` instead of `IntentAttack`; adjacent targets are never attacked via this path.
- **No movement** — the AI does not emit `IntentMove` to close distance when no target is in range; it passes immediately.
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
- **Deterministic target selection** — AI should use `targeting.Filter` and a deterministic ordering (e.g., nearest, lowest HP) instead of map iteration.
- **AI movement** — AI should emit `IntentMove` to close distance when no target is in range.
- **AI melee fix** — the `distance == 1` branch should emit `IntentAttack`, not `IntentMove`.
- **Exploration AI** — no wandering, patrolling, or area awareness in exploration mode.
- **Reaction controller** — no mechanism for non-active controllers to respond to reaction triggers (currently AI reaction is handled in `Server.collectReactions`, bypassing the controller interface).

---

## Next Steps

- Fix the `distance == 1` melee branch in `AIController` to emit `IntentAttack`.
- Implement deterministic target selection: sort candidates by distance (Chebyshev), break ties by ActorID for determinism.
- Add `IntentMove` generation in the AI: if no target in range, find the nearest enemy and move one tile toward it.
- Implement proper `PlayerController` blocking via a `chan intent.Intent` passed in at construction, sent to by the server when the player submits a command.
