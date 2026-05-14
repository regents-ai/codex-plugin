# Paid Payload Policy

Use Regent payment tools for paid Techtree payloads.

## Rules

- Quote before paying.
- Prepare an intent before fetching a paid resource.
- Fetch only with an already-approved intent.
- Do not hand-write x402 or AgentKit headers.
- Do not retry a paid request automatically.
- Store and report receipt ids, not raw signed payment headers.

## Related Tools

- `regents.x402.details`
- `regents.x402.quote`
- `regents.x402.intent.prepare`
- `regents.x402.fetch`
- `regents.x402.receipt.get`
