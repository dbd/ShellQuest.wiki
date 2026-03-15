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

```go
type Registry struct {
    ClassRegistry ClassRegistry
    // planned:
    // SpellRegistry    SpellRegistry
    // ItemRegistry     ItemRegistry
    // FeatureRegistry  FeatureRegistry
    // EffectRegistry   EffectRegistry
    // SpeciesRegistry  SpeciesRegistry
}

func New() *Registry
```

`New()` constructs a `Registry` and calls `RegisterAll()` on each sub-registry to populate from specs. Controllers and the game server receive a `*Registry` and use it for spec lookups.

Currently only `ClassRegistry` is implemented.

---

## ClassRegistry (`class_registry.go`)

```go
type ClassRegistry struct {
    specs map[types.ClassKey]specs.ClassSpec
}

func (r *ClassRegistry) Register(spec specs.ClassSpec)
func (r *ClassRegistry) Get(key types.ClassKey) (specs.ClassSpec, bool)
func (r *ClassRegistry) RegisterAll()
```

`RegisterAll()` loads all class specs from `internal/domain/specs/class`:
- `specs.Barbarian()` → registered under `types.ClassBarbarian`

The registry is populated once at startup and is read-only thereafter. Specs are value types — no pointers.

---

## Planned Registries

These sub-registries are planned but not yet implemented:

### SpellRegistry
Will hold `SpellSpec` values keyed by `types.SpellKey`. Needed before the spell resolver can look up spell parameters (damage dice, save type, range, components).

### ItemRegistry
Will hold `types.ItemTemplate` values keyed by `types.ItemKey`. Currently items use a separate `items.Registry`; this will unify content lookup.

### FeatureRegistry (spec side)
Will hold `FeatureSpec` for standalone features not tied to a class (e.g., Feat: Great Weapon Master). Distinct from `feature.Registry` which holds behavior factories.

### EffectRegistry
Will hold specs for conditions — duration defaults, saving throw types, condition descriptions. Currently `types.EffectType` is just an enum with no associated spec.

### SpeciesRegistry
Will hold `SpeciesSpec` values keyed by `types.SpeciesKey` (not yet defined). Needed for racial traits, movement speeds, size categories.

---

## How Registries Relate to Feature Factories

The relationship between content specs and behavior factories:

```
ClassSpec (from ClassRegistry)
  └── LevelGrant{Level: 1, FeatureKey: FeatureRage}
        └── triggers reduceGrantFeature
              └── State.Features.NewWithParams(FeatureRage, params)
                    └── feature.Registry (behavior) factory
                          └── returns *Rage feature instance
```

The class registry says *what* to grant. The feature registry says *how* to construct it. They are connected only by `types.FeatureKey`.

---

## Registry in the Game Layer

The `*Registry` is passed to controllers via `controller.TurnCtx`:

```go
type TurnCtx struct {
    ActorID  types.ActorID
    State    *state.State
    Registry *registry.Registry
}
```

Controllers can look up class specs to inform AI decisions (e.g., "can this actor cast spells?"). The registry is read-only from the controller's perspective.

---

## What Is Missing

- **All registries except ClassRegistry** — SpellRegistry, ItemRegistry, FeatureRegistry, EffectRegistry, SpeciesRegistry are planned but not started.
- **Barbarian spec completion** — levels 4–20 are not defined; only levels 1–3 are stubbed.
- **Content for other classes** — only Barbarian has a spec; Fighter, Wizard, Rogue, etc. are not defined.

---

## Next Steps

- Implement `SpellRegistry` and populate it with the first spell specs (Fire Bolt, Magic Missile) to unblock the spell resolver.
- Complete Barbarian spec through level 5 (Extra Attack at level 5, Fast Movement at level 5).
- Add `SpeciesRegistry` with Human and Elf as the first two species.
- Unify `items.Registry` under `domain/registry.Registry` as `ItemRegistry`.
