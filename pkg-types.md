# Types & Dice

Packages: `internal/domain/types`, `internal/domain/dice`

## Purpose

These packages form the shared vocabulary for the entire domain. Both are stdlib-only — they import nothing from the project. Every other domain package imports `types`; this is the foundation everything else depends on.

---

## internal/domain/types

### IDs (`id.go`)

Typed `uint64` IDs for every entity kind: `ActorID`, `AreaID`, `FeatureInstanceID`, `ClassInstanceID`, `SpellID`, `ItemInstanceID`. Each has a `New*()` atomic counter and an `Invalid*` constant at zero. IDs are never reused within a session; `types.RestoreIDCounters(...)` resets them from save data on load.

### Stats (`stats.go`)

`Stats` holds the six D&D ability scores. `Stats.Get(stat)` returns the raw value; `Stats.Modifier(stat)` returns `(value-10)/2`. The stat type is the six constants `STR`…`CHA`.

### Action Economy (`action.go`)

`ActionCost` is an `iota+1` enum (so the zero value is unset, detectable by resolvers as "use default"). Constants: `CostAction`, `CostBonusAction`, `CostReaction`, `CostMovement`, `CostAttack`.

`TurnBudget` tracks spending: `ActionsUsed`, `AttacksUsed`, `BonusActionUsed`, `ReactionUsed`, `MovementUsed`. The `rules` package derives capacity from features and compares against these counts.

### Tags (`tags.go`)

`Tags` is a `map[Tag]bool` set used to attach typed metadata to items, effects, intents and contexts. `Tag` is any type with `String() string`.

Every tag type is a string type whose value is its key, and `String()` returns that key: `DamageType` (`tag.damage.*`), `WeaponSkill` (`tag.weapon.*`), `AttackType` (`tag.attack.*`), `ItemCategory` (`tag.item.category.*`), `WeaponCategory` (`tag.weapon.category.*`), `WeaponMastery` (`tag.weapon.mastery.*`), `ArmorCategory` (`tag.armor.category.*`), `Skill` (`tag.skill.*`), `SavingThrowProficiency` (`tag.saving_throw.*`) and `Tool` (`tag.tool.*`). Dots separate levels; underscores only join words inside one name (`tag.attack.direct_damage`).

`TagFromString(key)` returns the tag for a key, or nil. It reads `tagsByKey`, built from a list of every tag constant. `TestTagFromString_RoundTripsEveryConstant` parses the package source, so a new tag constant missing from that list, or two constants sharing a key, fails the test.

`String()` is the key, not a display name. Display names (a `Name()` method) are not added yet, so the UI shows raw keys for item categories.

### Effects (`effect.go`)

`types.Effect` is the lightweight value type for an applied condition — distinct from `domain/effect`, which manages lifecycle. Holds `EffectType` (a string constant like `"Raging"`), source IDs, concentration flag, duration, and ticks. Has a `Tick() bool` method that returns true when expired. `EffectType` is a string so serialized state is self-describing.

### Distance & Position

`DistanceFeet` and `DistanceTiles` are distinct int types (1 tile = 5 feet via `TileSize`). `Pos` is an `{X, Y int}` struct with an `IsAdjacent8` helper. `ToTiles(feet)` converts between units.

### Grid (`grid.go`)

`Grid[T]` is a `Width × Height` grid of cells stored as `Cells map[Pos]T`. `NewGrid[T](width, height)` makes an empty one; the type argument is explicit (`NewGrid[bool](w, h)`). `Set(p, v)` and `Cell(p)` write and read a cell; an unset cell reads as `T`'s zero value. `InBounds(p)` is true for `0 ≤ X < Width` and `0 ≤ Y < Height`. Procedural generation builds maps as `Grid[bool]` (see [Procedural Generation](pkg-procedural)).

### Interfaces (`interfaces.go`)

Read-only views used across packages to break import cycles. `ActorIdentity` (just `ID()`), `Progressor` (adds `ClassLevel`), `Combatant` (adds `IsDead`, `Stats`, `TurnBudget`), `AttackerProgressor` (composes both). These are intentionally minimal — hooks and resolvers receive only what they need.

### Keys

Typed string constants for every piece of content: `FeatureKey` (100+ constants), `ClassKey` (12), `SpellKey`, `ItemKey`, `SpeciesKey`. Keys identify specs and registry entries — not instances. Instance IDs are separate typed integers.

### Spells (`spells.go`)

`SpellSlotState`, `SpellSourceKey`, `CasterProgression`, `SpellcastingProfile` — the spell economy types. Not yet used in the active resolver but held on `Actor` for future use.

### Items (`items.go`)

`types.Item` is the base item interface including `ToParams() Params` (all items implement `Saveable`). `Inventory` is `[]*Item` with key and ID lookups. `ActorEquipment` holds two optional `*ItemInstanceID` pointers: `Weapon` and `Armor`. `ItemTemplate` is the default spec; `ItemSpec` is the save-wire form pairing a key with a flat params map.

### Reactions and Roll Types

`ReactionTrigger` (string): specific triggers, each checked by its own `rules.Triggered` function — `TriggerLeavesReach` (Opportunity Attack), `TriggerHitByAttack` (Shield), `TriggerTookDamage`.

`ActionOption` is one feature an actor could use, as shown to whoever is choosing: an activatable on its turn or a reaction in a window. `ID`, `Action` (the `ActionType` it is; unset for a reaction), `Cost` (the `ActionCost` it spends), `Name`, `Description`, and `Unavailable` — empty when it can be chosen, otherwise the player-facing reason it can't (`Available()`). A reaction spell also names its `Spell` and the `Classes` that have it prepared, so the chooser knows to pick a slot and a class. Controllers build these lists; the server and client only carry them.

`RollOutcome` (`roll.go`) is the plain result data of a d20 roll: type, roller, advantage/disadvantage, modifiers, `DC`, raw roll, total, natural 1/20, `Success`, reroll fields. `roll.Context` embeds it; events and intents (`events.Attack`, `IntentAttackRoll`) carry it, since they may hold data but not mutable objects.

`RollType` (int enum with `String()` method: ability check, attack, saving throw, skill check, initiative, concentration check).

### GroupKey (`faction.go`)

`GroupKey` is a typed string identifying a faction group. Named constants (`GroupKeyGoblin`, `GroupKeyAdventurer`, etc.) live here. The `Group` interface and builtin group instances live in `internal/domain/faction`.

### Saveable (`param.go`)

The serialization protocol: `Saveable` requires `ToParams() Params`. `Params` maps string keys to `Param` structs, each with a typed `Get`/`Set` pair and a `ParamHint` for type-coercion. `FlattenParams` serializes to `map[string]any`; `ApplyParams` deserializes from one, handling JSON `float64` → int coercion. See [Save & Savedata](pkg-save).

---

## internal/domain/dice

Dice rolling with no project dependencies. `Die` is the number of faces; `Dice` is a slice of dice (e.g., "2d6" = `Dice{D6, D6}`). `RepeatDie(d, n)` builds a `Dice` from a repeated die. `Die.Roll(rng)` and `Die.RollN(rng, n)` use a local unexported `rng` interface (`Roll(sides int) int`) so the package never needs to import `internal/rand`. See [Dice](pkg-dice) for more detail.

---

## Design Notes

- **Stdlib-only** — both packages import nothing from the project; any other package can import them without cycle risk.
- **Zero = invalid** for all IDs; `ActionCost` uses iota+1 so the zero value is detectable as "unset".
- **`EffectType` is a string** — human-readable constants like `"Raging"` make serialized state self-describing.
- **Keys not specs** — types holds the key constants; specs and behavior factories live in their own packages.

---

## What Is Missing

Nothing significant. Additional types will be added incrementally as spell, species, and item content is implemented.
