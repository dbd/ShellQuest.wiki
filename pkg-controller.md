# Controller

Package: `internal/domain/controller`

## Purpose

The controller package defines the per-actor decision interface. Each actor in the game has a controller that produces intents on demand. The game server calls the controller during that actor's turn to get what it wants to do next.

**Key constraint:** `controller` does NOT import `game`. The dependency is one-way: `game → controller`. This prevents circular imports and keeps the controller interface stable and independently testable.

### Why controller is in domain

`controller` lives in `domain/` rather than alongside `game` because its interface carries **functional** dependencies: `CanReroll` (and future mid-resolution decision methods) directly affect game outcomes. This is categorically different from `trace`, where removing every `Sink.Emit` call would not change game state. Functional dependencies must be explicit in the import graph — hiding them behind a local interface in `resolve` would be architecturally dishonest.

---

## Controller Interface (`controller.go`)

```go
type Controller interface {
    ID() types.ActorID
    NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
    CanReroll(reason string) bool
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
    actorID      types.ActorID
    canRerollFn  func(reason string) bool  // injected by server at construction
}

func NewPlayer(id types.ActorID, canRerollFn func(string) bool) *PlayerController

func (c PlayerController) ID() types.ActorID { return c.actorID }
func (c PlayerController) NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error) {
    return nil, nil  // sentinel
}
func (c PlayerController) CanReroll(reason string) bool {
    if c.canRerollFn == nil { return false }
    return c.canRerollFn(reason)
}
```

`PlayerController.NextIntent` is a sentinel — the game server reads from the `cmds` channel directly when it is the player's turn rather than calling `NextIntent`.

`CanReroll` delegates to a callback injected by the server at construction. The callback closes over the server's `events` and `intents` channels: it sends `EventOptionalReroll` to the client and blocks on `intents` for a `CommandOptionalReroll` response. `PlayerController` itself never imports `game` types — the callback is a plain `func(string) bool`.

---

## AIController (`ai.go`)

```go
type AIController struct {
    actorID types.ActorID
}

func NewAI(id types.ActorID) *AIController

func (c AIController) ID() types.ActorID { return c.actorID }
func (c AIController) NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
func (c AIController) CanReroll(reason string) bool { return true }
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
game      → domain/controller    (game imports controller)
resolve   → domain/controller    (resolve imports controller for ControllerLookup)
controller ↛ game                (controller never imports game)
```

`controller` lives in `domain/` because its interface is load-bearing: `CanReroll` affects game outcomes. The `TurnCtx` uses `*state.State` and `*registry.Registry` directly rather than going through game-level types, so controller tests can be written without instantiating a full `Game`.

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
