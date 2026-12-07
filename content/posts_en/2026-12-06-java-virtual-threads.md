---
title: "Java Virtual Threads: concurrency without pretending work is free"
description: "Where virtual threads help and what they do not solve."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: java-virtual-threads
link: /en/posts/java-virtual-threads/
alternate: /pt/posts/java-virtual-threads/
tags: java, concurrency, performance
author: victor
---

A virtual thread can be suspended while waiting for I/O, allowing many concurrent tasks with fewer carrier threads. This helps request-per-task code that blocks on network or database operations. CPU-bound work still competes for processors, and a database pool remains a limit. Pinning, synchronization, native calls, and unbounded task creation can reduce the benefit. Use bounded resources, timeouts, structured task lifetimes, and measurements for latency, throughput, memory, and downstream saturation.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## Model the blocking boundary

Virtual threads are cheap to create, but the resources they call are not unlimited. A request can run on a virtual thread and still wait for a database connection, an HTTP connection, a file descriptor, or a rate limit. Size those pools according to the dependency, not according to the number of virtual threads.

The useful mental model is one task per virtual thread, with blocking APIs that release the carrier while waiting. This can simplify server code compared with manually managing callback chains. It does not make CPU-bound work parallel beyond available processors. Use an executor or structured task scope with a bounded lifetime, propagate cancellation, and set timeouts for external calls.

Measure before and after migration. Compare throughput, tail latency, allocation rate, memory, carrier utilization, and downstream saturation. Watch for pinning caused by long synchronized sections or native calls. A virtual-thread migration is successful when the workload handles more concurrent waiting without exhausting another resource.

**References:** [JEP 444: Virtual Threads](https://openjdk.org/jeps/444), [Java Platform virtual threads guide](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html).
