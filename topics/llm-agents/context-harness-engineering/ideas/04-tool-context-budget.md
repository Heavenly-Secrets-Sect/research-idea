---
title: "Ngân sách context cho tool: số lượng tool, độ dài mô tả và nạp động"
type: research-idea
topic: llm-agents/context-harness-engineering
status: seed
owner:
date: 2026-12-22
seed_papers: []
gaps: [H4]
tags: [tool-selection, mcp, context-budget, deferred-loading]
target_venue: "Findings, workshop về agent"
repo:
---

# Ngân sách context cho tool

## Một câu
Vẽ đường cong độ chính xác chọn tool (đúng tool, đúng tham số) theo **số tool** (10 đến 500) và **tổng token mô tả**. So sánh ba cách: nạp sẵn toàn bộ, nạp động (chỉ đưa tên tool, mô hình gọi một bước tìm kiếm để lấy schema khi cần), và retrieval tool theo embedding.

## Động lực
- Hai bài năm 2026 (2602.14878, 2602.18914) đã đo **chất lượng** mô tả tool. Ảnh hưởng của **số lượng** tool mới chỉ có phát biểu của một vendor ("hơn khoảng 20 tool thì giảm chất lượng"), chưa thấy kiểm chứng có kiểm soát.
- Các harness hiện nay (kể cả Claude Code) đã dùng cơ chế nạp tool động, nhưng chưa có đánh giá công khai về đánh đổi giữa độ chính xác, độ trễ và token.

## Thiết kế
- **Kho tool:** lấy schema thật từ các MCP server công khai. Thêm tool "gây nhiễu" cùng chức năng để tăng độ khó.
- **Tác vụ:** câu hỏi một bước có đáp án tool và tham số đúng, nên chỉ cần đo **bước chọn tool**. Không cần chạy cả tác vụ, nên chi phí rẻ.
- **Biến số:** số tool × độ dài mô tả (ngắn, chuẩn, dài) × chiến lược nạp × mô hình.
- **Metric:** độ chính xác chọn tool, độ chính xác tham số, token đầu vào, số bước phụ.

## Bước tiếp theo
- [ ] Tra benchmark có sẵn (ví dụ MCP Universe, các benchmark tool retrieval) để dùng lại dữ liệu.
- [ ] Làm thử: 1 mô hình, số tool ∈ {10, 50, 200}.
