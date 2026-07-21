---
title: "Create API Gateway for frontend backend calls"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

> Expected result: Create a stable HTTPS endpoint that lets the frontend call REST APIs without directly calling the ALB over HTTP.

## Implementation steps

1. Create an HTTP API in API Gateway in `ap-southeast-1`.

2. Create an HTTP proxy integration to `http://<alb-dns>/{proxy}`.

3. Create the route `ANY /{proxy+}` and point it to the ALB integration.

4. Create the route `OPTIONS /{proxy+}` if preflight handling is needed.

5. Configure CORS for the frontend origin `https://vibematch.cloud`.

6. Deploy the default stage and record the invoke URL for frontend configuration.

## Completion checks

* The HTTP API endpoint returns backend health check responses.

* CORS allows the Amplify frontend domain.

* Frontend can call authenticated backend routes through API Gateway.

![API Gateway HTTP API for VibeMatch backend](/images/5-Workshop/5.6-api-gateway/api-gateway-http-api.png)

![API Gateway routes forwarding requests to backend](/images/5-Workshop/5.6-api-gateway/api-gateway-routes.png)
