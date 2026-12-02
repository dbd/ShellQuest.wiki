# Items

Package: `internal/domain/items`

## Purpose

The items package defines the item type system and concrete item implementations.

Items are **variable content** — unlike spells, features, or species, two items with the same `ItemKey` can differ in their tags and attributes. All tags and attributes are fixed at instantiation time by modifying the `ItemTemplate` before passing it to `NewItem()`. The UI and resolvers must read the actual item from the actor's inventory to know its complete state; the registry template is only the starting default.

---

## Interfaces (`interfaces.go`)

The `types.Item` base interface (from `internal/domain/types`) requires `InstanceID()`, `Key()`, `Category()`, `Name()`, and `ToParams()`. The items package extends this with:

- **`Weapon`** — adds weapon category, `Range()` (normal/long feet), `ToHit()`, `BaseDamage()`, `RollDamage()` (returns `dice.Dice`), and `Tags()`.
- **`Armor`** — adds armor category, `AC()`, `Strength()` (minimum STR requirement), `Stealth()` (disadvantage flag), and `Tags()`.
- **`Equipable`** — adds `GrantedFeature()`, `SetGrantedFeature()`, `ClearGrantedFeature()` for equipment-spawned features.

`AsArmor(i types.Item) (Armor, bool)` and `AsWeapon(i types.Item) (Weapon, bool)` narrow a `types.Item` (for example `EquipItem.Item`) to the richer interface, so callers check one type instead of adding a helper per property: `if a, ok := items.AsArmor(ev.Item); ok && a.Category() == types.ArmorCategoryHeavy { … }`.

---

## Item Struct (`item.go`)

`Item` wraps a `types.ItemTemplate` and generates an `ItemInstanceID` at construction time via `NewItem(spec)`. The caller modifies the template before passing it — all tags and attributes come from the template and do not change after construction. `NewWeapon` and `NewArmor` are typed constructors that validate the template before wrapping it. An item's name starts as the template's `BaseName`, and that is also the default of its `"name"` param, so an item built without a saved name keeps it.

`WeaponItem` and `ArmorItem` save their template as the `"spec"` param (`HintItemTemplate`). On load the registry builds the item from the template for its key, then `ApplyParams` replaces it with the saved template when there is one, so an item that differs from its registered template (homebrew dice, AC or tags) comes back as saved. Plain `Item`s have no `"spec"` and always load as their template.

`Item.Key()` returns the item's own `key` when one is set and otherwise falls back to the template's key. Templates are constants, so an item generated from one can carry its own key. The `"key"` param saves it, and its default is `""` so params without a key leave the fallback in place.

---

## Registry (`registry.go`)

The item registry maps `types.ItemKey` to a `Factory func(params map[string]any, ctx Ctx) (types.Item, error)`. Factories deserialize instance-level overrides from the params map on top of the default template — this is the save/load path.

`r.RegisterTemplate(tmpl)` registers a factory under `tmpl.Key` that builds a weapon, an armor or a plain item, depending on which spec the template carries; a template with both a weapon and an armor spec is an error. Each item built gets its own copy of the template. `Has(key)`, `Category(key)` and `Keys()` answer questions about what is registered without building an item; the save adapter uses the first two to check a save before loading it.

The registry is the `Items` field of the registry set. `registry.LoadDir` fills it from `content/items/*.json`, and the state factory uses the one it is given, falling back to `registry.GlobalRegistry.Items`. `NewActor` builds every actor's Unarmed Strike from it, so the content must define `item.weapon.unarmed_strike`.

---

## Weapons (`content/items/weapon.json`)

All SRD 5.2.1 weapons are defined. Simple melee: Club, Dagger, Greatclub, Handaxe, Javelin, Light Hammer, Mace, Quarterstaff, Sickle, Spear. Simple ranged: Dart, Light Crossbow, Shortbow, Sling. Martial melee: Battleaxe, Flail, Glaive, Greataxe, Greatsword, Halberd, Lance, Longsword, Maul, Morningstar, Pike, Rapier, Scimitar, Shortsword, Trident, Warhammer, War Pick, Whip. Martial ranged: Blowgun, Hand Crossbow, Heavy Crossbow. Plus Unarmed Strike.

Each weapon template sets damage dice, damage type, normal/long range, and property tags (Finesse, Light, Thrown, Versatile, Heavy, Reach, Two-Handed, Loading).

---

## Armor (`content/items/armor.json`)

All SRD 5.2.1 armor types are defined. Light: Padded, Leather, Studded Leather. Medium: Hide, Chain Shirt, Scale Mail, Breastplate, Half Plate. Heavy: Ring Mail, Chain Mail, Splint, Plate.

Each armor template sets base AC, minimum STR requirement, and stealth disadvantage flag.

Every template sets `Category` to the weapon or armor item category to match its spec; the loader rejects one that does not. The format is in [Content catalogs](content-catalogs.md).

---

## Equipment and Inventory on Actor

Actors carry items in two structures:
- **Inventory** — all owned items, regardless of whether equipped.
- **Equipment** — `ActorEquipment` holds optional pointers: `Weapon *ItemInstanceID` and `Armor *ItemInstanceID`.

An equipped item is also in inventory. `actor.EquippedWeapon()` returns the live weapon item; the attack resolver calls this to get damage dice.

---

## What Is Missing

- **Shields** — interface and type defined but no concrete shield templates.
- **Consumables** — Healing Potion and similar not implemented.
- **Tool items** — `Tool` interface defined but no implementations.
- **`With*` template helpers** — no functional modifier methods; callers must mutate structs directly.

---

## Next Steps

- Add shield templates and wire `EquippedShield()` into AC calculation.
- Add Healing Potion as a consumable that emits `HealDamage`.
