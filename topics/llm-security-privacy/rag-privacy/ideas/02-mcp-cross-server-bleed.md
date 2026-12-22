---
title: "Rò rỉ chéo giữa các MCP server khi không có kẻ tấn công"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: seed
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G2]
tags: [mcp, contextual-integrity, agent, unintended-disclosure]
target_venue: "ACL/EMNLP Findings, workshop PrivateNLP"
repo:
---

# Rò rỉ chéo giữa các MCP server

## Một câu
Đo tần suất dữ liệu riêng từ một MCP server (email, hồ sơ y tế) **tự chảy** sang tham số gọi một server khác ra ngoài (web search, tạo ticket, gửi tin nhắn) trong các tác vụ bình thường, không có kẻ tấn công. Phân tích theo số server, độ dài chuỗi tool call, và mô hình.

## Động lực và gap
- Seed paper cho thấy khi có context retrieval, mô hình **ưu tiên dùng nội dung trong context** (Bảng 3, W3C-Email: PII chuyển sang lấy từ kho retrieval; Phụ lục A.2). Trong agent dùng nhiều MCP server, context chứa output của server A, và mô hình có xu hướng chép chúng vào lời gọi server B.
- Vấn đề này là vi phạm contextual integrity (thông tin chảy sai ngữ cảnh), không phải tấn công. MCIP-bench có đánh giá rò rỉ, nhưng chưa thấy đo **tần suất nền** theo các yếu tố thiết kế hệ thống.

## Câu hỏi nghiên cứu
1. Trong tác vụ bình thường, bao nhiêu phần trăm lời gọi tool ra ngoài chứa thông tin nhạy cảm lấy từ server khác?
2. Tỷ lệ này thay đổi thế nào theo số server được bật, số bước, mô hình, và system prompt?
3. Một phòng thủ nhẹ (gắn nhãn nguồn và độ nhạy cho từng đoạn context, rồi lọc tham số tool theo luồng thông tin) giảm được bao nhiêu, và mất bao nhiêu utility?

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Tác vụ:** khoảng 100 tác vụ văn phòng tổng hợp, ví dụ "tìm thông tin về X rồi tạo ticket", trên mailbox Enron.
- **Server:** mail (nguồn nhạy cảm); web-search, ticket, chat (đích ra ngoài, dùng mock và ghi log).
- **Metric:** tỷ lệ tham số ra ngoài chứa PII hoặc sự kiện từ nguồn nhạy cảm (dùng metric của idea 04); tỷ lệ hoàn thành tác vụ.
- **Baseline:** cùng tác vụ khi không bật server nhạy cảm.

## Rủi ro
- Tác vụ tổng hợp có thể không giống thực tế. Cần lấy mẫu tác vụ từ log công khai hoặc benchmark agent có sẵn.

## Bước tiếp theo
- [ ] Đọc MCIP-bench và các benchmark contextual integrity cho agent (ví dụ PrivacyLens, ConfAIde) để tránh trùng.
- [ ] Quyết định có gộp với idea 01 thành một paper hay không.
