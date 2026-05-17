# Issue #40 — Progression Package: Level-Up Flow

## Design Summary

- XP is tracked per-actor (`Actor.xp`). CR (`Actor.cr float64`) drives XP awards at death.
- `reduceActorDied` emits `XpGained` for opposing living actors (split evenly by `rules.XPForCR`).
- `reduceXpGained` detects threshold crossings via `rules.LevelForXP` and emits one `GrantFeature{FeatureLevelUpAvailable}` per level crossed.
- `LevelUpAvailable` is an activatable feature. The player activates it at will through the normal intent pipeline.
- `Activate()` prompts for class choice and returns `IntentLevelUp{ActorID, ClassKey}` on `ActivationResult`.
- `ResolveActivateIntent` handles the sub-intent: rolls `hitDie + CON modifier (min 1)`, emits `ClassLevelGained{ActorID, ClassKey, HPGain}`.
- `reduceClassLevelGained` increments the class level, applies `maxHp += HPGain`, and fans out `GrantFeature` events for the new level's grants.
- HP is rolled by the resolver and carried in `ClassLevelGained.HPGain`; reducers never roll.
- No `progression/` package — logic lives in `rules`, `state`, `feature`, and `resolve`.

---

## Step 1 — `events`

- Remove `InstanceID types.FeatureInstanceID` from `GrantFeature`; add `Params map[string]any`; fix all construction call sites
- Add `XpGained{ActorID types.ActorID, Amount int}`
- Add `ClassLevelGained{ActorID types.ActorID, ClassKey types.ClassKey, HPGain int}`
- Add stub cases to `state/reduce.go` dispatch for both new events so the build passes

---

## Step 2 — `rules`

- `XPForCR(cr float64) int` — static CR→XP table from SRD
- `LevelForXP(xp int) int` — Character Advancement table; returns total character level for a given XP total

No other packages touched.

---

## Step 3 — `state`

- Add `xp int` and `cr float64` to `Actor` with `ToParams()` entries

---

## Step 4 — `state`

Implement `reduceGrantFeature` (currently a TODO stub):

```go
func reduceGrantFeature(s *State, ev events.GrantFeature) []events.Event {
    a := actorFor(s, ev.TargetID)
    if a == nil {
        return nil
    }
    f, err := s.Features.NewWithParams(ev.Key, ev.Params, feature.Ctx{OwnerID: ev.TargetID})
    if err != nil {
        return nil
    }
    a.addFeature(f)
    return nil
}
```

---

## Step 5 — `state`

Implement `reduceActorDied`:

- Find all living actors in `s.Actors` whose faction opposes the dead actor
- Compute `xpEach = rules.XPForCR(dead.CR()) / len(recipients)` (integer division, floor)
- Return one `events.XpGained{ActorID: id, Amount: xpEach}` per recipient

Implement `reduceXpGained`:

- `a.xp += ev.Amount`
- Compute `gained = rules.LevelForXP(a.xp) - a.TotalLevel()`
- For each level crossed, append `events.GrantFeature{TargetID: ev.ActorID, Key: types.FeatureLevelUpAvailable}`

---

## Step 6 — `state`

Implement `reduceClassLevelGained`:

- Increment `actor.classes[ev.ClassKey].Level`; initialize the map entry if the class is new
- `a.maxHp += ev.HPGain`
- Look up the class spec from `registry.GlobalRegistry.Classes`
- Find the `LevelGrant` for the new level
- Return `GrantFeature` derived events for each key in `LevelGrant.GrantFeatures`

---

## Step 7 — `intent`, `hooks`

- Add `IntentLevelUp{ActorID types.ActorID, ClassKey types.ClassKey}` to `intent`
- Add `Prompter types.Prompter` to `hooks.ActivationCtx`
- Add `LevelUpIntents []intent.IntentLevelUp` to `hooks.ActivationResult`

---

## Step 8 — `feature`

Implement `LevelUpAvailable` activatable feature:

- `CanActivate` — always returns nil (feature only exists when earned)
- `Activate(ctx)` — prompts via `ctx.Prompter` with all class names from `ctx.Turn.Registry`; returns `ActivationResult{LevelUpIntents: []intent.IntentLevelUp{{ActorID: actor.ID(), ClassKey: chosen}}}`
- One-time use; consumed on activation
- Register factory under `types.FeatureLevelUpAvailable` in the feature registry

---

## Step 9 — `resolve`

In `ResolveActivateIntent`:

- Wire the actor's controller as `Prompter` into `ActivationCtx` (same pattern as `newRollContext`)
- After getting `ActivationResult`, for each `LevelUpIntent`:
  - Look up class spec to get `HitDie`
  - Roll `hitDie` using `ctx.RNG`; add CON modifier; floor at 1
  - Emit `events.ClassLevelGained{ActorID: i.ActorID, ClassKey: i.ClassKey, HPGain: roll}`
