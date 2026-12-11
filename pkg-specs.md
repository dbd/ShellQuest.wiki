# Specs

Package: `internal/domain/specs`

## Purpose

Specs define **invariant content** — data that does not vary per instance. Spells, species, backgrounds and classes are fully described by their spec. The UI can render them directly from the registry by key alone.

Specs do not execute logic. They are value types — loaded once at startup, registered by key, read-only thereafter.

Each package under `specs/` holds only `spec.go`: the struct definitions. No Go file defines an entry. The entries are JSON files under `content/`, whose keys are the struct field names; see [Content catalogs](content-catalogs.md). Tests use a few static Go definitions from `internal/testutil/fixtures`.

---

## Global Registry

`registry.GlobalRegistry` is the set the engine reads. `cmd/spsq` and `cmd/espsq` assign it the set that `registry.LoadDir` builds from the content directory; see [Registry](pkg-registry.md). It holds `Classes`, `Spells`, `Species`, `Backgrounds` and `Items`.

The spell resolver (`ResolveCastIntent`) looks up specs via `registry.GlobalRegistry.Spells.Get(key)` directly — no registry is passed through `Ctx`. Class specs are looked up via `GlobalRegistry.Classes.Get(key)` by the spell resolver (spellcasting profile) and by `ResolveActivateIntent` (hit die for HP gain on level-up). `state.Factory.NewActor` reads classes, species and backgrounds to apply grants, and reports an unknown class or an unknown known or prepared spell as an error.

---

## internal/domain/specs/class

### ClassSpec (`spec.go`)

```go
type ClassSpec struct {
    Key                 types.ClassKey
    Name                string
    HitDie              dice.Die
    PrimaryAbility      types.Stat
    Resources           []types.ResourceKey
    GrantedProficiency  types.Tags
    Progression         []LevelGrant
    SpellcastingProfile types.SpellcastingProfile
    EligibleSpells      map[int][]types.SpellKey
}

type LevelGrant struct {
    Level                   int
    GrantFeatures           []types.FeatureKey
    SpellcastingProgression types.SpellcastingProgression
}
```

`Resources` lists the resource pools the class uses (e.g. `ResourceSecondWind`). These are initialized on the actor when the class is added. `SpellcastingProfile` carries the spellcasting ability (`Ability`), source key (`Source`), and caster type (full/half), used by the spell resolver and `rules.MaxSpellSlots`. `EligibleSpells` maps a spell level to the spells the class can learn; every spell listed must be in the spell catalog at that level.

### Shipped classes (`content/classes/`)

| Class | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 |
|-------|---------|---------|---------|---------|---------|
| Barbarian | Rage, Unarmored Defense | Reckless Attack | — | | |
| Fighter | Second Wind | Action Surge, Tactical Mind | — | — | Extra Attack |
| Wizard | Spellcasting (full caster, Intelligence) | — | — | | |

Fighter's `ResourceSecondWind` is shared by Second Wind and Tactical Mind's reroll. Fighter is defined through level 5; the other classes stop at level 3 or below.

---

## internal/domain/specs/spell

### SpellSpec (`spec.go`)

```go
type SpellSpec struct {
    Level           int   // 0 = cantrip
    Key             types.SpellKey
    Name            string
    Description     string
    Cost            types.ActionCost
    DamageDice      dice.Dice
    BaseDamage      int
    DamageType      types.DamageType
    Effect          types.EffectType
    Move            *SpellMove
    Concentration   bool
    CanRitualCast   bool
    Duration        types.Duration
    SavingThrow     *types.SavingThrow
    AttackRoll      bool
    DirectDamage    bool
    Healing         bool
    CastTime        types.Duration
    RitualCastTime  types.Duration
    School          types.SpellSchool
    Tags            types.Tags
    Scaling         types.Scaling
    TargetingSpec   targeting.TargetSpec
    ExcludeCaster   bool
    ReactionTrigger types.ReactionTrigger
}
```

The flags (`AttackRoll`, `DirectDamage`, `Healing`, `Effect`, `Move`) are not mutually exclusive — `ResolveCastIntent` checks each independently, enabling spells that both attack and apply an effect.

`Scaling` carries per-slot-level damage dice and target-count overrides for upcast spells. A spell with `Cost: CostReaction` and a `ReactionTrigger` is offered by the actor's generic spell-reaction feature when that trigger fires.

### Shipped spells (`content/spells/`)

| Spell | Level | Mechanism |
|-------|-------|-----------|
| Fire Bolt | 0 (cantrip) | `AttackRoll: true`, Fire damage, single target |
| Magic Missile | 1 | `DirectDamage: true` (auto-hit), Force, 3 targets at level 1, scales with slot |
| Burning Hands | 1 | `DirectDamage: true`, Dex save, Fire, cone area |
| Thunderwave | 1 | `DirectDamage: true` + `Move`, Con save, Thunder, cube area, pushes targets |
| Shield | 1 | Reaction on `TriggerHitByAttack`; applies the `Shielded` effect to the caster |

---

## internal/domain/specs/species

`SpeciesSpec` (`spec.go`) holds a species' key, type, size, name, speed and languages, the creature fields (`AC`, `CR`, `Stats`, `InitiativeBonus`, `HP`, `Alignment`), and `Features`: a list of `LevelGrant{Level, GrantFeatures}`. `NewActor` grants each feature whose level the actor's total level has reached.

Shipped (`content/species/`): Human (Resourceful) and High Elf (Fey Ancestry). The demo Goblin's species key is a label with no catalog entry, so `NewActor` skips a species it cannot find.

---

## internal/domain/specs/background

`BackgroundSpec` (`spec.go`) holds a background's key and name, the three `EligibleStats`, the `GrantFeatures` of its origin feat, its fixed `Proficiencies` and the `EligibleProficiencies` a player picks from. `NewActor` adds the fixed proficiencies as a `GrantedProficiency` effect and grants the features.

Shipped (`content/backgrounds.json`): Acolyte, Criminal, Sage, Soldier.

---

## What Is Missing

- **Class levels 4+** — not defined for Barbarian, Fighter or Wizard.
- **Subclasses and choices** — Primal Path, Fighting Style, Weapon Mastery and the Fighter subclass are not granted.
- **Feature specs** — for feats not tied to a class.
- **Effect specs** — condition metadata (duration defaults, save types) currently lives only in `types.EffectType`.
- **More species** — Drow and Wood Elf keys are declared but have no entry.

---

## Next Steps

- Complete Barbarian through level 5 (Extra Attack, Fast Movement).
- Add more spells: Charm Person, Sleep, and Counterspell once Wizard progression reaches level 5.
