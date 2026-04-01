# Roll Hooks Wiring Plan

## Context

Roll hooks (BeforeRoll, ModifyRoll, AfterRoll) are fully indexed by the feature manager and
exposed on Actor but never invoked. Resolvers call `roll.ExecuteD20()` without running any
hooks. This blocks features like Bless (ModifyRoll), Bardic Inspiration (ModifyRoll), and
Halfling Lucky (AfterRoll + optional reroll decision).

This plan also moves `controller` into `domain/` because `Reroll` is a functional dependency
— it directly affects game outcomes. Functional dependencies must be explicit in the import
graph; hiding them behind a local interface (like `Combatant`) is appropriate only for
observational or structural concerns, not load-bearing decisions.

---

## Decisions

| Question | Decision |
|---|---|
| Where hooks are called | In each resolver (attack, saves, ability checks) — matches existing comment |
| AfterRoll signature | `AfterRoll(ctx hooks.RollCtx)` — same struct as BeforeRoll/ModifyRoll |
| Optional reroll signal | `hooks.RollCtx.ShouldReroll(reason string) bool` — controller.Reroll injected as fn field |
| Reroll execution | `hooks.RollCtx.RollCtx.Reroll()` — hook calls ShouldReroll, then Reroll() if true |
| Roll type access | `ctx.RollCtx.Type` — direct field access; hooks imports roll |
| Decision maker | `controller.Controller.Reroll(reason string) bool`; injected as `ShouldReroll` fn on `hooks.RollCtx` |
| AI reroll | `AIController.Reroll` returns true (Halfling Lucky has no resource cost) |
| Player reroll | `PlayerController` holds injected `func(string) bool`; server provides closure over `s.events`/`s.intents` |
| controller location | Moved to `domain/controller/` — functional dependency must be explicit in the import graph |
| roll.Result | Removed — result fields live on `roll.Context`; no separate result type needed |
| ExecuteD20 | Removed — replaced by `roll.Context.RollD20()` void method |

---

## Design

### Package change: controller → domain/controller

`controller` moves from `internal/controller` to `internal/domain/controller`.

`controller` has a *functional* dependency from the domain: `Reroll` directly affects roll
outcomes. This is categorically different from `trace`, where every `sink.Emit` call could be
removed with no change to game state. Functional dependencies must be represented explicitly in
the import graph — hiding them behind a local interface in `resolve` would be technically
correct but architecturally dishonest.

Placing `controller` in `domain/` makes the dependency explicit: `resolve` imports
`domain/controller` the same way it imports `domain/hooks` or `domain/rules`.

### controller.Controller interface addition

```go
type Controller interface {
    ID() types.ActorID
    NextIntent(ctx ControllerCtx, turn TurnCtx) (intent.Intent, error)
    Reroll(reason string) bool  // NEW
}
```

- `AIController.Reroll`: returns `true`
- `PlayerController`: holds `rerollFn func(string) bool` injected at construction;
  `Reroll` delegates to it (returns false if nil)

The server constructs `PlayerController` with a closure over `s.events` and `s.intents`:

```go
ctrl := controller.NewPlayer(actorID, func(reason string) bool {
    s.events <- EventOptionalReroll{Reason: reason}
    cmd := <-s.intents
    if r, ok := cmd.(CommandOptionalReroll); ok {
        return r.Accept
    }
    return false
})
```

`PlayerController` never imports `game` types — the fn is injected as a primitive callback.

### roll.Context refactor

`internal/domain/roll/roll.go`

`roll.Result` is **removed**. All result fields move onto `roll.Context`:

- `RawRoll int` — already present
- `Total int` — already present (as part of result computation)
- `Natural1 bool`, `Natural20 bool` — move from Result to Context
- `Rerolled bool` — move from Result to Context
- `Success bool` — computed after roll against `DC`

`ExecuteD20` function is **removed**. Replaced by two methods:

- `RollD20()` — void; executes the roll, writes result fields onto the Context (RawRoll, Total,
  Natural1, Natural20, Success). Contains the current ExecuteD20 logic. Does not touch Rerolled.
- `Reroll()` — void; calls `RollD20()`, sets `Rerolled = true`

`roll` does NOT import `controller` — the reroll decision fn is injected into `hooks.RollCtx`,
not into `roll.Context`.

### hooks.RollCtx struct

`internal/domain/hooks/roll.go`

`hooks` now imports `roll` (no cycle: `hooks → roll → types`).

`RollCtx` becomes a **plain data struct** — no methods beyond what the embedded field exposes:

```go
type RollCtx struct {
    RollCtx      *roll.Context
    ShouldReroll func(reason string) bool  // controller.Reroll injected by resolver
}
```

`RollResult` interface is **removed**.

Hook interfaces all take `*hooks.RollCtx` (pointer):

```go
type BeforeRoll interface{ BeforeRoll(ctx *RollCtx) }
type ModifyRoll interface{ ModifyRoll(ctx *RollCtx) }
type AfterRoll  interface{ AfterRoll(ctx *RollCtx) }
```

Hooks access roll state via `ctx.RollCtx.*` and check the reroll decision via `ctx.ShouldReroll`:

```go
// Lucky AfterRoll
func (l *Lucky) AfterRoll(ctx *hooks.RollCtx) {
    if ctx.RollCtx.RawRoll == 1 && ctx.ShouldReroll("Lucky") {
        ctx.RollCtx.Reroll()
    }
}
```

### resolve.Ctx addition

```go
type Ctx struct {
    // existing fields ...
    ControllerLookup func(id types.ActorID) (controller.Controller, bool)  // NEW
}
```

`game.resolveCtx()` wires this from `g.controllers`.

### Resolver flow (attack.go)

```
1. Build rollCtx := roll.NewContext(attacker, types.RollTypeAttack, ctx.RNG)
   Set StatModifier, FlatBonus, DC
2. Lookup controller via ctx.ControllerLookup(attacker.ID())
3. d20ctx := &hooks.RollCtx{RollCtx: rollCtx, ShouldReroll: ctrl.Reroll}
4. for _, h := range attacker.BeforeRollHooks()  { h.BeforeRoll(d20ctx) }
5. for _, h := range attacker.ModifyRollHooks()  { h.ModifyRoll(d20ctx) }
6. rollCtx.RollD20()
7. for _, h := range attacker.AfterRollHooks()   { h.AfterRoll(d20ctx) }
8. Read rollCtx.RawRoll, rollCtx.Total, rollCtx.Success, rollCtx.Natural20 directly
```

No reroll loop in the resolver — hooks own the reroll decision and execution (step 7).

### Lucky feature (future — this wiring enables it)

```go
func (l *Lucky) AfterRoll(ctx hooks.RollCtx) {
    if ctx.RollCtx.RawRoll == 1 && ctx.ShouldReroll("Lucky") {
        ctx.RollCtx.Reroll()
    }
}
```

---

## Implementation Steps

Each step must leave `make build` and `make test` passing.

### ~~Step 1 — Move `roll.Type` to `types`~~ ✓ DONE

`types.RollType` already exists in `internal/domain/types/roll.go` with all constants and `String()`. `roll.go` already uses `types.RollType` throughout. No local type remains in the roll package.

---

### ~~Step 2 — Move `controller` to `domain/controller`~~ ✓ DONE

`internal/domain/controller/` exists with all files moved. Import paths updated in `game/`, `cmd/`, and test files. Commit `774b5e5`.

---

### ~~Step 3 — Add `Reroll` to `controller.Controller`~~ ✓ DONE

`Reroll(reason string) bool` added to the interface. `AIController.Reroll` returns true. `PlayerController` has `rerollFn func(string) bool` injected via `NewPlayer`. Commit `7e7b8e0`.

**Gap:** `PlayerController.Reroll` currently returns `true` unconditionally instead of delegating to `rerollFn`. The delegation (`return c.rerollFn != nil && c.rerollFn(reason)`) must be added in Step 7 when the server injects the real callback.

---

### ~~Step 4 — Refactor `roll.Context`; remove `roll.Result` and `ExecuteD20`~~ ✓ DONE

`roll.Result` removed; result fields (`Natural1`, `Natural20`, `Rerolled`, `Success`) live on `roll.Context`. `RollD20()` and `Reroll()` void methods added. `ExecuteD20` function removed. `hooks.RollCtx` is now a plain struct `{ RollCtx *roll.Context; ShouldReroll func(string) bool }`. `hooks.RollResult` interface removed. Hook interfaces take `*hooks.RollCtx`. Commits `098a8c5`, `2851364`, `b68c64b`, `ddc235c`.

---

### ~~Step 5 — Add roll hooks to `Combatant`; add `ControllerLookup` to `resolve.Ctx`~~ ✓ DONE

`resolve.Roller` interface extracted with `BeforeRollHooks`, `ModifyRollHooks`, `AfterRollHooks`. `resolve.Combatant` embeds `Roller`. `resolve.Ctx` gains `ControllerLookup func(id types.ActorID) (controller.Controller, bool)`. Tests updated. Commit `48a3804`.

---

### Step 6 — Fix hook ordering; wire rerollFn; fix PlayerController.Reroll

**Files:** `internal/domain/resolve/attack.go`, `internal/domain/controller/player.go`, `internal/game/command.go`, `internal/game/server.go`

Done. Hook ordering fixed (BeforeRoll → ModifyRoll → `RollD20()` → AfterRoll). `player.go` nil guard + `RerollFunc` exported. `NewServer` wires `pc.RerollFunc = s.sendReroll` for existing controllers; `Run` re-wires any nil `RerollFunc` each turn to catch controllers added after construction. `sendReroll` sends `EventReroll`, blocks on `<-s.intents` for `intent.IntentReroll{Accepted bool}`. `trace.go` nil check fixed.

`make test` passes.

---

### ~~Step 7 — Implement Lucky feature~~ ✓ DONE

`lucky.go` with `AfterRoll` hook. `FeatureLucky = "feature.halfling.lucky"`. `species.RegisterAll` wired in `factory.go`.

---

### Step 8 — Update UI for EventReroll

**Files:** `internal/client/client.go`, `internal/ui/tui/model.go`, `internal/ui/tui/reactions.go` (or new `reroll.go`)

Follows the same pattern as `EventReaction`.

**`client/client.go`:**
- Add `RerollPending bool` and `RerollReason string` to `Frame`
- Handle `game.EventReroll` in `Next()`: set `frame.RerollPending = true`, `frame.RerollReason = e.Trigger`
- Add `Reroll(accept bool)`: sends `game.CommandIntent{Intent: intent.IntentReroll{Accepted: accept}}`; clears `RerollPending`

**`tui/model.go`:**
- In `Update()`: when `frame.RerollPending`, handle `y`/`enter` → `cl.Reroll(true)` and `n`/`q` → `cl.Reroll(false)`; check `RerollPending` before `ReactionPending` since reroll interrupts mid-resolution

**`tui/` render:**
- Add `renderRerollPrompt(ctx RenderCtx, width, height int)` — simple yes/no popup showing the trigger reason (e.g. "Use Lucky? [y/n]")
- In `View()`: show reroll overlay when `frame.RerollPending`, same `PlaceOverlayCentered` pattern as reaction picker

`make test` passes.

---

## Verification

- `make test` passes after every step
- After step 6: attack with no roll-hook features → identical outcome to before
- After step 6: AI actor with Lucky rolls a 1 → `AIController.Reroll` returns true → reroll automatic
- After step 6: player rolls a 1 with Lucky → `EventOptionalReroll` sent to client → decline → 1 stands; accept → `Reroll()` called, `Rerolled = true`
