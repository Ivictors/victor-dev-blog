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
