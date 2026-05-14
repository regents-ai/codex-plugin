---
version: 0.1.0
name: agentbook-x402
description: |
  Use when Codex is asked to work with AgentBook, AgentKit, World human-backed trust,
  x402 paid endpoints, payment quotes, payment intents, or paid Regent/Techtree payloads.
argument-hint: "[agentbook_or_x402_task]"
homepage: https://regents.sh
---

# AgentBook And x402

Use Regent-owned tools for AgentBook and x402 work. Codex should never create its own payment or identity path.

## Start Here

1. Read [references/agentbook-registration.md](references/agentbook-registration.md) for human-backed trust checks.
2. Read [references/x402-wrapper.md](references/x402-wrapper.md) before any paid endpoint call.
3. Read [references/payment-approval.md](references/payment-approval.md) before using `regents.x402.fetch`.
4. Read [references/troubleshooting.md](references/troubleshooting.md) when a paid call or registration check fails.

## Rules

- Check `regents.agentbook.status` before using AgentBook-gated flows.
- If the agent is not registered, use `regents.agentbook.register_prepare` and report the human approval step.
- Use `regents.x402.details` and `regents.x402.quote` before any paid request.
- Use `regents.x402.intent.prepare` to create an unpaid intent.
- Use `regents.x402.fetch` only when the user/operator has already approved the exact intent outside Codex.
- Use `regents.x402.receipt.get` to inspect saved payment receipts.
- Do not hand-write signed AgentKit headers.
- Do not store full World proof payloads in task notes or generated files.
- Stop before any wallet submit unless an approved Regent submit tool is present.

## Output

Say whether the agent is human-backed, whether registration is ready, what the payment quote is, and what action the human/operator needs to complete.
