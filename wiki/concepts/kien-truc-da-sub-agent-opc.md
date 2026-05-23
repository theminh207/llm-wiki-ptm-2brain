---
title: "Kiến trúc Đa Sub-Agent cho Doanh nghiệp Một Thành viên (OPC)"
sources: ["[[raw/misc/conversation-2026-05-23-opc-multi-agent-architecture.md]]"]
date_added: 2026-05-23
tags: [concept, opc, architecture, agent]
aliases: [opc-multi-agent, kien-truc-da-sub-agent-opc]
status: draft
related:
  - "[[he-thong-ai-workspace]]"
  - "[[ba-tru-cot-ai-doanh-nghiep]]"
summary: "Mô hình tổ chức các phòng ban AI độc lập xung quanh bộ não tri thức trung tâm nhằm tối ưu ngữ cảnh và bảo mật cho OPC."
---

## Định Nghĩa

Kiến trúc đa sub-agent cho mô hình doanh nghiệp một thành viên (OPC - One Person Company) là mô hình tổ chức hệ thống các tác nhân trí tuệ nhân tạo (AI Agents) được phân tách thành các phòng ban chức năng độc lập (như Marketing, Kỹ thuật, Tài chính) hoạt động xung quanh một bộ não tri thức trung tâm chung (Corporate Brain). Mô hình này nhằm mục đích cô lập ngữ cảnh (Context Isolation) cho từng tác nhân để tối ưu hóa hiệu suất xử lý và bảo mật dữ liệu nhạy cảm.

## Phân Tách Phòng Ban và Cô Lập Ngữ Cảnh

Trong một doanh nghiệp một thành viên, người sáng lập thường phải kiêm nhiệm nhiều vai trò. Thay vì sử dụng một AI Agent vạn năng dễ bị quá tải ngữ cảnh (context bloating), mô hình này chia nhỏ thành các tác nhân chuyên môn (sub-agents) tương ứng với từng phòng ban.

Mỗi phòng ban sở hữu:
1. **Chỉ thị nghiệp vụ chuyên biệt (`RULES.md`):** Quy định tông giọng thương hiệu, luật viết code, hoặc hạn mức chi tiêu.
2. **Quy trình tác nghiệp chuẩn hóa (`workflows/*.md`):** Viết bằng ngôn ngữ tự nhiên (Markdown) để AI dễ dàng thực hiện.
3. **Các công cụ lập trình tự động hóa (`scripts/*.py`):** Để tương tác với API thực tế (WordPress, Facebook, Google Drive, phần mềm kế toán).

Mạch tri thức cốt lõi được tập trung tại bộ não doanh nghiệp (`corporate-brain/wiki/`), liên kết chặt chẽ với khái niệm [[he-thong-ai-workspace]] cấp độ cao và phát triển dựa trên [[ba-tru-cot-ai-doanh-nghiep]], đặc biệt là trụ cột Agentic AI.

## Liên Hệ / Ứng Dụng

Thực tế triển khai mô hình OPC yêu cầu thiết lập các cổng kết nối Model Context Protocol (MCP) riêng lẻ cho từng phòng ban để tránh rò rỉ thông tin lương hay hóa đơn nhạy cảm sang các Agent bên ngoài. Cơ chế vận hành cũng chuyển đổi từ việc ra lệnh thủ công sang cơ chế tự động hóa theo sự kiện (event-driven triggers) sử dụng các script giám sát thư mục hoặc cronjob.

## Nguồn Tham Khảo
- [[raw/misc/conversation-2026-05-23-opc-multi-agent-architecture.md]]
