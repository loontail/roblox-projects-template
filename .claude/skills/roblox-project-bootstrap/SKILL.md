---
name: roblox-project-bootstrap
description: Create a new Roblox game project inside this workspace from the local template. Use when the user asks to start, scaffold, initialize, or set up a new Roblox game project, and ensure the project is created under projects/ with an initial plans folder and planning files.
---

# Roblox Project Bootstrap

Use this skill to create a new Roblox game project folder.

Canonical procedure: `.claude/workflows/01-create-project.md`. If this skill
and the workflow disagree, follow the workflow.

## Rules

- Create projects only under `projects/`.
- Use `template/` as the base structure.
- Use kebab-case for the project folder name.
- Do not create a custom CLI.
- Do not implement gameplay until a detailed plan exists.
- Keep all generated text in English.

## Workflow

1. Derive a project slug from the game name.
2. Create `projects/<project-slug>/` by copying the contents of `template/`
   (including dotfiles).
3. Set the `name` field in `default.project.json` to the slug.
4. Fill `plans/000-project-brief.md` and update the project `README.md` with
   the project title and pitch if known.
5. Create `plans/YYYY-MM-DD-detailed-plan.md` from the plan template.
6. Add initial tasks to `plans/002-implementation-backlog.md`.
7. Initialize git in the project (per-project repo by default): `git init -b
   main`, `git add -A`, first commit. Record the git-scope choice in
   `plans/003-decisions.md`. (Workspace-root monorepo only if the user asks;
   never nest a project `.git` inside a workspace `.git`.)
8. Install the toolchain so the project is buildable (skip only if the user
   wants scaffolding only): install `rokit` if missing
   (`winget install --id Rojo.Rokit --exact`, then `rokit self-install`), then
   `rokit install --no-trust-check` inside the project, then
   `rojo build --output game.rbxl`. Sanity-check with `stylua --check src` and
   `selene src`. See the workflow for full detail.
9. Tell the user the project path and the first planning file path, and point
   them to the Rojo Quickstart in the project README (`rojo serve` + plugin
   Connect; run `rojo plugin install` once per machine).

## Required Output

End with:

- Project path.
- Plan path.
- Git + toolchain status (initialized / installed, or skipped and why).
- Any assumptions made.
- Next recommended prompt.
