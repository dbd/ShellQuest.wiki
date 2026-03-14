# Item & Equip Implementation Plan

## Goal
Implement inventory items as self-contained interface values, equipment slots, an equip intent/event, and weapon-as-feature so the attack resolver and AI controller can use weapon range and damage.

---

## Done

- `types/items.go`: `Item` interface; `Inventory []*Item` with `GetItem`; `WeaponSpec` with `DamageDice`, `ToHit`, `BaseDamage`, `Reach`/`RangeNormal`/`RangeLong` as `DistanceFeet`; `ArmorSpec` with `Strength`, `Stealth`, `Category`; `ItemTemplate` with `Weight`/`Rarity`; `ItemCategory` expanded; `ActorEquipment{Weapon, Armor}` ✓
- `types/id.go`: `ItemInstanceID`, `InvalidItemInstanceID`, `NewItemInstanceID()` ✓
- `types/feature_key.go`: `FeatureWeapon`, `FeatureArmor` ✓
- `types/tags.go`: `AttackThrown` ✓
- `dice/die.go`: `Dice []Die` ✓
- `items/item.go`: `Weapon`, `Armor`, `Tool`, `Equipable` interfaces ✓
- `items/weapon.go`: `WeaponItem` with pointer receivers, `feature` field, `NewWeapon`, granted feature lifecycle methods ✓
- `items/armor.go`: `ArmorItem` with same pattern ✓
- `items/weapon/dagger.go`: dagger template ✓
- `events/items.go`: `EquipItem`, `UnequipItem`, `DisposeItem`, `GrantItem` ✓
- `events/feature.go`: `SourceEffectID` removed ✓
- `intent/intents.go`: `IntentEquip`, `IntentUnequip`, `IntentDisposeItem`, `IntentGrantItem` ✓
- `state/actor.go`: `inventory types.Inventory`, `equipment types.ActorEquipment`, `Equipment()`/`Inventory()`/`EquippedWeapon()`/`EquippedArmor()` ✓
- `resolve/resolve.go`: `Combatant` with `Equipment()`/`Inventory() types.Inventory` ✓
- `feature/weapon.go`: `Weapon` feature with `BeforeAttack` (ToHit) and `BeforeDamage` (dice + BaseDamage) ✓
- `feature/armor.go`: minimal `Armor` feature, correct `FeatureArmor` key and `f.armor.Name()` ✓
- `resolve/item.go`: uses `Inventory().GetItem()` ✓
- `state/reduce_item.go`: uses `inventory.GetItem()` ✓
- `items/item.go`: `Item` concrete struct (generic — scrolls, potions, rope, etc.) with `NewItem` ✓
- `items/interfaces.go`: `Weapon`, `Armor`, `Tool`, `Equipable` interfaces extracted into own file ✓

---

## Remaining

### Step 1 — AI controller range check

```go
weapon := actor.EquippedWeapon()
// weapon.Range() for target selection
```

Add unarmed fallback in the attack resolver when no weapon is equipped.
