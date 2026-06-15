---
name: roblox-implementation-loop
description: Implement Roblox game features from an approved plan in small verified slices. Use when the user asks Claude to build, modify, test, or fix gameplay after a plan exists, especially when Roblox Studio MCP may be used.
---

# Roblox Implementation Loop

Use this skill after a project plan exists.

Canonical procedures: `.claude/workflows/03-build-feature-loop.md` and, for
live Studio work, `.claude/workflows/04-studio-mcp-session.md`. If this skill
and a workflow disagree, follow the workflow.

## Rules

- Read the active plan before editing.
- Implement one feature slice at a time.
- Edit scripts only under `src/` — Rojo syncs them into Studio. Never write
  scripts through MCP.
- Keep server-authoritative logic on the server (`src/server`).
- Keep input, camera, UI, and presentation logic on the client (`src/client`).
- Keep shared constants/contracts under `src/shared`.
- Use Roblox Studio MCP for scene work and playtests only, after verifying
  the active place.
- Run `stylua src` and `selene src` when available.
- Update backlog and decisions after meaningful changes.

## Workflow

1. Identify the target project and active plan.
2. Select the next approved backlog item.
3. Inspect relevant files and Studio state.
4. Implement the smallest complete vertical slice.
5. Run or request a Studio playtest when behavior changes.
6. Fix errors found in console output or manual testing.
7. Update `plans/002-implementation-backlog.md`.
8. Add important decisions to `plans/003-decisions.md`.
9. Summarize changed files, Studio changes, and verification.

## Stop Conditions

Stop before publishing, deleting major content, or replacing a large system unless the user explicitly approves.
