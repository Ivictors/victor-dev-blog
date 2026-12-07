---
title: "DDD e Core Domain: modele o que diferencia o negócio"
description: "Por que entender o domínio deve orientar limites e decisões."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: ddd-core-domain
link: /pt/posts/ddd-core-domain/
alternate: /en/posts/ddd-core-domain/
tags: ddd, arquitetura, engenharia-de-software
author: victor
---

DDD alinha o modelo do software à linguagem e às regras do negócio. O Core Domain é a parte em que o produto precisa ser especialmente bom.

DDD alinha o modelo do software à linguagem e às regras do negócio. O Core Domain merece a investigação mais profunda porque diferencia o produto. Capacidades de suporte e genéricas podem usar soluções mais simples. Bounded contexts protegem significados diferentes da mesma palavra, e contratos tornam traduções explícitas. O objetivo não é aplicar padrões complexos em todos os lugares, mas fazer limites e nomes seguirem o comportamento do negócio.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## Use a linguagem como teste de design

Um modelo de domínio não é uma lista de tabelas. Ele expressa decisões, invariantes e relações importantes para o negócio. Pergunte se um nome é usado pelos especialistas e se seu comportamento possui um dono claro. Se dois times usam a mesma palavra com sentidos diferentes, manter um único modelo pode criar acoplamento acidental.

O Core Domain merece investimento porque é onde o produto compete. Capacidades genéricas, como identidade, e-mail ou armazenamento, muitas vezes podem usar soluções existentes. Capacidades de suporte ainda precisam de limites, mas não necessariamente do mesmo esforço de modelagem.

Um bounded context é uma fronteira ao redor de um modelo e de sua linguagem. A integração deve traduzir nessa fronteira por meio de contrato explícito ou camada anticorrupção. Isso impede que status legado, códigos do banco ou identificadores externos se espalhem pelo novo modelo sem decisão.

**Referências:** [Comunidade de Domain-Driven Design](https://www.domainlanguage.com/ddd/), [Martin Fowler: Bounded Context](https://martinfowler.com/bliki/BoundedContext.html).
