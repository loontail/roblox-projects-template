# Workspace Workflow

This workspace supports AI-assisted Roblox game development with Claude and Roblox Studio MCP.

## High-Level System

```text
User request
  -> Claude reads workspace/project instructions
  -> Claude creates or updates files under projects/<project-slug>
  -> Rojo (rojo serve + Studio plugin) syncs src/ scripts into Studio
  -> Claude uses Roblox Studio MCP for scene changes and playtests
  -> Claude updates plans, decisions, and backlog after each meaningful change
```

## Project Lifecycle

1. Create a project under `projects/<project-slug>/` from `template/` and
   set the `name` field in `default.project.json` to the slug.
2. Set up the toolchain (from inside the project): `rokit install`,
   `rojo plugin install` (once per machine), `rojo build --output game.rbxl`,
   open the place in Studio.
3. Generate a detailed plan under `plans/`.
4. Review and approve the plan before implementation.
5. Build in small vertical slices (script edits land in `src/`; keep
   `rojo serve` running and the plugin connected so they reach Studio).
6. Test in Roblox Studio.
7. Update the backlog and decision log.
8. Repeat until the MVP is playable.

## Live Sync Checklist (scripts)

Before expecting script changes to appear in Studio:

1. `rokit install` has been run in the project folder.
2. `rojo serve` is running in the project folder.
3. The Rojo plugin in Studio shows Connected (to the right project).
4. Only one `rojo serve` runs at a time — every project defaults to port
   34872, so a second serve either fails to bind or the plugin connects to
   the wrong project. To serve several projects, give each a unique
   `rojo serve --port <port>` and record it in the project's
   `studio/README.md`.
5. Once the place has an ID, `servePlaceIds` is set in
   `default.project.json` so Rojo refuses to sync into the wrong game.

## Roblox Studio MCP Session Checklist (scene work)

Before Claude modifies Studio:

1. Roblox Studio is open.
2. The correct place is open.
3. A Roblox Studio MCP server is connected (enabled on the Studio side,
   connected on Claude's side).
4. Claude states which open place/project it is about to modify.

If multiple Studio windows are open, Claude must identify the active target before changing anything.

## Manual Quality Gate

AI can automate a lot of setup, but you remain the final game director.

After each milestone, manually play the game and answer:

- Is the core interaction understandable?
- Is the moment-to-moment loop fun enough to continue?
- Are there obvious bugs, broken UI states, or confusing mechanics?
- Is the next milestone still the right priority?

Claude should use your answers to update `plans/` and the backlog.
