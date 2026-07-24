# MVP Vertical Slice Plan

## Status

Approved — Stage 1.4

## Roadmap purpose

This roadmap turns the approved MVP and user flow into a sequence of small,
reviewable vertical slices. Each slice delivers a visible or independently
testable outcome across only the minimum interface, application, and domain
behaviour needed for that outcome.

The roadmap does not select a frontend or backend framework, define a
database, provide time estimates, create implementation issues, or divide the
work into broad technical layers. Enabling work belongs inside the first slice
that needs it.

Implementation stops when the final slice completes the approved MVP user
journey. Later capabilities must not enter a slice without a separately
approved scope change.

## Responsibility boundaries

The approved MVP analysis responsibilities are:

- A dedicated chess library parses PGN, validates legal move sequences, and
  reconstructs board state. `python-chess` is the current candidate, pending
  confirmation in the minimal technical-decision stage.
- Stockfish evaluates individual positions and move consequences after games
  have ended.
- Deterministic application logic extracts material-loss events, aggregates
  them across games, applies evidence thresholds, and selects supporting
  positions.
- Deterministic templates explain structured findings and provide the bounded
  practice priority.
- No OpenAI, Google, or other LLM API is required for the MVP.

Stockfish does not perform longitudinal analysis. An engine evaluation loss is
candidate evidence, not a recurring finding or a psychological explanation.

## Slice sequence

| Order | Vertical slice | User outcome | Dependency | Size |
| --- | --- | --- | --- | --- |
| 1 | Upload a PGN batch and see parsed games | Upload real PGN and see what was parsed | None | Medium |
| 2 | Confirm the player and review the eligible Rapid sample | Confirm identity and understand accepted and excluded games | Slice 1 | Medium |
| 3 | Analyse one completed game and inspect one critical position | See one verified Stockfish-backed critical position | Slices 1–2 | Medium |
| 4 | Classify one deterministic material-loss event | See whether a critical position satisfies the approved detector | Slice 3 | Medium |
| 5 | Analyse a full Rapid batch and collect events | Run 10–20 games and obtain traceable events | Slices 1–4 | Medium |
| 6 | Aggregate events into zero or one recurring finding | Receive a structured finding or honest no-finding result | Slice 5 | Small |
| 7 | Inspect the evidence behind a recurring finding | Open and verify every supporting position | Slices 1–6 | Medium |
| 8 | Leave with one practice priority—or an honest no-finding result | Complete the approved MVP journey | Slices 1–7 | Medium |

## Slice 1: Upload a PGN batch and see parsed games

### User outcome

The user can open a minimal runnable product, upload one multi-game PGN or
multiple PGN files, and see the number and basic metadata of games that were
parsed.

### Why this slice exists

This establishes the first real working loop with user data. It verifies that
the product can run, accept real PGN, distinguish game records, reconstruct
legal move sequences, and report input failures without first building
speculative infrastructure.

### Included behaviour

- A minimal landing and PGN upload state.
- Brief text stating that only completed games are analysed.
- One multi-game `.pgn` or multiple `.pgn` files in one upload batch.
- PGN parsing and board reconstruction with the library confirmed in the
  minimal technical-decision stage.
- Basic headers when present: White, Black, Result, Date, TimeControl, and
  Variant.
- Parsed-game count and unreadable-entry count.
- A minimal game-metadata summary for verification.
- The smallest project skeleton, run command, test command, and health
  diagnostic required to support this user path.

### Explicit exclusions

- Player confirmation.
- Rapid filtering and sample limits.
- A chessboard or complete game browser.
- Stockfish analysis.
- Material-loss events or recurring findings.
- Saved imports, PGN editing, or PGN export.
- Chess-platform access or synchronisation.

### Input and output

- User input: one or more `.pgn` files.
- System input: legal, empty, malformed, and partially malformed PGN fixtures.
- Observable output: parsed-game metadata and understandable parsing errors.

### Acceptance criteria

Normal behaviour:

- A legal multi-game PGN produces the expected number of games.
- Multiple PGN files are treated as one upload batch without merging their
  game records incorrectly.
- Available core headers are shown for each parsed game.
- Legal move sequences reconstruct without error.

Safe failures:

- Non-PGN and empty files are rejected with an understandable reason.
- A completely malformed PGN produces no game summary.
- A malformed game does not invalidate other games that can be parsed safely.

Automated verification:

- Fixtures verify game counts, headers, legal move reconstruction, empty input,
  malformed records, and duplicate file submission.
- At least one integration test covers upload through parsed summary.

Manual verification:

- Start the product, upload a real multi-game PGN, and compare the displayed
  count and metadata with the file.

### Dependencies

None.

### Main risk

The parsing summary expands into a general PGN collection or editing tool.

### Learning objective

Understand the smallest runnable and testable product loop, the difference
between a PGN file and its game records, and how the selected chess library
represents legal games and board state.

## Slice 2: Confirm the player and review the eligible Rapid sample

### User outcome

The user can confirm which PGN player name represents them and understand
which completed Rapid games will be analysed and which games were excluded.

### Why this slice exists

Every later conclusion depends on analysing the correct side in a valid,
approved sample. Identity and eligibility must be visible before Stockfish work
begins.

### Included behaviour

- Candidate names derived from White and Black headers.
- Case-only and surrounding-whitespace normalisation while preserving source
  values.
- Explicit confirmation of exactly one player name.
- Automatic acceptance of eligible completed `10+0`, `10+5`, and `15+10`
  games in one mixed Rapid sample.
- Automatic exclusion of Bullet, Blitz, Classical, unknown time controls,
  unfinished games, wrong-player games, duplicates, malformed games,
  unsupported variants, and games ending before 10 full moves.
- A visible import summary with player identity, White/Black counts, accepted
  Rapid composition, date range, warnings, and exclusion reasons.
- A 10-game minimum and 20-game maximum.
- Most-recent-20 selection when reliable dates exist; otherwise a request for
  a narrower upload.

### Explicit exclusions

- Fuzzy alias matching or multiple aliases in one analysis.
- Per-game include/exclude controls.
- Saved filters or collections.
- Stockfish evaluation.
- Findings or practice advice.

### Input and output

- Input: Slice 1 parsed games and an explicitly confirmed player name.
- Output: zero to 20 eligible Rapid games, warnings, and exclusions grouped by
  reason.

### Acceptance criteria

Normal behaviour:

- Candidate names show game and White/Black counts.
- No candidate is silently confirmed.
- `10+0`, `10+5`, and `15+10` may all remain in the same sample.
- The import summary accurately reports the exact Rapid composition.
- A sample of 10–20 eligible games enables the analysis action.

Safe failures:

- Missing or ambiguous player names prevent analysis.
- A mixed upload automatically excludes `1+0` and other non-Rapid games while
  explaining the reason.
- Fewer than 10 games produces an insufficient-sample state.
- More than 20 games without reliable dates requires a narrower upload instead
  of an arbitrary selection.

Automated verification:

- Tests cover name normalisation, identity confirmation, mixed time controls,
  incomplete games, duplicates, short games, exclusion counts, and date-based
  sample limiting.

Manual verification:

- Upload PGN containing supported Rapid and `1+0` games, confirm a player, and
  verify that Rapid is retained and Bullet is visibly ignored.

### Dependencies

Slice 1.

### Main risk

The wrong identity or eligibility rule silently contaminates the analysis
sample.

### Learning objective

Understand explicit identity confirmation, conservative normalisation, domain
filtering, and why automatic exclusions must remain explainable.

## Slice 3: Analyse one completed game and inspect one critical position

### User outcome

For one eligible completed game, the user or reviewer can see a Stockfish-backed
critical evaluation-loss position interpreted consistently from the confirmed
player's perspective.

### Why this slice exists

This isolates the most significant external analysis dependency before batch
processing or cross-game conclusions are introduced. It proves evaluation
orientation, mate-score handling, engine failure behaviour, and move-to-board
mapping.

### Included behaviour

- The minimum Stockfish integration required to analyse one completed game.
- Repeatable engine settings within the analysis.
- Evaluation before and after user moves, consistently oriented to the
  confirmed player.
- Candidate critical evaluation-loss positions.
- A minimal evidence view showing the pre-move board, actual move, immediate
  consequence, evaluation change, move number, and game metadata.
- Safe centipawn and mate-score representation.
- Engine-unavailable, timeout, and position-failure handling.
- A temporary, development-only diagnostic path for reviewing engine facts.

### Explicit exclusions

- Full-batch analysis.
- Material-loss classification.
- Cross-game aggregation.
- Psychological or training conclusions.
- Accuracy scores, complete evaluation graphs, all-mistake lists, and long
  principal variations.
- A general-purpose chessboard or single-game review.

### Input and output

- Input: one Slice 2 eligible game and confirmed player colour.
- System input: Stockfish position evaluations.
- Output: structured critical-position facts and one inspectable representative
  position for review.

### Acceptance criteria

Normal behaviour:

- Evaluation direction is correct for both White and Black target players.
- A known fixture produces the expected critical position and move number.
- The displayed board matches the PGN immediately before the user move.
- A quiet fixture without qualifying loss produces no false critical position.

Safe failures:

- Stockfish unavailable or timed out produces no fabricated evaluation.
- Mate scores are not treated as ordinary centipawn values.
- A failed position is reported rather than silently included.

Automated verification:

- Tests cover user-perspective conversion, centipawn and mate scores, known
  critical and non-critical positions, engine failure, and PGN-to-board mapping.

Manual verification:

- Compare a displayed position and actual move with the source PGN and confirm
  that the view remains limited to evidence.

### Dependencies

Slices 1–2.

### Main risk

Incorrect perspective, mate-score conversion, or board mapping invalidates all
later evidence.

### Learning objective

Understand that Stockfish evaluates positions rather than users, how to keep
engine integration repeatable, and how a minimal chessboard serves evidence
without becoming a complete review product.

## Slice 4: Classify one deterministic material-loss event

### User outcome

The user or reviewer can see whether one critical position satisfies the
approved repeated-immediate-material-loss detector and inspect the structured
facts supporting that decision.

### Why this slice exists

A large engine evaluation loss does not identify a consistent weakness. This
slice turns engine-backed board facts into one objectively defined application
event before any cross-game claim is allowed.

### Included behaviour

- A deterministic detector consuming pre-move and post-move board state, the
  user move, immediate opponent captures, material consequence, evaluations,
  confirmed player perspective, and game/move identifiers.
- Detection of immediate loss of a non-pawn piece: knight, bishop, rook, or
  queen.
- A traceable `MaterialLossEvent` containing game, position, move, opponent
  response, lost material, evaluation facts, and exact time control.
- Conservative exclusions for compensated sacrifices, forced losses,
  already-lost positions, pawn-only changes, and temporary forcing exchanges.
- A temporary diagnostic display for positive and rejected examples.

### Explicit exclusions

- Recurring or longitudinal claims.
- Time-pressure, attention, carelessness, personality, or psychological
  explanations.
- Practice advice.
- Other tactical or positional detector categories.
- Any dependency on optional per-move clock annotations.

### Input and output

- Input: Slice 3 critical-position and board facts.
- Output: zero or one `MaterialLossEvent` for each candidate position, with an
  exclusion reason when classification is rejected.

### Acceptance criteria

Normal behaviour:

- Known immediate knight, bishop, rook, and queen losses produce traceable
  events.
- Events identify the correct game, move, opponent response, material delta,
  and evaluation change.
- The same input produces the same result.

Safe failures:

- Sound sacrifices, forced losses, temporary exchanges, and already-lost
  positions do not produce qualifying events.
- Ambiguous cases return no event rather than a guessed classification.
- Multiple events in one game do not produce a recurring claim.

Automated verification:

- Positive fixtures cover each non-pawn piece class.
- Negative fixtures cover every exclusion category.
- Tests verify event completeness, traceability, repeatability, and no `%clk`
  dependency.

Manual verification:

- Review at least one accepted and one rejected position and confirm that the
  explanation contains only observable facts.

### Dependencies

Slice 3.

### Main risk

False positives from sacrifices, forced sequences, and temporary material
imbalances make the first detector untrustworthy.

### Learning objective

Understand the boundary between engine facts and application events, the role
of positive and negative fixtures, and why uncertainty must produce no event.

## Slice 5: Analyse a full Rapid batch and collect events

### User outcome

The user can start analysis of 10–20 eligible Rapid games, follow honest
progress, and obtain a traceable collection of deterministic material-loss
events across the successfully analysed games.

### Why this slice exists

This proves the transition from one game to the real MVP batch, including
analysis cost, mixed supported Rapid controls, duplicate submission,
cancellation, per-game failures, and event traceability.

### Included behaviour

- Run the Slice 3 and Slice 4 behaviour across the final eligible sample.
- Accept mixed `10+0`, `10+5`, and `15+10` while retaining exact time controls.
- Real progress stages and truthful processed-game counts.
- Duplicate-submission prevention.
- Cancellation that discards incomplete findings and requests temporary-data
  deletion.
- Continued processing after an isolated game failure.
- A structured batch result containing successful games, failures, event count,
  affected-game count, and event references.
- A temporary, development-only diagnostic summary for acceptance review.

### Explicit exclusions

- The recurring-evidence threshold.
- A user-facing finding or practice priority.
- Saved analysis history.
- A complex background-job dashboard.
- Unverified percentages or completion-time estimates.
- Separate reports for each supported Rapid control.

### Input and output

- Input: a Slice 2 sample of 10–20 eligible games.
- Output: per-game analysis status and a deterministic event collection.

### Acceptance criteria

Normal behaviour:

- A 10–20 game sample completes as one analysis batch.
- Mixed supported Rapid controls retain their exact metadata.
- Progress counts reflect actual completed games.
- Repeated start actions do not create a second visible analysis.
- Every event links to its source game and position.

Safe failures:

- A failed game contributes no event, while other games continue.
- Fewer than 10 successfully analysed games stops before aggregation.
- Global Stockfish failure returns no event-based conclusion.
- Cancellation exposes no partial finding.

Automated verification:

- Batch fixtures cover minimum and maximum samples, mixed Rapid, per-game
  failure, global failure, duplicate start, cancellation, and event links.

Manual verification:

- Observe a real batch, trigger one controlled failure, and confirm progress,
  warning, and final successful-game counts.

### Dependencies

Slices 1–4.

### Main risk

Long analysis or partial failures create misleadingly incomplete event data or
an unusable user wait.

### Learning objective

Understand batch orchestration, truthful progress, partial-failure semantics,
and why a collection of events is still not a recurring finding.

## Slice 6: Aggregate events into zero or one recurring finding

### User outcome

Given deterministic events from multiple games, the product returns one
structured recurring finding or an honest no-finding result.

### Why this slice exists

This is the product's first longitudinal capability. It keeps cross-game logic
separate from Stockfish and event extraction so the evidence threshold can be
tested without running an engine.

### Included behaviour

- Aggregate `MaterialLossEvent` records across distinct games.
- Calculate event count, affected-game count, analysed-game count, and supported
  Rapid composition.
- Require evidence from at least three different games.
- Prevent multiple events in one game from satisfying the recurring threshold.
- Select stable representative evidence references.
- Return zero or one structured `RecurringFinding`.
- Return an explicit no-pattern or insufficient-evidence reason when the
  threshold is not met.

### Explicit exclusions

- Stockfish calls and board-event detection.
- LLM or free-form explanation.
- Practice advice.
- Multiple finding categories or ranking.
- Numeric confidence percentages.
- Psychological, personality, or time-pressure explanations.

### Input and output

- Input: Slice 5 deterministic events and batch metadata.
- Output: `RecurringFinding` or `NoFinding(reason)`.

### Acceptance criteria

Normal behaviour:

- Events from at least three distinct games can produce one finding.
- Event and affected-game counts are both correct and distinct.
- The finding contains resolvable evidence references and Rapid composition.
- Aggregation produces only the approved category.

Safe failures:

- Three events in one game return no finding.
- Events in only one or two games return insufficient evidence.
- Zero events return no pattern.
- Missing evidence references prevent finding creation.

Automated verification:

- Pure deterministic tests cover zero, one, two, and three-or-more affected
  games, repeated same-game events, stable evidence selection, and output
  schema.

Manual verification:

- Review a known fixture result and verify that it contains no engine-generated
  narrative or unsupported causal language.

### Dependencies

Slice 5.

### Main risk

Incorrect distinct-game counting or pressure to guarantee a result weakens the
approved evidence threshold.

### Learning objective

Understand longitudinal aggregation as application logic, no-finding as a
normal domain result, and evidence references as part of the finding contract.

## Slice 7: Inspect the evidence behind a recurring finding

### User outcome

The user can see the sample and evidence strength behind the recurring finding,
open every supporting position, and verify why each position qualifies.

### Why this slice exists

A structured finding becomes trustworthy only when users can inspect its
concrete game and position evidence.

### Included behaviour

- A finding overview showing analysed games, exact Rapid breakdown,
  affected-game count, threshold status, factual statement, candidate-pattern
  inference, sample limitations, and evidence links.
- Evidence detail showing game metadata, exact time control, user colour, move
  number, pre-move board, actual move, immediate opponent response, material
  consequence, player-oriented evaluation change, and detector explanation.
- Navigation between supporting positions and back to the finding overview.
- At most one engine-supported non-losing alternative without a long line.
- Reuse of the minimal board view introduced in Slice 3.

### Explicit exclusions

- Complete game browsing or PGN management.
- All mistakes, accuracy, evaluation graphs, or long principal variations.
- Editing, saving, exporting, or sharing evidence.
- A second finding or complete training plan.

### Input and output

- Input: Slice 6 finding, source PGN, event references, board facts, and engine
  facts.
- Output: an inspectable finding overview and bounded evidence detail.

### Acceptance criteria

Normal behaviour:

- Sample counts and Rapid composition match the finding structure.
- Every evidence link opens the correct game, move, and pre-move board.
- Actual move, immediate response, material change, and user-perspective
  evaluation are correct.
- Users can move between evidence positions and return to the overview.

Safe failures:

- A broken or incomplete evidence reference cannot support a displayed finding.
- If removing invalid evidence drops support below three games, the product
  returns insufficient evidence rather than a weakened finding.
- Evidence details make no psychological or time-pressure claim.

Automated verification:

- Integration tests cover finding-to-evidence resolution, board snapshots,
  user-perspective evaluation, navigation, and broken references.

Manual verification:

- Open at least three evidence positions, compare them with source PGN, and
  verify that the experience cannot expand into a full review or collection.

### Dependencies

Slices 1–6.

### Main risk

The evidence view expands into a general-purpose single-game engine review.

### Learning objective

Understand user-visible traceability, bounded evidence navigation, and the
separation between presenting facts and recomputing conclusions in the UI.

## Slice 8: Leave with one practice priority—or an honest no-finding result

### User outcome

The user completes the approved first-time journey and leaves with one clear,
template-based practice priority, or understands why the submitted sample did
not support a recurring finding.

### Why this slice exists

This completes the product value loop and integrates the previously developed
happy path, safe failures, temporary-session behaviour, and privacy disclosure
without expanding the feature set.

### Included behaviour

- Final landing, suitable-PGN, safety, and temporary-data copy.
- Clear separation of structured facts, product inference, and practice advice.
- The approved deterministic practice-priority template.
- Complete no-pattern and insufficient-evidence states.
- Final user-facing wording for analysis unavailable and partial failure.
- Same-browser temporary recovery for up to one hour.
- Session expiry and cancellation/deletion behaviour.
- No-account, no-saved-history, no-platform-credentials, and no-LLM disclosure.
- End-to-end happy-path and no-finding verification.

### Explicit exclusions

- LLM explanation or any LLM API.
- Accounts, permanent history, report export, or sharing.
- Weekly plans, progress tracking, dashboard, payments, or social features.
- Additional detectors or a second finding.
- Automatic platform access or synchronisation.

### Input and output

- Input: a real 10–20 game supported Rapid batch.
- Success output: one finding, evidence from at least three games, and one
  deterministic practice priority.
- No-result output: an understandable no-pattern, insufficient-evidence, or
  analysis-failure result without generic advice.

### Acceptance criteria

Normal behaviour:

- A target user completes the happy path without creating an account.
- Facts, inference, and advice remain visibly and semantically separate.
- The practice priority is produced only from the approved deterministic
  template.
- Users can return from the priority to its evidence.
- Refresh can recover a current session for up to one hour, after which the
  session is unavailable.
- Privacy and temporary-data wording matches verified behaviour.

Safe failures:

- No finding means no practice priority is manufactured.
- Stockfish failure does not fall back to LLM or generic coaching.
- Cancellation presents no partial finding.
- Expired data cannot be accessed.
- Any result lacking evidence from three valid games is no finding.

Automated verification:

- End-to-end tests cover the happy path, no pattern, too few games, partial
  engine failure, global engine failure, cancellation, refresh recovery, and
  expiry.
- Verification confirms that no LLM API, account, or saved-history dependency
  is required.

Manual verification:

- Complete the flow as a target user, explain the finding, open every evidence
  position, state the practice priority, and verify the absence of dashboard,
  history, sharing, and complete single-game review features.

### Dependencies

Slices 1–7.

### Main risk

Convenience and polish work silently introduce Later capabilities or obscure
an honest no-finding result.

### Learning objective

Understand how to validate a complete user outcome, why deterministic template
output is sufficient, and why privacy and no-finding behaviour are part of
product correctness.

## Enabling-work policy

| Enabling work | Placement |
| --- | --- |
| Minimal project skeleton, run command, test entry, health diagnostic | Slice 1 |
| PGN fixtures and parsing helpers for the selected library | Slice 1, expanded only when required |
| Parsed-game representation | Slice 1 |
| Player and eligible-sample representation | Slice 2 |
| Board-position mapping | Automated in Slice 1; first visible use in Slice 3 |
| Stockfish availability, configuration, and engine fixtures | Slice 3 |
| Engine-result representation | Slice 3 |
| Material-loss positive and negative fixtures | Slice 4 |
| `MaterialLossEvent` representation | Slice 4 |
| Batch progress and per-game result structure | Slice 5 |
| `RecurringFinding` and `NoFinding` representations | Slice 6 |
| Evidence resolution and bounded board view | Slice 7 |
| Temporary session recovery and final privacy behaviour | Slice 8 |
| Database schema and permanent storage | Deferred; not required by the MVP |
| LLM prompts or API integration | Excluded from the MVP |
| Broad design system or component library | Deferred until a slice demonstrates need |

No enabling task becomes a broad infrastructure-only phase. If a slice needs a
small prerequisite task, that task remains inside the slice and shares its
acceptance criteria.

## Must-Have coverage

| Approved Must Have | Slice coverage |
| --- | --- |
| Multi-game PGN input | Slice 1 |
| PGN validation and legal board reconstruction | Slice 1 |
| Target-player identification | Slice 2 |
| Completed Rapid filtering and visible exclusions | Slice 2 |
| Mixed supported Rapid sample and exact composition | Slice 2 |
| 10–20 game sample control and import summary | Slice 2 |
| Limited Stockfish post-game analysis | Slices 3 and 5 |
| Critical evaluation-loss positions | Slice 3 |
| One deterministic material-loss detector | Slice 4 |
| Full-batch event extraction | Slice 5 |
| Cross-game aggregation and three-game threshold | Slice 6 |
| Zero or one recurring finding | Slice 6 |
| Linked, inspectable position evidence | Slice 7 |
| Facts, inference, and advice separation | Slices 7 and 8 |
| One deterministic practice priority | Slice 8 |
| Honest progress, errors, and empty states | Introduced with each capability; integrated in Slice 8 |
| Temporary session and privacy behaviour | Slice 8 |

Every Must Have has at least one owning slice. Safe failures are implemented
with the capability that can fail rather than postponed entirely to the final
slice.

## Deferred capabilities

The following remain outside all approved slices:

- additional recurring-pattern detectors;
- multiple findings or ranking across categories;
- long-term improvement tracking;
- separate Blitz, Bullet, or Classical analysis;
- account creation and permanent saved history;
- automatic Chess.com or Lichess synchronisation;
- web scraping or chess-platform credentials;
- browser extensions;
- LLM-written explanations or chess findings;
- dashboards, evaluation graphs, accuracy, or complete single-game review;
- general PGN collections, editing, or export;
- personalised weekly plans or complete coaching curricula;
- coach-facing workflows;
- mobile apps, payments, social features, or public player databases;
- production-scale infrastructure not required to validate the MVP.

## Remaining assumptions

- One upload slice can support both a multi-game file and multiple files without
  obscuring the first learning loop.
- Temporary diagnostic outputs in Slices 3–6 can support review without
  becoming public product features.
- Immediate loss of any non-pawn piece is a useful initial material boundary
  when combined with evaluation and exclusion rules.
- Batch event extraction and cross-game aggregation benefit from separate
  review and test boundaries.
- Deferring one-hour session recovery to Slice 8 will not block earlier engine
  and batch learning.
- `python-chess` is a viable candidate for parsing and reconstructing the
  approved PGN subset; the library choice and exact supported feature boundary
  still require the minimal technical decision and explicit fixtures.
- Stockfish can analyse the approved sample within a user-acceptable wait; the
  actual analysis budget remains to be validated.
- Mixed supported Rapid controls do not make the first detector misleading.
- Three affected games provide a useful candidate-recurring threshold for the
  initial product test.
- The approved deterministic practice template is specific enough to guide a
  real next action.

## Completion rule

The MVP stops expanding when Slice 8 passes its automated and manual acceptance
criteria for both the evidence-backed finding path and the honest no-finding
path. At that point the product enters target-user validation. Deferred
capabilities do not move into the MVP merely because their foundations now
exist.
