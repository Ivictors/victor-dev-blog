---
title: "Kafka topics, partitions, and consumer groups"
description: "A practical model of Kafka storage and parallel consumption."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: kafka-topics-partitions-consumers
link: /en/posts/kafka-topics-partitions-consumers/
alternate: /pt/posts/kafka-topics-partitions-consumers/
tags: kafka, architecture, messaging
author: victor
---

A topic is a logical stream and a partition is an ordered append-only log. Offsets identify records inside a partition; there is no global order across partitions. A consumer group shares the work, with at most one active consumer per partition. Adding consumers helps only while partitions are available. A second group reads the same records independently. The partition key therefore affects ordering and load distribution. Kafka provides transport and retention; the application still defines retries, processing, and external side effects.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## The partition is the unit of order and parallelism

Kafka stores records in partitions, not in one global queue. The producer chooses a partition directly or through a key. Records with the same key are normally routed to the same partition, which preserves their order relative to one another. A larger partition count increases possible parallelism but also increases file handles, replication work, rebalancing cost, and operational overhead.

A consumer group receives assignments from the group coordinator. When a member joins or leaves, a rebalance can pause or move work. A consumer must process records and commit offsets within a strategy that matches the business. Committing before the side effect risks data loss; committing after the side effect can cause a redelivery. The application therefore needs idempotent handlers or an atomic boundary at the destination.

Retention is independent of consumption. Kafka does not delete a record merely because one group read it. The topic retention policy decides how long records remain, while the group offset records where a consumer intends to continue. Monitor consumer lag, rebalance frequency, under-replicated partitions, and error rates.

**References:** [Apache Kafka documentation](https://kafka.apache.org/documentation/), [Kafka consumer design](https://kafka.apache.org/documentation/#intro_consumers).
