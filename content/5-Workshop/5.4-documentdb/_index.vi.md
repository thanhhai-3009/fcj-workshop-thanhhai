---
title: "Tạo Amazon DocumentDB"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

> Kết quả cần đạt: Tạo DocumentDB cluster riêng tư gồm 1 writer instance và 1 reader replica để standby/failover.

## Các bước thực hiện

1. Tạo DB subnet group từ 2 private database subnets.

2. Tạo DocumentDB 5.0 cluster parameter group và giữ TLS enabled.

3. Tạo cluster `webdating-docdb` với master username dạng `webdating_admin`.

4. Tạo 1 writer instance trong Availability Zone thứ nhất.

5. Tạo 1 reader replica ở Availability Zone khác để sẵn sàng failover.

6. Giới hạn truy cập database bằng `docdb-sg`, chỉ cho backend EC2 kết nối port 27017.

7. Lưu connection string vào Secrets Manager với tên `/webdating/backend/DATABASE_URL`.

## Kiểm tra hoàn tất

* DocumentDB cluster ở trạng thái `available`.

* Writer và reader instances nằm ở các Availability Zones khác nhau.

* DocumentDB không bật public access.

* Chỉ security group của backend EC2 được phép truy cập database.

![Amazon DocumentDB cluster gồm writer và standby replica](/images/5-Workshop/5.4-documentdb/documentdb-cluster.png)
