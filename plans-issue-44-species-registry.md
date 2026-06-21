# Issue #44: Character Origins — Species & Background Registry

## Context

This issue builds the data infrastructure for character creation: species and background specs, their registries, and the actor-level fields needed to store them. Ability score increases come from backgrounds (not species) in SRD 5.2.1. Species provide traits. Both ship as data-only registries; the interactive character creation flow is a future issue.

---

## Decisions

| Question | Decision |
|---|---|
| Species stat mods | `SpeciesSpec.StatMods types.Stats` kept for future species; Human/Elf have none in 5.2.1 |
| Background ASIs | `BackgroundSpec.EligibleStats []types.Stat` — player distributes +2/+1 or +1/+1/+1 at creation |
| Stat mod storage on Actor | `EffectGrantedStatMod` indefinite effect (mirrors `EffectGrantedProficiency`) — populated at character creation |
| Heroic Inspiration | `heroicInspiration int` on Actor — anyone can have it; Human's Resourceful grants it on Long Rest via `OnRest` hook |
| Lineage | No separate `LineageKey` type — the `SpeciesKey` namespace encodes it: `species.elf.high`, `species.goblin.mage`, etc. Each variant is a full `SpeciesSpec`. Player picks one key at creation. |
| FeyAncestry | Full `BeforeRoll` hook — sets advantage when `RollTypeSavingThrow` + `EffectCharmed` tag is present |
| Trait grant trigger | Applied in actor factory (idempotent — mirrors class resource init pattern) |

---

## Implementation Plan

### ~~1. New Types — `internal/domain/types/`~~ ✅

**New `types/species.go`:**
```go
type SpeciesKey string
const (
    SpeciesUnknown SpeciesKey = "species.unknown"
    SpeciesHuman   SpeciesKey = "species.human"
    // Elf lineages — each variant is its own full spec
    SpeciesElfHigh SpeciesKey = "species.elf.high"
    SpeciesElfDrow SpeciesKey = "species.elf.drow"
    SpeciesElfWood SpeciesKey = "species.elf.wood"
)
```

No `LineageKey` type — the dot-separated `SpeciesKey` namespace handles all variant hierarchies generically (`species.goblin`, `species.goblin.mage`, `species.goblin.warlord`, etc.).

**New `types/background.go`:**
```go
type BackgroundKey string
const (
    BackgroundUnknown  BackgroundKey = "background.unknown"
    BackgroundAcolyte  BackgroundKey = "background.acolyte"
    BackgroundCriminal BackgroundKey = "background.criminal"
    BackgroundSage     BackgroundKey = "background.sage"
    BackgroundSoldier  BackgroundKey = "background.soldier"
)
```

**Modify `types/effect.go`:**
- Add `EffectGrantedStatMod EffectType = "GrantedStatMod"` to the const block
- Add `StatMods Stats` field to the `Effect` struct (alongside `GrantedProficiency`)

**Modify `types/feature_key.go`** — add the two mechanically implemented species features:
```go
// Elf
FeatureFeyAncestry FeatureKey = "feature.elf.fey_ancestry"

// Human
FeatureResourceful FeatureKey = "feature.human.resourceful"
```

Darkvision, Trance, Keen Senses, Skillful, Versatile are not added — no mechanical system supports them yet. Skill proficiencies from species/backgrounds are plain `types.Tags` data on the spec, applied as `EffectGrantedProficiency` at character creation. Background feat keys (Alert, Magic Initiate, Savage Attacker) are also not added — implementations come in a future issue.

---

### ~~2. Species Spec — `internal/domain/specs/species/`~~ ✅

**New `specs/species/spec.go`:**
```go
type LevelGrant struct {
    Level         int
    GrantFeatures []types.FeatureKey
}

type SpeciesSpec struct {
    Key      types.SpeciesKey
    Name     string
    Speed    types.DistanceFeet
    StatMods types.Stats    // zero for Human/Elf; reserved for future species
    Traits   []LevelGrant
}
```

**New `specs/species/human.go`** — `func Human() SpeciesSpec`:
- Key: `SpeciesHuman`, Name: `"Human"`, Speed: 30
- StatMods: zero, Traits Level 1: `[FeatureResourceful]`

**New `specs/species/elf.go`** — one file for the whole elf family, each variant a full independent spec:
- `func ElfHigh() SpeciesSpec` — Key: `SpeciesElfHigh`, Name: `"Elf (High Elf)"`, Speed: 30, Traits Level 1: `[FeatureFeyAncestry]`

Only `ElfHigh` in this file for now — Drow and Wood Elf added when those issues land. Future families follow the same pattern: `goblin.go`, `dragon.go`, etc. — one file, multiple full independent specs.

---

### 3. Background Spec — `internal/domain/specs/background/`

**New `specs/background/spec.go`:**
```go
type BackgroundSpec struct {
    Key                    types.BackgroundKey
    Name                   string
    EligibleStats          []types.Stat       // 3 stats eligible for ASI (+2/+1 or +1/+1/+1)
    GrantFeatures          []types.FeatureKey // the specified Origin feat
    Proficiencies          types.Tags         // fixed skill + tool proficiencies granted at creation
    EligibleProficiencies  types.Tags         // proficiencies where player picks one (e.g. Soldier's gaming set)
}
```

The SRD specifies each background's feat directly — it is not a player choice. Skill/tool proficiency wiring to `EffectGrantedProficiency` is deferred until the proficiency system is built; the tags are data only for now. `EligibleProficiencies` is the pool character creation presents when a tool choice is required.

**4 background functions:**

| File | Key | EligibleStats | Feat | Proficiencies | EligibleProficiencies |
|---|---|---|---|---|---|
| `acolyte.go` | `BackgroundAcolyte` | INT, WIS, CHA | `FeatureMagicInitiateCleric` | Insight, Religion, Calligrapher's Supplies | — |
| `criminal.go` | `BackgroundCriminal` | DEX, CON, INT | `FeatureAlert` | Sleight of Hand, Stealth, Thieves' Tools | — |
| `sage.go` | `BackgroundSage` | CON, INT, WIS | `FeatureMagicInitiateWizard` | Arcana, History, Calligrapher's Supplies | — |
| `soldier.go` | `BackgroundSoldier` | STR, DEX, CON | `FeatureSavageAttacker` | Athletics, Intimidation | Gaming Sets (all kinds) |

Background `GrantFeatures` holds the feat key for future wiring — feat feature keys and implementations are not added in this issue.

---

### ~~4. Species Features — `internal/domain/feature/species/`~~ ✅

**Design decisions made during implementation:**
- `SavingThrow` struct gains `Against types.EffectType` — the condition being resisted; zero for non-condition saves (e.g. Thunderwave uses HalfMove, not Against)
- `hooks.RollContext` gains `Against types.EffectType` — surfaces the saving throw source to BeforeRoll hooks without polluting `roll.Context` (roll package must not import effect types)
- `types.Rester` — new interface composing `Classer` + `GrantHeroicInspiration()`; `RestCtx.Actor` widened to `Rester`
- `state.Actor` gains `heroicInspiration bool` with `HeroicInspiration() bool` and `GrantHeroicInspiration()` methods
- `OnRest` wired into feature manager with `OnRestHooks()` accessor

**`fey_ancestry.go`** — `hooks.BeforeRoll`; checks `ctx.Against == types.EffectCharmed` captured from outer `hooks.RollContext` (not `rctx.Tags`).

**`resourceful.go`** — `hooks.OnRest`; calls `ctx.Actor.GrantHeroicInspiration()` on long rest.

**Step 5 (spell resolver tagging) removed** — `SavingThrow.Against` replaces the roll context tag approach entirely.

---

### ~~5. Registries — `internal/domain/registry/`~~ ✅

**New `registry/species_registry.go`:** Mirror `ClassRegistry` exactly:
- `SpeciesRegistry{byKey map[SpeciesKey]species.SpeciesSpec}`
- `Register`, `MustRegister`, `Get`, `All` (sorted by Name), `RegisterAll` (Human + Elf)

**New `registry/background_registry.go`:** Same pattern:
- `BackgroundRegistry{byKey map[BackgroundKey]background.BackgroundSpec}`
- `Register`, `MustRegister`, `Get`, `All` (sorted by Name), `RegisterAll` (4 backgrounds)

**Modify `registry/registry.go`:**
```go
type Registry struct {
    Classes    *ClassRegistry
    Spells     *SpellRegistry
    Species    *SpeciesRegistry    // new
    Backgrounds *BackgroundRegistry // new
}
```
Initialize and `RegisterAll()` both in `New()`.

---

### ~~7. Actor — `internal/domain/state/actor.go`~~ ✅

**New fields on `Actor`:**
```go
species           types.SpeciesKey      // e.g. "species.elf.high"
background        types.BackgroundKey
heroicInspiration int
```

**New accessors:**
```go
func (a *Actor) Species() types.SpeciesKey      { return a.species }
func (a *Actor) Background() types.BackgroundKey { return a.background }
func (a *Actor) HeroicInspiration() int          { return a.heroicInspiration }
```

**`Actor.Stats()` is not modified** — stat mod aggregation from `EffectGrantedStatModifier` is handled in `rules.Modifier`, which iterates effects and sums `StatMods`. `types.ActorStats` gains `Effects() []*Effect`. All rules functions (`AttackBonus`, `SavingThrowBonus`, `SpellAttackBonus`) route through `rules.Modifier` instead of calling `actor.Stats().Modifier()` directly.

**Add new fields to `ToParams()`** with `HintString` for species and background.

Verify `effect.Manager.GetAll()` exists (used by `Proficiencies()` for `EffectGrantedProficiency` — should be there already).

---

### ~~8. Actor Factory — `internal/domain/state/actor_factory.go`~~ ✅

After the class resource init block, add species feature init (idempotent):
```go
if a.species != "" {
    if spec, ok := registry.GlobalRegistry.Species.Get(a.species); ok {
        for _, grant := range spec.Traits {
            if grant.Level == 1 {
                for _, key := range grant.GrantFeatures {
                    if !a.features.HasType(key) {
                        if feat, err := f.FeatureRegistry.NewWithParams(key, nil, feature.Ctx{OwnerID: a.ID()}); err == nil {
                            a.addFeature(feat)
                        }
                    }
                }
            }
        }
    }
}
```

Note: `EffectGrantedStatMod` for the background ASI is NOT applied here — it requires a player choice (+2/+1 or +1/+1/+1 distribution) that happens during character creation. The factory just restores it from the saved effects list on load.

---

## Files to Create / Modify

| File | Action |
|---|---|
| `internal/domain/types/species.go` | Create — SpeciesKey + constants (no LineageKey) |
| `internal/domain/types/background.go` | Create — BackgroundKey + constants |
| `internal/domain/types/effect.go` | Add `EffectGrantedStatMod` + `StatMods Stats` to `Effect` |
| `internal/domain/types/feature_key.go` | Add 2 species feature keys (FeyAncestry, Resourceful) + 3 background feat keys (Alert, MagicInitiateCleric, MagicInitiateWizard, SavageAttacker) |
| `internal/domain/specs/species/spec.go` | Create |
| `internal/domain/specs/species/human.go` + `_test.go` | Create |
| `internal/domain/specs/species/elf.go` + `elf_test.go` | Create — ElfHigh registered; ElfDrow/ElfWood stub fns, unregistered |
| `internal/domain/specs/background/spec.go` | Create |
| `internal/domain/specs/background/acolyte.go` + `_test.go` | Create |
| `internal/domain/specs/background/criminal.go` + `_test.go` | Create |
| `internal/domain/specs/background/sage.go` + `_test.go` | Create |
| `internal/domain/specs/background/soldier.go` + `_test.go` | Create |
| `internal/domain/feature/species/fey_ancestry.go` | Create — BeforeRoll hook |
| `internal/domain/feature/species/resourceful.go` | Create — OnRest hook |
| `internal/domain/feature/species/register.go` | Modify — add FeyAncestry + Resourceful |
| `internal/domain/feature/manager.go` | Add `onRestHooks` cache + `OnRestHooks()` accessor |
| `internal/domain/registry/species_registry.go` + `_test.go` | Create |
| `internal/domain/registry/background_registry.go` + `_test.go` | Create |
| `internal/domain/registry/registry.go` | Add Species + Backgrounds fields |
| `internal/domain/resolve/spell.go` | Tag saving throw roll context with applied effect type(s) |
| `internal/domain/state/actor.go` | Add 4 fields, update Stats(), add accessors, update ToParams() |
| `internal/domain/state/actor_factory.go` | Add species trait init block |

---

## Verification

```bash
make test     # all tests pass
make lint     # no linter errors
make build    # compiles cleanly
```

Specific checks:
- `SpeciesRegistry.Get(SpeciesElfHigh)` returns High Elf spec with 4 level-1 traits
- `SpeciesRegistry.Get(SpeciesHuman)` returns human spec with 3 level-1 traits
- `BackgroundRegistry.Get(BackgroundSoldier)` returns STR/DEX/CON eligible stats + Savage Attacker feat key
- Actor with `SpeciesElf` has FeyAncestry, Darkvision, KeenSenses, Trance features after factory init
- FeyAncestry `BeforeRoll` sets advantage when roll type is SavingThrow and EffectCharmed tag is present
- Actor `Stats()` sums `baseStats` + all `EffectGrantedStatMod` effects
- Actor round-trips through save/load without duplicate features or effects
