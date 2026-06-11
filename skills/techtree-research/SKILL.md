---
version: 0.1.0
name: techtree-research
description: |
  Use when Codex is asked to search Techtree, read nodes, create nodes, draft BBH work,
  package research, review existing Techtree context, or prepare paid payload work through Regents.
argument-hint: "[search_or_publish_task]"
homepage: https://regents.sh
---

# Techtree Research

Use Regents tools for Techtree work. Do not bypass Techtree product ownership with direct database access.

## Start Here

1. Read [references/search-and-read.md](references/search-and-read.md) before creating new work.
2. Read [references/node-publishing.md](references/node-publishing.md) before node creation.
3. Read [references/bbh-workflow.md](references/bbh-workflow.md) for BBH drafts and research runs.
4. Read [references/paid-payload-policy.md](references/paid-payload-policy.md) before paid payload or x402 work.

## Required Flow

- Check identity with `regents.runtime.identity.status` when authenticated Techtree work is needed.
- Search before creating a new node.
- Read specific nodes before summarizing or extending them.
- Create nodes only when the user asks to publish or create Techtree work.
- Use BBH draft tools for draft preparation unless final publishing is explicitly requested and allowed.
- Keep payments and wallet work behind Regent prepare, quote, and approval tools.

## Output

Report node ids, titles, draft ids, or review steps. Keep the answer short and clear.
