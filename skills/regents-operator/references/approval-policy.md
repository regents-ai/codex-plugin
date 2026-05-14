# Approval Policy

Use read, quote, prepare, and simulate tools first. Treat payment and onchain actions as approval-gated.

## Risk Classes

- Read: inspect state.
- Write: create product workflow state.
- Prepare: create an unsigned or unpaid action record.
- Simulate: check an action before submission.
- Submit: send a transaction or payment.

## Rules

- Submit is unavailable by default.
- A paid x402 fetch requires an approved intent.
- A wallet submit requires an approved intent and an exact hash match.
- If the requested action changes after approval, stop and ask for a new approval.
- Never retry a payment or wallet action automatically.

## What To Tell The User

State the prepared action, the amount or chain if relevant, and the approval step. Avoid raw payload dumps unless the user explicitly asks for the machine-readable output.
