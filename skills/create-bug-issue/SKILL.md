---
name: create-bug-issue
description: Turn bug reports, broken behaviour, screenshots, stack traces, or reproduction notes into a perfectly formatted GitHub bug issue ready for agent implementation. Use when the user asks to create a bug issue, file a bug, report broken behaviour, open a defect ticket, or wants a GitHub issue from bug information.
---

# Create Bug Issue

Use this skill to turn raw bug information into one small, agent-ready GitHub issue.

## Required reading

- `docs/issue-writing-guide.md`
- `docs/testing-strategy.md`
- Shared issue contract: same shape as feature issues (see `split-prd-into-issues` skill references)

## Inputs to gather

Required enough to draft:

- What is broken (observed behaviour)
- What should happen instead (expected behaviour)
- Where it happens (route, page, component, API, or workflow)
- How to reproduce (steps)

Helpful when available:

- Environment (local, preview, production)
- User role / auth state
- Tenant / organisation context if relevant
- Screenshots, console errors, network failures, stack traces
- Approximate first seen / recent related change
- Suspected files, routes, or PRs
- Severity / urgency

If reproduction steps are unclear, ask before creating the issue. Do not invent steps.

## Rules

- Create exactly one bug issue per distinct defect. Split unrelated bugs.
- Title must start with `Fix` and describe the broken behaviour, not the solution.
- Every issue must include all sections from the issue contract plus bug-specific context below.
- Acceptance criteria must be testable Given/When/Then checkboxes.
- Every reproducible bug must require a regression test at the appropriate layer.
- Prefer the smallest useful fix. Do not turn a bug into a redesign or feature.
- Use out-of-scope aggressively.
- Create GitHub issues with `gh issue create` unless the user explicitly asks for draft only.
- Default label: `status:needs-review`. Only apply `status:ready-for-agent` when the user explicitly queues it.
- Do not apply `agent:start`.
- Avoid duplicates — search open and closed issues first.
- Validation commands in the test plan must come from `AGENTS.md` / `docs/testing-strategy.md`, not hard-coded stack commands.

## Process

1. Parse observed vs expected behaviour.
2. Ask for missing reproduction steps, location, or auth context if needed.
3. Search existing GitHub issues for duplicates.
4. Inspect likely code paths for Technical Notes when useful.
5. Choose risk level and area labels.
6. Draft using the Bug Issue Template below.
7. Unless draft-only: ensure labels exist, create with `gh issue create`, return URL and number.
8. If draft-only, return markdown title + body for approval.

## Risk level guide

**Low** — copy, empty state, minor layout; no auth/schema/billing/secrets/destructive actions.

**Medium** — form/workflow bugs, server function bugs, contained fixes with regression tests.

**High** — auth, permissions, tenancy, migrations, billing, external writes, email, data deletion, secrets. Prefer `status:needs-review` and human review.

## Labels

Always suggest:

```txt
status:needs-review
risk:low | risk:medium | risk:high
area:<one or more>
agent:cursor
```

## Test plan rules

Match the bug type using the verification matrix in `docs/testing-strategy.md`.

List validation commands from `AGENTS.md` that apply to the change. Add E2E or schema validation only when relevant.

Browser QA should use documented test users or E2E storage state — never production accounts.

## Bug issue template

```md
## Context

<What is broken, who it affects, and why it matters.>

### Reproduction steps

1. ...
2. ...
3. ...

### Observed behaviour

<What actually happens>

### Expected behaviour

<What should happen>

## Goal

<Corrected behaviour after the fix.>

## Scope

- Fix the broken behaviour described above.
- Add or update a regression test when reproducible.
- Preserve unrelated existing behaviour.

## Out Of Scope

- Do not redesign the feature.
- Do not change unrelated pages or workflows.
- Do not change auth, permissions, or database schema unless required and explicitly called out.
- Do not add new dependencies unless required and justified.
- Do not expand into adjacent feature work.

## Acceptance Criteria

- [ ] Given <preconditions>,
      when <action>,
      then <expected corrected behaviour>.

- [ ] Given <regression / related happy path>,
      when <action>,
      then <existing correct behaviour still works>.

- [ ] A regression test covers this bug (when reproducible).

## Test Plan

<List commands from AGENTS.md / testing-strategy that apply>

Browser QA (if UI/workflow):

- Reproduce original steps and confirm the fix.
- Confirm related happy path still works.
- Attach screenshot/trace evidence if UI changed.

## Technical Notes

Likely files / areas:

- `<path or pattern>`

Prefer the smallest fix. Add regression test at the appropriate layer.

## Dependencies

Blocked by:

- None

Blocks:

- None

## Risk Level

Low / Medium / High

## Labels

- status:needs-review
- risk:<level>
- area:<area>
- agent:cursor
```

## Output

After creating the issue, return:

- Issue URL and number
- Title
- Risk level and labels applied
- needs-review vs ready-for-agent status
- Open questions still in the issue
- Note if duplicate found and creation skipped

## Next steps

Suggest `/orchestrate-bug-issues` for multi-bug batches or `/implement-github-issues` for a single ready issue.
