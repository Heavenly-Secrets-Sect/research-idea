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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "KV cache eviction"; (2) "KV cache compression multilingual"; (3) "KV cache multi-turn agent"; (4) "KV cache quantization eviction"; (5) "speculative decoding multilingual"; (6) "speculative decoding draft model"; (7) "KV cache compression instruction following"; (8) "speculative decoding low-resource languages"; (9) "KV cache eviction system prompt constraints"; (10) "KV cache compression non-English"; (11) "draft model acceptance rate languages". Venue `aclweb.org/ACL/ARR/2026/October/Submission`: (12) "speculative decoding"; (13) "KV cache". arXiv API, bài nộp 2026-10-01 → 2026-12-23: (14) `abs:"KV cache" AND (abs:eviction OR abs:compression)`; (15) `abs:"speculative decoding"`; cộng tra `id_list` cho 2612.14376, 2611.39925, 2611.00391. Chỉ đọc abstract. Bài đang review chưa qua bình duyệt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| KV1 Nén và lượng tử hóa KV với tiếng Việt | **Bị đe dọa một phần** | Equal Tokens, Unequal Losses ([57mHZnnuEe](https://openreview.net/forum?id=57mHZnnuEe), ARR Oct 2026) | Bài này làm đúng phần "tách ảnh hưởng tokenizer khỏi ảnh hưởng ngôn ngữ" của KV1: 8 ngôn ngữ song song, 5 mô hình, 5 phương pháp eviction, kết luận phần lớn khoảng cách do tỷ lệ nội dung được giữ, không do từ bị cắt mảnh. Abstract không nói có tiếng Việt và không xét quantized KV (KIVI) hay bảo vệ biên prompt. Phần còn mở: tiếng Việt cụ thể, văn bản pháp luật dài, và quantized KV. Nên dùng "ngân sách theo tỷ lệ input" của bài này làm baseline bắt buộc |
| KV2 Eviction có giữ ràng buộc trong agent nhiều lượt | **Bị đe dọa một phần** | Racer ([E2RMQFGdnQ](https://openreview.net/forum?id=E2RMQFGdnQ)); Rethinking KV Cache Eviction for LLM Agents ([auT3fAnPyw](https://openreview.net/forum?id=auT3fAnPyw)); Correct Now, Broken Later ([qtrn2xTM1F](https://openreview.net/forum?id=qtrn2xTM1F)); Is Cross-Context KV Cache Reuse Always Reliable and Harmless in Agent Execution? ([mcDxn5PZES](https://openreview.net/forum?id=mcDxn5PZES)); AuthorityKV (arXiv 2612.14376, comment ghi đã nhận ở EACL 2027) | Racer và auT3fAnPyw đo trôi quỹ đạo và task success theo lượt; mcDxn5PZES cho thấy dùng lại KV của policy instruction có thể đổi hành động agent dù task vẫn thành công. AuthorityKV (không phải bài đang review) đo đảo thứ bậc system/user trong một lượt và tuân thủ system prompt trên System-IFEval. Chưa thấy bài nào đo **tỷ lệ vi phạm quy tắc system prompt theo số lượt tool call** khi bật eviction. Phần còn mở hẹp lại: cần dùng AuthorityKV và Racer làm baseline |
| KV3 Speculative decoding cho tiếng Việt chi phí thấp | **Vẫn mở** | Không có | Truy vấn (5), (8), (11), (12), (15) chỉ ra bài về cấu trúc cây nháp, draft song song, diffusion drafter, tấn công vào speculative decoding (Mistletoe [BJACmAEfW6](https://openreview.net/forum?id=BJACmAEfW6)); không bài nào trong kết quả xét acceptance rate theo ngôn ngữ |
| KV4 Kết hợp eviction và quantized KV dưới cùng harness | **Có thể đã bị lấp** | RDKV ([Pzd6dgwKKE](https://openreview.net/forum?id=Pzd6dgwKKE)); SOFT-BIT KV ([FThYK1pTZc](https://openreview.net/forum?id=FThYK1pTZc)) | RDKV coi eviction và quantization là hai đầu của một phép phân bổ bit và tối ưu chung; SOFT-BIT KV so trực tiếp chọn token và quantization trong cùng thí nghiệm nhiều lượt. Phần nhỏ còn lại: câu hỏi "bảo vệ biên prompt của 2605.18053 còn đúng khi cache 2 bit" chưa thấy trong abstract hai bài. Không nên làm KV4 thành bài riêng, chỉ còn là ablation trong KV1 |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn gợi ý |
|---|---|---|---|
| KV5 | **Ngân sách theo tỷ lệ nội dung cho cache tạm dừng của agent nhiều lượt và đa ngôn ngữ.** 57mHZnnuEe cho thấy ngân sách cố định theo token phạt ngôn ngữ nhiều token và đề nghị đặt ngân sách theo tỷ lệ input, nhưng chỉ cho tài liệu nén một lần trước câu hỏi. SOFT-BIT KV và Racer đặt ngân sách theo byte hoặc theo token cho trajectory agent, đánh giá bằng tiếng Anh. Câu hỏi: trong agent nhiều lượt bằng tiếng Việt, ngân sách theo token có làm người dùng tiếng Việt chịu thiệt nhiều hơn qua các lượt không, và chia ngân sách theo tỷ lệ có còn sửa được không | Chưa thấy bài nối hai hướng này trong truy vấn (1)–(15) ngày 2026-12-23 | 57mHZnnuEe (ARR Oct 2026), FThYK1pTZc và E2RMQFGdnQ (ICLR 2027 submission) |
