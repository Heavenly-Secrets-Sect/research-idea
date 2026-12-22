---
title: Gap của context engineering và harness engineering
type: gap-analysis
topic: llm-agents/context-harness-engineering
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: context engineering và harness engineering

**Phạm vi đã tra (2026-12-22):** 5 lần web search, đọc abstract và snippet. Chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Harness có ảnh hưởng lớn tới điểm benchmark khi giữ nguyên mô hình không? | Đã lấp | 2606.20683, 2611.41619, 2610.24206, 2601.11100 |
| File AGENTS.md có giúp tỷ lệ thành công không (đo trung bình)? | Đã lấp | Gloaguen et al., ICLR 2026 (2602.11988) |
| Chất lượng mô tả tool MCP ảnh hưởng việc chọn tool | Đã lấp | 2602.14878, 2602.18914 |
| So sánh các chiến lược compaction theo tỷ lệ thành công | Lấp một phần | 2508.21433, 2606.23525, 2610.02404, 2611.38421 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **H1** | **Compaction có giữ được ràng buộc không.** Sau khi nén lịch sử, agent có còn nhớ quy tắc cứng ("không push", "chỉ sửa thư mục X"), quyết định đã chốt, và dữ liệu nhạy cảm cần quên không? | Các bài về compaction đo tỷ lệ hoàn thành tác vụ, chưa thấy bài đo **vi phạm ràng buộc** và **PII còn sót trong bản tóm tắt** | [01](ideas/01-compaction-constraint-retention.md) |
| **H2** | **Thành phần nào trong file hướng dẫn có ích, với loại tác vụ nào.** Tách nội dung theo loại (lệnh build/test, quy tắc cứng, kiến trúc, quy ước style) và đo cả mức **tuân thủ quy tắc**, không chỉ tỷ lệ thành công | Gloaguen et al. đánh giá file như một khối, trên issue Python. Chưa thấy ablation theo loại nội dung, trên repo nghiên cứu hay repo không phải code | [02](ideas/02-instruction-file-content-ablation.md) |
| **H3** | **Ablation có kiểm soát từng thành phần harness trên mô hình mở cỡ nhỏ (7–32B).** Planning/todo, subagent, compaction, bộ tool, vòng kiểm tra (test, lint) | Các nghiên cứu tách năng lực mô hình và harness dùng lượt chạy công khai (harness là hộp đen). SWE-Bench Pro V2 gợi ý harness quan trọng nhất ở mô hình yếu, nhưng chưa thấy ablation giai thừa (factorial) từng thành phần ở nhóm mô hình này | [03](ideas/03-harness-component-ablation-small-models.md) |
| **H4** | **Ngân sách context cho tool.** Đường cong độ chính xác chọn tool theo số tool và tổng độ dài mô tả. So nạp sẵn toàn bộ với nạp động (deferred loading, tìm tool khi cần) | Con số "khoảng 20 tool" chỉ là phát biểu của một vendor. Chưa thấy nghiên cứu có kiểm soát | [04](ideas/04-tool-context-budget.md) |
| **H5** | **Context engineering khi người dùng không viết tiếng Anh.** Viết file hướng dẫn và prompt bằng tiếng Việt hay tiếng Anh; chi phí token; mức tuân thủ quy tắc | Chưa thấy công trình. Hợp với thế mạnh của nhóm | [05](ideas/05-vietnamese-context-engineering.md) |
| H6 | Harness như một lớp phòng thủ privacy và security (gắn nhãn nguồn gốc cho context, hook lọc tham số tool) | Giao với rag-privacy G2. Ghi ở idea 02 của rag-privacy | (xem rag-privacy) |

## Ưu tiên đề xuất

| Idea | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| 01 Compaction giữ ràng buộc | Cao | Thấp–trung bình (môi trường tổng hợp, mô hình mở) | **Hướng chính**, nối được với rag-privacy |
| 04 Ngân sách tool | Trung bình–cao | Thấp (chỉ đo bước chọn tool, không cần chạy cả tác vụ) | **Làm trước**: nhanh có kết quả |
| 02 Ablation file hướng dẫn | Trung bình | Trung bình | Phải định vị rõ so với Gloaguen et al. |
| 03 Ablation harness | Trung bình | Cao (nhiều cấu hình × nhiều tác vụ agent) | Thu nhỏ: một benchmark nhỏ, 2 mô hình |
| 05 Tiếng Việt | Trung bình | Thấp | Hợp workshop, có thể gộp vào 02 |
