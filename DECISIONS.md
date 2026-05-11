# Architectural Decisions

Use this file to record important decisions for the repository.

## ADR format

Each entry should include:
- date
- decision
- context
- options considered
- rationale
- consequences

## Example decision log

### 001 — Use Next.js for the example app
- **Date:** 2026-05-10
- **Decision:** Build the example app with Next.js and TypeScript.
- **Context:** The repository needs both UI and API examples in a single, easy-to-run codebase.
- **Rationale:** Next.js keeps the demo compact while still supporting realistic full-stack patterns.
- **Consequences:** API and UI stay close together; future extraction is still possible.

### 002 — Use PostgreSQL and Prisma
- **Date:** 2026-05-10
- **Decision:** Store Todos and related records in PostgreSQL via Prisma.
- **Context:** The example needs a real persistence layer for migrations and data modeling.
- **Rationale:** This gives a realistic developer workflow for schema changes and tests.
- **Consequences:** The repo includes migrations and database setup as first-class concerns.

### 003 — Use worktrees for parallel changes
- **Date:** 2026-05-10
- **Decision:** Prefer Git worktrees for separate tasks or concurrent agent sessions.
- **Context:** AI-assisted work often spans multiple isolated tasks.
- **Rationale:** Worktrees reduce context collisions and branch conflicts.
- **Consequences:** Scripts and docs should assume isolated task directories.
