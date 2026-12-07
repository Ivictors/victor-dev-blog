---
title: "OAuth 2.1 e o ciclo de vida dos tokens"
description: "Como authorization code, access tokens, refresh tokens e clientes se relacionam."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: oauth21-token-lifecycle
link: /pt/posts/oauth21-token-lifecycle/
alternate: /en/posts/oauth21-token-lifecycle/
tags: seguranca, oauth, spring
author: victor
---

OAuth define como um cliente obtém autorização para acessar recursos. O fluxo precisa ser entendido antes da configuração de bibliotecas.

No authorization code flow, o cliente redireciona o usuário ao servidor de autorização e recebe um código de curta duração. Troca o código por um access token usando PKCE. O resource server valida token e claims. Um refresh token pode obter outro access token, mas precisa de rotação, proteção e revogação. Scopes representam permissões delegadas e não substituem regras de negócio. Registre URIs exatas, mantenha segredos no servidor e nunca registre tokens.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## OAuth delega autorização; OIDC adiciona identidade

OAuth define como um cliente obtém acesso limitado a um recurso protegido. Ele não informa sozinho quem é o usuário humano. OIDC adiciona uma camada de identidade e um ID token. Use o access token no resource server e o ID token como contexto de identidade do cliente; não use ID token como token de API sem contrato explícito do provedor.

O authorization code tem curta duração e é vinculado ao cliente e à URI de redirecionamento. PKCE adiciona verifier e challenge para que um código interceptado não possa ser trocado sem o verifier. Use o método S256, valide `state` e registre URIs exatas. Access tokens devem ter menor escopo e duração prática. Refresh tokens exigem armazenamento seguro, rotação ou detecção de reutilização e revogação.

As recomendações atuais de segurança do OAuth desaconselham resource-owner-password e implicit grant em sistemas novos. Escolha o fluxo conforme tipo de cliente e ameaça, e teste replay de token, redirect divergente, reutilização de código e escopo insuficiente.

**Referências:** [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749), [RFC 7636 PKCE](https://www.rfc-editor.org/rfc/rfc7636), [RFC 9700 OAuth Security BCP](https://www.rfc-editor.org/rfc/rfc9700).
