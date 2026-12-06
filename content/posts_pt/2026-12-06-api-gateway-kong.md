---
title: "API Gateway e Kong: centralize políticas sem esconder responsabilidades"
description: "O que pertence ao gateway e o que deve permanecer no serviço de domínio."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: api-gateway-kong
link: /pt/posts/api-gateway-kong/
alternate: /en/posts/api-gateway-kong/
tags: architecture, api, kong
author: victor
---

Um API Gateway é uma fronteira de entrada. Ele pode encaminhar requisições, aplicar autenticação e limitar tráfego, mas não deve se tornar o dono das regras de negócio.

Um API Gateway encaminha tráfego externo para serviços internos. Término de TLS, autenticação, limites de requisições, identificadores de correlação e controle de tráfego são políticas comuns da borda. As decisões de negócio devem ficar no serviço dono do domínio; caso contrário, o gateway vira um segundo monólito. O Kong torna rotas, serviços, consumidores e plugins explícitos. Ele também adiciona uma dependência e precisa de health checks, métricas, logs e política de falha.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.
