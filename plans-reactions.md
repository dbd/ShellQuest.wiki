# Plan: Reactions — OpportunityAttack Feature

## Context

The reaction pipeline is fully wired and `OpportunityAttack` is implemented. One work item remains.

Per SRD 5.2.1: when a hostile creature voluntarily leaves your melee reach, you may use your reaction to make one melee weapon attack against it. Suppressed when the mover has the Disengaged effect.

---

## Already Completed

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

---

## Remaining Work

### Work Item — Handle `EventReaction` in client (`internal/client/client.go`)

`client.Next()` only handles `EventSnapshot`. `EventReaction` handling, `React()`, and TUI prompting are not yet implemented.

Implement: handle `EventReaction` in `Next()`, expose reaction state on `Frame`, add a `React()` method. TUI must check `frame.ReactionPending` and send response.

```go
type Frame struct {
    ...
    ReactionPending bool
    ReactionOptions []game.ReactionOption
    ReactionTrigger types.ReactionTrigger
}

func (c *Client) Next() Frame {
    evt := <-c.evts
    switch e := evt.(type) {
    case game.EventSnapshot:
        c.applySnapshot(e.Snapshot)
    case game.EventReaction:
        c.applySnapshot(e.Snapshot)
        c.frame.ReactionPending = true
        c.frame.ReactionOptions = e.ReactionOptions
        c.frame.ReactionTrigger = e.Trigger
    }
    return c.frame
}

func (c *Client) React(featureID types.FeatureInstanceID) {
    c.cmds <- game.CommandIntent{
        ActorID: c.currentActor,
        Intent:  intent.IntentReact{FeatureInstanceID: featureID},
    }
    c.frame.ReactionPending = false
    c.frame.ReactionOptions = nil
}
```

---

## Files to Modify

1. `internal/client/client.go` — handle `EventReaction`; add `React()`; reaction fields on `Frame`
2. `internal/ui/tui/model.go` — prompt when `frame.ReactionPending`

---

## Verification

- `make build` — no compilation errors
- `make test` — existing tests pass
- Manual: player moves away from adjacent NPC → OA fires; player moves adjacent → no OA; player attacked → no OA prompt; NPC moves away from adjacent player → player prompted; Disengage → no OA
