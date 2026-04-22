# Hooks

Package: `internal/domain/hooks`

## Purpose

The hooks package defines all behavioral interfaces that features implement. It is the extension point for the domain: resolvers call hooks before and after each pipeline stage, features implement the hooks relevant to them, and the feature manager dispatches to the right set.

**Key invariants:**
- Hooks never import `state` — they receive pre-computed values, never look up actor state themselves.
- Hooks never import `internal/rand` — they use the local `hooks.RNG` interface.
- Effects never implement hook interfaces — only features do.
- Most hook methods take a pointer context and return `error`.

---

## Local RNG Interface

`hooks.RNG` mirrors the same single-method interface in `internal/rand` and `internal/domain/dice` without importing either. Contexts that need dice carry an `RNG` field; the resolver injects the concrete implementation before calling hooks.

---

## Hook Interfaces

All hook interfaces embed a minimal `Feature` interface (requiring `ID() types.FeatureInstanceID`) so dispatchers can identify which feature fired. Each group corresponds to one pipeline stage:

**Turn lifecycle:** `OnTurnStart`, `OnTurnEnd`, `OnRest`, `ModifyTurnBudget`

**Actions:** `BeforeAction`, `AfterAction`

**Combat:** `BeforeAttack`, `OnHit`, `BeforeDamage`, `AfterDamage`, `ModifyAttackingDamage`, `ModifyIncomingDamage`

**AC modification:** `ModifyAC` — called by `rules.AC` to allow features (e.g., UnarmoredDefense, Shield of Faith) to override or adjust the computed AC. Receives an `*ArmorClassCtx` that the hook can mutate.

**Other:** `OnKill`, `BeforeTarget`

**Activation & dispel:** `Activatable` (see below), `Dispel`

**Reactions:** `Reaction` (see below)

**Roll:** `BeforeRoll`, `ModifyRoll`, `AfterRoll` — these do **not** embed `Feature` and do not return `error`; they take `*RollCtx`

---

## Roll Hooks

Roll hooks are different from the others: they wrap every d20 roll but are not yet wired into the attack pipeline.

`hooks.RollCtx` is a struct (not an interface) carrying a `*roll.Context` and a `ShouldReroll func(string) bool` callback. `BeforeRoll`, `ModifyRoll`, and `AfterRoll` all take `*RollCtx` and return nothing. Features modify the roll by calling methods on `ctx.RollCtx` directly (`SetAdvantage`, `AddFlatBonus`, `Reroll`, etc.). The `ShouldReroll` callback lets features like Lucky ask the controller whether to accept a reroll.

---

## Context Types

Each hook category gets its own context type (`AttackCtx`, `DamageCtx`, `TurnCtx`, `ActionCtx`, `ActivationCtx`, `ReactionCtx`, `RestCtx`, `KillCtx`, `TargetCtx`). Contexts carry only the data the hook stage needs — no raw `*state.Actor` references. Key fields:

- **`AttackCtx`** — attacker (`AttackerProgressor`), defender (`Combatant`), dice, hit/miss result, advantage flags. Shared between `BeforeAttack`, `OnHit`.
- **`DamageCtx`** — built from `AttackCtx` via `NewDamageCtxFromAttack`; carries base damage, actual damage, damage type, natural-20 flag.
- **`TurnCtx`** — movement remaining (tiles), action/bonus/reaction points, capped by `rules.Max*` derived values.
- **`ActivationCtx`** — actor (as `Progressor`), turn and action context, RNG, params map.
- **`ReactionCtx`** — trigger type, reactor ID, initiator ID, initiator's prior position.

---

## Activatable

`Activatable` is the most complex hook. It has four methods:
- `ActivationSpec(actor)` — returns display metadata (name, cost, target spec) for UI/AI discovery without side effects.
- `CanActivate(ctx)` — returns `error` if activation is not possible (e.g., no uses left). Called speculatively for UI greying-out.
- `Activate(ctx)` — **pure**: declares what should happen (effects to apply, damage to deal) via `ActivationResult`. Must not mutate state.
- `Use()` — called by the reducer after `ActivateFeature` event is applied to spend the use.

`ActivationResult` contains slices of `IntentEffect`, `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant` that the resolver converts into domain events.

---

## Reaction

`Reaction` has two methods:
- `ReactionSpec()` — declares the trigger type and display metadata.
- `React(ctx)` — returns `ReactionResult` with what the reaction does: negate the trigger, fire a counter-attack, apply effects.

`ReactionResult` can include `Negate: true` (e.g., Shield), `AttackIntent` (e.g., Opportunity Attack), or effect/damage intents. `Cancel: true` skips this reaction entirely.

---

## Constructors

`constructors.go` provides `NewAttackCtx`, `NewDamageCtx`, `NewDamageCtxFromAttack`, `NewTurnCtx`, `NewRestCtx`, `NewKillCtx` — helpers that populate context fields consistently before dispatch.

---

## What Is Missing

- `OnRest` and `OnKill` hooks are defined but not yet wired into any game loop.
- `BeforeRoll`/`ModifyRoll`/`AfterRoll` caches exist in the feature manager but are not called from the attack pipeline.

---

## Next Steps

- Wire `BeforeRoll`/`ModifyRoll`/`AfterRoll` into `ResolveAttackIntent` in the resolve package.
- Wire `OnTurnEnd` dispatch in the game server turn loop (needed for Raging dispel).
