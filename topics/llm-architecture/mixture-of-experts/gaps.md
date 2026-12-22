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
