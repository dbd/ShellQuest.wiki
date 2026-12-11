# Plan: SRD Action Economy — Extra Attack, Dash, Server-Sent Options

## Context

The turn budget tracks things the SRD action economy does not have. `types.CostAttack` and `TurnBudget.AttacksUsed` model "an attack" as a cost beside the action, `rules.MaxAttacks` hard-codes Action Surge's extra attack, and nothing can express Extra Attack or Dash. The client also decides what is affordable by running `rules.HasAttack` and `rules.CanCast` on its own frame, which has no features, and it sends the cost it thinks an attack or cast has.

Per SRD 5.2.1: a turn is movement up to Speed plus one action; a Bonus Action exists only when something grants it; one Reaction per round. The Attack action is one attack; Extra Attack makes it two; Dash is an action that adds Speed to the turn's movement.

Target state:

- `TurnBudget` holds only the SRD economy: `ActionsUsed []ActionType`, `BonusActionUsed`, `ReactionUsed`, `MovementUsed`.
- A feature that lets the actor attack or move beyond the base turn implements a usage hook that returns a bool, and tracks its own use on itself. Nothing is added to the budget for it.
- The server sends the acting player every option it has, each with its cost and the reason it is unavailable. The client stops evaluating the economy.
- The server sends each option's cost for the client to show. The client sends back the option it picked, with the player's targets, position and slot level; it never builds an intent. The player's controller checks the option against its own copy and builds the intent from that copy, so the cost never comes from the client.

Constraints to respect:

- One mutation path. Feature state changes only in the reducer: through `Use`, called by `reduceActivateFeature`, or through `OnEvent` (`internal/domain/state/reduce.go:35`). Usage hooks are side-effect-free, like `CanActivate`.
- The move resolver enforces no movement limit today and must not start to: exploration uses the same intent.
- No new server checks beyond what a resolver needs to pick what to spend.

Prior art to follow:

- `internal/domain/feature/levelup.go` — a feature with `used` saved in `ToParams` and set in `Use`.
- `internal/domain/feature/effects/shielded.go` — `OnEvent` reacting to the owner's `events.TurnStarted`.
- `internal/domain/controller/options.go` — `ActivationOptions`, server-computed options with an `Unavailable` reason, sent by `PlayerController.Act` before every intent.
Known limits this plan keeps on purpose:

- **Player movement is not capped.** The server sends a Move option, but the TUI does not consult it and the move resolver rejects nothing, so a player can walk past base movement and Dash in combat. Only the AI respects the allowance.
- **A cover is not checked against incapacitation or 0 hit points.** A free cover such as Extra Attack pays before `rules.PayError` runs, so those checks are skipped for a covered attack. If this is wanted later it belongs in `rules`, or in a feature that modifies action, bonus action, reaction and movement usage the way Extra Attack and Dash do.

Out of scope: a Dash key binding in the TUI; the Light weapon bonus-action attack (it would be a `ModifyActionUsage` feature whose `Cost()` is `CostBonusAction`, listed as its own option and chosen by sending that option back; it also needs a second weapon slot); Barbarian Extra Attack (issue #43).

---

## Step 1 — `internal/domain/types/action.go`: `ActionType` zero value and text form ✅ Done

- Change the enum to start at `iota + 1`, so an unset `ActionType` is not `ActionAttack`.
- Replace `String()` with `ToString()`, matching `ActionCost`, returning the stable names: `attack`, `cast`, `use_item`, `dash`, `disengage`, `dodge`, `help`, `hide`, `ready`, `search`, `move`, `activate`. One method, one set of names.
- Add `ActionTypeFromString(s string) (ActionType, error)`, `MarshalText` and `UnmarshalText`, written the same way as `ActionCost`'s.
- Update `types_test.go`, which calls `.String()` and expects the capitalised names.

Tests pass: `ActionType` is not used outside tests yet.

## Step 2 — `internal/domain/hooks/ctx.go`: `TurnCtx` carries the budget

- Add `Budget types.TurnBudget` to `TurnCtx`. Remove `UsedAttack` and `UsedMovement`.
- `hooks.NewActivationCtx` (`constructors.go:99`) and `ResolveEndTurnIntent` (`resolve/turn.go:43`) set `Budget: actor.TurnBudget()`. `ResolveStartTurnIntent` sets it too.
- `class/recklessAttack.go:99` reads `ctx.Turn.Budget.AttacksUsed > 0` for now (Step 3 changes it).
- Update `recklessAttack_test.go`, `turn_test.go`, `feature_test.go`.

Tests pass: same information, carried as the budget.

## Step 3 — `internal/domain/types/action.go`: `ActionsUsed` becomes a slice

- `TurnBudget.ActionsUsed` becomes `[]ActionType`.
- `events.TurnBudgetSpent` gains `Action types.ActionType`, set whenever `Cost` is `CostAction`.
- `state/actor.go`: `useAction(a types.ActionType)` appends to `ActionsUsed`. `reduceTurnBudgetSpent` passes `ev.Action`.
- `rules.HasAction` compares `MaxActions(actor)` against `len(ActionsUsed)+1`.
- Resolvers that spend an action name it:
  - `resolve/utils.go` `spend` takes the `ActionType` and sets it on the `CostAction` event; attack passes `ActionAttack`, cast passes `ActionCast`.
  - `resolve/activate.go` sets `Action: types.ActionActivate` when `result.Cost == types.CostAction`.
- Reckless Attack's first-attack check becomes `slices.Contains(ctx.Turn.Budget.ActionsUsed, types.ActionAttack)`.
- Update `reduce_turn_test.go`, `rules_test.go`, `param_test.go`, `save_test.go`, `snapshot_test.go` for the slice.

`CostAttack` and `AttacksUsed` still exist after this step; Step 7 removes them.

Tests pass: the count of actions is unchanged; only its representation is.

## Step 4 — `internal/domain/types/reaction.go`: one option type

Rename `FeatureOption` to `ActionOption` and add two fields:

```go
type ActionOption struct {
	Action      ActionType
	Cost        ActionCost
	ID          FeatureInstanceID
	Name        string
	Description string
	Unavailable string
	Spell       SpellKey
	Classes     []ClassKey
}
```

- Mechanical rename across about 50 references (`controller`, `game/command.go`, `game/server.go`, `client`, `ui/tui`, tests).
- `controller.ActivationOptions` fills `Action: types.ActionActivate` and `Cost: spec.Cost`.
- `controller.ReactionOptions` fills `Cost: types.CostReaction` and leaves `Action` unset: a reaction is not an action.

Tests pass: rename plus two filled fields nobody reads yet.

## Step 5 — `internal/domain/controller/options.go`: list everything the actor can do

Rename `ActivationOptions` to `ActionOptions(turn TurnCtx) []types.ActionOption`. It returns, in this order:

1. **Move** — `Action: ActionMove`, `Cost: CostMovement`. Unavailable when `!rules.HasMovement(actor)`: `"no movement left this turn"`.
2. **Attack** — `Action: ActionAttack`, `Cost: CostAction`. `Unavailable` is `rules.PayError(actor, types.CostAction)`'s text.
3. **Cast** — one per `actor.PreparedSpellEntries()` entry whose spell's `Cost` is `CostAction` or `CostBonusAction`: `Action: ActionCast`, `Cost: spec.Cost`, `Spell`, `Classes: []types.ClassKey{entry.ClassKey}`, `Name`, `Description` from the spec. `Unavailable` is the first of the slot error, then `rules.PayError(actor, spec.Cost)`.
4. **Activate** — the existing loop.

For the slot error reuse `rules.ReactionSpellSlotError` (`rules/eligibility.go:65`), renamed `SpellSlotError`: it already accepts any slot at or above the spell's level and handles cantrips.

`PlayerController.Act` calls `ActionOptions`. `EventActions` keeps its shape; update its comment.

Add `options_test.go` cases: the four kinds are listed; an action spell is unavailable after the action is spent while a bonus action spell is not.

Tests pass: the client ignores the new entries until Step 6.

## Step 6 — `internal/client/actor.go`: the client reads options, not rules

- `ActorFrame.ActivatableFeatures` becomes `Actions []types.ActionOption`. `Client.activationOptions` becomes `actionOptions`; `applyActivationOptions` becomes `applyActionOptions`.
- Add:

```go
func (a ActorFrame) Option(action types.ActionType) (types.ActionOption, bool)
func (a ActorFrame) Options(action types.ActionType) []types.ActionOption
```

  `Option` returns the first entry with that action.
- `ui/tui/input.go`:
  - `A`: `opt, ok := caf.Option(types.ActionAttack)`; log `opt.Unavailable` when `!ok || !opt.Available()`. Remove the `rules.HasAttack` call and the `rules` import.
  - `F`: `client.FeatureItems(caf.Options(types.ActionActivate))`.
- `Client.ValidSpells` builds `SpellItem`s from `caf.Options(types.ActionCast)` that are `Available()`, reading each spec from the registry for display. Remove the `rules.CanCast` call.
- Delete `rules.CanCast` (no callers left). `ActorFrame` keeps all of its methods: the UI will use them.

Tests pass: `client_test.go` updated to feed options through `EventActions`. Manual check: `A`, `C` and `F` behave as before on a fresh turn.

## Step 7 — `internal/domain/controller/player.go`: the client picks options, the controller builds intents

The client stops building intents for its turn. It sends back the option it picked, with what the player chose for it, and the player's controller builds the intent from its own copy of that option. The cost, spell, class, feature and item all come from the server's copy, never from the client. The controller is the middle man between client and server, so building intents belongs there.

`IntentAttack` and `IntentCast` keep `Cost`, and the resolvers keep checking and spending it as they do today. A zero cost still means whatever scheduled the intent already paid, which is how `OpportunityAttack.React` and `SpellReaction.React` send theirs. No new intent and no change in `resolve`.

Every option is identified, because several can share an action. With two Light weapons, Attack with either is its own option, and once Extra Attack and the Light bonus attack exist, the same weapon can be listed both as a free extra attack and as a bonus action attack.

### The option

`ActionOption` is renamed `types.ControllerOption`: it now lists end turn and equipment as well as actions, and the name says what uses it, the controller that sends it and builds the intent from it. `ControllerOption`, `OptionID` and `OptionKind` move to a new `types/controller_option.go`.

```go
type ControllerOption struct {
	ID          OptionID
	Kind        OptionKind
	Action      ActionType
	FeatureID   FeatureInstanceID
	Item        ItemInstanceID
	Cost        ActionCost
	Class       ClassKey
	Description string
	Name        string
	Spell       SpellKey
	Unavailable string
}
```

- `OptionID int`: the option's position in the list plus one, so zero is no option.
- `OptionKind` says which intent the controller builds: `OptionMove`, `OptionAttack`, `OptionCast`, `OptionActivate`, `OptionEndTurn`, `OptionEquip`, `OptionUnequip`, `OptionReact`, starting at `iota + 1`. It is separate from `Action`, which stays the SRD action and is zero when the option is not one: no `ActionType` is added for end turn or equipment.
- `FeatureID` is the feature behind an activation or reaction; reactions and the AI read it. `Item` is the item an equip or unequip option names.
- `Classes []ClassKey` becomes `Class ClassKey`: every spell option is one prepared entry, one spell in one class, the way `PreparedSpellEntries` lists them. The slice existed only because `ReactionOptions` merged the classes that prepared a reaction spell into one option.
- Mechanical rename across `controller`, `game/command.go`, `game/server.go`, `client`, `ui/tui`, `adapters/save/save_test.go` and the tests.
- `controller.ActionOptions` becomes `controller.Options`. In the client, `actionOptions` becomes `options` and `applyActionOptions` becomes `applyOptions`. `ActorFrame.Actions` becomes `ControllerOptions []types.ControllerOption`; `ActorFrame.Option` and `Options` filter it. `FeatureItem` embeds `types.ControllerOption`. `ReactionOptions` and `FirstAvailable` return `types.ControllerOption`.

`controller.Options` sets `Kind` on each option and adds, after Activate:

- **End turn**: `Kind: OptionEndTurn`, `Cost: CostFree`, always available.
- **Equip**: one per equipable inventory item that is not equipped, `Kind: OptionEquip`, `Item`, `Name` from the item, `Cost: CostFree` (the equip resolver charges nothing today).
- **Unequip**: one per equipped item, `Kind: OptionUnequip`, `Item`, `Name`, `Cost: CostFree`.

It then sets `ID` on every option before returning. Cast options set `Class` from their entry.

`controller.ReactionOptions` sets `Kind: OptionReact` on each option and numbers them the same way. A reaction spec with a `Spell` is listed once per prepared entry of that spell, each with the entry's `Class`; a spell prepared twice in one class is listed twice, as casts already are. `preparedBy` is deleted.

`PreparedSpellEntries` walks a map of classes, so a multiclass caster's spell options, and their IDs, can come in a different order from one list to the next. Each `Act` and `React` checks the choice against the list it just sent, so this is safe; the order the player sees may change between turns.

### The choice

```go
type Choice struct {
	Option  ControllerOption
	Targets []ActorID
	Pos     Pos
	Level   int
}
```

The option goes back whole; the other fields are what the player picked. Attack reads `Targets[0]`, cast reads `Targets`, `Pos` and `Level`, move reads `Pos`, react reads `Level`. A choice whose option ID is zero declines a reaction.

- `game.CommandChoice{ActorID, Choice}`. The server gets `playerChoices map[types.ActorID]chan types.Choice` beside `playerInputs`, and `eventLoop` routes the command to it.
- `nextActionIntent` becomes `nextChoice`, reading `playerChoices` and taking saves meanwhile, as now.
- `ControllerCtx.NextIntent` is replaced by `NextChoice func() types.Choice`. `Server.act` sets it to `nextChoice`; `Server.react` sets it to read `playerChoices` directly, since a reaction wait is not a save boundary. Nothing waits on a reactor's choices during another actor's action, so the channel is free. `Server.react` keeps its checks on what the controller emits.
- `playerInputs` then carries only prompt answers.

### `PlayerController.Act`

- Send `Options(turn)` and keep the list.
- Read `ctx.NextChoice()`. Find the option in the list with `Choice.Option.ID`. Drop the choice, logged on `ctx.Sink`, when there is none or when the sent option differs from the copy in any field (compared with `==`, now that `Class` is not a slice). A stale option from an earlier list whose ID now names something else is caught here.
- Build the intent from the copy and the picks, by `Kind`:
  - `OptionMove`: `IntentMove{TargetPos: Pos}`.
  - `OptionAttack`: `IntentAttack{DefenderID: Targets[0], Cost}`; dropped when `Targets` is empty.
  - `OptionCast`: `IntentCast{TargetIDs: Targets, Pos, SlotLevel: Level, SpellKey: Spell, ClassKey: Class, Cost}`.
  - `OptionActivate`: `IntentActivate{FeatureInstanceID: FeatureID}`.
  - `OptionEndTurn`: `IntentEndTurn`.
  - `OptionEquip` / `OptionUnequip`: `IntentEquip` / `IntentUnequip{ItemInstanceID: Item}`.
  - Each sets the acting actor's ID.
- A player cast of Shield has no option, because reaction spells are not listed, so it can no longer be cast with no trigger and no reaction spent.
- An unavailable option is not checked here: the intent is built and the resolver's `rules.PayError` rejects it.

### `PlayerController.React`

- Send `ReactionOptions(turn, ev)` only when one is available, as now, and keep the list.
- Read `ctx.NextChoice()`. An option ID of zero declines: nothing is emitted or logged.
- Otherwise find the copy and compare it as `Act` does, dropping and logging a choice that is unknown or differs, or whose option is not `OptionReact`.
- Emit `IntentReact{ReactorActorID, FeatureInstanceID: FeatureID, SpellKey: Spell, ClassKey: Class, SlotLevel: Level}`.

The AI's reaction reads `opt.Class`.

The `OptionID` field comes off `IntentAttack`, `IntentCast` and `IntentActivate`. Rewrite their comments: the player's controller builds them from an option; the AI and reactions build them directly; a zero cost means it was already paid. The AI keeps `Cost: types.CostAction` on its attack.

### The client

- `ActorFrame.Option` and `Options` take an `OptionKind` instead of an `ActionType`: equipment and end turn have no action. `ui/tui/input.go` asks for `OptionAttack` and `OptionActivate`.
- `sendChoice` sends `game.CommandChoice`: for the reactor when a reaction is pending, otherwise for the current actor, refusing when it is neither.
- `Client.Attack(target)` sends `Option(OptionAttack)` with the target.
- `Client.Cast(opt types.ControllerOption, targets, pos, level)` (`ui/tui/cast.go:51`, `ui/tui/cast.go:92`, `ui/tui/targets.go:24`). `SpellItem` keeps the cast option as `Option types.ControllerOption` in place of `Cost` and `OptionID`; the UI reads the cost from it.
- `Client.Activate(opt types.ControllerOption)` (`ui/tui/features.go:19` passes `sel.ControllerOption`).
- `Client.EndTurn()` sends `Option(OptionEndTurn)`. `Client.MoveXY` sends `Option(OptionMove)` with the computed `Pos`.
- `Client.Equip(item)` and `Client.Unequip(item)` keep their signatures and send the `OptionEquip` or `OptionUnequip` option whose `Item` is `item`, erroring when there is none, the way `Attack` finds its own option. `ui/tui/inventory.go` does not change.
- `Client.React(opt types.ControllerOption, level int)` sends the reaction option with the slot level; `Client.Decline()` sends the zero choice. Both clear the pending reaction as `React` does now.
- `ui/tui/reactions.go` drops its class-picking step: each option already names its class. The slot picker passes the option, and declining calls `Decline`. The reaction list shows each spell option's class, so two options for one spell can be told apart.
- `SpellItem.ClassKey` is set from `opt.Class`.
- `PromptResponse` still sends an intent.

"An attack" stops being a cost:

- Delete `types.CostAttack` with its string cases, `TurnBudget.AttacksUsed`, `Actor.useAttack`, `rules.MaxAttacks`, and the `CostAttack` cases in `rules.PayError` and `reduceTurnBudgetSpent`. Nothing spends `CostAttack` today, so `AttacksUsed` is never incremented.
- `rules.HasAttack` becomes `HasAction` for now (Step 9 adds hooks). The AI's `!HasAction || !HasAttack` check keeps compiling.

### Tests

Update `rules_test.go` and `reduce_turn_test.go` for the deletions, `client_test.go` for the rename and `SpellItem.Option`, and the `game` tests that send player input to `Act` (`rage_scenario_test.go`, `server_test.go`) so they send a `CommandChoice` with the option from `controller.Options`. Add to `options_test.go`: end turn is always listed; an unequipped equipable item has an equip option and an equipped one an unequip option; reaction options are numbered and have `Kind: OptionReact`. `TestReactionOptions_OneFeatureMultipleSpells` changes: Shield prepared twice is listed twice, and each option names one class. Add to `player_test.go`:

- `Options` numbers every option from 1, in order;
- each kind builds its intent: move, attack (with its option's cost), cast (cost, spell and class from the option), activate, end turn, equip, unequip;
- dropped: an unknown ID; an option whose spell, feature, item, name or cost differs from the copy; an attack with no target;
- `React` builds `IntentReact` from the option and the slot level; a zero option declines with nothing emitted; an unknown or changed option is dropped.

The React tests in `player_test.go`, `client_test.go`, `shield_test.go` and `server_test.go` send choices.

Tests pass: one attack per action, as today; an Opportunity Attack still costs only the reaction.

## Step 8 — `internal/domain/hooks/interfaces.go`: usage hooks

Delete `ModifyTurnBudget`. Add:

```go
type Usable interface {
	Feature
	Use(ctx *UseCtx)
}

type ModifyActionUsage interface {
	Usable
	ModifyActionUsage(ctx *TurnCtx, a types.ActionType) bool
	Cost() types.ActionCost
}

type ModifyMovementUsage interface {
	Usable
	ModifyMovementUsage(ctx *TurnCtx) bool
}
```

Both checks are side-effect-free. `Cost()` is what covering the action costs; `CostFree` for Extra Attack.

`reduceActivateFeature` ranges over `hooks.Of[hooks.Usable]` instead of `hooks.Of[hooks.Activatable]`.

Tests pass: `Activatable` already has `Use`, so every activatable is still found. Update `feature_test.go` where it names `ModifyTurnBudget`.

## Step 9 — `internal/domain/rules/rules.go`: covers

`UsageActor` is made only of hooks types, so it lives in `hooks/interfaces.go`, beside `TurnActor`:

```go
type UsageActor interface {
	TurnActor
	Hooks() []Feature
}
```

In `rules`:

```go
type TurnTaker interface {
	TurnActor
	hooks.UsageActor
}

func ActionCover(actor hooks.UsageActor, a types.ActionType) (hooks.ModifyActionUsage, bool)
func MovementCover(actor hooks.UsageActor) (hooks.ModifyMovementUsage, bool)
```

- Both ask the hooks with `hooks.NewTurnCtx(actor, 0)`, the existing constructor, which sets `Budget` from `actor.TurnBudget()`. No context helper in `rules`.
- `ActionCover` returns the first `ModifyActionUsage` hook that returns true and whose `Cost()` is `CostFree`. A cover with a cost is never picked automatically.
- `MovementCover` returns the first `ModifyMovementUsage` hook that returns true.
- `HasAttack(actor TurnTaker)`: false under `ActionBlockingEffects`; otherwise a cover for `ActionAttack` exists or `HasAction(actor)`.
- `HasMovement(actor TurnTaker)`: the blocking-effect checks as today; then base movement is left or a movement cover exists.

Add `rules_test.go` cases with a fake hook for each function.

Tests pass: with no feature implementing the hooks, both functions answer as before. The client no longer calls either (Step 6).

## Step 10 — `internal/domain/resolve/attack.go`: a cover pays first

Add to `resolve/utils.go`:

```go
func useFeature(actorID types.ActorID, f hooks.Feature) events.ActivateFeature
```

It fills `TargetID`, `InstanceID`, and `Key` when `f` is a `feature.Feature`.

`ResolveAttackIntent`:

1. `i.Cost` is zero: the attack was already paid for, such as by a reaction. Roll it with no budget event, as today.
2. `rules.ActionCover(attacker, types.ActionAttack)` found: the budget event is `useFeature(attacker.ID(), cover)`.
3. Otherwise `rules.PayError(attacker, types.CostAction)`; on success the budget event is the `TurnBudgetSpent` for `CostAction` with `Action: ActionAttack`.
4. Otherwise return the error.

`resolve.Combatant` gains `Movement() types.DistanceFeet` so an attacker is a `hooks.UsageActor`; add it to test fakes.

In `controller.Options`, the Attack entry gets `Cost: types.CostFree` and no `Unavailable` when a cover exists.

Tests pass: no feature covers attacks yet.

## Step 11 — `internal/domain/feature/class/extraAttack.go`: Extra Attack

```go
type ExtraAttack struct {
	id       types.FeatureInstanceID
	classKey types.ClassKey
	used     int
}
```

- `Type()` is `types.FeatureExtraAttack` (the key exists). `NewExtraAttack(ctx feature.Ctx) feature.Feature`; add it to the spec list in `class/register.go`.
- `ModifyActionUsage(ctx, a)`: `a == types.ActionAttack` and `f.used` is less than the number of `ActionAttack` entries in `ctx.Budget.ActionsUsed`. A count, not a bool, so a second Attack action from Action Surge gets its own extra attack.
- `Cost()` returns `types.CostFree`. `Use` does `f.used++`.
- `OnEvent`: on `events.TurnStarted` for `ctx.Owner.ID()`, set `f.used = 0`; return nil.
- `ToParams`: `id`, `class`, and `used` with `HintInt`.
- `content/classes/fighter.json`: add levels 4 (no features) and 5 (`"feature.generic.extra_attack"`), copying level 3's `SpellcastingProgression`. Mirror in `testutil/fixtures/fighter.go`.
- `content/classes/barbarian.json`: the same, levels 4 (no features) and 5 (`"feature.generic.extra_attack"`). Fast Movement, also level 5, is not implemented and is left out. Mirror in `testutil/fixtures/barbarian.go`. Rage's capacity table already covers both levels.

Tests:

- `extraAttack_test.go`: the check before and after an attack, `Use`, reset on the owner's `TurnStarted` only, `used` round-trips through params.
- `resolve`: first attack spends the action, second is covered, third fails; with Action Surge active, four attacks succeed and the fifth fails.

## Step 12 — `internal/domain/feature/dash.go`: Dash

Dash is an `Activatable` feature that costs an action, taken through the existing `IntentActivate` path. No new intent, resolver or option kind.

```go
type Dash struct {
	id        types.FeatureInstanceID
	activated bool
	used      types.DistanceTiles
}
```

- New key `types.FeatureDash FeatureKey = "feature.generic.dash"`. Register its factory in `feature.RegisterAll`. `state/actor_factory.go` adds `feature.NewDash()` when `!a.features.HasType(types.FeatureDash)`, beside Opportunity Attack.
- `ActivationSpec`: `Cost: types.CostAction`, self target. `Activate` returns `ActivationResult{Cost: types.CostAction}`. `CanActivate` errors when already activated this turn.
- `Use` is called by the reducer on every `ActivateFeature` for Dash: the activation and each covered tile. Not yet activated, it sets `f.activated = true`; activated, it does `f.used++`. `CanActivate` keeps a second activation from being counted as a tile.
- `ModifyMovementUsage(ctx)`: with `speed := ctx.Actor.Movement().Tiles()`, true when `f.activated`, `ctx.Budget.MovementUsed >= speed` and `f.used < speed`. Dash counts only the tiles it covered, not `MovementUsed`, so another feature that covers movement doesn't eat into Dash's.
- `OnEvent` resets `activated` and `used` on the owner's `TurnStarted`. `ToParams`: `id`, `activated` (`HintBool`) and `used` (`HintInt`).

Activating Dash spends the action once; after that the actor just moves.

`ResolveMoveIntent`: look the mover up with `ctx.TurnActorLookup`. If `rules.MovementCover(actor)` is found, the budget event is `useFeature(actor.ID(), cover)`; otherwise `TurnBudgetSpent{CostMovement}` as today. No move is rejected for lack of movement.

Dash is listed by `controller.Options` as an activation (`OptionActivate`), like Rage or Second Wind, and `PlayerController.Act` builds `IntentActivate` from it.

Tests:

- `dash_test.go`: no cover before activation or with base movement left; after activation, covers `speed` tiles then stops; a second activation is refused; reset on the owner's `TurnStarted` only; params round-trip.
- `resolve`: activating Dash with the action used fails; after activating it with base movement spent, a move emits `ActivateFeature` for Dash and not `TurnBudgetSpent`.
- `state`: every new actor has exactly one Dash feature; a loaded actor keeps its saved one.

## Step 13 — `internal/domain/controller/ai.go`: the AI dashes to close distance

Rewrite the tail of `nextIntent`, after the target is chosen and `aPos` is known. Remove the `!rules.HasAction(actor) || !rules.HasAttack(actor)` early return.

1. Target in range (`distance <= 1`, or within the weapon's long range): return the `IntentAttack` if `rules.HasAttack(actor)`, otherwise nil.
2. Out of range and `rules.HasMovement(actor)`: return the `IntentMove` along the path, as today. This is true for base movement and for Dash-covered tiles.
3. Out of range, no movement, `rules.HasAction(actor)`: return `intent.IntentActivate{TargetActorID: c.actorID, FeatureInstanceID: dash.ID()}`, with `dash` from `actor.FeatureOfType(types.FeatureDash)`. `feature.Manager` gains `GetType(key) (Feature, bool)`, the first feature with that key, and `state.Actor.FeatureOfType(key)` calls it.
4. Otherwise nil, which `Act` turns into `IntentEndTurn`.

Behaviour change: an AI that has no action left but has base movement now keeps walking toward its target; today it ends its turn.

Tests (`ai_test.go`):

- out of range with movement spent and the action available: emits `IntentActivate` for Dash;
- after the Dash: emits `IntentMove`;
- Dash used up and still out of range: emits `IntentEndTurn`;
- arrives in range with the action available: emits `IntentAttack`;
- in range with no action: emits `IntentEndTurn`.

---

## Critical Files

| Step | File | Change |
|------|------|--------|
| 1 | `internal/domain/types/action.go` | `ActionType` from `iota + 1`, text marshalling |
| 2 | `internal/domain/hooks/ctx.go` | `TurnCtx.Budget` replaces `UsedAttack`/`UsedMovement` |
| 3 | `internal/domain/types/action.go`, `events/turn.go`, `state/reduce_turn.go`, `rules/rules.go` | `ActionsUsed []ActionType`, `TurnBudgetSpent.Action` |
| 4 | `internal/domain/types/reaction.go` | `FeatureOption` → `ActionOption` with `Action`, `Cost` |
| 5 | `internal/domain/controller/options.go` | `ActionOptions`: move, attack, cast, activate |
| 6 | `internal/client/actor.go`, `client/client.go`, `ui/tui/input.go` | client reads options; no economy rules |
| 7 | `internal/domain/types/controller_option.go`, `controller/options.go`, `controller/player.go`, `controller/controller.go`, `intent/intents.go`, `game/command.go`, `game/server.go`, `client`, `ui/tui`, `types/action.go`, `rules/rules.go` | `ActionOption` → `ControllerOption` with `ID`, `Kind`, `Item`, one `Class`; `ActionOptions` → `Options`; reactions are choices and `NextIntent` is gone; end turn and equipment listed; client sends a `Choice`; controller checks it against its copy and builds the intent; `CostAttack` deleted |
| 8 | `internal/domain/hooks/interfaces.go`, `state/reduce_feature.go` | `Usable`, `ModifyActionUsage`, `ModifyMovementUsage` |
| 9 | `internal/domain/rules/rules.go`, `hooks/interfaces.go` (`UsageActor`) | `ActionCover`, `MovementCover`, hook-aware `HasAttack`/`HasMovement` |
| 10 | `internal/domain/resolve/attack.go`, `resolve/utils.go` | cover pays before the action |
| 11 | `internal/domain/feature/class/extraAttack.go`, `content/classes/fighter.json` | Extra Attack, Fighter 4–5 |
| 12 | `internal/domain/feature/dash.go`, `resolve/move.go`, `state/actor_factory.go` | Dash, an activatable feature costing an action, covers movement |
| 13 | `internal/domain/controller/ai.go`, `feature/manager.go`, `state/actor.go` | attack / move / dash / end turn order; `GetType`, `FeatureOfType` |

## Verification

- `make test` — all tests pass after every step.
- `make build` — compiles clean after every step.
- Manual, level 5 Fighter in combat:
  - `A` twice succeeds; a third `A` logs "no action left this turn".
  - Attack, move a tile, attack again: both attacks land in the same turn.
  - Activate Action Surge: two more attacks are available.
  - An enemy leaving reach still triggers the Opportunity Attack prompt, and taking it does not use the next turn's action.
- Manual, spells: after an action spell, action spells are gone from `C` and bonus action spells remain.
- Manual, AI: place an enemy more than its Speed away. It moves its Speed, dashes, moves again, and ends its turn when the Dash runs out; on a later turn it attacks when it arrives with its action.
- Save and load mid-turn after one attack as a level 5 Fighter: the second attack is still available and the third is not.
