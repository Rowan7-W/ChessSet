# ADR 001: Adopt a PGN-first product direction

## Status

Accepted

## Context

ChessSet needs an initial boundary that is meaningful to chess users without
requiring the complete product or technical architecture to be designed
upfront.

Portable Game Notation (PGN) is a widely used text format for recording chess
games and related metadata. Beginning with user-uploaded PGN gives the project
a portable input boundary that can be described with examples and verified
independently of a particular chess platform, interface, or framework.

This product's intended value is longitudinal reflection across multiple
completed games, not PGN management. PGN-first allows the MVP to explore that
value without scraping Chess.com pages, handling platform credentials, or
depending initially on Chess.com API access, policy, availability, or legal
terms.

However, "PGN-first" can be interpreted too broadly. It should not
automatically mean that raw PGN text is the application's permanent internal
data model, that every PGN extension must be supported immediately, or that
the first product must be a full game database.

## Decision

ChessSet will treat user-uploaded PGN files as the MVP data source and
first supported interchange format. PGN will supply multiple completed games
for cross-game analysis; it will not define the product's main value.

MVP acceptance examples should use concrete PGN games as inputs and evidence
fixtures where appropriate.

The MVP will remain platform-independent and restricted to post-game analysis.
It will not scrape Chess.com, access platform accounts or credentials, depend
on initial Chess.com API integration, or support analysis during active play.

The project will not yet decide:

- the internal domain model;
- the persistence format;
- whether original source text must be preserved byte-for-byte;
- the user interface or application architecture;
- the exact PGN feature subset and parsing behaviour;
- the Stockfish integration method, analysis budget, and structured evidence
  model.

Those choices require separate follow-up decisions before implementation.

The approved Stage 1.4 responsibility boundary assigns PGN parsing, legal move
validation, and board-state reconstruction to a dedicated chess library.
`python-chess` is the current candidate, but the library choice remains
unconfirmed until the minimal technical-decision stage. This decision does not
select that library, the exact supported PGN feature subset, or the
source-preservation policy.

## Consequences

### Positive

- The project begins with a real, portable chess format.
- Requirements can be expressed through small input and output examples.
- Early behavior can be tested without committing to a UI framework.
- Users are less likely to be locked into a proprietary representation.
- The scope creates a natural path toward incremental implementation.
- The MVP remains independent of a specific chess platform.
- The first slice avoids web scraping, user credentials, and an initial
  Chess.com API, policy, availability, or legal dependency.
- The data boundary naturally restricts the product to completed-game
  analysis.

### Negative

- PGN contains edge cases and variations in real-world files.
- Parsing and serialization may become more complex than a simple demo
  suggests.
- Users may assume broad compatibility before the supported subset is defined.
- Preserving exact source text may conflict with normalized output.

## Guardrails

- Do not claim full PGN compatibility without explicit compatibility tests.
- Define and test the supported PGN subset before claiming compatibility or
  implementing unsupported parsing behaviour.
- Preserve unsupported data when practical; otherwise surface the limitation.
- Keep interchange-format decisions separate from internal storage decisions.
- Use representative examples, including malformed input, during design.
- Accept user-uploaded PGN files in the MVP; do not scrape Chess.com or access
  user accounts and credentials.
- Analyse completed games only. Never implement live-game assistance or show
  real-time engine evaluation or best moves during active play.
- Use deterministic chess logic and Stockfish for chess evaluation. An LLM
  must not independently evaluate moves or invent chess findings.
- Trace every analytical claim to structured data and specific game and
  position evidence.

## Alternatives considered

### Define the UI first

Rejected for now because it would encourage framework and interface decisions
before the core user workflow is known.

### Use a proprietary game representation first

Rejected because it would reduce interoperability and introduce unnecessary
product-specific decisions at the start.

### Support multiple chess formats immediately

Rejected because it would broaden the initial scope before one workflow has
been validated.

### Integrate directly with Chess.com first

Rejected for the MVP because it would introduce account access, credentials,
platform coupling, and API, policy, availability, and legal dependencies before
the cross-game reflection hypothesis has been validated.

## Follow-up decisions

The approved product-level MVP boundaries, including the first detector,
sample limits, supported Rapid controls, session model, and explanation policy,
are defined in `docs/mvp.md`.

Before implementation, decide:

1. Whether exact PGN source preservation is required.
2. The PGN parsing library, supported feature subset, and parsing behaviour.
3. The Stockfish analysis budget and integration approach.
4. The structured evidence representation and validated detector thresholds.
5. The technical acceptance fixtures needed to verify those choices.
