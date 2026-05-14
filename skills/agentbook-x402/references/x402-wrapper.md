# x402 Wrapper

Regent-owned x402 calls use a quote, intent, approval, fetch sequence.

## Tools

- `regents.x402.details`: inspect a protected URL without paying.
- `regents.x402.quote`: select a supported payment option without paying.
- `regents.x402.intent.prepare`: create an unpaid intent.
- `regents.x402.fetch`: fetch with an already-approved matching intent.
- `regents.x402.receipt.get`: read a saved receipt.

## Flow

1. Inspect terms.
2. Quote terms with an optional maximum amount.
3. Prepare an unpaid intent.
4. Wait for operator approval.
5. Fetch only when the approved intent still matches the request and payment terms.
6. Report the receipt id.

## Rules

- Codex must not create payment headers directly.
- Codex must not approve its own payment intent.
- If URL, method, body, headers, or payment terms changed after approval, stop and prepare a new intent.
- Do not automatically retry a paid request.
