---
title: "Công thức phân bổ nguồn lực AI"
sources: ["[[raw/videos/cio-ung-dung-ai.md]]"]
date_added: 2026-05-19
tags: [concept, ai, strategy, budgeting]
aliases: [Quy tắc 10/20/70, Phân bổ nguồn lực AI, BCG 10-20-70 Rule]
status: draft
related:
  - "[[nguyen-quang-minh]]"
  - "[[khung-danh-gia-5d-du-an-ai]]"
summary: "Quy tắc 10/20/70 của BCG chỉ ra tỷ lệ phân bổ tối ưu cho một dự án AI: 10% công nghệ cốt lõi, 20% hạ tầng nền tảng và 70% cho con người và quy trình"
---

## Định Nghĩa

Công thức phân bổ nguồn lực AI (Quy tắc 10/20/70) là một khung phân bổ ngân sách và nguồn lực đầu tư cho các dự án trí tuệ nhân tạo do Boston Consulting Group (BCG) đề xuất. Quy tắc này được ông [[nguyen-quang-minh|Nguyễn Quang Minh]] (Giám đốc AI Lab, FPT Smart Cloud) trích dẫn tại sự kiện AI Talk nhằm nhấn mạnh rằng sự thành bại của một dự án AI không nằm ở mặt công nghệ, mà nằm ở việc chuẩn hóa quy trình và quản trị con người.

```
                    ┌──────────────────────────────┐
                    │     Công Thức BCG 10/20/70    │
                    └──────────────────────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         ▼                         ▼                         ▼
  ┌─────────────┐           ┌─────────────┐           ┌─────────────┐
  │     10%     │           │     20%     │           │     70%     │
  │ Thuật toán  │           │   Hạ tầng   │           │ Con người & │
  │ & Mô hình   │           │ & Nền tảng  │           │  Quy trình  │
  └─────────────┘           └─────────────┘           └─────────────┘
```

## Cơ Cấu Phân Bổ Chi Tiết

### 10% - Thuật toán và Mô hình AI (Algorithms & Models)
- **Nội dung:** Chi phí dành cho việc nghiên cứu, lựa chọn, hoặc tinh chỉnh các mô hình học máy và mô hình ngôn ngữ lớn (LLM - Large Language Models).
- **Thực tế:** Doanh nghiệp thường nghĩ đây là phần khó nhất và đắt nhất. Tuy nhiên, với sự phổ biến của các mô hình nguồn mở và API thương mại (như Claude, GPT, Gemini), việc tiếp cận công nghệ cốt lõi giờ đây chỉ chiếm **10% nỗ lực** của toàn bộ dự án.

### 20% - Hạ tầng và Nền tảng (Infrastructure & Platform)
- **Nội dung:** Chi phí thiết lập hạ tầng tính toán (GPU, CPU), xây dựng hệ thống quản trị dữ liệu (Data Warehouse, Data Lake), tích hợp các phần mềm nghiệp vụ ([[he-thong-erp|ERP]], CRM) và triển khai các công cụ phát triển ứng dụng (AI Agent Platform).
- **Thực tế:** Phần này chiếm **20% nguồn lực**, đóng vai trò làm bệ đỡ kỹ thuật để đảm bảo các mô hình AI hoạt động ổn định, bảo mật và có khả năng mở rộng quy mô (scale-up).

### 70% - Con người và Quản trị Thay đổi (People & Change Management)
- **Nội dung:** Phần lớn nhất và quan trọng nhất, chiếm **70% nguồn lực** của dự án.
- **Các hạng mục chính:**
  - **Tái thiết kế quy trình (Process Redesign):** Cải cấu trúc lại dòng chảy công việc (workflow) để tích hợp AI làm việc chung với con người (Human-in-the-loop).
  - **Đào tạo kỹ năng (Training & Upskilling):** Hướng dẫn nhân sự cách sử dụng công cụ AI, cách viết câu lệnh (prompt engineering) để khai thác tối đa công suất máy.
  - **Quản trị sự thay đổi (Change Management):** Giải quyết các phản kháng tâm lý trong nội bộ doanh nghiệp. Nhân viên thường có xu hướng sợ bị AI thay thế hoặc lo ngại rủi ro công nghệ nên sẽ âm thầm tẩy chay hoặc không tin dùng hệ thống mới.

## Bài Học Thực Tế

Nhiều doanh nghiệp gặp thất bại khi ứng dụng AI do thực hiện ngược lại công thức này: đầu tư phần lớn ngân sách vào công nghệ và mua sắm thiết bị (chiếm 80-90%), nhưng lại bỏ quên việc chuẩn hóa quy trình và đào tạo nhân sự (chỉ dành 10-20%).

Minh họa sinh động cho phần **70% quy trình và con người** được ông [[nguyen-duc-hanh|Nguyễn Đức Hạnh]] chia sẻ qua dự án tự động hóa nhập đơn hàng siêu thị tại Tập đoàn Thiên Long:
- **Lỗi kỹ thuật:** Hệ thống AI nhận diện đơn hàng chạy thử nghiệm rất mượt mà. Nhưng khi go-live, nhân viên xử lý đơn hàng do sợ sai sót và bị trả hàng nên không tin tưởng AI. Họ vẫn làm thủ công: mở file khách hàng lên dò lại từ đầu đến cuối và nhắn tin cho sales để xác nhận. Hệ quả là dự án ban đầu thất bại, nhân viên đòi bỏ dùng AI.
- **Giải pháp:** Thiên Long tái cấu trúc lại luồng công việc (re-structure flow). Thay vì để nhân sự văn phòng xác nhận, bước xác nhận được chuyển giao cho nhân sự sales ngoài thị trường. Họ chỉ cần lướt qua đơn hàng AI đã điền sẵn, xác nhận trong vài giây. Quy trình lập tức vận hành trơn tru và mang lại hiệu quả vượt trội.

## Nguồn Tham Khảo

- [[raw/videos/cio-ung-dung-ai.md]] (Keynote 2 - Kiến tạo không gian làm việc với AI Agents trong doanh nghiệp)
