# Standard Operating Procedure

This SOP defines the default process for using Claude Code on this repository.

## 1. Intake

Capture:
- goal
- acceptance criteria
- constraints
- deadline if relevant
- files or systems likely to be affected

## 2. Discovery

Before editing code:
- read `CLAUDE.md`
- read the relevant architecture docs
- inspect the files most likely to be involved
- summarize the current flow
- identify dependencies and risks

Use a subagent or separate exploratory pass when the task spans many files or is highly uncertain.

## 3. Planning

Create a short implementation plan with:
- proposed approach
- files to change
- data model or API impact
- tests to add
- rollback or mitigation notes
- assumptions

Do not begin broad edits until the plan is understood.

## 4. Execution

Implement in small steps:
- make one coherent change at a time
- keep diffs focused
- avoid unrelated refactors
- preserve existing patterns unless there is a clear reason to change them

## 5. Verification

Run the appropriate checks:
- lint
- typecheck
- tests
- build
- visual validation for UI changes

If a test fails, fix the root cause rather than masking the failure.

## 6. Review

Prepare a concise review summary:
- what changed
- why it changed
- what was verified
- remaining risks
- follow-up items if any

## 7. Commit / PR

A good PR should include:
- a clear title
- a short description
- validation evidence
- screenshots for UI changes when relevant
- rollback notes for risky changes

## Default prompts

### Explore
```text
Read the relevant files and explain the current architecture and flow. Do not edit code yet.
```

### Plan
```text
Create an implementation plan with impacted files, risks, and validation steps. Do not edit code yet.
```

### Implement
```text
Implement the approved plan in small steps and verify the result with the appropriate checks.
```

### Review
```text
Summarize what changed, what was verified, and any risks a reviewer should know about.
```
