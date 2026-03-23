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

A resolver call can do both: return `[]events.Event` (domain pipeline) and log to `Sink` (observability). These are orthogonal. A `Sink` is never a substitute for returning domain events.

---

## internal/trace

### Two-Tier Event System (`trace.go`)

Trace events split into two tiers based on whether they should reach the UI:

**Typed events (SendToBridge = true):**
- Structured events with named fields.
- Routed to the `RingBufferSink` that feeds the UI log panel.
- Used for player-visible information: attack results, damage numbers, ability activations.

**`EventRaw` (SendToBridge = false):**
- Unstructured debug output.
- Routed to file or stderr sinks only.
- Used for developer diagnostics: hook dispatch sequences, intent routing, internal state.

```go
type Level uint8

const (
    Debug Level = iota
    Info
    Warn
    Error
)

type EventType int

const (
    EventInstant  EventType = iota
    EventSpanStart
    EventSpanEnd
)

type Event interface {
    Scope() string
    Level() Level
    Kind() string
    String() string
    SpanID() uint64
    ParentSpanID() uint64
    Type() EventType
    SetSpanID(uint64)
    SetParentSpanID(uint64)
    SetType(EventType)
    SendToBridge() bool
}

type EventRaw struct {
    SpanId       uint64
    ParentSpanId uint64
    EventType    EventType
    Lvl          Level
    Scp          string
    Name         string
    Fields       map[string]any
    Timestamp    time.Time  // auto-populated by CaptureSink if zero
}

func (e *EventRaw) SendToBridge() bool { return false }  // debug events stay server-side
```

Scope constants: `ScopeAction`, `ScopeCombat`, `ScopeSpell`, `ScopeMovement`, `ScopeAI`, `ScopeHook`, `ScopeGame`.

### Sink Interface

```go
type Sink interface {
    Emit(e Event)
    BeginSpan(e Event) (Sink, func(fields map[string]any))
    Close() error
}
```

**`Emit`** sends a single event downstream.

**`BeginSpan`** opens a child span. Returns a child `Sink` (all events emitted to it are stamped with the span's ID) and an end function (call it with any final fields to close the span). Spans are used to group related events: a single attack action is a span containing BeforeAttack, roll, hit/miss, and damage events.

**`Close`** flushes and closes the sink (e.g., flush file buffer).

### Sink Implementations (`sinks.go`)

| Sink | Description |
|------|-------------|
| `NopSink` | Discards all events; used in tests and when no observability is needed |
| `CaptureSink` | Accumulates events in `Events []Event` public field; `Reset()` clears the slice; used by game to collect turn events for snapshot |
| `FileSink` | Writes `EventRaw` events to a file as JSON lines |
| `RingBufferSink` | Fixed-capacity circular buffer; newest events overwrite oldest; feeds UI log |
| `MultiSink` | Fan-out sink; emits to multiple child sinks |
| `spanSink` | Internal — wraps a parent sink and stamps span ID on all emitted events |

### Typical Game Setup

```go
captureSink := trace.NewCaptureSink()
fileSink    := trace.NewFileSink("game.log")
ringSink    := trace.NewRingBufferSink(200)
sink        := trace.NewMultiSink(captureSink, fileSink, ringSink)
```

After each turn, the game reads `captureSink.Events`, filters by `SendToBridge()`, then calls `captureSink.Reset()`. The filtered events are included in the snapshot's `LogEvents` field for the UI.

### Only Game Constructs Sinks

Domain packages receive an injected `Sink` and only call `Emit` or `BeginSpan`. They never construct sinks. The `resolve.Ctx` carries a `Sink` for logging within resolvers. Hook contexts do not carry a `Sink` — hooks log by returning events or through the resolver's sink if passed explicitly.

---

## internal/rand

### RNG Interface and Implementations (`rand.go`)

```go
type RNG interface {
    Roll(sides int) int
}

type Standard struct{ ... }  // stdlib PCG (math/rand/v2)
type Fixed struct{ value int }  // always returns the same value

func NewSeeded(seed uint64) *Standard
func NewFixed(value int) *Fixed
```

**`Standard`** wraps Go's `math/rand/v2` PCG generator, seeded with a `uint64`. This is the implementation used in production.

**`Fixed`** always returns the same value regardless of `sides`. Used in tests where the exact roll outcome needs to be deterministic.

**`SeqRNG`** (in `testutil/rng.go`, not here) returns values from a sequence — more useful for tests with multiple dice rolls.

### Injection Pattern

Only `internal/game` creates and holds the concrete `RNG`. It passes it into `resolve.Ctx`:

```go
type Ctx struct {
    RNG rand.RNG
    // ...
}
```

The resolver passes it to hook contexts that need dice:

```go
attackCtx := hooks.NewAttackCtx(ctx.RNG, ...)
```

Domain packages never import `internal/rand`. They use local `RNG` interface copies (in `hooks` and `dice`) that are satisfied by `*rand.Standard` without creating an import dependency.

### Why Domain Never Imports rand

The `internal/rand` package imports `math/rand/v2`. If domain packages imported `internal/rand`, they would transitively depend on the stdlib math package in a way that makes the dependency explicit in the import graph. More importantly, it would couple the domain to the concrete RNG strategy — swapping to a cryptographically secure RNG (for network play) would require touching domain packages.

The local `RNG` interfaces in `hooks` and `dice` break this coupling. Any type satisfying `Roll(sides int) int` can be injected, including test doubles.

---

## What Is Missing

- **Span IDs in UI** — `spanSink` stamps events with span IDs but the UI log does not currently display them; attack sequences are shown as flat lines.
- **Log level filtering** — `FileSink` and `RingBufferSink` do not currently filter by level; all events at all levels are written.
- **Named event types** — most resolver logging uses `EventRaw`; structured typed events with `SendToBridge: true` are not consistently used for player-visible information.

---

## Next Steps

- Define typed trace events for player-visible combat results (attack roll, damage dealt, miss) and use them with `SendToBridge: true`.
- Add level filtering to `RingBufferSink` so debug events do not pollute the UI log.
- Display span grouping in the UI log (e.g., indent sub-events under the triggering action).
