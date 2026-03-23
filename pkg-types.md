# Types & Dice

Packages: `internal/domain/types`, `internal/domain/dice`

## Purpose

These packages form the shared vocabulary for the entire domain. Both are stdlib-only — they import nothing from the project. Every other domain package imports `types`; this is the foundation everything else depends on.

---

## internal/domain/types

### IDs (`id.go`)

Atomic counter generators for every entity kind. Each `New*()` function increments a package-level counter and returns a typed integer ID. All IDs are `uint64`. Invalid constants use zero as the sentinel.

```go
type ActorID           uint64
type AreaID            uint64
type FeatureInstanceID uint64
type ClassInstanceID   uint64
type SpellID           uint64
type ItemInstanceID    uint64

const InvalidActorID           ActorID           = 0
const InvalidFeatureInstanceID FeatureInstanceID = 0
// ... etc.

func NewActorID() ActorID
func NewFeatureInstanceID() FeatureInstanceID
func NewClassInstanceID() ClassInstanceID
func NewSpellID() SpellID
func NewItemInstanceID() ItemInstanceID
func NewAreaID() AreaID
```

### Stats (`stats.go`)

```go
type Stat int  // STR, DEX, CON, INT, WIS, CHA

type Stats struct { ... }

func (s Stats) Get(stat Stat) int
func (s Stats) Modifier(stat Stat) int  // (value - 10) / 2
```

### Action Economy (`action.go`)

```go
type ActionCost int

const (
    CostAction ActionCost = iota + 1  // zero value = unset
    CostBonusAction
    CostReaction
    CostMovement
    CostAttack
)

type TurnBudget struct {
    ActionsUsed     int
    AttacksUsed     int
    BonusActionUsed bool
    ReactionUsed    bool
    MovementUsed    DistanceTiles
}
```

`ActionCost` starts at `iota+1` so the zero value is unset. This prevents accidental use of an uninitialized cost field — if `Cost` is 0 on an intent, the resolver can detect it and apply a default (e.g., `CostAction` for attacks).

### Tags (`tags.go`)

```go
type Tag interface{ tag() }
type Tags map[reflect.Type]Tag

type DamageType     int
type WeaponSkill    int
type AttackType     int
type WeaponCategory int
type ArmorCategory  int
type WeaponMastery  int
```

### Effects (`effect.go`)

`types.Effect` is the lightweight value type for an applied condition. It is distinct from `domain/effect`, which manages the lifecycle.

```go
type EffectType string  // string constants like "Raging", "Charmed", etc.
// 15 SRD conditions + EffectRaging + EffectDisengaged

type Effect struct {
    Type              EffectType
    FeatureSourceID   FeatureInstanceID
    FeatureInstanceID FeatureInstanceID
    ActorSourceID     ActorID
    Concentration     bool
    Duration          Duration
    Ticks             Tick
}

func (e *Effect) Tick() bool  // returns true if expired after tick
```

### Duration (`duration.go`)

```go
type Duration int  // DurationIndefinite, and other constants
type Tick int
```

### Distance & Position (`distance.go`, `pos.go`)

```go
const TileSize = 5  // feet per tile

type DistanceFeet  int
type DistanceTiles int

type Pos struct{ X, Y int }

func (p Pos) IsAdjacent8(other Pos) bool  // 8-directional adjacency check
```

### Faction (`faction.go`)

```go
type Allegiance int  // Allied, Hostile, Neutral
type FactionID  int
```

### Interfaces (`interfaces.go`)

Read-only views used across packages to avoid circular imports:

```go
type ActorIdentity interface {
    ID() ActorID
}

type Progressor interface {
    ActorIdentity
    ClassLevel(ClassKey) int
}

type Combatant interface {
    ActorIdentity
    IsDead() bool
    ClassLevel(ClassKey) int
    Stats() Stats
    TurnBudget() TurnBudget
}

type AttackerProgressor interface {
    Combatant
    Progressor
}
```

### Keys (`feature_key.go`, `class_key.go`, `spell_key.go`)

Typed string constants for every piece of content. Over 100 `FeatureKey` constants, 12 `ClassKey` constants, and `SpellKey` constants. Keys identify specs and behavior registrations — not instances.

### Spells (`spells.go`)

```go
type SpellSlotState       struct{ ... }
type SpellSourceKey       string
type CasterProgression    int
type SpellcastingProfile  struct{ ... }
```

### Items (`items.go`)

```go
type ItemKey      string
type ItemCategory int  // ItemWeapon, ItemArmor, ItemScroll, ItemTool,
                       // ItemContainer, ItemPotion, ItemAmmo, ItemConsumable, ItemItem

type Rarity int

type Item interface {
    Name()   string
    ID()     ItemInstanceID
    Rarity() Rarity
    Type()   ItemCategory
    Weight() int
}

type Inventory []*Item

func (inv Inventory) GetItem(ItemInstanceID) Item

type ActorEquipment struct {
    Weapon *ItemInstanceID
    Armor  *ItemInstanceID
}

type ItemTemplate struct {
    Key      ItemKey
    Category ItemCategory
    BaseName string
    Weight   int
    Rarity   Rarity
    Weapon   *WeaponSpec
    Armor    *ArmorSpec
}

type WeaponSpec struct{ ... }
type ArmorSpec  struct{ ... }
```

### Reactions (`reaction.go`)

```go
type ReactionTrigger int  // TriggerAfterAttack, TriggerAfterDamage, TriggerAfterMove
```

### Utils (`utils.go`)

```go
// ActorIDValue used for initiative sorting
```

---

## internal/domain/dice

### Purpose

Dice rolling without any project dependencies. The `dice` package defines its own local RNG interface so it can remain stdlib-only.

```go
type Die int

const (
    D4   Die = 4
    D6   Die = 6
    D8   Die = 8
    D10  Die = 10
    D12  Die = 12
    D20  Die = 20
    D100 Die = 100
)

// local RNG — never imports internal/rand
type rng interface {
    Roll(sides int) int
}

func (d Die) Roll(rng rng) int
func (d Die) RollN(rng rng, n int) int
func RepeatDie(d Die, n int) []Die
```

The local `rng` interface in `dice` is unexported. The resolver receives `internal/rand.RNG` (which satisfies the same contract) and passes it down. This breaks the dependency chain: `dice` never needs to know about `internal/rand`.

---

## Design Notes

- **Stdlib-only** means these packages can be imported by anything without creating cycles.
- **All IDs are `uint64`** with zero as the invalid sentinel; `InvalidActorID = 0` etc.
- **`EffectType` is a string**, not an int — constants are human-readable values like `"Raging"`, making serialized state self-describing.
- **`ActionCost` iota+1** means zero-value intents can be detected and defaulted by resolvers.
- **Separate dice RNG interface** keeps the dice math independent of the concrete RNG implementation.
- **Keys not specs** — types holds the key constants; specs and behavior registrations live in their own packages.

---

## What Is Missing

Nothing significant. This package is largely complete for the current feature set. Additional item, spell, and species support types will be added incrementally as content is implemented.

---

## Next Steps

- Add remaining item support types as item content grows (e.g., consumable item fields).
- Add spell component types as spell resolver is implemented.
- Extend `TurnBudget` if additional economy slots are needed (e.g., object interaction).
