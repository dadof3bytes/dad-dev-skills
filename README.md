# Dad Dev Skills

[![skills.sh](https://skills.sh/b/dadof3bytes/dad-dev-skills)](https://skills.sh/dadof3bytes/dad-dev-skills)

An all-in-one agent development workflow: **setup → plan → issues → orchestrate → implement**.

Install via the [skills CLI](https://skills.sh):

```bash
# Install all skills into the current project (Cursor default: .cursor/skills/)
npx skills add dadof3bytes/dad-dev-skills

# Install globally (available in every project)
npx skills add dadof3bytes/dad-dev-skills -g

# Install specific skills only
npx skills add dadof3bytes/dad-dev-skills -s setup-project-context create-prd

# Non-interactive: Cursor only
npx skills add dadof3bytes/dad-dev-skills -a cursor -y

# List available skills without installing
npx skills add dadof3bytes/dad-dev-skills -l
```

## Prerequisites

- [Cursor](https://cursor.com) or another [supported agent](https://github.com/vercel-labs/skills#supported-agents)
- [GitHub CLI](https://cli.github.com/) (`gh`) authenticated for issue/PR workflows
- A git repository for your project

## Quick start

1. **Install** the skill pack (see above).
2. **Run setup** in your project chat: `/setup-project-context`
3. **Pick a path:**
   - **Feature:** `/create-prd` → optional `/grill-me` → `/split-prd-into-issues` → `/kickoff-feature-orchestration`
   - **Bug:** `/create-bug-issue` → `/orchestrate-bug-issues`
4. **Implement** individual issues with `/implement-github-issues` or let orchestration spawn agents.

## What setup creates

`/setup-project-context` scaffolds a full **context kit** in your project:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent entrypoint: stack, required reading, validation commands |
| `docs/project-context.md` | Product source of truth |
| `docs/architecture.md` | App structure and key modules |
| `docs/auth-and-permissions.md` | Auth model (N/A if not applicable) |
| `docs/database.md` | Data layer (N/A if not applicable) |
| `docs/testing-strategy.md` | Test layers and commands |
| `docs/issue-writing-guide.md` | Agent-ready issue contract |
| `docs/prds/` | Directory for PRD output |

All downstream skills read this kit. They may update relevant docs when they learn durable project facts.

## Workflow

```text
                    ┌─────────────────────────┐
                    │  setup-project-context  │
                    └───────────┬─────────────┘
                                │
              ┌─────────────────┴─────────────────┐
              ▼                                   ▼
       [Feature path]                      [Bug path]
              │                                   │
       create-prd                          create-bug-issue
              │                                   │
       grill-me (optional)                        │
              │                                   │
       split-prd-into-issues                      │
              │                                   │
       kickoff-feature-orchestration              │
       orchestrate-feature-issues                 │
              │                          orchestrate-bug-issues
              └─────────────────┬─────────────────┘
                                ▼
                    implement-github-issues
                                │
                    fix-merge-conflicts (as needed)
```

## Skill catalog

| Skill | When to use |
|-------|-------------|
| `setup-project-context` | First run in a new project; builds the context kit |
| `grill-me` | Stress-test a plan, PRD, or design before building |
| `create-prd` | Turn a rough idea into a scoped PRD |
| `split-prd-into-issues` | Break an approved PRD into small GitHub issues |
| `create-bug-issue` | File one agent-ready bug issue |
| `kickoff-feature-orchestration` | Start multi-issue feature work with parallel agents |
| `orchestrate-feature-issues` | Manage feature branch integration and waves |
| `orchestrate-bug-issues` | Orchestrate bug fixes (independent or batched) |
| `implement-github-issues` | Implement one scoped issue with tests |
| `fix-merge-conflicts` | Resolve conflicts on integration branches |

## Conventions

### GitHub labels

Recommended label taxonomy (setup can create these when `gh` permissions allow):

```text
status:needs-review          # default for new issues
status:ready-for-agent       # explicitly queued for agent work
risk:low | risk:medium | risk:high
area:auth | area:db | area:ui | area:api | area:testing | area:integration | area:docs
agent:cursor
queue:priority-high | queue:priority-normal | queue:priority-low
```

Do not apply `agent:start` when creating issues — that label is owned by queue dispatchers.

### Branch naming

| Pattern | Use |
|---------|-----|
| `feat/<feature-slug>` | Feature integration branch |
| `fix/<bug-set-slug>` | Related bug batch integration branch |
| `issue-<number>-<short-slug>` | Single issue implementation branch |

### Issue body contract

Every issue includes: Context, Goal, Scope, Out of Scope, Acceptance Criteria (Given/When/Then), Test Plan, Technical Notes, Dependencies (`Blocked by` / `Blocks`), Risk Level, Labels.

See `docs/issue-writing-guide.md` after setup.

## Discoverability on skills.sh

There is no separate publish step. When people install via `npx skills add dadof3bytes/dad-dev-skills`, the package can appear on [skills.sh](https://skills.sh) via install telemetry.

## License

MIT — see [LICENSE](LICENSE).
