---
title: Roadmap
description: Roadmap — Vectora Bot
weight: 8
---

## Na `main`

Origem como GH Bot, skills e bootstrap, remoção da base de aplicativo do OpenBot mantendo a parte de
bot, runtime de canais, GitHub/WhatsApp/Slack/Discord/Telegram com allowlist e aprovações, painel de
controle sem chat, auditoria de segurança e durabilidade, configuração versionada ligada aos
consumidores e distribuição standalone/Docker.

## Implementado, aguardando merge

Stack aberta de pull requests do Bot (#40–#52), nesta ordem: comandos de desenvolvimento do SCons e
painel local sem digitar tokens (#40), configuração por repositório estilo CodeRabbit (#41), login
na conta Vectora e integrações com OAuth (#43), settings completo em página (#44), regras de negócio
testáveis em `docs/business-rules/` (#45), painel mobile com salvamento concorrente seguro,
identidade persistida, OAuth vinculado à identidade e saúde com fonte e validade (#47, fecha o
escopo da issue #46) e o acabamento visual do painel com tokens da Vectora (#48–#52). Nada disso
deve ser lido como disponível na `main` antes do merge.

## Próximas etapas e lacunas

- Validação manual em aparelho físico: teclado virtual, leitor de tela e acesso Tailscale real.
- Smoke real com contas e tokens do operador (GitHub App, Telegram, WhatsApp, Slack, Discord), login
  na conta Vectora, OAuth de provedor configurado e Engine irmã compilada.
- Validação e fechamento formal das fases #16–#21, distribuição e operação hosted/self-hosted (#21)
  e critérios da épica #2.
- Cofre de conexões da conta no Services: hoje integração conectada numa instância não aparece em
  outra. A épica de contratos hospedados do Services (#48) concentra esse e outros contratos ainda
  abertos; o Bot não promete o que o Services ainda não entrega.
- Renovação (refresh) de tokens OAuth e capacidades do settings sem backend correspondente (runtime
  local de modelos, decision models, MCP/skills, sandbox, multiusuário) seguem declaradas como
  lacuna, sem controle fictício no painel.
