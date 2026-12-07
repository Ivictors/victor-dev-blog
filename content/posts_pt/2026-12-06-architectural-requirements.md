---
title: "Requisitos arquiteturais como decisões explícitas"
description: "Como atributos de qualidade se tornam restrições mensuráveis."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: architectural-requirements
link: /pt/posts/architectural-requirements/
alternate: /en/posts/architectural-requirements/
tags: arquitetura, engenharia-de-software
author: victor
---

Arquitetura é o conjunto de decisões que permite atender requisitos de negócio e atributos de qualidade, como disponibilidade, desempenho, segurança e evolução.

“O sistema precisa ser rápido” não é testável. Um alvo como “95% das leituras em menos de 200 ms sob 500 requisições por segundo” fornece condição e evidência. Características operacionais incluem disponibilidade, desempenho, escalabilidade e capacidade de implantação. Preocupações estruturais incluem modularidade, manutenibilidade e testabilidade. Segurança, logging e tratamento de erros atravessam componentes e precisam de regras consistentes. Registre contexto, alternativas, trade-offs, consequências e evidências.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.

<!-- deepened-2026 -->

## Transforme atributos de qualidade em testes

Um atributo de qualidade só é útil quando a equipe consegue observá-lo. Disponibilidade precisa de uma meta e de uma definição do que conta como disponível. Desempenho precisa de percentil, carga e limite de medição. Escalabilidade precisa de uma hipótese de crescimento e de um limite de custo ou capacidade. Segurança precisa de ativos, atores, fronteiras de confiança e respostas de falha.

Escreva o requisito antes de escolher o componente. “O checkout deve continuar utilizável quando o provedor de pagamento estiver lento” pode levar a timeout, status assíncrono e reconciliação. Isso não justifica automaticamente um broker ou um microsserviço. Registre alternativas rejeitadas e os motivos.

Decisões arquiteturais devem ser revisitadas quando as evidências mudam. Um ADR pode registrar contexto, decisão, consequências e validação. Assim, um novo desenvolvedor entende não apenas o que existe, mas qual hipótese justificou a escolha.

**Referências:** [Visão geral do modelo ISO/IEC 25010](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010), [Architecture Decision Records](https://adr.github.io/).
