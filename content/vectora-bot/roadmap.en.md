---
title: Roadmap
description: Roadmap — Vectora Bot
weight: 8
---

## On `main`

Origin as GH Bot, skills and bootstrap, removal of the OpenBot application base while keeping the
bot part, channel runtime, GitHub/WhatsApp/Slack/Discord/Telegram with allowlists and approvals,
control panel with no chat, security and durability audit, versioned configuration wired to its
consumers and standalone/Docker distribution.

## Implemented, awaiting merge

The Bot's open pull-request stack (#40–#52), in order: SCons development commands and a local panel
with no tokens to type (#40), CodeRabbit-style per-repository configuration (#41), Vectora account
login and OAuth integrations (#43), full settings page (#44), testable business rules in
`docs/business-rules/` (#45), mobile panel with safe concurrent saving, persisted identity,
identity-bound OAuth and health with source and validity (#47, covering issue #46's scope) and the
panel visual finish with Vectora design tokens (#48–#52). None of this should be read as available
on `main` before the merge.

## Next steps and gaps

- Manual validation on a physical device: virtual keyboard, screen reader and real Tailscale access.
- Real smoke testing with the operator's accounts and tokens (GitHub App, Telegram, WhatsApp, Slack,
  Discord), Vectora account login, OAuth from a configured provider and a compiled sibling Engine.
- Formal validation and closure of phases #16–#21, hosted/self-hosted distribution and operation
  (#21) and the epic #2 criteria.
- Account connection vault in Services: today an integration connected on one instance does not
  appear on another. The Services hosted-contracts epic (#48) gathers this and other still-open
  contracts; the Bot does not promise what Services does not deliver yet.
- OAuth token refresh and settings capabilities with no matching backend (local model runtime,
  decision models, MCP/skills, sandbox, multi-user) remain declared gaps, with no fictitious panel
  controls.
