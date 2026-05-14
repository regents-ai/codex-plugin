# Local Setup

The bundled MCP config starts the local Regents server with:

```bash
npx -y @regentslabs/cli@latest mcp serve --transport stdio
```

## Required Local State

- `@regentslabs/cli` must run through `npx`.
- Regent config and state should exist under the operator's configured Regent home.
- The local wallet source must be available to `regents-cli`.
- SIWA, Platform, Techtree, and Autolaunch endpoints must be reachable when their tools are used.

## Checks

Use these when debugging a local setup:

```bash
regents mcp tools list --json
regents mcp doctor --json
regents identity status --json
regents runtime status --json
```

If the MCP server is missing, ask the user to install or update `@regentslabs/cli`. If identity is missing, ask them to run the Regent identity setup flow outside Codex.
