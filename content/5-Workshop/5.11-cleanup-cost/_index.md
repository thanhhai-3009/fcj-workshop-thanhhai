---
title: "Cleanup and cost optimization"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

After demos or testing, stop or remove hourly billed resources to avoid exceeding AWS credits. The most important resources to review are DocumentDB instances, NAT Gateway, VPC interface endpoints, EC2 instances, ALB, API Gateway, and WAF.

| Resource | Cost optimization action |
| --- | --- |
| EC2 Auto Scaling | Set desired/min capacity to 0 when the backend is not needed. |
| DocumentDB | Stop the cluster when unused; create a snapshot before deletion if data must be retained. |
| NAT Gateway | Delete NAT Gateway after the workshop because it is billed hourly and by data processed. |
| VPC endpoints | Delete unused interface endpoints if the backend will remain stopped for a long period. |
| ALB/API Gateway/WAF | Keep them only while a public demo is needed; delete them when the practice environment ends. |

```powershell
aws autoscaling update-auto-scaling-group --region ap-southeast-1 --auto-scaling-group-name webdating-backend-asg --min-size 0 --desired-capacity 0
aws docdb stop-db-cluster --region ap-southeast-1 --db-cluster-identifier webdating-docdb
```

![Billing and Cost Management summary](/images/5-Workshop/5.7-5.11-frontend/workshop-frontend-16.png)
