---
title: "Prerequisites"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

> Expected result: Prepare the tools, accounts, source code, and configuration values required for the AWS deployment labs.

## Required tools

* An AWS account with permission to create VPC, EC2, ECR, Auto Scaling, ALB, DocumentDB, API Gateway, Route 53, ACM, WAF, Secrets Manager, IAM, and CloudWatch resources.

* AWS CLI configured with a profile for the target account and region.

* Docker installed locally to build and push the backend image.

* Node.js and package manager for the VibeMatch frontend.

* A Clerk application for authentication testing.

## Preparation steps

1. Configure AWS CLI.

```powershell
aws configure
aws sts get-caller-identity
```

2. Confirm the working region is `ap-southeast-1`.

3. Prepare source repositories for the backend and frontend.

4. Prepare Clerk publishable key, secret key, issuer URL, and webhook values if required by the backend.

5. Decide the domain names used by the workshop, such as `vibematch.cloud` and `socket.vibematch.cloud`.

## Completion checks

* AWS CLI can call the target account successfully.

* Docker can build the backend image locally.

* Frontend environment variables are ready for Amplify.

* Clerk test account and application keys are available.
