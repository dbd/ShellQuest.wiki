# Plan: Spell Casting in the TUI

## Context

The TUI already has a target picker for melee/ranged attacks. Spell casting must follow the same pattern but with an extra selection step (pick spell, then pick target/position) and four distinct targeting modes. Before wiring the UI, `PreparedSpells` must be moved into `ClassProgress` so each prepared spell is attributed to the class it was prepared through — this is required to correctly populate `IntentCast.ClassKey` and to show correct duplicates when a multiclass actor has the same spell prepared through two classes.

---

## Step 0: Refactor — move PreparedSpells into ClassProgress

### `internal/domain/types/class.go`

Add `PreparedSpells []SpellKey` to `ClassProgress`:

```go
type ClassProgress struct {
    Class          ClassKey
    Level          int
    KnownSpells    []SpellKey    // pool available to prepare from
    PreparedSpells []SpellKey    // active selection (cantrips and leveled spells)
}
```

### `internal/domain/state/actor.go`

- Remove `preparedSpells []types.SpellKey` field
- Remove `HintPreparedSpells` Param entry
- Update `PreparedSpells()` to be a computed flattener over all class progressions — returns duplicates across classes (intentional: a spell appearing twice signals the actor has it prepared through two classes):

```go
func (a *Actor) PreparedSpells() []types.SpellKey {
    var out []types.SpellKey
    for _, cp := range a.classes {
        out = append(out, cp.PreparedSpells...)
    }
    return out
}
```

`SpellClass()` is unchanged — it checks `KnownSpells`, which is still correct for resolver validation.

The class save handler already owns `ClassProgress` serialization, so `PreparedSpells` is automatically saved/loaded.

---

## Prerequisites (all phases)

### 1. Snapshot additions — `internal/game/snapshot.go`

Add to `ActorSnapshot`:
```go
Effects    []types.Effect
TurnBudget types.TurnBudget
SpellSlots [10]int
PreparedSpells []PreparedSpellEntry  // replaces []types.SpellKey
```

Add type (can live in `snapshot.go`):
```go
type PreparedSpellEntry struct {
    SpellKey types.SpellKey
    ClassKey types.ClassKey
}
```

Populate in `Snapshot()`:
- `Effects` — `actor.Effects()` flattened to value slice
- `TurnBudget` — `actor.TurnBudget()`
- `SpellSlots` — `actor.SpellSlotsRemaining()`
- `PreparedSpells` — iterate `actor.Classes()`, for each class iterate `classProgress.PreparedSpells`, emit `PreparedSpellEntry{SpellKey, ClassKey}` — preserves duplicates

Remove the old `PreparedSpells []types.SpellKey` field from `ActorSnapshot`.

### 2. ActorFrame additions — `internal/client/actor.go`

Mirror new snapshot fields on `ActorFrame`. Add methods so `ActorFrame` implements `rules.Caster`:

```go
func (a ActorFrame) TurnBudget() types.TurnBudget { return a.turnBudget }
func (a ActorFrame) HasAnyEffect(e []types.EffectType) bool { ... }
func (a ActorFrame) SpellSlotsRemaining() [10]int { return a.spellSlots }
```

Change `PreparedSpells []types.SpellKey` → `PreparedSpells []game.PreparedSpellEntry`.

### 3. Client changes — `internal/client/client.go`

- **`ValidSpells() []SpellItem`** — iterate `CurrentActorFrame().PreparedSpells` (each entry carries `ClassKey`), look up spec via `frame.Registry.Spells.Get(entry.SpellKey)`, include where `rules.CanCast(actorFrame, spec.Level, entry.SpellKey)` is true. `SpellItem.ClassKey` comes from the entry.
- **Fix `Cast()`** — send `intent.IntentCast{CasterID, TargetIDs, Pos, SpellKey, ClassKey, SlotLevel, Cost}` (not `IntentAttack`).
- **Gate `A` key** — model calls `rules.HasAttack(m.frame.CurrentActorFrame)`.

### 4. `internal/client/lists.go`

Add `ClassKey types.ClassKey` to `SpellItem`.

### 5. Existing model bugs — `internal/ui/tui/model.go`

- `q` in `SpellSelectPending` block: `TargetingPending = false` → `SpellSelectPending = false`
- `sel.ID` doesn't exist on `SpellItem` → `sel.Key`
- `enter` calls `m.cl.Attack(sel.ID)` → see Phase 1
- `View()` missing `SpellSelectPending` branch → add (same pattern as `TargetingPending`)

Add `S` key binding: call `ValidSpells()`, if non-empty set `SpellSelectPending = true` / `SpellOptions`.

### 6. Model new fields

```go
selectedSpell   *client.SpellItem
selectedTargets []types.ActorID
targetPicksLeft int
```

---

## Phase 1: Single target — Firebolt (`TargetActor`)

**Spell select enter handler:**
```
selectedSpell = &sel
SpellSelectPending = false
targets = m.cl.ValidTargets(sel.Spec.TargetingSpec)
if len(targets) == 0 → log error, return
TargetingOptions = targets
targetPicksLeft = 1
TargetingPending = true
```

**Target confirm enter handler** (augment existing):
```
if selectedSpell != nil:
    m.cl.Cast([]ActorID{sel.ID}, types.Pos{}, selectedSpell.Key,
               selectedSpell.Spec.Level, selectedSpell.Spec.Cost,
               selectedSpell.ClassKey)
    selectedSpell = nil
    selectedTargets = nil
else:
    m.cl.Attack(sel.ID)   // existing path unchanged
```

---

## Phase 2: Multi-target — Magic Missile (`TargetMultiActor`)

**Spell select enter handler** (branch on `spec.TargetingSpec.Mode`):
```
if TargetMultiActor:
    targetPicksLeft = spec.Scaling.TargetPerLevel[spec.Level]
    // same as Phase 1 for opening target picker
```

**Target confirm enter handler:**
```
selectedTargets = append(selectedTargets, sel.ID)
targetPicksLeft--
if targetPicksLeft > 0:
    // keep TargetingPending = true; repopulate same list
    return
m.cl.Cast(selectedTargets, ...)
```

**Target picker title** — pass `targetPicksLeft` through `RenderCtx` (add `TargetPicksLeft int`) and show "Select target (N remaining)" in `renderTargetPicker` when > 1.

---

## Phase 3: No picker — Thunderwave (`TargetArea`, `CasterOrigin: true`)

**Spell select enter handler:**
```
if TargetArea && spec.TargetingSpec.AreaSpec.CasterOrigin:
    pos, _ = m.cl.PlayerPos()
    m.cl.Cast(nil, pos, sel.Key, sel.Spec.Level, sel.Spec.Cost, sel.ClassKey)
    SpellSelectPending = false
    selectedSpell = nil
    return
```

---

## Phase 4: Tile picker — Burning Hands (`TargetArea`, `CasterOrigin: false`)

**New model fields:**
```go
tilePickPending bool
cursorPos       types.Pos
```

**Spell select enter handler:**
```
if TargetArea && !spec.TargetingSpec.AreaSpec.CasterOrigin:
    selectedSpell = &sel
    SpellSelectPending = false
    cursorPos, _ = m.cl.PlayerPos()
    tilePickPending = true
    return
```

**Tile pick key handler** (checked before movement):
```
w/a/s/d  → move cursorPos ±1 tile (clamped to map bounds)
enter    → Cast(nil, cursorPos, ...); tilePickPending = false; selectedSpell = nil
q        → tilePickPending = false; selectedSpell = nil
```

**Map render** — add `TilePickPending bool` and `CursorPos types.Pos` to `RenderCtx`. In `renderMap`, draw a highlight glyph at `(cursorPos.X - camX, cursorPos.Y - camY)` when in viewport.

---

## Files modified

| File | Changes |
|---|---|
| `internal/domain/types/class.go` | Add `PreparedSpells []SpellKey` to `ClassProgress` |
| `internal/domain/state/actor.go` | Remove `preparedSpells` field + Param, rewrite `PreparedSpells()` as computed flattener |
| `internal/game/snapshot.go` | Add `Effects`, `TurnBudget`, `SpellSlots`; replace `PreparedSpells` with `[]PreparedSpellEntry` |
| `internal/client/actor.go` | Mirror new fields; add `rules.Caster` methods to `ActorFrame` |
| `internal/client/client.go` | `ValidSpells()`, fix `Cast()`, gate `A` with `rules.HasAttack` |
| `internal/client/lists.go` | Add `ClassKey` to `SpellItem` |
| `internal/ui/tui/model.go` | Bug fixes, `S` key, new model fields, all phase handlers, `View()` branch |
| `internal/ui/tui/cast.go` | Update `renderSpellPicker` if needed |
| `internal/ui/tui/targets.go` | Show picks-remaining in title |
| `internal/ui/tui/render.go` | Add `TilePickPending`, `CursorPos`, `TargetPicksLeft` to `RenderCtx` |
| `internal/ui/tui/mapview.go` | Cursor overlay when tile pick active |

---

## Verification

```
make build
```

Then manually test each phase:
1. **Firebolt** — `S` → select Firebolt → target picker → confirm → log shows `IntentCast` with `TargetIDs[0]`
2. **Magic Missile** — `S` → select Magic Missile → pick 3 targets (same target allowed) → log shows `IntentCast` with 3 `TargetIDs`
3. **Thunderwave** — `S` → select Thunderwave → immediate cast, `Pos` = caster tile
4. **Burning Hands** — `S` → select Burning Hands → tile cursor on map, WASD moves it, enter sends `IntentCast` with `Pos`
5. **Condition gating** — `A` blocked when `rules.HasAttack` false; `S` shows empty list when `rules.CanCast` false for all spells
