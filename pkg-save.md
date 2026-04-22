# Save & Savedata

Packages: `internal/adapters/save`, `internal/savedata`


## Purpose

These two packages implement JSON save/load for the game state. `savedata` defines the wire format (plain structs with JSON tags, no domain types). `adapters/save` owns the conversion between live `*state.State` / `*world.World` and those DTOs, and handles JSON marshaling to/from disk.

---

## savedata

Defines `SaveFile` — the top-level JSON envelope holding a version field, a `Game` params map, `IDCounters` (one uint64 per ID type so counters can be restored after load), an `Actors` slice of flat param maps, and a `WorldDTO`.

`CurrentVersion = 1`. `Load` returns an error on mismatch.

`ActorEntry.Params` is a flat `map[string]any` produced by `actor.ToParams()`. Each key corresponds to one of the actor's serializable fields (`id`, `name`, `hp`, `features`, `effects`, etc.).

`WorldDTO` serializes the four world maps (`Opaque`, `Blocked`, `ActorPos`, `Occupant`) as slices of simple `{X, Y}` / `{ActorID, Pos}` entries.

---

## adapters/save

### Save / Load

`Save` marshals a `SaveFile` to indented JSON at a path (creating parent dirs as needed). `Load` reads and unmarshals it, checking the version field.

### SaveState

High-level helper that converts live state into a `SaveFile` and calls `Save`. It serializes each actor via `actor.ToParams()`, converts the world via `WorldToDTO`, and stores the ID counters.

### Reconstruct

Rebuilds a `*state.State` from a loaded `SaveFile`:
1. Restores all atomic ID counters so new IDs don't collide with loaded ones.
2. Creates a fresh state via the factory.
3. Regenerates the world from `WorldSpecDTO` (spec + seed) using `pcg_world.WorldGenerator` — the world is never stored as tile data, only as a reproducible spec.
4. Reconstructs each actor via the factory using the deserialized param maps.

Returns the state and the raw `Game` params map for the caller to configure the server.

### JSON Type Fixups

Because Go's `encoding/json` decodes numbers as `float64` and structs as `map[string]any`, `entryToParams` re-marshals several fields back to their concrete Go types before passing them to the actor factory (`Stats`, `TurnBudget`, `[]types.Effect`, class map, feature specs, inventory specs, equipment spec).

### Server Integration

The server handles `CommandSave` in its event loop, calling `SaveState` with the current state, world, game params, and counters. Load is handled by the caller before `Server.Run` starts.

---

## What Is Missing

- **Load flow in server** — `Reconstruct` is implemented but not yet wired into the main binary's "continue" path; there is no "load save" option at startup.
- **Game params stabilization** — `SaveFile.Game` is a `map[string]any` for mode/round/initiative order; the exact keys are not yet finalized.
- **Inventory reconstruction** — items are stored as `[]types.ItemSpec`; the factory needs the item registry to reconstruct them from specs.
