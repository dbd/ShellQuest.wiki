# Game & Server

Package: `internal/game`

## Purpose

The game package is the orchestration layer. It owns the authoritative `*state.State`, coordinates turn order, dispatches intents to resolvers, applies resulting events, and broadcasts snapshots to connected clients. It imports domain, controller, and trace — nothing imports it except the main binary.

---

## Game Struct (`game.go`)

```go
type Game struct {
    state       *state.State
    sink        trace.Sink
    controllers map[types.ActorID]controller.Controller
    world       *world.World
    // turn order, combat/exploration state
}

type Config struct {
    State    *state.State
    Sink     trace.Sink
    Registry *registry.Registry
}

func NewGame(cfg Config) *Game
```

`Game` provides lookup closures that the resolve package needs:

```go
func (g *Game) ActorLookup(id types.ActorID) (resolve.Combatant, bool)
func (g *Game) ActorPosLookup(id types.ActorID) (types.Pos, bool)
func (g *Game) HoarderLookup(id types.ActorID) (resolve.Combatant, bool)
```

These are passed into `resolve.Ctx` when routing an intent. They wrap `g.state.Actor()` and `g.state.World.PosOf()`.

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
    cmds    chan Command
    clients []chan ServerEvent
    mu      sync.RWMutex
    // cached snapshot, updated each turn
}

func (s *Server) Run(ctx context.Context)
```

`Run()` starts the event loop goroutine and blocks until context is cancelled.

### Event Loop

The event loop goroutine:
1. Reads from `s.cmds` channel.
2. For `CommandJoin`: sends the current cached snapshot to the requesting client.
3. For `CommandIntent`: routes the intent through `game.Route()`, applies events, and advances the turn if appropriate.
4. After each completed turn: calls `game.Apply(events)`, updates the snapshot, and broadcasts `ServerEvent{Snapshot}` to all connected clients.

### Turn Execution

```go
func (s *Server) runCombatTurn(actorID types.ActorID) error
func (s *Server) runExplorationTurn(actorID types.ActorID) error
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
type Command interface{ command() }

type CommandIntent struct {
    ActorID types.ActorID
    Intent  intent.Intent
}

type CommandJoin struct {
    Reply chan ServerEvent
}

type ServerEvent struct {
    Snapshot Snapshot
}
```

The client sends `Command` values over the `cmds` channel. The server responds with `ServerEvent` values containing the current game snapshot. This is an in-process channel protocol — not a network protocol. The client and server run in the same process connected by Go channels.

---

## Snapshot (`snapshot.go`)

```go
type Snapshot struct {
    Combat      *CombatSnapshot
    Exploration *ExplorationSnapshot
    Actors      []ActorSnapshot
    World       WorldSnapshot
    Log         []trace.Event  // drained from CaptureSink each turn
}

type ActorSnapshot struct {
    ID         types.ActorID
    Name       string
    HP, MaxHP  int
    IsPlayer   bool
    Weapon     string
    ArmorName  string
    // initiative position if in combat
}

type WorldSnapshot struct {
    Width, Height int
    ActorPos      map[types.ActorID]types.Pos
    Walls         []types.Pos
}

type CombatSnapshot struct {
    Round       int
    TurnActorID types.ActorID
    Initiative  []types.ActorID
}

type ExplorationSnapshot struct {
    // exploration-specific fields
}
```

Snapshots are read under `sync.RWMutex`. The snapshot is rebuilt after each turn and cached. `CommandJoin` responses use the cached snapshot — new clients get an immediate state view without waiting for the next turn.

**Log draining:** The game uses a `CaptureSink` to collect trace events during each turn. After turn completion, `snapshot()` calls `captureSink.Drain()` to extract accumulated events and attaches them to `Snapshot.Log`. The client displays these in the log panel.

---

## Mode (`mode.go`)

```go
type Mode int

const (
    ModeExploration Mode = iota
    ModeCombat
)
```

```go
func (g *Game) checkTransition()
func (g *Game) allEnemiesDead() bool
func (g *Game) allCombatants() []types.ActorID
func (g *Game) allEnemies() []types.ActorID
```

`checkTransition()` is called after each turn:
- If in Exploration and hostile actors are in the same area as the player: transition to Combat via `StartCombat`.
- If in Combat and `allEnemiesDead()`: transition to Exploration via `EndCombat`.

`allEnemies()` uses `rules.IsHostile` for faction checks.

---

## Turn Management (`turn.go`)

```go
func (g *Game) CurrentActor() types.ActorID
func (g *Game) AdvanceTurn()
```

In combat mode: tracks an index into the initiative order slice. `AdvanceTurn()` increments the index; wrapping back to 0 increments the round counter and calls `resetRound()`.

In exploration mode: wraps an index across all actors. No initiative — actors take turns in insertion order.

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
    ctx := resolve.Ctx{
        RNG:            g.rng,
        Sink:           g.sink,
        ActorLookup:    g.ActorLookup,
        ActorPosLookup: g.ActorPosLookup,
        HoarderLookup:  g.HoarderLookup,
    }
    switch i := intent.(type) {
    case intent.IntentAttack:   return resolve.ResolveAttackIntent(ctx, i)
    case intent.IntentActivate: return resolve.ResolveActivateIntent(ctx, i)
    case intent.IntentMove:     return resolve.ResolveMoveIntent(ctx, i)
    case intent.IntentEquip:    return resolve.ResolveEquipIntent(ctx, i)
    }
    return nil, fmt.Errorf("unknown intent: %T", intent)
}
```

---

## Combat State (`combat.go`)

```go
type CombatState struct {
    Round      int
    Initiative []types.ActorID
    TurnIndex  int
}

func (g *Game) StartCombat(combatants []types.ActorID)
func (g *Game) EndCombat()  // stub
```

`StartCombat` rolls initiative via `roll.SortedInitiative` and emits `TurnStarted` for the first actor.

---

## What Is Missing

- **Effect expiry loop** — `effect.Manager.Tick()` is not called in the turn loop; effects never expire; Raging never ends.
- **`EndCombat`** — stub; no cleanup logic, no transition back to exploration state.
- **`EndExploration`** — stub.
- **Spell routing** — `Route()` has no case for `IntentCast`.
- **Reaction window processing** — no post-event reaction broadcast.
- **`OnTurnEnd` dispatch** — needed for Raging dispel and other end-of-turn features.

---

## Next Steps

- Wire `effect.Manager.Tick()` into the turn loop after `TurnEnded` is emitted; emit `ExpireEffect` + `RemoveFeature` for expired effects.
- Dispatch `OnTurnEnd` hooks from the turn loop.
- Implement `EndCombat` with proper state cleanup.
- Add `IntentCast` case to `Route()` once `resolve_spell.go` exists.
- Add reaction window: after `Apply(events)`, collect reaction intents from non-active controllers and process each.
