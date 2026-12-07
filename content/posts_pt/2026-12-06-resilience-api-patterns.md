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
tags: arquitetura, resiliencia, backend
author: victor
---

Health check, rate limiting, circuit breaker, retry e processamento assíncrono formam uma estratégia para limitar o impacto de falhas e manter o comportamento previsível.

Uma API precisa tornar suas dependências visíveis. Health checks distinguem um processo vivo de um processo pronto para receber tráfego. Rate limiting protege a capacidade antes que as filas se esgotem. Circuit breaker interrompe chamadas para uma dependência que já falha. Retry serve apenas para erros transitórios e precisa de tentativas limitadas, backoff, jitter e uma estratégia de idempotência. O processamento assíncrono ajuda quando a resposta não precisa esperar toda a operação. Cada escolha precisa de timeouts, respostas de erro e telemetria explícitos. Resiliência não esconde a falha; contém seu impacto.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## Leia o caminho da falha antes de escolher o padrão

Comece pelo mapa de dependências: quais chamadas são síncronas, quais operações podem ser repetidas com segurança e quais recursos possuem pool limitado? Um timeout limita o tempo de espera, mas não cancela um trabalho que já chegou à dependência. O serviço downstream ainda pode concluir a operação depois que o cliente parou de esperar.

Por isso, um retry precisa de três condições: a falha provavelmente é transitória, o número de tentativas é limitado e repetir a operação é seguro. Use backoff exponencial com jitter para evitar que muitos clientes repitam ao mesmo tempo. Em comandos que criam dados, envie uma chave de idempotência e persista o resultado associado a essa chave.

O circuit breaker ajuda quando chamadas repetidas aumentam a carga de uma dependência doente. Os estados aberto, meio-aberto e fechado precisam ser observáveis. Um fallback deve preservar o contrato do negócio; devolver uma lista vazia quando o resultado é obrigatório pode ser pior que um erro claro. Rate limiting deve seguir uma política de identidade ou recurso, e não apenas o endereço IP.

## Tabela de verificação

| Decisão | Evidência |
| --- | --- |
| timeout | orçamento de latência e comportamento de cancelamento |
| retry | lista de erros transitórios, tentativas, backoff e idempotência |
| circuit breaker | transições de estado e teste de recuperação |
| rate limit | respostas aceitas, rejeitadas e `retry-after` |
| trabalho assíncrono | fila durável, endpoint de status e redelivery |

**Referências:** [Padrão Circuit Breaker da Microsoft](https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker), [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110).
