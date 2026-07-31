---
name: grill-me
description: Stress-test a plan, PRD, design, architecture proposal, implementation approach, or decision before work starts. Use whenever the user asks to be grilled, challenged, questioned, poked at, pressure-tested, or wants help finding gaps, risks, edge cases, hidden assumptions, or unclear requirements before building.
---

# Grill Me

Use this skill to turn a rough plan into a shared, well-understood plan by interviewing the user one question at a time.

## Process

1. Read the plan, document, issue, or proposal the user wants reviewed.
2. If the answer can be found by exploring the repository, inspect the relevant files instead of asking the user.
3. When available, read `docs/project-context.md` for product constraints and non-goals.
4. Identify the most important unresolved question.
5. Ask exactly one question.
6. Include your recommended answer or default choice so the user can react quickly.
7. Wait for the user's response before asking the next question.
8. Continue until the remaining questions are minor or the user asks to stop.

## Question style

- Prefer specific questions over broad ones.
- Focus first on scope, users, data, permissions, failure modes, tests, rollout, and operational risk.
- Do not ask multiple questions at once.
- If you recommend an answer, explain the tradeoff briefly.

## Output format

Use this format for each turn:

```md
Question: <one concrete question>

Recommended answer: <your suggested answer or default>

Why this matters: <one short reason>
```
