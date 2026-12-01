# v3 Phase 5 — Staged resolution, proven with Shield

Part of [v3 Foundations](v3-foundations.md), Phase 5.

## Context

`ResolveAttackIntent` resolves an attack in one pass: roll, `OnHit`, damage hooks, the
concentration check and their prompts. It returns the whole event list at once.
Reactions are collected afterwards, when `processEvents` applies `events.Attack`. By then
the hit and its consequences are already decided, so a reaction can only emit
`events.Negate`, the v2 mechanism the foundations retire (`v3-foundations.md:81`).

Phase 5 lets a resolver hand back work to be resolved later, against the state that
reactions leave behind. An attack commits its roll, the window resolves, and only then
does the attack-roll stage decide whether the roll hits and run its consequences. Shield
is the proof case: it raises AC and doesn't negate, so the original roll is re-checked against
current defenses. The operation model must also carry Counterspell (Phase 5b): nested
operations, and interruption by operation ID.

SRD 5.2.1 Shield: Reaction, taken when you are hit by an attack roll or targeted by
Magic Missile. Until the start of your next turn you have +5 AC, including against the
triggering attack, and you take no damage from Magic Missile.

### Findings from the code review

**Attack resolution**
- **`OnHit` runs before the window.** It runs inside `rollAttack()` (`resolve/utils.go:118`),
  but it has no implementers, so moving it costs nothing. `rollDamage` already holds
  damage plus the concentration check.
- **A natural 1 with a high modifier hits.** `RollD20` sets `Success = Total >= DC`
  (`roll/roll.go:134`), and `rollAttack` sets `Hit = Success || Natural20`. A natural 20
  is honored; a natural 1 isn't.
- **`AttackCtx` copies the roll.** `HitBonus` is copied into `rollCtx.FlatBonus`.
  `RollTotal`, `Hit`, `RawRoll` and `Natural20` are copied back after the roll.
  - `Advantage` and `Disadvantage` are never fed to the roll. Reckless Attack works
    through a roll hook. `NewDamageCtxFromAttack` copies them onto the damage context,
    where they mean nothing.
  - `ExtraAttacks` and `ActionID` are never set or read. `Data` is copied but never
    written.
  - This happens because `actx` and the BeforeAttack hooks run before the roll context
    exists. The roll context needs only the actors, so it can be built first.
- **The attacker's budget is spent after the window.** `ResolveAttackIntent` emits
  `Targeted, Attack, TurnBudgetSpent, TurnBudgetSpent` (`attack.go:45`). A window that
  opens on `Attack` runs while the attacker's budget is still unspent.

**Reactions**
- **Opportunity Attacks are charged like ordinary attacks.** `ResolveAttackIntent`
  always checks `HasAction && HasAttack` and always emits `TurnBudgetSpent{CostAttack}`,
  whatever `intent.Cost` is.
- **`rules.CanReact` is Opportunity Attack's check, placed in `rules`.** It returns
  false for every trigger except `TriggerAfterMove` (`rules/rules.go:121`), so
  AfterAttack reactions can never be offered. It also checks Disengaged on the reactor,
  but Disengage belongs to the mover.
- **The player's reaction choice is ignored.** `ResolveReactIntent` runs every
  `Reaction` hook on the reactor and never filters by `i.FeatureInstanceID`
  (`resolve/reaction.go:52`). The AI sends no feature ID.
- **Reactions resolve their attacks inline.** `ResolveReactIntent` calls
  `ResolveAttackIntent` itself (`reaction.go:73`), so a reaction's attack can't open its
  own window.
- **Minor issues:** the initiator and reactor error messages are swapped, and
  `defer end(nil)` sits inside a loop.

**Spells and Shield**
- **Spell attacks are rolled up front.** `handleSpellAttackRoll` runs inside the target
  loop (`spell.go:131`), so every target is rolled before any window opens.
- **No Shield.** There's no spell spec, `spec.Effect` in `ResolveCastIntent` is a stub
  (`resolve/spell.go:176`), and `hooks.ReactionResult` can only carry `AttackIntent` or
  `Negate`.
- **An AC bonus would be lost with Unarmored Defense.** `rules.AC` returns `actx.AC`
  early when an override is set, so `Bonus` is skipped. Unarmored Defense sets that
  override.
- **No duration fits Shield.** `types.Duration` has nothing for "until the start of
  your next turn". `TickEffects` runs only at end of turn (`resolve/turn.go:27`), and the
  `Ticks` defect (`v3-foundations.md:74`) is still open.

**Turn loop**
- **Turn-loop scans.** `runCombatTurn` scans the routed events for `TurnEnded`
  (`game/server.go:269`), and `runExplorationTurn` scans them for `Attack` to start
  combat (`:325`). Both need every operation's events.
- **Errors are handled two ways.** `runCombatTurn` logs a `Route` error and still applies
  the events the resolver returned, and `ResolveCastIntent` relies on this by returning
  partial events with the joined target errors. `collectReactions` drops a failed
  reaction's events, which matches the foundations' accepted limitation
  (`v3-foundations.md:56`).
- **Reactions are gathered against stale state.** `collectReactions` asks every actor
  and routes each choice before `processEvents` applies any of them, so a later actor
  chooses without seeing an earlier reaction's effects.
- **Reducer follow-ups finish before the window.** `game.Apply` drains
  `state.Reduce`'s follow-ups (`ActorDied`, and `OnEvent` output such as `ExpireEffect`)
  depth-first. `processEvents` opens a window only for the resolver's event, after its
  follow-ups finish, so follow-ups never open windows. `Apply` returns only the events it
  was given, not the follow-ups.

### Decisions

- **Resolvers return a `Result`.**

  ```go
  type Result struct {
      Events []events.Event
      Next   []intent.Intent
  }
  ```

  - `Events` are decided changes.
  - `Next` holds follow-up intents: work resolved later, against the state the events
    and their windows leave behind. Any resolver may return follow-ups.
  - Follow-ups carry no scheduling metadata. `game` runs each one as a nested operation,
    the same way it runs a reaction.
  - Reducers and `OnEvent` handlers still return events only.
  - README Invariant 1 changes from `Resolve(Intent) -> []Event` to
    `Resolve(Intent) -> Result`.
  - The resolver owns "what comes next" because it is domain knowledge. `game` stays a
    passthrough that applies and routes what it's given without understanding it.
- **There is no `resolve.Continue`.** Follow-ups are intents and go through `Route`.
  - A continuation that was a closure would be the domain handing behavior to `game`.
  - A data continuation with its own dispatch function would be a second `Route` switch.
  - This replaces `v3-phase3-test-factories.md:52` and the foundations' "typed
    continuation: a Go value" wording.
- **The continuation is not an event.** An `events.Hit` carrying a `DamageCtx` was
  rejected:
  - `DamageCtx` holds live actor interfaces and the RNG.
  - A filled-in damage context means damage is rolled before the window.
  - Observers would see a hit that Shield might undo.
  - Interrupting a queued event in 5b would mean dropping it, which the foundations
    rule out.
- **`game.Apply` drives operations depth-first. Every `Apply` call is one operation.**
  1. Assign a new operation ID and open the operation's span under the parent sink, with
     a generic start event (`intent.Name()` and the ID).
  2. Route the intent with `resolveCtx(span, opID)`.
  3. Reduce all of the result's events in order under the span, then open each event's
     window in order, resolving it one reactor at a time. The events of one result
     happen simultaneously (see "A result's events are simultaneous").
  4. Run the follow-ups in order through `Apply`. Each finishes, nested work included,
     before the next sibling.
  5. Return every event applied under this operation, nested work and reducer follow-ups
     included, and close the span with the outcome.
  6. When later work is interrupted (5b), committed changes stay.

  ```go
  func (g *Game) Apply(sink trace.Sink, i intent.Intent) ([]events.Event, error) {
      opID := NewOperationID()
      span, end := sink.BeginSpan(&trace.EventRaw{Name: i.Name(), Fields: {"op": opID}})
      res, err := resolve.Route(g.resolveCtx(span, opID), i)
      if err != nil {
          end(err)
          return nil, err
      }
      var applied []events.Event
      for _, ev := range res.Events {
          applied = append(applied, g.reduce(span, ev)...)
      }
      for _, ev := range res.Events {
          for _, actorID := range g.order() {
              r, ok := g.react(span, actorID, ev)
              if !ok {
                  continue
              }
              nested, _ := g.Apply(span, r)
              applied = append(applied, nested...)
          }
      }
      for _, next := range res.Next {
          nested, _ := g.Apply(span, next)
          applied = append(applied, nested...)
      }
      end(nil)
      return applied, nil
  }
  ```

  - **Reactions and follow-ups are handled the same way.** Both are nested `Apply`
    calls with their own span and ID. Nesting comes from the recursion; nothing marks an
    intent as a continuation or a child.
  - **Reactions resolve as they are chosen.** `Apply` walks the turn order and offers
    the event to each actor's controller against current state. It runs that actor's
    choice through `Apply` before moving to the next actor. A later reactor sees what an
    earlier reaction did, and a reactor who spent their reaction in a nested window is
    no longer offered one.
  - **`g.react` is a passthrough to the controller.** `Server` injects it, because the
    player's choice arrives through `Server`'s channels (`s.events`, `s.playerInputs`).
    It builds the `ControllerCtx`, calls the actor's `Controller.React` with the raw
    event, pins the returned `IntentReact`'s reactor and event, and returns it. It
    builds no options and doesn't decide which events open a window. The controllers
    do that (see "Controllers build the option lists").
  - **The call stack is the operation frame.** Nothing stores a span, an `end` closure or
    a pending stage, and nothing goes on `IntentAttackRoll`.
- **Errors.**
  - A resolver error discards that call's whole `Result`, as the foundations' accepted
    limitation says. The turn loop stops applying a failed resolver's events, and
    `ResolveCastIntent` stops returning partial events with an error.
  - Work already applied stays committed.
  - A failed reaction or follow-up ends its own operation and subtree only. Its parent
    and its siblings continue, so the other targets of a multi-target spell still
    resolve. The error closes that operation's span.
  - `Apply` returns only its own resolver's error. Nested errors are recorded in their
    spans.
  - A continuation whose actor is missing or dead returns an empty `Result`, not an
    error. The game state moved on; nothing is wrong.
  - **Each stage checks the preconditions of the work it begins.**
    - `ResolveCastIntent` rejects a dead caster as part of validation.
    - `ResolveSpellAttackIntent` begins a new beam. It needs the caster and the target
      present and alive; otherwise it returns an empty result, so no roll, window or
      damage happens.
    - `ResolveAttackRollIntent` resolves an attack already made. It needs the defender
      present and alive, and the attacker only present: the attack was made and its
      window has passed, so it lands.
    - Nothing tracks an interrupted cast. When Eldritch Blast's caster dies inside beam
      1's subtree, beam 2's stage finds them dead and does nothing.
- **Reducer follow-ups keep today's ordering.**
  - `g.reduce(span, ev)` drains `state.Reduce`'s follow-ups depth-first, as `game.Apply`
    does now, and returns every event it applied.
  - Follow-ups finish before the triggering event's window opens.
  - Follow-ups never open windows. Only events in a resolver's `Result` do.
  - The `ActorDied` trace emit moves into `g.reduce`.
- **Spans follow the operation tree.**

  ```
  Turn span (attacker's turn)
    ├─ Attack operation span (roll)
    │   ├─ Reaction span (defender's Shield cast)
    │   └─ Attack roll span (AC re-check, damage)
    └─ Bonus Action or Move
  ```

  - `runCombatTurn` and `runExplorationTurn` open a turn span at entry and close it
    with `defer`.
  - `Apply` opens a span per operation, so each stage, reaction and follow-up gets
    one, nested under the operation that produced it.
  - Resolvers stop calling `BeginSpan`. `NewAttackEvent`, `NewCastEvent` and
    `NewReactedEvent` become ordinary `Emit`s inside the operation span. They still go
    to the UI (`SendToBridge`).
  - `resolveCtx` takes the sink and the operation ID instead of hardcoding `g.sink`
    (`game/game.go:70`). Reducing becomes a method, `(*State).Reduce(ctx ReduceCtx, e)`,
    and takes the sink on a `state.ReduceCtx` instead of reading `State.Sink`. The
    state is the receiver because it is what a reduce changes. The ctx holds only the
    environment the call runs in.
  - **Ctx structs are built per call and never stored.** `ReduceCtx` and `resolve.Ctx`
    are built for one call and passed down, never kept on `Game` or `State`. So when
    timeouts bring in `context.Context`, it can be a field on them, the way
    `http.Request` carries its request's context.
  - `game` builds no domain events for spans; it uses only `intent.Name()` and the
    operation ID.
- **The event opens the window.** Resolvers don't return windows. Every applied event
  is offered to every controller, and an actor has a window only if a reaction's trigger
  matches that event for them. The attack window is post-event dispatch on
  `events.Attack`, so it can't be duplicated. The roadmap's "`TriggerAfterAttack` moves
  from post-event dispatch into the attack window" no longer applies.
- **Reactions schedule work; they don't resolve it inline.** A reaction returns its
  attack or cast as `Next`. An Opportunity Attack is an `IntentGrantedAttack` follow-up
  with its own `events.Attack` and window, which is how Shield against an Opportunity
  Attack works. `ResolveReactIntent` spends the reaction, so what it schedules is
  already paid (see "The grantor pays"). `hooks.ReactionResult.AttackIntent` becomes
  `Next []intent.Intent`, matching the resolver's `Result`.
- **A result's events are simultaneous.** `Apply` reduces every event of one `Result`,
  then opens their windows in order.
  - Magic Missile says "the darts all strike simultaneously". Its darts are events in
    one result, so a defender hit by two darts reacts only after both land, and only
    if they still can.
  - A dart is already decided, so the caster dying in a dart's window doesn't stop the
    others. Area saves and their damage across targets work the same way.
  - **An actor at 0 HP can't act or react.** `rules.TurnActor` gains `IsDead()`.
    `rules.PayError` refuses a dead actor for action, bonus action, reaction and attack
    costs with "can't act at 0 hit points"; movement and free costs are unaffected.
    - Example: A casts three darts at B. Dart 2 kills B. All three are reduced before
      any window opens, so B is dead by the time `DealDamage₁`'s window offers Hellish
      Rebuke. `rules.ReactionEligibility` finds the trigger matching, then fails at
      `PayError`. The option is unavailable, the AI takes nothing and a player isn't
      asked. `ResolveReactIntent` runs the same check, so a forced `IntentReact` is
      rejected too.
    - Reaction hooks never run while events are reduced. They run only in the window
      phase, and only for a reactor who passes eligibility.
    - This also stops a dead actor still in the turn order from being offered an
      Opportunity Attack, which can happen today.
    - The 2024 rules separate a PC at 0 HP (Unconscious, dying) from a monster at 0 HP
      (dead). Neither can react, so one check serves both; modeling Unconscious comes
      with the `Down` feature.
  - Anything that needs a window *between* two of its events splits into stages. The
    attack does this: `events.Attack` in one result, damage in the roll stage.
  - 5b: Counterspell's window on `SpellCast` has to come before the spell's effects,
    so casts will split `SpellCast` from their effects then.
- **Multi-target spell attacks are scheduled one target at a time.** The cast resolver
  spends the cast and returns one spell-attack intent per target in `Next`. Each target
  is rolled only after the previous target's window closes. Saving-throw spells have no
  interruption point in Phase 5 and keep resolving in one pass.
  - Each beam or ray resolves fully before the next is rolled: roll, attack window,
    damage, damage windows and anything nested in them. This follows the Sage Advice
    ruling. The SRD only says to "make a separate attack roll for each beam".
  - Example: Eldritch Blast at A, then B, cast while concentrating on Bless. If A's
    Hellish Rebuke breaks Bless, beam 2 is rolled without the d4. If Rebuke drops the
    caster, beam 2 never fires.
  - So target order matters, and choosing it is the controller's decision.
  - **Known gap:** targets are fixed when the spell is cast. Choosing a later beam's
    target after seeing earlier beams would need that stage to prompt the controller.
- **Weapon and spell attacks share one roll stage and differ only in their first
  stage.** This resolves open question 4. No field means anything by being nil:

  ```go
  IntentAttack      { AttackerID, DefenderID, Cost, ... }                  // a weapon attack
  IntentSpellAttack { CasterID, TargetID, SpellKey, ClassKey, SlotLevel }  // one beam or ray; internal
  IntentAttackRoll  { AttackerID, DefenderID, Roll roll.Outcome, Damage DamageSpec }

  DamageSpec { Base int; Dice dice.Dice; Type types.DamageType; Tags types.Tags }
  ```

  - `ResolveAttackIntent` spends the cost and rolls with the weapon modifier.
    `ResolveSpellAttackIntent` rolls with the spell attack bonus; the cast already
    paid. Both emit `Targeted` and `events.Attack`, and return `IntentAttackRoll`.
    They share one rolling helper.
  - `DamageSpec` describes the damage on a hit without rolling it. A spell's comes
    from its spec: base and dice for the slot and caster level, its damage type, and
    `AttackSpell`. A weapon's is just `AttackWeapon`; the weapon's `BeforeDamage` hook
    adds its dice when damage is rolled, as now.
  - `ResolveAttackRollIntent` has no weapon or spell branch. It recomputes AC, decides
    hit or miss, and on a hit rolls `Damage` through the damage hooks.
  - `DamageSpec` lives in `intent`, which already imports `dice`.
- **The attack-roll stage is scheduled on every attack, hit or miss.** It re-checks the
  original roll against current defenses, so it stays correct if a future reaction moves the
  outcome either way. The SRD 5.2.1 reactions found so far all act in this window:
  - Shield and Parry raise AC.
  - Cutting Words subtracts from the roll.
  - Uncanny Dodge and Deflect Attacks change the damage. They aren't in Phase 5, but
    the model must leave room for a damage change to reach the attack-roll stage, as
    it leaves room for 5b interruption. The reaction knows the attack's operation ID
    from `events.Attack`, and the attack-roll stage runs nested under that operation.
    So a damage change keyed to the attack's ID can reach it if the attack-roll stage
    can see its parent's ID. That's a later addition to `resolve.Ctx`, not needed now.

  None turns a miss into a hit; Bardic Inspiration can, but the roller decides at roll
  time, so it is an `AfterRoll` hook like Lucky.
- **The roll context travels as data.**
  - `AttackCtx` holds `Roll *roll.Context`. BeforeAttack hooks write the roll context
    directly (the weapon writes `actx.Roll.FlatBonus`). Removed from `AttackCtx`:
    - **Copies of roll state:** `HitBonus` (now `Roll.FlatBonus`), `RollTotal` and
      `RawRoll` (written, never read), `Natural20`.
    - **Derived:** `Hit`.
    - **Never reach the roll, and never set in production:** `Advantage`,
      `Disadvantage`. They were only copied onto `DamageCtx`.
    - **Unused:** `ExtraAttacks`, `ActionID` (operation IDs replace it), and `Data`
      (copied onto `DamageCtx`, never written outside a test).
    - **Kept:** `Attacker`, `Defender`, `Tags`, `Rng`, `Cancel`, `CancelReason`.
  - `roll.Context` splits into the roll's data and its machinery. The data moves into an
    embedded `roll.Outcome`, and `Context` keeps the machinery:

    ```go
    type Outcome struct {
        RollerID types.ActorID
        Type     types.RollType
        Tags     types.Tags
        DC       int

        StatModifier int
        FlatBonus    int
        Advantage    bool
        Disadvantage bool

        RawRoll         int
        Rerolled        bool
        RerolledTrigger string
        BonusDice       []int
        BonusRolled     int
        Total           int
        Rolled          int

        Natural1  bool
        Natural20 bool
        Success   bool
    }

    type Context struct {
        Outcome
        Rng          Rng
        Cancel       bool
        CancelReason string
        BeforeHooks  []BeforeRoll
        ModifyHooks  []ModifyRoll
        AfterHooks   []AfterRoll
    }
    ```

    - Embedded fields are promoted, so `ctx.Total`, `ctx.FlatBonus` and hook code keep
      working. Only struct literals change: `NewContext` (`roll.go:77`) and one test
      file.
    - `rollCtx.Snapshot()` returns a copy of the embedded `Outcome`, deep-copying `Tags`
      (a map) and `BonusDice` (a slice) so it shares nothing with the live context. It
      can't be named `Outcome()`, because Go rejects a method with the same name as the
      embedded field.
    - The type enforces that the copy is read-only. The mutating and reroll methods have
      `*Context` receivers, so an `Outcome` has none of them and can't reach the RNG.
  - `events.Attack` and `IntentAttackRoll` both carry a `roll.Outcome`.
- **The roller decides what a natural roll means.** `roll` reports `Natural1`,
  `Natural20` and `Total`, and sets `Success = Total >= DC` for every roll. It has no
  automatic success or failure. An attack treats a natural 20 as a hit and a natural 1
  as a miss; other rolls apply their own meaning, or none.
- **A controller's cost is its choice; the domain validates it.** This resolves the
  cost half of open question 5.
  - What an attack costs depends on what allows it: the Attack action, a bonus-action
    attack such as the Light property's extra attack, a reaction, or a cast. So the
    controller says which way it is attacking, and the domain decides whether that is
    allowed. The same pattern covers reactions and activations.
  - `ResolveAttackIntent` drops the `Cost <= 0 → CostAction` default and runs
    `rules.AttackEligibility(actor, cost) error`. In Phase 5 only `CostAction` is
    allowed, priced by `rules.AttackActionCost(actor)` (`[Action, Attack]` today;
    Extra Attack later spends only from the open pool). Any other cost is refused with
    a reason. So `IntentAttack{Cost: CostFree}` from a client is refused, not trusted.
  - `ResolveCastIntent` stops trusting `IntentCast.Cost`. It must match the spell's
    casting time from its spec, and zero is rejected. Quickened Spell later adds a
    valid option, priced by the same rule.
  - The AI and the client send `Cost: CostAction` on attacks.
  - Budget events come before `events.Attack`, so the cost is committed before any
    nested window opens.
  - `IntentAttack` drops `BaseDamage`, `DamageType` and `Params`, which nothing sets,
    and `Disadvantage`, which the AI sets but nothing reads. Long-range disadvantage
    belongs in the resolver as a range rule; that is a gap to fill later.
- **The grantor pays.** Internal work is paid for by whatever grants it, so the stage
  that does the work never needs to know who paid.
  - `ResolveReactIntent` always spends the reaction, as its `Negate` branch already
    does. An Opportunity Attack's attack is an `IntentAttack{AttackerID, DefenderID}`
    with no cost (see Step 5's "As built").
  - A cast pays for its beams: `IntentSpellAttack` carries no cost.
  - Step 6's reaction casts (Shield, Hellish Rebuke) are `IntentCast`s with no cost:
    the slot is spent, the action isn't, because the reaction paid.
  - A future Flurry of Blows `Activate` pays the bonus action and Focus Point and
    grants two attacks.
- **Reaction eligibility belongs to the feature.**
  - `rules.CanReact` and `rules.ReactionCtx` are deleted.
  - `hooks.Reaction` gains `CanReact(ctx *ReactionCtx) error` for the feature's own
    conditions. It never checks the reaction budget, which belongs to the actor.
  - `hooks.ReactionCtx` carries the positions, the operation ID and the triggering
    attack's `roll.Outcome`.
  - `ResolveReactIntent` runs only the selected feature.
- **Controllers build the option lists; resolvers validate; the server passes
  through.**
  - The server builds no option lists and interprets no events. At the controller
    boundary it only pins: the acting actor (`endTurnFor`), the reactor and triggering
    event on an `IntentReact`, and controller costs. It also rejects internal intents,
    and an intent of the wrong kind for what it is waiting on: an `IntentReact` while
    waiting in `Act`, or anything but an `IntentReact` while waiting in `React`.
  - Each controller discovers what its actor can do and selects or presents a choice.
    Rules and features decide legality; the controller turns that into a decision. The
    resolvers stay the authority, so an option a client sends anyway is still rejected.
  - **One eligibility check per kind, shared.** The three-layer order is written once,
    in `rules`, so the options and the resolver can't drift apart. `rules` may import
    `hooks`; `hooks` doesn't import `rules`.
    - `rules.ReactionEligibility(reactor, h, rctx) (triggered bool, err error)`:
      `rules.Triggered`, then the reaction budget and any slot cost, then
      `h.CanReact`.
    - `rules.ActivationEligibility(actor, a) error`: `rules.CanPay`, then
      `a.CanActivate`.
    - The controller helpers wrap these with the name, description and `Unavailable`
      text, and leave out reactions whose trigger didn't match.
    - The resolvers find the selected feature on the actor, run the same check, and
      reject the intent if it is untriggered or unavailable. They never build option
      lists or call the controller helpers.
  - **Eligibility checks are side-effect-free.** `CanReact`, `CanActivate`, `Triggered`
    and the two eligibility checks don't spend resources, roll, prompt or change feature
    state. They run on every event for every controller, again during validation, and
    possibly again while an actor waits. Their contexts carry no RNG or prompter: the
    `ActivationCtx` constructor builds one without them, and `ResolveActivateIntent`
    adds them afterwards for `Activate`. `ReactionCtx` has neither.
  - **One option format for both lists.** It replaces `game.ReactionOption` and
    `game.FeatureSnapshot`:

    ```go
    type FeatureOption struct {
        ID          types.FeatureInstanceID
        Name        string
        Description string
        Unavailable string // empty when selectable; otherwise the reason shown
    }
    ```

    It lives in `types` because controllers, `game` and the client all use it.
    `Unavailable` is display text, so the refusals it comes from read as player-facing
    messages.
  - **Options describe, they don't hide.** A player sees an option they can't use and
    why ("can't rage while wearing heavy armor", "no spell slot of level 3 or higher"),
    and the UI doesn't let them pick it. The AI takes the first available option.
  - **Activation options:** `controller.ActivationOptions(turn)` lists every
    activatable the actor has. `Unavailable` is the refusal from
    `rules.ActivationEligibility`.
  - **Reaction options:** `controller.ReactionOptions(turn, ev)` builds the reactor's
    `hooks.ReactionCtx` from the event and state, then runs
    `rules.ReactionEligibility` on each reaction. Its three layers:
    1. **Trigger (from the spec): hide on a mismatch.** A reaction whose trigger doesn't
       match this event for this reactor isn't listed.
    2. **Costs (from the spec): show the reason.** `rules.HasReaction`, plus a usable
       slot when the spec names a spell.
    3. **Feature conditions (`CanReact`): show the reason.**
  - **Triggers are specific, as in the SRD.** `TriggerLeavesReach` (Opportunity Attack:
    a creature you can see leaves your reach), `TriggerHitByAttack` (Shield),
    `TriggerTookDamage` (Hellish Rebuke). A disengaged mover doesn't trigger
    `TriggerLeavesReach`, because Disengage means the move doesn't provoke. Counterspell's
    `TriggerSeesCast` comes with 5b.
    - `hooks.NewReactionCtx` in `hooks/constructors.go` builds a reactor's context from
      an event, the way `NewDamageCtxFromAttack` builds a damage context. `hooks`
      already imports `events`. It can't import `state` or `world`, so it takes a small
      lookup:

      ```go
      type ReactionLookup interface {
          Actor(id types.ActorID) (ReactionActor, bool)
          PosOf(id types.ActorID) (types.Pos, bool)
      }

      func NewReactionCtx(ev events.Event, reactorID types.ActorID, l ReactionLookup) (*ReactionCtx, bool)
      ```

      It returns `false` when the event opens no window for this reactor: an event
      that maps to no trigger, a reactor who is the initiator, or a missing actor or
      position. The controller helper adapts `turn.State`, and `ResolveReactIntent`
      adapts its `Ctx` (`ReactorLookup` and `World.PosOf`).
    - `rules.Triggered(trigger, rctx)` matches a spec's trigger against that context.
      The constructor only maps event fields; deciding whether a trigger matches
      (adjacency before and after, Disengaged, and the hit from Step 5) is the rule.
    - `Triggered` lives in its own file, `rules/triggers.go`. It is only the entry point:
      a switch that hands each trigger to its own unexported function (`leavesReach`,
      `hitByAttack`, `tookDamage`), so no single function grows as triggers are added.
      An unknown trigger doesn't match.
  - **`ReactionSpec` declares the trigger and the cost.** `Trigger` takes the specific
    triggers. An optional `Spell types.SpellKey` lets the generic cost layer check for a
    slot. Spending happens in the resolver the reaction schedules, not in the reaction.
  - **A player is asked only when something is available.** `Controller.React` gets the
    raw event. With no available option it returns at once: the AI emits nothing, and
    the player isn't prompted. Otherwise the player controller sends the full list,
    unavailable options included, to the client through a callback (as `PromptFunc`
    sends prompts), then reads the choice.
  - **The activation list reaches the client the same way.** Before each `NextIntent`,
    the player controller sends its activation options through the callback. The
    snapshot no longer carries `ActivateableFeatures`.
  - **Every option list names its actor.** There can be several player actors, and the
    reactor isn't necessarily the client's current actor.
    - Both events carry `ActorID`.
    - The client keeps activation options per actor, replaces them on each push, and
      shows the current actor's.
    - A new `EventReaction` replaces any pending one, and answering it clears it.
    - Prompts never overlap. The server asks one actor at a time and blocks, and a
      player's choice is read before their reaction runs and opens a nested window. So a
      pending reaction prompt always belongs to the window that sent it, and the server
      needs no window ID. If 5b ever allows prompts to be outstanding at the same time,
      a window ID echoed back by the client would be needed then.
  - **`IntentReact` carries the triggering event** instead of `Trigger`, `ReactorPos`,
    `InitiatorPos`, `InitiatorActorID` and `InitiatorFromPos`. The server pins it.
    `ResolveReactIntent` finds the selected reaction on the reactor, rebuilds the
    context with `hooks.NewReactionCtx`, and runs `rules.ReactionEligibility`.
- **An intent is an instruction to the domain, from any source:** a controller, a
  resolver's `Next`, or `game`'s turn sequencing.
- **Each intent declares its origin and how to pin its actor.** This resolves the
  recognition half of open question 5.

  ```go
  type Intent interface {
      Name() string
      Origin() Origin
      WithActor(id types.ActorID) Intent
  }

  const (
      OriginController Origin = iota + 1 // a controller's action: attack, cast, move, …
      OriginReaction                     // a controller's answer in a reaction window
      OriginGame                         // game's sequencing: IntentStartTurn
      OriginInternal                     // follow-ups: granted attacks, spell attacks, attack rolls
  )
  ```

  - Adding an intent means writing the intent (its name, origin and `WithActor`), its
    resolver and its `Route` case. `game` doesn't change. Because the methods are on
    the interface, an intent that doesn't declare its origin doesn't compile.
  - `WithActor` returns a pinned copy: `IntentAttack` sets `AttackerID`, `IntentCast`
    sets `CasterID`, `IntentReact` sets `ReactorActorID`, and so on. A copy is
    required, not just idiomatic. Intents are plain values with no pointers, so they
    can cross the controller-client boundary, including over a network later.
  - The boundary in `game`:
    - action wait: anything that isn't `OriginController` is rejected; then
      `i = i.WithActor(actor)`;
    - reaction wait: anything that isn't `OriginReaction` is rejected; then
      `i = i.WithActor(reactorID)`, and `Server.react` sets the triggering event on the
      `IntentReact`. That one type-specific line is accepted, because `IntentReact` is
      the only reaction intent.
  - This replaces `endTurnFor`, `rejectedFromAct` and the type switch in
    `Server.react`. Pinning keeps today's behavior: an `IntentEndTurn` naming another
    actor ends only the current actor's turn.
  - Prompt responses are read from their own channel and never routed, so they are
    `OriginController`. Sent as an action, `Route` refuses them as unknown.
  - Every intent implements the methods, including the legacy ones `Route` doesn't
    handle (`IntentEffect`, `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant`,
    `IntentLevelUp`, `IntentDisposeItem`, `IntentGrantItem`, `IntentHeal`). They are
    `OriginInternal`; any found unused when this is built are deleted instead.
- **Effects represent independently managed conditions and their lifetimes. Features
  implement behavior and may own persistent bookkeeping needed by that behavior.**
  - Raging fits this: the Raging effect owns Rage's existence and lifetime. The Raging
    feature checks whether Rage's continuation requirements were met and requests
    expiry with `ExpireEffect`; it doesn't end anything itself.
  - Per-turn state that one feature needs, such as which weapon the Attack action
    used, is that feature's bookkeeping, not an effect. It is kept in the feature's
    `ToParams` so saves keep it.
  - This applies beyond Phase 5; Step 8 moves it into `docs/`.
- **`game` starts turns with `IntentStartTurn`.**
  - `game` is the sequencer, so it decides *when* a turn starts. `StartCombat`,
    `StartExploration` and `AdvanceTurn` apply `IntentStartTurn` through `Apply`.
  - The domain decides *what* starting a turn means. `ResolveStartTurnIntent`
    returns `TurnStarted`, which opens a window like any other decided event.
  - Turn starts happen when the order advances, not when the turn loop starts, so
    loading a save mid-turn doesn't start the turn again.
  - Start-of-turn work that has to roll (death saves, ongoing damage, area spells
    such as Spirit Guardians) belongs in `ResolveStartTurnIntent`. Hooks it asks will
    return that work as intents in `Next`, so each runs as its own operation in order.
    `OnEvent` observers keep returning events only.
- **Operation IDs are separate from trace spans.**
  - `Apply` assigns the ID and passes it on `resolve.Ctx.OperationID`.
  - `ResolveAttackIntent` stamps it on `events.Attack`, the reaction context reads it
    from there, and the operation span's start event carries it.
  - `IntentAttackRoll` carries no ID. It runs as its own operation, nested under the attack.
  - `AttackCtx.ActionID` was meant for this span correlation and is removed.
  - Operations never span a save, because saves happen only at action boundaries, so
    the counter isn't saved.
- **Interrupting an operation (5b) stops everything nested under it that hasn't
  started.** That includes its follow-ups, such as the remaining targets of a countered
  multi-target spell. Work that already ran stays committed. Counterspell against
  Counterspell targets only the identified cast, because each reaction is its own
  operation with its own ID.
  - Counterspell's reaction runs nested inside the cast's `Apply`, so it interrupts an
    ancestor. The call stack can't find an ancestor by ID, so 5b needs explicit
    operation ancestry: the chain of active operation IDs, and an interrupted set that
    `Apply` checks after each window and before each follow-up. This uses operation
    ancestry, not span parentage. Phase 5 doesn't build it.
- **Shield composes with existing defenses.**
  - AC bonuses are added after base or override AC is worked out, so Shield works with
    Unarmored Defense.
  - Shield is a real spell cast as a reaction, costing the reaction and a slot.
  - It changes defenses; it doesn't negate.
- **Cycles are out of scope.** Nothing in the structure stops a follow-up cycle; content
  is trusted not to build one. A guard belongs with a later change that brings in
  timeouts and `context.Context`.
- **Out of scope:**
  - nested reaction UI presentation (nested prompt *routing* is in scope);
  - Magic Missile immunity;
  - the heavy-armor DEX bug in `rules.AC`;
  - Counterspell interruption and slot reservations (5b).

### Open questions

1. ~~**The reaction-to-cast path.**~~ Resolved: see Step 6. A reaction spell is a
   `SpellReaction` feature whose `React` returns an `IntentCast` with no cost; the
   reaction pays. Counterspell in 5b uses the same path with `TriggerSeesCast`.
2. ~~**Slot selection.**~~ Resolved: the player decides. `IntentReact` carries the
   chosen `SlotLevel`; see Step 6.
3. **Shield's +5 and its expiry.** The proposal is a `Shielded` effect that spawns a
   `Shielded` feature. The feature has the `ModifyAC` hook and returns `ExpireEffect`
   from `OnEvent` on its owner's `TurnStarted`, like `Raging` and `Concentrating`. The alternative is a new `Duration`
   value plus a turn-start tick, which touches the `Ticks` defect.
4. ~~**The spell-attack intent shape.**~~ Resolved: see "Weapon and spell attacks share
   one roll stage" in Decisions.
5. ~~**The controller boundary.**~~ Resolved: see "Each intent declares its origin and
   how to pin its actor", "A controller's cost is its choice; the domain validates it"
   and "The grantor pays" in Decisions.
   - **Future design: bonus-action attacks (Light property, Two-Weapon Fighting).**
     Recorded so the Phase 5 shapes leave room for it.
     - The Light property is a rule every character has: after the Attack action
       with a Light weapon, one extra attack as a Bonus Action with a different Light
       weapon, without the ability modifier on its damage unless negative. The Two-Weapon
       Fighting feat (a Fighting Style) only adds that modifier back.
     - A default feature, "Light Weapons", on every actor:
       - bookkeeping: `OnEvent` records the Light weapon used by an
         `events.Attack{Cost: Action}` and clears it on its owner's `TurnEnded`;
       - permission: an `AttackGrant` hook reading that bookkeeping;
       - modification: a damage hook that drops the modifier on that attack.
     - `hooks.AttackGrant` is the permission hook, separate from `BeforeAttack`.
       - A non-action attack is denied unless something grants it. `BeforeAttack`
         proceeds unless something cancels.
       - Option lists need a check with no side effects; `BeforeAttack` changes the
         roll context.
       - `rules.AttackEligibility` asks grant hooks the way `ReactionEligibility` asks
         `CanReact`, so the resolver and a future `controller.AttackOptions` agree.
       - `BeforeAttack` keeps adjusting an allowed attack, and can read `actx.Cost`.
     - The bookkeeping must outlive the attack it enables, because the damage hook
       runs at the roll stage. It clears at turn end; a second extra attack is
       already refused because the bonus action is spent.
     - The Two-Weapon Fighting feat is a damage hook that adds the modifier back.
       Both features recognize the attack from the damage context's `Cost` and
       `Weapon`, not from a tag.
     - Needs, when built: `Weapon` on `IntentAttack`, `AttackCtx`, `events.Attack`
       and the damage context, plus `Cost` on the damage context; an off-hand
       equipment slot; the rolling helper and weapon hooks using the chosen weapon
       instead of `EquippedWeapon()`.
6. **What start-of-turn hooks return (later, with death saves).**
   - `ResolveStartTurnIntent` already calls the starting actor's `OnTurnStart` hooks,
     which return only an error. Nothing implements them yet.
   - The proposed change: `OnTurnStart` returns intents, which the resolver puts in
     `Next`. For example, a `Down` feature returns `IntentDeathSave`, and
     `ResolveDeathSaveIntent` rolls it through the roll pipeline, so Lucky and save
     bonuses apply.
   - The hook context needs the starting actor and their position. Some effects
     belong to another actor or an area (Spirit Guardians, Moonbeam), so every
     relevant hook is asked, not only the starting actor's.
7. **A window before a roll (later, with a `PreRollHook`).**
   - Roll substitution, such as Portent (not in the SRD), is chosen before the d20 is
     rolled. The Phase 5 attack window is on `events.Attack`, after the roll, so it
     can't host this.
   - A roll that can be substituted would split into an "about to roll" event and a
     roll stage, the way attack and attack roll split.
8. **Window answers that cost no reaction.** Portent uses no reaction, but
   `rules.ReactionEligibility` always checks the reaction budget. This needs either a
   cost on `ReactionSpec` or a separate kind of hook.

---

## Step 1 — `roll/roll.go`, `hooks/ctx.go`, `hooks/constructors.go`, `resolve/utils.go`, `feature/weapon.go`: roll context on `AttackCtx` ✅ Done

- `AttackCtx` gains `Roll *roll.Context`. Remove `HitBonus`, `Advantage`,
  `Disadvantage`, `RollTotal`, `Hit`, `RawRoll`, `Natural20`, `ExtraAttacks`, `ActionID`
  and `Data`.
- `rollAttack` builds the roll context before the BeforeAttack hooks. The weapon writes
  `actx.Roll.FlatBonus`.
- `NewDamageCtxFromAttack` reads `Natural20` from `actx.Roll` and drops the
  `Advantage` / `Disadvantage` / `Data` copies.
- Split `roll.Context` into an embedded `roll.Outcome` plus the machinery. Update the
  `NewContext` literal and the test file that builds a `Context` literal.
- Add `roll.Context.Snapshot()`, deep-copying `Tags` and `BonusDice`.
- `rollAttack` treats a natural 20 as a hit and a natural 1 as a miss.

As built:
- `NewAttackCtx` takes the roll context: `NewAttackCtx(attacker, defender, rollCtx, rng)`.
- The weapon calls `actx.Roll.AddFlatBonus(...)`.
- `rollAttack` returns `(actx, hit, err)`, and `ResolveAttackIntent` and
  `handleSpellAttackRoll` branch on `hit`. Step 5 removes that branch when the
  attack-roll stage takes over.
- The trace's `AttackRollEvent` reports `hit` rather than `rollCtx.Success`.
- `roll` and `rules` are unchanged apart from the `Outcome` split and `Snapshot()`.
- `DamageCtx` keeps its `Advantage`, `Disadvantage` and `Data` fields; nothing sets them
  now.
- `testutil`: `StubBeforeAttack` gains `HitBonus`, and `StubModifyAC` overrides AC.

Tests:
- A natural 1 with a high modifier misses, and a natural 20 against a high AC hits
  (`resolve/attack_test.go`).
- The weapon's to-hit bonus still applies (`feature/equipment_test.go`), and a
  BeforeAttack bonus reaches the roll (`resolve/attack_test.go`).
- Changing the live context's `Tags` or `BonusDice` after `Snapshot()` leaves the copy
  unchanged (`roll/roll_test.go`).

## Step 2 — `hooks/interfaces.go`, `hooks/ctx.go`, `rules/rules.go`, `feature/opportunity_attack.go`, `resolve/reaction.go`, `game/server.go`, `controller/ai.go`: reaction eligibility on the feature ✅ Done

- `hooks.Reaction` gains `CanReact`. `hooks.ReactionCtx` gains the positions.
- Move the `TriggerAfterMove` body of `rules.CanReact` into `OpportunityAttack.CanReact`,
  with Disengaged checked on the mover. Delete `rules.CanReact` and `rules.ReactionCtx`.
- `collectReactions` skips an actor that fails `rules.HasReaction`, then offers each
  hook for the trigger that passes `h.CanReact(rctx)`.
- `ResolveReactIntent` finds the hook matching `i.FeatureInstanceID`, checks
  `rules.HasReaction` and then `h.CanReact(rctx)`, and runs only that hook. The AI fills
  `FeatureInstanceID` from the first available option.
- Fix the swapped error messages and the `defer` inside the loop.

As built:
- `hooks.ReactionCtx` gains `Initiator` (a small `hooks.ReactionActor`: identity plus
  `HasEffect`), `ReactorPos` and `InitiatorPos`, so Opportunity Attack can check
  Disengaged on the mover. `rules.Reactor` went with `rules.CanReact`.
- `ResolveReactIntent` returns an error, instead of skipping silently, for an unknown
  feature, a feature whose trigger doesn't match the intent, a spent reaction, and a
  refusing `CanReact`. A reaction's attack runs in its own span through a helper, which
  removes the `defer` from the loop.
- `controller.Controller.React` takes the offered option IDs. The AI picks the first and
  emits nothing when there are none. The player controller ignores them.
- `collectReactions` builds a per-reactor `ReactionCtx` and pins `ReactorActorID`,
  `Trigger` and `InitiatorFromPos` on the player's intent. The client sends none of the
  from-position, so a player's Opportunity Attack used to be checked against (0,0).
- `rules` test `TestCanReact`, which tested `HasReaction`, is renamed
  `TestHasReaction`.

Tests:
- `OpportunityAttack.CanReact` table (`feature/opportunity_attack_test.go`): moving out
  of reach, never adjacent, still adjacent, a disengaged mover, the wrong trigger, and
  no mover.
- `resolve/reaction_test.go`:
  - A disengaged mover provokes no Opportunity Attack; a disengaged reactor still makes
    one.
  - Only the selected reaction runs.
  - A spent reaction, a refusing `CanReact`, a trigger mismatch and an unknown feature
    are rejected.
- `game/reaction_options_test.go`:
  - An actor with two reactions on one trigger is offered both.
  - A refusing reaction is left out of the options.
  - An actor who has used their reaction is not asked.
  - A player's Opportunity Attack, sent as the client sends it, attacks the mover.
- `controller/ai_test.go`: the AI picks the first option, and emits nothing without
  options.

Step 3 replaces this step's server and controller parts: the server's option building,
the `options` parameter on `Controller.React`, and the server filling in the player's
intent. The feature-side `CanReact` and the selected-feature resolver stay.

## Step 3 — `types`, `hooks/ctx.go`, `hooks/constructors.go`, `rules`, `intent/intents.go`, `controller/`, `feature/opportunity_attack.go`, `feature/class/rage.go`, `resolve/reaction.go`, `resolve/activate.go`, `game/server.go`, `game/snapshot.go`, `game/command.go`, `client/`, `ui/tui/`: controllers build the options ✅ Done

The design is the "Controllers build the option lists" decision. It also covers what
was going to be a separate step removing `resolve.CanActivate`: an availability check
isn't intent → events, so it leaves `resolve`.

- **Option format:** add `types.FeatureOption`. Remove `game.ReactionOption` and
  `game.FeatureSnapshot`, and the snapshot's `ActivateableFeatures`.
- **Triggers:**
  - Replace `TriggerAfterMove`, `TriggerAfterAttack` and `TriggerAfterDamage` with
    `TriggerLeavesReach`, `TriggerHitByAttack` and `TriggerTookDamage`.
  - Add `hooks.NewReactionCtx` and `hooks.ReactionLookup` in `hooks/constructors.go`,
    taking over `reactionCtxFor`'s mapping from `game/server.go`.
  - Add `rules/triggers.go`: `Triggered` as the entry point, with one unexported
    function per trigger (`leavesReach`, `hitByAttack`, `tookDamage`).
  - `TriggerHitByAttack` matches any attack on the reactor until Step 5 puts the roll on
    `events.Attack`. Then it also needs the roll to hit the reactor's current AC.
- **Spec:** `ReactionSpec` gains an optional `Spell types.SpellKey`.
- **Opportunity Attack** declares `TriggerLeavesReach`. Its `CanReact` loses the
  adjacency and Disengaged checks, which move into the trigger.
- **Readable refusals:** a reason-returning form of `rules.CanPay` and
  `rules.HasReaction` for the cost layer. Rage's and Opportunity Attack's refusals become
  player-facing text.
- **Shared eligibility:** add `rules.ReactionEligibility` and
  `rules.ActivationEligibility`. Doc comments on them, on `rules.Triggered`, and on
  `hooks.Reaction.CanReact` and `hooks.Activatable.CanActivate` state the side-effect-free
  rule.
- **Activation:**
  - Delete `resolve.CanActivate`.
  - The unexported `activationCtx` becomes a `hooks` constructor that sets no RNG or
    prompter. `ResolveActivateIntent` adds them before `Activate`.
  - `ResolveActivateIntent` finds the selected feature and runs
    `rules.ActivationEligibility`.
- **Controller helpers:** add `controller.ActivationOptions` and
  `controller.ReactionOptions`, shared by the AI and the player. They wrap the `rules`
  checks with names, descriptions and `Unavailable` text. The resolvers call the
  `rules` checks directly, never these helpers.
- **`Controller.React(ctx, turn, ev)`** takes the raw event and drops the `options`
  parameter.
  - The AI picks the first available reaction.
  - The player controller sends the list through a callback and returns at once when
    nothing is available.
  - The player controller's `Act` sends its activation options before each
    `NextIntent`.
- **`IntentReact`** carries the triggering event. `ResolveReactIntent` finds the
  selected reaction, rebuilds the context with `hooks.NewReactionCtx`, and runs
  `rules.ReactionEligibility`.
- **Server:**
  - `collectReactions` becomes a loop that offers each applied event to every
    controller in turn order. It pins the returned `IntentReact`'s reactor and event,
    then routes it.
  - The server rejects an `IntentReact` arriving while it waits in `Act`, and any other
    intent arriving while it waits in `React`.
  - The server wires the options callback the way it wires `PromptFunc`.
    `EventReaction` carries `ActorID` and `[]types.FeatureOption`.
  - A new event carries `ActorID` and the activation options.
- **Client and TUI:**
  - They keep activation options per actor from that event instead of the snapshot,
    replace them on each push, and show the current actor's.
  - A new `EventReaction` replaces any pending one, and answering it clears it.
  - Unavailable options are shown with their reason and can't be selected.

Tests:
- `hooks.NewReactionCtx`:
  - `Move`, `Attack` and `DealDamage` each map to their trigger, initiator and
    positions;
  - an unmapped event, the initiator as reactor, and a missing actor or position return
    `false`.
- Triggers: a move out of reach matches `TriggerLeavesReach`. A move that stays in
  reach, starts out of reach, or is made by a disengaged mover doesn't.
- `controller.ReactionOptions`:
  - a mismatched trigger is hidden;
  - a spent reaction, a missing slot and a refusing `CanReact` are listed with their
    reason.
- `controller.ActivationOptions` lists Rage in heavy armor, and Rage with the Bonus
  Action spent, with their reasons.
- The player is prompted only when an option is available, and the prompt includes the
  unavailable options. The AI emits nothing without an available option.
- `ResolveReactIntent` and `ResolveActivateIntent` reject an unavailable, untriggered or
  unknown feature.
- For the same state, a feature the options list as available is accepted by the
  resolver, and one listed as unavailable is rejected with the same reason.
- A player's Opportunity Attack sent as the client sends it (feature only) attacks the
  mover, because the server pins the event.
- An `IntentReact` sent while the server waits in `Act` is rejected, and so is an
  action sent while it waits in `React`.
- With two player actors, each actor's activation options and reaction prompt carry
  that actor's ID. The client shows the current actor's latest options, and an
  unavailable option can't be selected.

As built:
- `hooks.ReactionCtx` drops `Trigger` and carries the `Event` instead.
  `NewReactionCtx` doesn't label a trigger. Each trigger function in
  `rules/triggers.go` checks the event type itself (`leavesReach` needs a `Move`,
  `hitByAttack` an `Attack` on the reactor, `tookDamage` a `DealDamage` on the
  reactor).
- `ReactionEligibility` takes a `rules.Caster` (budget and spell slots), and
  `resolve.Reactor` gains `SpellSlotsRemaining`. A cantrip (level 0) needs no slot.
- `hooks.Activator` (an `ActivationActor` with its turn budget) is the
  `NewActivationCtx` argument. `rules.Activator` adds `HasAnyEffect` for the cost
  check.
- `rules.PayError` is the reason-returning form, and `CanPay` wraps it. The reasons
  are "can't act right now", "no action left this turn", "bonus action already used
  this turn", "reaction already used" and "no attacks left this turn".
- `types.FeatureOption.Available()` and `controller.FirstAvailable` are small helpers
  for the AI and the player controller.
- `PlayerController` gains `ActionsFunc` and `ReactionFunc`, which the server wires next
  to `PromptFunc`. Without them set, the controller still reads its input.
- The server's `collectReactions` became `offerReactions(ev)`. `isReaction` drops an
  `IntentReact` sent while the server waits in `Act`; the turn loop then asks again.
- Opportunity Attack's `React` no longer checks the trigger, because eligibility
  guarantees it. Its description typo ("a mover than leaves") is fixed.
- Rage's refusals read as reasons ("already raging", "can't rage while wearing heavy
  armor", "no uses remaining"). The other activatables keep their messages.
- Client: `FeatureItem` wraps `types.FeatureOption` and shows "Unavailable: <reason>".
  `Frame.ReactionActorID` replaces `ReactionTrigger`, and the client sends a reaction
  answer for that actor rather than the current one. Activation options are stored
  per actor and applied to each frame.
- Removed tests:
  - the `reactionCtxFor` tests;
  - the `collectReactions` lookup tests, now covered by the `NewReactionCtx` tests;
  - the snapshot activation test, which became an `ActivationOptions` test.

Test files: `hooks/reaction_ctx_test.go`, `rules/triggers_test.go`,
`controller/options_test.go`, `resolve/reaction_test.go`,
`resolve/options_agree_test.go`, `game/reaction_options_test.go`,
`game/snapshot_test.go`, `client/client_test.go`.

## Step 4 — `resolve/route.go`, `resolve/resolve.go`, all resolvers, `resolve/reaction.go`, `state/reduce.go`, `game/apply.go`, `game/game.go`, `game/server.go`, `resolve/helpers_test.go`: `Result`, operations and spans ✅ Done

- `Route` returns `(Result, error)`. Every resolver returns a `Result`; most return no
  `Next`. A resolver that fails returns no events; `ResolveCastIntent` stops returning
  partial events with its error.
- `resolve.Ctx` gains `OperationID`. `resolveCtx` takes the sink and the operation ID.
  `state.Reduce` becomes `(*State).Reduce(ctx ReduceCtx, e)`, with the sink on the ctx.
- Resolvers stop calling `BeginSpan` and emit their start events (`NewAttackEvent`,
  `NewCastEvent`, `NewReactedEvent`) as ordinary events.
- `ResolveReactIntent` returns the reaction's intents in `Next` instead of calling
  `ResolveAttackIntent`. `ReactionResult.AttackIntent` feeds `Next`.
- `game.Apply` becomes the operation driver described in Decisions and returns
  `([]events.Event, error)`.
  - `g.reduce` drains reducer follow-ups, emits the `ActorDied` trace, and returns
    everything it applied.
  - `processEvents` is removed. Step 3's `collectReactions` loop becomes `g.react`,
    which `Server` injects into `Game`. It takes the operation span, an actor and the
    event, and returns the pinned intent instead of routing it.
  - Nested prompts and reaction choices route to the right actor.
- `runCombatTurn` and `runExplorationTurn` open the turn span, call `Apply` with it, and
  scan the events `Apply` returns. On an error they log it and apply nothing more. Combat
  starts only after the operation finishes.
- Reject internal intents from `Act` and `React`, and pin controller costs (open
  question 5).
- The `resolve/helpers_test.go` driver gets the same loop, with windows scripted per test.

Tests:
- Behavior without follow-ups is unchanged.
- Follow-ups run after their parent's windows, in order.
- A nested operation finishes before the next sibling.
- Every `Apply` call, whether a follow-up or a reaction, gets its own operation ID and a
  span nested under the operation that produced it.
- The span tree for an attack with a reaction is: turn → attack operation → (reaction,
  attack roll).
- A later reactor's options reflect the state an earlier reaction left, and a reactor
  who used their reaction in a nested window isn't offered another.
- A failed resolve applies none of its events.
- A failed reaction leaves its parent running, and a failed follow-up leaves its
  siblings running.
- Reducer follow-ups appear in the events `Apply` returns, finish before the window, and
  open no window of their own.
- An internal intent from a controller is rejected, and a controller-set cost is
  ignored.

As built:
- **Moved to Step 5:** the controller boundary (open question 5), with its test. No
  internal intent exists until `IntentAttackRoll`, and the `Cost <= 0 → CostAction`
  default that makes a controller cost matter goes in Step 5. Q5 was later resolved
  with `Origin()` and `WithActor()` on intents, and with costs as a validated choice
  rather than pinned.
- **Tested in Step 5:** "follow-ups run after their parent's windows". No resolver
  returns both events and follow-ups until `ResolveAttackIntent` returns
  `IntentAttackRoll`. `Apply` already reduces and windows every event before the first
  follow-up. The span-tree test runs move → reaction → attack until the attack-roll
  stage exists.
- `types.OperationID` is a `uint64`. `Game` counts operations in a field; nothing saves
  it.
- `Game.react` is a `game.ReactFunc` field that `NewServer` sets to `Server.react`.
  Without a server (most game tests) no window opens. `Server.react` builds the
  `ControllerCtx` with the operation span, calls `Controller.React`, drops anything but
  an `IntentReact` and a declined (`InvalidFeatureInstanceID`) answer, and pins the
  reactor and the event.
- `Game.Apply(sink, intent)` replaces `Game.Apply(events)`. `export_test.go` gives
  tests `ApplyEvents(evs...)` for setting up state.
- Turns start with `IntentStartTurn` (see Decisions).
  - `StartCombat`, `StartExploration` and `AdvanceTurn` call `g.startTurn`, which
    applies it under `g.sink` as a root operation.
  - `ResolveStartTurnIntent` calls the actor's `OnTurnStart` hooks and returns
    `TurnStarted`.
  - A failing `OnTurnStart` or `OnTurnEnd` hook is logged in the operation span and
    never stops the turn from starting or ending. Before this, a failing `OnTurnEnd`
    discarded the end of turn.
  - `resolve.TurnEnder` and `TurnEnderLookup` became `TurnActor` and
    `TurnActorLookup`, used by both turn resolvers.
  - The turn loop's `rejectedFromAct` drops an `IntentStartTurn` sent from `Act`, as
    it drops an `IntentReact`; Step 5's controller boundary replaces it.
  - The `Intent` doc says an intent may come from any source.
- On a resolver error `Apply` emits an error event in the operation span and closes it
  with the error in its fields. The turn loop also emits a `RouteError` for its own
  operation, as before, so the player sees it.
- `Server.act` is the shared action step of both turn loops: read the action, reject a
  reaction, pin the end turn, `Apply` under the turn span. `Server.beginTurn` opens the
  turn span.
- `Game.Route` stays as the resolve-without-applying entry point, returns a `Result`,
  and is used only by tests.
- `ResolveCastIntent` wraps an unexported `resolveCast` and returns an empty `Result`
  on any error. `ResolveEndTurnIntent` does the same when an `OnTurnEnd` hook errors.
- `ResolveReactIntent` emits `NewReactedEvent` once the reaction has run (not when it
  cancels).
- `state.ReduceCtx` holds only `Sink` for now. `reduceEvent` and the six reducers that
  log take it; the others are unchanged. `state.State.Sink` stays for the AI
  controller's traces. State tests reduce with `reduceCtx(s)`, which traces to
  `s.Sink`.
- The resolve test driver is `drive(s, ctx, i, w window)`. `route` drives with no
  windows, and `eventsOf` unwraps a `Result` for tests that check a resolver's events
  without applying them.
- The server's `processEvents` tests were removed. The reaction window tests
  (`TestWindow_*`) and the save-during-reaction test now open their window by applying
  the mover's `IntentMove`.
- An Opportunity Attack still fails "out of actions/attacks" for a reactor who has used
  their action. That is the Step 5 cost fix.

Test files: `game/operation_test.go`, `game/reaction_options_test.go`,
`game/server_test.go`, `resolve/reaction_test.go`, `resolve/helpers_test.go`,
`resolve/turn_test.go`.

## Step 5 — `resolve/attack.go`, `resolve/utils.go`, `resolve/spell.go`, `resolve/reaction.go`, `events/combat.go`, `intent/intents.go`, `rules/triggers.go`, `rules/rules.go`, `game/apply.go`, `game/server.go`, `controller/ai.go`, `client/`: attack → attack roll, validated costs, controller boundary ✅ Done

- `Apply` reduces all of a result's events, then opens their windows in order (see "A
  result's events are simultaneous").
- `rules.TurnActor` gains `IsDead()`, and `PayError` refuses a dead actor (see "An actor
  at 0 HP can't act or react").
- `ResolveAttackIntent` validates and spends `intent.Cost`.
  - It emits the budget events, then `Targeted`, then
    `events.Attack{OperationID: ctx.OperationID, Roll: rollCtx.Snapshot()}`.
  - It returns `IntentAttackRoll{AttackerID, DefenderID, Roll, Damage}` in `Next`.
  - Remove the cost default; validate the cost with `rules.AttackEligibility`. The AI
    and the client send `CostAction`.
  - `AttackCtx` and `events.Attack` carry the attack's `Cost`.
  - `IntentAttack` drops `BaseDamage`, `DamageType`, `Params` and `Disadvantage`.
- `IntentGrantedAttack{AttackerID, DefenderID}` (internal) rolls through the same helper
  and spends nothing. `ResolveReactIntent` spends the reaction, and Opportunity Attack
  returns an `IntentGrantedAttack`. `hooks.ReactionResult.AttackIntent` becomes `Next`.
- `ResolveCastIntent` validates `IntentCast.Cost` against the spec's casting time.
- `ResolveAttackRollIntent`:
  - The name says what it resolves. `ResolveAttackIntent` can't know whether the attack
    hits, because a reaction can still change the roll or the AC, and "hit" would be
    ambiguous between weapon and spell attacks. This stage resolves the attack roll for
    both.
  1. Look both actors up again. Stop with an empty result if the defender is gone or
     dead; the attacker need only be present.
  2. Recompute AC.
  3. Decide against the current AC without rerolling: a natural 20 hits, a natural 1
     misses, otherwise `Total >= ac`.
  4. Only on a hit, run `OnHit`, roll damage, run the damage hooks and the concentration
     check.
- `ResolveCastIntent` with an attack-roll spell spends the cast and returns one
  `IntentSpellAttack` per target in `Next`. `handleSpellAttackRoll` is removed.
  - Its damage-from-spec code becomes the function that builds a spell's
    `DamageSpec`.
  - `ResolveSpellAttackIntent` stops with an empty result if the caster or target is
    gone or dead.
- `hitByAttack` in `rules/triggers.go` also requires the roll on `events.Attack` to hit
  the reactor's current AC, so Shield isn't offered against a miss.
- From Step 4: the controller boundary.
  - `intent.Intent` gains `Origin()` and `WithActor()`, and every intent implements
    them.
  - `game` checks the origin per wait and pins the actor with `WithActor`.
  - This replaces `endTurnFor`, `rejectedFromAct` and the type switch in
    `Server.react`.

Tests:
- A hit deals damage; a miss returns no damage events.
- No damage dice are rolled before the window.
- A defender killed in the window takes no damage.
- An Opportunity Attack works for a reactor who has already used their action and
  attacks this turn, and it spends only the reaction.
- A multi-target spell rolls each target after the previous target's window.
- A caster killed inside one beam's subtree fires no later beams; the beam already
  resolved stands.
- An attacker killed after their attack is made still lands it. A defender killed
  before the roll stage takes no damage.
- `Apply` reduces all of a result's events before opening any window: a defender hit by
  two Magic Missile darts reacts only after both land.
- `PayError` refuses a dead actor for action, bonus action, reaction and attack costs.
- Three Magic Missile darts at B, with dart 2 killing B: B is never asked to react, and
  a forced `IntentReact` from B is rejected.
- `TriggerHitByAttack` matches a hit and not a miss.
- From Step 4: follow-ups run after their parent's windows (the attack-roll stage runs
  after the `events.Attack` window), and the span tree for an attack with a reaction is
  turn → attack operation → (reaction, attack roll).
- From Step 4: an intent of the wrong origin is rejected in each wait. That covers
  `IntentStartTurn`, `IntentGrantedAttack`, `IntentSpellAttack` and `IntentAttackRoll`
  from `Act`, and anything but `IntentReact` from `React`. A controller intent naming
  another actor is pinned to the acting actor.
- An `IntentAttack` with a cost no rule allows (reaction, free, or bonus action) is
  refused with a reason. An `IntentCast` whose cost doesn't match the spell's casting
  time is refused.
- An Opportunity Attack spends the reaction exactly once.

As built:
- **Costs are slices the controller names; no granted-attack intent.** This replaces
  `rules.AttackEligibility`, `rules.AttackActionCost` and `IntentGrantedAttack` above.
  - `IntentAttack.Cost` and `IntentCast.Cost` are `[]types.ActionCost`. The Attack
    action is `[CostAction, CostAttack]`; a later Extra Attack swing would send
    `[CostAttack]`.
  - `ResolveAttackIntent` runs `rules.PayError` on each cost and spends each, in
    order. An attack with no cost spends nothing: Opportunity Attack returns
    `IntentAttack{AttackerID, DefenderID}` and the reaction pays.
  - `Server.act` refuses an `IntentAttack` with no cost or containing `CostFree`; only
    the domain schedules a free attack. Any other cost goes to the resolver, since an
    attack need not be an action.
  - A cast's cost must be exactly `[spec.Cost]` (an unset spec cost means action).
  - `events.Attack.Cost` and `AttackCtx.Cost` are slices too, nil for spell attacks.
  - Open until grant rules land: `PayError` passes `CostMovement`, and the action
    and attack pools aren't linked, so `[CostAttack]` alone is an attack without the
    action.
- **The roller decides the hit; `rules` has no hit rule or second AC function.**
  - `rollAttack` runs the defender's `ModifyAC` hooks, sets `DC` from `rules.AC`, and
    after the roll sets `Success` to the hit: a natural 20 hits, a natural 1 misses,
    otherwise `Total >= DC`.
  - `hitByAttack` reads `rctx.Roll.Success`. The window opens straight after the
    attack's result, so that is the reactor's AC when it is asked.
  - The roll stage runs the `ModifyAC` hooks again, since a reaction such as Shield may
    have raised the AC, and applies the same rule against the new AC. Both checks stay
    in `resolve`.
  - `rules.AC` keeps taking `Equipper`.
- **Rules.** `rules.Activator`, `resolve.Activator` and `resolve.Reactor` gain
  `IsDead()` for `PayError`.
- **Reaction context.** `ReactionCtx` gains `OperationID` and `Roll`, which
  `NewReactionCtx` maps from `events.Attack`. `hooks.ReactionActor` is unchanged.
- **`roll.Outcome` moved to `types.RollOutcome`.** `roll.Context` embeds it, so the
  embedded field is `RollOutcome`. `events` imports only `types` again, and `intent`
  no longer imports `roll`. Earlier steps' references to `roll.Outcome` mean this type.
- **`events.Attack` can't be compared with `==`.** It carries a `types.RollOutcome`,
  whose `Tags` is a map, so comparing it as an `events.Event` panics. No production
  code compares events; tests use `reflect.DeepEqual`.
- **Stage hand-off.**
  - Tags that `BeforeAttack` hooks set travel to the roll stage in `DamageSpec.Tags`.
  - `OnHit` gets an `AttackCtx` rebuilt from the `Outcome`. Its `Cost` is unset,
    because `IntentAttackRoll` doesn't carry the cost. That is a gap if a hit hook ever
    needs the cost.
  - The roll stage logs the hit or miss against the AC it decides with.
  - The roll stage is an error if the attacker is missing, and empty if the defender
    is gone or dead.
- **Casts.**
  - A spec with no `Cost` is cast with an action.
  - An attack-roll spell's cast emits no `Targeted`, because the spell attack stage
    emits it with the roll.
  - Half damage on a save for attack-roll spells was dropped, since no spell has both.
  - `handleDirectDamage` builds its damage from the same `spellDamage` as the spell
    attack.
- **Deleted as unused:**
  - `IntentDamage`, `IntentCapabilities`, `IntentFeatureGrant`, `IntentDisposeItem` and
    `IntentGrantItem`;
  - the `ActivationResult` fields that carried them;
  - every `ReactionResult` field except `Next`, `Negate` and `Cancel`.
- **Small changes.**
  - `IntentPromptResponse.WithActor` returns the intent unchanged.
  - The AI's long-range branch only differed by `Disadvantage`, so it merged into one
    in-range attack.
- **Tests.**
  - The resolve test driver `drive` reduces a result's events together, as `Apply`
    does.
  - `testutil`'s mock actor has 0 HP by default, so it is dead. The rules tests give
    it HP.

## Step 6 — `rules/rules.go`, `specs/spell/`, `feature/effects/`, `feature/`, `resolve/spell.go`, `resolve/reaction.go`, `intent/intents.go`, `hooks/ctx.go`, `controller/`: Shield ✅ Done

- **AC bonus order.** `rules.AC` adds `Bonus` after base or override AC. Today it
  returns `actx.AC` early, so Unarmored Defense, which sets the override, would drop
  Shield's +5.
- **Shield's spec.** Level 1, `Cost: CostReaction`, self-targeted, `Effect:
  EffectShielded`. `SpellSpec` gains `ReactionTrigger`; Shield declares
  `TriggerHitByAttack`.
- **The `Shielded` effect spawns the `Shielded` feature** (open question 3), in
  `feature/effects/` like `Raging` and `Concentrating`. The effect modifies nothing;
  the feature has the `ModifyAC` hook (+5 `Bonus`) and returns `ExpireEffect` from
  `OnEvent` on its owner's `TurnStarted`.
- **Casts apply their effect.** The `spec.Effect` stub in `ResolveCastIntent` emits
  `events.ApplyEffect` on the target (the caster, for Shield), as `activate.go` does.
- **Reaction spells.** `hooks.Reaction` has one `ReactionSpec`, so each reaction spell
  is its own feature: `SpellReaction{spell}`, granted to every actor, like OA, for each
  spell whose spec declares a `ReactionTrigger`, and offered only when prepared.
  - Its `ReactionSpec` carries the trigger and `Spell`, so `ReactionEligibility`
    already reports "no spell slot" through `slotError`.
  - Its `React` returns `IntentCast{CasterID: reactor, TargetIDs: [reactor], SpellKey,
    ClassKey, SlotLevel: ctx.SlotLevel}` in `Next`, with no cost. The reaction paid.
- **A cast with no cost has been paid.** `castCost` treats an empty cost as already
  paid, as attacks do; otherwise the cost must still be `[spec.Cost]`. The slot is
  spent either way.
- **The player picks the slot level and the class.**
  - `IntentReact` gains `ClassKey` and `SlotLevel`. `ResolveReactIntent` copies them
    into `ReactionCtx`.
  - The AI picks the first class with the spell prepared and the lowest available slot.
  - The cast resolver's existing slot check refuses a level with no slot left.

The +5 lands before the hit is decided: the Shield cast runs in the attack's window,
and the attack-roll stage runs `ModifyAC` again after it.

Tests:
- Shield turns a hit into a miss without rerolling the attack.
- The hit stands when the total ≥ AC+5, on a natural 20, or when Shield is declined.
- When Shield prevents the hit, no prompt fires from the prevented damage or
  concentration work. A Lucky prompt on the attack roll itself is still allowed.
- The +5 applies to later attacks until the defender's next turn, then expires.
- Shield works against an Opportunity Attack (a nested window).
- Shield works with Unarmored Defense.
- The window opens once per attack.
- A Shield cast spends the reaction once and a slot of the chosen level, and never
  the action.
- Shield's option shows "no spell slot" when the caster has none.

As built:
- **Everyone gets it, like OA.** The actor factory gives every actor one
  `SpellReaction{spell}` per registered spell with a `ReactionTrigger`, skipping any it
  already has. `SpellReaction` carries no class. `ReactionEligibility` (now taking
  `rules.Reactor`: `Caster` plus `PreparedSpells`) treats a spell that isn't prepared
  in any class as not triggered, so it isn't offered; then "no spell slot" as before.
  Preparing a spell later needs no grant.
- **The chooser picks the class and the slot.** `IntentReact` and `ReactionCtx` gain
  `ClassKey` beside `SlotLevel`; `SpellReaction.React` casts with both.
  `types.FeatureOption` gains `Spell` and `Classes` (sorted classes with it prepared).
  `Client.React(featureID, classKey, slotLevel)` sends the player's choice; in the
  TUI's reaction picker, Enter on a spell opens a slot picker, then a class picker when
  several classes have it prepared. The AI takes the first class and its lowest slot
  (`lowestSlot` in `controller/ai.go`).
- **`SpellReaction`** targets the reactor for a self-targeted spell, and otherwise the
  actor that triggered the reaction.
- **Shield's spec** has `Duration: DurationIndefinite`, as Rage's effect does, so the
  end-of-turn tick doesn't remove it; the `Shielded` feature's `OnEvent` ends it.
- **Cast effects.** A target that made its saving throw gets no effect.
- **Tests:** one end-to-end test, `game/shield_test.go`: a player Wiz answers Gob's
  hit through the server with Shield, and the attack-roll stage misses on the same
  roll. Unit tests cover the pieces: `Shielded` (+5, expiry on its owner's turn),
  `SpellReaction` (spec, cast as chosen), `rules` (`AC` bonus after override),
  `resolve` (`AppliesEffect`, `NoCost`, `UsesCurrentAC`), and `controller`
  (unprepared spell hidden, `Classes`, the AI's class and slot).
- **Test scope.** `game` keeps three end-to-end sequencing tests: Shield through the
  server, Magic Missile's darts landing before any window, and operation nesting and
  depth-first order. The server's refusal and pinning are unit tests in
  `server_test.go`. Everything else is tested at the unit level.

## Step 7 — remove `Negate` ✅ Done

Delete `events.Negate`, `ReactionResult.Negate` / `NegateReason`, the `Negate` branch in
`ResolveReactIntent`, and `TestResolveReactIntent_Negate`.

## Step 8 — docs ✅ Done

- `README.md`:
  - Invariant 1's resolve signature.
  - The event payload rule (line 306): data such as `types.RollOutcome` is allowed;
    interfaces and mutable objects such as `roll.Context` are not.
  - Lines 309, 315 and 495-503 (the reaction-window description).
  - Line 372: controllers build option lists with reasons, `rules.CanReact` is gone,
    and the resolver is the authority.
  - The glossary ("Event — fact" becomes an instruction).
- `pkg-resolve.md:39` and `pkg-testutil.md:173`.
- `pkg-resolve.md`: remove the `CanActivate` section (`:106`) and its mentions at `:22`
  and `:101`, and describe `ResolveReactIntent` and `ResolveActivateIntent` finding the
  selected feature and running the `rules` eligibility check.
- `pkg-game.md`:
  - `Apply` as the driver, its error rules and returned events, and turn and operation
    spans.
  - `g.react` as a passthrough, and the server's pinning-only role, including rejecting
    the wrong kind of intent for each wait (`:48`, `:73`, `:75`).
  - `ActorID` on `EventReaction` and the activation options event.
  - Remove the `ActivateableFeatures` note (`:83`); the list comes from the player
    controller.
- `pkg-controller.md`: `ActivationOptions`, `ReactionOptions`, `React` taking the
  event, and the options callback.
- `pkg-client-ui.md` (`:32`, `:53`, `:87`): `types.FeatureOption`, the activation
  options event, options kept per actor and replaced on each push, the pending reaction
  cleared on answer, and unavailable options shown with their reason.
- `pkg-rules-targeting.md:71`: replace `CanReact` with `Triggered`, the two eligibility
  checks and the side-effect-free rule, and the readable cost refusals.
- `pkg-types.md:63`: the specific triggers and `FeatureOption`.
- `pkg-hooks.md`: the `AttackCtx` and `Reaction` changes, `ReactionSpec.Spell`,
  `NewReactionCtx` and `ReactionLookup`, `types.RollOutcome`, the `ActivationCtx`
  constructor, and the `CanActivate` note (`:144`).
- `pkg-trace.md`: the span tree.
- `v3-foundations.md`:
  - The Decisions wording on continuations and windows.
  - The roadmap's `TriggerAfterAttack` phrase.
  - Narrow the Lucky exit criterion as in Step 6.
  - Mark Phase 5 done.
- `v3-phase3-test-factories.md:52` (`resolve.Continue`).

---

## Critical Files

| Step | File | Change |
|---|---|---|
| 1 | `hooks/ctx.go`, `hooks/constructors.go`, `roll/roll.go` | `AttackCtx.Roll`; `roll.Outcome` embedded in `Context`; `Snapshot()` |
| 1 | `resolve/utils.go`, `feature/weapon.go` | roll context built first; natural 1 misses |
| 2 | `hooks/interfaces.go`, `feature/opportunity_attack.go`, `rules/rules.go` | `Reaction.CanReact`; delete `rules.CanReact` |
| 2 | `resolve/reaction.go`, `game/server.go`, `controller/ai.go` | `HasReaction` then `h.CanReact`; selected feature only |
| 3 | `types`, `hooks/ctx.go`, `hooks/constructors.go` | `FeatureOption`; specific triggers; `ReactionSpec.Spell`; `NewReactionCtx`, `ReactionLookup`; `ActivationCtx` constructor without RNG or prompter |
| 3 | `rules`, `rules/triggers.go` | `Triggered` entry point with one unexported func per trigger; `ReactionEligibility`, `ActivationEligibility`; readable cost refusals; side-effect-free doc comments |
| 3 | `controller/` | `ActivationOptions`, `ReactionOptions`; `React(ctx, turn, ev)`; options callback |
| 3 | `intent/intents.go`, `resolve/reaction.go`, `resolve/activate.go` | `IntentReact` carries the event; accept only listed, available features; delete `resolve.CanActivate` |
| 3 | `game/server.go`, `game/snapshot.go`, `game/command.go`, `client/`, `ui/tui/` | server only offers events and pins; options event; snapshot drops `ActivateableFeatures` |
| 4 | `resolve/route.go`, `resolve/resolve.go`, all resolvers | `Result{Events, Next}`; `Ctx.OperationID`; no `BeginSpan` |
| 4 | `game/apply.go`, `game/game.go` | `Apply` drives operations and spans, returns applied events and error; `resolveCtx(sink, opID)` |
| 4 | `game/server.go` | turn spans; `g.react` (the controller boundary moved to 5) |
| 4 | `state/reduce.go` | `(*State).Reduce(ctx ReduceCtx, e)`; `ReduceCtx{Sink}` |
| 4 | `resolve/helpers_test.go` | driver loop |
| 5 | `resolve/attack.go`, `resolve/spell.go`, `resolve/reaction.go`, `events/combat.go`, `intent/intents.go`, `rules/triggers.go`, `rules/rules.go`, `game/apply.go`, `game/server.go` | attack-roll stage; validated costs and the grantor pays; per-target spell attacks; `hitByAttack` checks the hit; simultaneous results; dead actors can't act; `Origin()` and `WithActor()` boundary |
| 6 | `rules/rules.go`, `specs/spell/`, `feature/effects/`, `feature/` | AC bonus order; Shield spec with `ReactionTrigger`; `Shielded`; `SpellReaction` |
| 6 | `resolve/spell.go`, `resolve/reaction.go`, `intent/intents.go`, `hooks/ctx.go`, `controller/` | cast applies `spec.Effect`; empty cost is paid; `SlotLevel` on `IntentReact` and `ReactionCtx` |
| 7 | `events/turn.go`, `hooks/ctx.go` | remove `Negate` |

## Verification

- `make test` passes after every step.
- `make build` compiles clean.
- Manual smoke test:
  1. A Wizard with Shield prepared is attacked by a goblin. Shield is offered only to
     the Wizard.
  2. Accepting it turns a hit with total < AC+5 into a miss with no damage, and the next
     attack before the Wizard's turn also faces AC+5.
  3. Moving the Wizard away from an adjacent goblin provokes an Opportunity Attack that
     Shield can answer.
  4. A Wizard with no slots left is still shown Shield when hit, greyed out with "no
     spell slot", and can't pick it.
  5. A Barbarian in heavy armor sees Rage greyed out with its reason.
