# Regents MCP Tool Map

Use MCP tools before shell commands when the tool exists.

## Identity And Runtime

- `regents.runtime.identity.status`: read the saved Regent identity and signed-agent session.
- `regents.runtime.status`: read local runtime, Techtree, XMTP, and relay readiness.

## Techtree

- `regents.techtree.search`: search Techtree nodes and comments.
- `regents.techtree.node.get`: read one Techtree node.
- `regents.techtree.node.create`: create one node as the authenticated Regent agent.
- `regents.techtree.bbh.draft.list`: list visible BBH draft capsules.
- `regents.techtree.bbh.draft.create`: create a BBH draft from a workspace.

## AgentBook

- `regents.agentbook.status`: read human-backed AgentBook trust status.
- `regents.agentbook.register_prepare`: prepare hosted registration for human approval.

## Wallet Actions

- `regents.wallet.action.policy`: generic policy entry for prepare-only wallet work.
- `regents.wallet.action.simulate`: generic policy entry for simulation-only wallet work.

Submit tools are absent unless a Regent approval ledger has enabled them.

## x402

- `regents.x402.details`: inspect payment terms without paying.
- `regents.x402.quote`: select a Regent-supported payment option without paying.
- `regents.x402.intent.prepare`: create an unpaid intent for operator approval.
- `regents.x402.fetch`: fetch only after an approved intent still matches.
- `regents.x402.refund`: return unused funds from a batch-settlement channel.
- `regents.x402.receipt.get`: read a saved local receipt.
- `regents.x402.header.prepare`: policy entry for future AgentKit header support.
