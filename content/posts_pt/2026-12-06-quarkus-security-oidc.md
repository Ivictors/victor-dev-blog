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
