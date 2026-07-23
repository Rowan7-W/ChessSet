# Product Brief

## Working title

ChessSet

## Status

Draft

## Purpose

ChessSet is a learning project for developing a post-game, PGN-based
longitudinal chess reflection tool through disciplined agentic coding.

The project should produce something genuinely useful while also making the
development process understandable: assumptions are written down, decisions
are reviewable, and implementation proceeds in small verified steps.

## Problem statement

Beginner and intermediate online chess players can review individual games yet
still struggle to understand which weaknesses recur across many games. Without
regular access to a private coach, engine output and one-game reviews often
leave them with too many observations and too little guidance about what to
train next.

ChessSet aims to connect recurring findings to concrete games and positions so
that a player can focus on a small number of evidence-backed, actionable
training priorities and, later, see whether those weaknesses improve over
time.

## Initial hypothesis

A useful starting point is a multi-game reflection workflow. A player uploads
PGN files for multiple completed games. Deterministic chess logic and Stockfish
analysis identify candidate recurring weaknesses; the product connects every
important conclusion to structured findings and specific game and position
evidence, then suggests a small number of training priorities.

PGN is the initial data input and interoperability boundary, not the core
product value. Longitudinal progress tracking is part of the longer-term
direction and need not be present in the first slice.

This hypothesis remains unvalidated. No analysis capability, Stockfish
integration, recurring-pattern detection, recommendations, or progress
tracking has been implemented.

## Initial target user

The initial target user is:

- a beginner or intermediate online chess player;
- primarily playing Rapid games;
- already reviewing individual games but struggling to understand recurring
  weaknesses across many games;
- without regular access to a private coach; and
- wanting a small number of evidence-backed, actionable training priorities.

The initial MVP does not target coaches, chess developers, tournament database
managers, or every possible chess user.

## Intended core workflow

The intended workflow is:

1. The player uploads PGN files containing multiple completed games.
2. The system derives structured game and position evidence using
   deterministic chess logic and Stockfish analysis.
3. The system identifies candidate patterns that recur across games.
4. The player receives a small number of conclusions and actionable training
   priorities, each linked to supporting games and positions.
5. In a later product stage, the player can compare subsequent games to see
   whether identified weaknesses are improving.

This workflow states product intent, not implemented behavior. It does not yet
select a user interface, application architecture, storage system, chess
library, engine integration method, or LLM.

## Goals

- Help the initial target user understand recurring weaknesses across multiple
  completed games.
- Support every important analytical conclusion with structured data and
  specific game and position evidence.
- Turn supported findings into a small number of actionable training
  priorities.
- Use user-uploaded PGN as the MVP input without requiring platform access.
- Preserve user-supplied chess data predictably and make invalid or unsupported
  input understandable.
- Develop the product through small, testable increments.
- Use the project to establish a disciplined human–agent workflow.

## Non-goals for the initial stage

- Choosing a frontend or backend framework.
- Accounts or access to a user's Chess.com account or credentials.
- Chess.com API integration or scraping Chess.com pages.
- Live play, live-game assistance, or real-time engine evaluation and best
  moves during active play.
- Building a chess engine.
- Replacing deterministic chess logic or Stockfish evaluation with LLM chess
  judgment.
- Acting primarily as a PGN editor, PGN collection manager, general chess
  database, or single-game engine review.
- Cloning Chess.com or another chess platform.
- Creating a complete chess database platform.
- Supporting every PGN variation or extension immediately.
- Payments, social features, collaboration, or cloud synchronization.
- Broad chess-style or personality claims that are not grounded in explicit,
  reproducible evidence.
- Longitudinal progress tracking before the cross-game analysis workflow is
  validated.

## Product principles

- Interoperability over lock-in.
- Clear behavior over hidden automation.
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
- Do not access a user's Chess.com account or credentials in the MVP.
- Use user-uploaded PGN files as the MVP data source.
- Use Stockfish for chess evaluation. An LLM must not independently evaluate
  moves or invent chess findings.
- Make every analytical claim traceable to structured data and specific game
  and position evidence.

## Success criteria for the first product slice

The first slice should have:

- A small set of completed, user-uploaded Rapid-game PGNs as input.
- One narrowly defined class of cross-game finding.
- Explicit structured evidence linking each conclusion to supporting games and
  positions.
- A small, clearly bounded output for the initial target user.
- Explicit acceptance examples.
- A repeatable verification method.
- No unrelated supporting platform work.

Quantitative success measures will be added after the first slice and its
intended learning outcome are defined.

## Open questions

1. Which single class of recurring weakness should the first slice detect?
2. How many games are needed before a pattern can be described as recurring?
3. Which structured evidence and confidence rules must support a conclusion?
4. Which PGN features are required for the initial Rapid-game dataset?
5. What Stockfish analysis depth or time budget is appropriate for the first
   slice?
6. Must the product preserve the original PGN text exactly, or only preserve
   its chess meaning?
7. Is the first experience intended for local, desktop, web, command-line, or
   another environment?
8. Is local persistence required for the first useful slice?
9. What accessibility, privacy, and offline-use expectations apply?
