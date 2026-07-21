---
title: "Nhật ký tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Tuần 11: Hoàn thiện frontend, domain, HTTPS, WAF và tích hợp API

| Thông tin | Chi tiết |
| --- | --- |
| Sinh viên | Trần Thanh Hải - 2280600824 - 22DTHC5 |
| Thời gian | 13/07/2026 đến 19/07/2026 |
| Đơn vị thực tập | Công ty TNHH Amazon Web Services Việt Nam |

## Mục tiêu

- Tiếp tục lộ trình học tập/thực tập theo kế hoạch tiến độ từng tuần.
- Thực hành các dịch vụ AWS và liên kết kết quả học tập với dự án triển khai VibeMatch.

## Nội dung đã thực hiện

- Hoàn thiện frontend và triển khai lên AWS Amplify với custom domain `vibematch.cloud`.
- Cấu hình HTTPS, Route 53 DNS và AWS WAF để bảo vệ lớp truy cập frontend.
- Tích hợp REST API thông qua API Gateway đến production backend.
- Cấu hình realtime socket communication qua một socket domain riêng để ứng dụng hoạt động ổn định với backend đã deploy.

## Kết quả

VibeMatch đã kết nối frontend, backend, database, API Gateway, domain, HTTPS và WAF thành một môi trường cloud hoạt động.
