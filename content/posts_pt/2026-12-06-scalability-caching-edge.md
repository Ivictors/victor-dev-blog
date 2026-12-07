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

<!-- deepened-2026 -->

## Escale o gargalo, não o diagrama

Meça o caminho antes de mudar a topologia. Um endpoint lento pode estar limitado por locks no banco, pools de conexão, serialização, rede ou CPU. Adicionar instâncias não resolve um lock compartilhado no banco. Cache não corrige uma consulta inadequada quando a invalidação vira a nova fonte de dados obsoletos.

Escala vertical costuma ser um primeiro passo útil porque muda menos variáveis. Escala horizontal passa a ser importante quando carga ou disponibilidade excedem uma instância. Ela exige requests stateless, estado de sessão externo, operações idempotentes, balanceamento e coordenação de deploy.

Cache precisa de política de propriedade e frescor. Defina chave, TTL, evento de invalidação, tamanho máximo e comportamento quando o cache estiver indisponível. Edge aproxima o processamento da fonte, mas distribui dados e código para mais locais. Meça latência ponta a ponta e consistência, não apenas CPU.

**Referências:** [AWS Well-Architected: confiabilidade](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html), [Caching HTTP](https://developer.mozilla.org/docs/Web/HTTP/Caching).
