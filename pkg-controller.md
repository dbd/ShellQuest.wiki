# Controller

Package: `internal/domain/controller`

## Purpose

The controller package defines the per-actor decision interface. Each actor in the game has a controller that produces intents on demand. The game server calls the controller during that actor's turn via `Act` (for normal actions) and `React` (for reaction windows).

**Key constraint:** `controller` does NOT import `game`. The dependency is one-way: `game → controller`. This prevents circular imports and keeps the controller interface stable and independently testable.

### Why controller is in domain

`controller` lives in `domain/` rather than alongside `game` because its interface carries **functional** dependencies: prompt answers (Lucky, Tactical Mind) and reaction choices directly affect roll outcomes and therefore game state. This is categorically different from `trace`, where removing every `Sink.Emit` call would not change game state. Functional dependencies must be explicit in the import graph.

---

## Controller Interface (`controller.go`)

```go
type Controller interface {
    ID() types.ActorID
    Act(ctx ControllerCtx, turn TurnCtx) error
    React(ctx ControllerCtx, turn TurnCtx, ev events.Event) error
    Prompt(prompt *types.PromptCtx)
    IsPlayer() bool
}
```

`Act` is called during the actor's normal turn. `React` is called with every event an operation applies (see `game.Apply`); the controller decides whether `ev` opens a window for its actor by building its `ReactionOptions`, and emits an `IntentReact` or nothing. Both AI and player controllers use the same interface and the same `ControllerCtx` callback route — there is no separate path for player input.

`Prompt` is called during resolution when a feature (Lucky, Tactical Mind, level-up) asks the controlling player or AI to decide; the resolver passes the controller as the hook's `Prompter`.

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

## Options (`options.go`)

Controllers build the option lists; the server and the client only carry them. Each option is a `types.ActionOption`, carrying the `Action` it is (`ActionActivate` for an activatable; unset for a reaction, which is not an action) and the `Cost` it spends (the activation's own cost, or `CostReaction`), and marked with the player-facing reason it can't be chosen right now (`Unavailable`), using the same `rules` eligibility checks the resolvers run, so a list and the resolver can't disagree. The resolver stays the authority.

- **`ActivationOptions(turn)`** — every activatable the actor has, each checked with `rules.ActivationEligibility` (cost, then the feature's `CanActivate`). Nothing is hidden: a player sees what they have and why it isn't usable.
- **`ReactionOptions(turn, ev)`** — builds a `hooks.ReactionCtx` for the actor with `hooks.NewReactionCtx` (nil when `ev` opens no window for it) and checks each `hooks.Reaction` with `rules.ReactionEligibility`. A reaction whose trigger doesn't match, or a reaction spell that isn't prepared, is left out; the rest are listed with their reason (reaction used, no spell slot, the feature's `CanReact`). A reaction spell's option names its `Spell` and the `Classes` that have it prepared.
- **`FirstAvailable(opts)`** — the first option that can be chosen.

---

## PlayerController (`player.go`)

The server wires three callbacks after construction; `PlayerController` itself never imports `game` types:

- **`Act`** sends `ActivationOptions(turn)` through `ActionsFunc` (an `EventActions`), then calls `ctx.NextIntent()` to block until the server delivers an intent from the player input channel, and emits it.
- **`React`** builds `ReactionOptions(turn, ev)`. Only when one is available does it send the list (unavailable ones included) through `ReactionFunc` (an `EventReaction`) and wait for the answer; otherwise it emits nothing. The player chooses a reaction spell's class and slot.
- **`Prompt`** delegates to `PromptFunc`, which sends an `EventPrompt` and blocks for an `IntentPromptResponse`. With no callback it answers no.

---

## AIController (`ai.go`)

`AIController.Prompt` always answers yes (choice 0).

`Act` calls `nextIntent` to decide what to do, then `ctx.Emit` + `ctx.Done`. If no intent is returned, the AI emits `IntentEndTurn`.

`nextIntent` uses a distance-based combat strategy:
1. Call `State.Area.ClosestActors` to get candidates sorted by Chebyshev distance, ties broken by `ActorID` — fully deterministic.
2. Walk candidates: skip dead actors; pick the first one where `targeting.FilterEnemies.Allows(rules.RelationBetween(actor, candidate))` is true.
3. Check distance to target:
   - Within melee range (`distance <= 1`) or the weapon's long range → emit `IntentAttack` with `Cost: CostAction` if `rules.HasAttack`, otherwise return nil (end turn). The resolver pays the attack, a cover such as Extra Attack first.
   - Out of range and `rules.HasMovement` (base movement or Dash-covered tiles) → use `Area.Path` to navigate one tile toward the target (`IntentMove`).
   - Out of range, no movement, `rules.HasAction` → emit `IntentActivate` for the actor's Dash (`actor.FeatureOfType(types.FeatureDash)`).
   - Otherwise → return nil (end turn).

`React` takes `FirstAvailable(ReactionOptions(turn, ev))` and emits an `IntentReact` for it, or nothing. A reaction spell is cast as the first class in the option's `Classes`, at the lowest slot it has left at or above the spell's level (`lowestSlot`).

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
- **Ability activation** — the AI activates only Dash; it never uses other activatable features (e.g., Rage).
- **Reaction selection** — the AI reaction always emits the first available reaction; no scoring.

---

## Next Steps

- Implement exploration AI movement (wander toward nearest room center).
- Add scoring to AI reaction selection.
- Add Rage activation to the AI turn strategy.
