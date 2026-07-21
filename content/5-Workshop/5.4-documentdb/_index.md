---
title: "Create Amazon DocumentDB"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

> Expected result: Create a private Amazon DocumentDB cluster with a writer instance and a reader replica for standby and failover.

## Implementation steps

1. Create a DB subnet group from the two private database subnets.

2. Create a DocumentDB 5.0 cluster parameter group and keep TLS enabled.

3. Create the `webdating-docdb` cluster with a master username such as `webdating_admin`.

4. Create one writer instance in the first Availability Zone.

5. Create one reader replica in another Availability Zone for failover readiness.

6. Restrict database access through the `docdb-sg` security group so only backend EC2 instances can connect on port 27017.

7. Store the database connection string in Secrets Manager as `/webdating/backend/DATABASE_URL`.

## Completion checks

* The DocumentDB cluster status is `available`.

* Writer and reader instances are placed across separate Availability Zones.

* No public access is enabled for DocumentDB.

* Backend EC2 security group is the only allowed source for database traffic.

![Amazon DocumentDB cluster with writer and standby replica](/images/5-Workshop/5.4-documentdb/documentdb-cluster.png)
