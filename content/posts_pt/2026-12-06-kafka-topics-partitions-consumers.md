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
tags: kafka, architecture, messaging
author: victor
---

O Kafka organiza eventos em tópicos, divide cada tópico em partições e distribui as partições entre consumidores de um mesmo grupo.

Um tópico é um fluxo lógico e uma partição é um log ordenado. Offsets identificam registros dentro da partição; não existe uma ordem global entre partições. Um consumer group divide o trabalho, com no máximo um consumidor ativo por partição. Adicionar consumidores só ajuda enquanto houver partições disponíveis. Outro grupo lê os mesmos registros de forma independente. A chave da partição influencia ordem e distribuição de carga. O Kafka fornece transporte e retenção; a aplicação ainda define retries, processamento e efeitos externos.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.
