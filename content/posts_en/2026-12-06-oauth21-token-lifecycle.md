---
title: "OAuth 2.1 and the lifecycle of access tokens"
description: "How authorization code, access tokens, refresh tokens, and clients fit together."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: oauth21-token-lifecycle
link: /en/posts/oauth21-token-lifecycle/
alternate: /pt/posts/oauth21-token-lifecycle/
tags: security, oauth, spring
author: victor
---

In authorization code flow, the client redirects the user to the authorization server and receives a short-lived code. It exchanges the code for an access token using PKCE. The resource server validates the token and claims. A refresh token can obtain another access token, but needs rotation, protection, and revocation. Scopes express delegated permissions and do not replace business rules. Register exact redirect URIs, keep client secrets on the server, and never log tokens.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## OAuth delegates authorization; OIDC adds identity

OAuth defines a way for a client to obtain limited access to a protected resource. It does not by itself tell the application who the human user is. OIDC adds an identity layer and an ID token. Keep the access token for the resource server and the ID token for client authentication context; do not use an ID token as an API access token unless the provider explicitly defines that contract.

The authorization code is short-lived and bound to the client and redirect URI. PKCE adds a verifier and challenge so an intercepted code cannot be exchanged without the verifier. Use the S256 challenge method, validate the `state` parameter, and register exact redirect URIs. Access tokens should have the smallest practical scope and lifetime. Refresh tokens require secure storage, rotation or reuse detection, and revocation behavior.

The current OAuth security guidance deprecates the resource-owner-password grant and the implicit grant for new systems. Choose the flow based on client type and threat model, then test token replay, redirect mismatch, code reuse, and insufficient scope.

**References:** [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749), [RFC 7636 PKCE](https://www.rfc-editor.org/rfc/rfc7636), [RFC 9700 OAuth Security BCP](https://www.rfc-editor.org/rfc/rfc9700).
