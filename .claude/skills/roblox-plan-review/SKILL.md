---
name: roblox-plan-review
description: Review and improve an existing Roblox game plan for gaps, vague scope, missing acceptance criteria, risky technical assumptions, or weak MVP sequencing. Use when the user asks to check, critique, refine, or regenerate a project plan.
---

# Roblox Plan Review

Use this skill to improve an existing plan before implementation.

Canonical procedure: `.claude/workflows/05-plan-review.md`. If this skill and
the workflow disagree, follow the workflow.

## Review Areas

- Clear player promise.
- Strong core loop.
- MVP scope is small enough to build.
- Milestones are ordered correctly.
- Acceptance criteria are testable.
- Server/client split is realistic.
- Data persistence is not overbuilt.
- Risks are explicit.
- Asset generation is not accidentally included unless requested.

## Workflow

1. Read the active detailed plan and backlog.
2. List the highest-impact issues first.
3. Update the plan when the user asks for regeneration or direct edits.
4. Update the backlog to match the revised plan.
5. Record important changes in the decision log.
