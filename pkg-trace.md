# Trace & Rand

Packages: `internal/trace`, `internal/rand`

## Purpose

`internal/trace` is the observability infrastructure: structured logging, debug output, and the UI event feed. `internal/rand` is the concrete random number generator. Both are infrastructure packages injected from the game layer — domain packages never import them directly.

---

## Critical Distinction

`trace.Event` is NOT `domain/events.Event`. They are unrelated types that serve different purposes:

| Type | Package | Purpose | Flows through |
|------|---------|---------|--------------|
| `events.Event` | `internal/domain/events` | State changes, reaction windows | Returned by resolver, applied via `state.Reduce` |
| `trace.Event` | `internal/trace` | UI log, debug output, file logs | Emitted via `trace.Sink`; never affects state |

A resolver call can do both: return `[]events.Event` (domain pipeline) and log to `Sink` (observability). A `Sink` is never a substitute for returning domain events.

---

## internal/trace

### Two-Tier Event System (`trace.go`)

Trace events split into two tiers based on whether they should reach the UI:

**Typed events (`SendToBridge() = true`):** Structured events with named fields. Routed to the `RingBufferSink` that feeds the UI log panel. Used for player-visible information: attack results, damage numbers, ability activations.

**`EventRaw` (`SendToBridge() = false`):** Unstructured debug output. Routed to file or stderr sinks only. Used for developer diagnostics. `EventRaw` is the base struct that typed events can embed.

The `Event` interface exposes scope, level, kind, string rendering, span IDs, event type, and the `SendToBridge()` flag. Scope constants (`ScopeAction`, `ScopeCombat`, `ScopeSpell`, `ScopeMovement`, `ScopeAI`, `ScopeHook`, `ScopeGame`) identify the domain area that emitted the event.

### Sink Interface

`Sink` has three methods:
- `Emit(e Event)` — sends a single event downstream.
- `BeginSpan(e Event) (Sink, func(fields map[string]any))` — opens a child span; returns a child sink (all events stamped with the span's ID) and an end function. Spans group related events: e.g., a single attack is a span containing BeforeAttack, roll, hit/miss, and damage events.
- `Close() error` — flushes and closes the sink.

### Sink Implementations (`sinks.go`)

| Sink | Description |
|------|-------------|
| `NopSink` | Discards all events; used in tests |
| `CaptureSink` | Accumulates events in a public slice; `Reset()` clears it; used by the game to collect turn events for snapshots |
| `FileSink` | Writes `EventRaw` events to a file as JSON lines |
| `RingBufferSink` | Fixed-capacity circular buffer; newest events overwrite oldest; feeds the UI log |
| `MultiSink` | Fan-out sink; emits to multiple child sinks |
| `spanSink` | Internal — wraps a parent sink and stamps span ID on emitted events |

### Typical Game Setup

The game creates a `CaptureSink`, `FileSink`, and `RingBufferSink`, then fans them out via a `MultiSink`. After each turn, it reads and resets the `CaptureSink` to collect the turn's `SendToBridge` events and include them in the snapshot's `LogEvents` field.

Domain packages receive an injected `Sink` and only call `Emit` or `BeginSpan`. They never construct sinks.

### Span Tree

`game` opens the spans, so the trace follows the operations:

```
turn {actor}                         Server.beginTurn — one per turn
└── IntentAttack {op: 7}             Game.Apply — one per operation, named after the intent
    ├── (resolver events)            resolve.Ctx.Sink is the operation's span
    ├── IntentReact {op: 8}          a reaction chosen in a window, nested in the operation
    │   └── IntentCast {op: 9}       the reaction's follow-up (Shield)
    └── IntentAttackRoll {op: 10}    the attack's follow-up, after its window
```

Each operation span carries its `op` (the `OperationID`) and, when its resolver fails, the error in its end fields. `IntentStartTurn` is an operation of its own under the game sink. A refused intent is logged as a `RouteError` on the turn span.

---

## internal/rand

### RNG Interface and Implementations

`rand.RNG` is the `Roll(sides int) int` interface. Two implementations:

- **`Standard`** — wraps Go's `math/rand/v2` PCG generator, seeded with a `uint64`. Used in production.
- **`Fixed`** — always returns the same value. Used in tests for deterministic outcomes.

`SeqRNG` (in `testutil/rng.go`, not here) returns values from a sequence — more useful for tests with multiple dice rolls.

### Injection Pattern

Only `internal/game` creates and holds the concrete `RNG`. It passes it into `resolve.Ctx`, which passes it to hook contexts. Domain packages never import `internal/rand` — they use local `RNG` interface copies (`hooks.RNG`, `dice.RNG`) that are satisfied by `*rand.Standard` without creating an import dependency.

---

## What Is Missing

- **Span IDs in UI** — attack sequences are shown as flat log lines; span grouping is not displayed.
- **Log level filtering** — sinks do not filter by level; all events are written.
- **Named event types** — most resolver logging uses `EventRaw`; structured typed events with `SendToBridge: true` are not consistently used.

---

## Next Steps

- Define typed trace events for player-visible combat results (attack roll, damage dealt, miss) and use them with `SendToBridge: true`.
- Add level filtering to `RingBufferSink` so debug events do not pollute the UI log.
- Display span grouping in the UI log (e.g., indent sub-events under the triggering action).
