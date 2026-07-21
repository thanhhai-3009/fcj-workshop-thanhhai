---
title: "Enable WAF for frontend"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

> Expected result: Protect the frontend access layer with Amplify Firewall and AWS WAF.

## Prerequisites

* The frontend is already running on AWS Amplify.

* The custom domain is working correctly.

## Implementation steps

1. Open the Amplify app `webdating`.

2. Go to Hosting -> Firewall.

3. Enable `Amplify-recommended Firewall protection`.

4. Check WAF & Shield to confirm that Amplify created a Web ACL.

5. If the default Amplify domain should be locked down, enable `Restrict access to amplifyapp.com` after the custom domain is stable.

6. Monitor sampled requests and CloudWatch metrics to detect abnormal request patterns.

## Completion checks

* A `CreatedByAmplify-...` Web ACL exists in AWS WAF.

* The frontend remains available through `https://vibematch.cloud`.

* No additional frontend Web ACL is created when Amplify Firewall already manages this protection layer.

![Amplify Firewall recommended protection enabled](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-07.png)

![AWS WAF Web ACL created by Amplify](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-08.png)
