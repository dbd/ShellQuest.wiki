# Save / Load

## Context

The game currently has no persistence. A player's full session is lost on exit.
The README lists "clean save/load" as a primary goal and documents the intended approach:
state is serialized as a snapshot of simple types; keys are stored, not specs;
caches are rebuilt on load via `Add()`. This plan implements that.

---

## Design Decisions

| Decision | Choice |
|---|---|
| Format | JSON (`encoding/json`) |
| Save location | `saves/` relative to binary |
| Versioning | `Version int` at top level; error on mismatch |
| Param type | `types.Param{Default, Hint, Get, Set}` + `types.Saveable` — defined in `types`; shared by Actor, features, items, and game |
| Actor serialization | `Actor.ToParams()` inside state package; `NewActor(id, params, ctx)` replaces `ActorConfig` |
| Feature serialization | All features implementing `types.Saveable` are saved — including effect-spawned features (e.g. Raging has `attacked`/`targeted` state that must persist; reconstructing from the effect would reset it, enabling save-scumming). Link to parent effect preserved via `FeatureSourceID`. |
| Effect serialization | All effects saved directly; some (e.g. Incapacitated) are not feature-spawned so must be saved regardless |
| Item serialization | `items.Item` implements `types.Saveable`; `items.Registry` mirrors `feature.Registry` — factory closures keyed by `ItemKey`; params carry base key + per-instance modifications (name, tags, etc.); no full template saved inline |
| Game-level state | `game.Game.ToParams()` — mode, combat order/index/round, exploration order/index; `NewGame` takes `map[string]any` |
| ID counters | `types.RestoreIDCounters(actor, featureInstance, classInstance, spell, itemInstance, area)` before reconstruction |
| Save trigger | New `CommandSave` in server command channel; TODO: add auto-save at round start later |

---

## Save File Shape

```json
{
  "version": 1,
  "game": { "mode": 1, "combat_order": [1,2], "combat_index": 0, "combat_round": 2, "exploration_order": [1,2], "exploration_index": 0 },
  "id_counters": { "actor": 2, "feature_instance": 5, "class_instance": 0, "spell": 0, "item_instance": 3, "area": 1 },
  "actors": [
    {
      "id": 1,
      "params": {
        "name": "Bobert", "hp": 20, "max_hp": 30, "base_move_speed": 30,
        "stats": { "Strength": 18, ... },
        "allegiance": { "Primary": "player", "Tags": {} },
        "classes": { "barbarian": 3 },
        "spell_slot_state": { "EffectiveCasterLevel": 0, "SlotsMax": [...], "SlotsCurrent": [...] },
        "action_economy": { "ActionsUsed": 0, "AttacksUsed": 0, "BonusActionUsed": false, "ReactionUsed": false, "MovementUsed": 0 },
        "features": [ { "type": "rage", "params": { "id": 5, "class": "barbarian", "used": 2, "uses": 3 } } ],
        "effects": [ { "Type": "raging", "FeatureSourceID": 5, "ActorSourceID": 1, "Concentration": false, "Duration": 3, "Ticks": 2 } ],
        "inventory": [ { "key": "item.weapon.dagger", "name": "Dagger of Fire", "tags": ["fire"] } ],
        "equipment": { "Weapon": 10, "Armor": null }
      }
    }
  ],
  "world": {
    "ID": 1, "Width": 20, "Height": 20,
    "ActorPos": { "1": { "X": 5, "Y": 3 } },
    "Occupant": { ... },
    "Opaque": [...], "Blocked": [...]
  }
}
```

---

## Implementation Steps

Each step leaves `make build` green.

---

### ~~Step 1~~ — `internal/domain/types/` ✓ DONE

`types/param.go` — `ParamHint` constants (`HintString`, `HintID`, `HintBool`, `HintInt`, `HintTags` + future hints), `Param{Default, Hint, Get, Set}`, `Params` alias, `Saveable` interface, `ApplyParams` — fully implemented. `HintTags` non-nil path has two remaining bugs (moved to Step 3): `param.Default.([]string)` panics (default is `Tags{}`), and `param.Set(v)` passes `[]string` instead of the built `Tags`.

`types/tags.go` — `TagFromString(s string) Tag` implemented (switch on scoped strings e.g. `"tag.damage.fire"`); serves the same purpose as the originally planned `TagLookup` map.

`types/id.go` — `RestoreIDCounters(actor, featureInstance, classInstance, spell, itemInstance, area uint64)` — fully implemented.

---

### ~~Step 2~~ — `internal/domain/feature/` ✓ DONE

`feature/registry.go` — `Factory` signature is `func(params map[string]any, ctx Ctx) (Feature, error)`; `id` removed — factories own ID generation via `ToParams`/`ApplyParams`. `NewWithParams` no longer takes `id`.

`feature/class/rage.go` — implements `types.Saveable.ToParams()` with `Get`/`Set` closures for `id`, `class`, `used`, `uses`. ID `Set` generates via `types.NewFeatureInstanceID()` when value is 0.

`feature/class/register.go` — factory calls `ApplyParams(c.ToParams(), params)`.

`feature/effects/raging.go` — implements `types.Saveable.ToParams()` with `Get`/`Set` closures for `id`, `class`, `attacked`, `targeted`; saved alongside all other features.

---

### ~~Step 3~~ — `internal/domain/items/` ✓ DONE

**Done:**
- `items/registry.go` — mirrors `feature/registry.go`; `Factory func(id types.ItemInstanceID, params map[string]any, ctx Ctx) (types.Item, error)`; `RegisterFactory` / `NewWithParams`.
- `items/item.go` — `ToParams()` with pointer receiver; `"id"`, `"name"`, `"key"`, `"tags"` params; `setTags` merges into `spec.Weapon.Tags` / `spec.Armor.Tags` via pointer fields.
- `items/weapon/register.go` — `RegisterWeapons` factory for dagger exists.


Build passes.

---

### ~~Step 4~~ — `internal/domain/state/` ✓ DONE

**~~`state/actor.go`~~ ✓ DONE**

`ToParams()` implemented — scalar fields (`id`, `name`, `hp`, `maxHp`, `baseMoveSpeed`, `stats`, `allegiance`, `classes`, `spell_slot_state`, `action_economy`) with appropriate hints and Get/Set closures. `id` uses `idSet` (generates via `NewActorID` when 0). `classes` Get builds `map[ClassKey]int` via `make`; Set converts back to `ClassProgress`. `features`, `effects`, `inventory`, `equipment` all have no-op Set — factory handles reconstruction. `features` Get uses `a.features.Saveables()` → `[]feature.FeatureSpec{Type, Params}`.

**`state/factory.go`**

- Add `ItemRegistry *items.Registry` to `Factory` — already holds `FeatureRegistry`.

**`state/actor_factory.go`**

- `(f *Factory) NewActor(params map[string]any) (*Actor, error)` — scalars via `ApplyParams`, then explicit reconstruction using factory registries:
  1. Effects — deserialize from `params["effects"]`; call `a.addEffect` for each
  2. Features — deserialize from `params["features"]` (`[]feature.FeatureSpec`); call `f.FeatureRegistry.NewWithParams` then `a.addFeature` for each
  3. Inventory — deserialize from `params["inventory"]`; call `f.ItemRegistry.NewWithParams` then append to `a.inventory` for each
  4. Equipment — `ActorEquipment.Weapon` and `Armor` are `*ItemInstanceID` (nullable); read from `params["equipment"]`, convert JSON `float64` to `ItemInstanceID`, allocate pointer, set on `a.equipment`
- Adapter calls `factory.NewActor(actorParams)` and receives a fully reconstructed actor — no reconstruction logic in the adapter.
- Tests construct `Factory{FeatureRegistry: reg}` as before; `ItemRegistry` nil means no item reconstruction (safe for existing tests).

Build passes.

---

### ~~Step 5~~ — `internal/savedata/` (new package) ✓ DONE

Thin DTO package — stdlib + `world` only. No domain knowledge.

```go
type IDCounters struct {
    Actor           uint64
    FeatureInstance uint64
    ClassInstance   uint64
    Spell           uint64
    ItemInstance    uint64
    Area            uint64
}

type ActorEntry struct {
    ID     uint64
    Params map[string]any
}

type SaveFile struct {
    Version    int
    Game       map[string]any
    IDCounters IDCounters
    Actors     []ActorEntry
    World      world.World
}
```

Dependency: `savedata` → `world` only.

---

### ~~Step 6~~ — `internal/game/` ✓ DONE

**`game/game.go`**
- Add `ToParams() types.Params` — mode, combat order/index/round, exploration order/index, all with `Get`/`Set`. ✓ DONE
- `Config` already holds `Params map[string]any`. ✓ DONE
- `NewGame` already calls `ApplyParams(g.ToParams(), cfg.Params)`. ✓ DONE

**`game/command.go`**
- Add `CommandSave struct { Path string }` implementing `Command`. ✓ DONE

**`game/server.go`**
- Handle `CommandSave`: assemble `savedata.SaveFile` from `g.ToParams()`, `g.state.Actors`, `g.state.World`, and `types.CurrentIDCounters()`; call `save.Adapter.Save(sf, path)`.
- TODO: auto-save at top of each round.

Build passes.

---

### ~~Step 7~~ — `internal/adapters/save/` (new package) ✓ DONE

**`adapters/save/save.go`**

```go
type Adapter struct{}

func NewAdapter() *Adapter

// Save marshals SaveFile to JSON at path (creates saves/ dir if needed).
func (a *Adapter) Save(sf savedata.SaveFile, path string) error

// Load reads and unmarshals the file at path. Returns error on version mismatch.
func (a *Adapter) Load(path string) (savedata.SaveFile, error)

// Reconstruct builds *state.State from a loaded SaveFile.
// Order:
//   1. types.RestoreIDCounters from sf.IDCounters
//   2. Per actor: fac.NewActor(entry.Params) for each sf.Actors entry
//   3. fac.NewState with actors + sf.World
// Returns state + sf.Game params map for caller to pass into game.Config.Params.
func (a *Adapter) Reconstruct(sf savedata.SaveFile, fac *state.Factory) (*state.State, map[string]any, error)
```

Dependency: `adapters/save` → `savedata`, `state`, `types`. `game` → `adapters/save`. `main` → `game`, `adapters/save` (calls Load+Reconstruct, feeds results into NewGame). Domain never imports the adapter.

Build passes.

---

## Verification

1. `make build` passes after each step.
2. `make test` — all existing tests pass (testutil actors unaffected; no behavior changes until step 6).
3. Manual: start game, deal damage, send `CommandSave`, verify `saves/game.json` has correct HP and feature params.
4. Manual: `Adapter.Load` + `Reconstruct`, start game from loaded state — HP matches, Rage uses restored, Raging effect ticks correctly, hook caches rebuilt.
5. Manual: corrupt `version` in JSON, verify `Load` returns an error.
