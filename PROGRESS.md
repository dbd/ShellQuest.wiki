# Implementation Progress

Current build status: `make build-internal` passes. `make test` passes.

See package docs for what is implemented in each package.

---

## v3 Foundations

The v3 roadmap is in [v3-foundations.md](plans/v3-foundations.md). Phases 1 to 5 and 6
are done; 5b is not.

| Phase | Delivered |
|-------|-----------|
| 1 | Fresh feature instances per actor, class key on features, resources on level-up; every feature and equipment saved; RNG state saved; saves taken at action boundaries |
| 2 | Resolvers find hooks by type with `hooks.Of` |
| 3 | Tests build real actors and states through factories |
| 4 | Owned-state rules: resources spent by the consuming feature; one mutation path per piece of state |
| 5 | Staged resolution: an attack's roll and its consequences are separate stages with a reaction window between them; Shield |
| 5b | **Not done.** Counterspell; needs Wizard progression and spells up to level 5 |
| 6 | Items, species, backgrounds, classes and spells load from JSON under `content/`; no Go file defines one; saves are checked against the loaded content before loading. See [Content catalogs](content-catalogs.md) |

---

## Blocked / Missing

| Item | Notes |
|------|-------|
| Counterspell (v3 Phase 5b) | Not started. The cast resolver is not yet split into a casting window and a follow-up |
| `OnRest` mechanics | `OnRest` hook implemented by Rage, Second Wind, Action Surge, Resourceful; no rest intent or game-loop trigger exists |
| `OnKill` dispatch | Hook interface exists; nothing calls it after `ActorDied` reduction |
| Condition features | Charmed, Frightened, Poisoned, Restrained — no `FeatureTypeKeyForEffect` mapping and no feature implementations |
| Death saves | No death save events, rolls, or stabilization mechanics |
| `ConcentrationCheck` event | Concentration-breaking hits dispatch directly to the feature hook rather than emitting a domain event |
| TargetSpec validation in resolver | `TargetSpec` is not validated inside `ResolveAttackIntent` or `ResolveActivateIntent`; range and relation checks happen only at the UI layer. `ResolveCastIntent` checks line of sight to each target but not range or relation |
| Species content | Human and High Elf only; the demo Goblin's species is a label with no catalog entry |
| Item content | All SRD weapons and armor are defined; no shields, consumables, or magic items |
| Class content | Barbarian, Fighter and Wizard are defined to level 3; levels 4+, subclasses and level-up choices are not |
| Spell content | Fire Bolt, Burning Hands, Magic Missile, Shield, Thunderwave only |
| New keys need Go | Content can only use keys declared in `types`; adding a new item, spell or class key still means editing Go |
| Content scenario tests | No test loads the shipped `content/` and plays it through the resolver. Wanted: a suite covering items, spells and classes at a high level, e.g. that the AOE spells still hit the right actors after a targeting change. `TestLoadDir_Shipped` only checks that the keys load; the per-definition spec tests were deleted with the Go definitions |
| Area transitions | No multi-area support |
| Prompts as options | `PromptCtx` should drop `Options []string`, `Boolean` and `Yes` for `Options []types.ControllerOption`; the client answers with the chosen option, used where it is read (prompts are never routed and do not pass through the controller). No `ActionPrompt` action type: `ActionType` is SRD semantics, a prompt is runtime |
| Tactical Mind vs SRD | `feature/class/tactical_mind.go` fires on every failed roll the Fighter makes (attacks, saves, initiative, concentration); the SRD limits it to a failed ability check, so it should check `rctx.Type`. It also rerolls the d20 with `rctx.Reroll()`; the SRD adds 1d10 to the check. Spending the Second Wind only when the check then succeeds is already right. The struct comment calls it a Barbarian feature; it is the Fighter's |
| Actor and controller created together | An actor can exist without a controller: actors are added to the state and `Game.AddController` is called separately (`game/server.go`, `cmd/spsq`, `cmd/espsq`). Roll hooks then get a nil `Prompter` (`resolve/utils.go` sets it only when `ControllerLookup` finds one), and Tactical Mind and Lucky panic calling `ctx.Prompter.Prompt`. Wanted: one central method that creates the actor and its controller together, so one without the other can't happen |
| Reactions as prompts | After prompts take options: a reaction window becomes a prompt whose options are the reaction choices (reaction spells, Opportunity Attack, decline), removing the separate reaction event and client state |

---

## Next Up

1. **Rest intent** — add `IntentRest` and dispatch `OnRest` hooks so Rage uses and Second Wind reset
2. **`OnKill` dispatch** — dispatch `hooks.Of[hooks.OnKill]` after `ActorDied` reduction
3. **Condition features** — implement Charmed, Poisoned, Frightened, Restrained as effect-spawned features
4. **Death saves** — add death save events, d20 roll at turn start when HP ≤ 0, stabilization at 3 successes
5. **Class content** — define Barbarian levels 4–5 (Extra Attack, Fast Movement), Fighter and Wizard levels 4+
6. **Counterspell (v3 Phase 5b)** — after Wizard progression and spell content reach level 5
