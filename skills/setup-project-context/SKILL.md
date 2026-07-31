---
name: setup-project-context
description: First-run project setup. Interview the user, explore the codebase, and scaffold the full agent context kit (AGENTS.md, project-context, architecture, auth, database, testing-strategy, issue-writing-guide). Use when starting a new project, onboarding agents, or when the user asks to set up project context, initialize docs, or run setup.
---

# Setup Project Context

Use this skill as the **first step** in a new project (or when context docs are missing). It builds the full agent context kit that all other dad-dev-skills read.

## Outputs (always create all)

Write or update these files in the **consumer project** (not this skill pack):

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent entrypoint |
| `docs/project-context.md` | Product source of truth |
| `docs/architecture.md` | App structure |
| `docs/auth-and-permissions.md` | Auth model (N/A if none) |
| `docs/database.md` | Data layer (N/A if none) |
| `docs/testing-strategy.md` | Test layers and commands |
| `docs/issue-writing-guide.md` | Issue contract |
| `docs/prds/` | Empty directory for PRDs |

Never skip architecture, auth, or database — use explicit **N/A** sections and open questions when not applicable.

Templates live in this skill's `assets/` directory. Read each template, fill placeholders, and write the result.

## Process

### 1. Explore the repository

Detect and record:

- Package manager and scripts (`package.json`, `pnpm-lock.yaml`, etc.)
- Framework and language (React, Next.js, TanStack Start, Rails, etc.)
- Test runners (Vitest, Jest, Playwright, pytest, etc.)
- ORM / database (Prisma, Drizzle, SQLAlchemy, none)
- Auth library (Better Auth, NextAuth, Clerk, none)
- CI config (`.github/workflows`, etc.)
- Default branch (`main` / `master`)
- GitHub remote (`git remote -v` or `gh repo view`)

Prefer codebase evidence over assumptions.

### 2. Interview the user (only for gaps)

Ask only what the code cannot answer:

- What are you building? Who is it for?
- Core workflows and explicit non-goals
- GitHub org/repo if not detectable
- Anything unusual about deployment, tenancy, or compliance

Do not ask about stack details already visible in the repo.

### 3. Write the context kit

For each file:

1. Read the matching template from `assets/`.
2. Replace `{{PLACEHOLDER}}` tokens with discovered or interview answers.
3. Write the file to the consumer project root or `docs/`.
4. Create `docs/prds/` if missing.

When updating existing docs, merge new facts — do not wipe user edits unless they ask for a reset.

### 4. Configure GitHub labels (when possible)

If `gh` is authenticated and the repo is on GitHub, ensure these labels exist (create missing ones):

```text
status:needs-review
status:ready-for-agent
risk:low, risk:medium, risk:high
area:auth, area:db, area:ui, area:api, area:testing, area:integration, area:docs
agent:cursor
queue:priority-high, queue:priority-normal, queue:priority-low
```

Use `gh label create` when labels are missing. Skip gracefully if permissions deny creation.

### 5. Hand off

Return:

- List of files created or updated
- Detected stack summary
- Open questions left in the docs
- Recommended next skill: `/create-prd` (feature) or `/create-bug-issue` (bug)

## Rules

- Write to the **consumer project**, not the skill pack repo.
- Keep `AGENTS.md` concise; detail belongs in `docs/`.
- Validation commands in `AGENTS.md` must match scripts that actually exist in `package.json` (or equivalent).
- Mark unknowns as open questions — do not invent product requirements.

## Template reference

| Template | Output |
|----------|--------|
| `assets/AGENTS.md.template` | `AGENTS.md` |
| `assets/project-context.md.template` | `docs/project-context.md` |
| `assets/architecture.md.template` | `docs/architecture.md` |
| `assets/auth-and-permissions.md.template` | `docs/auth-and-permissions.md` |
| `assets/database.md.template` | `docs/database.md` |
| `assets/testing-strategy.md.template` | `docs/testing-strategy.md` |
| `assets/issue-writing-guide.md.template` | `docs/issue-writing-guide.md` |
