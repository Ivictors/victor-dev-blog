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
