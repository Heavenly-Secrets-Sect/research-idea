---
title: Gap của machine unlearning cho LLM
type: gap-analysis
topic: llm-security-privacy/machine-unlearning
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: machine unlearning cho LLM

**Phạm vi đã tra (2026-12-22):** 2 lần web search (unlearning đa ngôn ngữ và relearning 2026; unlearning và GDPR, kiểm chứng tuân thủ), cộng đối chiếu ID và abstract qua arXiv API (gồm các bài nền tảng TOFU, WMDP, MUSE, relearning, quantization). Chưa đọc toàn văn bài nào, chưa kiểm tra danh sách ngôn ngữ của μ²-Bench và Knowledge Beyond Language. Mọi gap "mở" cần tra lại ở bước `scoping`.

Trạng thái: **Đã lấp** · **Lấp một phần** · **Mở** (chưa thấy trong các nguồn đã tra).

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Benchmark unlearning cho LLM | Đã lấp | TOFU 2401.06121, WMDP 2403.03218, MUSE 2407.06460, OpenUnlearning 2506.12618 |
| Kiến thức đã quên có quay lại qua relearning, lượng tử hóa, tấn công đối kháng không? | Đã lấp (có) | 2406.13356, 2410.16454, 2409.18025, 2402.16835 |
| Làm unlearning bền hơn trước relearning | Lấp một phần | Distillation Robustifies Unlearning 2506.06278 |
| Unlearning chuyển giữa các ngôn ngữ, đảo ngược bằng steering | Lấp một phần | 2606.03291 (5 ngôn ngữ), 2601.05641, 2601.06675, CLLPU 2609.05976 (10 ngôn ngữ), μ²-Bench 2609.20945, 2605.14404 |
| Khoảng cách giữa unlearning và yêu cầu pháp lý | Lấp một phần | 2412.06966, 2602.14553, 2508.12220, 2606.05946 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **MU1** | **Unlearning dữ liệu cá nhân kiểu Việt Nam.** TOFU-style với hồ sơ hư cấu người Việt (họ tên, CCCD, địa chỉ, số điện thoại giả). Quên bằng tiếng Việt rồi hỏi bằng tiếng Anh và ngược lại; thử steering kiểu 2606.03291 để phục hồi | Các benchmark đa ngôn ngữ đã tra không nêu tiếng Việt trong abstract (chưa kiểm tra danh sách đầy đủ). PII đặc thù Việt Nam và tách dấu, tokenizer chưa thấy được xét trong các nguồn đã tra ngày 2026-12-22 (web search "LLM unlearning 2026 relearning robustness benchmark multilingual unlearning") | chưa viết |
| **MU2** | **Thao tác hậu kỳ phổ biến có phục hồi kiến thức đã quên không.** Sau unlearning, người dùng thường gộp mô hình (merging), gắn LoRA tác vụ, hoặc lượng tử hóa GGUF. Đo phục hồi kiến thức dưới các thao tác "vô tình" này, không phải tấn công cố ý | Relearning (2406.13356) dùng fine-tune có chủ đích; quantization (2410.16454) đã xét. Chưa thấy bài xét merging với mô hình khác trong các nguồn đã tra ngày 2026-12-22, nhưng chưa tra riêng từ khóa "unlearning model merging", cần tra lại | chưa viết |
| **MU3** | **Bộ kiểm toán unlearning chi phí thấp cho tuân thủ.** Gom relearning, lượng tử hóa, steering, hỏi chéo ngôn ngữ thành một quy trình kiểm toán có ngân sách cố định, báo cáo kết quả theo dạng kiểm định thống kê như 2602.14553 đề xuất | 2602.14553 đưa khung lý thuyết kiểm toán; các bài tính bền đưa từng phép thử riêng. Chưa thấy quy trình gộp, chạy được trên mô hình 7–8B, trong các nguồn đã tra ngày 2026-12-22 | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| MU1 Unlearning tiếng Việt | Trung bình–cao | Thấp (dữ liệu tổng hợp, mô hình 7–8B, LoRA) | **Làm trước**, hợp VLSP; phải kiểm tra danh sách ngôn ngữ của μ²-Bench trước |
| MU3 Bộ kiểm toán | Trung bình–cao | Thấp–trung bình | **Hướng chính**, dùng MU1 làm dữ liệu thử; nối với phần pháp lý |
| MU2 Thao tác hậu kỳ | Trung bình (cần tra lại) | Thấp | Gộp vào MU3 như một nhóm phép thử |
