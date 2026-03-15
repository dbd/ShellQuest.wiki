# Items

Packages: `internal/domain/items`, `internal/domain/specs`, and spec content

## Purpose

The items package defines the item type system, the item registry, and concrete item implementations. The specs packages define static content (class specs, spell specs, item specs) keyed for registry lookup. Most spec directories are empty stubs — only class specs and one item (Dagger) are implemented.

---

## internal/domain/items

### Interfaces (`interfaces.go`)

```go
type Weapon interface {
    types.Item
    DamageDice() []types.Die
    DamageType() types.DamageType
    WeaponCategory() types.WeaponCategory
    NormalRange() types.DistanceTiles
    LongRange() types.DistanceTiles
    Properties() types.Tags
}

type Armor interface {
    types.Item
    ArmorCategory() types.ArmorCategory
    BaseAC() int
    MaxDEXBonus() int  // -1 means unlimited
}

type Tool interface {
    types.Item
    // tooling-specific methods planned
}

type Equipable interface {
    types.Item
    Slot() EquipmentSlot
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

### Item Struct (`item.go`)

```go
type Item struct {
    id   types.ItemInstanceID
    name string
    spec types.ItemTemplate
}

func NewItem(spec types.ItemTemplate) Item
```

`Item` wraps a `types.ItemTemplate` with a runtime instance ID. Templates are shared; instances are unique.

### Registry (`registry.go`)

```go
type Registry struct {
    templates map[types.ItemKey]types.ItemTemplate
}

func (r *Registry) Register(tmpl types.ItemTemplate)
func (r *Registry) Get(key types.ItemKey) (types.ItemTemplate, bool)
func RegisterDefaultItems(r *Registry)
```

`RegisterDefaultItems` is the single call that populates the item registry. Currently it registers only the Dagger. The registry holds templates; new item instances are created via `NewItem(template)`.

### Armor Implementation (`armor.go`)

Implements the `Armor` interface. Reads `BaseAC` and `MaxDEXBonus` from the underlying `types.ItemTemplate`.

### Weapon Implementation (`weapon.go`)

Implements the `Weapon` interface. Reads damage dice, damage type, range, and properties from the `types.ItemTemplate`.

---

## Dagger (`items/weapon/dagger.go`)

```go
func TemplateDagger() types.ItemTemplate
```

Returns the `ItemTemplate` for the dagger:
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

## internal/domain/specs/class

### ClassSpec (`spec.go`)

```go
type LevelGrant struct {
    Level      int
    FeatureKey types.FeatureKey
    // additional grant fields
}

type ClassSpec struct {
    Key     types.ClassKey
    Name    string
    HitDie  types.Die
    Grants  []LevelGrant  // features granted at each level
    // spellcasting profile, saving throw proficiencies, etc.
}
```

### Barbarian (`specs/class/barbarian.go`)

The Barbarian class spec is defined with levels 1–3 stubbed. Level 1 grants:
- Rage (`FeatureRage`)
- Unarmored Defense (planned — feature not yet implemented)

Level 2 grants Reckless Attack (planned). Level 3 grants Primal Path choice (planned).

The spec is loaded by `ClassRegistry.RegisterAll()`.

---

## Empty Spec Directories

| Directory | Status | Planned content |
|-----------|--------|----------------|
| `specs/spell/` | Empty | Spell specs (damage, range, components, save type) |
| `specs/features/` | Empty | Standalone feature specs not attached to a class |
| `specs/species/` | Empty | Species/race specs (Darkvision range, traits) |
| `specs/items/` | Empty | Item templates defined in spec files |

The `spells/` package at `internal/domain/spells/` is also empty — planned for spell implementations analogous to `feature/class/rage.go`.

---

## What Is Missing

- **Item content** — only Dagger exists; no swords, axes, bows, armor, shields, or consumables.
- **Armor items** — no armor templates defined; equipping armor is coded but has no content to equip.
- **Consumables** — no potion or scroll item type.
- **Spell specs** — `specs/spell/` is empty; needed before spell resolver can be implemented.
- **Species specs** — `specs/species/` is empty.
- **Item specs directory** — `specs/items/` is empty; item templates currently live in `items/weapon/dagger.go` rather than a spec file.
- **Item registry integration** — `Registry` exists but is not passed through `NewState`; items are not yet looked up from the registry during gameplay.

---

## Next Steps

- Add basic armor items (Leather Armor, Chain Mail) with correct `BaseAC` and `MaxDEXBonus`.
- Add Short Sword and Longsword weapon templates.
- Add a simple Healing Potion as a consumable item type.
- Define spell specs in `specs/spell/` for Fire Bolt and Magic Missile.
- Wire item registry into `Factory.NewState` so items can be looked up by key.
