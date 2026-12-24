---
title: Instalação
description: Instalação — Vectora Bot
weight: 2
---

Pré-requisitos: Node.js 24+, Bun 1.4+, Git, Rust/Cargo 1.95+ e `protoc`. A Engine ainda não foi publicada em registry, então o Bot a consome do checkout irmão `../engine`, na revisão fixada pela CI do repositório.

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

Sem o checkout irmão, a instalação falha dizendo onde clonar a Engine, ou aponte `VECTORA_ENGINE_PATH`. Pacotes standalone e Docker embutem o binding compilado.
