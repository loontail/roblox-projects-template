# Workflow: Detailed Roblox Game Plan

Use this workflow to turn an idea into a buildable plan.

## Inputs

- Project folder.
- Game idea or rough concept (see `plans/000-project-brief.md`).
- Any constraints from the user.

## Plan Sections

Fill the sections of the dated plan file — it was copied from
`001-detailed-plan-template.md` at bootstrap and matches this list:

1. Vision.
2. Target player.
3. Core loop.
4. MVP scope.
5. Out of scope.
6. Gameplay systems.
7. World and level structure.
8. Roblox technical plan.
9. UI/UX plan.
10. Data and persistence.
11. Milestones, each with testable acceptance criteria.
12. Risks and unknowns.
13. Implementation backlog (lives in `002-implementation-backlog.md`).

## Rules

- Fill the existing dated plan file created at bootstrap. If it is stale
  (older date, still empty), rename it to today's date first — keep exactly
  one dated plan file at a time.
- Update the "Active plan" line in the project `README.md` to point at it.
- Keep the first MVP small and playable.
- Exclude asset generation by default.
- Add testable acceptance criteria to every milestone.
- Update `plans/002-implementation-backlog.md`.

## Done When

- The plan is specific enough for Claude to build milestone 1 without guessing.
- The project README's "Active plan" line points at the filled plan file.
- The user can approve, reject, or edit the plan.
