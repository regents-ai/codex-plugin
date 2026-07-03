# Voice Gateway Configuration (local, via the Regents CLI)

The local Hermes voice gateway is started by `regents voice serve` and reads its
settings from the Regents CLI config file (`~/.regent/config.json`) under
`services.voice`. Defaults mirror the hosted sprite so hosted and local agents
behave identically.

## `services.voice` settings

| Setting | Default | Purpose |
| --- | --- | --- |
| `openaiApiKeyEnv` | `OPENAI_API_KEY` | **Name** of the env var holding the OpenAI API key (env-indirection). The raw key is never written to config. |
| `port` | `8787` | Port the gateway binds. |
| `model` | `gpt-realtime-2` | Model bound to the ephemeral secret at mint time. |
| `transcriptionModel` | `gpt-realtime-whisper` | Input transcription model. |
| `defaultVoice` | `marin` | Default output voice. |
| `reasoningEffort` | `low` | Reasoning effort (`gpt-realtime-2` also supports `minimal`/`medium`/`high`/`xhigh`). |
| `sessionTtlSeconds` | `60` | Ephemeral secret / session lifetime. |
| `toolRegistryPath` | `~/.regent/config/voice-tools.json` | Path to the voice tool registry (falls back to the bundled byte-parity registry when absent). |

The OpenAI API key is supplied only through the env var named by
`openaiApiKeyEnv`. If it is unset, `regents voice serve` fails fast — there is no
fallback source.

The gateway listens on the configured port and serves `/hermes/voice/session`,
`/hermes/voice/status`, `/hermes/voice/prewarm`, `/hermes/voice/disconnect`,
`/hermes/voice/tool-result`, and `/hermes/voice/healthz`. Every request must
carry the pairing token from the QR (`{ baseUrl, token }`); requests without it
are rejected before any OpenAI mint. The pairing token is distinct from the
OpenAI API key.

## Session config sent when minting the ephemeral secret

The gateway POSTs this to `https://api.openai.com/v1/realtime/client_secrets`.
This is the GA realtime session shape — audio config lives under
`session.audio.input` / `session.audio.output`, model under `session.model`:

```json
{
  "session": {
    "type": "realtime",
    "model": "gpt-realtime-2",
    "reasoning": { "effort": "low" },
    "audio": {
      "input": { "transcription": { "model": "gpt-realtime-whisper" } },
      "output": { "voice": "marin" }
    },
    "instructions": "You are the live voice layer for this user's Hermes agent. Answer ordinary conversation directly. Use Hermes tools only for agent work, runtime state, long-running work, terminal operations, or explicit requests to ask Hermes. Use device tools only for device-owned actions. Never claim a tool result you do not have. Money-affecting actions require explicit user approval and the prepared wallet-action flow.",
    "tools": [ /* function tools derived from the voice tool registry */ ]
  }
}
```

Each registry entry becomes a realtime function tool:
`{ "type": "function", "name", "description", "parameters": { "type": "object", "additionalProperties": true } }`.

## Notes

- The model is bound here, at mint time. The app never overrides it and never
  sends `session.update`; it only POSTs its SDP offer to `calls_url` with the
  returned `client_secret`. So getting `gpt-realtime-2` end-to-end is entirely a
  function of `services.voice.model` at the gateway.
- Keep the tool registry identical to
  [assets/voice-tools.json](../../../assets/voice-tools.json) so the app sees the
  same tools locally and hosted.
