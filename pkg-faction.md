# Faction

Package: `internal/domain/faction`

## Purpose

The faction package defines group-based identity for actors. Each actor belongs to one or more groups; groups declare which other groups they are hostile toward. This drives AI target selection and will drive spell targeting filters.

---

## Group Interface

`Group` is a minimal interface: `Key() types.GroupKey`, `Name() string`, `IsHostileTo([]Group) bool`. `IsHostileTo` takes the candidate's group slice and returns true if any of the candidate's groups matches a key in the receiver's hostile list.

Groups are implemented as an unexported struct constructed via `New(key, name, hostileTo...)`. The `hostileTo` list stores `GroupKey` values — not `Group` references — to avoid circular variable initialization.

---

## Named Groups

Package-level vars cover the built-in groups: `Goblin`, `Bandit`, `Guard`, `Adventurer`, `Townsfolk`, `Neutral`, `Undead`, `Beast`, `Civilized`. Hostility is one-directional by declaration but symmetric by convention — if Goblin lists Adventurer as hostile, Adventurer lists Goblin as hostile.

`Lookup(k types.GroupKey) (Group, bool)` resolves a key back to its `Group` via a switch statement. Used during actor deserialization to reconstruct the `[]faction.Group` slice from serialized `[]types.GroupKey` strings.

---

## Actor Integration

Actors store `[]faction.Group` at runtime. On serialization, `ToParams()` writes `[]types.GroupKey` (via `Key()` on each group). On load, `ApplyParams` reconstructs the slice using `faction.Lookup`. The `HintGroups` param hint handles both a direct `[]GroupKey` (passed in tests or main) and a `[]string` (from JSON round-trip).

---

## Hostility Query

`rules.RelationBetween(source, target)` is the single entry point for hostility checks. It calls `source.Groups()` and `target.Groups()`, then `IsHostileTo` to determine the relationship. `targeting.FilterEnemies.Allows(relation)` gates AI target selection and will gate spell targeting.

---

## What Is Missing

- **RelationFriendly** — `RelationBetween` returns `RelationNeutral` for non-hostile pairs; explicit ally relationships are not yet modeled.
- **Dynamic group changes** — groups can change through resolve/events (e.g., a charm effect shifting allegiance), but no event or reducer for this is implemented yet.
- **Content-defined groups** — new groups require a new `faction.New(...)` var and a `Lookup` case; there is no data-driven registry.
