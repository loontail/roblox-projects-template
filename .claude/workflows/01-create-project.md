# Workflow: Create a New Roblox Project

Use this workflow when starting a new game.

## Preconditions

1. Convert the requested game name to a kebab-case slug.
2. If `projects/<slug>/` already exists, stop and ask the user instead of overwriting.

## Steps

1. Create `projects/<slug>/` by copying ALL contents of `template/`,
   including dotfiles (`.gitignore`, `.vscode/`). Use
   PowerShell `Copy-Item -Recurse template projects\<slug>` or
   bash `cp -r template/. projects/<slug>/` (the trailing `/.` matters —
   `template/*` silently drops dotfiles). Verify the dotfiles landed
   (`Get-ChildItem -Force` / `ls -a`).
2. Set the `name` field in `projects/<slug>/default.project.json` to the slug.
3. Fill `projects/<slug>/plans/000-project-brief.md` from the user's request:
   title, pitch, target player, genre, core fantasy, MVP goal. Leave unknown
   fields as TBD instead of inventing them.
4. Rewrite `projects/<slug>/README.md` so it describes this project, not the
   template: project title, one-sentence pitch, current status (e.g.,
   "bootstrapped, awaiting detailed plan"), path to the active plan file.
   Keep the Rojo Quickstart and Layout sections.
5. Create `projects/<slug>/plans/YYYY-MM-DD-detailed-plan.md` (today's date) as
   a copy of `001-detailed-plan-template.md`. Filling it in is the job of
   `.claude/workflows/02-detailed-game-plan.md`, not this workflow.
6. Update `projects/<slug>/plans/002-implementation-backlog.md`: confirm
   "Project folder created" is checked off under Done, and tick the git and
   toolchain items there once steps 7–8 succeed; keep "Create detailed plan"
   in Ready.

7. Initialize git in the project (per-project repo by default). From inside
   `projects/<slug>/`:
   - `git init -b main`, then `git add -A`, then a first commit such as
     `Bootstrap <slug> from workspace template`. The template `.gitignore`
     keeps built places, lock files, and `sourcemap.json` out of history;
     confirm `game.rbxl` is ignored with `git check-ignore game.rbxl`.
   - Each project is its own repo. Choose a single workspace-root repo instead
     only if the user wants a monorepo — never nest a project `.git` inside a
     workspace `.git`. Record the choice in `plans/003-decisions.md`.

8. Install the toolchain so the project is immediately buildable. This is
   machine-mutating; skip it only if the user wants the folder scaffolded and
   nothing else.
   - If `rokit` is not on PATH, install it once per machine:
     `winget install --id Rojo.Rokit --exact --accept-source-agreements
     --accept-package-agreements` (or `cargo install rokit`, or download
     `rokit.exe` from the Rokit releases). Then run `rokit self-install`.
     winget/self-install edit PATH for *new* shells only, so until the
     terminal restarts call rokit by full path:
     `%USERPROFILE%\.rokit\bin\rokit.exe`.
   - From inside `projects/<slug>/`: `rokit install --no-trust-check` installs
     the tools pinned in `rokit.toml` (rojo, stylua, selene). Use
     `--no-trust-check` in non-interactive shells — the interactive trust
     prompts (`rokit trust <source>`) hang otherwise.
   - Build an openable starter place: `rojo build --output game.rbxl`
     (gitignored).
   - Sanity-check the configs: `stylua --check src` and `selene src` should
     both pass.
9. Once per machine, the Rojo Studio plugin is needed for live sync:
   `rojo plugin install`. This cannot be scripted reliably from here — tell
   the user to run it (or install the plugin from the Studio toolbox).
10. Remind the user: once the place is saved/published and has a place ID,
    record it in `studio/README.md` and add `"servePlaceIds": [<placeId>]`
    to `default.project.json`.
11. Do not implement gameplay yet unless the user explicitly asks.

## Done When

- `projects/<slug>/` exists with the full template structure, including
  dotfiles (`.gitignore`, `.vscode/`).
- `000-project-brief.md` reflects the user's request.
- A dated detailed-plan file exists, ready to be filled by the planning
  workflow.
- The project is a git repo with an initial commit (unless the user chose a
  workspace-level repo), and the decision is recorded in `003-decisions.md`.
- The toolchain installed and `rojo build` produced `game.rbxl` (verified),
  unless the user opted out of toolchain install.
- The user knows the project path and the recommended next step (usually
  `/plan-roblox-game`).
