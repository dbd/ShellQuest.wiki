# Specs

Package: `internal/domain/specs`

## Purpose

Specs define **invariant content** — data that does not vary per instance. Spells, features, effects, species, and classes are fully described by their spec. The UI can render them directly from the registry by key alone.

Specs do not execute logic. They are value types — loaded once at startup, registered by key, read-only thereafter.

---

## Global Registry

`registry.GlobalRegistry` is the authoritative runtime registry, initialized by `registry.New()` at startup. It holds:

- **`Classes *ClassRegistry`** — keyed by `types.ClassKey`; populated by `ClassRegistry.RegisterAll()`, which registers Barbarian, Fighter, and Wizard.
- **`Spells *SpellRegistry`** — keyed by `types.SpellKey`; populated by `SpellRegistry.RegisterAll()`, which registers Fire Bolt, Magic Missile, Thunderwave, and Burning Hands.

The spell resolver (`ResolveCastIntent`) looks up specs via `registry.GlobalRegistry.Spells.Get(key)` directly — no registry is passed through `Ctx`. Class specs are also looked up via `GlobalRegistry.Classes.Get(key)` to read the spellcasting profile during spell resolution.

The item registry (`items.Registry`) is separate and constructed by the state factory. It is not part of `GlobalRegistry`.

---

## internal/domain/specs/class

### ClassSpec (`spec.go`)

```go
type ClassSpec struct {
    Key                  types.ClassKey
    Name                 string
    HitDie               types.Die
    PrimaryAbility       types.Stat
    Resources            []types.ResourceKey
    SpellcastingProfile  types.SpellcastingProfile
    Grants               []LevelGrant
}

type LevelGrant struct {
    Level         int
    GrantFeatures []types.FeatureKey
}
```

`Resources` lists the resource pools the class uses (e.g. `ResourceSecondWind`). These are initialized on the actor when the class is added. `SpellcastingProfile` carries the spellcasting ability (`Ability`), source key (`Source`), and caster type (full/half), used by the spell resolver and `rules.MaxSpellSlots`.

### Barbarian

Level 1: Rage, Unarmored Defense. Level 2: Reckless Attack. Level 3: Primal Path choice. Levels 4+ not yet defined.

### Fighter

Level 1: Fighting Style, Second Wind, Weapon Mastery. Level 2: Action Surge, Tactical Mind. Level 3: Fighter Subclass. Levels 4+ not yet defined. Resource: `ResourceSecondWind` (shared by both Second Wind activation and Tactical Mind's roll-reroll).

### Wizard

Level 1: spellcasting via `SpellSourceClassWizard` (full caster, Intelligence). Level-based feature grants not yet fully defined.

---

## internal/domain/specs/spell

### SpellSpec (`spec.go`)

```go
type SpellSpec struct {
    Level         int   // 0 = cantrip
    Key           types.SpellKey
    Name          string
    Cost          types.ActionCost
    DamageDice    dice.Dice
    BaseDamage    int
    DamageType    types.DamageType
    Effect        types.EffectType
    Move          *SpellMove
    Concentration bool
    Duration      types.Duration
    SavingThrow   *types.SavingThrow
    AttackRoll    bool
    DirectDamage  bool
    Healing       bool
    School        types.SpellSchool
    Tags          types.Tags
    Scaling       types.Scaling
    TargetingSpec targeting.TargetSpec
    ExcludeCaster bool
}
```

The flags (`AttackRoll`, `DirectDamage`, `Healing`, `Effect`, `Move`) are not mutually exclusive — `ResolveCastIntent` checks each independently, enabling spells that both attack and apply an effect.

`Scaling` carries per-slot-level damage dice and target-count overrides for upcast spells.

### Implemented Spells

| Spell | Level | Mechanism |
|-------|-------|-----------|
| Fire Bolt | 0 (cantrip) | `AttackRoll: true`, Fire damage, single target |
| Magic Missile | 1 | `DirectDamage: true` (auto-hit), Force, 3 targets at level 1, scales with slot |
| Burning Hands | 1 | `DirectDamage: true`, Dex save, Fire, cone area |
| Thunderwave | 1 | `DirectDamage: true` + `Move: true`, Con save, Thunder, cube area, pushes targets |

---

## Static Lookup Pattern

Some packages (`rules`) need to query class specs without accepting a registry argument. These expose a static `Lookup(key) (Spec, bool)` function implemented as a `switch` — no global variables, no registration calls. `classspec.Lookup` is the first example. New content types that `rules` needs at query time should follow the same pattern.

---

## Planned Spec Packages

| Package | Status |
|---------|--------|
| `specs/features/` | Empty — for standalone features (feats) not tied to a class |
| `specs/species/` | Empty — for species specs (Darkvision, traits, movement) |

---

## What Is Missing

- **Barbarian spec completion** — levels 4–20 are not defined.
- **Fighter and Wizard spec completion** — levels 4+ not defined.
- **Species specs** — `specs/species/` is empty; no Human, Elf, Halfling specs.
- **Feature specs** — for feats not tied to a class.
- **Effect specs** — condition metadata (duration defaults, save types) currently lives only in `types.EffectType`.

---

## Next Steps

- Complete Barbarian spec through level 5 (Extra Attack, Fast Movement).
- Add `SpeciesSpec` with Halfling (Lucky feat) and Human as the first two.
- Add more spell specs: Charm Person, Sleep, Shield (reaction).
