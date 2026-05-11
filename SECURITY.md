# Security

This repository is intended as a controlled example project. Keep the execution model safe and reviewable.

## Secrets

- Do not commit secrets.
- Use environment variables or secret managers for sensitive values.
- Never print tokens, credentials, or private keys in logs.

## Access control

- Default to read-only when exploring unfamiliar systems.
- Escalate permissions only when the task genuinely requires it.
- Separate human approval from automated execution for risky actions.

## Destructive actions

Require explicit review for:
- production deployments
- database resets
- data deletion
- infrastructure changes
- permission changes
- secret rotation

## Local execution

Prefer:
- containerized development
- isolated worktrees
- environment files excluded from version control

## Validation

Before merging changes that touch auth, data access, or deployment:
- run the relevant tests
- review the diff for sensitive data exposure
- confirm error handling is explicit
- check logging for accidental disclosure

## AI-specific rules

When using Claude Code:
- keep context limited to the task
- do not expose more files than necessary
- use a plan before wide-reaching edits
- require verification for every meaningful change
- prefer scoped, reviewable actions over broad autonomy

## Incident response

If a change introduces a security concern:
1. stop the rollout
2. revert or disable the change
3. document the issue
4. create a follow-up task with clear ownership
