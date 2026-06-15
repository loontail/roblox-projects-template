# Roblox AI Workspace

This workspace is for building multiple Roblox games with AI-assisted planning and Studio automation.

The workspace is intentionally organized around reusable project templates, Claude skills, and repeatable workflows. There is no custom CLI in this setup.

## Directory Layout

- `.claude/skills/` - reusable Claude skill instructions for Roblox project work.
- `.claude/workflows/` - step-by-step workflows Claude should follow.
- `.claude/commands/` - optional Claude Code slash-command prompts.
- `template/` - the base folder to copy when starting a new Roblox game project. It is a ready Rojo project (`default.project.json`, `rokit.toml`, starter `src/`).
- `projects/` - all real Roblox game projects must be created here.
- `notes/` - workspace-level notes and operating workflow.
- `assets/`, `scripts/` - legacy/shared workspace folders (currently empty). New project-specific work lives under `projects/<project-slug>/`.

## Core Rules

1. Create every game project inside `projects/`.
2. Use `template/` as the base for new projects.
3. Start every project with a detailed plan in `projects/<project-slug>/plans/`.
4. Do not generate or import assets as part of the default workflow. Asset generation is a separate future workflow.
5. Keep project documentation, plans, and Claude instructions in English.
6. Use Roblox Studio MCP only against the currently open Studio place, and verify the active target before making changes.

## Prerequisites

- Roblox Studio installed.
- Rokit toolchain manager. Once per machine, install it with
  `winget install --id Rojo.Rokit --exact` (or `cargo install rokit`, or
  download `rokit.exe` from https://github.com/rojo-rbx/rokit/releases), then
  run `rokit self-install`. Restart the terminal (and VS Code) so PATH picks up
  `%USERPROFILE%\.rokit\bin`; verify with `rokit --version`. Each project pins
  its tools in `rokit.toml`; run `rokit install` inside the project (use
  `rokit install --no-trust-check` in non-interactive shells, where the trust
  prompts would otherwise hang).
- The Rojo Studio plugin (`rojo plugin install` after Rojo is installed).
  Scripts under `src/` reach Studio through `rojo serve` + plugin Connect.
- VS Code with the luau-lsp extension (`JohnnyMorganz.luau-lsp`) for
  autocomplete and type checking. Per-project `.vscode/` settings apply only
  when the project folder is itself a VS Code workspace folder — open
  `projects/<slug>` in its own window, or add it via
  File > Add Folder to Workspace. Opening only this root leaves them inert.
- A Roblox Studio MCP server connected to Claude Code (optional; lets Claude
  edit the scene, playtest, and read state — script sync is Rojo's job).
- Git. The project bootstrap workflow initializes each project under
  `projects/<slug>/` as its own git repository by default, so every AI change
  to a game is reviewable and revertable. The workspace root itself is left
  non-git; only choose a single root-level repo (monorepo) if you prefer it,
  and never nest a project `.git` inside a workspace `.git`. A root
  `.gitignore` is included for the monorepo case.

## Recommended Claude Flow

Slash commands are the quickest entry points: `/new-roblox-project`,
`/plan-roblox-game`, `/build-roblox-feature`. The equivalent plain prompts:

1. Ask Claude to use the project bootstrap workflow:

   ```text
   Create a new Roblox project named "My Game Idea" in this workspace. Use the template and create the first detailed plan before implementation.
   ```

2. Ask Claude to plan:

   ```text
   Use the Roblox game planning workflow. Generate a detailed MVP plan for this game in the project's plans folder. Do not implement yet.
   ```

3. After you approve the plan, ask Claude to build one slice at a time:

   ```text
   Use the Roblox implementation loop. Build milestone 1 from the approved plan, update the backlog, and verify through Roblox Studio MCP if available.
   ```

See `.claude/workflows/` for the exact operating procedures.
