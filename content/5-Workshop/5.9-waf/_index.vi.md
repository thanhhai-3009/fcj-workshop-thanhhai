---
title: "Bật WAF cho frontend"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

> Kết quả cần đạt: Bảo vệ lớp truy cập frontend bằng Amplify Firewall và AWS WAF.

## Điều kiện trước khi làm

* Frontend đã chạy trên AWS Amplify.

* Custom domain đã hoạt động ổn định.

## Các bước thực hiện

1. Mở Amplify app `webdating`.

2. Vào Hosting -> Firewall.

3. Bật `Amplify-recommended Firewall protection`.

4. Kiểm tra trong WAF & Shield để xác nhận Web ACL do Amplify tạo.

5. Nếu muốn khóa domain mặc định của Amplify, bật `Restrict access to amplifyapp.com` sau khi custom domain chạy ổn định.

6. Theo dõi sampled requests và CloudWatch metrics để phát hiện request bất thường.

## Kiểm tra hoàn tất

* Web ACL `CreatedByAmplify-...` tồn tại trong AWS WAF.

* Frontend vẫn truy cập bình thường qua `https://vibematch.cloud`.

* Không tạo thêm Web ACL mới cho frontend nếu Amplify Firewall đã quản lý lớp bảo vệ này.

![Amplify Firewall recommended protection enabled](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-07.png)

![AWS WAF Web ACL created by Amplify](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-08.png)
