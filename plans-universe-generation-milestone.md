# Plan: Universe Generation Milestone

## Context

`docs/universe.md` describes a complete procedural universe generation system — 8-step pipeline, WorldState, mutations, queries, BBEG emergence, and 7 deferred design decisions. None of this exists in the codebase yet. The current `domain/world` is a dungeon combat map (tile grid, walls, actor positions); `domain/faction` is a static hostility registry; `domain/procedural/world` is cellular-automata dungeon generation. This milestone builds the full universe system from scratch on top of the existing engine.

## Architecture Decisions (resolved during planning)

- **Two scale levels**: `World` (universe overworld, settlements, terrain, cultures) + `Area` (any player-walkable space — dungeon, settlement interior, wilderness patch). World contains Areas.
- **`WorldCoord` is a distinct type** from `types.Pos` to prevent mixing universe coords with dungeon coords at compile time.
- **On-demand noise**: Terrain is a function `(x, y, seed) → float` — no pre-generated grid. Queries hit the noise sampler directly. World size: ≥ 200×200 world tiles (each tile = one settlement-scale region; within each region the player walks an Area grid).
- **External noise library**: Add `go-perlin` or equivalent to `go.mod`.
- **First issue = rename/restructure**: `domain/world` → `domain/area`; dungeon generation moves to `domain/area/dungeon`; settlement generation will live in `domain/area/settlement`. Universe code goes in `domain/universe`.
- **Deferred decisions**: Complex ones (mutation persistence, time advancement, information access, scaling interest) get design/spec issues first; simpler ones (faction recruitment, artifact hooks, regional return) go straight to implementation.
- **Minimum 1 issue per pipeline step**; complex steps (Step 8) break into sub-issues.

---

## Milestone: "Universe Generation"

### Group 0 — Foundation (prerequisites, ordered)

**Issue 1: Rename and restructure world/area packages**
- Rename `domain/world` → `domain/area`; update all imports
- Move `domain/procedural/world` → `domain/area/dungeon` (cellular automata generator lives here)
- Create stub `domain/area/settlement` package for future settlement generation
- Create `domain/universe` package root
- Add `WorldCoord` (x, y int) to `domain/types`
- Done when: all existing tests still pass; no references to old paths; `WorldCoord` is in types

**Issue 2: Universe types foundation**
- Define universe-level structs in `domain/universe/types` (or extend `domain/types`):
  - `BiomeTile { Elevation, Moisture float64; Biome BiomeType }`
  - `CultureRoot` enum (merchant, theocratic, tribal, nomadic, …)
  - `Settlement { Key, Coord WorldCoord, Name, Culture, Pop int, Resources, Deficits … }`
  - `SettlementRelation { A, B SettlementKey; Kind RelationKind; Basis … }`
  - `WorldState { Seed int64; Year int; Settlements map; Factions map; Artifacts map; … }` (skeleton from doc)
- Done when: types compile; no implementation logic yet

**Issue 3: Noise infrastructure**
- Add external Perlin/Simplex noise library to `go.mod`
- Implement `domain/universe/terrain.Sampler{ Seed int64 }` with methods:
  - `Elevation(x, y int) float64`
  - `Moisture(x, y int) float64`
- Done when: same seed + coord always returns same value; unit test asserts determinism

---

### Group 1 — Pipeline Steps 1–8 (ordered; each blocks the next)

**Issue 4: Step 1 — World noise basis**
- `Sampler.Sample(coord WorldCoord) TerrainSample { Elevation, Moisture float64 }`
- World bounds type (`WorldBounds { Width, Height int }`)
- Done when: test generates a 200×200 world; same-seed outputs are identical; visual print shows non-trivial variation

**Issue 5: Step 2 — Biome derivation**
- `BiomeRules.Classify(TerrainSample) BiomeType` (mountain, forest, swamp, grassland, desert, ocean, tundra)
- River flood-fill from high→low using noise-influenced path
- `WorldQuery.BiomeAt(coord WorldCoord) BiomeType` (on-demand, calls noise sampler + classify)
- Done when: test asserts biome distribution is non-trivial; river paths flow downhill

**Issue 6: Step 3 — Culture seeding (polities)**
- `CultureRules.RootFor(coord WorldCoord, seed int64) CultureRoot` (hash-based, deterministic)
- Derived rules (not stored): `PantheonFor(coord, culture)`, `MagicPerceptionFor(coord, culture)`, `PowerStructureFor(coord, culture)`
- Done when: same seed → same culture distribution; derivation functions return consistent values for same inputs

**Issue 7: Step 4 — Settlement placement**
- Placement predicate: needs fresh water access (river or coast), farmable terrain, defensible position, minimum distance from neighbors
- `SettlementPlacer.Place(world WorldQuery, seed int64) []Settlement`
- Name generation: hash of culture + position → pronounceable name
- Year-0 population: small, based on terrain quality score
- Done when: test asserts settlement count 5–25; no two settlements within min distance; all placed on valid terrain; same seed → same placements

**Issue 8: Step 5 — Resource computation**
- `ResourceComputer.Compute(s Settlement, world WorldQuery) (resources, deficits ResourceSet)`
- Terrain-driven: forest → lumber/fur; river → grain/fish; mountain → ore/stone; coast → fish/trade
- Abundance based on proximity and biome density
- Done when: mountain settlement has ore; river settlement has grain; no resource available where terrain doesn't support it

**Issue 9: Step 6 — Settlement relationships**
- `RelationComputer.Compute(a, b Settlement, world WorldQuery) SettlementRelation`
- Factors: terrain-adjusted distance, culture compatibility, resource complementarity, threat distance
- Output: Allies / Neutral / Rivals / Enemies + basis fields
- Done when: compatible-culture + complementary-resource → Allies; same-resource competitors → Rivals; distant settlements → Neutral

**Issue 10: Step 7 — Growth curves**
- `GrowthCurve.Compute(s Settlement, relations []SettlementRelation) PopulationCurve`
- Factors: resource surplus, trade access, threat level, culture stability
- Decade-by-decade growth rate; deterministic catastrophic collapse events (plague, war, drought)
- `PopulationAt(s Settlement, year int) int`
- Done when: monotonic growth in favorable conditions; collapse events are deterministic; same seed → same curve

**Issue 11: Step 8a — Timeline advancement**
- `Timeline.Advance(state WorldState, fromYear, toYear int) WorldState`
- Each decade: apply population curves, compute territorial pressure, check culture clashes, resolve conflicts (seeded combat)
- War outcomes: population loss, resource loss, artifact unearthing, territory transfer
- Internal strife: fragmentation probability for large settlements
- Done when: populations grow/shrink across decades; wars are deterministic; alliances affect war outcomes

**Issue 12: Step 8b — Validation and world "interesting" check**
- `Validator.Check(state WorldState) ValidationResult` — computes `ActiveConflicts`, `PowerDisparity`, `CultureClashes`, `UnsettledHistory`, `ArtifactPresence`
- `Generator.AdvanceUntilInteresting(state WorldState) WorldState` — loop: advance decade → check → stop when threshold met
- Done when: generated world always satisfies validation rule from doc; error if no valid world found within N centuries

---

### Group 2 — WorldState + Mutations + Queries

**Issue 13: WorldState structure and caching**
- Full `WorldState` struct (Settlements, Factions, Artifacts, deltas, ConflictMatrix, PowerRanking)
- Cache rebuild logic (ConflictMatrix and PowerRanking recomputed after mutations)
- Done when: WorldState can be constructed from pipeline output; cache methods are tested

**Issue 14: Mutation system (party deltas)**
- `SettlementDelta`, `FactionDelta`, `ArtifactOwner` mutation types
- `WorldState.Apply(mutation Mutation) WorldState` — stores delta, invalidates affected cache entries
- Done when: bandit-defeat, faction-alliance, BBEG-kill, and artifact-loot mutations each produce correct delta; subsequent queries reflect delta

**Issue 15: Query system**
- `WorldQuery` interface: history-on-demand queries (why are two cities at war? what god here? is a mage allowed? can I buy a sword?)
- Queries merge baseline + mutations
- Done when: all 4 example queries from doc work correctly; mutations affect query results

---

### Group 3 — BBEG Emergence

**Issue 16: BBEG emergence**
- Detect during timeline advancement when a faction lineage crosses the "monstrous" threshold (accumulated power + dark magic acquisition + subjugation events)
- Tag the resulting actor as BBEG with a traceable historical lineage
- Done when: generated world with valid seed produces a BBEG with ≥3 generations of history; BBEG's faction has clear territorial dominance

---

### Group 4 — Deferred Decisions

**Design-first issues (written spec, no implementation):**

**Issue 17: DESIGN — Mutation persistence (save/load)**
- How to efficiently store and replay mutation log across sessions
- Output: written spec added to `docs/`

**Issue 18: DESIGN — Time advancement**
- When does world time pass? On rest, travel, player-controlled?
- How do party-triggered time jumps interact with the conflict loop?
- Output: written spec added to `docs/`

**Issue 19: DESIGN — Information access**
- How does party learn what's happening? Rumors, scouts, omens, divination
- Output: written spec + rumor system API design

**Issue 20: DESIGN — Scaling interest / hook surfacing**
- How to surface relevant hooks without overwhelming party
- Output: written spec for a "hook ranking" system

**Implementation issues (straight to code):**

**Issue 21: Faction recruitment**
- Factions actively recruit or oppose party based on mutual interest
- `FactionRecruitment.Evaluate(faction Faction, party Party, world WorldState) RecruitmentOffer`

**Issue 22: Artifact hooks**
- Artifacts become natural story drivers: factions track artifact locations, generate pursuit/negotiation events
- `ArtifactHookEngine.Tick(world WorldState) []WorldEvent`

**Issue 23: Regional return**
- Returning to a changed region feels different without recomputing everything
- `RegionDiff.Since(coord WorldCoord, lastVisitYear int, state WorldState) []ChangeDescription`

---

## Issue Ordering (dependency graph)

```
1 (rename) → 2 (types) → 3 (noise infra)
                               ↓
                     4 (Step 1) → 5 (Step 2) → 6 (Step 3) → 7 (Step 4)
                                                                   ↓
                                                              8 (Step 5)
                                                                   ↓
                                                              9 (Step 6)
                                                                   ↓
                                                             10 (Step 7)
                                                                   ↓
                                                        11 (Step 8a) → 12 (Step 8b)
                                                                            ↓
                                                   13 (WorldState) → 14 (Mutations) → 15 (Queries)
                                                                                            ↓
                                                                                    16 (BBEG)
                                                                                            ↓
                                                                       17–23 (Deferred, can parallelize)
```

## Key files affected

- `internal/domain/types/` — add `WorldCoord`, universe-level keys
- `internal/domain/world/` → rename to `internal/domain/area/`
- `internal/domain/procedural/world/` → move to `internal/domain/area/dungeon/`
- `internal/domain/faction/` — will be superseded/extended by universe faction system
- New: `internal/domain/universe/` — all pipeline + WorldState + query code
- `go.mod` — add noise library

## Verification

Each issue has deterministic tests: given seed X, assert specific properties. Milestone capstone (Issue 12) produces a world that always satisfies the validation rule from the doc. Issue 15 (queries) is the end-to-end smoke test: generate world → apply mutations → run all 7 example queries → assert correct results.
