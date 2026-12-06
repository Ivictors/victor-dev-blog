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
