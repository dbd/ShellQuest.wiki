# Dice

Package: `internal/domain/dice`

## Purpose

The dice package provides the fundamental die-rolling primitives used throughout the domain. It defines the `Die` and `Dice` types used in damage expressions and the local `RNG` interface that breaks the import cycle between domain packages and `internal/rand`.

---

## Die and Dice (`die.go`)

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

type Dice []Die
```

`Die` is simply the number of sides. `Dice` is a slice of `Die` — a damage expression like "2d6" is represented as `Dice{D6, D6}`. Each die in the slice is rolled independently and summed.

### Methods

```go
func (d Die) Roll(rng RNG) int         // rolls once
func (d Die) RollN(rng RNG, n int) int // rolls n times, returns sum
```

### Constructor

```go
func RepeatDie(d Die, n int) Dice
```

Constructs a `Dice` slice by repeating `d` exactly `n` times. Used when scaling damage: `RepeatDie(D6, 2)` → `Dice{D6, D6}`.

---

## RNG Interface

```go
type RNG interface {
    Roll(sides int) int
}
```

A local copy of the roll interface, defined here to avoid importing `internal/rand` from domain packages. Any value satisfying `Roll(sides int) int` — including `*rand.Standard`, `*rand.Fixed`, and `testutil.FixedRNG` — can be passed to `Die.Roll` or `Die.RollN`.

This is the same pattern used in `internal/domain/hooks` and `internal/domain/roll`: each package that needs dice defines its own minimal interface rather than importing the concrete RNG implementation.

---

## Usage in Items

`items.Weapon.RollDamage()` returns `dice.Dice`. The attack resolver calls this method to get the damage expression, then rolls each die and sums the result:

```go
dmg := 0
for _, d := range weapon.RollDamage() {
    dmg += d.Roll(ctx.RNG)
}
```

This means two-handed weapons, sneak attack dice, and rage bonus dice are all expressed as `dice.Dice` slices that are summed at resolve time.

---

## What Is Missing

- **Dice arithmetic** — no `Add(Dice) Dice`, `Max(n int) Dice`, or other combinators; callers build `Dice` slices manually.
- **String representation** — no `String()` method on `Dice` to render "2d6+1d4" for the UI.
- **Advantage on damage** — no built-in support for rolling multiple sets and keeping the higher total (not a standard D&D rule, but useful for some features).
