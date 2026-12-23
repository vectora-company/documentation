---
title: Configuration
description: Configuration — Vectora Bot
weight: 4
---

Persona, provider/model, ordered fallback profiles, embeddings, transcription, budget, channels,
repositories, preferences, operator and approvers, memory and storage retention live in versioned
configuration (schema v4, with migration) and reload without restart, except enabling or disabling a
channel. The same configuration is read by the CLI, the review server, the channels and the panel.

Secrets stay out of versioned configuration, in environment variables or the instance local vault;
configuration holds only references and preferences, never credential values.

## Concurrent saving

Each logical configuration unit has its own content revision, independent from the schema version.
Whoever saves — panel or CLI — sends the revision they read and the changed fields with original and
proposed values. The server compares field by field under a cross-process lock, validates the whole
document and writes atomically. A conflict in any field refuses the entire transaction: no partial
change is applied, and resolving it requires an explicit choice from the person editing.

> Concurrent saving with per-unit revisions is in the Bot's open stack (PR #47), not yet on `main`.
> On `main`, versioned configuration with reload without restart is what applies.
