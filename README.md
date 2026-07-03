# codex-regents-plugin

Codex plugin for Regents.

## What Is Included

- `regents-operator`: identity, runtime, wallet-action preparation, and approval rules.
- `techtree-research`: Techtree search, node creation, and BBH draft workflows.
- `agentbook-x402`: AgentBook trust checks and Regent-owned x402 payment flow.
- `hermes-voice`: run two-way `gpt-realtime-2` voice for a local Hermes with `regents voice serve`, configure the OpenAI key via env-indirection, and pair the Regents app by scanning the QR the CLI prints.
- `.mcp.json`: local MCP server config that starts `@regentslabs/cli`.
- `agents/openai.yaml`: install-surface metadata following the same shape used by the HeyGen plugin example.

## Local MCP Server

The bundled MCP config starts:

```bash
npx -y @regentslabs/cli@latest mcp serve --transport stdio
```

The local Regent runtime owns wallet access, SIWA receipts, product API sessions, and x402 payment signing. Codex calls tools and reports outcomes.

## Local Install

Add this plugin to a repo or personal marketplace. A repo marketplace entry can point directly at this folder:

```json
{
  "name": "codex-regents-plugin",
  "source": {
    "source": "local",
    "path": "./codex-regents-plugin"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Developer Tools"
}
```

Restart Codex after updating the marketplace.

## Safety Rules

- Codex does not own wallet custody.
- x402 payment fetches require an approved Regent intent.
- Wallet submissions stay unavailable unless a Regent approval record enables them.
- Secrets, signed payment headers, SIWA receipts, and full World proof payloads must not be copied into chat or files.

## Structure Notes

This plugin mirrors the structural pattern of the OpenAI HeyGen plugin example: root manifest, root agent metadata, skill-level agent metadata, and focused reference files under each skill.
