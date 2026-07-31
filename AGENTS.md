# AGENTS.md

You are working on the **dad-dev-skills** skill package — a generic agent development workflow for Cursor and other agents.

## What this repo is

This repository ships reusable Agent Skills for:

- Project setup and context kit generation
- PRD creation and plan stress-testing
- GitHub issue creation and orchestration
- Scoped issue implementation

Skills live under `skills/<skill-name>/SKILL.md` and are installable via [skills.sh](https://skills.sh):

```bash
npx skills add dadof3bytes/dad-dev-skills
```

## Layout

```text
skills/
├── setup-project-context/
├── grill-me/
├── create-prd/
├── split-prd-into-issues/
├── create-bug-issue/
├── kickoff-feature-orchestration/
├── orchestrate-feature-issues/
├── orchestrate-bug-issues/
├── implement-github-issues/
└── fix-merge-conflicts/
```

## Conventions when editing skills

- Keep `SKILL.md` under ~500 lines; move long templates to `references/` or `assets/`.
- Use YAML frontmatter with `name` and `description`.
- Do not hard-code project-specific stacks (Supli, BetterAuth, Shopify, etc.).
- Reference consumer project docs via relative paths (`docs/project-context.md`, `AGENTS.md`).
- Cross-link skills by name only, not absolute paths.

## Validation

Before committing skill changes:

1. Ensure each skill directory name matches the `name` in frontmatter.
2. Run `npx skills add ./ --list` from repo root to verify discovery.
3. Check that shared references (issue contract) stay in sync across skills.
