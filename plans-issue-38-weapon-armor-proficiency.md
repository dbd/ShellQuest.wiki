# Issue #38: Weapon and Armor Proficiency Checks

## Context

`resolve/utils.go:78` hardcodes `proficient=true` when calling `rules.AttackBonus`, so every
class always adds its proficiency bonus to every weapon attack. Non-proficient armor also
has no mechanical penalty. This issue wires actual proficiency data into attack and spell
resolution.

SRD source of truth (pages 89, 92, 47, 77, 28):
- Weapon proficiency adds Proficiency Bonus to attack rolls.
- Lacking armor training: Disadvantage on any D20 Test involving Strength or Dexterity, and can't cast spells.
- Fighter: Simple + Martial weapons; Light, Medium, Heavy armor; saving throws: Strength + Constitution.
- Wizard: Simple weapons; no armor training; saving throws: Intelligence + Wisdom.
- Barbarian: Simple + Martial weapons; Light + Medium armor; saving throws: Strength + Constitution.
- Unarmed strikes are always proficient (universal, not class-gated).

The existing `types.Stats` saving throw proficiency system (`StrProf`/`DexProf`/etc. booleans +
`Stats.IsProficient`) is dead code — the bool fields are never set outside `stats.go`. This
issue replaces it with the unified `IsProficient` system so there is one proficiency path.

---

## Design

### 1. Add category to weapon/armor spec Tags

Every weapon spec file in `internal/domain/items/weapon/` adds its `WeaponCategory` directly
into the `Tags` map (same place `AttackMelee`, `ItemWeapon`, etc. live):

```go
// longsword.go (Martial example)
Tags: types.Tags{
    types.WeaponCategoryMartial: {},  // NEW
    types.ItemWeapon:            {},
    types.AttackMelee:           {},
    types.WeaponVersatile:       {},
    types.WeaponMasterySap:      {},
},
```

Every armor spec file in `internal/domain/items/armor/` adds its `ArmorCategory` to Tags the
same way.

Unarmed strike gets `types.WeaponCategorySimple` (or whichever is correct per SRD), but
`IsProficient` also special-cases `types.AttackUnarmed` as universally true so no class
declaration is required.

### 2. ✅ Add `GrantedProficiency` to `types.Effect` and a new effect type

**File:** `internal/domain/types/effect.go` — **DONE**

Deviations: field named `GrantedProficiency` (not `GrantedProficiency`).

No effect currently uses this. It is the extension point for feats, spells, and items that
grant temporary or permanent proficiency outside of class.

### 3. ✅ Add `GrantedProficiency types.Tags` to `ClassSpec` and populate classes

**File:** `internal/domain/specs/class/spec.go` — **DONE**

Deviations: field named `GrantedProficiency` (not `Profs`); `Tags` uses `bool` values (not
`struct{}{}`); saving throw profs use new `SavingThrowProficiency` tag type
(`SavingThrowStrength` etc.) rather than reusing `types.Stat`.

- **Fighter** — **DONE**: weapon categories, armor categories, `SavingThrowStrength`, `SavingThrowConstitution`.
- **Wizard** — **DONE**: `WeaponCategorySimple`, `SavingThrowIntelligence`, `SavingThrowWisdom`.
- **Barbarian** — **DONE**: weapon categories, armor categories, `SavingThrowStrength`, `SavingThrowConstitution`.

Shield training is deferred — no `ArmorCategory` value for shields exists yet.

### 4. ✅ Delete the old saving throw proficiency system

**File:** `internal/domain/types/stats.go` — **DONE**

`XxxProf bool` fields and `Stats.IsProficient` removed. New `SavingThrowProficiency` tag type
added with all six constants and `String()` method.

**File:** `internal/domain/rules/rules.go`

Change `SavingThrowBonus` to use `IsProficient` instead of `actor.Stats().IsProficient`:

```go
func SavingThrowBonus(actor SavingThrowActor, stat types.Stat) int {
    base := actor.Stats().Modifier(stat)
    if IsProficient(actor, types.Tags{stat: {}}) {
        base += actor.ProficiencyBonus()
    }
    return base
}
```

Where `SavingThrowActor` composes `Stater` and `ProficiencyActor`. Any existing callers of
`SavingThrowBonus` that already satisfy `Stater` will need to also satisfy `ProficiencyActor`
(i.e. expose `Classes()` and `ActiveGrantedProficiency()`).

### 5. Add `ActiveGrantedProficiency() types.Tags` to `state.Actor`

**File:** `internal/domain/state/actor.go`

Iterates `a.effects.All`, unions `GrantedProficiency` from each effect:

```go
func (a *Actor) ActiveGrantedProficiency() types.Tags {
    out := types.Tags{}
    for i := range a.effects.All {
        for tag := range a.effects.All[i].GrantedProficiency {
            out[tag] = struct{}{}
        }
    }
    return out
}
```

### 5. Add `rules.IsProficient`

**File:** `internal/domain/rules/rules.go`

```go
type ProficiencyActor interface {
    Classer
    ActiveGrantedProficiency() types.Tags
}

func IsProficient(actor ProficiencyActor, tags types.Tags) bool {
    if tags.Has(types.AttackUnarmed) {
        return true
    }
    for _, progress := range actor.Classes() {
        spec, ok := registry.GlobalRegistry.Classes.Get(progress.Class)
        if !ok {
            continue
        }
        for tag := range spec.GrantedProficiency {
            if tags.Has(tag) {
                return true
            }
        }
    }
    for tag := range actor.ActiveGrantedProficiency() {
        if tags.Has(tag) {
            return true
        }
    }
    return false
}
```

Single entry point. Works for weapons, armor, tools — whatever carries proficiency-relevant
tags. Callers pass `item.Tags()` which now includes the category.

### 6. Expose `ActiveGrantedProficiency()` on `resolve.Combatant`

**File:** `internal/domain/resolve/resolve.go`

Add to the `Combatant` interface:
```go
ActiveGrantedProficiency() types.Tags
```

`state.Actor` satisfies it via step 4.

### 7. Wire proficiency into attack and spell resolution

**File:** `internal/domain/resolve/utils.go` — `rollAttack()`, `case types.RollTypeAttack`:

```go
w := attacker.EquippedWeapon()
if w == nil {
    return actx, fmt.Errorf("attacker has no weapon")
}
proficient := rules.IsProficient(attacker, w.Tags())
rollCtx.StatModifier = rules.AttackBonus(attacker, w.Tags(), proficient)

if a := attacker.EquippedArmor(); a != nil && !rules.IsProficient(attacker, a.Tags()) {
    rollCtx.Disadvantage = true
}
```

**File:** `internal/domain/resolve/spell.go` — `ResolveCastIntent()`, after economy checks:

```go
if a := caster.EquippedArmor(); a != nil && !rules.IsProficient(caster, a.Tags()) {
    return evts, fmt.Errorf("cannot cast spells while wearing non-proficient armor")
}
```

**Out of scope:** Disadvantage on STR/DEX ability checks from non-proficient armor (SRD p.92).
Ability check resolution doesn't flow through `rollAttack`; covering it requires a separate
effort.

---

## Files Modified

| File | Status | Change |
|------|--------|--------|
| `internal/domain/types/stats.go` | ✅ | Remove `XxxProf bool` fields + `Stats.IsProficient`; add `SavingThrowProficiency` tag type |
| `internal/domain/types/effect.go` | ✅ | Add `GrantedProficiency Tags` to `Effect`; add `EffectGrantedProficiency` constant |
| `internal/domain/specs/class/spec.go` | ✅ | Add `GrantedProficiency types.Tags` to `ClassSpec` |
| `internal/domain/specs/class/fighter.go` | ✅ | Populate `GrantedProficiency` (weapons + armor + saving throws) |
| `internal/domain/specs/class/wizard.go` | ✅ | Populate `GrantedProficiency` (weapons + saving throws) |
| `internal/domain/specs/class/barbarian.go` | ✅ | Populate `GrantedProficiency` (weapons + armor + saving throws) |
| `internal/domain/items/weapon/*.go` (all specs) | ☐ | Add `WeaponCategory` tag to each weapon's Tags |
| `internal/domain/items/armor/*.go` (all specs) | ☐ | Add `ArmorCategory` tag to each armor's Tags |
| `internal/domain/state/actor.go` | ☐ | Add `ActiveGrantedProficiency() types.Tags` |
| `internal/domain/rules/rules.go` | ☐ | Add `ProficiencyActor`, `SavingThrowActor` interfaces; add `IsProficient`; update `SavingThrowBonus` |
| `internal/domain/resolve/resolve.go` | ☐ | Add `ActiveGrantedProficiency()` to `Combatant` |
| `internal/domain/resolve/utils.go` | ☐ | Replace hardcoded `true`; add armor disadvantage |
| `internal/domain/resolve/spell.go` | ☐ | Block spellcasting with non-proficient armor |

---

## Verification

1. `make test` — all existing tests pass.
2. New tests in `internal/domain/rules/rules_test.go` for `IsProficient`:
   - Weapon category match (fighter + longsword → true)
   - No match (wizard + longsword → false)
   - Wizard + dagger → true (Simple weapons)
   - Unarmed always proficient regardless of class
   - Effect-granted proficiency (actor with `EffectGrantedProficiency` carrying matching tag → true)
   - Armor category match (fighter + chain mail → true)
   - Saving throw match (fighter + Strength save → true; wizard + Strength save → false)
3. New tests in `internal/domain/items/weapon/` and `internal/domain/items/armor/` verifying `Tags()` returns include the category.
4. `make lint` — no new errors.
5. Manual: Wizard with longsword — proficiency bonus absent from attack roll.
6. Manual: Wizard in chain mail — spell cast blocked; weapon attack rolls with disadvantage.
