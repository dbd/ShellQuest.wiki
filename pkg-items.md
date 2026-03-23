# Items

Package: `internal/domain/items`

## Purpose

The items package defines the item type system and concrete item implementations.

Items are **variable content** — unlike spells, features, or species, two items with the same `ItemKey` can differ in their tags and attributes. All tags and attributes are fixed at instantiation time by modifying the `ItemTemplate` before passing it to `NewItem()`. The UI and resolvers must read the actual item from the actor's inventory to know its complete state; the registry template is only the starting default.

---

## Interfaces (`interfaces.go`)

```go
type Weapon interface {
    types.Item
    Category() types.WeaponCategory
    Range() (types.DistanceFeet, types.DistanceFeet)  // (normal, long)
    ToHit() int
    BaseDamage() int
    RollDamage() dice.Dice
    Tags() types.Tags
}

type Armor interface {
    types.Item
    Category() types.ArmorCategory
    AC() int
    Strength() int   // minimum strength requirement
    Stealth() bool   // true = disadvantage on Stealth checks
    Tags() types.Tags
}

type Tool interface {
    types.Item
    Ability() types.Stat
    DC() int
    Crafts() []types.Item
}

type Equipable interface {
    types.Item
    GrantedFeature() *types.FeatureInstanceID  // nil if none
    SetGrantedFeature(id types.FeatureInstanceID)
    ClearGrantedFeature()
}
```

`types.Item` (from `internal/domain/types`) is the base:
```go
type Item interface {
    InstanceID() types.ItemInstanceID
    Key() types.ItemKey
    Category() types.ItemCategory
    Name() string
}
```

---

## Item Struct (`item.go`)

```go
type Item struct {
    id   types.ItemInstanceID
    name string
    spec types.ItemTemplate
}

func NewItem(spec types.ItemTemplate) Item
```

The caller modifies the template before passing it to `NewItem()`. All tags and attributes come from that template — they do not change after construction.

### TODO: `With*` helpers on `ItemTemplate`

`types.ItemTemplate` should gain functional modifier methods analogous to the `testutil.Actor` `With*` builders, so callsites can concisely construct variant items:

```go
// desired API — not yet implemented
TemplateDagger().WithTags(types.Tags{types.Burning: struct{}{}})
```

This makes one-off item construction readable without manual struct field mutation.

---

## Registry (`registry.go`)

```go
type Registry struct {
    templates map[types.ItemKey]types.ItemTemplate
}

func (r *Registry) Register(tmpl types.ItemTemplate)
func (r *Registry) Get(key types.ItemKey) (types.ItemTemplate, bool)
func RegisterDefaultItems(r *Registry)
```

The registry holds the default template for each item key. `RegisterDefaultItems` currently registers only the Dagger. Callers retrieve the template, apply any `With*` modifications, then call `NewItem()`.

---

## Armor Implementation (`armor.go`)

Implements the `Armor` interface. Reads `BaseAC` and `MaxDEXBonus` from the underlying `types.ItemTemplate`.

## Weapon Implementation (`weapon.go`)

Implements the `Weapon` interface. Reads damage dice, damage type, range, and properties from the `types.ItemTemplate`.

---

## Dagger (`items/weapon/dagger.go`)

```go
func TemplateDagger() types.ItemTemplate
```

Returns the default `ItemTemplate` for the dagger:
- Category: `ItemWeapon`
- Damage: 1d4 Piercing
- Normal range: melee (1 tile / 5 feet)
- Long range: thrown (4 tiles / 20 feet)
- Properties: Finesse, Light, Thrown

This is the only concrete weapon currently defined.

---

## Equipment and Inventory on Actor

Actors carry items in two structures:
- **Inventory** — all owned items, regardless of whether equipped.
- **Equipment** — items currently equipped, indexed by `EquipmentSlot` (MainHand, OffHand, Armor, etc.).

An item in `Equipment` is also in `Inventory`. Unequipping moves it back to inventory-only status; dropping removes it from both.

`actor.EquippedWeapon()` returns the weapon in the MainHand slot if present. The attack resolver calls this to get damage dice.

---

## ResolveEquipIntent Flow

1. `HoarderLookup(actorID)` → get actor.
2. Check `ItemInstanceID` is in `actor.Inventory()`.
3. Determine `Slot()` from the item.
4. If `actor.Equipment()[slot]` is occupied: emit `UnequipItem{TargetID, currentItemID}`.
5. Emit `EquipItem{TargetID, itemID}`.

The reducer `reduceEquipItem` moves the item into the equipment map. `reduceUnequipItem` moves it back to inventory-only.

---

## What Is Missing

- **`With*` helpers on `ItemTemplate`** — no functional modifier methods yet; callers must mutate structs directly.
- **Item content** — only Dagger exists; no swords, axes, bows, armor, shields, or consumables.
- **Armor items** — no armor templates defined; equipping armor is coded but has no content to equip.
- **Consumables** — no potion or scroll item type.
- **Item registry integration** — `Registry` exists but is not passed through `NewState`; items are not yet looked up from the registry during gameplay.

---

## Next Steps

- Add `With*` functional modifiers to `types.ItemTemplate` (e.g. `WithTags`, `WithDamageDice`).
- Add basic armor items (Leather Armor, Chain Mail) with correct `BaseAC` and `MaxDEXBonus`.
- Add Short Sword and Longsword weapon templates.
- Add a simple Healing Potion as a consumable item type.
- Wire item registry into `Factory.NewState` so items can be looked up by key.
