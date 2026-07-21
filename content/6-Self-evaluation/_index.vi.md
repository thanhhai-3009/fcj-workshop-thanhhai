---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Tự đánh giá

Trong quá trình thực tập tại **Công ty TNHH Amazon Web Services Việt Nam**, tôi có cơ hội học các dịch vụ AWS một cách có hệ thống và áp dụng kiến thức đó vào dự án triển khai VibeMatch. Nội dung thực tập của tôi bao gồm quản lý tài khoản AWS, IAM, VPC, EC2, lưu trữ, cơ sở dữ liệu, monitoring, serverless, container, CI/CD, bảo mật, tối ưu chi phí, Infrastructure as Code và triển khai ứng dụng web theo mô hình gần với production.

Dự án chính tôi thực hiện là **VibeMatch**, một ứng dụng web hẹn hò được triển khai trên AWS. Thông qua dự án này, tôi đã thực hành đóng gói backend bằng Docker, triển khai backend trên EC2 Auto Scaling phía sau Application Load Balancer, sử dụng Amazon DocumentDB trong private subnets, expose REST API qua API Gateway, host frontend bằng AWS Amplify, cấu hình Route 53/ACM cho domain và HTTPS, đồng thời bật WAF để bảo vệ frontend.

## Điểm mạnh

- Tôi tiếp thu nhanh các dịch vụ AWS mới và biết liên hệ từng dịch vụ với tình huống triển khai thực tế.
- Tôi chủ động nghiên cứu lựa chọn kiến trúc, hành vi chi phí, giới hạn bảo mật và quy trình deployment.
- Tôi cải thiện khả năng xử lý lỗi triển khai cloud, gồm networking, kết nối database, CORS, HTTPS và cấu hình biến môi trường.
- Tôi có thêm kinh nghiệm thực hành với kiến trúc gần production thay vì chỉ học riêng lẻ từng dịch vụ AWS.
- Tôi đã ghi nhận tiến độ hằng tuần và chuyển quá trình triển khai dự án thành nội dung proposal, workshop và worklog.

## Bảng tự đánh giá

| STT | Tiêu chí | Tự đánh giá | Mức |
| --- | --- | --- | --- |
| 1 | Kiến thức và kỹ năng chuyên môn | Tôi cải thiện hiểu biết về AWS networking, compute, database, security, deployment và monitoring thông qua cả học lý thuyết lẫn thực hành. | Tốt |
| 2 | Khả năng học hỏi | Tôi học nhiều dịch vụ AWS mới trong thời gian ngắn và áp dụng từng bước vào dự án VibeMatch. | Tốt |
| 3 | Tính chủ động | Tôi chủ động nghiên cứu lựa chọn kiến trúc, thử nghiệm deploy backend và điều chỉnh giải pháp khi gặp vấn đề. | Tốt |
| 4 | Tinh thần trách nhiệm | Tôi bám sát kế hoạch tiến độ theo tuần và hoàn thành các mốc chính về backend, frontend, API access, domain, HTTPS và WAF. | Tốt |
| 5 | Kỷ luật | Tôi duy trì tiến độ hằng tuần, nhưng vẫn cần cải thiện việc phân bổ thời gian khi triển khai và viết tài liệu diễn ra song song. | Khá |
| 6 | Giao tiếp và báo cáo | Tôi thực hành báo cáo tiến độ thông qua worklog, proposal, workshop documentation và các phần giải thích kỹ thuật. | Khá |
| 7 | Hợp tác và tác phong chuyên nghiệp | Tôi tham gia các buổi meet-up, học hỏi từ mentor/cộng đồng và giữ thái độ nghiêm túc với môi trường thực tập. | Tốt |
| 8 | Tư duy giải quyết vấn đề | Tôi xử lý các vấn đề thực tế liên quan đến AWS networking, kết nối DocumentDB, API Gateway, CORS và HTTPS/socket configuration. | Tốt |
| 9 | Nhận thức về chi phí | Tôi hiểu rõ hơn rủi ro chi phí của các tài nguyên chạy liên tục như DocumentDB, NAT Gateway, EC2, ALB, endpoints và WAF. | Tốt |
| 10 | Đánh giá tổng thể | Tôi hoàn thành lộ trình học tập chính và xây dựng được nền tảng triển khai AWS hoạt động cho dự án VibeMatch. | Tốt |

## Điểm cần cải thiện

- Tiếp tục cải thiện kỷ luật trong việc phân bổ thời gian cho lập trình, kiểm thử, viết tài liệu và cleanup chi phí.
- Nâng cao kỹ năng tự động hóa bằng cách chuyển nhiều bước triển khai thủ công hơn sang Infrastructure as Code hoặc CI/CD.
- Cải thiện khả năng giao tiếp bằng cách trình bày quyết định kỹ thuật rõ ràng và ngắn gọn hơn.
- Đào sâu thêm về vận hành production, đặc biệt là observability, backup/restore, xử lý sự cố và tối ưu chi phí dài hạn.

## Nhận xét tổng thể

Nhìn chung, kỳ thực tập giúp tôi chuyển từ việc học từng dịch vụ AWS riêng lẻ sang hiểu cách các dịch vụ phối hợp trong một kiến trúc ứng dụng thực tế. Dự án VibeMatch mang lại cho tôi kinh nghiệm triển khai cloud, bảo mật, networking, kết nối database, hosting frontend, cấu hình domain và kiểm soát chi phí vận hành. Tôi vẫn cần cải thiện thêm về tự động hóa và vận hành production, nhưng hiện đã có nền tảng tốt hơn để xây dựng và duy trì ứng dụng trên AWS.
