# Game & Server

Package: `internal/game`

## Purpose

The game package is the orchestration layer. It owns the authoritative `*state.State`, coordinates turn order, dispatches intents to resolvers, applies resulting events, and broadcasts snapshots to connected clients. It imports domain, controller, and trace — nothing imports it except the main binary.

---

## Game Struct (`game.go`)

```go
type Game struct {
    state       *state.State
    rng         rand.RNG
    sink        trace.Sink
    capture     *trace.CaptureSink
    reg         *registry.Registry
    controllers map[types.ActorID]controller.Controller
    combat      *CombatState
    exploration *ExplorationState
    mode        Mode
}

type Config struct {
    RNG      rand.RNG
    Sink     trace.Sink
    Registry *registry.Registry
}

func NewGame(cfg Config, s *state.State) *Game
```

`State` is passed to `NewGame` separately (not in `Config`). `NewGame` wraps the provided `Sink` in a `MultiSink` together with a `CaptureSink` for snapshot log draining; all subsequent logging goes through the combined sink.

`Game` provides lookup closures that the resolve package needs:

```go
func (g *Game) CombatantLookup(id types.ActorID) (resolve.Combatant, bool)
func (g *Game) ActivatorLookup(id types.ActorID) (resolve.Activator, bool)
func (g *Game) HoarderLookup(id types.ActorID) (resolve.Hoarder, bool)
func (g *Game) ReactorLookup(id types.ActorID) (resolve.Reactor, bool)
```

`ActorPosLookup` is provided directly as `g.state.World.PosOf`. All lookup methods wrap `g.state.Actors[id]` — `*state.Actor` satisfies all four resolve interfaces.

```go
func (g *Game) AddController(actorID types.ActorID, c controller.Controller)
```

Maps an actor to its controller. The server calls `NextIntent` on the controller for each turn.

---

## Server (`server.go`)

The `Server` wraps `Game` with a communication layer.

```go
type Server struct {
    game    *Game
    cmds    <-chan Command
    events  chan<- ServerEvent
    intents chan CommandIntent
    mu      sync.RWMutex
    snap    Snapshot
}

type ServerCtx struct {
    Cancel       bool
    CancelReason string
}

func NewServer(g *Game, cmds <-chan Command, evs chan<- ServerEvent) *Server
func (s *Server) Run(ctx ServerCtx) error
```

`Run()` starts the event loop goroutine and blocks in the turn loop until `ctx.Cancel` is true. Returns an error if `ctx.CancelReason` is set.

The `intents` channel is an internal bridge: the event loop goroutine forwards `CommandIntent` values from `cmds` to `intents`, which the turn loop reads when blocked on player input.

### Event Loop

The event loop goroutine (`eventLoop()`) runs in a separate goroutine:
1. Reads from `s.cmds` channel.
2. For `CommandJoin`: sends the current cached `s.snap` to `s.events`.
3. For `CommandIntent`: forwards to `s.intents` for the turn loop to consume.

### Turn Execution

```go
func (s *Server) runCombatTurn(ctx ServerCtx) error
func (s *Server) runExplorationTurn(ctx ServerCtx) error
```

**Combat turn:**
1. Get the current actor's controller.
2. For `PlayerController` (sentinel): block reading `s.cmds` for `CommandIntent` from that actor.
3. For `AIController`: call `NextIntent(controllerCtx, turnCtx)`.
4. If intent is nil: skip turn.
5. Route intent → events → Apply.
6. Repeat until the actor has no more actions (or passes).
7. Advance turn.

**Exploration turn:** similar but without initiative — actors cycle in order.

---

## Command / ServerEvent Protocol (`command.go`)

```go
type Command interface {
    Type() command  // exported method, unexported return type
}

type CommandIntent struct {
    ActorID types.ActorID
    Intent  intent.Intent
}
func (c CommandIntent) Type() command { return CommandTypeIntent }

type CommandJoin struct{}
func (c CommandJoin) Type() command { return CommandTypeJoin }
```

```go
type ServerEvent interface {
    Type() event
}

type EventSnapshot struct {
    Snapshot Snapshot
}
func (e EventSnapshot) Type() event { return EventTypeSnapshot }

type EventReaction struct {
    EventSnapshot
    ReactionOptions []ReactionOption
    Trigger         types.ReactionTrigger
}
func (e EventReaction) Type() event { return EventTypeReaction }
```

`ServerEvent` is an interface — both `EventSnapshot` and `EventReaction` implement it. The client type-switches on `Type()` to handle snapshots vs reaction prompts.

`ReactionOption` implements the bubbletea `list.Item` interface (`Title()`, `Description()`, `FilterValue()`) for direct use in the TUI list.

The client sends `Command` values over the `cmds` channel. The server responds with `ServerEvent` values over the `events` channel. This is an in-process channel protocol — not a network protocol. The client and server run in the same process connected by Go channels.

---

## Snapshot (`snapshot.go`)

```go
type Snapshot struct {
    Actors        map[types.ActorID]ActorSnapshot
    Mode          Mode
    Combat        CombatSnapshot
    Exploration   ExplorationSnapshot
    WorldSnapshot WorldSnapshot
    LogEvents     []trace.Event  // drained from CaptureSink each turn
}

type ActorSnapshot struct {
    ID         types.ActorID
    Name       string
    HP         int
    MaxHP      int
    Dead       bool
    WeaponName string
    ArmorName  string
}

type WorldSnapshot struct {
    Width, Height int
    ActorPos      map[types.ActorID]types.Pos
}

type CombatSnapshot struct {
    Order   []types.ActorID  // initiative order
    Current types.ActorID    // actor whose turn it is
    Round   int
}

type ExplorationSnapshot struct {
    Order   []types.ActorID
    Current types.ActorID
}
```

Snapshots are built under `sync.RWMutex`. The snapshot is rebuilt after each turn and cached in `s.snap`. `CommandJoin` responses use the cached snapshot — new clients get an immediate state view without waiting for the next turn.

**Log draining:** `Snapshot()` calls `g.capture.Events` to collect trace events emitted during the turn, filters by `SendToBridge()`, then calls `g.capture.Reset()`. The collected events are attached to `Snapshot.LogEvents`. The client displays these in the log panel.

---

## Mode (`mode.go`)

```go
type Mode int

const (
    CombatMode     Mode = iota + 1  // 1
    ExplorationMode                 // 2
)
```

```go
func (g *Game) checkTransition()
func (g *Game) allEnemiesDead() bool
func (g *Game) allCombatants() []types.ActorID
func (g *Game) allEnemies() []types.ActorID
```

`checkTransition()` is called after each turn:
- If in `CombatMode` and `allEnemiesDead()`: transition to `ExplorationMode` via `EndCombat()` + `StartExploration()`.

Exploration → Combat transition is handled inside `runExplorationTurn`: when `events.TypeAttack` appears in a turn's event list, `EndExploration()` + `StartCombat()` are called immediately.

`allEnemies()` uses `rules.IsHostile` for faction checks.

---

## Turn Management (`turn.go`)

```go
func (g *Game) CurrentActor() types.ActorID
func (g *Game) AdvanceTurn()
```

In combat mode: tracks an index into the initiative order slice. `AdvanceTurn()` increments the index; wrapping back to 0 increments the round counter.

In exploration mode: wraps an index across all actors. No round counter — actors cycle in the order established by `StartExploration`.

---

## Apply and Route (`apply.go`, `route.go`)

```go
func (g *Game) Apply(events []events.Event) {
    for _, e := range events {
        state.Reduce(g.state, e)
    }
}
```

```go
func (g *Game) Route(intent intent.Intent) ([]events.Event, error) {
    // Route delegates to g.resolveCtx() which provides all five lookups:
    // CombatantLookup, ActivatorLookup, HoarderLookup, ReactorLookup, ActorPosLookup
    switch v := i.(type) {
    case intent.IntentAttack:   return resolve.ResolveAttackIntent(g.resolveCtx(), v)
    case intent.IntentActivate: return resolve.ResolveActivateIntent(g.resolveCtx(), v)
    case intent.IntentMove:     return resolve.ResolveMoveIntent(g.resolveCtx(), v)
    case intent.IntentReact:    return resolve.ResolveReactIntent(g.resolveCtx(), v)
    case intent.IntentEndTurn:  return resolve.ResolveEndTurnIntent(g.resolveCtx(), v)
    }
    return nil, ErrUnknownIntent
}
```

---

## Exploration State (`exploration.go`)

```go
type ExplorationState struct {
    order []types.ActorID
    index int
}

func (g *Game) StartExploration(participants []types.ActorID)
func (g *Game) EndExploration()  // stub (no cleanup yet)
```

`StartExploration` calls `roll.SortedInititiave` to establish actor order (initiative rolls determine the cycle order even in exploration), sets `g.mode = ExplorationMode`, and initializes `g.exploration`. No round counter — exploration has no concept of rounds.

`checkTransition` calls `StartExploration` with all `PlayerController` actors when transitioning out of combat.

---

## Trace Events (`events.go`)

```go
type RouteError struct {
    trace.EventRaw
    Err error
}

func NewRouteError(err error) *RouteError
```

`RouteError` is a `trace.Event` implementation that wraps a routing error. Unlike `EventRaw`, it sets `SendToBridge() = true` — routing errors are player-visible (e.g., "can't attack: no action remaining"). The server emits one via `g.sink.Emit(NewRouteError(err))` whenever `Route()` returns an error, so the UI log shows it.

---

## Combat State (`combat.go`)

```go
type CombatState struct {
    order []types.ActorID  // sorted by initiative roll descending
    index int
    round int
}

func (g *Game) StartCombat(participants []types.ActorID)
func (g *Game) EndCombat()  // stub (no cleanup yet)
```

`StartCombat` calls `roll.SortedInititiave` to establish turn order, sets `g.mode = CombatMode`, and initializes `g.combat`. It does not emit any events; `TurnStarted` is emitted by the first `AdvanceTurn()` call.

---

## What Is Missing

- **`EndCombat`** — stub; no cleanup logic.
- **`EndExploration`** — stub.
- **Spell routing** — `Route()` has no case for `IntentCast`.
- **`OnTurnEnd` dispatch** — needed for Raging dispel and other end-of-turn features.

---

## Next Steps

- Dispatch `OnTurnEnd` hooks from the turn loop (needed for Raging dispel).
- Implement `EndCombat` with proper state cleanup.
- Add `IntentCast` case to `Route()` once `resolve_spell.go` exists.
