# Agentic SDLC Starter

A reference repository for building software with Claude Code in a disciplined, repeatable way.

This repo demonstrates:
- repository-level instructions with `CLAUDE.md`
- scoped project rules under `.claude/rules/`
- reusable agent roles under `.claude/agents/`
- workflow playbooks under `.claude/workflows/`
- repeatable task/spec/PR templates
- worktree-first, verification-first development

## What this project is for

The application itself is intentionally simple: a Todo app with enough surface area to show:
- feature work
- bug fixing
- refactoring
- test-driven changes
- documentation updates
- PR preparation

The real product here is the operating system around the code.

## Repository map

- `CLAUDE.md` — repository instructions Claude should read every session
- `AGENTS.md` — shared agent role definitions
- `SOP.md` — standard operating procedure for AI-assisted development
- `WORKFLOWS.md` — common task workflows
- `ARCHITECTURE.md` — application architecture and boundaries
- `SECURITY.md` — permissions, secrets, and safe execution rules
- `DECISIONS.md` — architecture decision log
- `CONTRIBUTING.md` — team contribution rules
- `docs/` — supporting documentation
- `.claude/rules/` — path-scoped behavior rules
- `.claude/agents/` — agent-specific instructions
- `.claude/workflows/` — reusable process docs
- `.claude/templates/` — task, spec, and PR templates
- `.claude/skills/` — skill folders with `SKILL.md`

## Suggested stack for the example app

- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- PostgreSQL
- Prisma
- Vitest
- Playwright
- GitHub Actions
- Docker

## Development model

1. Read the repository instructions.
2. Discover the relevant code and architecture.
3. Write a plan before making broad changes.
4. Implement in a worktree on a feature branch.
5. Validate with tests, lint, and type checks.
6. Open a PR with a clear summary and risk notes.

## Design principles

- Keep `CLAUDE.md` short and actionable.
- Put narrow rules in scoped files so they load only when needed.
- Prefer explicit commands and verification criteria.
- Treat every change as a task with a goal, plan, validation, and output.
