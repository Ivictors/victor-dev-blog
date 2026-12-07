---
title: "Architectural requirements as explicit decisions"
description: "How quality attributes become measurable constraints."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: architectural-requirements
link: /en/posts/architectural-requirements/
alternate: /pt/posts/architectural-requirements/
tags: architecture, software-engineering
author: victor
---

“The system must be fast” is not testable. A target such as “95% of reads under 200 ms at 500 requests per second” gives the team a condition and evidence. Operational characteristics include availability, performance, scalability, and deployability. Structural concerns include modularity, maintainability, and testability. Security, logging, and error handling cross many components and need consistent rules. Record context, alternatives, trade-offs, consequences, and validation evidence.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## Turn quality attributes into tests

A quality attribute is useful only when the team can observe it. Availability needs a service-level target and a definition of what counts as available. Performance needs a percentile, workload, and measurement boundary. Scalability needs a growth assumption and a cost or capacity limit. Security needs assets, actors, trust boundaries, and failure responses.

Write the requirement before choosing the component. For example, “the checkout must remain usable when the payment provider is slow” may lead to a timeout, asynchronous status, and reconciliation process. It does not automatically justify a message broker or a microservice. Record the rejected alternatives and the reason they were rejected.

Architecture decisions should be revisited when evidence changes. A decision record can include context, decision, consequences, and validation. This makes the architecture teachable: a new developer can understand not only what exists, but which assumption justified it.

**References:** [ISO/IEC 25010 quality model overview](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010), [Architecture Decision Records](https://adr.github.io/).
