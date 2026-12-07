---
title: "API Gateway and Kong: centralize policies without hiding ownership"
description: "What belongs at a gateway and what should remain in the domain service."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: api-gateway-kong
link: /en/posts/api-gateway-kong/
alternate: /pt/posts/api-gateway-kong/
tags: architecture, api, kong
author: victor
---

An API Gateway routes external traffic to internal services. TLS termination, authentication checks, rate limits, correlation identifiers, and traffic shaping are common edge policies. Business decisions should remain in the service that owns the domain, otherwise the gateway becomes a second monolith. Kong makes routes, services, consumers, and plugins explicit. It also adds a dependency, so it needs health checks, metrics, logs, and a failure policy.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## Separate edge policy from domain behavior

The gateway is a useful policy enforcement point because every external request crosses it. Authentication at the edge can reject an invalid token early, but authorization that depends on ownership, tenant, or order state belongs to the domain service. The gateway should pass the identity context in a verifiable form; it should not invent business permissions.

Kong models a route as the matching rule and a service as the upstream destination. Plugins can apply authentication, rate limits, transformations, and observability. Keep configuration declarative and review it like code. A route that silently forwards to the wrong upstream is a production incident, so test matching precedence, methods, headers, and failure responses.

The gateway also changes the failure topology. If it is unavailable, many services become unreachable. Run more than one instance, expose health and readiness endpoints, set upstream timeouts, and avoid making the gateway call every service to construct a response. For distributed reads, use a dedicated composition service or an explicit API composition pattern.

## Questions before adding a plugin

1. Is this policy identical for many routes?
2. Does it require domain data?
3. What happens when the plugin or upstream is unavailable?
4. How will a request be traced across the gateway and service?

**References:** [Kong Gateway concepts](https://docs.konghq.com/gateway/latest/), [Kong Gateway plugins](https://docs.konghq.com/gateway/latest/plugins/).
