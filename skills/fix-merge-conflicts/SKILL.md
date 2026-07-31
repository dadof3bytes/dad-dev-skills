---
name: fix-merge-conflicts
description: Resolve merge conflicts on integration or feature branches non-interactively, validate build and tests, and finalize conflict resolution. Use when orchestrating multi-issue work hits merge conflicts on feat/ or fix/ branch tips.
---

# Fix Merge Conflicts

## Trigger

Branch has unresolved merge conflicts and needs a reliable path to a buildable state.

## Workflow

1. Detect all conflicting files from git status and conflict markers.
2. Resolve each conflict with minimal, correctness-first edits.
3. Prefer preserving both sides when safe. Otherwise, choose the variant that compiles and keeps public behaviour stable.
4. Regenerate lockfiles with package manager tools instead of hand-editing.
5. Run compile, lint, and relevant tests from `AGENTS.md`.
6. Stage resolved files and summarize key decisions.

## ORM / generated code (when applicable)

If the project uses Prisma or similar:

- Resolve schema files by keeping all intended models/relations from both sides.
- Regenerate the client (`npx prisma generate` or project equivalent).
- Do not hand-merge generated client output directories.

If the project has no ORM, skip this section.

## Guardrails

- Keep changes minimal and readable.
- Do not leave conflict markers in any file.
- Avoid broad refactors while resolving conflicts.
- Do not push or tag during conflict resolution unless the user asks.

## Output

- Files resolved
- Notable resolution choices
- Build/test outcome
