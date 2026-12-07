---
title: "OpenTelemetry and service templates"
description: "How shared defaults for logs and traces reduce operational differences."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: opentelemetry-service-template
link: /en/posts/opentelemetry-service-template/
alternate: /pt/posts/opentelemetry-service-template/
tags: observability, opentelemetry, microservices
author: victor
---

A service template can provide defaults for health endpoints, structured logs, correlation identifiers, metrics, and trace propagation. OpenTelemetry instruments and exports telemetry; it does not decide which business events matter. Propagate context through HTTP and messaging, include trace IDs in logs, and avoid secrets and high-cardinality values. Teams can extend the template when a domain needs more detail.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## Standardize evidence, not business meaning

OpenTelemetry separates instrumentation from the backend that stores and queries telemetry. A trace represents the path of an operation; a span represents a unit of work inside that path. Metrics aggregate measurements over time, while logs record events. Context propagation connects these signals across HTTP, messaging, and asynchronous boundaries.

A service template should establish resource attributes such as service name and deployment environment, configure exporters, and define a safe logging shape. Semantic conventions make names comparable across services. Do not put user tokens, passwords, or uncontrolled high-cardinality values in attributes. Sampling is an operational trade-off: head sampling is cheap and simple, while tail sampling can keep traces that show errors or high latency.

The first useful dashboard follows a business operation: request rate, error rate, latency, dependency duration, queue lag, and a link from a log to its trace. Validate the setup by forcing a controlled failure and following the same trace ID through the gateway, service, message consumer, and database call.

**References:** [OpenTelemetry concepts](https://opentelemetry.io/docs/concepts/), [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/), [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/).
