# Issue 20: Targeting Modal for Player Attack Selection

## Context

Player attack hardcodes `ActorID(2)` as the defender. This plan adds a list-style targeting
modal (like the reactions picker) that shows valid enemies in range when the player presses A.
Pressing Enter confirms and sends `IntentAttack`; Escape cancels.

As a prerequisite, the snapshot is refactored to replace `WeaponName`/`ArmorName` strings with
full value structs (`WeaponSnapshot`, `ArmorSnapshot`). This gives the server the data it needs
to compute range-filtered targets, and the TUI richer display data going forward.

---

## ~~Step 1 — Inventory snapshot refactor~~ ✓ Done

`WeaponSnapshot` and `ArmorSnapshot` are defined in `internal/game/snapshot.go` and
mirrored on `ActorFrame` in `internal/client/client.go`. Sidebar uses `a.Weapon.Name` /
`a.Armor.Name` directly. No `Has*` bools — empty `Name` is the sentinel.

Actual implemented fields (trimmed to only what the client needs):

```go
type WeaponSnapshot struct {
    Name        string
    RangeNormal types.DistanceFeet
    RangeFar    types.DistanceFeet  // note: RangeFar, not RangeLong
    DamageDice  dice.Dice
    BaseDamage  int
    ToHit       int
}

type ArmorSnapshot struct {
    Name string
    AC   int
}
```

---

## Step 2 — `internal/game/snapshot.go`: add faction groups

Add `Groups []types.GroupKey` to `ActorSnapshot`. Populate in `Game.Snapshot()` by ranging
over `a.Groups()` (returns `[]faction.Group`) and appending `g.Key()` for each.

Tests pass: no callers of `ActorSnapshot` break (additive field).

---

## Step 3 — `internal/client/client.go`: add ID, groups, and CurrentActorID

Three additive changes, all in `applySnapshot()`:

1. Add `ID types.ActorID` to `ActorFrame` — copy from `a.ID` when building the slice.
2. Add `Groups []types.GroupKey` to `ActorFrame` — copy from `a.Groups`.
3. Add `CurrentActorID types.ActorID` to `Frame` — set from `c.currentActor`.

Update `client_test.go` fixture to include `ID` on the existing `ActorFrame` literal.

Tests pass: additive fields; existing assertions unchanged.

---

## Step 4 — `internal/ui/tui/render.go`: add targetsList to RenderCtx

Add `targetsList *list.Model` to `RenderCtx`. Initialize it in the same place as
`reactionsList` (same style: `list.New(nil, list.NewDefaultDelegate(), 0, 0)`).

Tests pass: compile-only change to the render context.

---

## Step 5 — `internal/ui/tui/targeting.go` (new file): modal + list item type

Define a package-private `targetItem` struct implementing `list.Item`:
- `Title()` → actor name
- `Description()` → distance string, e.g. `"5 ft"`
- Fields: `id types.ActorID`, `name string`, `distFt int`

Implement `renderTargetingModal(rctx *RenderCtx, w, h int) string` following `reactions.go`
pattern exactly (lipgloss border, title, delegate to `rctx.targetsList`).

Add a helper `validTargets(f *client.Frame) []targetItem` that performs the client-side
filtering:

```
find player ActorFrame where ID == f.CurrentActorID
playerGroups = faction.Lookup each key in player.Groups

for each actorID, pos in f.Map.ActorPos:
    candidate = ActorFrame where ID == actorID
    skip if dead or actorID == f.CurrentActorID
    candidateGroups = faction.Lookup each key in candidate.Groups
    skip if no playerGroup.IsHostileTo(candidateGroups)
    dist = f.Map.World.Distance(playerPos, pos)
    inRange = dist <= 1
    if player.Weapon.RangeNormal > 0: inRange ||= dist <= player.Weapon.RangeNormal.Tiles()
    if inRange: append targetItem{id, name, dist.Feet()}
```

Range logic mirrors `internal/domain/controller/ai.go:97-112`.

Tests pass: new file, no existing code touched.

---

## Step 6 — `internal/ui/tui/model.go`: wire targeting modal

1. Add `targeting bool` to `Model`.
2. In `Update()`, add targeting gate **before** normal key handling (same pattern as
   `ReactionPending`):
   - If `m.targeting`:
     - Up/down / j/k: delegate to `m.rctx.targetsList`
     - Enter: `m.cl.Attack(selected.id)`, set `m.targeting = false`
     - Escape / q: set `m.targeting = false`
     - Return early
   - On `"A"` key: replace hardcoded `m.cl.Attack(types.ActorID(2))` with:
     - Compute `targets := validTargets(m.frame)`
     - If empty: append `"no targets in range"` trace event to log, return
     - Else: `m.rctx.targetsList.SetItems(targets)`, set `m.targeting = true`
3. In `View()`:
   ```go
   if m.targeting {
       modal := renderTargetingModal(m.rctx, w/3, h/2)
       body = PlaceOverlayCentered(m.width/2, m.height/2, modal, body)
   }
   ```

Tests pass: TUI has no unit tests; change compiles cleanly against steps 3–5.

---

## Critical files

| Step | File | Change |
|------|------|--------|
| 2 | `internal/game/snapshot.go` | add `Groups []types.GroupKey` to `ActorSnapshot` |
| 3 | `internal/client/client.go` + `client_test.go` | add `ID`, `Groups` to `ActorFrame`; add `CurrentActorID` to `Frame` |
| 4 | `internal/ui/tui/render.go` | add `targetsList *list.Model` to `RenderCtx` |
| 5 | `internal/ui/tui/targeting.go` | new — `targetItem`, `validTargets()`, `renderTargetingModal()` |
| 6 | `internal/ui/tui/model.go` | `targeting` flag, key handling, View overlay |

---

## Verification

1. `make test` — all existing tests pass
2. `make build` — compiles clean
3. Manual smoke test:
   - Start game, enter combat
   - Press A → targeting list appears with enemy names and distances
   - Arrow keys cycle through targets
   - Enter confirms → attack resolves, log shows hit/miss
   - Press A again, then Escape → modal closes, no attack sent
   - If player has no remaining actions, A should show empty list or no modal (server returns empty `AttackTargets` when `HasAction == false`)
