# Deterministic AI Target Selection

## Context

The AI iterates `state.Actors` (a map), making target selection non-deterministic. This is the
last issue in Milestone 1: Combat Correctness. Fix in four steps, each leaving the build and
tests green: (1) sort candidates by distance, (2) add the `faction` package, (3) wire groups
onto Actor, (4) replace the `IsHostile` stub and assign groups to existing actors.

---

## Step 1 — Deterministic sorting ✓

**Files:** `internal/domain/controller/ai.go`, `internal/domain/world/query.go`

`ClosestActors` sorts by distance ascending with `ActorID` as tiebreak via a single compound
comparator. AI iterates the sorted list and picks the first hostile actor. Dead-code removed.
Determinism test runs 100 iterations over two equidistant targets and asserts consistent
selection.

---

## Step 2 — Add `internal/domain/faction/` package

Nothing imports this package yet; it compiles in isolation. No existing files are modified.

**`internal/domain/types/faction.go`** — add alongside existing content:
- Add `type GroupKey string` and named `GroupKey` constants.
- Leave `FactionID`, old named constants, and `Allegiance` struct in place — removed in step 3.

**`internal/domain/faction/group.go`** — new file:
```go
type Group interface {
    Key()  types.GroupKey
    Name() string
    IsHostileTo(groups []Group) bool
}

type StaticGroup struct {
    key       types.GroupKey
    name      string
    hostileTo []types.GroupKey  // keys only — no cross-var references
}

func New(key types.GroupKey, name string, hostileTo ...types.GroupKey) *StaticGroup

func (g *StaticGroup) IsHostileTo(groups []Group) bool {
    // true if any group's key appears in g.hostileTo
}
```

**`internal/domain/faction/builtin.go`** — new file, named group vars + switch-based Lookup:
```go
var Goblin     = New(KeyGoblin,     "Goblin",     KeyAdventurer, KeyGuard, KeyTownsfolk)
var Bandit     = New(KeyBandit,     "Bandit",     KeyAdventurer, KeyGuard)
var Guard      = New(KeyGuard,      "Guard",      KeyGoblin, KeyBandit)
var Adventurer = New(KeyAdventurer, "Adventurer", KeyGoblin, KeyBandit)
var Townsfolk  = New(KeyTownsfolk,  "Townsfolk")
var Neutral    = New(KeyNeutral,    "Neutral")
var Undead     = New(KeyUndead,     "Undead",     KeyAdventurer, KeyGuard, KeyTownsfolk, KeyCivilized)
var Beast      = New(KeyBeast,      "Beast")
var Civilized  = New(KeyCivilized,  "Civilized")

func Lookup(k types.GroupKey) (Group, bool) {
    switch k {
    case KeyGoblin:     return Goblin, true
    case KeyAdventurer: return Adventurer, true
    // ... etc
    default:            return nil, false
    }
}
```
Adjust hostile lists as needed — these are starting defaults.

Add tests for `StaticGroup.IsHostileTo` (overlapping and non-overlapping group lists).

`make test && make build` must pass after this step.

---

## Step 3 — Wire groups onto Actor

**`internal/domain/faction/groups.go`** — add `Lookup`:
```go
func Lookup(k types.GroupKey) (Group, bool) {
    switch k {
    case types.GroupKeyGoblin:     return Goblin, true
    case types.GroupKeyAdventurer: return Adventurer, true
    // ... etc
    default:                       return nil, false
    }
}
```

**`internal/domain/state/actor.go`**
- Replace `allegiance types.Allegiance` field with `groups []faction.Group`.
- Add `Groups() []faction.Group` method (Factioner interface is still empty — no interface
  change yet, this just prepares the method).
- Update `ToParams()` serialization:
  - `Get`: return `[]types.GroupKey` derived from each group's `Key()`
  - `Set`: receive `[]types.GroupKey`, look up each via `faction.Lookup`, set `a.groups`
- Add a setter for assigning groups at spawn time.

**`internal/domain/types/faction.go`** — now remove `FactionID`, old named constants, and
old `Allegiance` struct. Keep `GroupKey` and its constants.

**`internal/domain/types/param.go`** — update or remove `HintAllegiance` as appropriate.

**`internal/adapters/save/save.go`** — update the allegiance remarshal to use `[]types.GroupKey`.

**`internal/domain/types/param_test.go`** — update allegiance tests to match new type.

`make test && make build` must pass after this step.

---

## Step 4 — Implement real IsHostile and assign groups

**`internal/domain/rules/rules.go`**
- Add `Groups() []faction.Group` to `Factioner` interface.
- Implement `IsHostile`:
  ```go
  func IsHostile(source, target Factioner) bool {
      for _, g := range source.Groups() {
          if g.IsHostileTo(target.Groups()) {
              return true
          }
      }
      return false
  }
  ```
- Add import: `internal/domain/faction`

**Assign groups to existing actor construction sites** — search for all sites where actors are
constructed and assign appropriate groups. At minimum: player actors need `faction.Adventurer`,
goblin NPCs need `faction.Goblin`. Actors with no groups assigned are hostile to nobody (safe
default — no silent bugs).

**`internal/game/mode.go`** — `allCombatants` and `allEnemies` already call `rules.IsHostile`,
no signature change needed. Verify behaviour is correct with real hostility values.

Add tests for:
- `rules.IsHostile` with actors of known groups
- `ai.NextIntent` returns the same target given identical state (determinism)

`make test && make build` must pass after this step.
