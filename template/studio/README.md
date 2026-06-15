# Roblox Studio Notes

The Studio place is canonical for everything that is NOT a script: maps,
models, terrain, manually placed instances. Scripts are canonical under
`src/` and arrive via Rojo — do not edit them inside Studio.

Use this folder to record:

- Place name and place ID. Consider pinning the ID via `servePlaceIds` in
  `default.project.json` so Rojo refuses to sync into the wrong game.
- Rojo connection notes (project file, port if non-default).
- Studio-only objects that scripts depend on (full paths and names), so code
  and plans can reference them reliably.
- MCP session notes and manual setup steps.

Before Claude changes Studio through MCP, it must verify the active place.
