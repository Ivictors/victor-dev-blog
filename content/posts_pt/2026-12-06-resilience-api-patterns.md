---
title: "Padrões de resiliência para APIs"
description: "Health check, rate limiting, circuit breaker, retry e processamento assíncrono."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: resilience-api-patterns
link: /pt/posts/resilience-api-patterns/
alternate: /en/posts/resilience-api-patterns/
tags: architecture, resilience, backend
author: victor
---

Health check, rate limiting, circuit breaker, retry e processamento assíncrono formam uma estratégia para limitar o impacto de falhas e manter o comportamento previsível.

Uma API precisa tornar suas dependências visíveis. Health checks distinguem um processo vivo de um processo pronto para receber tráfego. Rate limiting protege a capacidade antes que as filas se esgotem. Circuit breaker interrompe chamadas para uma dependência que já falha. Retry serve apenas para erros transitórios e precisa de tentativas limitadas, backoff, jitter e uma estratégia de idempotência. O processamento assíncrono ajuda quando a resposta não precisa esperar toda a operação. Cada escolha precisa de timeouts, respostas de erro e telemetria explícitos. Resiliência não esconde a falha; contém seu impacto.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.
