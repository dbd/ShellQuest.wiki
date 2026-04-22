# Registry & Specs

Package: `internal/domain/registry`

## Purpose

The registry package is the central lookup for content specs. It holds keyed specs (class definitions, spell definitions, etc.) that are loaded at startup and consulted by features, reducers, and resolvers at runtime. It is separate from `feature.Registry`, which holds behavior factories.

---

## Two Separate Registries — Do Not Confuse

| Registry | Package | Holds | Used by |
|----------|---------|-------|---------|
| `domain/registry.Registry` | `internal/domain/registry` | Content specs (ClassSpec, SpellSpec, etc.) | ClassRegistry, planned spec registries |
| `feature.Registry` | `internal/domain/feature` | Feature factory functions | `state.State.Features`, spawned by reducers |

The `feature.Registry` answers "how do I construct a `FeatureRaging` behavior instance?" The `domain/registry.Registry` answers "what does the Barbarian class grant at level 3?"

---

## Registry Struct (`registry.go`)

`Registry` holds sub-registries for each content type. `New()` constructs one and calls `RegisterAll()` on each sub-registry. Currently `ClassRegistry` and `SpellRegistry` are implemented; `ItemRegistry`, `FeatureRegistry`, `EffectRegistry`, and `SpeciesRegistry` are planned.

Controllers and the game server receive a `*Registry` for spec lookups.

---

## ClassRegistry (`class_registry.go`)

Maps `types.ClassKey` to `specs.ClassSpec`. `RegisterAll()` loads all class specs — currently only `specs.Barbarian()`. The registry is populated once at startup and is read-only thereafter.

---

## SpellRegistry (`spell_registry.go`)

Maps `types.SpellKey` to `specs/spell.SpellSpec`. The struct and `Register`/`MustRegister`/`Lookup` methods are implemented and wired into `Registry.New()`. `RegisterAll()` is a stub — no spell specs are registered yet. Spell specs belong in `specs/spell/`.

---

## Planned Registries

- **ItemRegistry** — default `types.ItemTemplate` values keyed by `types.ItemKey`, unifying the separate `items.Registry`. The template is the starting default only — callers apply modifications before calling `NewItem()`.
- **FeatureRegistry (spec side)** — `FeatureSpec` for standalone features not tied to a class (e.g., Feat: Great Weapon Master). Distinct from `feature.Registry` which holds behavior factories.
- **EffectRegistry** — specs for conditions: duration defaults, saving throw types, descriptions.
- **SpeciesRegistry** — `SpeciesSpec` values keyed by `types.SpeciesKey`; needed for racial traits, movement speeds, size categories.

---

## How Registries Relate to Feature Factories

The class registry says *what* to grant. The feature registry says *how* to construct it. They connect only through `types.FeatureKey`:

```
ClassSpec → LevelGrant{FeatureKey: FeatureRage}
  → reduceGrantFeature
    → State.Features.NewWithParams(FeatureRage, params)
      → feature.Registry factory → *Rage instance
```

---

## Registry in the Game Layer

`*Registry` is passed to controllers via `TurnCtx` so they can look up class specs to inform decisions (e.g., "can this actor cast spells?"). Read-only from the controller's perspective.

---

## What Is Missing

- **All registries except ClassRegistry** — SpellRegistry, ItemRegistry, FeatureRegistry, EffectRegistry, SpeciesRegistry are planned but not started.

---

## Next Steps

- Implement `SpellRegistry` and populate it with the first spell specs (Fire Bolt, Magic Missile) to unblock the spell resolver.
- Add `SpeciesRegistry` with Human and Elf as the first two species.
- Unify `items.Registry` under `domain/registry.Registry` as `ItemRegistry`.
