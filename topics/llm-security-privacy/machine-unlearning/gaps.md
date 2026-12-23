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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, mỗi truy vấn lấy 25 kết quả đầu: (1) "LLM unlearning", (2) "unlearning relearning", (3) "multilingual unlearning", (4) "unlearning quantization", (5) "unlearning model merging", (6) "unlearning audit", (7) "unlearning steering", (8) "unlearning LoRA fine-tuning recovery", (9) "Vietnamese" (chỉ 4 kết quả, không bài nào về unlearning). Cùng API với venueid `aclweb.org/ACL/ARR/2026/October/Submission`: (10) "unlearning". arXiv API, bài nộp 2026-10-01 → 2026-12-23: (11) `abs:unlearning AND abs:LLM`, (12) `abs:unlearning AND abs:multilingual`, (13) `abs:unlearning AND abs:merging`. Chỉ đọc abstract. Bài liệt kê ở mục "Bài đang review" của [README](README.md). **Chưa qua bình duyệt, đánh giá dưới đây có thể đổi khi bài được sửa hoặc công bố.**

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| MU1 Unlearning PII kiểu Việt Nam, hỏi chéo Việt–Anh | **Bị đe dọa một phần** | Linguistic Loopholes ([uHcgRQTtw5](https://openreview.net/forum?id=uHcgRQTtw5)); How Well Does LLM Unlearning Generalize? ([HXWNgUXeAl](https://openreview.net/forum?id=HXWNgUXeAl)); LATTE ([66NtkqZXik](https://openreview.net/forum?id=66NtkqZXik)); arXiv 2610.21799 (PriLOM @ NeurIPS 2026, đã nhận ở workshop) | Phần "quên ở ngôn ngữ này, hỏi bằng ngôn ngữ khác" nay đã có benchmark tới 174 cặp ngôn ngữ–chữ viết và 18 ngôn ngữ. Theo abstract, ngôn ngữ ít tài nguyên là ngoại lệ không được quên lan sang. Abstract không nêu tiếng Việt, cần mở PDF kiểm tra danh sách. Phần còn mở: hồ sơ PII kiểu Việt (CCCD, địa chỉ, tên có dấu), biến thể không dấu và lỗi gõ Telex như một "dạng truy vấn" |
| MU2 Thao tác hậu kỳ (merging, LoRA tác vụ, GGUF) phục hồi kiến thức | **Bị đe dọa một phần** | MANSU ([bueqgdoyyD](https://openreview.net/forum?id=bueqgdoyyD)); BFRA ([lWNXJFIYXn](https://openreview.net/forum?id=lWNXJFIYXn)); Harness recovery ([wFimNDnUW3](https://openreview.net/forum?id=wFimNDnUW3)) | Nhánh lượng tử hóa đã được hệ thống hóa (MANSU: cập nhật nhỏ hơn ngưỡng NF4 47–828 lần). Phục hồi "không cố ý" qua harness của agent cũng đã có. Truy vấn (5), (8), (13) **không** thấy bài nào về merging với mô hình khác hay gắn LoRA tác vụ sau unlearning. Phần merging và LoRA tác vụ vẫn mở |
| MU3 Bộ kiểm toán chi phí thấp, kết quả dạng kiểm định thống kê | **Bị đe dọa một phần** | Auditing of Unlearning Algorithms ([qNaZE6FrhA](https://openreview.net/forum?id=qNaZE6FrhA)); RUMOR ([viLtzsjimG](https://openreview.net/forum?id=viLtzsjimG)); TRIAGE ([PlCqBcfwkd](https://openreview.net/forum?id=PlCqBcfwkd)); CINDER ([MrbsY6Iy4J](https://openreview.net/forum?id=MrbsY6Iy4J)); RECAP arXiv 2612.27494; Probabilistic attack ([fURGNAZBpx](https://openreview.net/forum?id=fURGNAZBpx)) | Khung kiểm định thống kê đã có (cận dưới zCDP qua MIA; non-inferiority so với mô hình sinh đôi, giao thức đăng ký trước). Bộ tấn công black-box gộp cũng đã có (RECAP: 7 tấn công). Chưa thấy một quy trình gộp cả relearning, lượng tử, steering, hỏi chéo ngôn ngữ, lấy mẫu lặp dưới **ngân sách cố định** cho mô hình 7–8B. MU3 phải định vị lại là "gộp và hiệu chỉnh ngân sách", và phải so với RECAP và CINDER |
| **MU4 (mới)** Ngân sách ngôn ngữ cho tiếng Việt | Vẫn mở | Gợi ra từ Linguistic Loopholes ([uHcgRQTtw5](https://openreview.net/forum?id=uHcgRQTtw5)) và LATTE ([66NtkqZXik](https://openreview.net/forum?id=66NtkqZXik)) | Câu hỏi: khi chỉ quên bằng một vài ngôn ngữ nguồn (COVER), tiếng Việt có nhận được hiệu quả quên không, hay phải có giám sát riêng; độ căn chỉnh biểu diễn Việt–Anh (theo cách đo của LATTE) có dự đoán được không. Rẻ: dùng lại code hai bài nếu được công bố. Phụ thuộc việc tiếng Việt có trong benchmark 174 ngôn ngữ chưa (chưa kiểm tra) |

Bài đã có quyết định, không tính là đang review nhưng nên đọc: SoftRBC, arXiv 2612.10811 (comment ghi AAAI 2027), audit unlearning bằng MIA so với mô hình tham chiếu; TRACE, arXiv 2610.31995 (comment ghi NeurIPS 2026), tấn công tái tạo văn bản không cần dữ liệu.
