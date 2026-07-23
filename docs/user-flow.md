# MVP User Flow

## Status

Approved — Stage 1.3

## Purpose and scope

This document defines the complete first-time user journey for the approved
MVP, from opening the product to leaving with one understandable,
evidence-backed practice priority or an honest insufficient-evidence result.

It defines user-facing behaviour, transitions, disclosures, and recovery
paths. It does not select a frontend or backend framework, design a database,
or describe an implementation roadmap.

`docs/product-brief.md` defines the product direction. `docs/mvp.md` is the
source of truth for the approved MVP boundary. This flow must not silently add
Later items or explicit non-goals from that document.

The MVP produces zero or one recurring finding. It does not produce a second
finding, a dashboard, a complete single-game review, or a saved report history.

## Flow principles

- Explain the product and its safety boundary before accepting data.
- Require the user to identify themselves explicitly.
- Treat `10+0`, `10+5`, and `15+10` as supported Rapid games in one MVP sample.
- Preserve and disclose the sample's exact time-control composition.
- Automatically exclude Bullet, Blitz, Classical, unknown-time-control, and
  otherwise ineligible games, with visible reasons.
- Let users confirm the sample before starting Stockfish analysis.
- Prefer no conclusion over a generic or weakly supported finding.
- Keep structured facts, product inference, and practice advice separate.
- Keep evidence navigation narrow enough to avoid becoming a PGN manager or
  complete single-game review.

## Primary happy path

### 1. Understand the product

The user opens the product and learns that it analyses multiple completed
Rapid games to identify at most one evidence-backed recurring material-loss
pattern and one practice priority.

The landing state states that the product:

- analyses completed games only;
- does not provide live-game assistance or real-time engine evaluation;
- does not access chess-platform accounts or credentials;
- does not scrape chess websites;
- does not send PGN or chess findings to an LLM; and
- is not a PGN manager or complete single-game engine review.

The primary action is to prepare or upload PGN. No account creation is shown.

### 2. Learn what PGN is suitable

Before selecting files, the user sees a concise input checklist:

- one `.pgn` file containing multiple games, or multiple `.pgn` files;
- completed standard-chess games;
- recent games are preferred;
- supported Rapid controls are `10+0`, `10+5`, and `15+10`;
- the file may contain a mixture of those supported Rapid controls;
- at least 10 and at most 20 eligible games will be analysed; and
- active games must not be uploaded while play is in progress.

The user can open brief, static export help for common PGN-compatible sources.
Help does not log in, request credentials, scrape pages, or automatically fetch
games.

### 3. Review temporary-data disclosure

Before upload, the user is told that:

- the selected PGN is uploaded only for this post-game analysis;
- no account or permanent report history is created;
- PGN and current-session results may be retained for up to one hour to allow
  same-browser refresh recovery;
- temporary data expires and is deleted after that window;
- cancelling requests deletion of the incomplete analysis data;
- data is not sent to an LLM; and
- chess-platform credentials are never requested.

The disclosure must reflect the behaviour actually implemented before the
product is released. It must not make vague promises such as "deleted
immediately" or "fully private" without verified behaviour.

### 4. Upload PGN

The user selects one multi-game PGN or multiple PGN files in one submission.
The product shows the selected file names and begins parsing a single upload
batch. Duplicate submission controls prevent the same user action from
starting multiple visible imports.

Unsupported file types and empty files are rejected before analysis. A
malformed game does not invalidate other games that can be parsed safely.

### 5. Parse games and derive player candidates

The product parses legal games, reconstructs positions, identifies malformed
or duplicate entries, and reads available PGN metadata. It derives candidate
player names from the `White` and `Black` headers of parsable games.

The user sees how many games were parsed and how many entries could not be
read. No engine analysis starts yet.

### 6. Confirm player identity

The product presents candidate names with:

- their original displayed spelling;
- the number of games in which each name appears; and
- counts as White and Black.

Names differing only by letter case or surrounding whitespace may be grouped
for selection while preserving their original values for traceability. Other
similar names remain separate.

The product may mark a likely candidate but never confirms one silently. The
user selects exactly one normalised name and explicitly confirms that only
moves played under that name should be analysed.

### 7. Filter eligible completed Rapid games

After identity confirmation, the product automatically filters the games.

It accepts eligible completed `10+0`, `10+5`, and `15+10` games involving the
confirmed player into one Rapid sample. It does not require the user to split
those controls or upload a homogeneous file.

It automatically excludes ineligible games, including `1+0` Bullet games,
other Bullet or Blitz games, Classical games, unknown time controls, unfinished
games, games from the wrong player, very short games, duplicates, malformed
games, and unsupported variants.

The product preserves each accepted game's exact time control. Combining the
three supported Rapid controls is an approved MVP simplification and a working
hypothesis, not a claim that the controls are analytically equivalent.

### 8. Review the import summary

Before analysis, the user sees:

- the confirmed player name;
- the number of eligible games;
- a breakdown of accepted `10+0`, `10+5`, and `15+10` games;
- the available date range;
- accepted-with-warning counts;
- excluded counts grouped by reason; and
- the final sample that will be analysed.

If more than 20 eligible games have reliable dates, the product selects the
most recent 20 and labels the remainder as excluded by the MVP sample limit.
If more than 20 are eligible but reliable dates cannot establish recency, the
product asks for a narrower upload instead of selecting arbitrary games.

The MVP does not provide per-game include/exclude controls. The user may change
the confirmed identity or upload a different batch.

### 9. Start analysis explicitly

The analysis action is enabled only when 10–20 eligible games remain. Its label
includes the sample size, for example `Analyse 14 completed Rapid games`.

The user starts analysis explicitly. The product freezes the reviewed sample,
disables duplicate submission, and starts post-game Stockfish analysis. It
does not connect to any live game or platform account.

### 10. Follow honest analysis progress

The product communicates real, coarse stages rather than fabricated precision:

1. Preparing eligible games
2. Analysing completed positions with Stockfish
3. Checking repeated material-loss evidence
4. Preparing the result

It may show a truthful count such as `8 of 14 games analysed`. It does not show
a percentage or remaining-time estimate unless that value can be measured
reliably.

The user can cancel. Cancellation discards incomplete findings, requests
deletion of temporary analysis data, and returns to the import state. Partial
results are never presented as a recurring finding.

### 11. Review the finding overview

When evidence meets the approved threshold, the product shows one finding
overview containing:

- total analysed games;
- the `10+0`, `10+5`, and `15+10` sample breakdown;
- date range and relevant missing-data warnings;
- the repeated immediate material-loss finding;
- the number of distinct supporting games;
- a short structured-fact statement;
- a separate product inference;
- one deterministic practice priority;
- links to every displayed evidence position; and
- limitations of the sample and conclusion.

The product does not display a secondary finding or a numeric confidence score.
It states observable evidence strength, for example `Observed in 3 distinct
games; meets the MVP evidence threshold`.

### 12. Inspect supporting evidence

The user opens a supporting position and sees:

- game metadata and exact time control;
- the user's colour and move number;
- the board immediately before the candidate mistake;
- the actual move;
- the opponent's immediate material-winning response;
- material and Stockfish evaluation changes from the user's perspective;
- why the position satisfies the detector rule; and
- how this position contributes to the cross-game pattern.

The user can inspect the mistake, immediate consequence, and limited nearby
context. At most one engine-supported non-losing alternative may be shown to
demonstrate that the material loss was avoidable. No long engine line, complete
evaluation graph, accuracy score, or list of all game mistakes is shown.

The user can move between supporting positions and return directly to the
finding overview.

### 13. Understand the practice priority

The overview clearly separates:

1. **Structured facts:** material was lost immediately, evaluation changed,
   and the event appeared in several games.
2. **Product inference:** this may be a recurring material-safety weakness
   worth prioritising in the submitted sample.
3. **Practice priority:** use a pre-move check focused on the opponent's checks,
   captures, and attacks on loose pieces, and practise hanging or undefended
   piece positions.

The product does not claim carelessness, lack of attention, time pressure,
personality, or a guaranteed rating improvement.

### 14. Leave the session

The user leaves with one practice priority. The product does not ask the user
to create an account, save a report, share results, or begin a long-term plan.

The user is reminded that the MVP does not create permanent history. The
current analysis can be recovered in the same browser for up to one hour; after
expiry, the user must upload PGN again.

## Required screens and states

| Screen or state | Single responsibility | Information shown | Actions | Exit | Essential |
| --- | --- | --- | --- | --- | --- |
| Landing and upload | Explain the product and collect PGN | Value, suitable input, safety and data disclosure | View help, choose files | Upload begins | Yes |
| Parsing | Establish what can be read | Files, parsed count, malformed count | Wait or cancel import | Parsing succeeds or fails | Yes |
| Player identification | Confirm whose moves to analyse | Candidate names, game counts, White/Black counts | Select one, confirm, re-upload | Identity confirmed | Yes |
| Import summary | Confirm the eligible sample | Player, accepted Rapid breakdown, warnings, exclusions, date range | Change identity, re-upload, start analysis | Analysis starts | Yes |
| Analysis progress | Communicate honest post-game processing | Real stage, completed-game count, recoverable warnings | Cancel | Finding, no finding, or failure | Yes |
| Finding overview | Present the single prioritised result | Sample, facts, inference, priority, limitations, evidence links | Open evidence | Evidence detail or session end | Yes |
| Evidence detail | Make one evidence position inspectable | Board, moves, consequence, evaluation, material, metadata, detector explanation | Limited navigation, change evidence, return | Finding overview | Yes |
| Recoverable error | Explain a failure without fabricating a result | What failed, what remains valid, data status | Retry, return, re-upload | Previous valid state | Yes |
| No suitable games | Explain why no eligible Rapid games remain | Exclusion categories and accepted controls | Re-upload, view PGN help | New upload | Yes |
| Too few games | Explain the sample shortfall | Eligible count and number still needed | Re-upload | New upload | Yes |
| No reliable pattern | End honestly without a finding | Analysed sample and unmet evidence threshold | End or analyse another batch | New upload or session end | Yes |

No global dashboard, settings area, collection navigation, report history, or
account screen is required.

## PGN onboarding

The minimum onboarding guidance states:

- accepted files use the `.pgn` extension;
- a file may contain one or many game records, and multiple files may be
  selected together;
- the product needs multiple completed standard-chess Rapid games;
- supported Rapid controls are `10+0`, `10+5`, and `15+10`, and they may be
  mixed in the uploaded batch;
- at least 10 eligible games are required and at most 20 are analysed;
- recent games are preferred;
- files may come from Chess.com, Lichess, or another PGN-compatible source;
- no active game should be uploaded while play is in progress; and
- no chess-platform login or credentials are required.

Platform export help remains brief and static. It may link to external help but
does not perform automatic access, synchronisation, or scraping.

## Player identification

Candidate names are derived from `White` and `Black` headers in parsable games.
The product groups case-only and surrounding-whitespace differences for
selection but preserves original values. It does not use fuzzy matching to
merge similar usernames.

The user selects exactly one name. Multiple aliases cannot be combined in one
MVP analysis. If the user has games under different usernames, they must
analyse those identities separately.

If player headers are missing, no identity is preselected. A manually entered
name is accepted only when it matches a parsed header under the approved
normalisation rules. If no reliable match exists, the product stops and asks
for PGN containing player names.

Before analysis begins, the import summary repeats the selected identity and
its White/Black game counts so the user can correct a mistake.

## Game validation and filtering

### Accepted

- legal, parsable, completed standard-chess games;
- confirmed player appears as White or Black;
- time control is `10+0`, `10+5`, or `15+10`;
- game reaches at least 10 full moves; and
- game is not a duplicate.

### Accepted with warnings

- missing per-move `%clk`: analyse, but make no time-pressure claim;
- missing date: analyse, but do not claim the finding represents current play;
  and
- missing rating: analyse without rating-based interpretation.

### Automatically excluded

- Bullet, including `1+0`;
- Blitz and Classical;
- missing or unsupported time-control metadata;
- unfinished, unknown-result, or aborted games;
- games where the confirmed player does not appear;
- games ending before 10 full moves;
- duplicate games;
- malformed or illegal game records; and
- non-standard variants.

### Sample-limit handling

- Analyse all eligible supported Rapid controls together when 10–20 games
  remain.
- With more than 20 eligible games and reliable dates, analyse the most recent
  20.
- With more than 20 eligible games and insufficient date information, ask for
  a narrower upload rather than selecting arbitrary games.
- Do not offer per-game inclusion or exclusion controls.

### Import summary

The summary shows accepted, warning, and excluded counts. Exclusions are
grouped by reason, and the supported Rapid sample is broken down by exact time
control. The summary explains that mixed Rapid analysis is an MVP simplification
and that no time-pressure conclusion will be made from the mixture.

## Analysis progress

Analysis begins only after the user reviews the import summary and starts it
explicitly. The start action is disabled after use to prevent duplicate
submissions.

Progress uses real stage names and, when available, a real processed-game
count. It avoids unverified percentages and completion estimates.

If one game fails Stockfish analysis, the product excludes that game from
analytical evidence, reports the failure, and continues. A finding is allowed
only if at least 10 successfully analysed games remain and at least three
distinct games support it. Otherwise, the result is insufficient evidence.

If Stockfish is unavailable for the batch, the product provides no finding and
offers a retry. It does not fall back to engine-free generic advice.

Cancelling returns to the import state, discards all incomplete findings, and
requests deletion of temporary analysis data. A refresh in the same browser
may recover the current session for up to one hour. After expiry, the user must
upload again.

## Findings overview

The findings overview contains zero or one finding.

When a finding exists, it shows:

- the analysed game count and exact Rapid-control breakdown;
- the date range and missing-data limitations;
- the repeated immediate material-loss title;
- the number of distinct games and evidence positions;
- a factual description of the observable event;
- a separate statement that it may be a recurring weakness worth prioritising;
- one deterministic practice priority;
- a link to every displayed evidence position; and
- a limitation stating that the result applies to this sample and does not
  diagnose a psychological cause.

The overview does not use a numeric confidence score. It may state that the
finding meets the MVP evidence threshold and show the underlying counts.

## Evidence detail

Each evidence detail includes:

- opponent, date, result, exact time control, user colour, and move number;
- board position before the user's move;
- actual move and opponent's immediate material-winning response;
- material change and Stockfish evaluation change from the user's perspective;
- a short explanation of why the position satisfies the detector;
- its position within the cross-game evidence set; and
- a clear return path to the finding overview.

Navigation is limited to the mistake, immediate consequence, and enough nearby
context to understand the evidence. At most one non-losing alternative may be
shown without a long engine line.

The evidence detail does not include a complete engine review, full-game
accuracy, an evaluation graph, all mistakes, or unrestricted collection
browsing.

## Error, empty, and low-confidence paths

| Case | User-facing explanation | Next action | Finding allowed |
| --- | --- | --- | --- |
| Unsupported file type | Only `.pgn` is accepted | Choose PGN | No |
| Empty file | The file contains no data | Choose another file | No |
| Entire file malformed | No legal game record could be parsed | Re-export or view help | No |
| Some games malformed | Valid and invalid counts are shown | Continue if sample remains eligible | Only if thresholds remain met |
| No games parsed | No PGN game records were found | Check or replace input | No |
| Player cannot be identified | No confirmed name matches parsed headers | Select a valid name or re-export | No |
| No suitable Rapid games | All games were excluded, with reasons | Upload supported completed Rapid | No |
| Bullet mixed into upload | Bullet games were ignored and counted | Continue if enough Rapid remains | Bullet never contributes |
| Too few eligible games | Show the count and how many more are needed | Upload more comparable games | No |
| More than 20 with missing dates | Recency cannot be determined safely | Upload a narrower batch | No |
| Stockfish unavailable | Engine analysis could not run | Retry | No |
| Partial game-analysis failure | Failed-game count and remaining sample are shown | Continue only if thresholds remain met | Conditional |
| No recurring pattern | No event met the three-game threshold | End or try another batch | No |
| Evidence appears in only one or two games | Evidence is insufficient to call recurring | End or try another batch | No |
| Ambiguous sacrifice or exchange | The event could not be classified reliably | Exclude that evidence | No for that evidence |
| Session expired | Temporary data is no longer available | Upload again | No |

`No recurring pattern` does not mean that the user has no weaknesses. It means
only that this detector did not produce sufficient evidence in this sample.

## Privacy and temporary-data communication

Before upload, the product states that PGN is uploaded only for the requested
post-game analysis. No chess-platform account or credential is requested, and
the data is not sent to an LLM.

The MVP provides no permanent account history. Temporary PGN, progress, and
result data may remain available in the same browser for up to one hour so an
accidental refresh can recover the current session. The product deletes the
temporary data after expiry. Cancellation requests deletion without presenting
partial results.

The implementation must verify these disclosures before release. If technical
validation requires a different processing or deletion behaviour, the product
documents must be revised and approved before the user-facing claim changes.

## Known assumptions and deferred decisions

### Known assumptions to validate

- Combining `10+0`, `10+5`, and `15+10` lowers onboarding friction without
  making the material-loss finding misleading.
- Showing the exact Rapid composition and avoiding time-pressure claims is
  sufficient disclosure for the MVP.
- Automatic exclusion of Bullet, Blitz, and other ineligible games is clearer
  than asking the user to curate individual games.
- Case-only player-name normalisation is useful without merging unrelated
  identities.
- Selecting the most recent 20 dated games is understandable when a batch is
  too large.
- One hour is sufficient for analysis and accidental-refresh recovery.
- One bounded engine alternative improves trust without turning evidence into
  a complete single-game review.

### Deferred decisions and validation

- exact detector material and evaluation thresholds;
- Stockfish analysis budget and acceptable wait time;
- the precise PGN feature subset and parser behaviour;
- evidence behaviour when dates or time-control metadata are inconsistent;
- whether mixed supported Rapid controls materially change detector precision;
- the verified mechanism for temporary deletion and cancellation; and
- whether future validated products should separate Rapid controls.

These decisions must not add accounts, permanent history, LLM coaching,
platform sync, or additional detectors to the MVP without explicit approval.

## MVP consistency boundary

Every Must Have capability in `docs/mvp.md` appears in this flow: multi-game
PGN input, player confirmation, Rapid filtering, import summary, limited
Stockfish analysis, one detector, zero or one finding, inspectable evidence, a
deterministic practice priority, and honest error and empty states.

The flow adds no account, permanent report history, platform integration,
browser extension, LLM explanation, progress tracking, payment, social
feature, or second detector.

To avoid becoming a PGN manager, the MVP has no collection, PGN editing,
per-game curation, or export workflow. To avoid becoming a complete single-game
review, evidence navigation is limited to the position, immediate consequence,
and one bounded alternative.
