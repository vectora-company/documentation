---
title: Credentials and Privacy
description: Credentials and Privacy — Vectora Bot
weight: 1
---

Secrets never enter versioned configuration, logs or screens. The panel listens on loopback by
default and creates the local session automatically when you open the URL printed in the terminal,
with no token to type; outside loopback, a panel token is required, the automatic session is
disabled and access should go through HTTPS with operator authentication. The session uses an
HttpOnly cookie and CSRF protection.

Account and integration credentials stay in the instance local vault, in a `0600` file outside
versioned configuration. The panel API returns status only, never values, and status is always read
from the backend. The local operator has a stable identity persisted under the same regime; the
shared administrative token represents a single principal and does not distinguish people sharing
the same access.

OAuth flows are bound to the identity that started them, with persisted expiry, single use and
cancellation: a pending flow resumes after a panel restart within its validity, an expired one
becomes `expired`, and another identity cannot inspect, cancel or complete someone else's flow.
Switching or disconnecting the account discards the tab's drafts and passwords.

> Persisted operator identity and identity-bound OAuth with resume are in the Bot's open stack (PR
> #47), not yet on `main`.
