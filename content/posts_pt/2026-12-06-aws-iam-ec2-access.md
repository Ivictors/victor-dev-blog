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

<!-- deepened-2026 -->

## Identidade e rede resolvem problemas diferentes

IAM responde qual principal pode chamar uma API da AWS. Security Group responde qual tráfego de rede pode alcançar uma ENI. A conta do sistema operacional responde o que um processo pode fazer depois da conexão. Esses controles se complementam; abrir a porta 22 não concede permissão IAM, e uma policy IAM não torna uma instância privada alcançável.

Para workloads no EC2, prefira instance profile com IAM role e credenciais temporárias em vez de access keys long-lived. Comece sem permissões, adicione apenas as ações necessárias e revise condições de recurso. Security Groups devem permitir o menor conjunto de fontes e portas. Quando possível, mantenha acesso administrativo em uma rede privada ou serviço de sessão gerenciado.

A responsabilidade compartilhada continua depois do lançamento: atualize o sistema convidado, proteja segredos, cifre dados conforme o requisito, registre acessos e remova regras sem uso. Teste caminhos positivos e negativos: a aplicação consegue a ação pretendida, mas uma role sem relação e uma rede não confiável não conseguem.

**Referências:** [Boas práticas de IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), [Boas práticas do EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html), [Security Groups do EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html).
