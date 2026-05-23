---
title: "Kiến trúc Đa Sub-Agent cho Mô hình Doanh nghiệp Một Thành viên (OPC)"
source: "conversation"
date_added: 2026-05-23
tags: [conversation, save, opc, architecture, multi-agent]
aliases: [opc-multi-agent, kien-truc-opc]
status: draft
summary: "Trích xuất kiến trúc phân tách phòng ban và sub-agent cho OPC kế thừa từ llm-wiki-2brain."
---

## Bối Cảnh

Thảo luận về cách áp dụng kiến trúc quản lý tri thức cá nhân của `llm-wiki-2brain` vào việc tổ chức vận hành một doanh nghiệp một thành viên (OPC) thông qua các phòng ban tự động hóa bằng AI (Sub-Agents).

## Kiến Trúc Đề Xuất Cho OPC

Mô hình hoạt động của OPC được chia làm 3 cấu phần cốt lõi:
1. **Bộ não tri thức trung tâm (Corporate Brain):** Kế thừa cấu trúc `llm-wiki-2brain` làm nơi tích lũy tri thức dài hạn (wiki, sản phẩm, ICP) dùng chung cho toàn doanh nghiệp.
2. **Phòng ban chuyên môn (Departments/Sub-Agents):** Chia nhỏ thành các thư mục độc lập (Marketing, Tech, Finance) để cô lập ngữ cảnh (Context Isolation). Mỗi phòng ban sở hữu:
   - `RULES.md` riêng: Chỉ thị chuyên môn và tông giọng cho Agent tương ứng.
   - `workflows/` riêng: Quy trình tác nghiệp dạng Modular viết bằng Markdown.
   - `scripts/` riêng: Mã lập trình Python thực thi nhiệm vụ kết nối thế giới thực thông qua API.
3. **Bộ nhớ hoạt động (Sessions/Continuous Memory):** Nhật ký phiên làm việc hàng ngày của OPC (`current-context.md`) nhằm theo dõi tiến độ chung và bàn giao công việc giữa các phiên.

## Các Điểm Khác Biệt (GAPs) So Với llm-wiki-2brain

- **Bản chất dữ liệu:** `llm-wiki-2brain` quản lý tri thức tĩnh, trong khi OPC quản lý cả dữ liệu giao dịch động (hóa đơn, Leads, doanh thu).
- **Phân quyền bảo mật:** OPC đòi hỏi phân vùng bảo mật thông tin tài chính nhạy cảm giữa các Agent (như hạn chế quyền đọc của Agent Marketing đối với dữ liệu lương của Finance).
- **Cơ chế kích hoạt:** Chuyển đổi từ kích hoạt thủ công bằng lệnh (User-driven) sang kích hoạt tự động theo sự kiện (Event-driven) thông qua scheduler hoặc python watchers.

## Thách Thức & Rủi Ro

- **Bảo mật tìm kiếm:** Các công cụ Full-Text Search dùng chung (SQLite FTS5) có thể vô tình tiết lộ tài liệu nhạy cảm nếu không lọc quyền truy cập thư mục.
- **Độ trễ & Chi phí:** Đọc quá nhiều hướng dẫn phòng ban làm tăng lượng Token trao đổi.
- **Xung đột tệp:** Ghi đè đồng thời vào các tệp context chung dễ gây hỏng dữ liệu (Data Corruption).

## Lộ Trình Triển Khai (Checklist)

1. **Hạ tầng cấu hình:** Sử dụng file `opc-config.json` ở root để quản lý đường dẫn động thay vì viết cứng.
2. **Phân quyền MCP Server:** Phân tách các cổng MCP Server riêng cho từng phòng ban để kiểm soát quyền truy cập thư mục của AI.
3. **Thử nghiệm Dry-run:** Chạy thử các kịch bản Ingest/Compile với dữ liệu giả lập trước khi nạp dữ liệu thật.
