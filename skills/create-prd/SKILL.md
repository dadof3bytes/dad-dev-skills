---
name: create-prd
description: Turn a rough product idea, feature request, customer problem, or vague build request into a repo-ready PRD. Use whenever the user asks for a PRD, product spec, feature brief, requirements doc, acceptance criteria, or wants to clarify an idea before implementation.
---

# Create PRD

Use this skill to move from an unclear idea to a scoped product requirements document that can later be split into small implementation issues.

## Prerequisites

Run `/setup-project-context` first if the context kit does not exist.

## Required reading

Read these docs in the consumer project when available:

- `docs/project-context.md`
- `docs/architecture.md`
- `docs/auth-and-permissions.md`
- `docs/database.md`
- `docs/testing-strategy.md`

## Inputs to gather

- Target users and their current workflow
- Problem, goals, and explicit non-goals
- Required data, permissions, integrations, and edge cases
- User-facing states: loading, empty, error, success, permission-denied
- Acceptance criteria and test expectations
- Risks, unknowns, dependencies, and rollout constraints

## Process

1. Interview the user until the core workflow and scope are clear.
2. Explore the codebase for answers when the question is repository-specific.
3. Separate goals from non-goals so implementation scope stays small.
4. Identify auth, permissions, database, integration, and testing implications.
5. Write acceptance criteria in Given/When/Then format.
6. Call out open questions instead of inventing risky requirements.
7. Create or update `docs/prds/<feature-name>.md` when the user wants a file written.
8. Update relevant context docs only when you learn durable facts (e.g. a new integration constraint in `docs/architecture.md`).

## PRD template

```md
# <Feature Name> PRD

## Summary

## Problem

## Goals

## Non-Goals

## Users And Workflows

## Requirements

## Data And Permissions

## Acceptance Criteria

- Given ...
  When ...
  Then ...

## Test Plan

## Risks And Unknowns

## Out Of Scope
```

## Safety notes

- Do not change auth, permissions, database schema, environment variables, or external integrations while drafting a PRD.
- Mark uncertain requirements as open questions.
- Prefer smaller follow-up issues over a single broad implementation plan.

## Next steps

After approval, suggest `/grill-me` (optional) then `/split-prd-into-issues`.
