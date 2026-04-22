# Issue #32 — Wizard Class Spec

## Context

Add the Wizard class as the first spellcasting class. This requires extending `ClassSpec` with
spellcasting profile and eligible spell pool, adding `knownSpells` to actor state, and
implementing the multi-class-aware `MaxSpellSlots` rule.

## Decisions

- **SpellSlots are consumed, not granted.** `ClassSpec` carries `SpellcastingProfile`; a rule
  computes max slots from all classes at query time.
- **`CasterProgression` type renamed to `SpellcastingProficiency`** for consistency with `Spell*` naming.
- **`SpellcastingProfile` extended** with `Proficiency SpellcastingProficiency`; used at cast time
  to determine ability modifier (INT/WIS/CHA) and slot contribution.
- **`FeatureSpellcasting` is dropped.** The key exists from a bulk SRD import but serves no purpose.
- **`GrantSpells` removed from `LevelGrant`.** Replaced by `EligibleSpells` on `ClassSpec`.
- **`EligibleSpells map[int][]types.SpellKey`** keyed by class level (0 = cantrips). On level-up
  the player picks from all entries with key ≤ their current class level.
- **`knownSpells map[types.SpellKey]spell.SpellSpec` on actor.** Full spec in memory for resolver
  access without registry lookups. `Prepared bool` lives on `SpellSpec` (per-actor copy; value type
  so each actor has independent state). Starts empty; populated during character creation later.
  - Save (`ToParams`): `known_spells` param, `Get` reduces to `map[SpellKey]bool` (key → prepared)
  - Load (`NewActor` in `actor_factory.go`): read `known_spells` param, fetch spec from registry per key, set `Prepared`, populate map
- **`concentrating types.SpellKey` on actor** — tracks active concentration spell; zero value = none.
- **`SpellcastingProgression` on `LevelGrant`** captures per-level spellcasting counts. `PreparedSpells`
  is a fixed table value per SRD. `SlotLevel`/`SpellSlots` are Warlock pact magic only;
  `SorceryPoints`, `EldritchInvocations`, `ChannelDivinity` cover other class shapes.
- **`classspec.Lookup(key)`** static function for rules to get `SpellcastingProfile.Proficiency`
  without a registry dependency. `ClassProgress` stays simple (`Level int` only).

## Files to Change

### ~~`internal/domain/types/spells.go`~~ ✓ DONE
- ~~Rename `CasterProgression` → `SpellcastingProficiency`~~
- ~~Add `Proficiency SpellcastingProficiency` to `SpellcastingProfile`~~
- ~~Add `SpellcastingProgression` struct~~
- `ThirdCaster` does not exist in the SRD — do not add it

### ~~`internal/domain/specs/spell/spec.go`~~ ✓ DONE
- ~~Add `Prepared bool` to `SpellSpec`~~

### ~~`internal/domain/specs/class/spec.go`~~ ✓ DONE
- ~~Add `SpellcastingProfile` to `ClassSpec`~~
- ~~Add `EligibleSpells map[int][]types.SpellKey` to `ClassSpec`~~
- ~~Remove `GrantSpells` from `LevelGrant`~~
- ~~Add `SpellcastingProgression` to `LevelGrant`~~
- **REMAINING:** Add `Lookup(key types.ClassKey) (ClassSpec, bool)` static function

### ~~`internal/domain/specs/class/wizard.go`~~ ✓ DONE
- Full SRD cantrip + level 1 + level 2 spell lists populated
- Levels 1–3 with correct `SpellcastingProgression` counts

### ~~`internal/domain/state/actor.go`~~ ✓ DONE
- ~~`knownSpells map[types.SpellKey]spell.SpellSpec` field~~
- ~~`concentrating types.SpellKey` field~~
- ~~`KnownSpells()` and `Concentrating()` accessors~~
- ~~`known_spells` param in `ToParams()`~~
- **REMAINING:** `known_spells` param uses wrong `Hint` (`HintEquipment` — needs its own hint or `HintMap`)

### `internal/domain/state/factory.go`
- Add `SpellRegistry *registry.SpellRegistry` to `Factory`

### `internal/domain/state/actor_factory.go`
- In `NewActor`: read `known_spells` param, fetch each spec from `f.SpellRegistry`, set `Prepared`, populate `knownSpells` map

### `internal/domain/specs/class/spec.go`
- Add `Lookup(key types.ClassKey) (ClassSpec, bool)` — static map of all class specs; used by rules

### `internal/domain/rules/rules.go`
- Add `Classer` interface: `Classes() map[types.ClassKey]int` (ClassKey → class level)
- Add `MaxSpellSlots(actor Classer) [10]int`:
  - For each class, call `classspec.Lookup(key)` to get `SpellcastingProfile.Proficiency`
  - Compute contribution: FullCaster=level, HalfCaster=floor(level/2), NonCaster=0
  - Sum contributions → effective caster level
  - Return `types.SpellSlotTable[effectiveLevel]`

## Verification

- `make test` passes
- `make lint` passes
- `MaxSpellSlots` with a level-3 wizard returns `[10]int{0, 4, 2}`
- `MaxSpellSlots` multi-class: level-2 wizard + level-2 paladin (HalfCaster) → effective level 3 → `{0, 4, 2}`
- Actor `ToParams` + `NewActor` round-trip preserves `knownSpells` keys and `Prepared` state
