---
title: Gap của nén KV cache và speculative decoding
type: gap-analysis
topic: efficient-inference/kv-cache-speculative-decoding
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: nén KV cache và speculative decoding

**Phạm vi đã tra (2026-12-22):** 4 lần web search (eviction đa lượt, speculative decoding đa ngôn ngữ, nén KV cho reasoning model, nén KV đa ngôn ngữ), cộng đối chiếu ID và abstract qua arXiv API và một trang ACL Anthology. Chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping` (Semantic Scholar, arXiv, ACL Anthology).

Trạng thái: **Đã lấp** (có công trình làm trực tiếp) · **Lấp một phần** · **Mở** (chưa thấy trong các nguồn đã tra).

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Eviction theo attention có giữ được chất lượng long-context không? | Đã lấp | H2O 2306.14048, SnapKV 2404.14469, PyramidKV 2406.02069, Ada-KV 2407.11550 |
| Lượng tử hóa KV xuống vài bit | Đã lấp | KIVI 2402.02750, KVQuant 2401.18079 |
| Benchmark so sánh các phương pháp nén KV | Đã lấp | 2407.01527; 2605.18053 (harness thống nhất, bảo vệ biên prompt) |
| Eviction trong hội thoại nhiều lượt và agent | Lấp một phần | EpiCache 2509.17396, SONIC 2601.21927, MEMENTO 2612.10360 (đo độ chính xác tác vụ) |
| Nén KV cho output dài của reasoning model | Lấp một phần | R-KV 2505.24133 |
| Nén KV làm bỏ sót chỉ dẫn, rò system prompt | Lấp một phần | The Pitfalls of KV Cache Compression, ACL 2026 (IFEval, đa chỉ dẫn trong một lượt) |
| Speculative decoding kém hơn ở ngôn ngữ ít tài nguyên | Lấp một phần | 2406.16758, 2510.02128, 2605.30580 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **KV1** | **Nén và lượng tử hóa KV với tiếng Việt.** Eviction (SnapKV, StreamingLLM, có/không bảo vệ biên) và quantized KV (KIVI) trên tác vụ long-context tiếng Việt (QA trên văn bản pháp luật, tin tức dài), so với bản dịch tiếng Anh cùng nội dung. Tách ảnh hưởng của tokenizer (số token mỗi từ tiếng Việt) khỏi ảnh hưởng của ngôn ngữ | KV-CoRE (2602.05929) đo khả năng nén low-rank trên 16 ngôn ngữ, không đo suy giảm tác vụ. Audit đa ngôn ngữ ở NeurIPS 2026 (chưa xác minh) chỉ bàn truy xuất số. Snippet cho thấy PyramidKV tự nêu chỉ thử tiếng Anh. Chưa thấy công trình riêng cho tiếng Việt trong các nguồn đã tra ngày 2026-12-22 (web search "KV cache compression multilingual non-English") | chưa viết |
| **KV2** | **Eviction có giữ được ràng buộc trong agent nhiều lượt không.** Đo tỷ lệ vi phạm quy tắc trong system prompt (ví dụ "không gọi tool X", "chỉ sửa thư mục Y") sau nhiều lượt tool call khi bật eviction, không chỉ đo độ chính xác tác vụ | Pitfalls (ACL 2026) đo đa chỉ dẫn trong một lượt (IFEval). MEMENTO và EpiCache đo độ chính xác. Chưa thấy bài đo vi phạm ràng buộc theo số lượt agent trong các nguồn đã tra ngày 2026-12-22 | chưa viết |
| **KV3** | **Speculative decoding cho tiếng Việt với chi phí thấp.** So draft model nhỏ, draft n-gram, và một EAGLE-3 head huấn luyện thêm trên dữ liệu tiếng Việt. Đo acceptance rate và tốc độ thật trên GPU tiêu dùng | 2605.30580 thử 13 ngôn ngữ (chưa kiểm tra có tiếng Việt không) và không thử draft kiểu EAGLE. Chưa thấy công trình tiếng Việt trong các nguồn đã tra ngày 2026-12-22 | chưa viết |
| KV4 | **Kết hợp eviction và quantized KV dưới cùng một harness.** Bảo vệ biên prompt (2605.18053) còn đúng không khi cache đã lượng tử hóa 2 bit | Chỉ thấy hai nhánh được đánh giá riêng trong các nguồn đã tra. Chưa tra riêng từ khóa "eviction + quantization", cần tra lại trước khi chốt | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| KV1 Tiếng Việt | Trung bình–cao | Thấp (mô hình 3–8B, context 16–32K, Kaggle chạy được) | **Làm trước**, tái dùng harness của 2605.18053 |
| KV2 Ràng buộc trong agent | Cao | Trung bình (cần môi trường agent tự dựng nhiều lượt) | **Hướng chính**, nối với gap H1 của context-harness-engineering |
| KV3 Speculative tiếng Việt | Trung bình | Thấp–trung bình (huấn luyện head nhỏ) | Hợp workshop như VLSP |
| KV4 Eviction × quantization | Trung bình (cần tra lại) | Thấp | Có thể gộp làm một phần của KV1 |
