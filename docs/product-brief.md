# Product Brief

## Working title

ChessSet

## Status

Draft

## Purpose

ChessSet is a learning project for developing a post-game, PGN-based
longitudinal chess reflection tool through disciplined agentic coding.

The intended product helps beginner and intermediate online chess players
understand which weaknesses recur across multiple completed games, see the
game and position evidence behind important conclusions, and choose a small
number of actionable training priorities. A later product stage may help them
track whether those weaknesses improve over time.

PGN is the initial input and interoperability boundary, not the product's core
value.

## Initial target user

The initial target user:

- is a beginner or intermediate online chess player who understands the rules,
  basic tactical patterns, and common chess principles;
- primarily plays Rapid and regularly accumulates multiple completed games;
- already reviews individual games with an engine or platform analysis;
- does not have regular access to a private coach;
- wants to improve rather than review games only for entertainment; and
- is willing to use a focused training priority to guide subsequent practice.

An exact rating range has not been validated. Playing and review behaviour are
more important to this definition than a platform-specific rating cutoff.

The initial product does not target coaches, titled players, tournament
organisers, chess developers, database managers, or all casual players.

## Core user problem

The user can review completed games one at a time but cannot reliably determine
which weaknesses recur across many games, distinguish recurring patterns from
incidental errors, or decide what to prioritise practising next.

This is a prioritisation problem, not a general desire to "improve at chess."
The user already receives substantial information from individual reviews but
must manually connect observations across games, judge their importance, and
turn them into a focused practice decision.

## Current alternatives

The target user may currently:

- review each game with an engine or platform analysis;
- inspect platform statistics such as rating, results, or opening performance;
- watch general chess lessons;
- solve random or broadly selected puzzles;
- rely on memory to notice repeated mistakes;
- manually record themes across games; or
- consult a coach or stronger player when one is available.

These alternatives remain valuable, but they may not solve the longitudinal
prioritisation problem. Single-game analysis produces isolated observations,
platform statistics may lack decision-level evidence, generic lessons and
puzzles may not match the player's current needs, memory overweights recent or
emotionally salient mistakes, and manual tracking or coaching may be costly or
unavailable.

## Why single-game review is insufficient

A single-game review can explain a concrete mistake and show stronger moves. It
cannot by itself establish:

- whether the error reflects a recurring pattern or an isolated event;
- whether that issue deserves priority over errors seen in other games;
- whether the same decision pattern appears in different-looking positions;
  or
- whether the pattern becomes less frequent or less costly over time.

Single-game review is therefore an important source of evidence, not a
competitor that has no value. ChessSet's proposed contribution is to connect
such evidence across games without hiding the underlying positions.

## Core value proposition

ChessSet helps Rapid players who want to improve identify the recurring
weaknesses that matter most across their completed games, see the exact games
and positions supporting each conclusion, and choose a small number of
concrete training priorities.

The value proposition does not depend on leading with AI, dashboards,
statistics, or PGN management.

## Main product hypothesis

Beginner and intermediate online players who primarily play Rapid, already
review games individually, and lack regular coaching will make clearer
training decisions after seeing an evidence-backed cross-game analysis,
because they can recognise a small number of recurring, high-priority
weaknesses in linked positions and identify what to practise next. The approved
MVP tests the smallest version of this hypothesis with at most one finding.

This hypothesis is stronger than asking whether users merely find a report
interesting. It requires the findings to be recognisable, understandable,
trusted, and capable of focusing a real practice decision.

This hypothesis remains unvalidated. No analysis capability, Stockfish
integration, recurring-pattern detection, recommendation, or progress
tracking has been implemented.

## Evidence for or against the hypothesis

Evidence supporting the hypothesis would include:

- users recognise the same pattern in the linked positions;
- users can explain why the evidence supports the conclusion;
- users understand why one issue was prioritised over other observed errors;
- users can name a specific practice priority after reviewing the result;
- the result focuses or changes their intended practice compared with reviewing
  the same games individually;
- users prefer the prioritised result to manually connecting individual game
  reviews; and
- users later bring a comparable set of games specifically to reassess an
  identified pattern.

Evidence weakening or rejecting the hypothesis would include:

- findings feel generic, obvious, or interchangeable between players;
- linked positions do not convincingly support a common pattern;
- users do not understand or trust how conclusions were reached;
- findings do not affect what users choose to practise;
- users prefer their existing single-game review process;
- similar game sets produce unstable or contradictory priorities;
- Rapid players cannot provide enough comparable completed games; or
- missing time information makes important findings unreliable.

Page views and undirected return visits are not sufficient validation. A return
visit is meaningful only when it reflects continued use of the proposed
reflection and prioritisation workflow.

## Rapid-only starting point

The initial product focuses only on completed Rapid games. It must not combine
Bullet, Blitz, and Rapid games in the same analysis or treat those categories
as interchangeable.

Rapid is a working product hypothesis rather than an unquestionable fact. It
may offer a useful balance: players generally have enough time for mistakes to
reflect chess understanding, calculation habits, or decision patterns, while
online players can still accumulate enough games for cross-game analysis.

Bullet contains substantial noise from extreme time pressure, premoves, and
mouse execution. An engine can evaluate the chess consequence of a Bullet
move, but that alone cannot reliably show whether the move reflects a stable
knowledge or decision-making weakness.

Blitz may later require different interpretation, with greater attention to
remaining time, phase-specific time use, rapid move sequences, and the
relationship between position complexity and time pressure. It should not be
supported merely by reusing Rapid conclusions unchanged.

Classical games may contain useful analytical signal, but many initial online
users may not have enough comparable games for longitudinal analysis.

### Rapid time controls

`10+0`, `10+5`, and `15+10` are the supported Rapid controls for the approved
MVP and may appear together in one analysis. The product preserves and shows
the exact composition of the sample while automatically excluding Bullet,
Blitz, Classical, and unknown time controls.

Combining the supported Rapid controls is an onboarding and sample-selection
simplification to validate. It does not establish that they are analytically
equivalent. Increment and total thinking time may affect late-game decisions,
so the first detector must not infer time pressure from the mixed sample.

Relevant PGN evidence may include:

- the `TimeControl` tag;
- base time and increment;
- per-move clock annotations such as `%clk`, when present; and
- game result and termination information.

The absence of per-move clock data must prevent unsupported claims about time
pressure. The final time-control analysis rules are intentionally undecided.

### Rapid assumptions to validate

- Rapid mistakes more often reflect trainable patterns than execution noise.
- Target users can provide enough comparable Rapid PGNs.
- Users are willing to export and upload multiple games.
- Common PGN exports preserve usable time-control and clock information.
- Different Rapid controls can share some pattern definitions without hiding
  important differences.

Useful research would observe how Rapid players currently review recent games,
how they choose training priorities, how readily they can provide PGNs, and
whether behaviour or available data differs between `10+0`, `10+5`, and
`15+10`. Manually prepared cross-game reports can test the value hypothesis
before automated analysis exists.

## Goals

- Help the initial target user understand recurring weaknesses across multiple
  completed Rapid games.
- Support every important analytical conclusion with structured data and
  specific game and position evidence.
- Turn supported findings into a small number of actionable training
  priorities.
- Use user-uploaded PGN as the initial input without requiring platform
  access.
- Preserve user-supplied chess data predictably and make invalid or unsupported
  input understandable.
- Develop the product through small, testable increments.
- Use the project to establish a disciplined human-agent workflow.

## Non-goals for the initial stage

- Choosing a frontend or backend framework.
- Accounts or access to a user's Chess.com account or credentials.
- Chess.com API integration or scraping Chess.com pages.
- Live play, live-game assistance, or real-time engine evaluation and best
  moves during active play.
- Combining Bullet, Blitz, and Rapid in one analysis.
- Building a chess engine.
- Replacing deterministic chess logic or Stockfish evaluation with LLM chess
  judgment.
- Acting primarily as a PGN editor, PGN collection manager, general chess
  database, or single-game engine review.
- Cloning Chess.com or another chess platform.
- Supporting every PGN variation or extension immediately.
- Payments, social features, collaboration, or cloud synchronisation.
- Broad playing-style, chess-personality, or psychological claims.
- Longitudinal progress tracking before the cross-game analysis hypothesis is
  validated.

## Product principles

- Interoperability over lock-in.
- Clear behaviour over hidden automation.
- User data should remain portable.
- Cross-game insight over PGN management.
- Evidence-backed conclusions over plausible-sounding narratives.
- Actionable priorities over long lists of engine observations.
- Product requirements should drive technology choices.
- Unknowns should remain visible until they are validated.

## Safety and evidence boundaries

- Analyse completed games only.
- Never provide live-game assistance or show real-time engine evaluation or
  best moves during active play.
- Never scrape Chess.com pages.
- Do not access a user's Chess.com account or credentials in the initial
  product.
- Use user-uploaded PGN files as the initial data source.
- Use deterministic chess logic and Stockfish for chess evaluation. An LLM
  must not independently evaluate moves or invent chess findings.
- Make every analytical claim traceable to structured data and specific game
  and position evidence.
- Do not infer playing style, chess personality, or psychological causes from
  engine output or a small set of games.

## Known product constraints

- The product analyses completed games only.
- The initial scope is Rapid only, without mixing Rapid, Blitz, and Bullet.
- User-uploaded PGN is the initial data source.
- PGN is an input boundary rather than the product's main value.
- The initial user is an improving beginner or intermediate online player with
  an existing single-game review habit and no regular coach.
- Important findings require structured data and concrete game and position
  evidence.
- The approved MVP boundary is defined in `docs/mvp.md`: it uses 10–20 games
  across the supported Rapid controls, one repeated immediate material-loss
  detector, limited Stockfish post-game analysis, deterministic explanations,
  and no user account or long-term persistence.
- The project remains documentation-only; no product capability has been
  implemented.

## Working assumptions

- The target user has a real longitudinal prioritisation problem.
- Rapid provides enough signal and enough games for useful cross-game
  reflection.
- Recurring patterns can be defined narrowly enough to be reproducible and
  useful.
- One supported priority is sufficient to test whether prioritisation is more
  actionable than a long list of isolated engine observations; later versions
  may present more.
- Users will trust conclusions when they can inspect the underlying positions
  and reasoning.
- The result will meaningfully focus what users practise next.

## Open questions

1. What skill or rating range best identifies the initial user in practice?
2. How do target users currently connect individual reviews and choose what to
   practise?
3. Are the approved 10–20 game sample and three-game evidence boundary useful
   and practical for target users?
4. Can the repeated immediate material-loss detector reach an acceptable
   false-positive rate?
5. How should opportunities, counterexamples, and missing data affect a
   conclusion?
6. How complete and reliable are time-control and clock annotations in
   user-supplied PGN files?
7. Does combining `10+0`, `10+5`, and `15+10` materially change detector
   precision or user trust?
8. How can supported chess findings be mapped to training priorities without
   making causal or psychological claims?
9. Do users change their intended practice after seeing the result?
10. What later evidence would distinguish improvement from variation between
    game samples?
