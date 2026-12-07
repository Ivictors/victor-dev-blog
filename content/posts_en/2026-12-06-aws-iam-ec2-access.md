---
title: "AWS IAM and EC2 access"
description: "How least privilege, security groups, and SSH shape a safe setup."
date: 2026-12-06
lang: en
locale: en
layout: post-localized
translation-id: aws-iam-ec2-access
link: /en/posts/aws-iam-ec2-access/
alternate: /pt/posts/aws-iam-ec2-access/
tags: aws, security, cloud
author: victor
---

IAM controls who can call actions on resources. Prefer roles and temporary credentials, grant only required actions, and review policies. Security groups are stateful virtual firewalls around EC2 instances; an open inbound rule is a network decision, not application authorization. SSH keys and EC2 Instance Connect do not replace patching, logging, and least privilege. Prefer private networking and controlled administrative paths over broad port 22 exposure.

## A practical review

The design should state its limits, failure behavior, and evidence. A pattern is useful when it makes a trade-off visible and gives the team a way to verify the result.

<!-- deepened-2026 -->

## Identity and network controls solve different problems

IAM answers which principal may call an AWS API. A security group answers which network traffic may reach an ENI. An operating-system account answers what a process may do after it connects. These controls are complementary; opening port 22 does not grant an IAM permission, and an IAM policy does not make a private instance reachable.

For workloads on EC2, prefer an instance profile with an IAM role and temporary credentials over long-lived access keys. Start with no permissions, add only the actions required, and review resource conditions. Security groups should allow the smallest source range and port set. Put administrative access behind a private path, bastion, or managed session service when possible.

The shared responsibility model continues after launch: patch the guest operating system, protect application secrets, encrypt data according to the requirement, record access, and remove unused rules. Test both positive and negative paths: the application can obtain the intended AWS action, but an unrelated role and an untrusted network cannot.

**References:** [AWS IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), [EC2 best practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html), [EC2 security groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html).
