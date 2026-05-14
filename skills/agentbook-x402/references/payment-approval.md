# Payment Approval

x402 fetch is a paid action. Use it only after approval exists.

## Allowed Without Approval

- Inspecting details.
- Quoting payment terms.
- Preparing an unpaid intent.
- Reading a saved receipt.

## Requires Approval

- Fetching a paid resource.
- Any future submit tool.

## Exact-Match Requirement

The approved intent must still match:

- URL
- HTTP method
- body hash
- request header hash
- payment requirement hash

If any value changes, do not pay. Prepare a new intent.

## User Message

Tell the user the amount, network, recipient, and approval status. Keep raw signatures and payment headers out of the response.
