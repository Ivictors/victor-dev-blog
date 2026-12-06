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
