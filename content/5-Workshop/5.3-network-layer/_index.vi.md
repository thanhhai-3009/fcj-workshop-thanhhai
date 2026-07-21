---
title: "Tạo VPC, subnet và network layer"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

> Kết quả cần đạt: Tạo network tách lớp đúng yêu cầu: ALB nằm public subnet, backend EC2 nằm private app subnet, DocumentDB nằm private database subnet.

## Thiết kế network

* VPC: `webdating-vpc`

* Public subnets: 2 Availability Zones để đặt internet-facing Application Load Balancer.

* Private app subnets: 2 Availability Zones để chạy backend EC2 Auto Scaling.

* Private database subnets: 2 Availability Zones để tạo Amazon DocumentDB.

* NAT Gateway và VPC endpoints hỗ trợ outbound access cho tài nguyên compute trong private subnet.

## Các bước thực hiện

1. Tạo VPC và bật DNS support, DNS hostnames.

2. Tạo public, private app và private database subnets trên 2 Availability Zones.

3. Gắn Internet Gateway và cấu hình public route tables.

4. Tạo NAT Gateway cho private app outbound traffic khi cần.

5. Tạo VPC endpoints cho ECR API, ECR Docker, S3, CloudWatch Logs, SSM, SSM Messages, Secrets Manager và STS.

6. Tạo security groups cho ALB, backend EC2, DocumentDB và VPC endpoints.

## Kiểm tra hoàn tất

* VPC đã bật DNS support và hostnames.

* Public route tables trỏ internet traffic về Internet Gateway.

* Private app subnets truy cập được các AWS services cần thiết qua NAT Gateway hoặc VPC endpoints.

* DocumentDB subnets không mở truy cập public trực tiếp.

![Chi tiết VPC đã bật DNS support và DNS hostnames](/images/5-Workshop/5.3-network-layer/vpc-details.png)

![Danh sách subnets, route tables và network layout](/images/5-Workshop/5.3-network-layer/subnets-route-tables-network.png)

![NAT Gateways cho outbound access từ private subnet](/images/5-Workshop/5.3-network-layer/nat-gateways.png)

![VPC endpoints cho private AWS service access](/images/5-Workshop/5.3-network-layer/vpc-endpoints.png)

![Inbound rules của endpoint security group](/images/5-Workshop/5.3-network-layer/endpoint-security-group.png)
