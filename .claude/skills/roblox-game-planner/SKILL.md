---
name: roblox-game-planner
description: Generate a detailed Roblox game plan before implementation. Use when the user asks to plan a Roblox game, expand an idea into a buildable design, create an MVP plan, define milestones, or write the required project plan under plans/.
---

# Roblox Game Planner

Use this skill before building gameplay.

Canonical procedure: `.claude/workflows/02-detailed-game-plan.md`. If this
skill and the workflow disagree, follow the workflow.

## Planning Standard

Write a concrete, implementation-ready plan. Avoid vague ideas that cannot be tested.

The plan must include:

- Vision.
- Target player.
- Core loop.
- MVP scope.
- Out-of-scope items.
- Gameplay systems.
- World or level structure.
- Roblox technical architecture.
- Data model and persistence needs.
- UI/UX needs.
- Milestones.
- Acceptance criteria.
- Risks and unknowns.
- Implementation backlog.

## Workflow

1. Read existing project files in `plans/` and `docs/`.
2. Ask at most three clarifying questions only if the missing answer changes the plan materially.
3. Generate the detailed plan in `plans/YYYY-MM-DD-detailed-plan.md`.
4. Update `plans/002-implementation-backlog.md`.
5. Update `docs/game-design.md` and `docs/technical-design.md` when useful.
6. Do not implement gameplay in the same step unless the user explicitly asks.

## Quality Bar

Every milestone needs acceptance criteria that can be checked in Studio.
