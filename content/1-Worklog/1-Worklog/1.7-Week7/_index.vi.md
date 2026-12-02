---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

Hoàn thành nhiệm vụ AWS-008: Cấu hình SNS để triển khai thông báo trạng thái đơn hàng.

Hoàn thành nhiệm vụ AWS-009: Cấu hình các  hàm Lambda function có chức năng Gửi thông báo email, xử lý ảnh và thống kê.

Hoàn thành nhiệm vụ AWS-010: Cấu hình CloudWatch Monitoring.

Hoàn thành nhiệm vụ AWS-011: Cấu hình API Gateway cho hàm lambda Thông báo, AI Chatbot

Hoàn thành nhiệm vụ DOCS-001: Triển khai tài liệu theo kế hoạch của Sprint 4.
- Workshop Website
  
### Các công việc cần triển khai trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Khởi tạo SNS Topic <br> - Cấu hình Submit email nhóm <br> - Khởi tạo hàm Lambda kết nối SNS|  23/11/2026 |23/11/2026 | |
| 2 | - Khởi tạo lambda function gửi thông báo email kết nối SNS <br> - Khởi tạo lambda function xử lý ảnh kết nối S3 <br> - Khởi tạp lambda function chatbot kết nối Bedrock và S3|  23/11/2026 |23/11/2026 | |
| 3 | - Khởi tạo CloudWatch Dashboarf <br> - Thiết lập Alrm CPU / 5xx / RDS <br> Thiết lập log group Fargate & Lambda |  24/11/2026 |24/11/2026 |  |
| 4 | - Tạo HTTP/ REST API Gateway <br> Cấu hình tích hợp Lambda và Bedrock <br> Thiết lập CORS và bảo mật <br> - Test gọi Lambda|  25/11/2026 |25/11/2026 |  |
| 5 | - Soạn thảo Workshop Website dựa vào FCAJ Workshop Template | 23/11/2026 | 27/11/2026 | <https://github.com/thienluhoan/fcj-workshop-template> |
| 6 | - Rá soát và sửa lỗi dự án| 23/11/2026 |27/11/2026 | |

### Kết quả đạt được tuần 7:
- Hoàn thành Task AWS008, TASK AWS009, AWS010, AWS011 theo yêu cầu của Sprint 4
- Hiểu rõ quy trình triển khai và cấu hình tài nguyên AWS liên quan đến task.
- Hoàn thành Workshop Website dựa vào FCAJ Workshop Template