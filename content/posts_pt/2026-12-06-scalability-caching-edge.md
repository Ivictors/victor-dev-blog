---
title: "Escalabilidade: escala vertical, horizontal, cache e edge"
description: "Como escolhas de infraestrutura alteram capacidade, latência e complexidade."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: scalability-caching-edge
link: /pt/posts/scalability-caching-edge/
alternate: /en/posts/scalability-caching-edge/
tags: arquitetura, escalabilidade, desempenho
author: victor
---

Escalar não significa apenas adicionar máquinas. É preciso entender o gargalo, o padrão de carga e o custo operacional de cada estratégia.

Escala vertical aumenta uma instância até que a máquina ou o orçamento virem limite. Escala horizontal adiciona instâncias e exige processamento stateless, estado compartilhado, balanceamento e implantação segura. Réplicas, particionamento e separação de cargas alteram consistência e operação. Cache reduz trabalho repetido, mas introduz expiração e dados obsoletos. Edge reduz latência quando o workload se adapta ao local do usuário. Meça CPU, espera no banco, cache hit rate, filas e latência antes de escolher.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.
