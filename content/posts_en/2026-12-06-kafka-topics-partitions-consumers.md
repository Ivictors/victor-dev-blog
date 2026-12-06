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
