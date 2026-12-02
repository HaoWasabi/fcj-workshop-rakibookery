---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Hoàn thành nhiệm vụ AWS-008: Cấu hình SNS để triển khai thông báo trạng thái đơn hàng.
- Hoàn thành nhiệm vụ AWS-009: Cấu hình các hàm Lambda có chức năng gửi thông báo email, xử lý ảnh và thống kê.
- Hoàn thành nhiệm vụ AWS-010: Cấu hình CloudWatch Monitoring.
- Hoàn thành nhiệm vụ AWS-011: Cấu hình API Gateway cho hàm Lambda thông báo và AI Chatbot.
- Bắt đầu soạn thảo Workshop Website dựa vào FCAJ Workshop Template.

### Các công việc cần triển khai trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Khởi tạo SNS Topic <br> - Cấu hình subscribe email nhóm <br> - Khởi tạo hàm Lambda kết nối SNS | 23/11/2026 | 23/11/2026 | |
| 2 | - Khởi tạo Lambda function gửi thông báo email kết nối SNS <br> - Khởi tạo Lambda function xử lý ảnh kết nối S3 <br> - Khởi tạo Lambda function chatbot kết nối Bedrock và S3 | 23/11/2026 | 23/11/2026 | |
| 3 | - Khởi tạo CloudWatch Dashboard <br> - Thiết lập Alarm CPU / 5xx / RDS <br> - Thiết lập log group Fargate & Lambda | 24/11/2026 | 24/11/2026 | |
| 4 | - Tạo HTTP/REST API Gateway <br> - Cấu hình tích hợp Lambda và Bedrock <br> - Thiết lập CORS và bảo mật <br> - Kiểm thử gọi Lambda | 25/11/2026 | 25/11/2026 | |
| 5 | - Soạn thảo Workshop Website dựa vào FCAJ Workshop Template | 23/11/2026 | 27/11/2026 | <https://github.com/thienluhoan/fcj-workshop-template> |
| 6 | - Rà soát và sửa lỗi dự án | 23/11/2026 | 27/11/2026 | |

### Kết quả đạt được tuần 7:

- Hoàn thành Task AWS-008: SNS Topic và Lambda gửi email thông báo trạng thái đơn hàng hoạt động đúng.
- Hoàn thành Task AWS-009: Triển khai 3 Lambda function (thông báo email, xử lý ảnh S3, AI Chatbot với Bedrock).
- Hoàn thành Task AWS-010: CloudWatch Dashboard hiển thị đầy đủ metric CPU, 5xx, RDS; Alarm và log group được cấu hình.
- Hoàn thành Task AWS-011: API Gateway kết nối đúng với Lambda, CORS và bảo mật được thiết lập, kiểm thử endpoint thành công.
- Nắm được cách tích hợp các dịch vụ serverless (SNS, Lambda, API Gateway) vào hệ thống sẵn có.
- Bắt đầu soạn thảo Workshop Website, hoàn thành phần giới thiệu và kiến trúc tổng quan.
