---
title: Gap của code review tự động bằng LLM
type: gap-analysis
topic: ai4se/ai-code-review
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: code review tự động bằng LLM

**Phạm vi đã tra (2026-12-22):** 6 lần web search và 4 lần mở trang arXiv (2604.03196, 2603.15911, 2601.01129, 2203.09095), đọc abstract và snippet. Đã tra: nghiên cứu triển khai công nghiệp, benchmark sinh comment review, AutoCommenter, LLaMA-Reviewer, CodeReviewer, chất lượng dữ liệu review, nghiên cứu bot review trên GitHub năm 2026. Chưa tra riêng DeepCRCEval và các bài về metric đánh giá comment (tìm kiếm không ra kết quả). Chưa đọc toàn văn bài nào. Mọi gap "mở" chỉ có nghĩa là **chưa thấy trong các nguồn đã tra**.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Fine-tune LLM cho các tác vụ review | Đã lấp | LLaMA-Reviewer (ISSRE 2023) |
| Dữ liệu comment review có nhiễu, lọc bằng LLM | Đã lấp | Too Noisy To Learn (MSR 2025) |
| Benchmark review có ngữ cảnh repo | Đã lấp, nhiều bài | CodeFuse-CR-Bench, ContextCRBench, AACR-Bench |
| Triển khai công nghiệp và mức chấp nhận | Đã lấp (tự báo cáo, bối cảnh riêng) | AutoCommenter, RevMate, BitsAI-CR, RovoDev, 2412.18531 |
| Comment của bot AI trên GitHub có dẫn tới sửa code, ảnh hưởng merge | Đã lấp | 2508.18771, 2604.03196, 2603.15911 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **CR1** | **Kiểm định metric đánh giá comment bằng tín hiệu thật.** BLEU, LLM-as-judge và các thang chấm có tương quan với việc comment thật sự được áp dụng (code đổi theo) trên GitHub không? | Benchmark đã tra dùng nhãn tham chiếu hoặc LLM judge; các nghiên cứu GitHub có nhãn áp dụng nhưng không dùng để kiểm metric. Chưa thấy bài nối hai bên trong các nguồn đã tra | chưa viết |
| **CR2** | **Dự đoán comment AI nào sẽ được áp dụng, để lọc nhiễu trước khi đăng.** Huấn luyện bộ lọc nhỏ (classifier hoặc mô hình mở 7B) trên nhãn áp dụng/không áp dụng từ dữ liệu GitHub công khai | 2604.03196 cho thấy 12/13 CRA có signal dưới 60%; BitsAI-CR có bộ lọc nội bộ. Chưa thấy bộ lọc mở, huấn luyện trên dữ liệu công khai, đánh giá chéo nhiều CRA | chưa viết |
| **CR3** | **Mô hình mở 7–32B có đủ cho review mức repo không, và ngữ cảnh nào đáng đưa vào.** Ablation loại ngữ cảnh (diff, file đầy đủ, callee, lịch sử PR) trên CodeFuse-CR-Bench hoặc AACR-Bench | Các benchmark báo kết quả chủ yếu cho mô hình đóng lớn. Chưa thấy ablation ngữ cảnh có kiểm soát cho mô hình mở nhỏ | chưa viết |
| CR4 | Vòng AI viết PR, AI review: lỗi nào lọt qua cả hai | Đã có kết quả bước đầu (ESEM 2026 emerging results, Selvanayagam & Ghaleb, chưa xác minh) và 2605.22534 (chưa xác minh); còn sớm để kết luận là mở | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| CR2 Bộ lọc comment có thể được áp dụng | Cao | Thấp (dữ liệu GitHub công khai, mô hình nhỏ, GPU Kaggle đủ) | **Hướng chính** |
| CR1 Kiểm định metric bằng tín hiệu thật | Cao | Thấp (không cần huấn luyện) | **Làm trước**, tạo nhãn dùng lại cho CR2; nối với llm-as-judge |
| CR3 Ablation ngữ cảnh cho mô hình mở | Trung bình | Trung bình | Thu nhỏ: một benchmark, 2 mô hình |
| CR4 Vòng AI–AI | Trung bình | Trung bình | Tra novelty thêm trước khi làm |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "code review", (2) "review comment", (3) "pull request", (4) "code review agent", (5) "code review benchmark". ARR: (6) "code review" (ARR Oct 2026), (7) "code" (ARR Aug 2026). arXiv API, ngày nộp 2026-09-15 → 2026-12-23: (8) `abs:"code review" AND (abs:LLM OR abs:agent)`; rồi đọc abstract và comment qua `id_list`. Chỉ đọc abstract. Bài đang review **chưa qua bình duyệt**.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| CR1 Kiểm định metric bằng tín hiệu "comment được áp dụng" | **Bị đe dọa một phần** | CodeReviewBench (arXiv 2611.26942); Lego-Review (ICLR 2027 submission `NHIvVFCBol`); CRJudgeBench (`Hup0UbFaBL`) | CodeReviewBench lấy chính hành vi developer (làm theo hay bỏ qua) làm nhãn ở quy mô 500K+ PR và đối chiếu với benchmark offline về thứ hạng precision. Lego-Review gắn nhãn supported/opposed từ lịch sử PR. Cả hai dùng tín hiệu thật làm **nhãn**, nhưng theo abstract chưa thấy bài nào đo trực tiếp tương quan giữa BLEU, LLM-as-judge, thang chấm và tín hiệu áp dụng trên cùng một tập. Phần lõi của CR1 còn, nhưng giờ có sẵn dữ liệu để làm rẻ hơn |
| CR2 Bộ lọc dự đoán comment nào được áp dụng | **Có thể đã bị lấp** | Actionability prediction (arXiv 2612.24188, comment ghi đã nhận ở ICSE 2027 SEIP, **không còn ở giai đoạn review**); CRJudgeBench (`Hup0UbFaBL`); Lego-Review (`NHIvVFCBol`) | 2612.24188 huấn luyện mô hình dự đoán actionability trên comment mã nguồn mở và nội bộ, so với LLM zero-shot, và dựng "quality gateway" lọc comment. CRJudgeBench huấn luyện judge mở để loại comment sai kỹ thuật. Phần còn lại hẹp: bộ lọc mở, đánh giá chéo nhiều CRA (công cụ review khác nhau) trên dữ liệu công khai, có thể dùng CodeReviewBench |
| CR3 Mô hình mở 7–32B cho review mức repo, ngữ cảnh nào đáng đưa | **Bị đe dọa một phần** | FineCR (arXiv 2612.01019; Qwen3-Coder-30B-A3B, Qwen3.5-9B); Diffs Are Cheap, Show Me the Trajectory (arXiv 2611.31316); RAVEN (arXiv 2612.34761); Lego-Review (`NHIvVFCBol`) | FineCR báo số cho mô hình mở nhỏ; 2611.31316 làm ablation "diff-only vs trajectory"; RAVEN thêm tri thức review cũ. Chưa thấy ablation có kiểm soát theo **loại ngữ cảnh** (diff, file đầy đủ, callee, lịch sử PR) cho mô hình mở nhỏ. CR3 còn mở ở dạng hẹp |
| CR4 Vòng AI viết PR, AI review | **Bị đe dọa một phần** | VeilPRBench (`tNc8k7gBu3`); SecPRBench (ARR Oct 2026, `ptaHLP7CrH`); review-history suppression (ARR Oct 2026, `5nJbXAdTrm`); ten-week deployment (`mwHX94yqFf`); Two Asymmetries of LLM Self-Review (`MN8GotJuVL`) | Nhiều bài đang review đã đo các mặt của vòng AI–AI: reviewer chặn được bao nhiêu PR nguy hiểm, lịch sử review che lỗi cũ, tự review có nhiều false positive hơn (`MN8GotJuVL` làm trên báo cáo kỹ thuật, không phải code). CR4 không còn là gap rộng; nếu làm, nên chọn một câu hỏi cụ thể chưa thấy, ví dụ cùng họ mô hình viết và review code thì lỗi nào lọt (nối TG6 ở [llm-test-generation](../llm-test-generation/gaps.md)) |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **CR5** | **Reviewer có nhận ra test trong PR không kiểm đúng hành vi?** Dựng bộ PR có test "pass nhưng yếu" bằng mutation (mutant sống sót khi test PR vẫn pass), đo agent review có comment về độ đủ của test không, và comment đó có chỉ đúng mutant không | FineCR thấy mô hình hay đòi thêm test nhưng hiếm khi nhận ra test hiện có không kiểm đúng hành vi. TestSuiteBench và "Covered Is Not Checked" (arXiv 2610.33708) cung cấp cách đo test yếu bằng mutant. Chưa thấy benchmark review nhắm riêng độ đủ của test trong các nguồn đã tra (truy vấn (1), (5), (8)) | arXiv 2612.01019; ICLR 2027 submission `OFDY4zCy5b`; nối [llm-test-generation](../llm-test-generation/gaps.md) |

Chủ đề chưa có thư mục `ideas/`. Bảng "Ưu tiên đề xuất" giữ nguyên; nếu cập nhật ở vòng sau thì CR2 không còn là "Hướng chính" (đã có bài được nhận ở ICSE 2027 SEIP và nhiều submission), CR1 nên dùng dữ liệu CodeReviewBench thay vì tự gán nhãn.
