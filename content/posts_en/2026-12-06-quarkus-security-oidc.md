---
title: "Quarkus security with OIDC"
description: "Authentication, authorization, and reflection concerns in Quarkus."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: quarkus-security-oidc
link: /en/posts/quarkus-security-oidc/
alternate: /pt/posts/quarkus-security-oidc/
tags: java, quarkus, security
author: victor
---

An identity provider authenticates the user and issues tokens. Quarkus validates the token, extracts claims, and applies authorization at resource or business boundaries. Authentication answers who the caller is; authorization answers what the caller may do. Token validation does not replace ownership or tenant checks. Native compilation also makes reflection relevant for dynamically discovered classes. Keep secrets outside source code and test expired, malformed, and insufficiently privileged tokens.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.
