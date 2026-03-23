# Plan: Reactions — OpportunityAttack Feature

## Context

The reaction pipeline is fully wired and `OpportunityAttack` is implemented.

Per SRD 5.2.1: when a hostile creature voluntarily leaves your melee reach, you may use your reaction to make one melee weapon attack against it. Suppressed when the mover has the Disengaged effect.

---

## Completed

- `internal/domain/events/move.go` — `FromPos types.Pos` added
- `internal/domain/resolve/move.go` — `FromPos: pos` set on emitted `Move` event
- `internal/domain/hooks/ctx.go` — `InitiatorFromPos types.Pos` in `ReactionCtx`; `Trigger` field in `ReactionSpec`
- `internal/domain/intent/intents.go` — `InitiatorFromPos types.Pos` in `IntentReact`
- `internal/domain/rules/rules.go` — `ReactionCtx` uses `InitiatorPos`/`InitiatorFromPos`; `CanReact` checks `InitiatorFromPos.IsAdjacent8` (was in reach) and `!InitiatorPos.IsAdjacent8` (left reach) for `TriggerAfterMove`
- `internal/domain/resolve/reaction.go` — uses `InitiatorPos`/`InitiatorFromPos` in `rules.ReactionCtx`
- `internal/game/server.go` — `reactionCtxFor` populates `InitiatorFromPos`; initiator skipped; trigger filter in `available` loop; AI case uses `actorID` (not `rctx.ReactorActorID`)
- `internal/game/snapshot.go` — `SendToBridge()` filter; clean `[]trace.Event{}` init
- `internal/domain/types/feature_key.go` — `FeatureOpportunityAttack` added
- `internal/domain/feature/opportunity_attack.go` — implemented; `ReactionSpec()` sets `Trigger: TriggerAfterMove`
- `internal/domain/state/actor_factory.go` — `NewOpportunityAttack()` granted to all actors
- `internal/client/client.go` — `Frame` has `ReactionPending`/`ReactionOptions`/`ReactionTrigger`; `Next()` handles `EventReaction`; `React()` and `EndTurn()` implemented
- `internal/ui/tui/model.go` — `View()` renders reaction modal via `renderReactionsPicker` overlay when `frame.ReactionPending`; `Update()` handles `"."` for `EndTurn()`

Remaining work (reaction key handling, `IntentPass`, AI movement) tracked in `docs/plans/advance-turn.md`.
