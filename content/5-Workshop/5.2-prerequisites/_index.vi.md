---
title: "Chuẩn bị môi trường"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

> Kết quả cần đạt: Chuẩn bị đủ công cụ, tài khoản, source code và thông tin cấu hình cần thiết cho các lab triển khai AWS.

## Công cụ cần có

* AWS account có quyền tạo VPC, EC2, ECR, Auto Scaling, ALB, DocumentDB, API Gateway, Route 53, ACM, WAF, Secrets Manager, IAM và CloudWatch.

* AWS CLI đã cấu hình profile cho account và region triển khai.

* Docker để build và push backend image.

* Node.js và package manager cho frontend VibeMatch.

* Clerk application để kiểm thử xác thực.

## Các bước chuẩn bị

1. Cấu hình AWS CLI.

```powershell
aws configure
aws sts get-caller-identity
```

2. Xác nhận region sử dụng là `ap-southeast-1`.

3. Chuẩn bị source repository cho backend và frontend.

4. Chuẩn bị Clerk publishable key, secret key, issuer URL và webhook nếu backend cần sử dụng.

5. Xác định domain dùng trong workshop, ví dụ `vibematch.cloud` và `socket.vibematch.cloud`.

## Kiểm tra hoàn tất

* AWS CLI gọi được đúng target account.

* Docker build được backend image ở local.

* Biến môi trường frontend đã sẵn sàng để cấu hình trên Amplify.

* Clerk test account và application keys đã sẵn sàng.
