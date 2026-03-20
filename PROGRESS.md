# Implementation Progress

Current build status: `make build-internal` passes. `make test` passes.

See package docs for what is implemented in each package.

---

## Blocked / Missing

| Item | Notes |
|------|-------|
| `state.reduceGrantFeature` | Used for level-up grants; effect-spawned features bypass this via `reduceApplyEffect` |
| BeforeRoll/ModifyRoll/AfterRoll dispatch | Hook caches exist in feature.Manager; not yet wired into attack pipeline |
| Raging dispel | `Raging.Dispel()` needs `OnTurnEnd` hook to check attack/attacked-this-turn and emit `ExpireEffect` |
| `rules.Can*` wired into AI | Functions exist; AI controller calls them but doesn't use them to gate intents yet |
| PlayerController proper blocking | Currently a sentinel; server reads cmd channel directly |
| AI target selection non-deterministic | Map iteration; needs targeting + rules packages |
| resolve_spell.go | Not started |
| resolve_reaction.go | Not started |
| Spell content | `specs/spell/`, `spells/` packages are empty |
| Species features | `feature/species/`, `specs/species/` empty |
| Item content | Only Dagger exists; no armor items, consumables |
| Spec registries | Only ClassRegistry implemented; SpellRegistry, ItemRegistry, EffectRegistry, SpeciesRegistry planned |
| Pathfinding | No pathfinding; AI cannot navigate around obstacles |
| Progression / level-up | `internal/domain/progression/` not started |
| Save/load adapters | `internal/adapters/` not started |
| Area transitions | No multi-area support yet |
| Targeting mode in UI | Player attack hardcodes first enemy; no target selection cursor |

---

## Next Up

Vertical stack, in priority order:

1. **Roll hooks** — wire BeforeRoll/ModifyRoll/AfterRoll into `ResolveAttackIntent`
2. **AI targeting** — wire `rules.CanAttack` and `targeting` package for deterministic target selection
3. **UI targeting** — targeting cursor mode for player attack selection
4. **Raging dispel** — `Raging.Dispel()` via `OnTurnEnd` hook dispatch
5. **Attack bonus** — implement `rules.AttackBonus(actor)` using STR/DEX modifier + proficiency
6. **Spell resolver** — `resolve_spell.go` for attack-roll + save spells
7. **Reaction pipeline** — post-step-8 broadcast, collect reaction intents, process each
