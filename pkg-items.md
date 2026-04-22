# Items

Package: `internal/domain/items`

## Purpose

The items package defines the item type system and concrete item implementations.

Items are **variable content** — unlike spells, features, or species, two items with the same `ItemKey` can differ in their tags and attributes. All tags and attributes are fixed at instantiation time by modifying the `ItemTemplate` before passing it to `NewItem()`. The UI and resolvers must read the actual item from the actor's inventory to know its complete state; the registry template is only the starting default.

---

## Interfaces (`interfaces.go`)

The `types.Item` base interface (from `internal/domain/types`) requires `InstanceID()`, `Key()`, `Category()`, `Name()`, and `ToParams()`. The items package extends this with:

- **`Weapon`** — adds `Category()` (weapon category), `Range()` (normal/long), `ToHit()`, `BaseDamage()`, `RollDamage()` (returns `dice.Dice`), and `Tags()`.
- **`Armor`** — adds `Category()` (armor category), `AC()`, `Strength()` (minimum STR requirement), `Stealth()` (disadvantage flag), and `Tags()`.
- **`Shield`** — adds `AC()` bonus and `Tags()`. Shields are separate from armor; `Equipper` exposes `EquippedShield()` alongside `EquippedArmor()`.
- **`Tool`** — adds `Ability()`, `DC()`, and `Crafts()`.
- **`Equipable`** — adds `GrantedFeature()`, `SetGrantedFeature()`, `ClearGrantedFeature()` for equipment-spawned features.

---

## Item Struct (`item.go`)

`Item` wraps a `types.ItemTemplate` and generates an `ItemInstanceID` at construction time via `NewItem(spec)`. The caller modifies the template before passing it — all tags and attributes come from the template and do not change after construction.

---

## Registry (`registry.go`)

The registry holds default `ItemTemplate` values keyed by `types.ItemKey`. Callers retrieve a template, apply any modifications, then call `NewItem()`. `RegisterDefaultItems` currently registers only the Dagger.

---

## Weapon and Armor Implementations

`Weapon` and `Armor` concrete types read damage dice, damage type, range, properties, and AC from the underlying `types.ItemTemplate`.

---

## Dagger (`items/weapon/dagger.go`)

`TemplateDagger()` returns the default `ItemTemplate` for the dagger: 1d4 Piercing damage, melee normal range, 4-tile thrown long range, Finesse/Light/Thrown properties. This is the only concrete weapon currently defined.

---

## Equipment and Inventory on Actor

Actors carry items in two structures:
- **Inventory** — all owned items, regardless of whether equipped.
- **Equipment** — `ActorEquipment` holds two optional pointers: `Weapon *ItemInstanceID` and `Armor *ItemInstanceID`.

An item in `Equipment` is also in `Inventory`. `actor.EquippedWeapon()` returns the equipped weapon; the attack resolver calls this to get damage dice.

---

## What Is Missing

- **`With*` helpers on `ItemTemplate`** — no functional modifier methods yet; callers must mutate structs directly.
- **Item content** — only Dagger exists; no swords, axes, bows, armor, shields, or consumables.
- **Armor items** — no armor templates defined.
- **Item registry integration** — `Registry` exists but is not passed through `NewState`.

---

## Next Steps

- Add `With*` functional modifiers to `types.ItemTemplate` (e.g. `WithTags`, `WithDamageDice`).
- Add basic armor items (Leather Armor, Chain Mail) with correct `BaseAC` and `MaxDEXBonus`.
- Add Short Sword and Longsword weapon templates.
- Add a simple Healing Potion as a consumable item type.
- Wire item registry into `Factory.NewState` so items can be looked up by key.
