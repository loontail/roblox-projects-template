# Claude Workspace Instructions

Use these instructions whenever working in `E:\workspace\Roblox`.

## Workspace Scope

- Create all Roblox game projects inside `projects/`.
- Use `template/` as the starting structure for every new game project.
- Do not create game projects at the workspace root.
- Keep all generated project documentation and plans in English.
- Do not add an asset-generation workflow unless the user explicitly asks for it.
- Do not publish, delete, or overwrite a Roblox place without explicit user approval.

## Source of Truth and Sync (Rojo)

- Every project is a Rojo project: files under `src/` are the source of truth
  for all scripts. Edit scripts on disk; `rojo serve` syncs them into Studio.
- Never create or edit scripts inside Studio (manually or via MCP). If an
  emergency Studio edit happens, port it back to `src/` in the same session.
- The Studio place is the source of truth for everything else: maps, models,
  terrain, manually placed instances. Script-relevant Studio-only objects are
  recorded in the project's `studio/` notes.
- Use Studio MCP for scene work, playtests, and reading state — not for
  script editing.
- Remind the user to keep `rojo serve` running (and the Studio plugin
  connected) whenever script changes need to reach Studio.

## Required Project Structure

Every project must contain:

- `README.md`
- `CLAUDE.md`
- `default.project.json` (Rojo project file)
- `rokit.toml` (pinned toolchain)
- `stylua.toml` and `selene.toml`
- `.gitignore`
- `.vscode/` (luau-lsp settings)
- `plans/`
- `docs/`
- `src/client/`
- `src/server/`
- `src/shared/`
- `assets/`
- `studio/`
- `tests/`

## Planning Rule

Before implementation, create or update a detailed plan in:

```text
projects/<project-slug>/plans/
```

Prefer this file name format:

```text
YYYY-MM-DD-detailed-plan.md
```

The plan must include MVP scope, core loop, systems, milestones, acceptance criteria, risks, and an implementation backlog.

## Workflow Selection

Workflows under `.claude/workflows/` are the canonical procedures. Skills and
slash commands are entry points; if a skill and a workflow disagree, follow
the workflow.

- For a new project, use `.claude/workflows/01-create-project.md`.
- For a detailed game plan, use `.claude/workflows/02-detailed-game-plan.md`.
- For implementation, use `.claude/workflows/03-build-feature-loop.md`.
- For live Studio work, use `.claude/workflows/04-studio-mcp-session.md`.
- For reviewing an existing plan, use `.claude/workflows/05-plan-review.md`.

## Roblox Studio MCP Rule

When using Roblox Studio MCP:

1. Verify Studio is open.
2. Verify the correct place is active.
3. Read the current game tree before modifying.
4. Make small changes to instances and the scene only — scripts are edited
   under `src/` and synced by Rojo.
5. Run or request a playtest when behavior changes.
6. Record what changed in the project plan/backlog.

## Implementation Style

- Build one vertical slice at a time.
- Prefer simple, testable Roblox systems over speculative frameworks.
- Keep server-authoritative gameplay logic on the server.
- Keep UI/input/camera logic on the client.
- Put shared constants, types, remotes, and utility modules under `src/shared/`.
- Keep decisions in `plans/003-decisions.md` or a dated decision file.
