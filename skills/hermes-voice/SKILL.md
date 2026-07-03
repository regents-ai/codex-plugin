---
version: 0.1.0
name: hermes-voice
description: |
  Use when a local (self-hosted) Hermes user wants the Regents app to do two-way
  voice — Hermes speaks, the user speaks back — over OpenAI realtime
  (gpt-realtime-2). Covers starting the gateway with `regents voice serve`, its
  env-indirection OpenAI key config, and pairing the app by scanning the QR the
  CLI prints.
argument-hint: "[voice_setup_task]"
homepage: https://regents.sh
---

# Hermes Local Voice (gpt-realtime-2)

Hosted Hermes agents (fly.io sprites) already do two-way voice: the Regents app
connects over WebRTC to OpenAI's realtime API, Hermes speaks, and the user
speaks back. This skill is for **local, self-hosted Hermes** users who want the
same thing.

Codex does not own voice keys or mint credentials. This skill explains how to
run the local voice gateway with the Regents CLI and how the app pairs to it.

## Start The Local Gateway

The Regents CLI ships the gateway. Start it with:

```bash
regents voice serve
```

It serves the `/hermes/voice/*` endpoints on the configured voice port (default
`8787`) and mints OpenAI realtime sessions on `gpt-realtime-2`, mirroring the
hosted sprite. On startup it prints a **QR code**: open the Regents app and scan
it to pair the phone with this local gateway. Leave `regents voice serve`
running while you use voice.

## What The App Expects (fixed, matches the hosted sprite)

The Regents app talks to two endpoints on the Hermes voice gateway:

- `POST /hermes/voice/session` — mints a short-lived OpenAI realtime
  `client_secret` and returns the session envelope (below).
- `GET  /hermes/voice/status` — reports whether voice is ready.

The session response shape the app consumes (do not change these keys — they are
the shared contract with the app and the mobile backend):

```json
{
  "session_id": "…",
  "agent_id": "…",
  "expires_at": "…ISO…",
  "realtime": {
    "provider": "openai-realtime",
    "model": "gpt-realtime-2",
    "client_secret": "…ephemeral…",
    "client_secret_expires_at": "…ISO…",
    "calls_url": "https://api.openai.com/v1/realtime/calls"
  },
  "tools": [ /* the voice tool registry — see assets/voice-tools.json */ ]
}
```

The model (`gpt-realtime-2`) is bound to the ephemeral `client_secret` at mint
time via `POST https://api.openai.com/v1/realtime/client_secrets` with a
`session.model` of `gpt-realtime-2`. The app then POSTs its SDP offer to
`calls_url` with that `client_secret` — it never sends `session.update`. So the
local gateway must bind the whole session (model, voice, transcription, tools)
when it mints the secret, exactly like the hosted gateway.

## Configuration (bring your own OpenAI key, env-indirection)

The gateway reads settings from the Regents CLI config (`~/.regent/config.json`)
under `services.voice`. The OpenAI API key is supplied by **env-indirection**:
config stores the *name* of an environment variable (`openaiApiKeyEnv`, default
`OPENAI_API_KEY`), never the key itself. Export that variable with your own
OpenAI API key before serving:

```bash
export OPENAI_API_KEY="sk-…"   # or the var named by services.voice.openaiApiKeyEnv
regents voice serve
```

If the named variable is not set, `regents voice serve` fails fast with a clear
message — there is no fallback source. See
[references/voice-gateway-config.md](references/voice-gateway-config.md) for the
full `services.voice` settings and the session-config shape. The canonical voice
tool registry is [assets/voice-tools.json](../../assets/voice-tools.json) —
identical to what the hosted sprite writes, so hosted and local agents advertise
the same tools.

## Pairing (QR)

The phone cannot reach a laptop's `localhost`, so the app pairs explicitly:
`regents voice serve` prints a QR encoding a small pairing payload
(`{ baseUrl, token }`) — the gateway's reachable base URL plus a required pairing
token. Scanning it in the Regents app points the app at this local gateway and
authorizes it. The pairing token gates every `/hermes/voice/*` request: without
it, session minting is rejected, so no one else on the network can spend your
OpenAI key. The token is distinct from the OpenAI API key.

## Rules

- Codex never stores, reveals, or mints OpenAI keys, pairing tokens, or
  `client_secret`s.
- Keep the session response keys byte-identical to the hosted contract.
- Money-affecting voice tools stay behind the app's existing approval flow.
