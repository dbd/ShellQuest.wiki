# Implementation Progress

Current build status: `make build-internal` passes. `make test` passes.

See package docs for what is implemented in each package.

---

## Blocked / Missing

| Item | Notes |
|------|-------|
| `OnTurnStart` dispatch | Hook interface exists; `reduceTurnStarted` does not dispatch it |
| `OnRest` mechanics | `OnRest` hook implemented by Rage, Second Wind, Action Surge; no rest intent or game-loop trigger exists |
| `OnKill` dispatch | Hook interface exists; nothing calls it after `ActorDied` reduction |
| Condition features | Charmed, Frightened, Poisoned, Restrained — no `FeatureTypeKeyForEffect` mapping and no feature implementations |
| Death saves | No death save events, rolls, or stabilization mechanics |
| `ConcentrationCheck` event | Concentration-breaking hits dispatch directly to the feature hook rather than emitting a domain event |
| TargetSpec validation in resolver | `TargetSpec` is not validated inside `ResolveAttackIntent` or `ResolveActivateIntent`; range and relation checks happen only at the UI layer |
| Species specs | `specs/species/` does not exist; `feature/species/` has Lucky only |
| Item content | Limited selection; no armor variety, consumables, or magic items |
| Class spec completion | Barbarian, Fighter, Wizard levels 4+ not defined in `Progression` table |
| Area transitions | No multi-area support |

---

## Next Up

1. **`OnTurnStart` dispatch** — dispatch `hooks.Of[hooks.OnTurnStart](actor.Hooks())` from a new `ResolveStartTurnIntent` or from `reduceTurnStarted`
2. **Rest intent** — add `IntentRest` and dispatch `OnRest` hooks so Rage uses and Second Wind reset
3. **`OnKill` dispatch** — dispatch `hooks.Of[hooks.OnKill]` after `ActorDied` reduction
4. **Condition features** — implement Charmed, Poisoned, Frightened, Restrained as effect-spawned features
5. **Death saves** — add death save events, d20 roll at turn start when HP ≤ 0, stabilization at 3 successes
6. **Class spec completion** — define Barbarian levels 4–5 (Extra Attack, Fast Movement), Fighter and Wizard levels 3+
