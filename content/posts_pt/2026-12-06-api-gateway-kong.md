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
tags: arquitetura, api, kong
author: victor
---

Um API Gateway é uma fronteira de entrada. Ele pode encaminhar requisições, aplicar autenticação e limitar tráfego, mas não deve se tornar o dono das regras de negócio.

Um API Gateway encaminha tráfego externo para serviços internos. Término de TLS, autenticação, limites de requisições, identificadores de correlação e controle de tráfego são políticas comuns da borda. As decisões de negócio devem ficar no serviço dono do domínio; caso contrário, o gateway vira um segundo monólito. O Kong torna rotas, serviços, consumidores e plugins explícitos. Ele também adiciona uma dependência e precisa de health checks, métricas, logs e política de falha.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## Separe política de borda e comportamento do domínio

O gateway é um bom ponto de aplicação de políticas porque toda requisição externa passa por ele. Autenticação na borda pode rejeitar cedo um token inválido, mas autorização que depende de proprietário, tenant ou estado do pedido pertence ao serviço de domínio. O gateway deve encaminhar a identidade de forma verificável; não deve inventar permissões de negócio.

No Kong, uma route define a regra de correspondência e um service define o destino upstream. Plugins podem aplicar autenticação, rate limiting, transformações e observabilidade. Mantenha a configuração declarativa e revise-a como código. Uma rota que encaminha silenciosamente para o upstream errado é um incidente, portanto teste precedência, métodos, cabeçalhos e respostas de falha.

O gateway também muda a topologia de falhas. Se ele ficar indisponível, muitos serviços ficam inacessíveis. Execute mais de uma instância, exponha endpoints de saúde, configure timeouts de upstream e evite chamar todos os serviços para montar uma resposta. Para leituras distribuídas, use um serviço de composição explícito.

## Perguntas antes de adicionar um plugin

1. A política é igual para várias rotas?
2. Ela precisa de dados do domínio?
3. O que acontece quando plugin ou upstream ficam indisponíveis?
4. Como a requisição será rastreada no gateway e no serviço?

**Referências:** [Conceitos do Kong Gateway](https://docs.konghq.com/gateway/latest/), [Plugins do Kong Gateway](https://docs.konghq.com/gateway/latest/plugins/).
