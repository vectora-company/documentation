---
title: Configuração
description: Configuração — Vectora Bot
weight: 4
---

Persona, provider/modelo, perfis com fallback ordenado, embeddings, transcrição, orçamento, canais,
repositórios, preferências, operador e aprovadores, memória e retenção de storage vivem na
configuração versionada (schema v4, com migração) e recarregam sem reiniciar, exceto habilitar ou
desabilitar canal. A mesma configuração é lida pela CLI, pelo servidor de reviews, pelos canais e
pelo painel.

Segredos ficam fora da configuração versionada, em variáveis de ambiente ou no cofre local da
instância; a configuração guarda apenas referências e preferências, nunca valores de credencial.

## Salvamento concorrente

Cada unidade lógica de configuração tem uma revisão de conteúdo própria, independente da versão do
schema. Quem salva — painel ou CLI — envia a revisão que leu e os campos alterados com valor
original e proposto. O servidor compara campo a campo sob bloqueio entre processos, valida o
documento completo e grava atomicamente. Conflito em qualquer campo recusa a transação inteira:
nenhuma alteração parcial é aplicada, e a resolução exige escolha explícita de quem está editando.

> O salvamento concorrente com revisão por unidade está na stack aberta do Bot (PR #47), ainda fora
> da `main`. Na `main`, vale a configuração versionada com recarga sem reiniciar.
