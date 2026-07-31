---
name: split-prd-into-issues
description: Convert an approved PRD, product spec, requirements document, or feature plan into small GitHub-ready implementation issues. Use whenever the user asks to split a PRD, break work into issues, create agent-safe tasks, sequence implementation, or turn a product plan into tickets.
---

# Split PRD Into Issues

Use this skill to break a PRD into small, scoped issues that can each be implemented and reviewed independently.

## Required reading

- Approved PRD (usually `docs/prds/<feature>.md`)
- `docs/issue-writing-guide.md`
- `docs/project-context.md`
- Shared issue contract: [references/issue-contract.md](references/issue-contract.md)

## Inputs to gather

- The approved PRD or feature plan
- Existing linked issues, if any
- Dependencies between database, API, UI, QA, and documentation work

## Rules

- One issue should be implementable in one PR.
- Avoid broad, multi-day, or cross-cutting issues.
- Separate database, API, UI, documentation, and QA work where it reduces risk.
- Every issue must include all sections from the issue contract.
- Only mark `status:ready-for-agent` when the user explicitly asks to queue for agents.
- Do not apply `agent:start`.
- Avoid duplicates — search open and closed issues before creating.
- Write dependencies in the exact queue-readable format (see issue contract).
- Use stack-appropriate examples from the project's context docs, not hard-coded framework names.

## Process

1. Read the PRD and identify user-visible milestones.
2. Identify sequencing constraints (schema, auth, integration, UI dependencies).
3. Split work into the smallest useful vertical or layer-specific issues.
4. Add Given/When/Then acceptance criteria and focused test plans.
5. Add technical notes pointing to likely files without over-prescribing.
6. Set risk level and labels; flag human-review domains (auth, migrations, billing, secrets).
7. Ensure GitHub labels exist; create missing ones when permissions allow.
8. Create issues with `gh issue create`; capture URL, number, and GraphQL node ID.
9. Wire native dependencies via GraphQL `addBlockedBy(input: { issueId, blockingIssueId })`.
10. Verify dependencies and return summary.

## Issue template

See [references/issue-contract.md](references/issue-contract.md).

## Issue size guide

Good shapes:

- Add one database table or model
- Add one typed server function or API route
- Add one UI form or page state
- Add E2E coverage for one critical workflow

Bad shapes:

- Build an entire module in one issue
- Add billing
- Implement a whole dashboard
- Refactor the app while adding a feature

## GraphQL dependency wiring

For each `Blocked by` relationship after issues are created:

```graphql
mutation {
  addBlockedBy(input: { issueId: "<blocked>", blockingIssueId: "<blocker>" }) {
    clientMutationId
  }
}
```

If native wiring fails (permissions/plan limits), add dependency comments to affected issues and report the limitation.

## Next steps

Suggest `/kickoff-feature-orchestration` when the user is ready to implement the issue set.
