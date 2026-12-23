---
title: Vectora Bot
description:
  Agente de IA self-hosted para GitHub, WhatsApp, Slack, Discord e Telegram, com o modelo e as
  credenciais do operador e runtime da Vectora Engine.
images:
  - /vectora-bot/social-preview.png
aliases:
  - /pt/gh-bot/
type: docs
weight: 2
cascade:
  type: docs
---

![Vectora Bot — agente self-hosted nos seus canais](/vectora-bot/banner.svg)

O **Vectora Bot** é um agente de IA self-hosted que roda nos canais onde você já está — GitHub,
WhatsApp, Slack, Discord e Telegram — usando o modelo escolhido pelo operador e o runtime da
[Vectora Engine](../engine/). Review de pull requests é um dos fluxos, não o limite do produto.

A conversa mora nos canais. O painel web é só controle: login, configuração de providers e canais,
filas, uso e saúde da instância. Não há chat nem execução do agente dentro do painel.

- **Self-hosted:** infraestrutura, credenciais e dados sob controle do operador.
- **Seu modelo:** endpoint e modelo escolhidos por você, sem LLM opaco.
- **Canais diretos:** adapters do operador, sem relay hospedado no caminho das mensagens.
- **Aprovações no canal:** efeitos externos mostram a chamada e os argumentos antes de executar.

Código-fonte e contribuições:
[Vectora Bot no GitHub](https://github.com/vectora-company/vectora-bot).

> A logo e o banner desta página são a identidade visual provisória do Vectora Bot.

> **Estado atual:** canais, reviews, aprovações e o painel de controle básico estão na `main`.
> Configuração por repositório, login e integrações OAuth, settings em página, regras de negócio e o
> painel mobile com salvamento concorrente seguro estão implementados numa stack de pull requests
> ainda aberta (Bot #40–#52), aguardando merge e validação manual em aparelho real. As páginas desta
> seção descrevem esse conjunto e marcam o que ainda não está na `main`; veja o
> [Roadmap](./roadmap/).

## Comece aqui

- [Primeiros Passos](./getting-started/)
- [Conceitos](./concepts/)
- [Guias](./guides/)
- [Referência](./reference/)
- [Implantação](./deployment/)
- [Segurança](./security/)
- [FAQ](./faq/)
- [Roadmap](./roadmap/)
