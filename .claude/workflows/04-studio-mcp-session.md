# Workflow: Roblox Studio MCP Session

Use this workflow when Claude needs to modify the open Roblox Studio place.

## Preflight

1. Confirm a Roblox Studio MCP server is actually connected in this session
   (check the available tools). If it is not, stop and tell the user how to
   connect it before continuing — do not simulate Studio changes.
2. Confirm Roblox Studio is open.
3. Confirm the intended place is open. If multiple Studio windows are open,
   identify the active target explicitly.
4. Inspect the relevant game tree or scripts before editing.

## Editing Rules

- Use MCP for scene work only: instances, models, properties, playtests,
  reading state. Do not create or edit scripts through MCP — scripts live
  under `src/` and reach Studio via Rojo.
- If a script must be changed in Studio as an emergency, port the change back
  to `src/` in the same session.
- Make small, reversible changes.
- Prefer creating named folders/models over anonymous objects.
- Do not delete large object trees without explicit approval.
- Do not publish the place without explicit approval.
- Document Studio-only objects (maps, models, manually placed instances) in
  the project's `studio/` notes instead of duplicating them in `src/`.
- Keep project files and planning docs aligned with Studio changes.

## Verification

After behavior changes:

1. Start Play mode if possible.
2. Read console output.
3. Capture visible issues in the project notes or backlog.
4. Fix blocking errors.

## Done When

- The Studio change is complete.
- Errors are fixed or documented.
- The project plan/backlog is updated.
