# Dice

Package: `internal/domain/dice`

## Purpose

The dice package provides the fundamental die-rolling primitives used throughout the domain. It defines the `Die` and `Dice` types used in damage expressions and the local `RNG` interface that breaks the import cycle between domain packages and `internal/rand`.

---

## Die and Dice (`die.go`)

`Die` is an int representing the number of sides (D4, D6, D8, D10, D12, D20, D100). `Dice` is a slice of `Die` — a damage expression like "2d6" is `Dice{D6, D6}`. Each die in the slice is rolled independently and summed.

`Die.Roll(rng)` rolls once. `Die.RollN(rng, n)` rolls n times and returns the sum. `RepeatDie(d, n)` constructs a `Dice` slice by repeating `d` n times — used when scaling damage (e.g., `RepeatDie(D6, 2)` for 2d6).

---

## RNG Interface

A local `RNG interface { Roll(sides int) int }` defined here to avoid importing `internal/rand` from domain packages. Any value satisfying `Roll(sides int) int` — including `*rand.Standard`, `*rand.Fixed`, and `testutil.FixedRNG` — can be passed to `Die.Roll`. This is the same single-method interface pattern used in `hooks` and `roll`.

---

## Usage in Items

`items.Weapon.RollDamage()` returns `dice.Dice`. The attack resolver calls this to get the damage expression, then rolls each die and sums the result. Two-handed weapons, sneak attack dice, and rage bonus dice are all expressed as `Dice` slices.

---

## What Is Missing

- **Dice arithmetic** — no `Add(Dice) Dice` or other combinators; callers build slices manually.
- **String representation** — no `String()` method on `Dice` to render "2d6+1d4" for the UI.
