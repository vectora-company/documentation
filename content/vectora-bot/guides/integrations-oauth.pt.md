---
title: Integrações e OAuth
description: Integrações e OAuth — Vectora Bot
weight: 3
---

O painel reúne o catálogo de integrações da Vectora: conectar via OAuth pelo broker do Services ou
salvar chave manual, com status sempre lido do backend e desconexão confirmada, removendo a
credencial local. Credenciais ficam no cofre local da instância, fora da configuração versionada, e
a API do painel devolve só status, nunca valores. Login na conta Vectora é opcional: o modo
self-hosted continua sem conta.

Cada fluxo OAuth pertence à identidade que o iniciou e tem expiração e consumo único. Cancelar é
persistido, fluxo pendente retoma após reinício do painel dentro da validade e fluxo expirado é
marcado como expirado, sem concluir conexão pela metade.

Lacunas conhecidas: ainda não há cofre de conexões da conta no Services, então integração conectada
numa instância não aparece automaticamente em outra; e a renovação (refresh) de tokens OAuth ainda
não é feita pelo Bot.

> Login, catálogo de integrações e OAuth vinculado à identidade estão na stack aberta do Bot (PRs
> #43 e #47), ainda fora da `main`, e o smoke com conta e provedor reais depende das contas do
> operador.
