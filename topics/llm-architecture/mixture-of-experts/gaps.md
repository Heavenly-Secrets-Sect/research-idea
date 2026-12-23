---
title: Gap của sparse Mixture-of-Experts cho LLM
type: gap-analysis
topic: llm-architecture/mixture-of-experts
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: sparse Mixture-of-Experts cho LLM

**Phạm vi đã tra (2026-12-23):** 9 lần web search (routing đa ngôn ngữ và expert theo ngôn ngữ; pruning và merging expert 2025–2026; pruning expert với ngôn ngữ ít tài nguyên và calibration; expert an toàn và steering; pruning expert làm giảm an toàn; cân bằng tải không loss phụ và chuyên môn hóa; upcycling cho ngôn ngữ ít tài nguyên; routing và pruning cho tiếng Việt trên Qwen3-30B-A3B; lượng tử hóa mixed-precision theo expert). Mở trang arXiv abs của mọi bài có link arXiv trong README. Mở bản HTML arXiv của 2510.04694, 2601.14050, 2610.15578, 2611.07654, 2605.28042, 2509.09660, 2602.08741 để tìm "Vietnamese": không bài nào nhắc. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Fine-grained và shared expert | Đã lấp | DeepSeekMoE 2401.06066, DeepSeek-V3 2412.19437 |
| Cân bằng tải không dùng auxiliary loss | Đã có, dùng ở quy mô lớn | 2408.15664, DeepSeek-V3 |
| Phạm vi cân bằng tải ảnh hưởng chuyên môn hóa theo miền | Đã có (miền, không phải ngôn ngữ) | 2501.11873, 2604.07030 |
| Upcycling dense thành MoE | Đã lấp | 2212.05055, 2410.07524, Drop-Upcycling 2502.19261 |
| Upcycling để thêm ngôn ngữ mới | Đã có nhiều | MoE-LPR 2408.11396, DeltaMoE (ACL 2026, theo kết quả tìm kiếm) |
| Routing theo ngôn ngữ, lớp giữa dùng chung | Đã có (không có tiếng Việt) | 2510.04694, 2601.14050, 2605.29714, 2610.20247 |
| Pruning hơn merging cho tác vụ sinh | Đã có | REAP 2510.13999, 2611.12240 |
| Calibration tiếng Anh khi pruning expert có hại ngôn ngữ khác không | Lấp một phần, còn mâu thuẫn | 2611.07654 (tiếng Litva: có hại nặng), 2610.15578 (7 ngôn ngữ nhiều tài nguyên: chuyển tốt), 2605.28042 |
| Expert an toàn, tấn công bằng tắt expert | Đã có (tiếng Anh) | SteerMoE 2509.09660, SAFEx 2506.17368, L3 2602.08741, GateBreaker 2512.21008, 2606.04160 |
| Lượng tử hóa thấp bit cho expert | Đã có | MoQE 2310.02410, MxMoE 2505.05799 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **MOE1** | **Pruning expert cho tiếng Việt, và một chỉ số dự báo thiệt hại trước khi pruning.** Làm lại giao thức 2611.07654 cho tiếng Việt (và 1–2 ngôn ngữ Đông Nam Á khác) trên Qwen3-30B-A3B, OLMoE-1B-7B. Kiểm tra độ tập trung routing ở lớp cuối (tỷ lệ lượt chọn rơi vào top-8 expert) có dự báo được mức hỏng khi calibration tiếng Anh không, qua nhiều ngôn ngữ | 2611.07654 và 2610.15578 cho kết luận ngược nhau, và độ tập trung routing là giải thích ứng viên của 2611.07654 nhưng mới thử trên một ngôn ngữ đích. Không bài nào trong các bài đã mở HTML nhắc tiếng Việt (kiểm tra 2026-12-23). Search 2026-12-23 "Vietnamese mixture-of-experts routing expert specialization pruning Qwen3-30B-A3B Vietnamese" không ra kết quả cho tiếng Việt | chưa viết |
| **MOE2** | **Nén MoE có xóa expert an toàn không.** Đo tỷ lệ từ chối và attack success sau khi REAP hay merging bỏ 25–50% expert với calibration chuẩn (C4, code), so với vị trí expert an toàn do SAFEx hay L3 xác định. Thêm bản prompt độc hại tiếng Việt để xem expert an toàn có trùng giữa hai ngôn ngữ không | Các bài an toàn (SAFEx, L3, GateBreaker) là tấn công cố ý tắt expert. Các bài nén (REAP, 2611.12240) đo chất lượng, không đo an toàn. 2403.15447 thấy pruning làm giảm trustworthiness ở mô hình dense, chưa thấy cho pruning expert. Search 2026-12-23 "MoE expert pruning safety alignment degradation refusal after pruning experts compression safety" chỉ ra các bài tấn công, không ra bài đo nén. 2606.04160 cho thấy từ chối không chỉ nằm ở routing, nên kết quả có thể âm, vẫn đáng báo cáo | chưa viết |
| **MOE3** | **Phạm vi cân bằng tải và chuyên môn hóa theo ngôn ngữ.** Tiền huấn luyện MoE nhỏ (khoảng 100M–1B tham số kích hoạt) trên dữ liệu Anh–Việt lệch tỷ lệ, so auxiliary loss micro-batch, global batch, và bias không loss phụ. Đo mức chuyên môn hóa theo ngôn ngữ và loss của tiếng Việt | 2501.11873 và 2604.07030 đo chuyên môn hóa theo miền (code, toán), không theo ngôn ngữ. 2610.20247 xét số expert và độ phủ ngôn ngữ nhưng abstract không nói về cách cân bằng tải. Search 2026-12-23 "auxiliary-loss-free load balancing expert specialization analysis language domain MoE 2025 2026" không ra bài nào về ngôn ngữ | chưa viết |
| **MOE4** | **Lượng tử hóa mixed-precision theo expert bỏ rơi expert của ngôn ngữ ít tài nguyên.** MxMoE và các bài cùng hướng gán bit theo tần suất kích hoạt. Nếu tần suất đo trên calibration tiếng Anh, expert riêng của tiếng Việt (ít kích hoạt với tiếng Anh) sẽ bị gán ít bit. Kiểm tra và thử gán bit theo tần suất đa ngôn ngữ | 2601.14050 cho thấy ngôn ngữ ít tài nguyên dựa vào expert riêng. 2611.07654 cho thấy calibration tiếng Anh xóa đúng các expert này khi pruning. Chưa thấy bài nối hiện tượng này với lượng tử hóa mixed-precision. Search 2026-12-23 "MoE quantization mixed-precision experts low-bit expert quantization multilingual effect 2025 2026 arXiv" chỉ ra MoQE (2023, dịch máy, không theo expert ngôn ngữ) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| MOE1 Pruning expert cho tiếng Việt và chỉ số dự báo | Trung bình (phần tiếng Việt) đến cao (phần chỉ số dự báo) | Thấp: REAP là one-shot, Qwen3-30B-A3B chạy trên 1–2 GPU 80GB | **Làm trước**. Kết quả nhanh, dùng lại thước đo cho MOE2 và MOE4 |
| MOE2 Nén có xóa expert an toàn | Cao | Thấp: chỉ inference và pruning one-shot | **Hướng chính**. Cần bộ prompt độc hại tiếng Việt, dùng chung với QT4 của llm-quantization |
| MOE3 Cân bằng tải và chuyên môn hóa ngôn ngữ | Trung bình–cao | Trung bình–cao: phải tiền huấn luyện nhiều MoE nhỏ, ước lượng vài ngày trên 8 GPU (chưa tính kỹ) | Để sau, khi có ngân sách GPU |
| MOE4 Mixed-precision theo expert và ngôn ngữ | Trung bình–cao | Thấp | Gộp được với MOE1 vì cùng thống kê routing theo ngôn ngữ |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "mixture of experts multilingual routing"; (2) "expert pruning"; (3) "mixture of experts quantization"; (4) "mixture of experts safety"; (5) "load balancing mixture of experts"; (6) "expert pruning calibration language"; (7) "MoE expert pruning safety refusal"; (8) "mixed-precision expert quantization"; (9) "expert specialization language pretraining". Venue ARR October 2026: (10) "mixture of experts multilingual"; (11) "quantization multilingual". arXiv API (bài nộp 2026-10-01 → 2026-12-23) cho MoE bị giới hạn tần suất (HTTP 429) trong phiên này, nên mục này dựa chủ yếu vào OpenReview. Chỉ đọc abstract. Bài đang review chưa qua bình duyệt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| MOE1 Pruning expert cho tiếng Việt và chỉ số dự báo thiệt hại | **Bị đe dọa một phần** | Lost in Pruning ([dF8gEbm15s](https://openreview.net/forum?id=dF8gEbm15s)); CoRoute ([oXjuObHUyZ](https://openreview.net/forum?id=oXjuObHUyZ), ARR) | dF8gEbm15s đã xác lập hiện tượng ở quy mô lớn hơn 2611.07654: sáu kiến trúc, tiếng Hàn, Nhật, Pháp, quy cho độ phủ calibration, kèm cách phục hồi COER tổng quát sang năm ngôn ngữ. Abstract không nêu tiếng Việt và không dùng độ tập trung routing ở lớp cuối làm chỉ số dự báo. Phần "làm lại cho tiếng Việt" gần như mất novelty; phần còn đáng làm là chỉ số dự báo trước khi pruning, và COER phải là baseline |
| MOE2 Nén MoE có xóa expert an toàn không | **Có thể đã bị lấp** (phần tiếng Anh) | Unmasking the Hidden Bias, Fairness, and Safety Costs ([DR0qHuYqlL](https://openreview.net/forum?id=DR0qHuYqlL)); Endpoint-Sensitive Causal Audits of MoE Safety ([WKAeqAv0JU](https://openreview.net/forum?id=WKAeqAv0JU)) | DR0qHuYqlL đo đúng câu hỏi MOE2 với pruning, merging, quantization và calibration mix trên ba kiến trúc, và chỉ ra 3/6.144 expert đủ đổi một lần từ chối. WKAeqAv0JU cảnh báo kết luận an toàn đổi theo điểm cuối được chấm (prefix hay câu trả lời đầy đủ). Phần còn mở: prompt độc hại tiếng Việt và câu hỏi expert an toàn có trùng giữa hai ngôn ngữ không |
| MOE3 Cân bằng tải và chuyên môn hóa theo ngôn ngữ | **Bị đe dọa một phần** | Overcoming Data Imbalances with Expert Selection Biases ([pumF7wMBsx](https://openreview.net/forum?id=pumF7wMBsx)); The Myth of Expert Specialization ([ujzMfQhwLV](https://openreview.net/forum?id=ujzMfQhwLV)); Scaling Multilingual MoE ([pOVIBLeBOP](https://openreview.net/forum?id=pOVIBLeBOP), ARR) | pumF7wMBsx tiền huấn luyện MoE với dữ liệu lệch có ngôn ngữ ít tài nguyên và can thiệp bằng bias chọn expert; ujzMfQhwLV có kết quả lý thuyết về load-balancing loss và chuyên môn hóa. Chưa thấy bài so các cách cân bằng tải (micro-batch, global batch, bias không loss phụ) theo mức chuyên môn hóa ngôn ngữ. Phần còn mở hẹp lại; pumF7wMBsx là baseline can thiệp |
| MOE4 Mixed-precision theo expert bỏ rơi expert của ngôn ngữ ít tài nguyên | **Bị đe dọa một phần** | HeteroQuant ([A9scGpnqv6](https://openreview.net/forum?id=A9scGpnqv6)); Owen-MoE ([Hyo9CqELcu](https://openreview.net/forum?id=Hyo9CqELcu)); RTAQ ([edcnWg2WAV](https://openreview.net/forum?id=edcnWg2WAV)) | HeteroQuant xử lý đúng cơ chế "expert ít được hiệu chỉnh" bằng pool calibration đa miền, nhưng theo miền, không theo ngôn ngữ. Owen-MoE (Qwen3-30B-A3B, 2.75–2.125 bit, hơn Router-norm 3.57–7.02 điểm) và RTAQ chọn expert giữ bit cao theo tiêu chí khác. Chưa abstract nào đo tác động lên ngôn ngữ ít tài nguyên |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn gợi ý |
|---|---|---|---|
| MOE5 | **Thích nghi ngôn ngữ bằng expert rồi nén: hai bước có phá nhau không.** Route First, Tune Later chỉ cập nhật các expert hay kích hoạt với ngôn ngữ đích; RA-MoE căn routing ngôn ngữ đích theo tiếng Anh. Sau đó người dùng thường pruning hoặc lượng tử hóa với calibration tiếng Anh, đúng chỗ Lost in Pruning thấy hỏng ngôn ngữ. Câu hỏi: expert vừa được tune cho tiếng Việt có bị pruning hoặc gán ít bit ưu tiên không, và căn routing kiểu RA-MoE có làm mô hình bền hơn khi nén không | Các bài thích nghi không đo nén, các bài nén không xét mô hình vừa thích nghi ngôn ngữ (truy vấn (1)–(11), 2026-12-23) | PC9eCJzyoR (ARR), A5n8QnKTzi, dF8gEbm15s (ICLR 2027 submission) |
