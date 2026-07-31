# Shared Issue Contract

Use this structure for feature issues (from PRD splits) and bug issues (from create-bug-issue).

## Required body sections

```md
## Context

## Goal

## Scope

## Out Of Scope

## Acceptance Criteria

- [ ] Given <preconditions>,
      when <action>,
      then <expected behaviour>.

## Test Plan

## Technical Notes

## Dependencies

Blocked by:

- None

Blocks:

- None

## Risk Level

Low / Medium / High

## Labels
```

## Labels (recommended)

```txt
status:needs-review   # default
# or status:ready-for-agent when user explicitly queues it
risk:low | risk:medium | risk:high
area:<one or more>
agent:cursor
```

Area labels: `area:auth`, `area:db`, `area:ui`, `area:api`, `area:testing`, `area:integration`, `area:docs`

Optional queue: `queue:priority-high`, `queue:priority-normal`, `queue:priority-low`

## Validation commands

Read validation commands from the consumer project's `AGENTS.md` and `docs/testing-strategy.md`. Do not hard-code stack-specific commands in issues — list the commands that apply to the change type.

## Definition of ready

Only use `status:ready-for-agent` when:

- Context and scope are clear
- Acceptance criteria are testable
- Test plan exists
- Risk level and labels are set
- No major open questions remain

Otherwise keep `status:needs-review`.
