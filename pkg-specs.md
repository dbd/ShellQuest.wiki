# Specs

Package: `internal/domain/specs`

## Purpose

Specs define **invariant content** — data that does not vary per instance. Spells, features, effects, species, and classes are fully described by their spec. The UI can render them directly from the registry by key alone.

Specs do not execute logic. They are value types — loaded once at startup, registered by key, read-only thereafter.

---

## internal/domain/specs/class

### ClassSpec (`spec.go`)

```go
type LevelGrant struct {
    Level      int
    FeatureKey types.FeatureKey
    // additional grant fields
}

type ClassSpec struct {
    Key     types.ClassKey
    Name    string
    HitDie  types.Die
    Grants  []LevelGrant  // features granted at each level
    // spellcasting profile, saving throw proficiencies, etc.
}
```

### Barbarian (`specs/class/barbarian.go`)

The Barbarian class spec is defined with levels 1–3 stubbed. Level 1 grants:
- Rage (`FeatureRage`)
- Unarmored Defense (planned — feature not yet implemented)

Level 2 grants Reckless Attack (planned). Level 3 grants Primal Path choice (planned).

The spec is loaded by `ClassRegistry.RegisterAll()`.

---

## Planned Spec Packages

| Package | Status | Planned content |
|---------|--------|----------------|
| `specs/spell/` | Empty | Spell specs (damage, range, components, save type) |
| `specs/feature/` | Empty | Standalone feature specs not attached to a class |
| `specs/species/` | Empty | Species specs (Darkvision range, traits, movement) |
| `specs/effect/` | Empty | Condition specs (duration defaults, save types, descriptions) |

---

## What Is Missing

- **Spell specs** — `specs/spell/` is empty; needed before the spell resolver can be implemented.
- **Species specs** — `specs/species/` is empty.
- **Feature specs** — for standalone features (feats) not tied to a class.
- **Effect specs** — condition metadata currently lives only in `types.EffectType` enum.
- **Barbarian spec completion** — levels 4–20 are not defined.
- **Other class specs** — only Barbarian has a spec; Fighter, Wizard, Rogue, etc. are not defined.

---

## Next Steps

- Define spell specs in `specs/spell/` for Fire Bolt and Magic Missile.
- Complete Barbarian spec through level 5 (Extra Attack, Fast Movement).
- Add `SpeciesSpec` with Human and Elf as the first two species.
