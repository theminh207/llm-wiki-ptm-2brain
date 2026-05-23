---
title: "Khung đánh giá 5D cho dự án AI"
sources: ["[[raw/videos/cio-ung-dung-ai.md]]"]
date_added: 2026-05-19
tags: [concept, ai, framework, project-management]
aliases: [Khung 5D, 5D AI Framework]
status: draft
related:
  - "[[nguyen-quang-minh]]"
  - "[[cong-thuc-phan-bo-nguon-luc-ai]]"
summary: "Khung đánh giá 5 chiều do FPT Smart Cloud phát triển giúp doanh nghiệp lựa chọn và ưu tiên các dự án ứng dụng AI"
---

## Định Nghĩa

Khung đánh giá 5D cho dự án AI (5D AI Project Evaluation Framework) là một mô hình đánh giá đa chiều được ông [[nguyen-quang-minh|Nguyễn Quang Minh]] (Giám đốc AI Lab, FPT Smart Cloud) giới thiệu. Khung này giúp các nhà quản lý và đội ngũ công nghệ thông tin phân tích, đánh giá tính khả thi và đo lường giá trị thực tế của một sáng kiến ứng dụng AI trước khi tiến hành thử nghiệm (POC) hoặc triển khai mở rộng trong doanh nghiệp.

```
                    ┌──────────────────────────────┐
                    │  Khung Đánh Giá 5D Dự Án AI   │
                    └──────────────────────────────┘
                                   │
      ┌──────────────┬─────────────┼─────────────┬──────────────┐
      ▼              ▼             ▼             ▼              ▼
┌───────────┐  ┌───────────┐ ┌───────────┐ ┌───────────┐  ┌───────────┐
│ D1: Owner │  │    D2:    │ │    D3:    │ │    D4:    │  │    D5:    │
│  & Dept   │  │Capability │ │  Impact   │ │ Workflow  │  │Automation │
└───────────┘  └───────────┘ └───────────┘ └───────────┘  └───────────┘
```

## Chi Tiết 5 Chiều Đánh Giá (5 Dimensions)

### D1: Department / Owner (Phòng ban / Chủ sở hữu)
- **Nội dung:** Xác định rõ phòng ban nào chịu trách nhiệm vận hành và ai là người trực tiếp thụ hưởng giá trị mà AI mang lại.
- **Ý nghĩa:** Tránh tình trạng dự án công nghệ do bộ phận IT tự đề xuất và phát triển mà không có sự cam kết sử dụng từ bộ phận nghiệp vụ (Business Unit), dẫn đến việc nghiệm thu và đưa vào vận hành thực tế gặp thất bại.

### D2: Capability (Năng lực AI)
- **Nội dung:** Phân loại rõ năng lực chuyên biệt mà mô hình AI cần đáp ứng cho bài toán.
- **Phân loại:** Năng lực dự báo (predictive AI), năng lực tối ưu hóa (optimization AI như tối ưu kho, tuyến đường giao hàng), năng lực trợ lý tương tác (GenAI chatbot/voicebot), hoặc năng lực phân tích dữ liệu lớn.

### D3: Business Impact (Tác động kinh doanh)
- **Nội dung:** Đo lường tác động tài chính và hiệu năng vận hành một cách cụ thể, định lượng.
- **Ý nghĩa:** Trả lời cho câu hỏi dự án giúp tăng doanh thu (up-sell, cross-sell), giảm chi phí vận hành, giảm lượng hàng tồn kho, hay tăng giá trị vòng đời khách hàng (Customer Lifetime Value - LTV).

### D4: Decision-Making Workflow (Quy trình ra quyết định)
- **Nội dung:** Định vị vị trí của AI trong quy trình nghiệp vụ hiện tại của doanh nghiệp.
- **Ý nghĩa:** Phân tích xem AI nằm ở bước nào trong quy trình làm việc. Nếu AI chỉ tham gia vào một bước nhỏ cô lập nhưng cần quá nhiều sự phê duyệt thủ công ở các bước sau thì hiệu quả tổng thể sẽ rất thấp. Dự án lý tưởng là dự án AI có thể thay thế hoặc tự động hóa hoàn toàn một quy trình con mạch lạc.

### D5: Level of Automation (Mức độ tự động hóa)
- **Nội dung:** Xác định quyền tự quyết của AI trong quá trình vận hành thực tế.
- **Các cấp độ:**
  1. *Cung cấp thông tin (Informational):* AI chỉ hiển thị phân tích, con người tự đọc và quyết định (Ví dụ: Dashboard báo cáo).
  2. *Đưa ra đề xuất (Recommender):* AI đề xuất các phương án tối ưu, con người lựa chọn phương án để thực thi.
  3. *Bán tự động (Semi-automated):* AI tự động thực hiện 70-80% công việc, con người đóng vai trò là chốt chặn cuối phê duyệt (Final Approver).
  4. *Tự động hoàn toàn (Fully Autonomous):* AI tự nhận đầu vào, tự quyết định và tự động kích hoạt thực thi không cần con người.

## Giá Trị Thực Tiễn

Theo Gartner, khoảng **52% dự án GenAI bị hủy bỏ ngay sau giai đoạn POC** do doanh nghiệp thiếu các tiêu chí đánh giá thực tế và kỳ vọng mơ hồ. Việc áp dụng Khung 5D giúp doanh nghiệp:
- Loại bỏ các dự án AI mang tính "phong trào" (không có D1 hoặc D3 không rõ ràng).
- Thiết lập quy trình quản lý thay đổi (Change Management) phù hợp dựa trên mức độ tự động hóa (D5) và cấu trúc quy trình (D4).
- Tối ưu hóa nguồn lực bằng cách ưu tiên các dự án có dữ liệu sẵn có và tác động kinh doanh cao.

## Nguồn Tham Khảo

- [[raw/videos/cio-ung-dung-ai.md]] (Keynote 2 - Kiến tạo không gian làm việc với AI Agents trong doanh nghiệp)
