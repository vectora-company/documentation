---
title: Integrations and OAuth
description: Integrations and OAuth — Vectora Bot
weight: 3
---

The panel brings together the Vectora integration catalog: connect via OAuth through the Services
broker or save a manual key, with status always read from the backend and confirmed disconnect
removing the local credential. Credentials stay in the instance local vault, outside versioned
configuration, and the panel API returns status only, never values. Signing in to a Vectora account
is optional: self-hosted mode keeps working without an account.

Each OAuth flow belongs to the identity that started it and has expiry and single use. Cancellation
is persisted, a pending flow resumes after a panel restart within its validity and an expired flow
is marked expired, without half-completing a connection.

Known gaps: there is no account connection vault in Services yet, so an integration connected on one
instance does not automatically appear on another; and OAuth token refresh is not yet performed by
the Bot.

> Login, the integration catalog and identity-bound OAuth are in the Bot's open stack (PRs #43 and
> #47), not yet on `main`, and smoke testing with a real account and provider depends on the
> operator's accounts.
