---
title: "Tạo API Gateway cho frontend gọi backend"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

> Kết quả cần đạt: Tạo HTTPS endpoint ổn định để frontend gọi REST API mà không gọi trực tiếp ALB qua HTTP.

## Các bước thực hiện

1. Tạo HTTP API trong API Gateway ở `ap-southeast-1`.

2. Tạo HTTP proxy integration tới `http://<alb-dns>/{proxy}`.

3. Tạo route `ANY /{proxy+}` và trỏ về ALB integration.

4. Tạo route `OPTIONS /{proxy+}` nếu cần xử lý preflight.

5. Cấu hình CORS cho frontend origin `https://vibematch.cloud`.

6. Deploy default stage và lưu invoke URL để cấu hình frontend.

## Kiểm tra hoàn tất

* HTTP API endpoint trả được backend health check response.

* CORS cho phép domain frontend trên Amplify.

* Frontend gọi được authenticated backend routes thông qua API Gateway.

![API Gateway HTTP API cho backend VibeMatch](/images/5-Workshop/5.6-api-gateway/api-gateway-http-api.png)

![API Gateway routes forward requests đến backend](/images/5-Workshop/5.6-api-gateway/api-gateway-routes.png)
