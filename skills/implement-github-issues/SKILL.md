---
name: implement-github-issues
description: Implement a scoped GitHub issue that is ready for an agent. Use when the user assigns an issue, mentions a ready-for-agent label, asks to implement issue #N, or wants a small GitHub issue completed with tests, validation, and a PR-ready summary.
---

# Implement GitHub Issue

Use this skill to implement exactly one scoped issue without broadening the change.

## Required reading

Before coding, read the issue and any linked PRD or docs. Read the consumer project's context kit:

- `AGENTS.md`
- `docs/project-context.md`
- `docs/architecture.md`
- `docs/auth-and-permissions.md`
- `docs/database.md`
- `docs/testing-strategy.md`
- `docs/issue-writing-guide.md`

## Process

1. Read the issue, comments, labels, linked PRD, and acceptance criteria.
2. Restate the scope and call out anything ambiguous before editing.
3. Inspect the likely files and existing patterns.
4. Implement only the requested change.
5. Add or update focused tests for changed behaviour.
6. Run validation commands listed in `AGENTS.md` that apply to this change.
7. Summarize acceptance criteria status and validation results.
8. Open a PR only when the user requested PR creation or the current workflow explicitly requires it.
9. Complete the PR template if a PR is created.

## Scope rules

- Do not refactor unrelated code.
- Do not change auth, permissions, database schema, environment variables, or production integrations unless the issue explicitly asks for it.
- Do not add dependencies unless the issue requires them and the reason is documented.
- Preserve user or existing branch changes unrelated to the issue.

## Validation

Run commands from `AGENTS.md` and `docs/testing-strategy.md` that exist in the project. Common patterns (use only if present):

```bash
# Examples — run what actually exists in package.json / Makefile / etc.
npm run lint
npm run typecheck
npm run test
npm run build
```

Document any skipped command and why.

## PR or final summary format

```md
## What Changed

## Acceptance Criteria Status

## Tests Run

## Screenshots Or Video

## Known Limitations

## Skipped Checks
```

## Context kit updates

If implementation reveals durable facts missing from the context kit (new auth rule, schema convention, test pattern), update the relevant `docs/*.md` file in the same PR when appropriate.
