---
title: "Giới thiệu workshop"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Workshop này triển khai VibeMatch, một ứng dụng web hẹn hò, trên AWS. Kiến trúc được tách thành lớp truy cập public, lớp xử lý ứng dụng và lớp database để hệ thống an toàn hơn và dễ kiểm thử hơn.

## Tổng quan kiến trúc

* Người dùng truy cập ứng dụng thông qua Route 53, AWS WAF và AWS Amplify Hosting.

* Frontend gọi REST API backend thông qua API Gateway.

* Backend chạy bằng Docker container trên EC2 instances được quản lý bởi Auto Scaling Group phía sau Application Load Balancer.

* Dữ liệu ứng dụng được lưu trên Amazon DocumentDB trong private database subnets.

* Secrets Manager, IAM, KMS, CloudWatch và SNS hỗ trợ bảo mật, quản trị, giám sát và vận hành.

![Kiến trúc frontend, API Gateway, ALB, EC2 Auto Scaling, DocumentDB và WAF của VibeMatch](/images/5-Workshop/5.1-introduction/architecture-overview.jpg)

## Kết quả cần đạt

Sau khi hoàn thành workshop, môi trường VibeMatch có frontend hoạt động, lớp API, backend container, private database, custom domain, HTTPS, WAF và các bước kiểm thử cho những luồng chức năng chính.
