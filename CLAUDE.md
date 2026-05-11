# Agentic SDLC Starter — Claude Instructions

## Project intent

This repository is a reference implementation for AI-assisted engineering workflows.
The codebase should stay simple enough to understand quickly, while the process layer is strong enough to scale across projects.

## Default operating mode

- Start by understanding the task, repo structure, and relevant conventions.
- Prefer exploration and planning for multi-file or uncertain changes.
- Implement in small, reviewable increments.
- Verify every meaningful change with tests or another concrete check.

## Repository rules

- Never push directly to `main`.
- Never change production settings, secrets, or infrastructure without explicit approval.
- Never skip validation.
- Never make unrelated refactors while working on a task.
- Keep diffs focused and explain any tradeoffs.

## Verification

Before marking work complete, run the relevant checks for the change:
- lint
- typecheck
- unit tests
- integration tests when applicable
- build
- visual checks for UI changes

If a check cannot be run, explain why and state the remaining risk.

## Worktree and branch policy

- Use a dedicated feature branch for each task.
- Prefer a Git worktree for parallel work.
- Do not edit the same branch from multiple sessions.

## Context discipline

- Read only the files needed to answer the task.
- Prefer targeted searches over broad repository scans.
- Use subagents or separate exploratory passes for research-heavy tasks.
- Keep this file concise; move specialized instructions into scoped rules.

## Files to consult

- `ARCHITECTURE.md` for system boundaries and design decisions
- `SOP.md` for the standard process
- `WORKFLOWS.md` for repeatable task patterns
- `SECURITY.md` for safety and permissions
- `.claude/rules/*` for scoped guidance by area

## Commands

Adjust these to the project's actual toolchain once the app is initialized.

- Install: `pnpm install`
- Dev server: `pnpm dev`
- Lint: `pnpm lint`
- Typecheck: `pnpm typecheck`
- Tests: `pnpm test`
- Build: `pnpm build`

## Completion standard

A task is complete only when:
1. the requested behavior is implemented,
2. validation passes or known gaps are documented,
3. relevant docs are updated,
4. the result is summarized clearly for review.
