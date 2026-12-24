---
title: Installation
description: Installation — Vectora Bot
weight: 2
---

Prerequisites: Node.js 24+, Bun 1.4+, Git, Rust/Cargo 1.95+ and `protoc`. Engine is not published to a registry yet, so the Bot consumes it from the sibling checkout `../engine`, at the revision pinned by the repository CI.

```bash
git clone https://github.com/vectora-company/engine.git
git clone https://github.com/vectora-company/vectora-bot.git
npm --prefix engine/bindings/typescript install --ignore-scripts
npm --prefix engine/bindings/typescript run build
cd vectora-bot
python -m pip install scons
scons install
scons build
node dist/cli.js engine
```

Without the sibling checkout, installation fails saying where to clone Engine, or point `VECTORA_ENGINE_PATH` at one. Standalone packages and Docker embed the compiled binding.
