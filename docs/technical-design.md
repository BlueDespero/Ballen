# Ballen — Technical Design

How Ballen is built. The [game design document](game-design-document.md) says **what** the game is and
why; this document says **how** the code delivers it. When the two disagree, the game design document
wins and this file is updated.

## Engine and platforms

- Godot 4.7, statically typed GDScript, GL Compatibility renderer.
- Browser (web export) first, then Android and iOS. Mouse and touch input.
- Landscape, 1280 × 720 base resolution that scales (stretch mode `canvas_items`, aspect `expand`). Portrait layout for phones comes later.
- Game screen layout: the board in the main area, the player's side at the bottom and the AI's at the top, row labels on the board edge; balls wait below and above the board; one rules panel on the right with the AI's rules on top (with Guess) and the player's below (secret rule highlighted); skip pips by each player's rules; the colour picker beside the player's ball.

## Architecture

Game logic is kept apart from the scenes, so the AI, the legal-cell highlights and a future server
all run the same code.

| Layer | Holds | Notes |
| --- | --- | --- |
| Game model (`model/`) | Board, turn order, colour picks, skips, guesses, move history | Plain `RefCounted` classes, no scene nodes; `Match` is a passive state machine |
| Rules engine (`rules/`) | Templates, parts (selectors, filters, conditions, combiners), evaluation | Pure functions over a placement context; rules and templates loaded from `rules/data/*.json` |
| AI (`ai/`) | Placement, colour picks, deduction, guessing | Receives a public view only; Easy, Normal and Hard |
| Scenes / UI | Match scene (`main_game.tscn`), match setup screen (`gui/match_setup_screen.tscn`), board (`gui/board_view.gd`), waiting balls and drag (`gui/ball_view.gd`), tap to place (`BoardView.cell_pressed`), colour picker, rules panel (`gui/rules_panel.tscn`), match-end screen (`gui/match_end_overlay.tscn`), menus | Show the model and send player actions; never decide legality themselves |
| Autoloads | `EventBus` (global signals), `Constants` (colour table), `Settings` (player settings, `user://settings.cfg`) | Turn state lives in `Match`, not in an autoload |
| Online (later) | Both secret rules; checks every move | Server-authoritative; clients never receive the opponent's secret rule |

### Key decisions

- The dragged ball (`gui/ball_view.gd`) asks the match whether the cell under it is legal
  (`Match.is_legal`) instead of checking rules itself; the glow shows `Match.legal_cells()`. A tap on a
  cell (`BoardView.cell_pressed`, press and release on the same cell) places there too, if the match
  says it is legal: the ball flies to it. Dragging was unreliable on some touch screens, and tap-tap
  moves are what chess apps default to.
- One colour means "act here": `BoardView.GLOW_COLOUR` (gold). The shared cue `Attention`
  (`gui/attention.gd`) outlines the one control to use now; one per screen, so only one control wears
  it. Every "act here" cue (the outline, the legal cells, the colour picker's rings, the lit Live
  button) pulses twice when it lights up (`Attention.pulse`), then holds still: the start of motion
  catches the eye, endless pulsing becomes noise. Reduced motion holds them still from the start.
  Red stays for errors, losses and skips.
- One-time hints (`CoachMark`, `gui/coach_mark.gd`) teach what a player only learns by doing. `hint_for(view,
  settings)` picks at most one for the view; the scene places it beside what it explains. Each goes for good
  once the player acts (`Settings.mark_hint_seen`, saved under `[hints]`), never by a Next button.
- The custom-script fallback gets a fresh base script when it is first needed (the old
  half-written `rules/baserule.gd` stub was deleted).
- The match never acts on its own. A driver (the scene, the AI-vs-AI harness, a test) asks
  `Match.awaiting_players()`, gets a `Command` from that player's `Controller`
  (`await controller.decide(match.public_view(player))`) and hands it to `Match.submit()`, which
  rejects any command illegal for the phase or the player. Human and AI share the `Controller`
  interface. `MatchDriver` runs that loop for the scene, waiting a random 0.5–1.5 s (seeded RNG,
  injected wait) before each AI action; the player's `HumanController` waits until the scene hands
  it the command from a drop or a colour button.
- A guess is a command like any other (`Command.guess(rule_id)`, naming a rule of the opponent's deck).
  The match accepts it only in the current player's guess windows, the `PLACE` phase (before placing)
  and the `PICK_COLOUR` phase (after placing or skipping, until the colour pick); `PublicView.can_guess()`
  tells a controller when its window is open. A right guess wins and a wrong one loses at once, and
  history records the guesser, the named rule and whether it was right. In the scene the player
  selects one of the AI's rules and taps Guess (`gui/guess_button.gd`); a `StakesCard`
  (`gui/stakes_card.gd`) over the AI's half of the rules panel names the rule, says "Right: you win.
  Wrong: you lose." and what the player's own ✗ marks leave (never the match, so it leaks nothing), and
  only its Guess button guesses. Its safe button (Keep playing) sits where Guess was, so a reflexive
  second tap keeps playing. With the Hold to guess setting, Guess is held for about a second instead
  (no card), and a hold that ends early says to keep holding.
- The placement that fills the board starts the `FORCED_GUESS` phase instead of a colour pick. The
  match awaits the placer first: they may still pull the trigger with `Command.guess`, or make their
  forced guess (`Command.forced_guess(rule_id)`); then it awaits the opponent's. A forced guess is
  sealed: the match keeps it privately, so no `PublicView` and no history shows it until both are in
  (`PublicView.awaiting_players` and `forced_guess_due()` show only whose guess is due). Then history
  records both as guesses, the placer's first, and the match ends with `FORCED_GUESSES`: exactly one
  right wins, otherwise a draw. In the scene the player selects a rule and taps Seal (the stakes
  card confirms it; with Hold to guess, holds it), a second button beside Guess on a full board; while the player who filled it may still pull the trigger,
  Guess stays beside Seal, and the placer's opponent gets only Seal.
- The AI gets a `PublicView`: a snapshot copied for one viewer, without the opponent's secret rule or
  legal cells and with no reference back to the match ([ADR 0002](adr/0002-public-view-is-a-snapshot.md)).
  A test compares views from matches that differ only in the opponent's secret rule. Once the match is
  over, the view reveals both secret rules (`revealed_secret_rules`, empty while the match runs).
- The match-end screen (`gui/match_end_overlay.tscn`) shows what `MatchEndSummary.from_view()` makes
  of the player's finished view: win, lose or draw, how the match ended (a guess, a third skip or both
  forced guesses, read from the result and the guesses at the end of the history) and both secret
  rules. The rules panel marks the AI's secret rule. Rematch goes back to the match setup screen on the
  same decks at the same level; Main menu returns to `main.tscn`.
- A match can start from a `MatchPosition` (board, turn, colour, skip counts, history), and every
  random choice goes through an injected, seedable `RandomNumberGenerator`.
- Past positions are rebuilt from a position's history: `MatchPosition.before(index)` is the position
  just before a placement or skip (the AI's deduction judges each event on it), `after_turn(n)` the
  position right after turn n's placement or skip, with that event last in its history. The match
  scene's history view (◀ Live ▶ under the board, or ← →) steps through `after_turn` boards of the
  player's view, ringing that turn's ball or showing its skipped ball at its owner's side. It only
  shows: the glow and dragging pause. Only the player's own actions return to the live board (pressing
  their ball, a colour pick, Guess or Seal, Live, or stepping past the latest turn); the colour picker,
  Guess and Seal keep following the live match meanwhile. When the AI plays on while a past board is on
  show, nothing animates: the board stays and Live lights up (with a short pulse) until the player returns (the
  match ending returns at once, for the match-end screen). New history events are shown by one run of
  the scene's event loop at a time, so the history view never opens mid-animation. Which turn is on
  show, the stepping and the past turn's status text live in `HistoryBrowser` (`gui/history_browser.gd`,
  unit-tested on a match's `PublicView`); `HistoryNav` only draws the buttons.
- The match setup screen (`gui/match_setup_screen.tscn`) comes before every match: the player picks
  a deck (`DeckStore`: the starter deck first, then the saved decks) and the AI level
  (`AILevel`: Easy, Normal, Hard, all three built), taps one rule
  of the deck to make it secret (or Pick for me taps a random Simple one), and presses Start, which
  names the pick. The card opens with the goal and the stakes, and numbers its three steps. Beside the
  rules, `RulePreview` (`gui/rule_preview.gd`) shows a fixed mid-match position with the tapped rule's
  legal cells glowing (`RuleChecker.legal_cells`) and the rest darkened, so the pick is not blind. The
  act-here cue sits on the rules until one is picked, then on Start. The AI's deck is drawn when the
  screen opens, and the rules panel beside the screen shows it and the picked deck while the player
  chooses (the AI's secret rule stays hidden); the coin toss is then shown over the board.
- `MatchSetup.against_ai(deck, ai_deck, level, rng)` is what comes before a single-player match: the
  picked deck, the AI's deck of 5 distinct rules drawn from the built ones (`Deck.draw`) and the level
  (a level not built yet is refused). `MatchSetup.start(secret_rule)` then draws the AI's secret rule
  from its deck and creates the match, whose coin toss picks the first player. The setup keeps both
  decks and the level: `MatchSetup.rematch(secret_rule)` starts the next match on them, with the
  player's new secret rule, a new random secret rule drawn from the AI's deck and no coin toss: whoever
  went second last time goes first (`Match.create` takes an optional first player), so rows are
  numbered from that player's side. A rematch shows the setup screen with the deck and level locked.

### Saved decks

`DeckStore` (`model/deck_store.gd`) keeps the player's named decks in `user://decks.json` (the path
is injectable for tests; on the web export Godot keeps `user://` in the browser's IndexedDB). A deck
is stored as its 5 rule ids, in the order the decks were saved; the rules themselves stay data in the
`RuleBook`, which turns the ids back into rules on load:

```json
{ "decks": [ { "name": "Mixed", "rules": ["R02", "R04", "R06", "R07", "R09"] } ] }
```

- The starter deck (`DeckStore.STARTER_DECK_NAME`, `STARTER_DECK_IDS`) is built in, never in the file:
  `names()` always lists it first, then the saved decks; `is_read_only(name)` is true only for it.
- `deck(name)` (a new `Deck` of the book's rules), `save(name, deck)` (replaces a deck of the same
  name), `rename(old, new)` (keeps the deck's place), `replace(old, new, deck)` (a rename and a save in
  one write) and `delete(name)`. Each change writes the file at once and returns false, changing
  nothing, if it can't. `save` refuses the starter deck's name; `rename`, `replace` and `delete` refuse
  the starter deck and unknown names, and `rename` and `replace` a blank or taken name.
- `name_problem(name, own_name = "")`: why a deck can't take a name ("Name the deck", "A deck named X
  already exists"; a deck may keep `own_name`), or "". The screens show it as a hint.
- On load, a deck with no name, the starter deck's name, a name already used, an unknown rule id, a
  repeated rule or not exactly 5 rules is skipped with an error; a file that isn't JSON or has the
  wrong shape loads as no decks. `save` refuses the same decks, so the file only ever holds decks that
  load.

### Deck builder

The Decks screen (`gui/menus/decks_screen.tscn`, opened by the main menu's Decks button) lists every
deck of the `DeckStore` with its rule ids and tier dots. A saved deck has Edit, Rename and Delete (a
confirm first); the read-only starter deck has only Copy. The deck editor
(`gui/menus/deck_editor.tscn`) opens over the screen and emits `closed(saved)` on Save or Cancel.

The editor's logic is `DeckDraft` (`model/deck_draft.gd`), so the screen only draws it:

- A name and up to `Deck.SIZE` distinct rule ids in pick order. `DeckDraft.new()` is a new deck;
  `DeckDraft.editing(store, name)` edits a saved deck and may keep its name;
  `DeckDraft.copy_of(store, name)` is a new deck named "<name> copy" (or "<name> copy 2", …).
- `toggle(rule_id)` picks or drops a rule and returns false, changing nothing, for a pick past 5 (the
  editor flashes its counter); `count()`, `has()`, `rule_ids()`.
- `problem(store)`: the hint line and what disables Save: "Pick 5 rules (3 picked)" first, then the
  store's `name_problem`; "" when the draft can be saved.
- `to_deck(book)`; `save_to(store, book)` saves a new deck, or replaces the edited deck in place (one
  write, so a failed save keeps it as it was). Names are saved without leading or trailing spaces.
- Each rule's tier (`Rule.tier`: `simple`, `intermediate` or `hardcore`, from `rules.json`) shows as a
  badge or dot (`TierBadge`: Simple green, Intermediate amber, Hardcore red); the editor's chips show
  one tier at a time.

### Languages

The game is in English and Polish. Only what the player sees is translated; code, comments, docs and
harness output stay English.

- `Settings.language` (`en` or `pl`, saved under `[general]`) sets `TranslationServer`'s locale. It is
  English by default, whatever the system's language. The Settings screen has a Language row; the main
  menu's corner button switches with one press.
- `locale/pl.po` (registered in `project.godot`) is keyed on the English text, so a missing entry shows
  in English. Scene texts, labels, buttons and tooltips translate on their own (auto-translate) and
  follow a language switch at once. A sentence built in code is passed through `tr()` whole, one
  string per speaker ("you placed %s", "the AI placed %s"), so Polish can order and inflect it; static
  functions use `TranslationServer.translate()`. A colour inside a sentence goes through
  `BallColour.word()`, context `ball` (Polish colour words agree with "kula").
- Rule texts translate by their English text from `rules.json`. Deck names are the player's own and
  are never translated (`auto_translate_mode` disabled), nor are language names.
- New player-facing text needs a `pl.po` entry: `test/test_translations.gd` checks every scene text,
  rule and built-in name has one, and that each translation keeps its `%s`/`%d` blanks in order.
  Tests run in English (`test/pre_run_hook.gd`).

## Rules engine

Every rule is plain data built from shared parts. A new rule needs no code; a new mechanic is one new
part (plus, if needed, a new context field) and leaves existing rules untouched.

### Parts

| Part | Answers | Examples |
| --- | --- | --- |
| Selector | Which cells or balls to look at? | Neighbours (4 or 8), row, column, diagonals, whole board, your last ball, opponent's last ball |
| Filter | Which of those count? | Same colour as this ball, a fixed colour, mine / opponent's, empty / occupied |
| Condition | What must be true? | Count = 0, ≤ N, ≥ N, more A than B, exists / none |
| Combiner | How do conditions join? | AND, OR, NOT, IF … THEN |
| Context | What a rule may know | Board, target cell, ball colour, ball owner, move history, turn number, skips |

Example: "Never next to the same colour" = neighbours + same colour + count = 0.

Some rules judge groups of cells rather than single cells. A group selector yields several groups and a
group condition judges them (`rules/group_parts.gd`). Example: "Never complete a line of 3" = the lines
through the target (one per direction: horizontal, vertical, both diagonals) + no group of 3 or more.

Built so far:

| Kind | Parts |
| --- | --- |
| Selector | `target`; `neighbours` (8, diagonals included); `same_axis` (the whole row); `whole_board`; `other_cells` (the board without the `of` cells); `within_distance` (n king moves) |
| Filter | `in_zone` (the edge); `with_parity` (even or odd row); `same_colour`; `of_colour` (a fixed colour); `next_colour` (yellow → blue → red → green); `any_ball`; `opponent_ball`; `my_last_ball`; `opponent_last_ball`; `empty` |
| Condition | `count_at_most`; `count_at_least`; `no_more_than` (no more cells in one selection than in another) |
| Combiner | `all` (with an empty list it always passes: the permissive rule tests use); `any` |
| Group selector, condition | `lines_through` (the unbroken same-colour stretch through a ball, per direction); `no_group_of` |
| Filter, row comparison | `in_row_relative` (row numbered higher or lower than every reference cell, e.g. your last ball; with no reference cell every cell is kept) |
| Time and game state | Combiner `if_then` ("then" applies only while "if" holds); conditions `own_turn_parity`, `own_turn_at_most` (the holder's own turn count, 1 on their first turn), `skips_at_least` (both players' skips); filters `in_rows` (row numbers from–to), `my_ball` (the holder's balls) |

Filters read the board after the placement. Rows are numbered 1–6 from the first player's side
(`Board.row_number`). In template ids and blanks a row or column is an `axis` (only rows are built);
"line" means only a line of one colour, as in the [glossary](../GLOSSARY.md).
Distances count king moves (`Board.distance`), so neighbours are 1 apart. A "must touch" rule
(template `must_touch`) passes when a ball of its kind is on a neighbour of the target or when no such
ball is anywhere else on the board: with nothing to touch it allows every cell.

### Data format

A rule is a **template plus the values in its blanks**, with an id and its hand-written player text.
Built-in and player-made rules share one JSON-ready format (`rules/data/rules.json`):

```json
{ "id": "R04", "text": "Never on the edge", "template": "not_on_zone", "values": { "zone": "edge" }, "tier": "intermediate" }
```

`tier` (`simple`, `intermediate` or `hardcore`) mirrors the rules library's Tier column and is optional
(test rules leave it out); any other value is rejected like a bad blank value.

A template is data too ([ADR 0001](adr/0001-rule-templates-are-data.md), `rules/data/templates.json`):
its blanks with their allowed values, and a tree of parts. Each node names a part and gives its
arguments; `"$zone"` is filled with the rule's value for the blank `zone`:

```json
"not_on_zone": {
	"blanks": { "zone": ["edge"] },
	"tree": { "part": "count_at_most", "n": 0,
		"of": { "part": "in_zone", "zone": "$zone", "of": { "part": "target" } } }
}
```

Part implementations live in `rules/parts.gd`. The JSON files are not Godot resources, so an export
preset must include `*.json` in its non-resource filter.

The catalogue of planned rules lives in [rules-library.md](rules-library.md).

### Evaluation

- A rule is a pure function: `(context) -> bool` (pass / fail). No side effects, no scene access.
  The context is the board as it would be after the placement, the target cell, the ball's colour,
  the rule's holder and the position before the placement (first player, history, skips, turn).
- `RuleChecker` answers whether a cell is legal for a rule, colour and holder, and lists the legal
  cells (`legal_cells`, or `legal_mask` as a 36-bit cell mask).
- **Compiled form (ADR 0003).** `RuleChecker` answers from the rule's compiled form, not by walking the tree
  for each cell.
  - When a `Rule` is built, `RuleCompiler` (`rules/rule_compiler.gd`) turns its tree into conditions over
    the board's cell masks (`Board.occupied_mask`, `colour_mask`, `owner_mask`; tables in `CellMasks`). These
    give the legal cells for every target at once.
  - The Parts interpreter (`RuleChecker.interpreted_legal_mask`) is the reference, and the fallback for a
    tree the compiler doesn't support.
  - `test_rule_compiler.gd` holds the two equal for every built-in rule and for test trees covering every
    part.
  - Cost per check: about 17 µs on desktop and 33 µs in Chrome, against 370 µs and 590 µs interpreted.
- The same evaluation drives the legal-cell highlights, skip detection, the AI and, later, the server.
- A rule that doesn't fit the parts gets its own script (fallback), still with the same signature.

### Strictness check

Used for player-made rules (later release) and to tune built-in ones: simulate the rule on many random
boards and record the share of placements it forbids. Accept rules that forbid roughly 20–60%
(thresholds set in playtesting). Store the measured value in the rules library.

`StrictnessCheck` (`harness/strictness_check.gd`) does it; `harness/run_strictness.gd` prints one row per
built rule (command in `CLAUDE.md`):

- **Random positions** (`random_positions(count, seed)`, one seeded RNG): a coin toss picks the first
  player, then turns are played until the board holds a random number of balls, uniform from 0 to 35.
  Each turn starts with a colour pick of a random colour by the other player; the player then skips
  (chance `SKIP_CHANCE`, 5%, never a third time) or places that colour on a random empty cell. So every
  position is one a match could reach, with owners, last balls, turn numbers and skip counts in its
  history for the history, time and game-state rules. The position ends at the start of a turn: the
  current player is the holder and places the last picked colour.
- **Share forbidden** of one position: empty cells the rule forbids its holder ÷ empty cells.
- **Strictness**: the average share over the positions, each position weighing the same; the same
  positions are used for every rule. **No legal cell**: the share of positions where the rule forbids
  every empty cell (its holder would skip).
- 2000 boards take about 3 minutes; seeds 1 and 2 agree within about 1 point per rule.
- The average hides how a rule forbids: a colour-gated rule such as R06 forbids everything or nothing
  (strictness = no-legal-cell share), so it scores low here and is harsh in play.

### Rule tiers

AI-vs-AI runs measure how much each rule restricts its holder (skip rate, legal cells per turn, win rate as the secret rule). The results rank each rule Simple, Intermediate or Hardcore, stored in the rules library's Tier column.

**Method (provisional, #17).** Run the harness on at least 1000 matches (2000 at seed 1 gives each rule
about 180 holdings, so a win rate is good to about ±4 points) and the strictness check on 2000 boards.
The tier comes from the harness; strictness is a cross-check.

| Tier | Provisional threshold |
| --- | --- |
| Simple | win rate as the secret rule ≥ 55% and skip rate < 5% |
| Hardcore | win rate as the secret rule < 33% or skip rate ≥ 10% |
| Intermediate | everything else |

Why these numbers:

- Win rate as the secret rule is the headline: it folds in both ways a rule hurts its holder, by
  skipping (R06, R15, R16) and by being easy to read (R17 skips on under 8% of turns, but every placement
  touches the next colour in the cycle, so the opponent rules the other rules out fast). In the 2000-match run the rules fall into
  three clusters with clear gaps: 61–74% (10 rules), 38–52% (6) and 4–28% (6). The thresholds sit in the
  gaps, so a few points of noise don't move a rule.
- Skip rate is a guard: a rule its holder skips under on 10% or more of turns is Hardcore whatever its
  win rate (each skip is a step to losing and a clue), and a Simple rule should almost never skip.
- Strictness agrees at the ends: every Simple rule forbids at most about 31% of cells; the two rules
  above the 60% band (R07, R11) are not Simple. It does not separate Intermediate from Simple well, since
  loose colour-gated rules (R02, R05, R10) score low but are read quickly through colour picks.
- Re-measure when the AI changes: the win rates depend on how the AI picks colours and deduces.
- **Re-measured with the M3 Normal** (2000 matches, seed 1): 8 rules moved. R01 and R11 rose to
  Intermediate (35.4%, 34.5%), and R10 to Simple (59.4%). R03 and R04 fell to Hardcore (26.9%, 22.5%): the
  belief reads an always-on position rule fast. R14, R20 and R21 fell to Intermediate (50.5%, 53.2%, 36.2%). The
  new Normal's mirror matches are races (58% of them end on a wrong guess), so the clusters are less clean than
  before: 7.0–32.5% (5 rules), 34.5–53.2% (8), 57.9–88.3% (9), with R14 and R20 a few points under the 55%
  line. Playtests should confirm the borderline ones.

## AI opponent

How the AI works as built, with its parameters, measurements and debugging recipes, is in
[ai-internals.md](ai-internals.md). The AI's design (belief updating, colour picks as information probes, when to
guess, hiding, difficulty levels, compute budget) is in [ai-decision-theory-research.md](ai-decision-theory-research.md)
and summarised in the README's "How the AI thinks".

### As built (Easy, Normal and Hard)

Three levels (`AIController.for_level`); the table describes Normal's pieces, Hard's are below, and
[ai-internals.md](ai-internals.md) has Easy's (`easy_model()`, a fixed 0.95 guess threshold, `LooseColourPick`,
`AnyLegalPlacement`). `AIController` (`ai/ai_controller.gd`) is a `Controller`: it gets a `PublicView`,
returns a `Command`, and makes every random choice through an injected, seedable RNG.
`AIController.for_level(level, rng)` builds a level's AI from the pieces below (the match scene and the
harness use it); `normal_model()` is Normal's model of the player.

| Piece | Does | Notes |
| --- | --- | --- |
| `Deduction` (`ai/deduction.gd`) | The opponent's rules not yet ruled out (`candidates(view)`), in deck order | Hard elimination: a placement rules out the rules it breaks, a skip the rules that would have allowed a cell in that colour. Each event is judged on the position just before it (`MatchPosition.before`), so rules that read rows, the last ball or the board see what the match saw. Stateless: recomputed from the view's history on every call, so nothing to reset on a rematch |
| `Belief` (`ai/belief.gd`) | A probability for each of the opponent's rules | The hard half is `Deduction`'s (a ruled-out rule never returns); the soft half adds temper × log P(cell \| rule) per placement from an `OpponentModel`. Kept through a match and updated with new history only; a history that doesn't continue the one seen (new match, rematch) starts afresh. Built `about_viewer`, the same reasoning on the AI's own rules: its exposure, what an opponent reading it the same way could believe |
| `OpponentModel` (`ai/opponent_model.gd`), `HiderModel` (`ai/hider_model.gd`) | How the AI expects the player to choose among legal cells | Uniform (the size principle), or a hider weighting a cell e^(β·k) for k deck rules allowing it, with a lapse ε spread evenly and a temper on the evidence. Normal: β 1, ε 0.2, temper 0.4, which keeps its confidence honest in AI-vs-AI play (a rule held 70% likely is right about 70% of the time; untempered it was right about half the time) |
| `GuessPolicy` (`ai/guess_policy.gd`), `DangerGuessPolicy` (`ai/danger_guess_policy.gd`) | When to guess, and which rule | Names the belief's top rule once its probability reaches `threshold(view, exposure)`; a ruled-out rule is never named. The base policy's threshold is fixed (1: only when one rule is left; INF: never). Normal's slides from 0.95 to 0.35 with danger: how far its exposure has risen above 1 in 5 toward 0.95, or full danger one skip from losing. Asked whenever `view.can_guess()`: at the start of its turn, after placing or skipping, and as the placer on a full board. Over 200 seeded matches against an AI that guesses only when certain, Normal wins about 65% |
| `InformationColourPick` (`ai/information_colour_pick.gd`) | The colour the opponent places next (Normal's) | Highest expected information gain about the opponent's rule from their next turn in that colour, under the belief and its model (tempered as the belief is), plus a skip bonus of 0.5 / 1 / 20 bits at 0 / 1 / 2 opponent skips; ties at random. Its base class `ColourPickStrategy` scores the expected number of remaining rules ruled out, all equally likely |
| `HidingPlacement` (`ai/hiding_placement.gd`) | Where to place its own ball (Normal's) | Among its legal cells, those that satisfy the most of its own rules the opponent can still believe (its exposure), then the one leaving the most room for its next ball in the worst colour; ties at random. Its base `PlacementStrategy` counts all 5 rules |
| Forced guess (`AIController`) | Its sealed guess on a full board | The belief's top rule, ties at random |

The thinking pause: after an AI decides, `MatchDriver` waits `controller.pause_seconds(rng)` before the command
lands. The AI's grows with how close the decision was: 0.5–2.5 s for a colour pick (runner-up close to the best) or a
placement (routine), up to 5 s when it weighed a guess near its threshold, ±0.15 s. Tests and the harness play AIs
with no pause.

### Hard

Hard plays the rest of the match out to judge its two biggest choices: Monte Carlo playouts, not yet a full tree
search.

- **`Playouts`** (`ai/playouts.gd`) plays a match on from the AI's view (`Match.resume`). It draws the opponent's
  secret rule from a belief tempered to 0.1 (the usual one is overconfident against a hider). The opponent plays as
  Normal, and the AI as its own one-step pieces (`AIController.hard_without_search`: `ValueGuessPolicy`,
  `SoftmaxColourPick`, `ExposurePlacement`).
- **`RolloutGuessPolicy`** guesses when 2p − 1 beats the average result of 32 playouts in which it doesn't guess now.
- **`RolloutPlacement`** plays out the 4 best hiding cells (`ExposurePlacement`'s ranking) 8 times each on shared
  seeds, and places on the best.
- **Result:** Hard beats Normal 639–358, 3 draws, over 1000 seeded matches (64.1%; gate 60%), with the noise margin
  (`NOISE_MARGIN`, 1.5 standard errors); 613–385 (61.4%) without it.
- **Thinking in steps:** a decision takes about 2 s in Chrome. `Controller.thinks_in_steps()` makes `MatchDriver`
  call `think_step(view, deadline)` once a frame (12 ms slices) until the command is ready. The playout policies
  carry on where they stopped, with the same random draws, so a seeded match plays the same. In the scene a
  decision thinks for at most 2.5 s; the harness sets no limit. Its pause leaves out the time it thought.
- **Not built:** thinking on the player's turn (pondering), and a full tree search over colour picks too.

A level is a choice of objects: `AIController.new(rng, guess_policy, colour_pick, model, placement)` takes them and
`for_level` chooses them.

## AI-vs-AI harness

A headless script that plays matches between two AIs and prints balance numbers; it seeds the rule
tiers and, later, tunes randomisation and difficulty. From the repo root, after an import
(`godot --headless --path . --import`):

```powershell
godot --headless --path . -s harness/run_harness.gd -- --matches 100 --seed 1
```

| Class (`harness/`) | Does |
| --- | --- |
| `Harness` | `play(book, seed, levels)`: one match between two AIs of these levels (default Normal and Normal), each with a deck drawn at random from the built rules (`Deck.draw`) and a random secret rule; the coin toss picks the first player. `run(book, n, seed, levels)` plays n matches, match i seeded `match_seed(seed, i)`, so any match can be replayed alone, the levels' seats swapped every other match |
| `MatchRecord` | What a match leaves: each player's secret rule (read from their own view), first player, result, turns played (placements and skips), skips and AI level per player |
| `HarnessStats` | The numbers over finished matches, and `summary()`, the text the script prints |
| `run_harness.gd` | Command-line entry (`extends SceneTree`): parses `--matches` and `--seed` (defaults 100 and 1), `--levels` and `--gate` |
| `StrictnessCheck`, `run_strictness.gd` | The strictness check and its command-line entry (`--boards`, `--seed`; defaults 2000 and 1); see "Strictness check" |

- The summary: matches finished out of matches played; first player's wins, losses and draws; how
  matches ended (right guess, wrong guess, third skip, forced guesses); average turns per match; and per
  secret rule, how often it was held, its holders' skip rate, win rate and wins / losses / draws.
- `Harness.play_out` is its own synchronous loop, not `MatchDriver`: no pauses, no signals, no awaits.
- Levels: `--levels a,b` (built levels by title) pits two AI levels, swapping their seats every other match;
  `MatchRecord.levels` keeps which level played each seat, and `HarnessStats.level_wins` / `level_win_share`
  (over decided matches) feed a "Level wins" summary line. `--gate s` fails the run unless the first level's share
  reaches s. CI smoke-runs each pairing; `ai-gates.yml` runs the gates (1000 matches) nightly.
- Unfinished-match guard: the loop gives up on a match if an AI returns no command, the match rejects
  a command, or the match runs past `Harness.MAX_COMMANDS` (500) commands. A given-up match counts as
  played but not finished, and the script exits with code 1 if any match didn't finish (or an argument
  is bad), 0 otherwise.
- Same seed, same output. 100 matches take about 40 s (about 0.4 s a match).

## Tests

GUT tests in `test/`, one folder per code folder, run headless (the command is in `CLAUDE.md`). They test
through the public seams only: the match (commands in; phase, result, history and `PublicView` out),
`RuleChecker` (rule data, position, holder and colour in; legal or not, legal cells out), the AI
(`PublicView` in, `Command` out), the harness, and scene-free helpers such as `MatchSetup` and
`MatchEndSummary`. Every RNG is seeded. `test/helpers/fixtures.gd` builds rule books, decks and
matches, including permissive rules written as data.

CI (`.github/workflows/ci.yml`) runs the suite, a short harness and the Playwright web tests on an exported web
build for every pull request and every push to `master`; on `master` it then pushes that tested build to itch.io
with butler.

## Web build

The first release is the web export on itch.io. Commands and CI settings are in `CLAUDE.md` ("Web tests", "CI");
what the build reaches and ships is in [release-audit.md](release-audit.md).

- **Preset:** "Web" in `export_presets.cfg`, exporting to `build/web/index.html` (gitignored). The `nothreads`
  template (thread support off), so the host needs no cross-origin isolation headers (no SharedArrayBuffer).
  Canvas resize policy adaptive, PWA off. The exclude filter keeps tests, harness, GUT, docs, `web-test/` and
  `.claude/` out of the pack; the include filter adds `assets/fonts/OFL.txt` for the Licences card.
- **Version:** `config/version` in `project.godot` (0.3.0), shown in the main menu's corner. CI's deploy stamps it
  `0.3.0+<short sha>` so a build on itch can be traced to its commit.
- **Storage:** `user://` (settings, saved decks) lives in the browser's IndexedDB.
- **Web-related autoloads:**
  - `WebMarkers` prints `[ballen] …` console lines on scene changes and key events (web builds only) for the
    tests, as the canvas has no DOM to inspect. Some measure whether players understand the game, for
    playtests to compare before and after a change: `secret_rule rule=R08 seconds=12.3 picked_for_me=false`
    (Start on the setup screen), `guess by=player turn=5 right=false` and `guess_blocked` (Guess pressed
    before selecting a rule). They stay in the browser console; nothing is sent anywhere.
  - `RotateHint` covers the screen with "Rotate your device" and takes input while the screen is taller than
    wide (`RotateHint.should_show(size)`), in every build, until the portrait layout exists. The phone and tablet
    apps lock to landscape either way round (`display/window/handheld/orientation`), so there it only shows in a
    window that is still tall, such as split screen.
  - `SymbolFont` adds the bundled Noto Sans Symbols as a fallback of the default font: the web has no system fonts
    for the rule texts' arrows.
- **Touch:** every tap target is at least 44 px at 1280×720; small glyphs (✗, ◀ ▶) are drawn, not typed.
- **Web tests:** Playwright in `web-test/` plays the export in Desktop Chrome, Pixel 7 and iPhone 15 (WebKit) in
  landscape with touch, and Desktop Firefox: it loads with WebGL2 and no console errors, a match starts, a ball
  can be dragged (mouse; touch through CDP on Chromium, script-made touch events on WebKit) or placed by a tap
  on a glowing cell, portrait shows the
  rotate hint, and a saved deck survives a reload. Clicks use the run-ballen skill's layout coordinates.

## Daily duel

- Seed a deterministic RNG from the UTC date (e.g. `hash("ballen-daily-" + date)`) for the AI's deck, its secret rule, its colour choices and who starts, so every player faces the same opponent.
- The AI's own choices during the duel draw from that seeded RNG; the player's moves do not change the seed.
- One attempt per day and the streak are stored locally for the first release.

## Open technical questions

- [x] Board representation: 64-bit bitmasks (36 cells) for speed in Hard's search. Rules compile to cell masks
  (ADR 0003).
- [x] Threads on the web export need cross-origin isolation: the web build uses the `nothreads` template (see Web
  build).
- [x] Save format and location for decks: rule ids in `user://decks.json` (see Saved decks).
