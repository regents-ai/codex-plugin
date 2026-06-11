# AgentBook Registration

AgentBook registration binds a Regent agent wallet to human-backed trust.

## Tools

- `regents.agentbook.status`: read the current trust state.
- `regents.agentbook.register_prepare`: prepare a hosted registration session.

## Flow

1. Read identity with `regents.runtime.identity.status`.
2. Read AgentBook status.
3. If unregistered, prepare registration.
4. Tell the user the human approval step must be completed outside Codex.
5. Re-check status after the user completes registration.

## Rules

- Do not store full World proof payloads.
- Do not claim the agent is human-backed until the status tool confirms it.
- Do not call raw World CLI commands when a Regent tool exists.
