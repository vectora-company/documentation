---
title: Operation
description: Operation — Vectora Bot
weight: 3
---

Monitor from the panel: sessions, queued reviews, pending deliveries, tokens in the last 24 hours,
per-channel activity and turns. A periodic sweep expires approvals and delivers the pending outbox
without depending on a new message.

## Health with source and validity

Each health indicator declares where it came from, when it was measured, how long it is valid and
its collection state (`fresh`, `stale` or `missing`). Expired or absent data shows as unknown, never
as healthy. The queue declares its size, the age of the oldest item and when a timestamp is unknown;
an empty queue has no age. A present credential is shown as unverified — presence does not prove
validity at the provider — and probing the Engine binding proves the native contract responds, not
that the model provider is available.

> Indicators with source, timestamp and validity are in the Bot's open stack (PR #47, row
> presentation in #50), not yet on `main`.
