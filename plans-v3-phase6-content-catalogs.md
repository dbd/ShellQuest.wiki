# v3 Phase 6: Disk-loaded SRD content catalogs

## Context

ShellQuest currently compiles its equipment templates and class, species, background,
and spell definitions into Go. `spsq` and `espsq` also construct registries separately
from the one read by the resolver, controller, snapshot, and client. Load definitions
from disk at startup, porting the existing implemented content and allowing data-only
corrections without rebuilding. Adding spells, backgrounds, classes, species, items,
or new mechanics is outside this phase.

- Keep separate item, species, background, spell, and class catalogs, with one active
  registry set per process. Reject unknown JSON fields and require the selected disk directory.
- Migrate class level grants and spellcasting progression, not engine rules. Resource
  capacities, pool state and recovery, XP thresholds, spell-slot tables, features,
  hooks, and resolver behavior stay in Go. The reaction-feature refactor in Step 0
  changes how existing reaction spells are selected, not their mechanics. This
  supersedes the original Phase 6 rebuild-free resource-table and broad balance-value
  criteria in `v3-foundations.md`.
- All shipped definitions must comply with D&D SRD 5.2.1. The loader checks typing
  and that keys and references exist; it does not judge values, gameplay behavior,
  or SRD fidelity. Review
  migrated definitions against the SRD. Data-only corrections are allowed: record
  each intentional difference from the Go definitions for parity review. Track existing
  mechanics discrepancies separately. Do not add class ownership, multiclass
  restrictions, stacking rules, or a general feature-dependency framework.
- Phase 5b is not a dependency. Counterspell can use the disk catalog once its Go
  mechanics land. The foundations proof-slice prerequisite is waived for this content
  migration; Counterspell remains outstanding work. Do not add runtime reload, overlays,
  or a general save-migration system.
- Saves require their referenced content to remain available; they do not pin catalog
  hashes or values. Additions, description/typo fixes, supported value corrections, and
  deletion of unused entries do not invalidate saves. Keep save version 1 and existing
  restore semantics. Existing items retain saved templates; spells use current specs;
  class/species/background grants add missing features without removing saved ones.

## Step 0: reaction features, options, and intents: one generic spell-reaction feature ✅ Done

Implemented and verified with `make test`, `make boundaries`, `make fmt`, `make lint`,
`make build`, and `make builde`. Reaction choices use `ReactionSpecs(ctx)`; selection
carries `SpellKey` through the client/UI, AI, intent, and resolver. Save version remains 1.

Replace the per-spell `SpellReaction` instances with one feature per actor, analogous
to Opportunity Attack. It stores only its instance ID, with no spell key. Actor
construction grants it idempotently without iterating the spell catalog.

Discover reaction-spell choices from the actor's prepared spell specs. A candidate
must have `CostReaction` and a trigger matching the current event. Use shared,
side-effect-free eligibility logic for option discovery and resolver validation:
check preparation by the chosen class, trigger, reaction budget, and available slots.
`ReactionSpecs(ctx)` discovers prepared reaction-spell candidates. The shared eligibility
layer checks preparation, trigger, action economy, and spell slots before invoking
`CanReact`; the hook has no additional conditions and must not repeat those checks.
The resolver also validates the selected class and exact slot before spending.
Merely finding a spell with `CostReaction` is insufficient. Keep unavailable matching options with their
existing explanatory reasons, and leave unrelated triggers out of the menu.

Adapt the reaction hook/spec contract to support multiple contextual choices from
one feature; Opportunity Attack still supplies a single choice. Spell choices share
the feature ID but carry distinct spell keys. Extend `IntentReact`, `ReactionCtx`,
client/UI selection, and AI selection to carry the selected spell key along with class
and slot. Never identify a spell choice by feature ID alone. Preserve deterministic
option order. Revalidate the selected spell, class, trigger, and exact slot before
spending the reaction; `React` schedules the existing cast intent with that selection.
Keep the existing operation ordering and spell-slot spending behavior.

Preserve version-1 saves through a narrow compatibility normalization in actor restore:
ignore the old spell parameter on saved `SpellReaction` features, retain the first
saved instance and its ID, and skip later instances of that same feature type before
construction. If none exists, grant one normally. Future saves write one instance with
no spell parameter. This does not alter known/prepared spell lists or discard their
required references. Do not retain dangling per-spell features or add Counterspell.

Tests pass: Shield and Opportunity Attack retain their existing behavior; one actor
has exactly one spell-reaction feature regardless of catalog size. Synthetic supported
reaction-spell fixtures exercise multiple choices sharing one feature ID, distinct
triggers, class/slot selection, and rejection of stale or invalid choices before
spending. A legacy save with several per-spell instances loads and resaves as one
generic feature, preserving the retained ID.

## Step 1: `internal/domain/registry/`, `content/`: decode and validate five catalogs ✅ Done

Implemented and verified with `make boundaries`, `make test`, `make lint`, `make fmt`,
`make build`, and `make builde`. The commands still start from the compiled definitions.

Ship catalogs in the repo-root `content/` directory. Split items by key prefix into
array files such as `items/armor.json` and `items/weapon.json`. Similarly group species
in array files such as `species/elf.json` and `species/human.json`, keeping related
lineages together. Keep `backgrounds.json` as one array. Store each class as a single
object in its own file, such as `classes/wizard.json`. Require the `items/`, `species/`,
and `classes/` directories and read their direct `.json` children in name order.
Entry identity is its `Key`, not the filename. Reject duplicate keys across files and
name both sources. The item catalog includes weapons, armor, and plain item templates.

Decode straight into the specs and `types.ItemTemplate`: no DTOs, no entry structs,
and no JSON struct tags. JSON keys are the Go field names, so a field added to a spec
is its own content key. Write every field explicitly in shipped content, including
zero values and `null` pointers. Decode with `encoding/json.Decoder` and
`DisallowUnknownFields`.

Types that are not plain JSON values serialize themselves, beside their definitions:
int enums and `dice.Die` have `ToString`/`XFromString` switches with `MarshalText`
/`UnmarshalText` over them; `types.Tags` and `targeting.Filter` marshal as string
arrays. Dice are arrays of die names (`["d8", "d8"]`). Spell targeting, area, and move
distances are in tiles, as the specs hold them. `types.Scaling` uses maps keyed by
level so content can name the level. Entry keys and key references must be declared
in `types`; the `XKeyFromString` switches check this, called by the loader, not by
unmarshalling, so synthetic fixtures and saves are not forced through them. A declared
key alone does not prove a mechanic is implemented.

These marshal methods change the save format for item templates and effects, which
now write the same names as content. Version-1 saves written before this step that
hold items do not load.

Keep the existing cantrip/leveled split and store one spell object per JSON file:
`content/spells/cantrip/fire_bolt.json`, `content/spells/level-1/shield.json`, and
`content/spells/level-2/` through `level-9/` as content is implemented. Require the
`spells/` root; absent level directories are allowed. Discover `.json` files one
level below that root in deterministic path order. Use the spell's `key`, not its
filename, as its identity. Reject a spell outside a recognized level directory,
a declared level that does not match its directory, or a duplicate key anywhere
in the spell tree; name both files for duplicate keys. The repo-root `spells.json`
is reference data, not runtime input. Migrate only supported spells; do not split,
modify, or load the reference file wholesale.

Add `registry.LoadDir(dir string, features Features) (*Registry, error)`. The loader
lives in the registry package because it builds a registry set; the goal of this phase
is to move the definitions out of `domain/`, not the code that reads them. `Features`
is a one-method interface, `Has(key types.FeatureKey) bool`, because the feature
package imports the registry. Add that non-instantiating lookup to the feature registry.
Read and decode every required file into a local registry set; only return a set after
all entries and cross-references pass. Never install anything from the loader. Validate
without calling constructors that allocate instance IDs.

- Reject invalid JSON, trailing JSON values, unknown fields, duplicate entry keys, and
  unknown enum, die, tag, key, and reference values. Name the file, entry key, and
  field in errors where applicable. Duplicate JSON object members are left to the
  Go 1.27 JSON decoder.
- Never stop at the first error. Read every file and return all errors together. A
  file that cannot be decoded contributes one error.
- The loader checks typing and existence only: keys are declared, feature grants are
  registered, eligible spells are in the loaded spell catalog at the listed level,
  and a spell's level matches its directory. Do not check value ranges, gameplay
  combinations, or what is playable.
- The one structural check is item kind, because a mismatch is an error in the JSON:
  `Weapon` is set only for the weapon category and `Armor` only for the armor category.
- Trim Wizard's eligible-spell lists once when authoring the shipped JSON, preserving
  order and levels. The loader must reject dangling spell references, never silently
  trim them. Omit unimplemented entries instead of making them castable placeholders.
  Leave supported class grants and spell progression intact except for documented
  data-only SRD corrections.
- The loader does not know what is playable. Requiring Unarmed Strike and the demo's
  entries (Wizard and its known/prepared spell keys, plus any other catalog entries
  the startup actors consume) belongs to startup wiring in Step 3. The demo Goblin's
  existing unregistered species label is not a content reference to resolve in this
  migration; don't invent a Goblin species entry or add traits to the demo.

Tests pass: add loader tests for the shipped set and malformed or incomplete fixture
sets while the current startup path remains unchanged.

Implementation includes the minimal Step 2 prerequisites needed to return the loaded
set: `registry.NewEmpty()`, an item subregistry, and a `RegisterTemplate` that builds
weapons, armor, and plain items. The active accessor remains in Step 2. See [Content catalogs](../content-catalogs.md) for the disk format and the
differences from the compiled definitions.

## Step 2: `internal/domain/registry/`, `internal/testutil/`: one installed registry set ✅ Done

Implemented and verified with `make boundaries`, `make test`, `make lint`, `make fmt`,
`make build`, and `make builde`.

Build on the empty registry constructor and typed item-template registration introduced
as Step 1 prerequisites. Preserve the current precedence of a saved instance template
over its catalog default and fresh template copies for each constructed item.

Remove `registry.init()`, so `registry.GlobalRegistry` is nil until `main` assigns it.
Both commands assign `registry.New()` until Step 3 switches them to disk. The variable
keeps its name and stays a plain variable: with no freezing or install-once rule, an
`Install`/`Active()` function pair would only wrap an assignment and a read, and every
reader would change for nothing.

The set is not frozen. Registering into the global set stays allowed, and lookups
may return values that alias it. Nothing in the game mutates definitions after startup,
and a rule that refused registration would exist only to be worked around by tests.

Tests get their set from a fixture package under `internal/testutil` whose `init()`
installs it. A test package opts in with one import; there is no `TestMain`. The
package imports only `registry`, the spec packages, `items` and `types`, so every
package that needs an active set can import it without a cycle.

| Needs | Packages |
|---|---|
| The fixture set, plus synthetic specs registered on top | `domain/resolve`, `domain/controller`, `domain/feature`, `domain/rules`, `domain/state` |
| The fixture set only | `game`, `adapters/save`, `testutil/dummies` |
| No active set | `domain/registry`, which tests local sets; `domain/feature/class`, `domain/feature/effects`, `domain/feature/species` and `client`, whose tests never read it |

In this step the fixture set is `registry.New()` plus the weapon and armor templates;
Step 3 replaces that with static values. Synthetic specs do not go through the disk
loader's declared-key checks.

Tests pass: existing behavior is unchanged with the set installed by the fixture
package instead of `registry.init()`.

## Step 3: `cmd/spsq/main.go`, `cmd/espsq/main.go`, `internal/domain/`: switch both binaries to disk and delete the Go definitions ✅ Done

Implemented and verified with `make boundaries`, `make test`, `make lint`, `make fmt`,
`make build`, and `make builde`. `spsq` was also started from another working directory
with an absolute `--content-dir`, with a missing directory, and with Wizard and Shield
removed. `espsq` was built but not started.

Give both commands `--content-dir`, default `./content` relative to the working
directory. Each `main.go` builds the Go feature registry, calls `registry.LoadDir`,
prints every error and exits if it fails, installs the set, and passes its item
registry and the same feature registry to `state.NewFactory`. Do this before world
generation, save reconstruction, or UI startup. The wiring is written out in both
commands; do not add a shared startup package. Missing or invalid disk data is fatal;
there is no embedded or compiled fallback. Reuse the installed set for game, snapshot,
resolver and client reads instead of constructing duplicate defaults.

There is no separate check for what a new game needs. If the demo's Wizard, its spells
or Unarmed Strike are missing, actor construction fails. `NewActor` reports an actor's
class and its known and prepared spells when they are not in the registry set, naming
each key. A missing species or background is still skipped silently, because the demo
Goblin's species label is not a catalog entry.

In `state.Factory.NewActor`, replace `weapon.TemplateUnarmedStrike()` with construction
by `types.ItemKeyWeaponUnarmedStrike` through `registry.GlobalRegistry.Items`, the same
way `NewActor` reads classes, species and backgrounds. It does not use the factory's
item registry, which many tests leave unset. `state.NewFactory` defaults that registry
to the global set's items when given nil. Items built from a template keep the
template's `BaseName` when no saved name is supplied; before, they came out unnamed.
Propagate
construction errors and preserve the rule that an empty weapon slot on restore stays
empty if the actor already has Unarmed Strike. Continue to derive equipped-item
features through the existing equip path. Preserve the single `NewActor` path, its
idempotent grants, spent pools, and saved custom item templates.

Delete the definitions from `domain/`: the spell files under `specs/spell/cantrip` and
`specs/spell/levelOne`, the class, species and background constructors, the 48 weapon
and armor templates with `RegisterWeapons` and `RegisterArmors`, every `RegisterAll`
on the catalog registries, and `registry.New()`. The spec types, the registries, the
loader, and the Go feature and mechanics registries stay.

Move only the definitions tests use into the `testutil` fixture package as static
values and install those from its `init()`: the three classes, Human, the five spells,
and Unarmed Strike, Dagger, Longsword, Leather and Plate. Its Wizard lists only those
five spells. Delete `TestLoadDir_MatchesCompiled` and
`TestLoadDir_ItemsMatchCompiled`: they have no Go definitions left to compare with.
Keep one loader test that the shipped `content/` directory loads without error.

The fixtures and the shipped JSON are then independent. Only the loader's tests read
`content/`, so a wrong value in a shipped file does not fail a domain test. Whether
domain tests should run against the shipped JSON is an open question for a later phase.

Tests pass: both commands start from `content/`, and missing content fails even when
`--load` is supplied. No package under `internal/domain/` defines an item, species,
background, class or spell.

## Step 4: `internal/adapters/save/save.go`: validate references before reconstruction ✅ Done

Implemented and verified with `make boundaries`, `make test`, `make lint`, `make fmt`,
`make build`, and `make builde`. `save.Reconstruct` calls `checkActors` first, which
decodes every saved actor and runs `checkReferences` on it; the decoded params are then
reused to build the actors. As built:

- Effects are checked for the feature their type spawns and, when set, the spell key a
  concentration effect names.
- `items.Registry` gained `Has` and `Category` so the preflight can check item keys and
  compare categories without building an item.
- The fixture item templates now set `Category`; the Go definitions they were moved
  from never did, and the saved-template check rejected them.
- New tests cover several missing references reported together with the ID counters
  untouched, and a saved template of another kind. The compatibility cases below
  (additions, corrections, deleting unused entries, a newly added grant) have no test
  of their own; the existing round-trip tests cover restore semantics. Loading a save
  through `spsq` or `espsq` was not exercised.

Keep `savedata.CurrentVersion` at 1; this is unreleased work and no format change in
this phase bumps it. Do not add catalog fingerprints, key manifests, or archived
definitions to `SaveFile`. Saves written since Step 1 remain loadable when their
required references resolve; saves written before it that hold items do not load,
because item templates and effects now write names instead of numbers. Leave
`SaveState` and its action-boundary timing unchanged.

Add a non-instantiating preflight at the start of `save.Reconstruct`, using the same
catalog and mechanics registries as its factory. Decode and validate saved references
before restoring ID counters, generating the world, or constructing any actor. Check
actor classes, known/prepared spells, inventory item keys, species/background references,
saved feature keys, and effect references. Inventory keys still require catalog factories
even when a saved custom template exists. Export the loader's item-kind check from the
registry package and run it on every saved template; also reject a saved template whose
category differs from the catalog entry under the same key. Validate saved custom
templates without replacing them with current defaults.
Ignore empty/unknown species/background sentinels and the existing demo Goblin species
label; these are not catalog dependencies. Do not silently tolerate other missing
species or backgrounds. Legacy per-spell reaction params are handled by Step 0 and
are not spell dependencies; known/prepared spell references always are.

Report all unresolved references with catalog/mechanics category, key, and actor context
in deterministic order. Explain that the selected directory must supply those entries
and that another directory can be selected with `--content-dir`. Do not reject a save
merely because an entry changed or an unused entry was removed. Current catalogs must
still validate internally: deleting a spell requires fixing class eligibility lists
that reference it, independently of whether a save uses that spell.

Preserve existing restore semantics: current spell specs take effect immediately;
saved item templates take precedence; grants at or below the actor's current level
add missing features, which persist on the next save. Removing a grant does not remove
a saved feature. Do not reconcile saved actors retroactively with every catalog edit.

Tests pass: saves written since Step 1 load; additions, description/value corrections,
reformatting, and deletion of unused entries remain compatible. Missing required references and
incompatible item kinds fail before any reconstruction side effects. Multiple missing
references are reported together. Existing item templates remain intact, and a newly
added implemented feature grant appears on load and persists after resaving.

## Step 5: `docs/`: document content and rollout ✅ Done

Done as described below, with these additions: `docs/pkg-testutil.md` documents the
fixture package, `docs/SIDEBAR.md` links the content page, and `docs/README.md` also
had its package tree, dependency rules, content model and save rules corrected.
`docs/PROGRESS.md` gained a v3 summary, and every row was checked against the code.
The `OnTurnStart` row was removed because the hook is now dispatched.

[Content catalogs](../content-catalogs.md) already covers the five catalogs, the spell
directory layout, the field shapes and what the loader checks. Extend it with
`--content-dir` for both binaries, how to ship or point to the disk directory when
running outside the repo, and reference-based save compatibility, including which
corrections affect existing actors and which saved values remain authoritative. Remove
its section on differences from the compiled definitions, which no longer exist. Link
it from `docs/README.md`.

Update the package docs this phase made stale:

| File | Stale statement |
|---|---|
| `docs/pkg-save.md` | Describes the removed `effectEntry` and `itemTemplateEntry` |
| `docs/pkg-registry.md`, `docs/pkg-specs.md` | Say the item registry is not part of the set; no mention of `LoadDir`; say `GlobalRegistry` is initialized at package load |
| `docs/pkg-items.md` | Describes the old `RegisterTemplate` |
| `docs/PROGRESS.md` | Says `specs/species/` does not exist and that there is no armor variety; this is the last v3 phase, so bring the whole file up to date with what v3 delivered and what is still missing |

In `docs/plans/v3-foundations.md`, link this plan from the
foundations roadmap; replace the resource-table/broad balance-value exit criterion with
loading and correcting existing supported definitions without rebuilding. Update the
proof-slice prerequisite to allow this migration before Phase 5b, keeping Counterspell
explicitly outstanding. Remove the stale Phase 1 statement promising resource-capacity
tables will become data in Phase 6. Document the generic spell-reaction feature and
version-1 compatibility normalization.

Tests pass: documentation only; examples are exercised using the loader and smoke test.

## Critical Files

| Step | File | Change |
|---|---|---|
| 0 | `internal/domain/{feature,hooks,controller,resolve,intent,state}/`, `internal/client/`, reaction UI call sites | One generic spell-reaction feature, contextual choices, selected spell in intents, legacy restore normalization |
| 1 | `content/`, `internal/domain/registry/{load,check}.go`, `internal/domain/feature/registry.go`, `internal/domain/registry/registry.go`, `internal/domain/items/registry.go` | Ship and validate split catalogs; supply empty-set and typed-item prerequisites |
| 2 | `internal/domain/registry/registry.go`, `internal/testutil/fixtures/`, `cmd/{spsq,espsq}/main.go`, `internal/domain/state/factory.go` | Assign the global set explicitly; tests get theirs from a fixture package |
| 3 | `cmd/{spsq,espsq}/main.go`, `internal/domain/state/{factory,actor_factory}.go`, `internal/domain/specs/`, `internal/domain/items/{weapon,armor}/`, `internal/domain/registry/*_registry.go` | Load from disk; delete the Go definitions; keep static test fixtures in `testutil` |
| 4 | `internal/adapters/save/save.go`, `internal/domain/registry/check.go`, `internal/domain/items/registry.go`, `internal/testutil/fixtures/` | Preflight required saved references without changing version 1 or save timing |
| 5 | `docs/content-catalogs.md`, `docs/README.md`, `docs/pkg-{save,registry,specs,items}.md`, `docs/PROGRESS.md`, `docs/plans/v3-foundations.md` | Document deployment and save compatibility; fix stale package docs |

## Verification

- Run `make test`, `make boundaries`, and `make build`; build both commands explicitly
  if not covered by the build target. Run both from the repo root and from another
  working directory with an absolute `--content-dir`.
- Test invalid syntax, unknown fields, duplicate entry keys, missing files, and
  unknown enum, tag, key, and reference values. Verify a failed load returns no
  registry set and reports every error, not only the first. Test spells filed under
  the wrong level and items whose category disagrees with their spec.
- Verify reformatting, entry reordering, renaming a spell file within its level directory,
  and supported description/value corrections preserve save compatibility. With valid
  catalog fixtures, verify adding back an existing supported entry and deleting an
  unused entry are compatible, while deleting a required entry fails before side effects.
- Before deleting the Go definitions in Step 3, compare the migrated specs with them,
  permitting the one-time Wizard list trim and documented data-only corrections.
  Afterwards, confirm nothing under `internal/domain/` defines content. Exercise an equipped weapon
  and armor, Shield, a class level-up, and rest. Save and load; check feature IDs, an
  intentionally empty weapon slot, custom equipment templates, resource use, and the
  next RNG rolls.
- With the same binary and a disposable catalog directory, edit an existing definition's
  description or supported data field and verify a new game uses the change. Load an
  earlier save successfully; verify current spell specs and saved item-template precedence.
  Removing an owned item's definition must fail with its key and actor context, and
  selecting a directory containing it must restore loadability.
- Verify one generic reaction feature per actor, multiple spell choices sharing its ID,
  exact selected spell/class/slot validation, and legacy reaction-instance normalization.
  Check adding an implemented class feature grant, loading, resaving, and loading again
  preserves the new feature without duplicating it or resetting spent resources.
