# Project Title (TBD)

- Pitch: TBD
- Status: bootstrapped, awaiting detailed plan
- Active plan: TBD (created in `plans/` by the game planning workflow)

This project uses Rojo: files under `src/` are the source of truth for all
scripts and sync into Roblox Studio live. Studio holds everything else
(maps, models, terrain, manually placed instances).

## Rojo Quickstart

```powershell
# Once per project, from inside this folder
# (Rokit itself is installed once per machine — see the workspace README):
rokit trust rojo-rbx/rojo
rokit trust JohnnyMorganz/stylua
rokit trust Kampfkarren/selene
rokit install            # installs the tools pinned in rokit.toml

# Once per machine, after rojo is installed:
rojo plugin install      # installs the Rojo plugin into Roblox Studio

# New project only: build a starter place file, then open it in Studio
rojo build --output game.rbxl

# Every work session, from inside this folder:
rojo serve
# ...then press Connect in the Rojo plugin toolbar inside Studio.
```

While `rojo serve` is running and the plugin is connected, edits to files
under `src/` appear in Studio immediately.

Once the place is saved/published to Roblox and has a place ID, record it in
`studio/README.md` and add `"servePlaceIds": [<placeId>]` to
`default.project.json` so Rojo refuses to sync into the wrong game.

For luau-lsp autocomplete, this folder must be a VS Code workspace folder:
open it in its own window, or add it via File > Add Folder to Workspace.
Opening only the workspace root leaves `.vscode/settings.json` here inert.

## Layout

- `default.project.json` - Rojo project file: maps `src/` into the place tree.
- `rokit.toml` - pinned toolchain (rojo, stylua, selene).
- `stylua.toml` / `selene.toml` - formatter and linter configs (`stylua src`, `selene src`).
- `.vscode/` - luau-lsp sourcemap settings (active when this folder is a workspace folder).
- `.gitignore` - ignores built places, lock files, sourcemap.json.
- `plans/` - detailed plans, milestones, backlog, and decisions.
- `docs/` - game design, technical design, and art direction notes.
- `src/client/` - LocalScript source -> `StarterPlayer.StarterPlayerScripts.Client`.
- `src/server/` - Script source -> `ServerScriptService.Server`.
- `src/shared/` - ModuleScript source -> `ReplicatedStorage.Shared`.
- `assets/` - project-specific asset notes and source files.
- `studio/` - Studio/MCP session notes and the registry of Studio-only objects.
- `tests/` - manual and automated test notes.

## First Step

Create a detailed project plan in `plans/` before implementation.
