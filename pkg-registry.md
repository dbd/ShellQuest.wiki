# Registry & Specs

Package: `internal/domain/registry`

## Purpose

The registry package is the central lookup for content specs. It holds keyed specs (class definitions, spell definitions, etc.) that are loaded from disk at startup and consulted by features, reducers, and resolvers at runtime. It also owns the loader. It is separate from `feature.Registry`, which holds behavior factories.

---

## Two Separate Registries — Do Not Confuse

| Registry | Package | Holds | Used by |
|----------|---------|-------|---------|
| `domain/registry.Registry` | `internal/domain/registry` | Content specs (ClassSpec, SpellSpec, item templates, etc.) | Resolvers, rules, the state factory, controllers |
| `feature.Registry` | `internal/domain/feature` | Feature factory functions | The state factory and reducers, to build feature instances |

The `feature.Registry` answers "how do I construct a `FeatureRaging` behavior instance?" The `domain/registry.Registry` answers "what does the Barbarian class grant at level 3?"

---

## Registry Struct (`registry.go`)

`Registry` is the set of content registries: `Classes`, `Spells`, `Species`, `Backgrounds` and `Items`. `NewEmpty()` returns a set with nothing registered. Nothing is registered by Go code in production; `LoadDir` fills a set from the content directory.

`GlobalRegistry` is the set the engine reads. It is a plain variable, nil until something assigns it:

- `cmd/spsq` and `cmd/espsq` assign the set `LoadDir` returns.
- Tests import `internal/testutil/fixtures`, whose `init` assigns a set built from a few static Go definitions.

There is no `init` in this package, so a package that reads `GlobalRegistry` without one of those gets a nil pointer.

---

## Sub-registries

| Field | Type | Key | Value |
|-------|------|-----|-------|
| `Classes` | `*ClassRegistry` | `types.ClassKey` | `specs/class.ClassSpec` |
| `Spells` | `*SpellRegistry` | `types.SpellKey` | `specs/spell.SpellSpec` |
| `Species` | `*SpeciesRegistry` | `types.SpeciesKey` | `specs/species.SpeciesSpec` |
| `Backgrounds` | `*BackgroundRegistry` | `types.BackgroundKey` | `specs/background.BackgroundSpec` |
| `Items` | `*items.Registry` | `types.ItemKey` | Item factory built from a `types.ItemTemplate` |

The four spec registries share one shape: `Register` (an error on a duplicate key), `MustRegister`, `Get` and `All`. The item registry lives in `internal/domain/items`; see [Items](pkg-items.md).

---

## Loader (`load.go`, `check.go`)

`LoadDir(dir, features)` reads a content directory into a new set. `features` is the feature registry, passed as the one-method `Features` interface (`Has(key)`) because `feature` imports this package.

Each catalog is decoded with unknown fields rejected, then each entry is checked for typing and existence only: its keys are declared in `types`, the features it grants are registered, a class's eligible spells are in the loaded spell catalog at the listed level, and an item's category agrees with its spec (`CheckItemKind`, exported because the save adapter runs it on saved templates). An entry that fails a check is not registered.

`LoadDir` collects every error across all catalogs and returns them joined, with no set. The layout, the JSON format and the full list of checks are in [Content catalogs](content-catalogs.md).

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

`*Registry` is passed to controllers via `TurnCtx` so they can look up class specs to inform decisions (e.g., "can this actor cast spells?"). Read-only from the controller's perspective. Resolvers, rules and `state.Factory.NewActor` read `GlobalRegistry` directly.

---

## What Is Missing

- **FeatureRegistry (spec side)** — for standalone feats not tied to a class.
- **EffectRegistry** — condition metadata (duration defaults, save types).
- **Tests against shipped content** — `TestLoadDir_Shipped` checks that the shipped keys load; nothing plays the shipped definitions through the resolver.
