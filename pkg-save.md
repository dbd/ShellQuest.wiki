# Save & Savedata

Packages: `internal/adapters/save`, `internal/savedata`


## Purpose

These two packages implement JSON save/load for the game state. `savedata` defines the wire format (plain structs with JSON tags, no domain types). `adapters/save` owns the conversion between live `*state.State` / `*area.Area` and those DTOs, and handles JSON marshaling to/from disk.

---

## savedata

Defines `SaveFile` — the top-level JSON envelope holding a version field, a `Game` params map, `IDCounters` (one uint64 per ID type so counters can be restored after load), an `Actors` slice of flat param maps, and an `AreaSpecDTO` under the `area` key.

`CurrentVersion = 1`. `Load` returns an error on mismatch.

`ActorEntry.Params` is a flat `map[string]any` produced by `actor.ToParams()`. Each key corresponds to one of the actor's serializable fields (`id`, `name`, `hp`, `features`, `effects`, etc.).

`AreaSpecDTO` stores the area's generation spec (`Width`, `Height`, `FillRatio`, `Iterations`, `Algo`, `Seed`) and the two actor maps (`ActorPos`, `Occupant`) as slices of simple `{ActorID, Pos}` entries. Tiles are not stored; load regenerates them from the spec.

---

## adapters/save

### Save / Load

`Save` marshals a `SaveFile` to indented JSON at a path (creating parent dirs as needed). `Load` reads and unmarshals it, checking the version field.

### SaveState

High-level helper that converts live state into a `SaveFile` and calls `Save`. It serializes each actor via `actor.ToParams()`, converts the area via `areaToSpecDTO`, and stores the ID counters.

### Reconstruct

Rebuilds a `*state.State` from a loaded `SaveFile`:
1. Decodes every actor's params and checks its references (`checkActors`, below). On any error it returns before the next steps, so a save that cannot load leaves the ID counters untouched.
2. Restores all atomic ID counters so new IDs don't collide with loaded ones.
3. Regenerates the area from `AreaSpecDTO` (spec + seed) using `pcg_area.Generator` — the area is never stored as tile data, only as a reproducible spec.
4. Creates a fresh state via the factory.
5. Reconstructs each actor via `state.Factory.NewActor` using the decoded param maps — the same entry point as a new actor. Saved features keep their IDs; defaults and grants skip what the save already has; weapon and armor features are rebuilt from the equipped items.

### Reference check

`checkActors` builds nothing. For each actor it runs `entryToParams`, then `checkReferences` against the factory's registries: classes, known and prepared spells, species, background, inventory item keys, saved feature keys, and for each effect the feature its type spawns and the spell it names. Empty and unknown species and backgrounds are skipped, as is the demo Goblin species. A saved item template must pass `registry.CheckItemKind` and have the same `Category` as the loaded entry under its key.

It collects every problem rather than stopping at the first, and returns one error listing each with its actor ID. See [Content catalogs](content-catalogs.md#saves) for what a content change does to an existing save.

Returns the state and the raw `Game` params map for the caller to configure the server. The game params include `rng_seed` and `rng_state` (the RNG's hex-encoded position); passing them to `game.NewGame` restores the RNG so the dice sequence continues where it left off. A save without `rng_state` falls back to the seed.

### JSON Type Fixups

Because Go's `encoding/json` decodes numbers as `float64` and structs as `map[string]any`, `entryToParams` re-marshals several fields back to their concrete Go types before passing them to the actor factory (`Stats`, `TurnBudget`, `[]types.Effect`, class map, feature specs, inventory specs, equipment spec, and `groups` as `[]types.GroupKey`; an unknown group key is a load error). Structs without JSON tags (`FeatureSpec`, `ItemSpec`, `ActorEquipmentSpec`) are encoded with capitalized field names, so the fixups read `Type`/`ID`/`Params`, `Key`/`Params` and `Weapon`/`Armor`.

### Tags

The adapter has no wrapper types for effects or item templates: the domain types write themselves, in the same form the content catalogs use. `types.Tags` marshals as a sorted array of tag keys, and enums such as effect types, durations, dice and rarities marshal as their names.

- **Effects:** `actorToEntry` saves each `types.Effect` as it is, and `entryToParams` decodes the list back into `[]types.Effect`.
- **Item templates:** weapon and armor items save their `types.ItemTemplate` as the `"spec"` param, and `decodeItemTemplate` decodes it on load. `ApplyParams` (`HintItemTemplate`) then replaces the registry template with the saved one, so a homebrew item keeps its own dice, AC and tags.
- **Loading:** an unknown tag key or enum name is a decode error, and `Reconstruct` fails rather than dropping the value.

### Server Integration

The server's event loop queues `CommandSave` onto `saveReqs` without blocking; the turn loop takes queued saves only at action boundaries (before a controller acts, or while a player chooses an action) and calls `SaveState` via `Server.saveNow`. A save requested during a reaction or prompt waits for the next boundary. Load is handled by the caller before `Server.Run` starts.

---

## What Is Missing

- **Game params stabilization** — `SaveFile.Game` is a `map[string]any` for mode/round/initiative order; the exact keys are not yet finalized.
- **Shield slot** — `ActorEquipmentSpec` has a `Shield` field, but the actor's `equipment` getter only saves `Weapon` and `Armor`, so an equipped shield is lost on load.
