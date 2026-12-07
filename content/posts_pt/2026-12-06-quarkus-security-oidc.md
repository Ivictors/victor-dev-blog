---
title: "Segurança no Quarkus com OIDC"
description: "Autenticação, autorização e reflexão no Quarkus."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: quarkus-security-oidc
link: /pt/posts/quarkus-security-oidc/
alternate: /en/posts/quarkus-security-oidc/
tags: java, quarkus, seguranca
author: victor
---

Com OIDC, um provedor autentica usuários e a aplicação Quarkus valida tokens e decide autorizações.

Um provedor autentica o usuário e emite tokens. O Quarkus valida o token, extrai claims e aplica autorização na fronteira do recurso ou do negócio. Autenticação responde quem chama; autorização responde o que pode fazer. Validar token não substitui verificações de propriedade ou tenant. A compilação nativa também torna reflexão relevante. Mantenha segredos fora do código e teste tokens expirados, inválidos e sem privilégio.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## Autenticação é apenas a primeira fronteira

OIDC conecta a aplicação a um provedor de identidade. O provedor autentica o usuário; o Quarkus valida o token e cria uma `SecurityIdentity`. A aplicação ainda decide se aquela identidade pode acessar o recurso. Um token válido pode pertencer ao audience, tenant ou proprietário errado.

Em serviços com bearer token, valide issuer, audience, assinatura, expiração e scopes ou roles exigidos. Em aplicações de navegador, Authorization Code Flow mantém a interação no provedor e devolve tokens pelo fluxo da aplicação. Não coloque client secret no código do navegador. Use URIs de redirecionamento exatas e proteja state e nonce conforme o provedor.

A autorização deve ser testada nas camadas de endpoint e negócio. Inclua casos sem token, token malformado, expirado, audience incorreto, role ausente e role válida tentando acessar o recurso de outro usuário. Anotações como `@RolesAllowed` ajudam, mas não substituem a verificação de propriedade no domínio.

**Referências:** [Segurança no Quarkus](https://quarkus.io/guides/security/), [Authorization Code Flow no Quarkus](https://quarkus.io/guides/security-oidc-code-flow-authentication).
