# Class Resource System and Roll Prompting

## Context

Tactical Mind (Fighter subclass) needs to consume Second Wind's resource mid-roll to optionally add a d10 to a failed ability check. Two things were missing:

1. **Shared class resource system** — Second Wind's `used`/`uses` live on the feature struct and are invisible to other features. Resources need to live on `ClassProgress` so any feature in the same class can read and share them.
2. **Generic roll prompting** — `roll.Context` is a dice-math primitive and should not carry actor or controller concerns. Roll hooks that need player decisions (Lucky reroll, Tactical Mind spend) need a `Prompter` interface available in the hook context.

This plan also migrates Rage as a final step since it owns the same kind of class resource.

---

## Completed

- **Phase 1** — `ResourceKey`, `Resource{Used, Uses int}`, `ClassProgress.Resources` in `types/class.go`; save deserialization updated in `adapters/save/save.go`.
- **Phase 2** — `PromptCtx` and `Prompter` in `types/prompt.go`.
- **Phase 3** — Roll hook refactor: named `roll.BeforeRoll / ModifyRoll / AfterRoll` func types; `hooks.BeforeRoll / ModifyRoll / AfterRoll` interfaces returning those func types; `hooks.RollContext{RollCtx, Prompter, Actor}`; `hooks.RollActor` interface; `feature/manager.go` cache types updated.
- **Phase 4** — `Actor.GetResource` implemented in `state/actor.go`.
- **Phase 5 (partial)** — `AIController.Prompt` done. `PlayerController.Prompt` stubbed (needs channel wiring — see steps 2/3 below).
- **Phase 6** — `resolve/utils.go` `newRollContext` wires `hooks.RollContext` with Prompter and Actor; appends returned funcs to `roll.Context` hook slices.
- **Phase 8** — Lucky migrated to new `AfterRoll(*hooks.RollContext) roll.AfterRoll` pattern.
- **Remaining steps 1–3** — RecklessAttacking signature fixed; PlayerController.PromptFunc wired; EventPrompt + sendPrompt + IntentPromptResponse in place.

---

## Remaining steps

Each step must independently pass `make build-internal` (or `make test` where noted).

---

### 4 — `Activatable.Use(ctx *UseCtx)` — 7 files

Interface change. All 7 files must change in one commit.

**`internal/domain/hooks/interfaces.go`** — add `UseCtx`, update `Activatable.Use` signature:

```go
type UseCtx struct {
    Actor RollActor // ActorIdentity + GetResource
}

type Activatable interface {
    Feature
    ActivationSpec(a types.ActorIdentity) ActivationSpec
    CanActivate(ctx *ActivationCtx) error
    Activate(ctx *ActivationCtx) (ActivationResult, error)
    Use(ctx *UseCtx)
}
```

**`internal/domain/state/reduce_feature.go`** — update call and add `hooks` import:

```go
f.Use(&hooks.UseCtx{Actor: a})
```

**`internal/domain/feature/class/secondWind.go`** — signature only: `func (f *SecondWind) Use(ctx *hooks.UseCtx)`. Body unchanged (`f.used += 1`).

**`internal/domain/feature/class/rage.go`** — same: `func (f *Rage) Use(ctx *hooks.UseCtx)`.

**`internal/domain/feature/class/actionSurge.go`** — same: `func (f *ActionSurge) Use(ctx *hooks.UseCtx)`.

**`internal/domain/feature/class/recklessAttack.go`** — same: `func (f *RecklessAttack) Use(ctx *hooks.UseCtx)`. Body stays empty.

**`internal/testutil/features.go`** — same: `func (s *StubActivatable) Use(ctx *hooks.UseCtx) {}`. Add `hooks` import.

**Verification:** `make build-internal`

---

### 5 — `events.InitClassResource` + Second Wind migration — 7 files

`ClassProgress.Resources` is never populated for new actors — only the save adapter touches it on load. `OnRest` nil-guarding silently breaks the feature for any actor that hasn't been save-loaded. Fix this first with a dedicated event, then migrate Second Wind.

**`internal/domain/events/feature.go`** — add:

```go
type InitClassResource struct {
    ActorID   types.ActorID
    ClassKey  types.ClassKey
    ResourceKey types.ResourceKey
}

func (e InitClassResource) isEvent() {}
```

**`internal/domain/state/reduce_feature.go`** — add reducer (creates entry only if absent):

```go
func reduceInitClassResource(s *State, ev events.InitClassResource) {
    a := actorFor(s, ev.ActorID)
    if a == nil {
        return
    }
    for i, cp := range a.classes {
        if cp.Class != ev.ClassKey {
            continue
        }
        if cp.Resources == nil {
            a.classes[i].Resources = make(map[types.ResourceKey]*types.Resource)
        }
        if _, ok := a.classes[i].Resources[ev.ResourceKey]; !ok {
            a.classes[i].Resources[ev.ResourceKey] = &types.Resource{}
        }
        return
    }
}
```

**`internal/domain/state/state.go`** (or wherever `Apply` dispatches events) — add case:

```go
case events.InitClassResource:
    reduceInitClassResource(s, ev)
```

**`internal/domain/resolve/`** — in the file that processes `ActivationResult.FeatureGrantIntent` (whichever `resolve/*.go` turns a FeatureGrantIntent into `events.GrantFeature`), also emit `events.InitClassResource` for every resource key in the feature's class spec. Access `ClassSpec.Resources` via registry lookup on the class key. Emit one `InitClassResource` per key before the `GrantFeature` event.

**`internal/domain/feature/class/secondWind.go`** — migrate:

- Remove `used int`, `uses int` fields.
- `CanActivate`: `res := ctx.Actor.GetResource(types.ResourceSecondWind); if res == nil || res.Used >= res.Uses { return fmt.Errorf("second wind: no uses remaining") }`
- `Use(ctx *hooks.UseCtx)`: `if res := ctx.Actor.GetResource(types.ResourceSecondWind); res != nil { res.Used++ }`
- `OnRest`: nil-guard then set from table:
  ```go
  res := ctx.Actor.GetResource(types.ResourceSecondWind)
  if res == nil {
      return nil
  }
  cl := ctx.Actor.ClassLevel(types.ClassKeyFighter)
  if ctx.LongRest {
      res.Uses = [20]int{2, 2, 2, 3, 3, 3, 3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4}[cl-1]
      res.Used = 0
  } else {
      if res.Used > 0 {
          res.Used--
      }
  }
  ```
- `ToParams`: drop `"used"` and `"uses"` entries.

**`internal/domain/feature/class/register.go`** — add SecondWind entry (currently missing; only Rage, RecklessAttack, UnarmoredDefense are registered). Add SecondWind and ActionSurge entries following the same spec pattern as the existing entries.

**Verification:** `make test`

---

### 6 — TacticalMind — 3 files

**New file `internal/domain/feature/class/tacticalMind.go`**:

```go
package class

import (
    "github.com/dbd/ShellQuest/internal/domain/hooks"
    "github.com/dbd/ShellQuest/internal/domain/roll"
    "github.com/dbd/ShellQuest/internal/domain/types"
)

type TacticalMind struct {
    id      types.FeatureInstanceID
    actorID types.ActorID
}

func (f *TacticalMind) Type() types.FeatureKey        { return types.FeatureTacticalMind }
func (f *TacticalMind) ID() types.FeatureInstanceID   { return f.id }
func (f *TacticalMind) Name() string                  { return "Tactical Mind" }
func (f *TacticalMind) Priority() int                 { return 0 }

func (f *TacticalMind) AfterRoll(ctx *hooks.RollContext) roll.AfterRoll {
    return func(rc *roll.Context) {
        if rc.RollerID != f.actorID {
            return
        }
        if rc.Type != types.RollTypeAbilityCheck {
            return
        }
        if rc.Total >= rc.DC {
            return
        }
        res := ctx.Actor.GetResource(types.ResourceSecondWind)
        if res == nil || res.Used >= res.Uses {
            return
        }
        p := &types.PromptCtx{
            Title:       "Tactical Mind",
            Description: "You failed the check. Expend a Second Wind use to add 1d10?",
            Boolean:     true,
        }
        ctx.Prompter.Prompt(p)
        if !p.Yes {
            return
        }
        res.Used++
        rc.Total += rc.Rng.Roll(10)
        rc.Success = rc.Total >= rc.DC
    }
}
```

**`internal/domain/feature/class/register.go`** — add TacticalMind entry. `FeatureTacticalMind` constant already exists in `types/feature_key.go`.

**`internal/domain/specs/class/fighter.go`** — already grants `FeatureTacticalMind` at level 2; no change needed. Verify `actorID` is wired from params in the register factory (same pattern as `RecklessAttacking` in `feature/effects/register.go` which reads actorID from params).

**Verification:** `make test`

---

### 7 — Rage migration — 3 files

Same pattern as step 5. `InitClassResource` infrastructure is already in place from step 5.

**`internal/domain/feature/class/rage.go`** — migrate:

- Remove `used`, `uses` fields.
- `CanActivate`: `GetResource(types.ResourceRage)` → `if res == nil || res.Used >= res.Uses { ... }`
- `Use(ctx *hooks.UseCtx)`: `if res := ctx.Actor.GetResource(types.ResourceRage); res != nil { res.Used++ }`
- `OnRest`: nil-guard; long rest resets from table; short rest does nothing for Rage.
- `ToParams`: drop `"used"` and `"uses"`.

**`internal/domain/specs/class/barbarian.go`** — already has `Resources: []types.ResourceKey{types.ResourceRage}`. The resolve-side InitClassResource emission added in step 5 covers Barbarian automatically via ClassSpec lookup.

**`internal/domain/feature/class/register.go`** — Rage is already registered; no new entry needed. Verify the factory function sets the fields TacticalMind-style if Rage gained any new param-derived fields.

**Verification:** `make test`

---

## End-to-end verification

1. `make test` — all tests pass
2. Manual: Fighter with Second Wind + Tactical Mind — fail an ability check, get prompted, yes → d10 added
3. Manual: Second Wind activation decrements uses; short rest decrements one; long rest resets
4. Manual: Rage tracks uses correctly across rest boundaries
5. Save/load round-trip: resource state persists through `ClassProgress.Resources`
