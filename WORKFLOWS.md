# Common Workflows

These are the standard workflows for this repository.

## Feature work

1. understand the request
2. inspect the relevant code
3. write a plan
4. implement the smallest useful increment
5. add or update tests
6. validate the change
7. prepare the PR summary

## Bug fixing

1. reproduce the problem
2. capture the failing command or output
3. locate the root cause
4. write a regression test first when practical
5. implement the fix
6. rerun the failing command
7. confirm the fix and summarize the result

## Refactoring

1. define the goal of the refactor
2. identify all impacted modules
3. preserve behavior
4. move in small steps
5. keep tests green at each step
6. document any architectural shift

## Documentation updates

1. find the relevant source of truth
2. update docs after the code or in the same change
3. keep examples accurate
4. remove stale guidance

## PR preparation

1. summarize the change
2. list files touched
3. note validation performed
4. mention known risks or follow-ups
5. include screenshots if applicable

## Worktree workflow

Use a separate worktree when:
- two tasks may overlap
- a task needs a clean checkout
- a long-running change should not disturb other work

Typical pattern:
```bash
git worktree add ../repo-task feature/task-name
cd ../repo-task
```

## Subagent workflow

Use a subagent or separate exploratory pass when:
- the task touches many files
- the architecture is unclear
- you need research without polluting the main context
- you want a narrow summary before implementation

## Verification workflow

Prefer the smallest check that proves the change works:
- single test file
- targeted test command
- lint on changed files if supported
- full suite only when necessary
