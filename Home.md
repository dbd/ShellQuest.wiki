# Core Design: Terminal Dungeon & Dragons

## Purpose

This document defines the **authoritative architecture** for the project. All new work MUST conform to these rules. If code conflicts with this document, the code must be updated or this document must be revised first.

### Primary Goals

- One execution model for **attacks, spells, items, movement, interactions, reactions**
- Deterministic, testable domain logic
- Strict package boundaries (no cycles; stable `types` and `state`)
- Clean save/load and future multiplayer support
- Multi-PC single-player support
- **Features = behavior**
- **Effects = lifecycle**

---

# Non-Negotiable Invariants

## 1) State Changes Only Through Events and Reducers

The authoritative world state is `domain/state.State`.

The only legal mutation path:

```
Resolve(Intent) -> []Event
Reduce(State, Event) -> State
```


No other package may mutate state.

---

## 2) One Intent Pipeline for All Verbs

All verbs go through the same resolution stages:

- Attack
- Cast Spell
- Use Item
- Move
- Interact
- Reactions

### Authoritative Stages

1. Validate (legality, resources, targeting)
2. Resolve (rolls/saves/outcomes)
3. Emit Events (facts)
4. Reduce (pure state transition)

There is no separate “spell engine” or “attack engine”.

---

## 3) Effects Are Lifecycle; Features Are Behavior

### Effects
- Temporary state attached to actors
- Have duration and optional concentration
- Tick and expire
- Modify rules while present

### Features
- Provide modifiers
- Provide hooks
- Grant intent options
- Emit events
- React to events

A feature may apply an effect.  
Features do not tick.

---

## 4) Domain Has Zero UI / Transport / Storage Knowledge

Domain packages MUST NOT import:

- UI packages
- lipgloss
- Network DTOs
- Save/load adapters

---

## 5) Content Is Keyed

Intents reference content by key:

- `SpellKey`
- `ItemKey`
- `FeatureKey`
- `EffectKey`
- `SpeciesKey`
- `ClassKey`

Resolvers look up specs via registries.

Events contain IDs and values — never full objects.

---

# Authoritative Package Tree

```
internal/
  domain/
    types/
      ids.go
      keys.go
      geom.go
      tags.go
      dice.go
      combat.go
      targeting.go
      time.go

    state/
      state.go
      actor.go
      map.go
      inventory.go
      resources.go
      effects.go
      features.go
      spells.go
      factions.go

    events/
      event.go
      turn_events.go
      combat_events.go
      spell_events.go
      item_events.go
      effect_events.go
      feature_events.go

    reduce/
      reduce.go
      reduce_turn.go
      reduce_combat.go
      reduce_spell.go
      reduce_item.go
      reduce_effect.go
      reduce_feature.go
      validate_invariants.go

    intent/
      intent.go
      attack.go
      cast_spell.go
      use_item.go
      move.go
      interact.go
      end_turn.go
      reaction.go
      templates.go

    specs/
      spell/
        spell_spec.go
        scaling.go
        components.go
      item/
        item_spec.go
        equipment.go
        consumable.go
      feature/
        feature_spec.go
      effect/
        effect_spec.go
      species/
        species_spec.go
      class/
        class_spec.go
        progression.go

    registry/
      registry.go
      spell_registry.go
      item_registry.go
      feature_registry.go
      effect_registry.go
      species_registry.go
      class_registry.go

    rules/
      ctx.go
      queries.go
      modifiers.go
      targeting.go
      economy.go
      proficiency.go
      spellcasting.go
      advantage.go
      damage.go

    feature/
      handler.go
      hooks.go
      dispatch.go
      eval.go
      builtins/
        combat/
        casting/
        utility/

    effects/
      handler.go
      dispatch.go
      tick.go
      eval.go
      builtins/
        conditions/
        buffs/
        concentration/

    resolve/
      resolver.go
      pipeline.go
      validate.go
      outcome.go
      hooks_integration.go
      resolve_attack.go
      resolve_spell.go
      resolve_item.go
      resolve_move.go
      resolve_reaction.go

    progression/
      chargen.go
      levelup.go
      grants.go

  controller/
    game.go
    combat_flow.go
    exploration_flow.go
    input_router.go
    apply.go
    snapshot.go

  adapters/
    ui/
      view/
        snapshot.go
        actor_view.go
        tile_view.go
        log_view.go
    save/
      encode.go
      decode.go
    net/
      protocol.go
      encode.go
      decode.go
```

---

# Dependency Rules (Strict)

### Hard Constraints

- `types` → stdlib only
- `state` → `types`
- `events` → `types`
- `reduce` → `state`, `events`, `types`
- `intent` → `types`
- `specs/*` → `types`
- `registry` → `specs/*`, `types`
- `rules` → `types`, `state`, `registry`
- `feature` → `types`, `state`, `events`, `registry`, `rules`
- `effects` → `types`, `state`, `events`, `registry`, `rules`
- `resolve` → `intent`, `state`, `events`, `types`, `registry`, `rules`, `feature`, `effects`
- `controller` → may import domain + adapters
- `adapters` → may import domain
- **Domain must never import adapters**

Cycles are a design failure.

---

# Core Concepts

## State

`domain/state` is authoritative.

`state.Actor` lives here.

It contains:

- Identity (`ActorID`, name, faction)
- Progression keys (`SpeciesKey`, `ClassLevels`)
- Resources (HP, slots, movement, action economy)
- Inventory/equipment references
- Active effects
- Known/prepared spell keys
- Granted feature keys or instances

It does NOT contain behavior.

---

## Intent

An Intent is a request to perform an action.

- Data only
- Stable
- Key-based

---

## Event

An Event is a fact that occurred.

- Immutable
- Small payload
- Input to reducers and UI

---

## Reducer

Reducers apply events to state.

- No randomness
- No registry lookups
- No validation

---

## Rules

Derived queries and calculations:

- AC
- Attack bonus
- Save DC
- Resistances
- Advantage/disadvantage
- Action economy

Rules are read-only.

---

## Features

Behavior providers.

May:

- Modify validation
- Modify resolution
- Add damage
- Apply effects
- React to events

Must emit events instead of mutating state.

---

## Effects

Lifecycle handlers.

May:

- Modify rules while present
- Tick
- Expire
- Emit events

---

# Unified Resolver Pipeline

Authoritative ordering:

1. Build context (read-only)
2. Validate base intent
3. Feature hooks: BeforeValidate
4. Final validation
5. Feature/Effect hooks: BeforeResolve
6. Resolve (dice rolls, saves)
7. Feature/Effect hooks: AfterResolve
8. Emit events
9. Reduce (outside resolver)

Pipeline ordering must exist only in `resolve/pipeline.go`.

---

# Content Model

## Specs Are Data Only

All content specs live in:

domain/specs/*


They do not execute logic.

### Examples

- `SpellSpec`
- `ItemSpec`
- `FeatureSpec`
- `EffectSpec`
- `SpeciesSpec`
- `ClassSpec`

---

## Behavior Location

- Feature behavior → `domain/feature`
- Effect lifecycle → `domain/effects`

Example:

- Sneak Attack → feature handler
- Rage → feature applies Rage effect
- Rage effect → lifecycle handler

---

# Progression

Level-up and character creation should emit events:

- `FeatureGranted`
- `SpellLearned`
- `ResourceMaxIncreased`

Reducers apply them.

---

# Controller Responsibilities

Controller owns:

- Turn order
- Initiative
- Multi-PC routing
- Calling resolver
- Applying reducers
- Triggering effect tick windows
- Building snapshots

Domain remains pure.

---

# Snapshot / View Layer

UI view structs live in:

adapters/ui/view


They derive from:

- state
- registry
- rules

Domain tests must not depend on view structs.

---

# Testing Strategy

## Domain Tests

- Assert events
- Assert final state
- Avoid full ActorView comparisons

## Reducer Tests

- Deterministic
- Preserve invariants

## Optional

- Golden log tests at adapter layer

---

# Stop Signs (Architecture Violations)

- `state` importing `resolve`
- Features mutating state directly
- Reducers rolling dice
- UI types in state
- Events carrying full objects
- Separate spell engine

---

# Minimum Vertical Slice

1. AttackIntent
2. CastSpellIntent (attack-roll + save spell)
3. One condition effect with duration
4. One passive feature modifier
5. One reactive feature rider
6. Item that applies effect or casts spell
7. Level-up via progression events

If something does not fit this model, fix the model.

---

# Glossary

- **Key** — stable content identifier
- **Instance ID** — runtime identity
- **Intent** — requested action
- **Event** — fact
- **Reducer** — state transition
- **Feature** — behavior
- **Effect** — lifecycle state

---

This document is authoritative. Any architectural change must update this file first.
