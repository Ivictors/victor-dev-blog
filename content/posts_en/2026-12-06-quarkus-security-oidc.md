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

<!-- deepened-2026 -->

## Authentication is only the first boundary

OIDC connects an application to an identity provider. The provider authenticates the user; Quarkus validates the token and builds a `SecurityIdentity`. The application still decides whether that identity may access a resource. A valid token can belong to the wrong audience, tenant, or resource owner.

For bearer-token services, validate issuer, audience, signature, expiry, and required scopes or roles. For browser applications, Authorization Code Flow keeps the user interaction at the provider and returns tokens through the application flow. Do not place a client secret in browser code. Use exact redirect URIs and protect state and nonce values according to the provider guidance.

Authorization should be tested at the endpoint and business layers. Include cases for no token, malformed token, expired token, wrong audience, missing role, and a valid role attempting to access another user’s resource. Quarkus supports annotations such as `@RolesAllowed`, but annotations do not replace domain ownership checks.

**References:** [Quarkus Security](https://quarkus.io/guides/security/), [Quarkus OIDC authorization code flow](https://quarkus.io/guides/security-oidc-code-flow-authentication).
