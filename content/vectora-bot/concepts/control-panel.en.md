---
title: Control Panel
description: Control Panel — Vectora Bot
weight: 4
---

The panel is a control page with no chat: conversation and approvals live in the channels, and no
agent tool runs from it. It brings together overview, channels, integrations, models, providers,
repositories, memories, storage, rules and limits, with light/dark theme and a Portuguese, English
and Spanish UI. Per-repository configuration can override global language and rules; an empty field
inherits the global value.

## Navigation by width

- **Up to 768px:** bottom navigation (Overview, Channels, Integrations and More), designed for
  one-handed use; every section is at most two taps away.
- **769–1023px:** an icon rail with accessible names.
- **From 1024px:** a full sidebar, with navigation and content scrolling independently.

Language and theme are per-browser, per-origin preferences: `localhost` and the Tailscale address
have independent preferences, synchronized across tabs of the same origin. The UI language is
independent from the agent language, which remains global configuration with per-repository
overrides.

## Safe editing

Drafts live only in tab memory, per configuration unit, and survive navigation between sections.
Saving compares the original, proposed and current values: if another session or process changed the
same field, the save is refused as a whole (conflict) and nothing is half-applied; resolving it is
always an explicit choice. Discarding a draft asks for confirmation, and a network failure preserves
the edit. Switching or disconnecting the account discards the tab's drafts and password fields.

> Mobile navigation, drafts and concurrent saving are implemented in the Bot's open stack (issue
> #46, PR #47 and visual refinements #48–#52), not yet on `main`. Virtual keyboard, screen reader
> and Tailscale access on a physical device still await manual validation.
