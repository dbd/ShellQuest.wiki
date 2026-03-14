# Plan: Vertical Slice — Bubble Tea TUI

## Context
The game loop, server, and domain are wired but the UI is a stub (hardcoded attack intent, draining events into `/dev/null`). This plan replaces that stub with a real Bubble Tea TUI so the player can see the game state and send commands.

The TUI reads only `game.Snapshot` received over a channel. Server and TUI share no pointers. Trace events emitted during resolve/reduce are included in the snapshot (they are produced server-side and consumed client-side as a batch per turn).

---

## Layout

```
┌─ Sidebar (25%) ─┬──── Map (50%) ────┬─ Log (25%) ─┐
│ Bobert           │  . . . . . . .   │ [Combat]     │
│ HP: 20/30        │  . @ . . . . .   │ AttackRoll   │
│ Weapon: —        │  . . . . E . .   │ DamageApply  │
│ Armor:  —        │  . . . . . . .   │ Gorwin turn  │
│                  │                  │              │
│ Hostiles:        │  f=attack        │              │
│ Gorwin  30/30    │  .=wait  q=quit  │              │
└──────────────────┴──────────────────┴──────────────┘
```

---

## Phase 1 — Extend Snapshot

**Files:** `internal/game/snapshot.go`, `internal/game/game.go`

### `internal/game/snapshot.go`

```go
type ActorSnapshot struct {
    ID         types.ActorID
    Name       string
    HP         int
    MaxHP      int
    Dead       bool
    Allegiance types.Allegiance
    Pos        types.Pos
    WeaponName string // empty if none equipped
    ArmorName  string // empty if none equipped
}

type WorldSnapshot struct {
    Width  int
    Height int
}

type Snapshot struct {
    Actors      map[types.ActorID]ActorSnapshot
    World       WorldSnapshot
    Logs        []trace.Event // trace events from this turn's resolve/reduce
    Mode        Mode
    Combat      CombatSnapshot
    Exploration ExplorationSnapshot
}

func (g *Game) Snapshot() Snapshot {
    as := make(map[types.ActorID]ActorSnapshot)
    for _, a := range g.state.Actors {
        snap := ActorSnapshot{
            ID:         a.ID(),
            Name:       a.Name(),
            HP:         a.HP(),
            MaxHP:      a.MaxHP(),
            Dead:       a.IsDead(),
            Allegiance: a.Allegiance(),
            Pos:        g.state.World.ActorPos[a.ID()], // zero value if not placed
        }
        if w := a.EquippedWeapon(); w != nil {
            snap.WeaponName = w.Name()
        }
        if ar := a.EquippedArmor(); ar != nil {
            snap.ArmorName = ar.Name()
        }
        as[a.ID()] = snap
    }

    // Drain and reset the per-turn capture sink.
    logs := make([]trace.Event, len(g.capture.Events))
    copy(logs, g.capture.Events)
    g.capture.Reset()

    s := Snapshot{
        Actors: as,
        World:  WorldSnapshot{Width: g.state.World.Width, Height: g.state.World.Height},
        Logs:   logs,
    }
    // ... existing combat/exploration switch ...
    return s
}
```

### `internal/game/game.go`

Add `capture *trace.CaptureSink` field. In `NewGame`, wrap the provided sink in a `MultiSink`:

```go
type Game struct {
    // ... existing fields ...
    sink    trace.Sink
    capture *trace.CaptureSink
}

func NewGame(cfg Config, s *state.State) *Game {
    capture := trace.NewCaptureSink()
    sink := trace.NewMultiSink(cfg.Sink, capture)
    return &Game{
        // ... existing fields ...
        sink:    sink,
        capture: capture,
    }
}
```

---

## Phase 2 — Wire `cmd/spsq/main.go`

Remove the stub drain goroutine and the hardcoded attack loop. Replace with:

```go
func main() {
    // ... existing setup through g.StartCombat(...) unchanged ...

    cmds := make(chan game.Command)
    evts := make(chan game.ServerEvent, 1)

    srv := game.NewServer(g, cmds, evts)
    go func() {
        if err := srv.Run(game.ServerCtx{}); err != nil {
            sink.Emit(&trace.EventRaw{Lvl: trace.Error, Name: err.Error()})
        }
    }()

    m := ui.NewModel(ba.ID(), cmds, evts)
    if _, err := tea.NewProgram(m, tea.WithAltScreen()).Run(); err != nil {
        panic(err)
    }
}
```

---

## Phase 3 — `internal/ui/` Package

### `internal/ui/model.go`

```go
package ui

import (
    tea "github.com/charmbracelet/bubbletea"
    "github.com/charmbracelet/lipgloss"
    "github.com/dbd/ShellQuest/internal/domain/intent"
    "github.com/dbd/ShellQuest/internal/domain/types"
    "github.com/dbd/ShellQuest/internal/game"
    "github.com/dbd/ShellQuest/internal/trace"
)

const logCap = 200

type serverEventMsg struct{ evt game.ServerEvent }

func waitForServerEvent(evts <-chan game.ServerEvent) tea.Cmd {
    return func() tea.Msg { return serverEventMsg{evt: <-evts} }
}

type Model struct {
    width, height int
    snapshot      game.Snapshot
    playerID      types.ActorID
    cmds          chan<- game.Command
    evts          <-chan game.ServerEvent
    logBuf        []trace.Event
}

func NewModel(playerID types.ActorID, cmds chan<- game.Command, evts <-chan game.ServerEvent) Model {
    return Model{playerID: playerID, cmds: cmds, evts: evts}
}

func (m Model) Init() tea.Cmd {
    return waitForServerEvent(m.evts)
}

func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.WindowSizeMsg:
        m.width, m.height = msg.Width, msg.Height

    case serverEventMsg:
        m.snapshot = msg.evt.Snapshot
        m.logBuf = append(m.logBuf, m.snapshot.Logs...)
        if len(m.logBuf) > logCap {
            m.logBuf = m.logBuf[len(m.logBuf)-logCap:]
        }
        return m, waitForServerEvent(m.evts)

    case tea.KeyMsg:
        switch msg.String() {
        case "q", "ctrl+c":
            return m, tea.Quit
        case "f":
            // find nearest hostile and attack
            target := m.nearestHostile()
            if target != types.InvalidActorID {
                go func() {
                    m.cmds <- game.Command{
                        ActorID: m.playerID,
                        Intent:  intent.IntentAttack{AttackerID: m.playerID, DefenderID: target},
                    }
                }()
            }
        case ".", " ":
            go func() { m.cmds <- game.Command{ActorID: m.playerID, Intent: nil} }()
        }
    }
    return m, nil
}

func (m Model) View() string {
    sideW := m.width / 4
    logW := m.width / 4
    mapW := m.width - sideW - logW

    sidebar := renderSidebar(m.snapshot, m.playerID, sideW, m.height)
    mapv := renderMap(m.snapshot, m.playerID, mapW, m.height)
    logv := renderLog(m.logBuf, logW, m.height)

    return lipgloss.JoinHorizontal(lipgloss.Top, sidebar, mapv, logv)
}

// nearestHostile returns the closest non-player-allegiance live actor ID,
// or types.InvalidActorID if none.
func (m Model) nearestHostile() types.ActorID {
    player, ok := m.snapshot.Actors[m.playerID]
    if !ok {
        return types.InvalidActorID
    }
    best := types.InvalidActorID
    bestDist := int(^uint(0) >> 1)
    for id, a := range m.snapshot.Actors {
        if id == m.playerID || a.Dead || a.Allegiance == player.Allegiance {
            continue
        }
        dx := a.Pos.X - player.Pos.X
        dy := a.Pos.Y - player.Pos.Y
        if dx < 0 { dx = -dx }
        if dy < 0 { dy = -dy }
        d := dx + dy
        if d < bestDist {
            bestDist = d
            best = id
        }
    }
    return best
}
```

### `internal/ui/sidebar.go`

```go
package ui

import (
    "fmt"
    "strings"

    "github.com/charmbracelet/lipgloss"
    "github.com/dbd/ShellQuest/internal/domain/types"
    "github.com/dbd/ShellQuest/internal/game"
)

func renderSidebar(snap game.Snapshot, playerID types.ActorID, width, height int) string {
    style := lipgloss.NewStyle().
        Width(width).Height(height).
        Border(lipgloss.NormalBorder(), false, true, false, false)

    var b strings.Builder

    if p, ok := snap.Actors[playerID]; ok {
        fmt.Fprintf(&b, "%s\n", p.Name)
        fmt.Fprintf(&b, "HP: %d/%d\n", p.HP, p.MaxHP)
        weapon := p.WeaponName
        if weapon == "" { weapon = "—" }
        armor := p.ArmorName
        if armor == "" { armor = "—" }
        fmt.Fprintf(&b, "Weapon: %s\n", weapon)
        fmt.Fprintf(&b, "Armor:  %s\n", armor)
    }

    b.WriteString("\nHostiles:\n")
    player := snap.Actors[playerID]
    for id, a := range snap.Actors {
        if id == playerID || a.Allegiance == player.Allegiance {
            continue
        }
        status := ""
        if a.Dead { status = " (dead)" }
        fmt.Fprintf(&b, "  %s  %d/%d%s\n", a.Name, a.HP, a.MaxHP, status)
    }

    return style.Render(b.String())
}
```

### `internal/ui/mapview.go`

```go
package ui

import (
    "strings"

    "github.com/charmbracelet/lipgloss"
    "github.com/dbd/ShellQuest/internal/domain/types"
    "github.com/dbd/ShellQuest/internal/game"
)

func renderMap(snap game.Snapshot, playerID types.ActorID, width, height int) string {
    style := lipgloss.NewStyle().Width(width).Height(height)

    // Build position → glyph map from actors.
    glyphs := make(map[types.Pos]rune)
    player := snap.Actors[playerID]
    for id, a := range snap.Actors {
        var g rune
        switch {
        case a.Dead:
            g = 'x'
        case id == playerID:
            g = '@'
        case a.Allegiance == player.Allegiance:
            g = 'A'
        default:
            g = 'E'
        }
        glyphs[a.Pos] = g
    }

    var b strings.Builder
    for y := 0; y < snap.World.Height; y++ {
        for x := 0; x < snap.World.Width; x++ {
            if g, ok := glyphs[types.Pos{X: x, Y: y}]; ok {
                b.WriteRune(g)
            } else {
                b.WriteByte('.')
            }
            if x < snap.World.Width-1 {
                b.WriteByte(' ')
            }
        }
        b.WriteByte('\n')
    }
    b.WriteString("\nf=attack  .=wait  q=quit")

    return style.Render(b.String())
}
```

### `internal/ui/logview.go`

```go
package ui

import (
    "fmt"
    "strings"

    "github.com/charmbracelet/lipgloss"
    "github.com/dbd/ShellQuest/internal/trace"
)

func renderLog(logs []trace.Event, width, height int) string {
    style := lipgloss.NewStyle().
        Width(width).Height(height).
        Border(lipgloss.NormalBorder(), false, false, false, true)

    // Show only the last N entries that fit.
    maxLines := height - 2
    if maxLines < 1 { maxLines = 1 }
    if len(logs) > maxLines {
        logs = logs[len(logs)-maxLines:]
    }

    var b strings.Builder
    for _, e := range logs {
        fmt.Fprintf(&b, "[%s] %s\n", e.Scope(), e.Kind())
    }

    return style.Render(b.String())
}
```

---

## Modified Files Summary

| File | Change |
|------|--------|
| `internal/game/game.go` | Add `capture *trace.CaptureSink`; wrap sink in `MultiSink` in `NewGame` |
| `internal/game/snapshot.go` | Add `Pos`, `Allegiance`, weapon/armor names, `WorldSnapshot`, `Logs` |
| `cmd/spsq/main.go` | Replace stub drain + hardcoded loop with `tea.NewProgram(ui.NewModel(...))` |

## New Files

| File | Purpose |
|------|---------|
| `internal/ui/model.go` | Root model, message types, key handling, layout |
| `internal/ui/sidebar.go` | Left panel: player stats + hostile list |
| `internal/ui/mapview.go` | Center panel: ASCII grid |
| `internal/ui/logview.go` | Right panel: recent trace events |

## Dependencies to Add

```
go get github.com/charmbracelet/bubbletea
go get github.com/charmbracelet/lipgloss
```

---

## Verification

1. `make build` — compiles cleanly
2. `./spsq` → TUI opens, 3 panels visible
3. Gorwin (AI) acts automatically; log panel shows trace events
4. Press `f` → attack Gorwin; sidebar HP decrements; log shows the roll
5. Press `q` → exits cleanly
6. `spsq.log` has JSON lines (FileSink still active via MultiSink)
