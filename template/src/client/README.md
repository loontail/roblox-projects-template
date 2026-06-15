# Client Scripts

Client-side Luau source, synced by Rojo into
`StarterPlayer.StarterPlayerScripts.Client`.

`init.client.luau` is the entry point (the folder itself becomes a
LocalScript); add sibling `.luau` ModuleScripts next to it and require them
from the entry point.

Typical responsibilities:

- Input handling.
- Camera behavior.
- UI controllers.
- Client-only visual effects.
- Local prediction or presentation logic.

Keep only Luau source here. This README is ignored by Rojo (markdown), but
`.txt`/`.json`/`.toml`/`.csv` files WOULD sync into the place as instances.
