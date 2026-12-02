---
title: "Worklog Tuần 4"
date: 2026-07-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---


### Mục tiêu tuần 4:

- Hoàn thành nhiệm vụ BE-001: Thiết lập Docker + ECR theo kế hoạch của Sprint 1.
    - Các kho lưu trữ ECR đã được tạo và có thể truy cập được
    - Các Dockerfile tuân thủ các quy tắc thực hành tốt nhất
    - Quá trình build image thành công
    - Quá trình pull image từ ECR không gặp lỗi

### Các công việc cần triển khai trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tiếp nhận và phân tích yêu cầu của Sprint 1 <br> - Nghiên cứu Acceptance Criteria của AWS-004 | 02/11/2026 | 02/11/2026 | <https://aws.amazon.com/vi/ecr/> |
| 2 | - Tạo các repository ECR (ứng dụng PHP) <br> - Kiểm tra việc đăng nhập ECR từ máy cục bộ | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Build Docker image cho ứng dụng PHP (PHP + Apache) | 04/11/2026 | 04/11/2026 | <https://docs.docker.com/> |
| 4 | - Push các image thử nghiệm lên ECR <br> - Kiểm tra việc pull image từ ECR <br> - Thiết lập chính sách vòng đời (lifecycle policies) cho ECR| 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Hoàn thiện tài liệu triển khai <br> - Chuẩn bị cho Sprint 2 | 06/11/2026 | 06/11/2026   |

### Kết quả đạt được tuần 4:

- Hoàn thành triển khai và cấu hình Task AWS-004 theo yêu cầu của Sprint 1.
- Tạo thành công ECR repository cho ứng dụng PHP; xác nhận đăng nhập và push/pull từ máy cục bộ.
- Build và push Docker image (PHP + Apache); xác nhận pull image từ ECR hoạt động đúng trong ECS task definition.
- Thiết lập lifecycle policy cho ECR để tự động dọn image không được tag, kiểm soát chi phí lưu trữ.
- Nắm được cách tích hợp ECR với ECS và pipeline CI/CD trong thực tế.
- Hoàn thiện tài liệu hướng dẫn triển khai AWS-004 và ghi nhận các vấn đề phát sinh.