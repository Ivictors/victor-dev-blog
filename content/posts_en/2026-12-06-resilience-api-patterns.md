---
title: "Resilience patterns for APIs"
description: "Health checks, rate limits, circuit breakers, retries, and asynchronous work."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: resilience-api-patterns
link: /en/posts/resilience-api-patterns/
alternate: /pt/posts/resilience-api-patterns/
tags: architecture, resilience, backend
author: victor
---

An API should make its dependencies visible. Health checks distinguish a live process from one ready for traffic. Rate limiting protects capacity before queues are exhausted. A circuit breaker stops calls to a dependency that is already failing. Retries are useful only for transient errors and need bounded attempts, backoff, jitter, and an idempotency strategy. Asynchronous processing is useful when a response does not need to wait for the whole operation. Each choice needs explicit timeouts, failure responses, and telemetry. Resilience does not hide failure; it contains its impact.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## Read the failure path before choosing a pattern

Start with a dependency map: which calls are synchronous, which operations are safe to repeat, and which resources have a finite pool? A timeout bounds how long a request can wait, but it does not cancel work that already reached the dependency. The downstream service may still complete the operation after the client has stopped waiting.

A retry therefore needs three conditions: the failure is likely transient, the operation has a bounded attempt count, and repeating it is safe. Use exponential backoff with jitter so many clients do not retry at the same instant. For commands that create data, send an idempotency key and make the server persist the result associated with that key.

A circuit breaker is useful when repeated calls are adding load to an unhealthy dependency. Its open, half-open, and closed states should be observable. A fallback must preserve the business contract; returning an empty list when the result is required can be worse than a clear error. Rate limiting should be applied according to an identity or resource policy, not only by IP address.

## A small verification table

| Decision | Evidence |
| --- | --- |
| timeout | latency budget and cancellation behavior |
| retry | transient error list, attempts, backoff, idempotency |
| circuit breaker | state transitions and recovery test |
| rate limit | accepted, rejected, and retry-after responses |
| async work | durable queue, status endpoint, and redelivery policy |

**References:** [Microsoft Azure architecture patterns](https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker), [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110).
