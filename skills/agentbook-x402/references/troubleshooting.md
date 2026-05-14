# Troubleshooting

## AgentBook

- Missing identity: ask the user to complete Regent identity setup.
- Unregistered agent: use `regents.agentbook.register_prepare`.
- Registration pending: wait for the human approval step, then re-check status.

## x402

- No payment required: report that the resource did not request payment.
- No supported requirement: Regent does not support the offered scheme or network yet.
- Amount above limit: prepare a new quote with a higher user-approved maximum or stop.
- Intent not approved: tell the user payment is prepared but not approved.
- Terms changed: stop and prepare a new intent.
- Receipt missing: ask for the receipt id or run the fetch again only with a fresh approved intent.

## Secrets

Never print or store private keys, signed payment headers, auth headers, SIWA receipts, or full World proof payloads.
