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
