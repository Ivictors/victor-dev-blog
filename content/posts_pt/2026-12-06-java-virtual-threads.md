---
title: "Virtual Threads no Java: concorrência sem fingir que trabalho é gratuito"
description: "Onde virtual threads ajudam e o que elas não resolvem."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: java-virtual-threads
link: /pt/posts/java-virtual-threads/
alternate: /en/posts/java-virtual-threads/
tags: java, concorrencia, desempenho
author: victor
---

Virtual threads tornam barata a criação de muitas tarefas bloqueantes, mas não eliminam limites de CPU, banco ou APIs externas.

Uma virtual thread pode ser suspensa enquanto espera I/O, permitindo muitas tarefas concorrentes com menos carrier threads. Isso ajuda código request-per-task que bloqueia em rede ou banco. Trabalho limitado por CPU continua disputando processador, e o pool do banco continua sendo um limite. Pinning, sincronização, chamadas nativas e tarefas ilimitadas reduzem o benefício. Use recursos limitados, timeouts, escopos estruturados e medições.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## Modele a fronteira de bloqueio

Virtual threads são baratas de criar, mas os recursos que elas chamam não são ilimitados. Uma requisição pode rodar em uma virtual thread e ainda esperar conexão de banco, conexão HTTP, descritor de arquivo ou rate limit. Dimensione esses pools conforme a dependência, não conforme a quantidade de virtual threads.

O modelo útil é uma tarefa por virtual thread, usando APIs bloqueantes que liberam a carrier durante a espera. Isso pode simplificar o código de servidor em comparação com cadeias de callbacks. Não torna trabalho limitado por CPU mais paralelo que os processadores disponíveis. Use executor ou escopo estruturado com duração limitada, propague cancelamento e configure timeouts.

Meça antes e depois da migração. Compare throughput, latência de cauda, alocações, memória, utilização das carriers e saturação das dependências. Observe pinning causado por blocos `synchronized` longos ou chamadas nativas. A migração é bem-sucedida quando suporta mais espera concorrente sem esgotar outro recurso.

**Referências:** [JEP 444: Virtual Threads](https://openjdk.org/jeps/444), [Guia de virtual threads do Java 21](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html).
