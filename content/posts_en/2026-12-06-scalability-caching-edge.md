---
title: "Scaling software: vertical, horizontal, caching, and edge"
description: "How infrastructure choices change capacity, latency, and complexity."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: scalability-caching-edge
link: /en/posts/scalability-caching-edge/
alternate: /pt/posts/scalability-caching-edge/
tags: architecture, scalability, performance
author: victor
---

Vertical scaling increases one instance until the machine or budget becomes a limit. Horizontal scaling adds instances and requires stateless processing, shared state, load balancing, and safe deployment. Database replicas, partitioning, and workload separation change consistency and operations. Caching reduces repeated work but introduces expiration and stale data. Edge computing reduces latency when the workload fits near the user. Measure CPU, database waits, cache hit rate, queue length, and end-to-end latency before choosing.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## Scale the bottleneck, not the diagram

Measure the path before changing the topology. A slow endpoint may be limited by database locks, connection pools, serialization, network latency, or CPU. Horizontal instances do not fix a shared database lock. A cache does not fix an incorrect query if invalidation becomes the new source of stale data.

Vertical scaling is often a useful first step because it changes fewer variables. Horizontal scaling becomes valuable when the workload or availability requirement exceeds one instance. It requires stateless request handling, externalized session state, idempotent operations, load balancing, and deployment coordination.

Caching needs an ownership and freshness policy. Define the key, time-to-live, invalidation event, maximum size, and behavior when the cache is unavailable. Edge computing moves computation closer to the source, but it also distributes data and code to more locations. Measure end-to-end latency and consistency, not only server CPU.

**References:** [AWS Well-Architected reliability](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html), [HTTP caching](https://developer.mozilla.org/docs/Web/HTTP/Caching).
