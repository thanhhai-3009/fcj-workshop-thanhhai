---
title: "Deploy frontend on AWS Amplify"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

> Expected result: Run the VibeMatch frontend on Amplify Hosting, use a custom domain, and call the backend through API Gateway.

## Prerequisites

* The Vite/React frontend can build successfully.

* The API Gateway REST endpoint is working.

* The HTTPS socket domain is ready or will be configured in the next section.

## Implementation steps

1. Create an Amplify app and connect the frontend repository or branch.

2. Set the app root to `frontend` if the project uses a monorepo structure.

3. Add the required frontend environment variables.

4. Deploy the production or feature branch.

5. Configure SPA rewrites so routes such as `/discover` and `/profile` do not return 404 after refresh.

6. Attach the custom domain `vibematch.cloud` to Amplify.

### Reference configuration

```text
VITE_API_URL=https://zsc1wtu6rc.execute-api.ap-southeast-1.amazonaws.com
VITE_SOCKET_URL=https://socket.vibematch.cloud

SPA rewrite:
Source: /<*>
Target: /index.html
Type: 404 (Rewrite)
```

## Completion checks

* The frontend opens at `https://vibematch.cloud`.

* SPA routes refresh without 404 errors.

* The frontend calls API Gateway through `VITE_API_URL` without CORS errors.

* Clerk login and profile/onboarding/discover requests work correctly.

![Route 53 hosted zone for VibeMatch custom domain](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-01.png)

![Amplify environment variables](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-02.png)

![Amplify app deployed successfully](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-03.png)
