---
title: Vectora Bot
description:
  Self-hosted AI agent for GitHub, WhatsApp, Slack, Discord and Telegram, running the operator's
  model and credentials on the Vectora Engine runtime.
images:
  - /vectora-bot/social-preview.png
aliases:
  - /en/gh-bot/
type: docs
weight: 2
cascade:
  type: docs
---

![Vectora Bot — self-hosted agent in your channels](/vectora-bot/banner.svg)

**Vectora Bot** is a self-hosted AI agent that runs in the channels you already use — GitHub,
WhatsApp, Slack, Discord and Telegram — with the operator's chosen model and the
[Vectora Engine](../engine/) runtime. Pull-request review is one workflow, not the product boundary.

Conversations live in the channels. The web panel is control only: login, provider and channel
configuration, queues, usage and instance health. There is no chat or agent execution inside the
panel.

- **Self-hosted:** infrastructure, credentials and data under the operator's control.
- **Your model:** your endpoint and model, with no opaque LLM subscription.
- **Direct channels:** operator adapters, with no hosted relay in the message path.
- **In-channel approvals:** external effects show the call and arguments before execution.

Source code and contributions:
[Vectora Bot on GitHub](https://github.com/vectora-company/vectora-bot).

> The logo and banner on this page are Vectora Bot's provisional visual identity.

> **Current state:** channels, reviews, approvals and the basic control panel are on `main`.
> Per-repository configuration, account login and OAuth integrations, the settings page, business
> rules and the mobile panel with safe concurrent saving are implemented in a still-open
> pull-request stack (Bot #40–#52), awaiting merge and manual validation on a real device. The pages
> in this section describe that set and mark what is not on `main` yet; see the
> [Roadmap](./roadmap/).

## Start here

- [Getting Started](./getting-started/)
- [Concepts](./concepts/)
- [Guides](./guides/)
- [Reference](./reference/)
- [Deployment](./deployment/)
- [Security](./security/)
- [FAQ](./faq/)
- [Roadmap](./roadmap/)
