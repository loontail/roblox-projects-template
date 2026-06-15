# Workflow: Build Feature Loop

Use this workflow after the user approves a plan or milestone.

## Steps

1. Read the active detailed plan.
2. Read the implementation backlog.
3. Pick one approved backlog item.
4. Inspect relevant source files under `src/` and Studio state.
5. Implement the smallest complete feature slice by editing files under
   `src/`. Scripts reach Studio through Rojo (`rojo serve` + plugin), never
   through MCP.
6. Verify:
   - Run `stylua src` and `selene src` if the tools are installed.
   - Confirm `rojo serve` is running and serving THIS project: request
     `http://localhost:34872/api/rojo` (e.g. with `Invoke-WebRequest`) and
     check the returned project name. If unreachable or mismatched, ask the
     user to run `rojo serve` inside the project folder and press Connect in
     the Studio Rojo plugin.
   - Use Roblox Studio MCP playtest if available and relevant.
   - Read console output when possible.
7. Fix issues found during verification.
8. Update backlog status.
9. Update decision log if architecture or scope changed.
10. Summarize changes and verification.

## Done When

- One feature slice is implemented.
- The result is verified or the verification gap is clearly stated.
- The backlog reflects the new state.
