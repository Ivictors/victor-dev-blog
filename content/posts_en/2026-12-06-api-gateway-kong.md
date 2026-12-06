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
