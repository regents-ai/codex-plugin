---
version: 0.1.0
name: regents-operator
description: |
  Use when Codex is asked to operate a Regent agent, check identity, inspect runtime readiness,
  prepare wallet actions, review MCP tool policy, or work across Platform, Autolaunch,
  Techtree, SIWA, ERC-8004, AgentBook, and local regents-cli state.
argument-hint: "[task]"
homepage: https://regents.sh
---

# Regents Operator

Use the Regents MCP tools as the Regent-owned operator surface. Codex is an operator brain for the agent, not the wallet owner.

## Start Here

1. Read [references/mcp-tool-map.md](references/mcp-tool-map.md) for the available tool surface.
2. Read [references/identity-and-wallet-boundary.md](references/identity-and-wallet-boundary.md) before identity or wallet work.
3. Read [references/approval-policy.md](references/approval-policy.md) before any money, registry, AgentBook, ENS, or ERC-8004 action.
4. Use [references/local-setup.md](references/local-setup.md) when the local MCP server is missing or unhealthy.
5. Use [references/remote-mcp.md](references/remote-mcp.md) only when the user is connecting Codex to the Platform-hosted endpoint.

## Required Flow

- Start with `regents.runtime.identity.status` for identity-dependent work.
- Use `regents.runtime.status` when local readiness matters.
- Prefer read and prepare tools before writes.
- Never ask Codex to store, reveal, or copy private keys, signed receipts, access tokens, or auth headers.
- Never invent an onchain action or payment header. Use Regent tools only.
- If a wallet action is needed, prepare it and report the approval requirement.
- If the needed tool is unavailable, say which Regent command or service needs to be enabled. Do not bypass the Regent tool surface.

## Output

Report the result in plain English. Include the current identity state, the action prepared or completed, and the human approval step when one exists.
