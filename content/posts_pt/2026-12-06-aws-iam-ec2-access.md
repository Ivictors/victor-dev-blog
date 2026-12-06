---
title: "IAM e acesso ao EC2"
description: "Como menor privilégio, security groups e SSH formam uma configuração segura."
date: 2026-12-06
lang: pt-BR
locale: pt
layout: post-localized
translation-id: aws-iam-ec2-access
link: /pt/posts/aws-iam-ec2-access/
alternate: /en/posts/aws-iam-ec2-access/
tags: aws, seguranca, nuvem
author: victor
---

Na AWS, segurança é uma responsabilidade dividida. A AWS protege a infraestrutura; o cliente configura identidades, permissões, dados e rede.

O IAM controla quem pode chamar ações em recursos. Prefira roles e credenciais temporárias, conceda somente ações necessárias e revise políticas. Security groups são firewalls virtuais stateful ao redor do EC2; uma regra aberta é uma decisão de rede, não uma autorização da aplicação. Chaves SSH e EC2 Instance Connect não substituem atualização, logging e menor privilégio. Prefira rede privada e caminhos administrativos controlados a expor amplamente a porta 22.

## Uma revisão prática

A decisão deve declarar seus limites, seu comportamento diante de falhas e as evidências esperadas. Um padrão é útil quando torna o trade-off visível e oferece uma forma de verificar o resultado.
