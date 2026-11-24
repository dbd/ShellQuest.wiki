# Hooks

Package: `internal/domain/hooks`

## Purpose

The hooks package defines all behavioral interfaces that features implement. It is the extension point for the domain: resolvers call hooks before and after each pipeline stage, features implement the hooks relevant to them, and resolvers find the implementers with `hooks.Of`.

**Key invariants:**
- Hooks never import `state` — they receive pre-computed values, never look up actor state themselves.
- Hooks never import `internal/rand` — they use the local `hooks.RNG` interface (`Roll(sides int) int`).
- Effects never implement hook interfaces — only features do.
- Most hook methods take a pointer context and return `error`.

---

## Local RNG Interface

`hooks.RNG` mirrors the single-method interface in `internal/rand` and `internal/domain/dice` without importing either. Contexts that need dice carry an `RNG` field; the resolver injects the concrete implementation.

---

## Discovery (`of.go`)

Hooks are discovered by type at the dispatch site. There is no per-hook index or cache.

```go
func Of[H Feature](providers []Feature) []H
```

`Of` returns the providers that implement `H`, in provider order. An empty result is normal. `H` is constrained to `Feature`, which rejects unrelated types but doesn't prove `H` is a hook interface.

Providers come from the actor's single hook accessor, `Hooks() []hooks.Feature`, which `state.Actor` and `testutil.Actor` both implement and the resolve interfaces declare. It returns a fresh slice, so callers never hold the feature manager's storage.

```go
hs := attacker.Hooks()
for _, h := range hooks.Of[hooks.BeforeAttack](hs) { ... }
for _, h := range hooks.Of[hooks.OnHit](hs) { ... }
```

Rules:
- Fetch an actor's hooks once per flow (`hs := a.Hooks()`) and run every `Of` for that actor against `hs`. Helpers take `[]hooks.Feature`, not the actor.
- `Of` is a per-dispatch snapshot. A feature added or removed during a dispatch shows up only in later dispatches. Anything that affects the current roll or attack writes to the context, not to the feature list.
- Dispatch follows feature-list order: saved features keep their order through save/load, and derived weapon and armor features come last. Hooks must not depend on that order.

### Adding a hook

1. Declare the interface here, embedding `Feature`.
2. Implement it on the feature, with a compile-time assertion beside the type: `var _ hooks.ModifyIncomingDamage = (*Raging)(nil)`. Dispatch is a type assertion, so without this line a signature mismatch silently drops the feature.
3. Dispatch it with `hooks.Of[hooks.X](hs)` at the call site.

Nothing on the actor, the feature manager or `testutil` changes.

---

## Hook Interfaces (`interfaces.go`)

All hook interfaces, including the roll hooks, embed a minimal `Feature` interface (`ID() types.FeatureInstanceID`) so dispatchers can identify which feature fired.

**Turn lifecycle:** `OnTurnStart`, `OnTurnEnd`, `OnRest`, `ModifyTurnBudget`

**Actions:** `BeforeAction`, `AfterAction`

**Combat:** `BeforeAttack`, `OnHit`, `BeforeDamage`, `AfterDamage`, `ModifyAttackingDamage`, `ModifyIncomingDamage`

**AC modification:** `ModifyAC` — called by `rules.AC`; receives `*ArmorClassCtx` that the hook can mutate.

**Other:** `OnKill`, `BeforeTarget`

**Activation & dispel:** `Activatable` (see below), `Dispel`

**Reactions:** `Reaction` (see below)

**Concentration:** `ConcentrationCheck` — called when a concentrating actor takes damage; feature sets the Constitution save modifier on `*ConcentrationCheckCtx`.

**Roll:** `BeforeRoll`, `ModifyRoll`, `AfterRoll` — defined in `hooks/roll.go`; see below.

---

## Roll Hooks (`roll.go`)

Roll hooks differ from the others in two ways: their methods return function types rather than returning `error`, and they carry a richer context.

```go
type BeforeRoll interface {
    Feature
    BeforeRoll(ctx *RollContext) roll.BeforeRoll
}
type ModifyRoll interface {
    Feature
    ModifyRoll(ctx *RollContext) roll.ModifyRoll
}
type AfterRoll interface {
    Feature
    AfterRoll(ctx *RollContext) roll.AfterRoll
}
```

`roll.BeforeRoll`, `roll.ModifyRoll`, `roll.AfterRoll` are **function types** (`func(ctx *roll.Context)`). The resolver collects the returned functions from all features and invokes them against the roll context in feature-list order.

`hooks.RollContext` is the shared context passed to all three hook methods:

```go
type RollContext struct {
    RollCtx  *roll.Context
    Prompter types.Prompter
    Actor    RollActor
}
```

- **`RollCtx`** — the in-progress roll; features call `rctx.SetAdvantage()`, `rctx.AddFlatBonus()`, `rctx.Reroll()`, etc.
- **`Prompter`** — used to ask the controller a yes/no question. Call `ctx.Prompter.Prompt(&types.PromptCtx{Boolean: true})` then check `prompt.Yes`. This is how Lucky and TacticalMind ask before spending a reroll.
- **`Actor`** — provides identity, class level, and resource access (`GetResource(key)`) so roll hooks can gate on remaining uses without importing state.

`roll.Context.RerolledTrigger` prevents a feature from prompting twice on the same roll — check that it doesn't already equal your feature key before prompting.

---

## Context Types

Each hook category gets its own context type:

- **`AttackCtx`** — attacker (`AttackerProgressor`), defender (`Combatant`), dice, hit/miss result, advantage flags, `ActionID` for correlating attack to damage events.
- **`DamageCtx`** — attacker, defender, base damage, actual damage, damage type, natural-20 flag.
- **`TurnCtx`** — actor identity, move points remaining, action/bonus/reaction points, turn number.
- **`ActivationCtx`** — actor (as `Classer`), turn and action context, RNG, params map.
- **`UseCtx`** — actor (as `Classer`); passed to `Use()` after the `ActivateFeature` event is applied.
- **`ReactionCtx`** — trigger type, reactor ID, initiator ID, initiator's prior position.
- **`RestCtx`** — actor (as `Classer`), long-rest flag.
- **`KillCtx`** — killer and victim identity.
- **`TargetCtx`** — source and target identity, cancel flag.
- **`ArmorClassCtx`** — has-armor, has-shield, stats, base AC, current AC, bonus; `ModifyAC` hooks mutate this.
- **`ConcentrationCheckCtx`** — actual damage taken, roll context, actor stats, failed flag, cast instance ID.

---

## Activatable

`Activatable` is the most complex hook. Four methods:
- `ActivationSpec(actor)` — display metadata (name, cost, target spec) for UI/AI; no side effects.
- `CanActivate(ctx)` — returns `error` if unavailable. Called speculatively.
- `Activate(ctx)` — **pure**: returns `ActivationResult` describing what should happen. Must not mutate state.
- `Use(ctx *UseCtx)` — called by the reducer after the `ActivateFeature` event to spend the use.

`ActivationResult` fields: `ApplyEffects`, `DirectDamage`, `HealIntent`, `FeatureGrantIntent`, `CapabilitiesIntent`, `Log`, `Cost`, `Cancel`.

---

## Reaction

`Reaction` has two methods:
- `ReactionSpec()` — declares trigger type and display metadata.
- `React(ctx)` — returns `ReactionResult`.

`ReactionResult` fields: `Negate` (e.g. Shield), `AttackIntent` (e.g. Opportunity Attack), effect/damage intents. `Cancel: true` skips the reaction.

---

## Constructors (`constructors.go`)

`constructors.go` provides `NewAttackCtx`, `NewDamageCtx`, `NewDamageCtxFromAttack`, `NewTurnCtx`, `NewRestCtx`, `NewKillCtx` — helpers that populate context fields consistently before dispatch.

---

## What Is Missing

- `OnRest` and `OnKill` hooks are defined and implemented by some features but not yet triggered from the game loop.
- `OnTurnEnd` is not dispatched by the game server turn loop.
