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
