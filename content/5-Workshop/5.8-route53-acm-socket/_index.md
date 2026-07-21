---
title: "Configure Route 53, ACM, and HTTPS for Socket.IO"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

> Expected result: Create a dedicated HTTPS domain for Socket.IO because a frontend loaded over HTTPS should not call an HTTP socket endpoint.

## Prerequisites

* The `vibematch.cloud` domain uses Route 53 name servers.

* The backend ALB already has a healthy target group.

## Implementation steps

1. Create or reuse the hosted zone for `vibematch.cloud`.

2. Create an A Alias record for `socket.vibematch.cloud` that points to the ALB.

3. Request an ACM certificate for `socket.vibematch.cloud` in `ap-southeast-1`.

4. Validate the certificate with DNS records in Route 53.

5. Create an HTTPS listener on port 443 for the ALB and attach the ACM certificate.

6. Forward listener 443 traffic to the backend target group on port 3000.

7. Allow inbound 443 traffic on the ALB security group.

8. Update the frontend variable `VITE_SOCKET_URL=https://socket.vibematch.cloud` and redeploy Amplify.

## Completion checks

* `curl.exe -i https://socket.vibematch.cloud/api/health` returns 200 when the target group is healthy.

* The browser no longer reports Mixed Content errors for Socket.IO.

* Socket.IO should prioritize WebSocket transport, or ALB stickiness should be enabled if polling is still used.

![Route 53 records for vibematch.cloud](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-04.png)

![ACM certificate issued](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-05.png)

![ALB HTTPS listener configuration](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-06.png)
