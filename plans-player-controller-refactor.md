# PlayerController Refactor — Uniform Controller Interface

## Context

`PlayerController.NextIntent` returns `nil, nil` — it lies about implementing the `Controller` interface. The server compensates by type-switching in `runCombatTurn`, `runExplorationTurn`, and `collectReactions`. Adding any new controller type (network player, replay) requires touching the server's turn logic.

The fix: a uniform `Act`/`React` interface driven by server-provided closures in `ControllerCtx`. Channels stay out of the `controller` package. The server creates a fresh `out chan intent.Intent` per call, provides `Emit`/`Done`/`NextIntent` as closures, and ranges over `out`. Both AI and player call the same methods; the difference is entirely in the closures the server provides.

## Final Interface

```go
// internal/domain/controller/controller.go
type ControllerCtx struct {
    Sink       trace.Sink
    Emit       func(intent.Intent)   // send intent into the per-call out channel
    Done       func()                // close the out channel
    NextIntent func() intent.Intent  // blocking read from player input; nil for AI calls
}

type Controller interface {
    ID() types.ActorID
    Act(ctx ControllerCtx, turn TurnCtx) error
    React(ctx ControllerCtx, turn TurnCtx, rctx hooks.ReactionCtx) error
    Reroll(reason string) bool
    IsPlayer() bool
}
```

- `PlayerController.Act`: loops calling `ctx.NextIntent()`, emits each, calls `ctx.Done()` on `IntentEndTurn`
- `PlayerController.React`: calls `ctx.NextIntent()` once, emits, calls `ctx.Done()`
- `AIController.Act`: calls internal `compute(turn)`, emits result, calls `ctx.Done()`
- `AIController.React`: constructs `IntentReact` from `rctx` + `turn.State.World.ActorPos`, emits, calls `ctx.Done()`

Server builds context per call:
```go
out := make(chan intent.Intent, 10)
cctx := controller.ControllerCtx{
    Sink:       s.game.sink,
    Emit:       func(i intent.Intent) { out <- i },
    Done:       func() { close(out) },
    NextIntent: func() intent.Intent { return <-s.playerInputs[actor] }, // nil for AI
}
ctrl.Act(cctx, tctx)
for i := range out { ... }
```

`s.playerInputs map[types.ActorID]chan intent.Intent` — per-player channels in game layer, buffered 10. `eventLoop` routes `CommandIntent` to `playerInputs[cmd.ActorID]`. `CommandIntent.ActorID` stays (needed for routing).

## Critical Files

- `internal/domain/controller/controller.go`
- `internal/domain/controller/player.go`
- `internal/domain/controller/ai.go`
- `internal/domain/controller/ai_test.go`
- `internal/domain/controller/player_test.go`
- `internal/game/server.go`
- `internal/game/server_test.go`
- `internal/game/game.go`
- `internal/game/mode.go`

## Steps

Each step touches one package and must leave `make test` passing before moving to the next.

---

### Step 1 — `controller`: add `IsPlayer()`

**`controller/controller.go`**: add `IsPlayer() bool` to `Controller` interface.

**`controller/player.go`**: `IsPlayer()` returns `true`.

**`controller/ai.go`**: `IsPlayer()` returns `false`.

Update `controller/player_test.go` and `controller/ai_test.go`.

---

### Step 2 — `game`: use `IsPlayer()`, collapse `AddController`, clean `mode.go`

**`game/game.go`**: collapse `AddController` — both switch cases are identical, remove the switch.

**`game/mode.go`**: replace the three `*controller.PlayerController` type switches (`checkTransition`, `allCombatants`, `allEnemies`) with `ctrl.IsPlayer()`.

**`game/server.go`**: replace `ctrl.(*controller.PlayerController)` checks in `NewServer` and `Run` with `ctrl.IsPlayer()`. Keep the one type assertion that mutates `RerollFunc` — `IsPlayer()` doesn't give access to the concrete field.

---

### Step 3 — `controller`: extend `ControllerCtx`, add `Act`/`React`, implement

**`controller/controller.go`**: add `Emit func(intent.Intent)`, `Done func()`, `NextIntent func() intent.Intent` to `ControllerCtx`. Add `Act(ctx ControllerCtx, turn TurnCtx) error` and `React(ctx ControllerCtx, turn TurnCtx, rctx hooks.ReactionCtx) error` to the interface. Old `NextIntent(ctx, turn) (intent.Intent, error)` stays for now.

Adds `internal/domain/hooks` import — clean dependency: `hooks → types`, no cycle.

**`controller/player.go`**:
- `Act`: `for { i := ctx.NextIntent(); ctx.Emit(i); if _, ok := i.(intent.IntentEndTurn); ok { ctx.Done(); return nil } }`
- `React`: `i := ctx.NextIntent(); ctx.Emit(i); ctx.Done(); return nil`

**`controller/ai.go`**:
- Extract existing `NextIntent` body into unexported `compute(turn TurnCtx) intent.Intent`. When nothing to do, construct `IntentEndTurn` from `turn.State` and `turn.LastTargeterID` (replaces `newEndTurnIntent` in server).
- `Act`: `i := c.compute(turn); ctx.Emit(i); ctx.Done(); return nil`
- `React`: look up `ReactorPos` and `InitiatorPos` from `turn.State.World.ActorPos`; construct and emit `IntentReact`; call `ctx.Done()`; return nil

Update `controller/ai_test.go` and `controller/player_test.go` for new methods.

---

### Step 4 — `game`: `playerInputs`, `eventLoop`, turn loops

**`game/server.go`**:
- Add `playerInputs map[types.ActorID]chan intent.Intent` to `Server`
- `NewServer`: for each controller where `ctrl.IsPlayer()`, create `s.playerInputs[id] = make(chan intent.Intent, 10)`. Wire `RerollFunc` capturing `id`: `pc.RerollFunc = func(reason string) bool { return s.sendReroll(id, reason) }`
- `sendReroll(actorID types.ActorID, reason string) bool`: read from `s.playerInputs[actorID]` instead of `s.intents`
- `eventLoop`: route `CommandIntent` directly to `s.playerInputs[c.ActorID]` instead of `s.intents`
- Add helper `controllerCtx(actorID types.ActorID, out chan intent.Intent) controller.ControllerCtx`: builds closures; sets `NextIntent` only when `s.game.controllers[actorID].IsPlayer()`
- `runCombatTurn` and `runExplorationTurn`: replace type switch with:
  ```go
  out := make(chan intent.Intent, 10)
  if err := ctrl.Act(s.controllerCtx(actor, out), tctx); err != nil { return err }
  for i := range out { /* Route + processEvents */ }
  ```

**`game/server_test.go`**: update tests — send intents into `s.playerInputs[actorID]` instead of `s.intents`.

---

### Step 5 — `game`: update `collectReactions`

**`game/server.go`**: replace the `*controller.PlayerController` / `*controller.AIController` type switch in `collectReactions`:
- Use `ctrl.IsPlayer()` to decide whether to send `EventReaction` to `s.events`
- Build `cctx` with `s.controllerCtx(actorID, out)` using a fresh `out`
- Call `ctrl.React(cctx, tctx, *rctx)`; read `ri` via `for i := range out`

---

### Step 6 — `controller`: remove old `NextIntent`

- Remove `NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)` from the `Controller` interface
- Remove implementations from `PlayerController` and `AIController`
- Update tests

---

### Step 7 — `game`: remove `s.intents`, `newEndTurnIntent`, re-wiring loop

- Remove `s.intents chan CommandIntent` from `Server` (no longer used after step 4)
- Remove `newEndTurnIntent` (AI now constructs end-turn in `compute`)
- Remove the re-wiring loop in `Server.Run` (wired once in `NewServer`)
- `make lint` to catch any remaining references

## Verification

- `make test` after each step
- `make lint` after step 7
- Manual smoke test: player moves, attacks, ends turn; AI takes a turn; reaction prompt appears and responds correctly
