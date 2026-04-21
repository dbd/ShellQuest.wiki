# Issue 25: Saving Throw Infrastructure

## Context

The auto-generated issue proposed `resolve.ResolveSave(ctx, actorID, stat, DC) (bool, []events.Event)`. This is wrong on two counts:
1. Returning `bool` alongside `[]events.Event` violates the event-sourced discipline — `SaveResult.Success` is the authoritative result
2. A saving throw is not a resolver at all — it has no action economy, doesn't consume a turn budget, and doesn't stand alone as an intent. It's a pure rules computation used as a building block inside spell and environmental trap resolvers.

The correct approach: a `rules` helper for the bonus, a new domain event for recording the outcome, and proficiency bools added directly to `types.Stats`.

## Changes

### 1. `internal/domain/types/stats.go` ✓

Prof bools interleaved with scores (score and proficiency checkbox adjacent, mirrors paper sheet):

```go
type Stats struct {
    Str     int
    StrProf bool
    Dex     int
    DexProf bool
    Con     int
    ConProf bool
    Int     int
    IntProf bool
    Wis     int
    WisProf bool
    Cha     int
    ChaProf bool
}
```

`IsProficient(stat Stat) bool` added parallel to `Modifier`. Zero values default to not proficient. **Done.**

### 2. `internal/domain/rules/rules.go` ✓

`SavingThrowBonus(actor Stater, stat types.Stat) int` — calls `Modifier(stat)` then conditionally adds `ProficiencyBonus()` via `IsProficient(stat)`. No RNG, mirrors `AttackBonus`. **Done.**

### 3. `internal/domain/events/combat.go` ✓

`events.SavingThrow` added with `TypeSavingThrow` kind constant. Fields: `ActorID`, `Stat`, `DC`, `Roll`, `Total`, `Success`. No reducer needed yet. **Done.**

### 4. `internal/domain/rules/rules_test.go` ✓

`TestSavingThrowBonus` (8 table cases: no prof, with prof, each stat) and `TestIsProficient` (8 cases: each stat true, str false, unknown stat). All pass. **Done.**


## Call Site Pattern

Calling resolvers (e.g. future `ResolveSpell`) will:

```go
roll := ctx.RNG.Intn(20) + 1
total := roll + rules.SavingThrowBonus(target, spell.SavingThrow.Stat)
success := total >= spell.SavingThrow.Difficulty
evts = append(evts, events.SaveResult{
    ActorID: targetID,
    Stat:    spell.SavingThrow.Stat,
    DC:      spell.SavingThrow.Difficulty,
    Roll:    roll,
    Total:   total,
    Success: success,
})
// branch on success to emit DealDamage / ApplyEffect etc.
```

## Critical Files

- `internal/domain/types/stats.go` — add prof bools + `IsProficient`
- `internal/domain/rules/rules.go` — add `SavingThrowBonus`
- `internal/domain/events/` — add `SaveResult` event type

## Verification

- `make test` passes with no regressions (Stats struct change is additive; zero values = not proficient)
- Unit tests for `rules.SavingThrowBonus`: no proficiency, with proficiency, each stat
- Unit tests for `Stats.IsProficient`: each stat true/false, unknown stat returns false
- Unit test for `Stats.Modifier` still passes (existing tests)
