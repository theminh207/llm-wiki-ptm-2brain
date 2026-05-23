---
title: "FPT.AI Workspace"
sources: ["[[raw/videos/cio-ung-dung-ai.md]]"]
date_added: 2026-05-19
tags: [tool, ai, enterprise]
aliases: [FPT SmartCloud AI suite, FPT.AI Agents]
status: draft
related:
  - "[[nguyen-quang-minh]]"
  - "[[he-thong-ai-workspace]]"
summary: "Bộ giải pháp không gian làm việc trí tuệ nhân tạo tích hợp đa tác nhân do FPT Smart Cloud phát triển cho khối doanh nghiệp"
---

## Tổng Quan

FPT.AI Workspace là bộ giải pháp không gian làm việc trí tuệ nhân tạo toàn diện dành cho doanh nghiệp do FPT Smart Cloud (thành viên Tập đoàn FPT) phát triển. Mục tiêu của bộ công cụ là cung cấp một nền tảng tích hợp giúp doanh nghiệp dễ dàng thiết lập, quản lý và vận hành các tác nhân AI (AI Agents) đóng vai trò là những "nhân sự số" cộng tác trực tiếp với con người. Hệ thống hỗ trợ tối ưu hóa năng suất lao động, cắt giảm chi phí thủ công và tự động hóa các chuỗi quy trình nghiệp vụ phức tạp.

## Vai Trò Trong Vận Hành Doanh Nghiệp

FPT.AI Workspace đóng vai trò là trục liên kết đa tác nhân (Multi-agent Hub) trong kiến trúc [[he-thong-ai-workspace|AI Workspace]] của doanh nghiệp. Bộ công cụ bao gồm các sản phẩm cốt lõi giải quyết các bài toán vận hành cụ thể:

- **Mizen / Performance Portal:** Đóng vai trò là lớp trải nghiệm giao diện người dùng (Experience Layer). Đây là cổng tương tác tập trung, cho phép nhân viên trong doanh nghiệp trò chuyện, giao việc và theo dõi hiệu suất làm việc của tất cả các AI Agents được phân quyền trong nội bộ.
- **FPT AI Mentor:** Tác nhân hỗ trợ đào tạo nhân sự. Hệ thống tự động biên soạn bài giảng, thiết lập các bài kiểm tra kiến thức sản phẩm và hướng dẫn onboarding cho nhân viên mới (như mô hình video bài giảng tự động hóa tại chuỗi bán lẻ).
- **FPT AI Enhance:** Tác nhân phân tích hội thoại. Công cụ này tự động ghi âm, chuyển đổi giọng nói thành văn bản, phân tích cảm xúc và đánh giá chất lượng cuộc gọi/đoạn chat giữa nhân viên chăm sóc khách hàng và người mua hàng. AI Enhance tự động phát hiện các lỗ hổng kỹ năng của nhân viên để chuyển thông tin cho FPT AI Mentor đào tạo lại, đồng thời trích xuất insight khách hàng đưa vào hệ thống CRM.
- **FPT AI Voice Agent (Voicebot):** Hệ thống tổng đài tự động tương tác bằng giọng nói tự nhiên với khách hàng. Voicebot có thể tự động gọi điện khảo sát mức độ hài lòng của khách hàng sau mua và thực hiện kịch bản up-sell/cross-sell sản phẩm tự động dựa trên dữ liệu CRM.

```
                  ┌──────────────────────────────┐
                  │      FPT.AI Workspace        │
                  └──────────────────────────────┘
                                  │
         ┌──────────────┬─────────┴─────────┬──────────────┐
         ▼              ▼                   ▼              ▼
┌──────────────┐┌──────────────┐    ┌──────────────┐┌──────────────┐
│    Mizen     ││FPT AI Mentor │    │FPT AI Enhance││FPT AI Voice  │
│(Portal Chung)││ (Đào Tạo)    │    │ (Phân Tích)  ││   (Voicebot) │
└──────────────┘└──────────────┘    └──────────────┘└──────────────┘
```

## Lợi Thế / Hạn Chế

### Lợi Thế
- **Tính cộng tác liền mạch (Agent-to-Agent):** Cho phép các Agent tự động chuyển giao bối cảnh và dữ liệu cho nhau (ví dụ: Chatbot bán hàng tự động chuyển phiên cho nhân viên khi gặp đơn hàng lớn -> AI Enhance phân tích -> chuyển dữ liệu qua CRM -> Voicebot gọi điện up-sell).
- **Hạ tầng AI Factory mạnh mẽ:** Hợp tác chiến lược cùng NVIDIA xây dựng nhà máy AI Factory tại Việt Nam và Nhật Bản sở hữu hàng nghìn GPU H100/H200. Điều này đảm bảo tốc độ xử lý nhanh, bảo mật dữ liệu tuyệt đối và đáp ứng các tiêu chuẩn khắt khe về an toàn thông tin của các tập đoàn lớn và khối chính phủ.
- **Khả năng xử lý Tiếng Việt ưu việt:** Được xây dựng trên nền tảng công nghệ lõi xử lý ngôn ngữ tự nhiên (NLP) tiếng Việt phát triển liên tục từ năm 2014, giúp hiểu sâu sắc ngữ cảnh và ngôn ngữ bản địa.

### Hạn Chế
- **Yêu cầu hạ tầng tính toán cao:** Việc vận hành các mô hình ngôn ngữ lớn chuyên biệt tiêu tốn lượng lớn tài nguyên GPU, dẫn đến chi phí vận hành (API call hoặc hosting) ban đầu tương đối cao đối với các doanh nghiệp vừa và nhỏ.
- **Phụ thuộc vào mức độ chuẩn hóa doanh nghiệp:** FPT.AI Workspace chỉ phát huy tối đa hiệu quả khi doanh nghiệp đã có quy trình nghiệp vụ rõ ràng (Cấp độ 3-4 về chuẩn hóa). Nếu quy trình nội bộ hỗn loạn, việc thiết lập các Agent sẽ gặp lỗi logic và không thể mang lại ROI dương.

## Nguồn Tham Khảo

- [[raw/videos/cio-ung-dung-ai.md]] (Keynote 2 - Kiến tạo không gian làm việc với AI Agents trong doanh nghiệp)
