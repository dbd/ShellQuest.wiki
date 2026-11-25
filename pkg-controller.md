# Controller

Package: `internal/domain/controller`

## Purpose

The controller package defines the per-actor decision interface. Each actor in the game has a controller that produces intents on demand. The game server calls the controller during that actor's turn via `Act` (for normal actions) and `React` (for reaction windows).

**Key constraint:** `controller` does NOT import `game`. The dependency is one-way: `game → controller`. This prevents circular imports and keeps the controller interface stable and independently testable.

### Why controller is in domain

`controller` lives in `domain/` rather than alongside `game` because its interface carries **functional** dependencies: `Reroll` directly affects roll outcomes and therefore game state. This is categorically different from `trace`, where removing every `Sink.Emit` call would not change game state. Functional dependencies must be explicit in the import graph.

---

## Controller Interface (`controller.go`)

```go
type Controller interface {
    ID() types.ActorID
    Act(ctx ControllerCtx, turn TurnCtx) error
    React(ctx ControllerCtx, turn TurnCtx, rctx hooks.ReactionCtx) error
    Reroll(reason string) bool
    IsPlayer() bool
}
```

`Act` is called during the actor's normal turn. `React` is called when a reaction window opens. Both AI and player controllers use the same interface and the same `ControllerCtx` callback route — there is no separate path for player input.

`Reroll` is called during dice resolution when a feature (e.g., Lucky) requests a decision from the controlling player or AI.

`IsPlayer` distinguishes player-controlled actors for UI routing.

---

## ControllerCtx and TurnCtx

```go
type ControllerCtx struct {
    Sink       trace.Sink
    Emit       func(intent.Intent)   // deliver chosen intent to server
    Done       func()                // signal this turn step is complete
    NextIntent func() intent.Intent  // block until server delivers intent (player only)
}

type TurnCtx struct {
    ActorID  types.ActorID
    State    *state.State
    Registry *registry.Registry
}
```

`TurnCtx` carries no per-turn bookkeeping. Turn facts that features need (attacked, moved) come from the actor's `TurnBudget` in the resolver, not from the controller or the server.

Controllers call `ctx.Emit(intent)` to deliver their chosen intent, then `ctx.Done()` to signal completion. Player controllers call `ctx.NextIntent()` to block until the server delivers an intent from the player input channel.

`TurnCtx` is a read-only view. Controllers must not mutate state through it.

---

## PlayerController (`player.go`)

`PlayerController.Act` calls `ctx.NextIntent()` to block until the server delivers an intent from the player input channel, then calls `ctx.Emit` and `ctx.Done`. `React` works identically.

`Reroll` delegates to `RerollFunc`, a plain `func(string) bool` field wired by the server after construction. `NewServer` iterates controllers, finds `*PlayerController` instances, sets `pc.RerollFunc = s.sendReroll`. `sendReroll` pushes an `EventReroll` to the client and blocks on the player input channel for an `IntentReroll` response. `PlayerController` itself never imports `game` types — the callback is injected externally.

---

## AIController (`ai.go`)

`AIController.Reroll` always returns `true` — the AI always accepts rerolls.

`Act` calls `nextIntent` to decide what to do, then `ctx.Emit` + `ctx.Done`. If no intent is returned, the AI emits `IntentEndTurn`.

`nextIntent` uses a distance-based combat strategy:
1. Call `world.ClosestActors` to get candidates sorted by Chebyshev distance, ties broken by `ActorID` — fully deterministic.
2. Walk candidates: skip dead actors; pick the first one where `targeting.FilterEnemies.Allows(rules.RelationBetween(actor, candidate))` is true.
3. Gate on `rules.HasAction` and `rules.HasAttack` — return nil if either is exhausted.
4. Check distance to target:
   - Within melee range (`distance <= 1`) → emit `IntentAttack`.
   - Within weapon normal range → emit `IntentAttack`.
   - Within weapon long range → emit `IntentAttack{Disadvantage: true}`.
   - Out of range and movement available → use `World.Path` to navigate one tile toward the target (`IntentMove`).
   - No movement left → return nil (end turn).

`React` builds an `IntentReact` from the current positions and emits it via `ctx.Emit` + `ctx.Done`.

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

- **Exploration AI** — no wandering, patrolling, or area awareness.
- **Ability activation** — the AI never uses activatable features (e.g., Rage).
- **Reaction selection** — the AI reaction always emits the first available reaction; no scoring.

---

## Next Steps

- Implement exploration AI movement (wander toward nearest room center).
- Add scoring to AI reaction selection (prefer negation over counter-attack when outnumbered).
- Add Rage activation to the AI turn strategy.
