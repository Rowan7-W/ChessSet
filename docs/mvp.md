# MVP Definition

## Status

Approved — Stage 1.2; Rapid grouping refined in Stage 1.3

## Validation goal

The MVP must answer one product question:

> Can a beginner or intermediate player submit a comparable set of completed
> Rapid games and, from one rule-derived recurring finding backed by linked
> game positions, understand why it was prioritised and name a specific
> practice action they would take next?

Uploading, parsing, and displaying PGN files are enabling capabilities. They
do not by themselves validate the product hypothesis.

## MVP definition

A user uploads PGN containing multiple completed Rapid games and identifies
their player name. The product validates and filters the games, performs
limited post-game Stockfish analysis, and applies one deterministic detector.
It produces at most one prioritised recurring finding, supported by positions
from multiple games, which the user can inspect on a board with the relevant
move context. A deterministic template explains the observed pattern and
states one concrete practice priority. If the sample or evidence is
insufficient, the product explains why and does not manufacture a conclusion.
The MVP has no accounts, long-term persistence, platform sync, or LLM
dependency.

## Must Have

### Multi-game PGN input

- Accept one multi-game PGN file or multiple PGN files in one submission.
- Parse legal games and reconstruct their positions.
- Report invalid, unsupported, duplicate, or excluded games in understandable
  language.

This is essential because the hypothesis concerns patterns across games, not
the mechanics of a single imported game.

### Target-player identification

- Let the user select or confirm the player name to analyse.
- Analyse only that player's decisions.
- Reject ambiguous input until the user identifies themselves.

Without this step, the product could combine both players' moves and produce a
misleading personal finding.

### Rapid eligibility and sample control

- Analyse completed games only.
- Support `10+0`, `10+5`, and `15+10` as the initial Rapid controls.
- Allow those supported Rapid controls to appear together in one analysis.
- Preserve and show the exact time-control composition of the sample.
- Exclude Bullet, Blitz, Classical, and unknown time controls with visible
  reasons.
- Require 10–20 eligible games.
- Show how many games were accepted and excluded, with reasons.

Combining the supported Rapid controls reduces onboarding and sample-selection
friction. It is an MVP hypothesis, not a claim that the controls are
analytically equivalent. The detector must not make time-pressure conclusions
from the mixed sample.

### Limited Stockfish post-game analysis

- Use Stockfish after games have ended to evaluate relevant positions and move
  consequences.
- Identify critical evaluation losses as candidate evidence.
- Keep the engine settings repeatable within an analysis.

Stockfish evaluation is necessary evidence for the first detector, but an
evaluation drop alone is not a recurring finding or a psychological diagnosis.

### One recurring-pattern detector

- Implement only the approved repeated immediate material-loss detector.
- Aggregate qualifying evidence across distinct games.
- Produce zero or one prioritised finding, never a list of generic engine
  observations.

One detector is sufficient to test whether evidence-backed cross-game
prioritisation is valuable. Additional detectors would expand scope before the
central hypothesis is validated.

### Inspectable evidence

- Link every finding to the supporting games and positions.
- Show the board, the relevant move, the immediate consequence, and enough
  local move context to understand the evidence.
- State how many distinct games support the finding.

A general-purpose imported-game browser is not required. The evidence path is
required because users must be able to verify the conclusion.

### Rule-based practice priority

- Use a deterministic template derived from the approved detector facts.
- State one concrete practice priority.
- Keep observed facts, interpretation, and suggested practice visibly
  separate.

This is essential because the product hypothesis is about choosing what to
practise next, not merely identifying mistakes.

### Honest processing, error, and empty states

- Show that analysis is in progress without implying live-game assistance.
- Explain invalid input, excluded games, insufficient samples, analysis
  failures, and insufficient detector evidence.
- Never weaken the evidence requirement merely to guarantee a result.

An honest zero-finding outcome is part of the product, not an exceptional case
to hide.

## Stopping point

The MVP is product-complete when both of these paths work:

1. A user uploads a suitable set of completed Rapid games, identifies their
   player name, understands which games were accepted, receives at most one
   recurring finding supported by positions from multiple games, opens those
   positions, understands why the finding was made, and leaves with one clearly
   stated practice priority.
2. When the games or detector evidence are insufficient, the user receives no
   recurring finding, understands why, and knows what additional or different
   input would be required.

At that point, feature expansion stops and the product hypothesis is tested
with target users. Product completion does not require a coaching curriculum,
multiple detector types, account sync, long-term progress tracking, or
production-scale infrastructure.

## First recurring-pattern detector

### Approved category

Repeated immediate material loss after a user move.

### Working definition

The detector looks for positions in multiple games where the user's move
allows the opponent to win meaningful material immediately through a legal
capture and the move is accompanied by a significant, confirmable evaluation
loss.

The exact material and evaluation thresholds remain subject to later technical
validation. They must be fixed, testable, and applied consistently before the
detector is implemented.

### Required evidence

- Evidence must come from at least three distinct games in the analysed sample.
- Each evidence item must identify the game, position, user move, opponent's
  material-winning response, material consequence, and Stockfish evaluation
  change.
- The user must be able to inspect every displayed evidence position.

### Exclusions

The detector must exclude, as far as its validated rules allow:

- sound or sufficiently compensated sacrifices;
- forced material loss that the user's move did not create;
- positions that were already clearly lost before the candidate move;
- minor pawn-only changes below the approved material boundary;
- temporary imbalances within a longer forcing exchange; and
- evidence that occurs repeatedly within only one game.

### Allowed conclusion

The product may say that the submitted games contain repeated moves that allow
an opponent to win material immediately. It must not say that the user was
careless, inattentive, under pressure, or psychologically prone to blunders.

### Practice-priority boundary

The initial template may recommend a repeatable pre-move check focused on the
opponent's checks, captures, and attacks on loose pieces, together with
practice on hanging and undefended-piece positions. It is a bounded priority,
not a complete training plan or a promise of rating improvement.

## Data and sample boundaries

### Game count

- Minimum: 10 eligible games.
- Maximum: 20 eligible games.
- A finding requires evidence from at least three distinct games.

These are approved MVP limits and working product assumptions, not claims that
10 games are statistically sufficient in every context.

### Time controls

- Initially supported: `10+0`, `10+5`, and `15+10`.
- The supported Rapid controls may be combined in one analysis.
- Preserve and disclose the number of games from each exact time control.
- Rapid, Blitz, Bullet, and Classical games are never combined.
- Non-Rapid and unknown time controls are automatically excluded and reported.
- Mixed Rapid analysis is a working MVP assumption, not a claim that different
  Rapid controls are analytically interchangeable.

### Clock information

- Per-move clock annotations such as `%clk` are optional for the first
  detector.
- The game must contain enough reliable metadata to confirm a supported time
  control.
- Without per-move clock data, the product must not make claims about time
  pressure or time-management habits.

### Included game set

- Prefer games from the user's most recent 90 days when reliable dates are
  available.
- Do not filter by opponent rating in the MVP.
- Preserve rating and date metadata when present so users can inspect sample
  context.
- If dates are missing, the product may analyse the games but must not claim
  that the finding represents the user's current state.

### Excluded games

- illegal, corrupt, or incomplete PGN;
- unfinished games, unknown results, and aborted games;
- games where the target player cannot be identified;
- games with an unknown or unsupported time control;
- Bullet, Blitz, Classical, and other unsupported time controls;
- games ending before 10 full moves;
- duplicate games; and
- non-standard chess variants.

### Insufficient sample behaviour

If fewer than 10 eligible games remain, the product does not produce a
recurring finding. It reports accepted and excluded counts, explains the
reasons, and states how many more comparable games are needed. It does not
fall back to a single-game review or generic training advice.

## Stockfish boundary

The approved MVP is an evidence-backed analysis product, not an import-and-view
product. Limited Stockfish post-game analysis is therefore required.

Stockfish provides chess evaluation and candidate move consequences. It does
not by itself determine that a weakness is recurring, explain why a player
made a move, or choose a training priority. Deterministic, testable product
rules perform those steps and keep every result traceable to structured facts.

An import-and-view flow may be an internal implementation milestone, but it is
not a product-complete MVP because it cannot validate the central hypothesis.

## Session and retention boundary

The MVP is stateless from the user's perspective:

- no account is required;
- imports and reports do not need to persist across sessions;
- data may be retained temporarily only as needed to complete the current
  analysis; and
- the user must not be promised saved history or progress tracking.

The approved user flow allows temporary PGN, progress, and result data to
support same-browser refresh recovery for up to one hour. No permanent history
is created. The deletion, cancellation, and recovery behaviour must be
technically verified before the product makes those disclosures to users.
Long-term persistence would add account security, data deletion, access
control, and privacy obligations before their product value is validated.

## Explanation policy

The MVP uses deterministic, template-based explanations and does not require
an LLM.

Each explanation must state:

- the observed recurring pattern;
- the number of distinct supporting games;
- the linked evidence positions;
- why each position satisfies the detector rule;
- the bounded practice priority; and
- relevant evidence or sample limitations.

An LLM may be considered later only as a way to explain already-grounded
structured findings. It must never independently evaluate moves, invent chess
findings, or weaken traceability.

## Later, after validation

- additional recurring-pattern detectors;
- multiple prioritised findings;
- longitudinal progress tracking;
- Blitz-specific and Bullet-specific analysis;
- richer separate time-control modes;
- authorised Chess.com or Lichess synchronisation through permitted APIs;
- LLM-written explanations grounded in structured facts;
- user accounts and saved reports;
- report history and comparison;
- richer dashboards;
- personalised weekly plans;
- coach-facing workflows;
- cross-device access; and
- broader imported-game browsing.

Items in this section must not silently move into Must Have before the central
hypothesis is validated and the scope change is approved.

## Explicit non-goals

- live-game assistance;
- real-time engine evaluation or best moves during active play;
- browser extensions;
- web scraping;
- handling Chess.com credentials;
- automatic platform syncing in the MVP;
- user accounts or permanent report history;
- payments;
- social features;
- a mobile app;
- a public player database;
- a general PGN editor or collection manager;
- a complete single-game engine review;
- a complete coaching curriculum;
- many detector types;
- long-term progress tracking in the MVP;
- production-scale infrastructure;
- support for all chess variants;
- mixing Rapid, Blitz, and Bullet analysis;
- broad psychological, personality, or playing-style claims;
- vague labels such as "aggressive player" unless separately defined and
  validated;
- training a custom chess model; and
- LLM-generated chess evaluation or unsupported findings.

## Validation criteria

### Product success

In an initial round of 5–8 tests with people matching the target-user
definition:

- at least 80% complete upload, player identification, and analysis without
  hands-on assistance;
- every displayed evidence item satisfies the declared detector rules;
- at least 70% can explain the finding in their own words;
- at least 70% agree that the linked positions support the finding;
- at least 70% can state one specific next practice action;
- a majority consider the prioritised cross-game result more useful than
  manually connecting the same single-game reviews;
- users can distinguish an observed pattern from a claimed cause; and
- users understand an honest insufficient-evidence result.

These thresholds guide an initial learning round; they are not statistical
proof of broad market demand. Analysis duration must also remain within a wait
that target users will complete, with the acceptable budget established through
measurement rather than assumed here.

### Product failure

The MVP hypothesis is weakened or rejected if repeated tests show that:

- findings are generic or interchangeable between users;
- linked positions do not convincingly support a common pattern;
- the detector frequently labels sacrifices, forced losses, or exchanges as
  immediate material-loss mistakes;
- users do not understand or trust the finding-to-evidence connection;
- users cannot identify a concrete practice action;
- the result does not focus or change their intended practice;
- users prefer existing single-game review;
- suitable Rapid PGN samples are difficult to provide;
- analysis time prevents users from completing the flow; or
- the product must weaken its evidence standard to produce findings.

Page views, report counts, and undirected return visits are not validation of
the central hypothesis.

## Working assumptions and later validation

The following remain hypotheses even though the MVP boundary is approved:

- 10–20 games provide a useful initial balance between evidence and analysis
  cost;
- evidence from three distinct games is sufficient to present a candidate
  recurring pattern;
- the first detector can achieve an acceptable false-positive rate;
- users can obtain PGN with reliable time-control metadata;
- combining the supported Rapid controls does not make the first detector
  misleading;
- users will wait for the required Stockfish analysis;
- a rule-based practice priority is specific enough to guide action; and
- the proposed validation thresholds distinguish useful results from polite
  user feedback.

Later product research and technical validation must test these assumptions
without silently expanding the approved MVP.
