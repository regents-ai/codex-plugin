# Remote MCP

Use the remote endpoint only when the user has configured a Platform-hosted Regents MCP server.

## Expected Shape

```toml
[mcp_servers.regents]
url = "https://mcp.regents.sh/mcp"
bearer_token_env_var = "REGENTS_MCP_TOKEN"
startup_timeout_sec = 20
tool_timeout_sec = 120
enabled = true
```

## Rules

- Platform owns remote authentication, sessions, audits, and approvals.
- The remote service should expose the same curated tool names as local MCP.
- Bearer-token auth can be used first. OAuth can come later.
- Do not bypass Platform approval records for payment or wallet submission.

## Failure Handling

- If remote auth fails, ask the user to check `REGENTS_MCP_TOKEN`.
- If the server does not list tools, ask the user to confirm the MCP sidecar is deployed.
- If a wallet action cannot be submitted, report that approval is missing or expired.
