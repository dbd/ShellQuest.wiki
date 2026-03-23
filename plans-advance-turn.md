# Plan: Fix AdvanceTurn — Explicit End-Turn Intent

## Context

`runCombatTurn` and `runExplorationTurn` each read a single intent, route it, and immediately call `AdvanceTurn()`. This means every action (move, attack) ends the turn instantly. The correct behavior is multi-intent turns: a player or AI submits multiple intents per turn (move, attack) and signals end-of-turn explicitly.

Additionally, `AdvanceTurn()` directly creates and applies domain events (`TurnEnded`, `TickEffects`, `TurnStarted`) bypassing the pipeline. Per the architecture rule: the `game` package must never create its own domain events.

---

## Already Completed

- `internal/domain/resolve/turn.go` — `ResolveEndTurnIntent` returns `[TurnEnded, TickEffects]`
- `internal/game/route.go` — `IntentEndTurn` case wired to `ResolveEndTurnIntent`
- `internal/game/turn.go` — `TurnEnded`/`TickEffects` removed from `AdvanceTurn`; only advances index and applies `TurnStarted`
- `internal/game/server.go` — `runCombatTurn` and `runExplorationTurn` loop on intents; detect `events.TypeTurnEnded` to break; send snapshot after each intent; log route errors via `NewRouteError`; exploration checks `TypeAttack` to engage combat
- `internal/controller/ai.go` — returns `nil` (→ `IntentEndTurn`) early when `!rules.HasAction || !rules.HasAttack`; moves `+X` when adjacent to player (distance == 1) to trigger OA
- `internal/domain/events/` — type constants added (`TypeTurnEnded`, `TypeTurnStarted`, `TypeAttack`, etc.)
- `internal/domain/rules/rules.go` — `HasAction` and `HasAttack` added
- `internal/domain/types/interfaces.go` — `TurnBudget() TurnBudget` added to `Combatant`
- `internal/trace/trace.go` — `ErrorEvent(name, err)` helper added
- `internal/game/events.go` — `RouteError` and `NewRouteError` added
- `internal/client/client.go` — `frame` is `*Frame`, initialized as `&Frame{}` in `New()`; `React()` calls `sendIntent` before clearing `ReactionPending` so the bypass check `!c.IsPlayerTurn() && !c.frame.ReactionPending` works correctly; `Frame.Log` is `[]trace.Event`
- `internal/game/server.go` (`collectReactions`) — detects `FeatureInstanceID == types.InvalidFeatureInstanceID` and skips (pass/decline path)
- `internal/ui/tui/model.go` — `frame` is `*client.Frame` (shared pointer with client); reaction key handling intercepts "enter"/"q" before the list; `View()` checks `m.frame.ReactionPending` via the shared pointer so the modal closes as soon as `React()` clears it on the client side

---

## Verification

- `make build` — no compilation errors
- `make test` — existing tests pass
- Manual: player moves adjacent to NPC, ends turn; NPC moves away → OA dialog appears; "enter" fires OA; "q" skips OA
