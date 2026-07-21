---
title: "Workshop introduction"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

This workshop deploys VibeMatch, a web dating application, on AWS. The architecture separates public access, application compute, and database layers so the system can be operated securely and tested clearly.

## Architecture overview

* Users access the application through Route 53, AWS WAF, and AWS Amplify Hosting.

* The frontend calls backend REST APIs through API Gateway.

* Backend services run as Docker containers on EC2 instances managed by an Auto Scaling Group behind an Application Load Balancer.

* Application data is stored in Amazon DocumentDB inside private database subnets.

* Secrets Manager, IAM, KMS, CloudWatch, and SNS support security, governance, monitoring, and operations.

![VibeMatch frontend, API Gateway, ALB, EC2 Auto Scaling, DocumentDB, and WAF architecture](/images/5-Workshop/5.1-introduction/architecture-overview.jpg)

## Workshop outcomes

After completing the workshop, the VibeMatch environment has a working frontend, API layer, backend container deployment, private database, custom domain, HTTPS access, WAF protection, and validation steps for the main user flows.
