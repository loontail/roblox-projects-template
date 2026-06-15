# Claude Project Instructions

Use these instructions when working inside this Roblox game project.

## Source of Truth

- Scripts live under `src/` and are synced into Studio by Rojo. Edit scripts
  on disk only — never through Studio or MCP. If an emergency Studio edit
  happens, port it back to `src/` in the same session.
- Studio holds everything that is not a script: maps, models, terrain,
  manually placed instances. Record script-relevant Studio-only objects in
  `studio/` notes.
- `default.project.json` defines the mapping; update it when adding new
  top-level sync folders, and record the change in the decision log.

## Project Rules

- Keep plans and docs in English.
- Keep all planning artifacts under `plans/`.
- Update the implementation backlog after every meaningful change.
- Do not generate external assets unless the user explicitly asks.
- Do not publish or overwrite a Roblox place without explicit user approval.
- If using Roblox Studio MCP, verify the active Studio place before changing
  it, and use MCP for scene work, playtests, and reading state — not for
  script editing.
- Only `.luau` source and `.md` docs belong under `src/`. Rojo ignores
  markdown, but `.txt`, `.json`, `.toml`, and `.csv` files there WILL sync
  into the place as instances — never store notes in those formats under
  `src/`.
- Run `stylua src` and `selene src` before finishing a slice when the tools
  are installed.

## Planning First

Before building, create or update a detailed plan in `plans/`.

The plan should define:

- Vision and target player.
- Core loop.
- MVP scope.
- Roblox systems needed.
- Milestones.
- Acceptance criteria.
- Risks and unknowns.
- Implementation backlog.

## Build Loop

1. Read the active plan and backlog.
2. Pick one small milestone or feature slice.
3. Implement only that slice by editing files under `src/`.
4. Verify: lint/format if available; playtest in Studio when behavior changes
   (via MCP or by asking the user). `rojo serve` must be running for changes
   to reach Studio.
5. Update the backlog and decision log.
6. Summarize what changed.
