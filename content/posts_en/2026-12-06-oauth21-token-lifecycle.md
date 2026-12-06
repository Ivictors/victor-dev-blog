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
