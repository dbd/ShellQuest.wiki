# Shell Quest: Universe Generation Architecture

## Overview

The universe is **generated, not pre-authored**. World state emerges from rules applied to a seed. History is implicit in those rules, not stored as events. The party enters mid-story, and their actions create mutations to the baseline.

---

## Core Principles

1. **Generative baseline + mutation log**
   - Most of the world stays rule-based and recomputable
   - Only store deltas (what changed due to party action)
   - Queries merge baseline + mutations

2. **Rules are the history**
   - Conflict, artifacts, civil wars, NPCs emerge from rules, not event tables
   - Same ruleset governs past (generation) and present (gameplay)
   - BBEG is a consequence of history, not an injected villain

3. **Cache for performance, not truth**
   - Current state is cached (settlements, population, resources)
   - Cache is derived from rules + mutations
   - On-demand queries recompute cheaply (hash + arithmetic)

4. **Deterministic and seeded**
   - Same world seed = same history, terrain, factions
   - Same party choices = same outcome (save/load consistency)
   - No randomness in generation; only in party-facing rolls

---

## Generation Pipeline (Steps 1–8)

### Step 1: Load/Generate World (Noise Basis)

**What**: Stable, scalable, zoomable world map

- Perlin/Simplex noise for height map (mountains, valleys, plains, ocean)
- Moisture/rainfall layer
- Deterministic seeding (world_seed → all noise layers)

**Output**: 
- Tile properties (elevation, moisture, biome_type)
- Stable across zoom levels (high-level matches local detail)
- Immutable; never changes

**Key property**: Queries at any scale use the same seed, so terrain is consistent.

---

### Step 2: Derive Terrain Features

**What**: Biome overlays derived from noise

- Rivers: flood-fill from high→low, noise-influenced
- Forests: seed on rainfall + elevation ranges
- Swamps: low elevation + high moisture
- Grasslands: moderate elevation + moderate moisture
- Deserts: low moisture
- Tundra: high elevation + low temperature

**Output**: 
- Tile → biome mapping (cached for this game)
- Terrain features queryable by region or coordinate

**Key property**: Deterministic; same noise = same biomes.

---

### Step 3: Seed Polities (Culture Roots)

**What**: Assign culture identity to regions

- Hash each region → culture_root (merchant, theocratic, tribal, nomadic, etc.)
- Generative rules (not stored):
  - Pantheon: derive from terrain + culture_root (mountain god, sea god, war god, etc.)
  - Magic perception: how is magic viewed? (rare artifact, tradeable, sacred, regulated, feared, etc.)
  - Power structure: how is power wielded? (monarchy, democracy, theocracy, guild council, warlord, etc.)

**Output**: 
- Culture key per region
- Rules to derive pantheon, magic perception, power structure on-demand

**Key property**: Culture is immutable (part of the world's bones). Behavior flows from it.

---

### Step 4: Seed Settlements

**What**: Place initial settlement nodes

Placement rules (deterministic):
- Needs fresh water access (river or coast)
- Needs farmable terrain nearby (plains, forest edges, riverbanks)
- Needs defensible position (hills, mountain passes, or isolation)
- Minimum distance from other settlements (avoid clustering)

For each valid location:
- Generate name (hash of culture + position)
- Assign culture (inherit from region)
- Set year 0 population (small, based on terrain quality)
- Assign alignment (derived from culture + terrain)

**Output**: 
- Settlement[] with position, name, culture, initial population
- All settlements start small; growth is determined by rules in step 7

**Key property**: Settlements are placed once; they don't move (unless destroyed).

---

### Step 5: Compute Resource Access

**What**: What can each settlement trade/use?

For each settlement:
- Identify nearby terrain: forests (lumber), hills (ore), rivers (fish), plains (grain), etc.
- Compute resource portfolio (abundance based on proximity and biome)
  - Forest settlement: lumber, fur
  - River settlement: grain, fish
  - Mountain settlement: ore, stone
  - Coast settlement: fish, trade access
- Compute surpluses and deficits

**Output**: 
- Settlement.Resources cache (what's available locally)
- Settlement.Deficits cache (what must be traded for)

**Key property**: Resource scarcity and abundance are terrain-driven, not arbitrary.

---

### Step 6: Compute Settlement Relationships

**What**: Trade, rivalry, alliance, isolation

For each pair of settlements:
- Distance (straight line, but consider terrain barriers)
- Culture compatibility (do pantheons align? Power structures compatible?)
- Resource complementarity (does A have what B needs?)
- Threat distance (are they far enough to ignore each other?)

Derive relationship:
- **Allies**: Compatible culture, complementary resources, close enough to trade
- **Neutral**: Distant or low interaction potential
- **Rivals**: Competing for same resources, culture clash, or territorial pressure
- **Enemies**: Historical conflict (computed from earlier steps) or active war

**Output**: 
- SettlementRelation[] (pair-wise relationships and their basis)

**Key property**: Relationships are *derived*, not pre-set. They explain why conflicts happen.

---

### Step 7: Compute Settlement Trajectory

**What**: Growth curve from year 0 to present

For each settlement, compute growth factors:
- Resource surplus: positive (can support growth) or deficit (decline pressure)
- Trade access: good (stable growth) or poor (stagnation/decline)
- Threat level: low (growth) or high (declining)
- Culture stability: stable (consistent) or unstable (volatile)

Growth curve (deterministic, seeded):
- Baseline growth rate per decade
- Modifiers for each factor
- Possibility of catastrophic events (plague, war, drought) that cause collapse

**Output**: 
- Settlement.PopulationCurve (growth rate per decade)
- Settlement.GrowthFactors (for queries and mutations)

**Key property**: Population in year N is fully deterministic; no randomness.

---

### Step 8: Advance to Current Year (& Validate Interesting)

**What**: Apply timeline, compute conflicts, validate dramatic tension

For each decade from year 0 to current year:
- Apply population curves (settlements grow/shrink)
- Compute territorial pressure: are settlements butting against each other?
- Check culture clashes: do adjacent settlements have incompatible pantheons or power structures?
- Roll conflicts (seeded): does hostility flare into war?
  - Probability based on: pressure, culture incompatibility, resources, power disparity
- If war happens:
  - Resolve combat (stronger side wins, but alliances matter)
  - Settlements lose population
  - Settlements lose resources (siege, occupation)
  - Artifacts may be unearthed (war disturbs old sites)
  - Victors gain territory or subjugate losers
- Check for internal strife: do large settlements fragment?
  - Probability based on: population diversity, culture collision, resource stress
- Update settlement states (population, resources, alliances, alignment)

**Validation** (keep advancing if not met):
Compute tension metrics:
- `ActiveConflicts`: # of settlement pairs with >70% hostility
- `PowerDisparity`: ratio of strongest to weakest settlement
- `CultureClashes`: # of adjacent settlements with incompatible pantheons/power structures
- `UnsettledHistory`: # of settlements that suffered war/collapse in recent decades
- `ArtifactPresence`: # of artifacts unearthed and accessible

**Validation rule** (example):
```
ActiveConflicts > 0 
AND PowerDisparity > 3:1 
AND (CultureClashes > 2 OR UnsettledHistory > 1)
AND ArtifactPresence > 0
```

If validation fails: advance another decade and recompute. Repeat until threshold is met.

**Output**: 
- Current world state: settlement populations, relationships, conflicts, artifacts
- Story shape: rising power, threatened power, collision course, or power vacuum

**Key property**: World is interesting *by construction*. Party enters mid-story, not at equilibrium.

---

## World State Structure (Post-Generation)

```go
WorldState {
    Seed              int64
    CurrentYear       int
    
    // Cached current state (derived from baseline + mutations)
    Settlements       map[SettlementKey]*Settlement
    Factions          map[FactionKey]*Faction
    Artifacts         map[ArtifactKey]*Artifact
    
    // Mutations (what the party changed)
    SettlementDeltas  map[SettlementKey]*SettlementDelta
    FactionDeltas     map[FactionKey]*FactionDelta
    ArtifactLocations map[ArtifactKey]geom.Coord
    ArtifactOwners    map[ArtifactKey]ActorID
    
    // Query caches (rebuilt when mutations occur)
    ConflictMatrix    map[(SettlementKey, SettlementKey)]int // hostility 0–100
    PowerRanking      []SettlementKey // sorted by strength
}
```

---

## Party Influence: Mutations

**Party actions create deltas, not rewrites**

When party does something world-affecting:

```
Party defeats bandits terrorizing settlement A
→ Event: BanditsDespawned(settlementKey=A)
→ Settlement A mutation: security +20, growth rate +5% (more merchants come back)
→ Next query to A factors in improved security

Party sides with faction X against faction Y
→ Event: FactionAllianceForged(X, Y)
→ Faction deltas: X relation to Y +50, Y relation to X -50
→ Next query: these factions are now allied/hostile
→ This affects trade, conflict probability, recruitment offers

Party kills the BBEG
→ Event: ActorDied(BBEGKey)
→ World mutation: BBEG removed from map
→ Power vacuum in their territory (neighboring settlements vie for control)
→ Next conflicts computed with that vacuum

Party loots an artifact
→ Event: ItemAcquired(partyMemberID, ArtifactKey)
→ World mutation: artifact location = party's location, owner = party
→ If party trades it away: location updates, new owner recorded
→ Factions that wanted it now hunt the party or negotiate
```

**Storage**: Only store what changed. Everything else stays generative.

---

## Queries (Rules → State)

**History on-demand** (not stored):

```
"Why are these two cities at war?"
→ Compute: City A has culture_root X, city B has culture_root Y
→ Derive pantheons: incompatible (A worships sea god, B worships war god)
→ Check terrain: both need the same resource (tin mines in the valley)
→ Result: conflict is over-determined; war is inevitable

"What god do people here worship?"
→ Query region's culture_root + terrain
→ Derive pantheon rule (mountains → mountain god, coast → sea god, etc.)
→ Return god name + domains

"Is a mage allowed in this settlement?"
→ Query settlement's culture + power structure
→ Derive magic perception rule
→ If theocracy: only priests can cast → No, unless you hide
→ If merchant republic: magic is regulated → Yes, with a license
→ If tribal: magic is feared → Very risky

"Can I buy a sword here?"
→ Query settlement's resources
→ Check if metalworking is accessible (mountain nearby, ore available)
→ If yes: blacksmith exists, price based on supply
→ If no: must order from distant settlement (takes time)
```

**Current state** (cached, updated on mutations):

```
"What's the current population of settlement A?"
→ Return cached value (computed in step 8, updated by mutations)

"How much grain does settlement A produce?"
→ Cache: base production (from resources)
→ Delta: if population declined 30%, production declined 30%
→ Return: base - (base * 0.30)

"Is settlement A at war right now?"
→ Check conflict matrix (cached, rebuilt when mutations occur)
→ Return: hostility level with each neighbor
```

---

## BBEG as Artifact

**The villain is a consequence, not an injection**

Example:

```
Year 50: Warlord Marthak unites three settlements under one banner
         - Not evil; just ambitious
         - Excellent strategist, charismatic
         
Year 80: Marthak's successor (their child) is more ruthless
         - Consolidates power; crushes rivals
         - Steals a grimoire from a fallen mage's tower
         
Year 150: Marthak's great-great-grandchild rules the kingdom
          - They've inherited both a throne and dark magic
          - Used both to subjugate neighbor settlements
          - Now they're genuinely monstrous
          
Year 200 (present): The current BBEG holds power through force and sorcery
                    - They're the *natural outcome* of the world's history
                    - People know why the dark kingdom exists
                    - Multiple factions have reasons to oppose or support them
```

**Why this works**:
- BBEG has a backstory the world remembers
- Defeating them causes a real power vacuum
- No false cosmic evil; just the result of ambition + opportunity
- Party can ignore, ally, or oppose based on their own goals

---

## Long-Term Campaign Structure

**No single predetermined ending**

Instead:
- Multiple factions with incompatible goals (natural, rules-driven)
- Artifacts that various parties want (created by historical events)
- Power vacuums and rising threats (emergent from conflicts)
- Party's choices ripple outward:
  - Alliance with faction X makes faction Y hostile
  - Looting an artifact makes multiple factions hunt them
  - Killing a settlement's leader creates a succession crisis
  - Waiting lets conflicts escalate or resolve naturally

**Story emerges from**: rules + terrain + culture + party choices, not from a predetermined plot.

---

## Design Decisions Deferred (for later)

1. **Scaling interest**: How to surface interesting hooks without overwhelming the party with noise or disconnected quests
2. **Faction recruitment**: How do factions actively recruit/oppose the party based on mutual interest?
3. **Artifact hooks**: How do artifacts become natural story drivers?
4. **Time advancement**: Does time pass when party rests? Travels? Player-controlled?
5. **Information access**: How does the party learn what's happening? Rumors, scouts, omens, divination?
6. **Regional return**: How to make returning to a changed region feel different (without recomputing everything)?
7. **Mutation persistence**: How to efficiently store and replay mutations for save/load?

These are content + UX concerns, not architecture. The bones (generative baseline + mutation log) should support them all.

---

## Summary

**Startup flow**:
1. Generate noise-based world
2. Derive terrain features
3. Seed polities (culture roots, rules)
4. Seed settlements (placement rules)
5. Compute resources (terrain-driven)
6. Compute relationships (culture + resource + distance)
7. Compute growth curves (decade-based simulation)
8. Advance to current year (with conflict, validation, artifact emergence)

**Result**: Cached current state + generative rules + mutation log

**Queries**: Merge baseline + mutations to answer "what's true now?"

**Party influence**: Actions create deltas; world evolves based on party choices, not pre-determined events

**BBEG**: A consequence of history; emerges from rules, not injected by designer
