---
title: "Tópicos, partições e grupos de consumidores no Kafka"
description: "Um modelo prático do armazenamento e do consumo paralelo no Kafka."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: kafka-topics-partitions-consumers
link: /pt/posts/kafka-topics-partitions-consumers/
alternate: /en/posts/kafka-topics-partitions-consumers/
tags: kafka, arquitetura, mensageria
author: victor
---

O Kafka organiza eventos em tópicos, divide cada tópico em partições e distribui as partições entre consumidores de um mesmo grupo.

Um tópico é um fluxo lógico e uma partição é um log ordenado. Offsets identificam registros dentro da partição; não existe uma ordem global entre partições. Um consumer group divide o trabalho, com no máximo um consumidor ativo por partição. Adicionar consumidores só ajuda enquanto houver partições disponíveis. Outro grupo lê os mesmos registros de forma independente. A chave da partição influencia ordem e distribuição de carga. O Kafka fornece transporte e retenção; a aplicação ainda define retries, processamento e efeitos externos.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## A partição é a unidade de ordem e paralelismo

O Kafka armazena registros em partições, e não em uma fila global. O produtor escolhe a partição diretamente ou por uma chave. Registros com a mesma chave normalmente vão para a mesma partição, preservando a ordem relativa entre eles. Aumentar o número de partições amplia o paralelismo possível, mas também aumenta arquivos, replicação, custo de rebalanceamento e operação.

Um consumer group recebe atribuições do coordenador do grupo. Quando um membro entra ou sai, um rebalanceamento pode pausar ou mover o trabalho. O consumidor precisa processar registros e confirmar offsets de acordo com o negócio. Confirmar antes do efeito externo pode perder dados; confirmar depois pode causar redelivery. Por isso, o handler precisa ser idempotente ou existir uma fronteira atômica no destino.

Retenção é independente do consumo. O Kafka não remove um registro apenas porque um grupo o leu. A política do tópico define quanto tempo o registro permanece, enquanto o offset do grupo indica de onde o consumidor pretende continuar. Monitore lag, frequência de rebalances, partições sub-replicadas e erros.

**Referências:** [Documentação do Apache Kafka](https://kafka.apache.org/documentation/), [Consumidores no Kafka](https://kafka.apache.org/documentation/#intro_consumers).
