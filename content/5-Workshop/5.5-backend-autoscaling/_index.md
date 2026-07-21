---
title: "Deploy Docker backend with EC2 Auto Scaling"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

> Expected result: Run the backend container on two private EC2 instances, bootstrap the instances with Launch Template user data, and distribute traffic through an Application Load Balancer.

## Backend deployment flow

1. Create an Amazon ECR repository for the backend image.

2. Build and push the Docker image to ECR.

3. Create an IAM role and instance profile that allow EC2 to pull from ECR, read Secrets Manager values, write CloudWatch Logs, and use SSM Session Manager.

4. Create a Launch Template using Amazon Linux 2023, the backend security group, the IAM instance profile, and user data that starts the Docker container.

5. Create a target group on port 3000 with health check path `/api/health`.

6. Create an internet-facing Application Load Balancer in the two public subnets.

7. Create an Auto Scaling Group in the two private app subnets with initial desired/min/max capacity `2/2/4`.

## Completion checks

* The backend image exists in ECR.

* Two EC2 instances are running from the Launch Template.

* The target group shows both instances as healthy.

* Backend logs show that the container started and connected to DocumentDB.

![ECR repository containing the backend image](/images/5-Workshop/5.5-backend-autoscaling/ecr-repository.png)

![Backend EC2 instance in the first private app subnet](/images/5-Workshop/5.5-backend-autoscaling/backend-ec2-instance-a.png)

![Backend EC2 instance in the second private app subnet](/images/5-Workshop/5.5-backend-autoscaling/backend-ec2-instance-b.png)

![Launch Template used by the backend Auto Scaling Group](/images/5-Workshop/5.5-backend-autoscaling/launch-template.png)

![Backend Auto Scaling Group configuration](/images/5-Workshop/5.5-backend-autoscaling/auto-scaling-group.png)
