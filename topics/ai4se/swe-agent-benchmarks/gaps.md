---
title: Gap của benchmark cho SWE agent
type: gap-analysis
topic: ai4se/swe-agent-benchmarks
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: benchmark cho SWE agent

**Phạm vi đã tra (2026-12-22):** 11 lần web search và 2 lần mở trang arXiv (2611.31839, 2512.10218), đọc abstract và snippet. Đã tra: SWE-bench gốc, Verified, Multimodal, Multi-SWE-bench, SWE-bench-Live, SWE-rebench, SWE-Bench Pro, SWE-Bench+, UTBoost, PatchDiff, SWE-Bench Illusion, độ bão hòa của Verified năm 2026. Chưa đọc toàn văn bài nào. Mọi gap "mở" dưới đây chỉ có nghĩa là **chưa thấy trong các nguồn đã tra**, cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Lời giải có rò sẵn trong issue không, ảnh hưởng điểm thế nào? | Đã lấp (cho SWE-bench Python) | SWE-Bench+ (2410.06992) |
| Test của SWE-bench có đủ chặt để loại patch sai? | Đã lấp (Lite, Verified) | UTBoost (ACL 2025), PatchDiff (ICSE 2026) |
| Test có quá chặt, đánh trượt patch đúng? | Lấp một phần (Verified, Pro public; dùng LLM judge đóng) | STCG (2611.31839) |
| Mô hình có nhớ SWE-bench Verified không? | Lấp một phần (chỉ mô hình đóng: o3, Claude) | SWE-Bench Illusion (2506.12286), 2512.10218 |
| Benchmark mới liên tục để tránh nhiễm | Đã có | SWE-bench-Live, SWE-rebench, SWE-Bench Pro |
| Mở rộng sang ngôn ngữ khác Python, sang issue có ảnh | Đã có | Multi-SWE-bench, SWE-bench Multimodal |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **SB1** | **Audit validity cho benchmark đa ngôn ngữ và benchmark "live".** Áp lại kiểm tra test yếu (differential testing kiểu PatchDiff/UTBoost) và test quá chặt (kiểu STCG) cho Multi-SWE-bench, SWE-bench-Live, SWE-rebench | Các audit tìm thấy đều làm trên SWE-bench Python (Lite, Verified) và Pro. Chưa thấy audit tương tự cho benchmark đa ngôn ngữ hay benchmark sinh tự động, nơi không có người duyệt từng task | chưa viết |
| **SB2** | **Probe nhiễm dữ liệu cho mô hình code mở 7–32B.** Đo "đoán file không cần repo" và tái tạo verbatim trên Verified so với Live/rebench, cho các mô hình có ngày cắt dữ liệu biết trước | Hai bài đã tra chỉ thử mô hình đóng (o3, Claude). Mô hình mở thì so được theo ngày cắt dữ liệu và theo repo, rẻ vì không cần chạy agent | chưa viết |
| **SB3** | **Ảnh hưởng của leakage lên mô hình nhỏ bằng can thiệp phản thực tế.** Viết lại issue để gỡ gợi ý lời giải (counterfactual issue rewriting), đo điểm giảm bao nhiêu | SWE-Bench+ đo tần suất leakage bằng phân tích patch, chưa thấy bài can thiệp trực tiếp vào issue rồi chạy lại agent trong các nguồn đã tra | chưa viết |
| **SB4** | **Tập con nhỏ mà vẫn xếp hạng đúng cho lab ít GPU.** Chọn vài chục task (IRT hoặc phân cụm) giữ được thứ hạng mô hình, đã loại task lỗi từ SB1 | Đã thấy IRT dùng để tách mô hình và harness (xem chủ đề harness), chưa thấy tập con "rẻ mà hợp lệ" kèm loại task lỗi. Chưa tra riêng từ khóa "tiny benchmark SWE" | chưa viết |
| SB5 | Chất lượng patch ngoài pass/fail (hiệu năng, bảo trì, bảo mật) | Có ít nhất một bài về hiệu năng patch (arXiv 2610.13563, chưa xác minh, chỉ thấy trong kết quả tìm kiếm). Phần bảo mật xem VD2 ở [llm-vulnerability-detection](../llm-vulnerability-detection/gaps.md) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| SB2 Probe nhiễm cho mô hình mở | Trung bình–cao | Thấp (chỉ inference ngắn, không chạy agent, chạy được trên GPU Kaggle với mô hình 7–14B) | **Làm trước**: nhanh có kết quả, nối với TG2 |
| SB1 Audit benchmark đa ngôn ngữ | Cao | Trung bình (cần Docker cho từng ngôn ngữ; dùng patch công khai từ leaderboard, không tự chạy agent) | **Hướng chính** |
| SB3 Gỡ leakage | Trung bình | Trung bình (cần chạy agent lại trên tập nhỏ) | Gộp được vào SB1 |
| SB4 Tập con rẻ | Trung bình | Thấp | Kết quả phụ của SB1, cần tra novelty thêm |
