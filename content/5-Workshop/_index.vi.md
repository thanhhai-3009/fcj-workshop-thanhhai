---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: true
pre: " <b> 5. </b> "
---

## Triển Khai Ứng Dụng VibeMatch Trên AWS

Workshop này ghi lại quá trình triển khai ứng dụng web VibeMatch trên AWS theo kiến trúc phân lớp, an toàn và có thể kiểm thử.

| Thông tin | Chi tiết |
| --- | --- |
| Sinh viên | Trần Thanh Hải - 2280600824 - 22DTHC5<br>Nguyễn Thành Đạt - 2280600620 - 22DTHC5 |
| Dự án | Ứng dụng web hẹn hò VibeMatch |
| GitHub dự án | [Dat07022004/webdating](https://github.com/Dat07022004/webdating) |
| Link dự án sau khi deploy | [https://vibematch.cloud](https://vibematch.cloud) |
| AWS Region | `ap-southeast-1` |
| Dịch vụ chính | AWS Amplify, Route 53, ACM, AWS WAF, API Gateway, Application Load Balancer, EC2 Auto Scaling, Amazon ECR, Amazon DocumentDB, Secrets Manager, CloudWatch |
| Phạm vi workshop | Triển khai backend, database, frontend access, DNS/HTTPS, WAF, kiểm thử và cleanup |

> Mục tiêu: Xây dựng môi trường triển khai hoàn chỉnh cho VibeMatch trên AWS, từ nền tảng mạng đến truy cập frontend public và kiểm thử sau triển khai.

![Kiến trúc VibeMatch trên AWS](/images/5-Workshop/vibematch-architecture.jpg)

## Nội dung

1. [Giới thiệu workshop](5.1-introduction/)

2. [Chuẩn bị môi trường](5.2-prerequisites/)

3. [Tạo VPC, subnet và network layer](5.3-network-layer/)

4. [Tạo Amazon DocumentDB](5.4-documentdb/)

5. [Deploy backend Docker bằng EC2 Auto Scaling](5.5-backend-autoscaling/)

6. [Tạo API Gateway cho frontend gọi backend](5.6-api-gateway/)

7. [Deploy frontend trên AWS Amplify](5.7-amplify-frontend/)

8. [Cấu hình Route 53, ACM và HTTPS cho Socket.IO](5.8-route53-acm-socket/)

9. [Bật WAF cho frontend](5.9-waf/)

10. [Kiểm thử hệ thống](5.10-system-testing/)

11. [Cleanup và tối ưu chi phí](5.11-cleanup-cost/)

12. [Kết luận](5.12-conclusion/)
