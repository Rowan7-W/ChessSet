# ChessSet

ChessSet is a documentation-first learning project for practicing disciplined
agentic coding while designing a post-game, PGN-based longitudinal chess
reflection tool for beginner and intermediate players.

The intended product will help players examine recurring weaknesses across
multiple completed games, connect conclusions to concrete game and position
evidence, and identify a small number of actionable training priorities. PGN
is the initial data input, not the product's main value.

## Current status

The repository currently contains project documentation only.

No frontend framework, backend framework, database, or deployment platform has
been selected. No product dependencies or product code have been added.

Cross-game analysis, recurring-pattern detection, Stockfish integration,
training recommendations, and longitudinal progress tracking are product
direction only; none has been implemented.

The first MVP boundary has been approved and documented, but implementation
has not started.

## Project goals

- Learn a repeatable agentic coding workflow.
- Turn product assumptions into explicit, reviewable documents.
- Make architectural decisions incrementally.
- Build the product through small, verifiable slices.
- Keep the repository understandable as it grows.
- Restrict analysis to completed, user-uploaded games and ground future
  conclusions in structured data and specific game evidence.

## Documentation

- [`AGENTS.md`](AGENTS.md) — working rules for agents and contributors.
- [`docs/product-brief.md`](docs/product-brief.md) — initial product direction,
  scope, and open questions.
- [`docs/mvp.md`](docs/mvp.md) — approved first-MVP boundary, validation goal,
  and explicit exclusions.
- [`docs/user-flow.md`](docs/user-flow.md) — approved first-time MVP journey,
  states, filtering behaviour, and recovery paths.
- [`docs/roadmap.md`](docs/roadmap.md) — approved MVP vertical-slice sequence,
  acceptance criteria, and scope coverage.
- [`docs/decisions/`](docs/decisions/) — architectural decision records.
- [`docs/decisions/001-pgn-first.md`](docs/decisions/001-pgn-first.md) —
  accepted PGN-first direction.

## Development

Development tooling has not been selected yet.

The first MVP product boundary is defined in [`docs/mvp.md`](docs/mvp.md), and
its implementation order is defined in [`docs/roadmap.md`](docs/roadmap.md).
Frontend and backend frameworks, packaging, storage, and deployment remain
undecided. The approved responsibility boundaries assign PGN parsing and board
state to a chess library, Stockfish evaluation to the engine, event extraction
and aggregation to deterministic application logic, and explanations to
templates; no LLM API is required. `python-chess` is the current PGN-library
candidate and awaits confirmation in the minimal technical-decision stage.
