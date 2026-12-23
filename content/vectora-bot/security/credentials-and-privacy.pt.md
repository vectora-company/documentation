---
title: Credenciais e Privacidade
description: Credenciais e Privacidade — Vectora Bot
weight: 1
---

Segredo nunca entra em configuração versionada, log ou tela. O painel escuta em loopback por padrão
e cria a sessão local automaticamente ao abrir a URL exibida no terminal, sem digitar token; fora de
loopback, token do painel é obrigatório, a sessão automática é desligada e o acesso deve ir por
HTTPS com autenticação do operador. A sessão usa cookie HttpOnly e proteção CSRF.

Conta e credenciais de integração ficam no cofre local da instância, em arquivo com permissão
`0600`, fora da configuração versionada. A API do painel devolve só status, nunca valores, e o
status é sempre lido do backend. O operador local tem identidade estável persistida nesse mesmo
regime; o token administrativo compartilhado representa um único principal e não distingue pessoas
que compartilham o mesmo acesso.

Fluxos OAuth ficam vinculados à identidade que os iniciou, com expiração, consumo único e
cancelamento persistidos: um fluxo pendente retoma após reinício do painel dentro da validade,
expirado vira `expired`, e outra identidade não consulta, não cancela e não conclui o fluxo alheio.
Trocar ou desconectar a conta descarta rascunhos e senhas da aba.

> Identidade persistida do operador e OAuth vinculado à identidade com retomada estão na stack
> aberta do Bot (PR #47), ainda fora da `main`.
