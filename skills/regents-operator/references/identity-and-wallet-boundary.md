# Identity And Wallet Boundary

Codex does not own wallet custody.

## Source Of Truth

- SIWA proves Regent agent identity.
- AgentBook proves a wallet is human-backed when that route is needed.
- ERC-8004 and onchain registries own durable ownership and agent identity records.
- Product APIs own product workflow state.
- Local `regents-cli` state is a downstream operator cache.

## Rules

- Read identity before preparing product or payment work.
- Do not expose private keys, SIWA receipts, access tokens, auth headers, signed payment headers, or full World proof payloads.
- Do not ask the user to paste secrets into chat.
- Do not construct wallet transactions manually when a Regent prepare tool exists.
- If a tool returns a prepared action, report what it is and what the operator must approve.

## Local Wallet Use

The local MCP server may read the configured Regent wallet through `regents-cli`. That boundary belongs to the Regent runtime. Codex should call the tool and report the result, not manage key material itself.
