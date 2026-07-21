---
title: "Deploy backend Docker bằng EC2 Auto Scaling"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

> Kết quả cần đạt: Backend container chạy trên 2 EC2 private instances, tự khởi tạo bằng Launch Template user data và được Application Load Balancer phân phối traffic.

## Quy trình deploy backend

1. Tạo Amazon ECR repository để lưu backend image.

2. Build và push Docker image lên ECR.

3. Tạo IAM role và instance profile cho EC2 có quyền pull ECR, đọc Secrets Manager, ghi CloudWatch Logs và dùng SSM Session Manager.

4. Tạo Launch Template dùng Amazon Linux 2023, backend security group, IAM instance profile và user data để khởi chạy Docker container.

5. Tạo target group port 3000 với health check path `/api/health`.

6. Tạo internet-facing Application Load Balancer trong 2 public subnets.

7. Tạo Auto Scaling Group trong 2 private app subnets với desired/min/max ban đầu `2/2/4`.

## Kiểm tra hoàn tất

* Backend image đã có trong ECR.

* 2 EC2 instances đang chạy từ Launch Template.

* Target group hiển thị cả 2 instances healthy.

* Backend logs cho thấy container đã start và kết nối được DocumentDB.

![ECR repository chứa backend image](/images/5-Workshop/5.5-backend-autoscaling/ecr-repository.png)

![Backend EC2 instance trong private app subnet thứ nhất](/images/5-Workshop/5.5-backend-autoscaling/backend-ec2-instance-a.png)

![Backend EC2 instance trong private app subnet thứ hai](/images/5-Workshop/5.5-backend-autoscaling/backend-ec2-instance-b.png)

![Launch Template dùng cho backend Auto Scaling Group](/images/5-Workshop/5.5-backend-autoscaling/launch-template.png)

![Cấu hình backend Auto Scaling Group](/images/5-Workshop/5.5-backend-autoscaling/auto-scaling-group.png)
