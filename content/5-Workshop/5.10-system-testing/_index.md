---
title: "System testing"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

> Expected result: Confirm that the frontend, REST API, backend container, and Amazon DocumentDB connection work correctly after deployment.

## Prerequisites

* Frontend URL, API Gateway URL, and socket domain are available.

* A Clerk test account is available for bearer token testing.

## Implementation steps

1. Call the health API through API Gateway.

2. Call the DB health API to confirm backend connectivity to DocumentDB.

3. Use Postman to call a protected route without a token and confirm that it returns 401.

4. Get a Clerk bearer token from the logged-in frontend and call `/api/users/me`.

5. Run the onboarding and profile flows to confirm read/write operations in DocumentDB.

6. Open browser DevTools and verify requests from the frontend to API Gateway and `socket.vibematch.cloud`.

7. Confirm the target group has two healthy instances.

### Reference commands

```powershell
curl.exe "https://zsc1wtu6rc.execute-api.ap-southeast-1.amazonaws.com/api/health"
curl.exe "https://zsc1wtu6rc.execute-api.ap-southeast-1.amazonaws.com/api/health/db"
curl.exe -H "Authorization: Bearer <clerk-token>" "https://zsc1wtu6rc.execute-api.ap-southeast-1.amazonaws.com/api/users/me"
```

## Completion checks

* `/api/health` returns 200.

* `/api/health/db` returns connected status.

* Protected APIs work with a valid token.

* Frontend login, profile, discover, and main screens work without CORS errors.

* Postman confirms that backend API and database connectivity work correctly.

![VibeMatch homepage on custom domain](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-09.png)

![VibeMatch notifications page](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-10.png)

![VibeMatch matches page](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-11.png)

![VibeMatch match detail test](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-12.png)

![VibeMatch messaging page](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-13.png)

![VibeMatch video call test](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-14.png)

![VibeMatch profile page](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-15.png)
