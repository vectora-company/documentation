---
title: Frequently Asked Questions
description: Frequently Asked Questions — Vectora Bot
weight: 1
---

**Does the panel have chat?** No. Conversation lives in the channels; the panel is control only.

**Do I need a Vectora account?** Not for self-hosted mode. The account unlocks what depends on
Services.

**Can I use a local model?** Yes, any OpenAI-compatible endpoint, local or hosted.

**Is the mobile panel available yet?** It is implemented in the Bot's open stack (issue #46, PR
#47), not yet on `main`, awaiting merge and manual validation on a physical device.

**Can two people editing at once lose changes?** In the open stack, not silently: a concurrent save
over the same field is refused as a whole and requires an explicit choice. The shared administrative
token, however, represents a single principal — it does not distinguish people.
