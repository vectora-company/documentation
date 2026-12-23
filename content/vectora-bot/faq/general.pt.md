---
title: Perguntas Frequentes
description: Perguntas Frequentes — Vectora Bot
weight: 1
---

**O painel tem chat?** Não. A conversa mora nos canais; o painel é só controle.

**Preciso de conta Vectora?** Não para o modo self-hosted. A conta libera o que depende do Services.

**Posso usar modelo local?** Sim, qualquer endpoint OpenAI-compatível, local ou hospedado.

**O painel mobile já está disponível?** Está implementado na stack aberta do Bot (issue #46, PR
#47), ainda fora da `main`, aguardando merge e validação manual em aparelho físico.

**Duas pessoas editando ao mesmo tempo perdem alterações?** Na stack aberta, não em silêncio:
salvamento concorrente sobre o mesmo campo é recusado por inteiro e exige escolha explícita. O token
administrativo compartilhado, porém, representa um único principal — ele não distingue pessoas.
