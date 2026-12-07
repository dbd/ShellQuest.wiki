# Universe Generation

The design and the work breakdown for the "Universe Generation" GitHub milestone. This
file is the source for the design; the issues carry the tasks. The earlier
[universe-generation-milestone.md](universe-generation-milestone.md) is the original
breakdown and is superseded by this file.

## Context

The universe is generated from a seed: terrain, then the settlements on it and the peoples
and realms they form, then a simulated history that ends at the year the party enters. The
inspiration is Dwarf Fortress. None of it exists in the code yet. When the milestone was
reviewed, `domain/world` was the map the player walks on and `domain/procedural/world`
generated dungeons; #81 renames both to `area`. `domain/faction` is actor hostility groups.

The milestone was reviewed on 2026-12-02 and redesigned from the terrain up. It is split
into four parts. Part 1 is designed and has issues that match. Parts 2 to 4 keep their old
issues, marked as predating the redesign, and are designed when the part before them lands.

## Principles

- **The world is a function of the seed and the party's mutations.** Only the party's
  mutations are saved, each with the year it happened. Loading re-runs generation and the
  timeline and injects each mutation at its year. Everything else (terrain, rivers, routes,
  lineages, wars) is rebuilt in memory during that run.
- **Rules are the history.** Conflicts, realms and the BBEG come out of rules applied over
  time. Nothing is authored as an event table, and the same rules run before and after the
  party arrives.
- **Same seed, same world, on every machine.** A save depends on it.
- **Tune by looking.** Values that shape the map live in the world spec, and a debug
  harness prints the result.

## Decisions already made

### Structure

- **Two scale levels.** The **world** is the overworld. An **area** is any space the player
  walks (dungeon, settlement interior, forest).
- **Both scales use `types.Pos`.** A separate world coordinate type would duplicate
  `Adjacent4`/`Adjacent8`, `Path` and the rest for little safety: almost no code holds
  both kinds of position, and where it does (entering an area from a world tile) the
  parameter names say which is which.
- **The rename comes first** (#81). `world.World` becomes `area.Area` and the names around
  it follow, so "world" only means the overworld. Spell areas of effect become AoE
  (`types.AoESpec`, `TargetAoE`), so "area" only means the map. The save format changes
  and `savedata.CurrentVersion` is bumped.
- **Runtime and generation are separate trees.** `domain/area` is the runtime map and
  `domain/world` is the runtime overworld: queries, `Apply`, and tracking what the party
  changes. Everything that generates lives under `domain/procedural`, which
  mirrors them:
  ```
  domain/
    area/                       runtime map
    world/                      runtime overworld: queries, Apply
    timeline/                   world time (see Time)
    procedural/
      gridgen/                  cellular automata, noise kinds, layering, jittered-grid points
      names/                    name generation per naming language
      area/                     area spec and coordinator; dispatches by area kind
        dungeon/  town/  forest/  …
      world/                    world spec and coordinator: terrain, settlements, then the timeline
        terrain/
        settlement/
  ```
  A coordinator (`procedural/area/area.go`, `procedural/world/world.go`) holds the spec
  and dispatches to its subpackages.
- **Most structs and every spec constant or key go in `types`.**
- **Generation algorithms are shared.** Noise and cellular automata are meant for more
  than one generator (vegetation in a forest, decorations in a dungeon, settlement
  layout).
- **Algorithm packages are named for what they produce, not how they work.** `gridgen`
  holds what works on coordinates or fills a `Grid`; name generation produces strings
  and lives in `names`. No catch-all `algos` package.
- **`types.Grid[T]` is what shared algorithms work on**: width, height, and a
  `map[Pos]T` of cells. Cellular automata runs on a `Grid[bool]`, noise fills a `Grid[int]`,
  and terrain stores its fields as grids. Each scale keeps its own tile type: the area
  keeps `types.Tile`, a world tile carries its fields and biome. Added by #81, when
  cellular automata moves to `procedural/gridgen`.
- **A world tile's biome is `types.Biome`** (`"biome.desert"`), separate from
  `types.TileType`, which stays area-only.
- **Import direction.** Only `timeline` and the layers above the domain (`game`,
  `client`, `save`, `cmd`) import `procedural`. `domain/area` and `domain/world` import
  neither `procedural` nor `timeline`. A `make boundaries` rule enforces it.
- **Package names may repeat across the two trees** (`area`, `world`). Only the top-level
  importers see both, and they alias the `procedural` one.
- **Packages are created when something lives in them.** No stubs.
- **The world spec is a Go struct**, `types.WorldGenerationSpec`, filled in by the harness.
- **Harnesses.** `cmd/printworld` becomes `cmd/printarea`; a new `cmd/printworld` prints
  the overworld.

### Numbers and seeds

- **Integers only in `domain/procedural`, `domain/world` and `domain/timeline`.** Fixed
  point for terrain, per-mille for rates.
  `math/big.Float` only where integer math can't do the job. Existing floats outside the
  universe are left alone.
- **The noise is written here, not taken from a library.** Several kinds, layered.
- **One hash primitive**, `hash(seed, layer, x, y)`, in `internal/rand`, used by the noise,
  for picking points, and by name generation.
- **Points come from a hashed jittered grid**: one candidate per coarse cell at a hashed
  offset, kept if it passes that layer's check.
- **World generation is seeded by `hash(seed, salt)`.** The salt counts up each time a
  world is rejected. The game seed is unchanged, and the save gains a field for the
  accepted world hash.

### Time

- **`domain/timeline` owns world time**, counted in years. It is not called `time`, which
  would shadow the standard library.
- **Advancing returns events and changes nothing**, like a resolver.
  `timeline.Advance(world, from, to)` returns world events.
- **`world.Apply` is the world's one mutation path** (README Invariant 1). It applies a
  world event and keeps track of it. World events are new event types (`events.War`,
  `events.SettlementCollapse`) that act on the world instead of on actors.
- **During play, world events go through `state.Reduce`**, so `game/apply.go` doesn't
  change. Their reducers are thin: trace the event and dispatch to the world.
  ```go
  func reduceWar(ctx ReduceCtx, s *State, ev events.War) []events.Event {
  	ctx.Sink.Emit(trace.EventWar(…))
  	return s.World.Apply(ev)
  }
  ```
- **One timeline before and after the party arrives.** `procedural/world` builds year 0,
  then calls `timeline.Advance` up to the year the party enters and applies the events
  with `world.Apply` on the world it holds. It needs no `State`. During play, `game` decides when time passes (travel, a long rest,
  loading a save) and calls the same `timeline`. `game` decides when; `timeline` decides
  what.
- **`timeline` may import `procedural`** (founding a settlement needs the site rules).
  Nothing under `procedural` except `procedural/world` imports `timeline`.
- **Time inside an area is unchanged.** Rounds, rests and effect durations stay in
  `state`. Something that passes both kinds of time, such as a long rest in a town, calls
  both.

### Terrain

- **The grid is the terrain.** Noise functions are pure; generation fills a stored grid
  from them and everything after reads the grid. It is rebuilt on load, never saved.
- **Three fields**: elevation, moisture, temperature. Temperature comes from north-south
  position, lowered by elevation, with noise for variation.
- **Thresholds are per-world percentiles**, taken from the raw grid, so every seed gets
  every band in roughly the same proportion.
- **Pre-processors run after the percentiles.** They are dumb: they set values on tiles
  (force the east edge to ocean) and know nothing about terrain.
- **The map is a slice of terrain.** No falloff at the edges and no wrapping.
- **Water.** A body touching the map edge is salt. Enclosed bodies and all rivers are
  fresh.
- **Biomes.** A tile has one primary biome, and a directional neighbour struct gives the
  biome on each side for blending when its area is generated. Coast is a land tile with a
  sea neighbour, not a biome.
- **Rivers are paths.** Sources pass spec cutoffs for elevation and moisture. Each
  pathfinds to the nearest water, and a rise in elevation blocks it. No path means a lake
  at the lowest tile reached. A river that meets another joins it. Rivers are one tile wide
  with a grade set by the size of the water they reach.

### Settlements, peoples and realms

There is no single "culture" value. Each attribute has one meaning, one source and one
level.

| Attribute | Level | Decided from |
|---|---|---|
| Site | Settlement | Fresh water in reach and enough food land |
| Population, carrying capacity, size | Settlement | Food land |
| Trade goods | Settlement | Surrounding terrain |
| Livelihood | Settlement | Trade goods; merchant from position on routes or as a port |
| Species | Settlement | Biome and livelihood, against the spec's species list |
| Alignment | Settlement | Livelihood and biome |
| Territory | Settlement | Cheapest travel outward, with a budget by site quality |
| People | Group of settlements | Travel cost between them under a spec value |
| Realm | Group within a people | A tighter travel cost; the largest is the capital |
| Name language, pantheon, magic perception | People | Hash, and the terrain its settlements sit on |

- **Subsistence places a settlement; trade goods don't.** Food land sets the starting
  population and the carrying capacity. Trade goods set livelihood and, in Part 2, growth.
- **Livelihood comes before species**, so a mining site leans toward a mining species.
- **Merchant is a livelihood decided by position**: a port at a river mouth, or a
  crossroads that routes between other settlements pass through. A town can be created
  where routes cross on empty viable land.
- **A people doesn't change. A realm does.** Realms start uneven at year 0 and change in
  Part 2 through conquest, subjugation and fragmentation. A realm never spans peoples at
  year 0.
- **Land nobody claims is wilderness.**
- **Year 0 is sparse by a spec value.** New settlements are founded during Part 2's
  timeline, and Part 2 finds the sites itself, since control at that moment decides what is
  available. An outpost is a settlement with size `settlement.size.outpost` and a `Parent`.
- **Government and warlords come out of Part 2's history.** Part 1 doesn't set them.
- **Rules define the required end state.** A world that fails one is regenerated with the
  next salt.

## Parts

| Part | Scope | Issues |
|---|---|---|
| 1. Terrain | The rename, noise, the terrain grid, water, rivers, and the year-0 settlements with their peoples and realms | #81, #83, #85, #84, #116, #87, #89, #117, #118, #86, #119, #120 |
| 2. People | Relationships, growth, conflict, collapse and founding, up to a world worth entering | #88, #90, #91, #92 |
| 3. Core actors | Rulers, artifacts and the BBEG. An artifact is treated like an actor for story purposes | #96, #102 |
| 4. Party interaction | World state, the mutation log and its replay, queries, time advancement, then hooks, rumors, recruitment and regional return | #97, #98, #93, #94, #95, #99, #100, #101, #103 |

#82 (types-only issue) is closed: each step adds the types it first uses.

### Part 1: Terrain

Each issue depends on the one above it. Each issue carries its own plan in its body.

| Order | Issue | Stage | Delivers |
|---|---|---|---|
| 1 | [#81](https://github.com/dbd/ShellQuest/issues/81) | Rename | `domain/area`, `procedural/area`, `types.Grid[T]`, cellular automata in `procedural/gridgen`, `cmd/printarea`, AoE names |
| 2 | #83 | Noise | `procedural/gridgen`: noise generators, layering, jittered-grid points; the hash in `internal/rand` |
| 3 | #85 | Terrain | `procedural/world` (spec and coordinator), `procedural/world/terrain`: the grid, three fields, percentiles, pre-processors, `cmd/printworld` |
| 4 | #84 | Terrain | Bodies of water (salt or fresh), biomes, neighbours, coast |
| 5 | #116 | Terrain | Rivers and lakes |
| 6 | #87 | Settlement | `procedural/world/settlement`: site rules and year-0 placement |
| 7 | #89 | Settlement | Population, carrying capacity, size, trade goods, resource livelihood |
| 8 | #117 | Settlement | Land routes, merchants, crossroads towns |
| 9 | #118 | Settlement | Species |
| 10 | #86 | Settlement | Territory, peoples, realms |
| 11 | #119 | Settlement | `procedural/names`; names, pantheon, magic perception, alignment |
| 12 | #120 | Rules | Rules, retry with the next salt, the accepted world hash |

Done when `cmd/printworld` prints terrain, water, routes, settlements, territories, peoples
and realms, and the same seed always prints the same map.

Defaults to revisit once maps can be previewed:

- A river never targets the map edge. Whether a river running off the map is fun, and
  whether rivers should force the player to cross or go around, is undecided.
- Terrain-aware tile processors, which run during generation and know what each tile is.
- Crossroads towns are added in one pass and routes aren't recomputed afterwards.
- Sea routes between ports.

### Part 2: People

Relationships (#88), growth rates (#90), timeline advancement (#91) and the "interesting"
check (#92). The issue bodies predate the redesign and are rewritten when this part is
planned.

What Part 1 hands over:

- Neighbours are settlements whose territories touch. This replaces the old rule of
  "within 5 tiles", which placement made impossible.
- Livelihoods and trade goods drive trade and alliance. Different peoples (gods, attitude
  to magic) drive clashes.
- Routes carry trade. A war that cuts one hurts everyone along it, which makes a crossroads
  town worth fighting over.
- Carrying capacity caps growth. A settlement near its cap founds a village on a site that
  can feed itself, or an outpost that it feeds along a route.
- Each settlement records whether it is coastal or on a crossroads. Coastal sites are meant
  to be harder to take.
- The site rules are callable for any tile.

To settle while planning:

- Growth produces rates per decade and the timeline applies them. Whether a settlement's
  rates are recomputed after a war changes its relations or resources is undecided.
- What `Parent` on an outpost points at: a realm, or its capital.
- How government and warlords emerge.
- The old validation rule promised every seed passes with no fallback. Part 1's rules and
  retry may be the mechanism.
- Settlements are held in a map. The simulation has to visit them in a fixed order, or the
  same seed gives different wars. `world.Apply` visits settlements in sorted ID
  order, as `state.Reduce`'s `observe` does actors. Because the reactions run inside
  `Apply`, they run the same during generation and play.

Planned direction for settlement behaviour, not yet decided:

- A settlement reacts to world events as an observer, the way a feature's `OnEvent`
  reacts to actor events: it returns follow-up events and mutates nothing. A cleared
  settlement marks itself empty; its neighbours change their standing with the party.
- Settlements get their own hook interface with a world context. `hooks.OnEvent` has an
  actor `Owner`.
- Whether a settlement is composed of features, like an actor, or runs one rules
  function depends on how much behaviour varies between settlements.
- Reactions must not ping-pong between settlements: a depth limit, or reactions respond
  only to party and world events, never to other reactions.
- An observer depends only on the event, the settlement's data and the seeded hash, so
  replaying the mutation log rebuilds the same world.

### Part 3: Core actors

BBEG emergence (#96) and artifact hooks (#102). The issue bodies predate the redesign.

To settle while planning:

- A realm is likely the "faction" the old design never defined. `domain/faction` is a
  different thing.
- No issue defines an artifact, or a ruler. The universe has no actors; `ActorID` belongs
  to combat state.
- Lineage is tracked during timeline advancement, which Part 2 builds. Part 2 has to leave
  room for it and for artifacts being unearthed by wars.
- #96 promises exactly one BBEG for every seed.
- #102's hook engine reacts to mutations, so it also waits on #94 and #95 in Part 4.
- Whether the BBEG is a world record (who, where, lineage) that becomes a `state.Actor`
  only when the party meets it, as an area joins `State` when it is entered. If so,
  `procedural` never imports `state`. Either way, `state` never imports `procedural`.

### Part 4: Party interaction

The design specs for mutation persistence (#97) and time advancement (#98) come first, then
world state (#93), mutations (#94) and queries (#95), then hook surfacing (#99),
information access (#100), recruitment (#101) and regional return (#103). The issue bodies
predate the redesign.

To settle while planning:

- The first principle answers most of #97: an append-only log, replayed on load.
- #98 uses `timeline` (see Time), called by `game`.
- The save field for the accepted world hash.
- `WorldState.Apply` in #94 becomes `world.Apply`: `state`'s reducers call it during play
  and `procedural/world` during generation (see Time).
- Crossing from area to world: settlements don't see actor events, and `ActorID`s belong
  to the area. When the party leaves an area, or its last hostile dies, `game` or
  `timeline` emits one world event (e.g. `SettlementCleared`). That event is the party
  mutation the save logs, not each `ActorDied`.
- News travelling along routes, so a distant realm hears of a cleared camp years later,
  is a candidate `timeline` behaviour for #100.
- A change to a rule or a tuning value rewrites history for existing saves. Whether a
  `CurrentVersion` bump is enough.
- Nothing yet connects the universe to `State`, the save file, the `cmd` harnesses, or
  entering a settlement as an area. #42 (multi-area) is still open in Milestone 5.
