---
title: Operação
description: Operação — Vectora Bot
weight: 3
---

Monitore pelo painel: sessões, reviews na fila, entregas pendentes, tokens nas últimas 24 horas,
atividade por canal e turnos. A varredura temporal expira aprovações e entrega a outbox pendente sem
depender de mensagem nova.

## Saúde com fonte e validade

Cada indicador de saúde declara de onde veio, quando foi medido, por quanto tempo vale e o estado da
coleta (`fresh`, `stale` ou `missing`). Dado vencido ou ausente aparece como desconhecido, nunca
como saudável. A fila declara tamanho, idade do item mais antigo e quando algum timestamp é
desconhecido; fila vazia não tem idade. Credencial presente é exibida como não verificada — presença
não prova validade no provedor — e a sondagem do binding da Engine comprova a resposta do contrato
nativo, não a disponibilidade do provedor de modelo.

> Os indicadores com fonte, instante e validade estão na stack aberta do Bot (PR #47, apresentação
> em linhas no #50), ainda fora da `main`.
