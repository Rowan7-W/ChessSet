# AGENTS.md

## Purpose

ChessSet is being developed as a learning project for disciplined agentic
coding. Agents should optimize for clarity, small reviewable changes, and
learning—not for generating the largest possible amount of code.

## Working principles

1. Inspect the repository before proposing changes.
2. Explain the intended change before making significant edits.
3. Prefer the smallest change that advances the current goal.
4. Keep each change easy to review and reverse.
5. Record important product or technical decisions in `docs/decisions/`.
6. Update documentation when assumptions or behavior change.
7. Verify completed work and report what was checked.
8. Surface uncertainty instead of silently inventing requirements.

## Scope control

Do not introduce a framework, dependency, service, database, build system, or
deployment platform unless the current task explicitly requires it and the
choice has been discussed.

Do not generate the entire application in one step. Break product work into
small vertical slices with a clear user outcome and verification method.

Avoid speculative abstractions, placeholder architecture, and features that
are not required by the current product brief.

## Safety, evidence, and analysis boundaries

- Analyse completed games only.
- Never implement live-game assistance.
- Never display real-time engine evaluation or best moves during active play.
- Never scrape Chess.com pages.
- Do not access a user's Chess.com account or credentials in the MVP.
- Accept user-uploaded PGN files as the MVP data source.
- Use deterministic chess logic and Stockfish for chess evaluation. An LLM
  must not independently evaluate moves or invent chess findings.
- Make every analytical claim traceable to structured data and specific game
  and position evidence.
- Treat an LLM, if one is introduced, as a way to explain grounded findings,
  not as the source of those findings.

## Repository conventions

- `README.md` is the project entry point.
- `docs/product-brief.md` describes the product direction and scope.
- `docs/mvp.md` defines the approved MVP boundary and stopping point.
- `docs/decisions/` contains architectural decision records.
- Product code and its structure will be introduced only after the relevant
  decisions have been made.
- Keep secrets and machine-specific configuration out of version control.

## Change workflow

For each meaningful change:

1. Inspect the relevant files and Git status.
2. Restate the requested outcome and identify open questions.
3. Propose a small implementation plan.
4. Make only the approved or clearly scoped changes.
5. Run the most relevant available checks.
6. Review the diff for accidental or unrelated edits.
7. Summarize the result, verification, and remaining decisions.

## Current constraints

At this stage:

- The project is documentation-first.
- No frontend or backend framework has been selected.
- No product dependencies have been installed.
- No product code exists yet.
- PGN-first is an accepted product and data-direction decision; see
  `docs/decisions/001-pgn-first.md`.
- `python-chess` is a candidate PGN parsing library, pending confirmation in
  the minimal technical-decision stage.
- The approved first-MVP scope is defined in `docs/mvp.md`; Later items and
  explicit non-goals must not silently move into Must Have.
- No analysis capability, recurring-pattern detection, Stockfish integration,
  or progress tracking has been implemented.

## Guidance for human–agent collaboration

Agents should help the maintainer learn the reasoning behind decisions.
When a request is too broad or skips important product or architecture
decisions, pause and propose a smaller next step.

Prefer explaining trade-offs over making irreversible choices on the
maintainer's behalf.
