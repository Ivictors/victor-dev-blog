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
