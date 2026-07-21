---
title: "Conclusion"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
---

After the workshop, VibeMatch has a frontend hosted on AWS Amplify, REST APIs exposed through API Gateway, Docker backend containers running on EC2 Auto Scaling behind an Application Load Balancer, and application data stored in Amazon DocumentDB inside private subnets. Route 53, ACM, HTTPS, and WAF improve public access, security, and operational readiness. Testing with Postman and the browser confirms the main API, Clerk authentication, socket, and database flows.

## References

* FCJ workshop template: https://github.com/Dat07022004/fcj-workshop-template

* AWS DocumentDB Developer Guide: https://docs.aws.amazon.com/documentdb/latest/developerguide/

* AWS API Gateway HTTP API Guide: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html

* AWS Amplify Hosting Documentation: https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html

* AWS WAF Developer Guide: https://docs.aws.amazon.com/waf/latest/developerguide/
