---
title: "Ba trụ cột AI trong doanh nghiệp"
sources: ["[[raw/videos/cio-ung-dung-ai.md]]"]
date_added: 2026-05-19
tags: [concept, ai, architecture]
aliases: [Three Pillars of Enterprise AI, Ba trụ cột AI]
status: draft
related:
  - "[[nguyen-duc-hanh]]"
  - "[[he-thong-ai-workspace]]"
summary: "Mô hình phân loại hệ thống trí tuệ nhân tạo trong doanh nghiệp hiện đại, bao gồm Generative AI, Agentic AI và Physical AI"
---

## Định Nghĩa

Ba trụ cột AI trong doanh nghiệp (Three Pillars of Enterprise AI) là khung kiến trúc phân loại các hệ thống trí tuệ nhân tạo được ứng dụng vào hoạt động vận hành, sản xuất và kinh doanh. Khái niệm này được ông [[nguyen-duc-hanh|Nguyễn Đức Hạnh]] (CIO Tập đoàn Thiên Long) hệ thống hóa nhằm giúp doanh nghiệp có cái nhìn toàn diện, phân định rõ vai trò của từng loại hình công nghệ AI để đầu tư và triển khai hiệu quả.

```
                  ┌─────────────────────────────────────────┐
                  │      Enterprise AI Architecture         │
                  └─────────────────────────────────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
┌─────────────────┐           ┌─────────────────┐           ┌─────────────────┐
│  Generative AI  │           │   Agentic AI    │           │   Physical AI   │
│ (Bộ não tri thức)│           │ (Cánh tay hành  │           │ (Tích hợp thực  │
│                 │           │     động)       │           │     thể)        │
└─────────────────┘           └─────────────────┘           └─────────────────┘
```

## Chi Tiết Ba Trụ Cột

### 1. Generative AI (AI Tạo sinh)
- **Vai trò:** Đóng vai trò là **"bộ não tri thức"** của doanh nghiệp.
- **Cơ chế:** Lưu trữ, xử lý và tạo mới thông tin dựa trên cơ sở dữ liệu nội bộ. Nó chuyển hóa các tài liệu quy trình, báo cáo, và dữ liệu phi cấu trúc thành một hệ thống tri thức tập trung có khả năng tương tác tự nhiên.
- **Ứng dụng:** Hỗ trợ nhân viên tra cứu quy định nội bộ, viết nội dung marketing, tóm tắt tài liệu pháp lý, soạn thảo email.

### 2. Agentic AI (AI Tác nhân)
- **Vai trò:** Đóng vai trò là **"cánh tay nối dài"** để thực hiện hành động.
- **Cơ chế:** Khác với Generative AI chỉ tạo ra văn bản/hình ảnh, Agentic AI có khả năng tự suy luận, lập kế hoạch các bước cần thực hiện, tương tác với các hệ thống phần mềm khác (qua API) và tự động thực thi nhiệm vụ để đạt được mục tiêu cụ thể mà con người giao phó.
- **Ứng dụng:** AI tự động lập lịch làm việc, AI xử lý và duyệt đơn hàng tự động, các Agent tự động tương tác để hoàn thành chuỗi tác vụ phức tạp (như tiếp nhận thông tin từ chatbot bán hàng -> chuyển dữ liệu qua CRM -> kích hoạt gọi điện up-sell cho khách).

### 3. Physical AI (AI Vật lý)
- **Vai trò:** Đóng vai trò là sự **"tích hợp AI vào thế giới thực"**.
- **Cơ chế:** Nhúng trực tiếp các thuật toán xử lý trí tuệ nhân tạo vào các thiết bị phần cứng vật lý, máy móc, dây chuyền sản xuất hoặc các thiết bị đầu cuối thu thập dữ liệu cảm biến.
- **Ứng dụng:** Xe tự hành trong kho (AGV), robot cánh tay sản xuất tự động phát hiện lỗi sản phẩm, Camera AI đếm lưu lượng khách và nhận diện hành vi tại cửa hàng bán lẻ, các cảm biến tự động dự báo hỏng hóc máy móc (predictive maintenance) trong nhà máy.

## Thực Tế Triển Khai Tại Doanh Nghiệp Việt Nam

Khảo sát thực tế được chia sẻ bởi ông Nguyễn Đức Hạnh chỉ ra đặc thù ứng dụng của ba trụ cột này tại các doanh nghiệp Việt Nam:

- **Sự bùng nổ của Generative AI:** Ghi nhận tốc độ tăng trưởng vượt bậc từ tỷ lệ 0% (trước năm 2023) vọt lên **79% doanh nghiệp sử dụng** vào năm 2025. Tuy nhiên, phần lớn dự án (khoảng 90%) vẫn đang dừng ở mức thử nghiệm (buy-testing), chỉ có 10% được scale toàn diện.
- **Lợi thế sẵn có của Physical AI:** Đạt tỷ lệ ứng dụng rất cao (**85%** và kỳ vọng lên 88% trong 2 năm tới). Nguyên nhân chính là do hầu hết máy móc sản xuất, camera giám sát hoặc cảm biến được các doanh nghiệp Việt Nam đầu tư trong vòng 5 năm trở lại đây đều đã được các nhà sản xuất nước ngoài tích hợp sẵn công nghệ AI trong phần cứng, giúp doanh nghiệp khai thác ngay mà không cần tự phát triển phần mềm.

## Nguồn Tham Khảo

- [[raw/videos/cio-ung-dung-ai.md]] (Keynote 1: AI và Chuỗi giá trị mới trong kinh doanh)
