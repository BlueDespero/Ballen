# Handoff: where the work stands

A note for a new session (or a person) picking up the AI-levels work (milestone 3, #73). Read CLAUDE.md first, then
this, then [ai-internals.md](../ai-internals.md) for how the AI works as built. Last updated December 2026.

## Where things stand

- **PR #95** (merged December 2026) holds:
  - Hard, built and playable;
  - rules compiled to cell bit masks (ADR 0003), about 50 times faster than in November;
  - Hard's playouts and its thinking spread over frames in the scene;
  - the rule tiers re-measured;
  - [ai-theory-explained.md](../ai-theory-explained.md), the theory guide for non-specialists.
- **PR #93** (merged) rebuilt Normal on a Bayesian belief and added Easy, the harness level runs and the nightly AI
  gates.
- All three levels (Easy, Normal, Hard) can be played from match setup.
- The issue tracker was tidied in December 2026: finished issues are closed with a note naming their PR, so the
  open list is what's left. #73 stays open for the open items below.

## Decisions

These were made with the project owner and should not be changed without asking.

- **One belief for all levels.** Every level reads the player with the same Bayesian belief and sees only the
  `PublicView` (ADR 0002). Levels differ in how they model the player and how well they hide, never in what they
  know.
- **Gates.** Over 1000 seeded matches, Normal beats Easy in at least 65% of decided matches, and Hard beats Normal
  in at least 60%. They run nightly in `ai-gates.yml`.
- **How Hard decides:**
  - It guesses on expected value: 2p − 1 against the value of waiting. The owner chose this over a confidence
    floor. A noise margin (1.5 standard errors) was added later and raised Hard's gate result.
  - It measures the value of waiting, and its placement, with playouts of the rest of the match. A full Monte Carlo
    tree search over every choice was planned and is not built: the playouts were enough to meet the gate.
  - The harness uses fixed playout counts, so seeded runs are reproducible. In the scene each choice thinks for at
    most 2.5 s by the wall clock.
- **Out of scope for now:** rewards per level, opponent personality cards, daily duel multipliers.
- **Delivery:** small commits as CLAUDE.md says, one PR per piece of work, and every AI change recorded in
  ai-internals.md and its change log.

## Measurements to trust

All of these are in [ai-internals.md](../ai-internals.md), with how to reproduce them.

- **Hard against Normal:** 639–358, 3 draws, over 1000 seeded matches (64.1%), with the noise margin, from the
  "AI gates" workflow on `master` (2 h 15 min on GitHub's 4-core runner, inside its 3 h timeout). Before the margin:
  613–385 (61.4%).
- **Normal against Easy:** 181–19 over 200 matches.
- **Rule check cost:** 17 µs on desktop and 33 µs in Chrome, against 920 µs with the old interpreter.
- **Hard in headless Chrome:** places 3.5–5.3 s after its colour arrives.

## Open items, most urgent first

1. **GDD conflicts to settle with the owner:**
   - The GDD says "Hard thinks on your turn too". Thinking during the player's turn (pondering) is not built.
   - The GDD says "Hard never guesses on thin evidence". Expected-value guessing can still make a desperate guess
     when Hard is about to be named. The noise margin narrows the gap but doesn't close it.
2. **The post-match "AI's mind" view:** a turn slider with the AI's 5 belief bars and the turn it decided to guess.
   Planned, not started.
3. **Frame rate while Hard thinks:** 6–10 fps in headless Chrome, because one move inside a playout can take
   100–180 ms. It's acceptable for a turn-based game; check on a real phone.
4. **Normal's calibration:** Normal is overconfident against a player who hides. Making it honest made it weaker,
   because its temper and guessing threshold were tuned together. Change them together if at all.

## Working notes

- **Running things:** the GUT suite, harness and web tests run as CLAUDE.md shows. The suite takes about a minute
  and a Hard match 10–20 s.
- **Scratch scripts:** name them `harness/zz_*.gd` and keep them out of git with a line in `.git/info/exclude`.
  They must live inside the project to see `class_name`s, and they are never committed.
- **Local web tests in a cloud container:** Playwright needs Chromium's path (`/opt/pw-browsers/chromium`). Put it
  in a local config outside git; don't change `playwright.config.ts`.
