---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: true
pre: " <b> 5. </b> "
---

## Deploying The VibeMatch Application On AWS

This workshop documents the deployment of the VibeMatch web application on AWS using a layered, secure, and testable architecture.

| Information | Details |
| --- | --- |
| Students | Trần Thanh Hải - 2280600824 - 22DTHC5<br>Nguyễn Thành Đạt - 2280600620 - 22DTHC5 |
| Project | VibeMatch dating web application |
| Project GitHub | [Dat07022004/webdating](https://github.com/Dat07022004/webdating) |
| Deployed application | [https://vibematch.cloud](https://vibematch.cloud) |
| AWS Region | `ap-southeast-1` |
| Main services | AWS Amplify, Route 53, ACM, AWS WAF, API Gateway, Application Load Balancer, EC2 Auto Scaling, Amazon ECR, Amazon DocumentDB, Secrets Manager, CloudWatch |
| Workshop scope | Deploy backend, database, frontend access, DNS/HTTPS, WAF, testing, and cleanup |

> Goal: Build a complete AWS deployment for VibeMatch, from network foundation to public frontend access and post-deployment validation.

![VibeMatch AWS architecture](/images/5-Workshop/vibematch-architecture.jpg)

## Contents

1. [Workshop introduction](5.1-introduction/)

2. [Prerequisites](5.2-prerequisites/)

3. [Create VPC, subnets, and network layer](5.3-network-layer/)

4. [Create Amazon DocumentDB](5.4-documentdb/)

5. [Deploy Docker backend with EC2 Auto Scaling](5.5-backend-autoscaling/)

6. [Create API Gateway for frontend backend calls](5.6-api-gateway/)

7. [Deploy frontend on AWS Amplify](5.7-amplify-frontend/)

8. [Configure Route 53, ACM, and HTTPS for Socket.IO](5.8-route53-acm-socket/)

9. [Enable WAF for frontend](5.9-waf/)

10. [System testing](5.10-system-testing/)

11. [Cleanup and cost optimization](5.11-cleanup-cost/)

12. [Conclusion](5.12-conclusion/)
