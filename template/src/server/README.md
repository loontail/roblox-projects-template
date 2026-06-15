# Server Scripts

Server-side Luau source, synced by Rojo into `ServerScriptService.Server`.

`init.server.luau` is the entry point (the folder itself becomes a Script);
add sibling `.luau` ModuleScripts next to it and require them from the entry
point.

Typical responsibilities:

- Server-authoritative gameplay logic.
- Player state.
- Rewards and economy validation.
- DataStore/ProfileService integration.
- Anti-exploit checks.

Keep only Luau source here. This README is ignored by Rojo (markdown), but
`.txt`/`.json`/`.toml`/`.csv` files WOULD sync into the place as instances.
