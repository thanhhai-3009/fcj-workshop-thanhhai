---
title: "Create VPC, subnets, and network layer"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

> Expected result: Create a separated network layer where the ALB is placed in public subnets, backend EC2 instances run in private app subnets, and DocumentDB runs in private database subnets.

## Network design

* VPC: `webdating-vpc`

* Public subnets: two Availability Zones for the internet-facing Application Load Balancer.

* Private app subnets: two Availability Zones for backend EC2 Auto Scaling.

* Private database subnets: two Availability Zones for Amazon DocumentDB.

* NAT Gateway and VPC endpoints support outbound access from private compute resources.

## Implementation steps

1. Create the VPC and enable DNS support and DNS hostnames.

2. Create public, private app, and private database subnets across two Availability Zones.

3. Attach an Internet Gateway and configure public route tables.

4. Create NAT Gateway resources for private app outbound traffic when needed.

5. Create VPC endpoints for ECR API, ECR Docker, S3, CloudWatch Logs, SSM, SSM Messages, Secrets Manager, and STS.

6. Create security groups for ALB, backend EC2, DocumentDB, and VPC endpoints.

## Completion checks

* The VPC has DNS support and hostnames enabled.

* Public route tables point internet traffic to the Internet Gateway.

* Private app subnets can reach required AWS services through NAT Gateway or VPC endpoints.

* DocumentDB subnets do not expose direct public access.

![VPC details with DNS support and DNS hostnames enabled](/images/5-Workshop/5.3-network-layer/vpc-details.png)

![Subnets, route tables, and network layout](/images/5-Workshop/5.3-network-layer/subnets-route-tables-network.png)

![NAT Gateways for private subnet outbound access](/images/5-Workshop/5.3-network-layer/nat-gateways.png)

![VPC endpoints for private AWS service access](/images/5-Workshop/5.3-network-layer/vpc-endpoints.png)

![Endpoint security group inbound rules](/images/5-Workshop/5.3-network-layer/endpoint-security-group.png)
