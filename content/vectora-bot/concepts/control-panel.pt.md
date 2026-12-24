---
title: Painel de Controle
description: Painel de Controle — Vectora Bot
weight: 4
---

O painel é página de controle, sem chat: a conversa e as aprovações moram nos canais, e nenhuma
ferramenta do agente executa a partir dele. Ele reúne visão geral, canais, integrações, modelos,
provedores, repositórios, memórias, storage, regras e limites, com tema claro/escuro e interface em
português, inglês e espanhol. Configuração por repositório pode sobrescrever idioma e regras
globais; campo vazio herda o global.

## Navegação por largura

- **Até 768px:** navegação inferior (Visão geral, Canais, Integrações e Mais), pensada para uso com
  uma mão; toda seção fica a no máximo dois toques.
- **769–1023px:** trilho de ícones com nomes acessíveis.
- **A partir de 1024px:** barra lateral completa, com rolagem independente da navegação e do
  conteúdo.

Idioma e tema são preferências por navegador e por origem: `localhost` e o endereço Tailscale têm
preferências independentes, sincronizadas entre abas da mesma origem. O idioma da interface é
independente do idioma do agente, que continua sendo configuração global com override por
repositório.

## Edição segura

Rascunhos vivem só na memória da aba, por unidade de configuração, e sobrevivem à navegação entre
seções. Salvar compara o valor original, o proposto e o atual: se outra sessão ou processo alterou o
mesmo campo, o salvamento é recusado por inteiro (conflito) e nada é aplicado pela metade; a escolha
de como resolver é sempre explícita. Descartar rascunho pede confirmação, e falha de rede preserva a
edição. Trocar ou desconectar a conta descarta rascunhos e campos de senha da aba.

> A navegação mobile, os rascunhos e o salvamento concorrente estão implementados na stack aberta do
> Bot (issue #46, PR #47 e ajustes visuais #48–#52), ainda fora da `main`. Teclado virtual, leitor
> de tela e acesso Tailscale em aparelho físico aguardam validação manual.
