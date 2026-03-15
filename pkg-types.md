# Types & Dice

Packages: `internal/domain/types`, `internal/domain/dice`

## Purpose

These packages form the shared vocabulary for the entire domain. Both are stdlib-only — they import nothing from the project. Every other domain package imports `types`; this is the foundation everything else depends on.

---

## internal/domain/types

### IDs (`ids.go`)

Atomic counter generators for every entity kind. Each `New*()` function increments a package-level counter and returns a typed integer ID.

```go
type ActorID          int64
type AreaID           int64
type FeatureInstanceID int64
type ClassInstanceID  int64
type SpellID          int64
type ItemInstanceID   int64
```

`NewAreaID()` was added when `world` became part of authoritative state.

### Stats (`stats.go`)

```go
type Stat int  // STR, DEX, CON, INT, WIS, CHA

type Stats struct { ... }

func (s Stats) Get(stat Stat) int
func (s Stats) Modifier(stat Stat) int  // (value - 10) / 2
```

### Action Economy (`action.go`)

```go
type ActionType int
type ActionCost int

const (
    CostAction ActionCost = iota + 1  // zero value = unset
    CostBonusAction
    CostReaction
    CostMovement
    CostAttack
)

type TurnBudget struct {
    ActionsUsed    int
    AttacksUsed    int
    BonusActionUsed bool
    ReactionUsed   bool
    MovementUsed   DistanceTiles
}
```

`ActionCost` starts at `iota+1` so the zero value is unset. This prevents accidental use of an uninitialized cost field — if `Cost` is 0 on an intent, the resolver can detect it and apply a default (e.g., `CostAction` for attacks).

### Tags (`tags.go`)

```go
type Tag interface{ tag() }
type Tags map[reflect.Type]Tag

type DamageType int    // 12 types: Bludgeoning, Piercing, Slashing, Fire, ...
type WeaponSkill int
type AttackType int
type WeaponCategory int
type ArmorCategory int
type WeaponMastery int
```

### Effects (`effect.go`)

`types.Effect` is the lightweight value type for an applied condition. It is distinct from `domain/effect`, which manages the lifecycle.

```go
type EffectType int  // 15 conditions + EffectRaging

type Effect struct {
    Type     EffectType
    Duration Duration
    // ...
}

func (e *Effect) Tick() bool  // returns true if expired after tick
```

### Duration (`duration.go`)

```go
type Duration int  // Instantaneous, Round, Minute, Hour, Concentration, ...
type Tick int

func (d Duration) Ticks() int
```

### Distance & Position (`distance.go`, `pos.go`)

```go
const TileSize = 5  // feet per tile

type DistanceFeet  int
type DistanceTiles int

type Pos struct{ X, Y int }

func Adjacent8(p Pos) []Pos  // 8-directional neighbors
func Adjacent4(p Pos) []Pos  // cardinal neighbors
func IsAdjacent8(a, b Pos) bool
```

### Faction (`faction.go`)

```go
type FactionID int
type Allegiance int  // Allied, Hostile, Neutral
```

### Interfaces (`interfaces.go`)

Read-only views used across packages to avoid circular imports:

```go
type ActorIdentity interface {
    ActorID() ActorID
    Name() string
}

type Combatant interface {
    ActorIdentity
    HP() int
    MaxHP() int
    Stats() Stats
    // ...
}

type Progressor interface { ... }
type AttackerProgressor interface { ... }
type Item interface { ... }
```

### Keys (`feature_key.go`, `class_key.go`, `spell_key.go`)

Typed string constants for every piece of content. Over 100 `FeatureKey` constants, 12 `ClassKey` constants, 200+ `SpellKey` constants. Keys identify specs and behavior registrations — not instances.

### Spells (`spells.go`)

```go
type SpellSlotTable    map[int][]int  // level → slots per spell level
type SpellSlotState    struct{ ... }
type CasterProgression int
type SpellcastingProfile struct{ ... }
```

### Items (`items.go`)

```go
type ItemKey      string
type ItemCategory int  // ItemItem, ItemWeapon, ItemArmor

type ItemTemplate struct {
    Key      ItemKey
    Name     string
    Category ItemCategory
    Rarity   Rarity
    Weight   int
}

type Rarity int
```

---

## internal/domain/dice

### Purpose

Dice rolling without any project dependencies. The `dice` package defines its own local RNG interface so it can remain stdlib-only.

```go
type Die int

const (
    D4  Die = 4
    D6  Die = 6
    D8  Die = 8
    D10 Die = 10
    D12 Die = 12
    D20 Die = 20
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
- **ActionCost iota+1** means zero-value intents can be detected and defaulted by resolvers.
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
