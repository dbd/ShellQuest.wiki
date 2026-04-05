# Plan: Dispatch OnTurnEnd Hooks and Wire Raging Dispel

## Context
`Raging.Dispel()` exists and checks whether the actor attacked or was attacked this turn, but `OnTurnEnd` is never dispatched and `Dispel` is never checked. Without this, Rage never ends. This wires the full lifecycle: turn ends → `ResolveEndTurnIntent` fires OnTurnEnd hooks + checks Dispel hooks → expired Raging generates a single `ExpireEffect{SpawnedFeatureID}` → reducer removes both the effect and the spawned feature atomically.

---

## Design Decisions (resolved)

- `ExpireEffect` gains `SpawnedFeatureID` — when non-zero, reducer finds and removes the effect by its spawned feature's ID plus removes the feature itself. When zero or when `EffectType` is set, existing paths unchanged (Charmed, Blinded, etc. unaffected).
- No new `EffectInstanceID` type needed — `types.Effect.FeatureInstanceID` already links effect to spawned feature.
- `DispelResult.FeatureInstanceID` is the spawned feature's ID (previously `InstanceID`, renamed for clarity).
- `Dispel` hooks pre-indexed in feature.Manager (consistent with all other hooks).
- `ResolveEndTurnIntent` emits **one** `ExpireEffect` per dispelled feature; reducer owns both cleanups.
- OnTurnEnd hook errors: wrapped and returned from resolver (caller decides what to do).
- `featureeffects.RegisterAll` added to `NewFactory` — production gap, not test-only.
- `AdvanceTurn` resets the **previous** actor's `turnCtxs` entry (not the next actor's), so `LastTargeterID` set during other actors' turns is preserved until the targeted actor's own turn ends.
- Tests in `game/` use actual domain objects directly — no testutil needed.

---

## Files Changed

### 1. `internal/domain/events/effects.go` # DONE
Added `SpawnedFeatureID` and `Reason` fields to `ExpireEffect`; added `Duration` to `ApplyEffect`.

### 2. `internal/domain/events/combat.go` # DONE
Added `Targeted{SourceActorID, TargetActorID}` event emitted by attack resolver.

### 3. `internal/domain/state/reduce_effect.go` # DONE
`reduceExpireEffect` handles both paths: `SpawnedFeatureID` path iterates effects to find the matching one and removes both effect and feature; `EffectType` path removes by type as before.

### 4. `internal/domain/feature/manager.go` # DONE
Added `Dispel []hooks.Dispel` field, cleared in `Rebuild()`, indexed in loop, `DispelHooks()` on Manager interface and impl.

### 5. `internal/domain/state/actor.go` # DONE
Added `DispelHooks()` delegation to feature manager.

### 6. `internal/testutil/managers.go` # DONE
Mirrored `DispelHooks()` in `MockFeatureManager`.

### 7. `internal/testutil/actor.go` # DONE
Added `DispelHooks()` and `OnTurnEndHooks()` delegations.

### 8. `internal/domain/state/factory.go` # DONE
Added `featureeffects.RegisterAll` in the nil-registry block.

### 9. `internal/domain/hooks/interfaces.go` # DONE
`Dispel` interface: `Dispel(ctx *TurnCtx) DispelResult`.

### 10. `internal/domain/hooks/ctx.go` # DONE
`TurnCtx` gained `UsedAttack`, `WasTargeted`, `UsedMovement` bools. `DispelResult.FeatureInstanceID` (renamed from `InstanceID`).

### 11. `internal/domain/feature/effects/raging.go` # DONE
`Dispel(ctx *hooks.TurnCtx)` reads from context instead of private state.

### 12. `internal/domain/resolve/resolve.go` # DONE
Added `TurnEnder` interface and `TurnEnderLookup func(id types.ActorID) (TurnEnder, bool)` to `Ctx`.

### 13. `internal/domain/resolve/turn.go` # DONE
`ResolveEndTurnIntent` builds `hooks.TurnCtx` from intent fields, dispatches OnTurnEnd hooks, checks Dispel hooks, appends `ExpireEffect{SpawnedFeatureID}` for each non-zero result.

### 14. `internal/domain/intent/intents.go` # DONE
`IntentEndTurn` gained `Attacked`, `Targeted`, `Moved` bools.

### 15. `internal/domain/controller/controller.go` # DONE
`TurnCtx` gained `LastTargeterID types.ActorID`.

### 16. `internal/game/game.go` # DONE
`turnCtxs map[types.ActorID]controller.TurnCtx` field, initialized in `AddController`. `TurnEnderLookup` method wired into `resolveCtx()`.

### 17. `internal/game/turn.go` # DONE
`AdvanceTurn` saves `prev := g.CurrentActor()` before advancing index, then resets `g.turnCtxs[prev]` (the actor who just ended their turn) for both combat and exploration modes.

### 18. `internal/game/server.go` # DONE
`newEndTurnIntent` populates `Attacked`/`Moved` from `TurnBudget` and `Targeted` from `turnCtxs`. Both turn runners persist `turnCtxs[actor]` for AI, update `turnCtxs[ev.TargetActorID]` on `events.Targeted`, and return an error from the default controller branch.

### 19. Tests # DONE
- `internal/domain/resolve/attack_test.go` — hit/miss counts updated to 5/4 events; `Targeted` assertion added at index 0; `DealDamage` moved to index 4.
- `internal/domain/state/reduce_effect_test.go` — `TestReduceExpireEffect_BySpawnedFeatureID` added.
- `internal/game/game_test.go` — `TestTurnEnderLookup_Found`, `TestTurnEnderLookup_NotFound` added.
- `internal/game/server_test.go` — `TestNewEndTurnIntent_*`, `TestRunCombatTurn_TargetedUpdatesCtx`, `TestRunExplorationTurn_TargetedPreservedAcrossTurn`, `TestAdvanceTurn_*_ResetsPreviousActorCtx`, `TestAddController_InitializesTurnCtx` added.
- `internal/game/mode_test.go` — `newArmedModeGame` helper added for tests requiring equipped actors.

---

## Verification
```
make test
make lint
```

End-to-end: barbarian activates Rage, ends turn without attacking → EffectRaging and FeatureRaging both absent from actor state after `AdvanceTurn`.
