# Shared Modules

Shared Luau ModuleScripts, synced by Rojo into `ReplicatedStorage.Shared`.
Both server and client can require them:

```luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Hello = require(ReplicatedStorage.Shared.Hello)
```

Typical responsibilities:

- Constants.
- Types.
- Utility modules.
- Remote names and contracts.
- Shared configuration.

Keep only Luau source here. This README is ignored by Rojo (markdown), but
`.txt`/`.json`/`.toml`/`.csv` files WOULD sync into the place as instances.
