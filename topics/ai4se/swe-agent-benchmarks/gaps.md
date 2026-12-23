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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, mỗi truy vấn lấy 25 kết quả đầu: (1) "SWE-bench", (2) "SWE-bench contamination", (3) "memorization coding agent benchmark", (4) "SWE-bench Verified tests", (5) "patch correctness", (6) "multilingual SWE-bench", (7) "issue resolution benchmark", (8) "benchmark validity software engineering", (9) "contamination code benchmark", (10) "SWE-bench leakage". Cùng API với venueid ARR: (11) "SWE-bench" (ARR Oct 2026), (12) "code" (ARR Aug 2026). arXiv API, giới hạn ngày nộp 2026-09-15 → 2026-12-23: (13) `abs:"SWE-bench"`, (14) `abs:"SWE-bench" AND (abs:contamination OR abs:memorization OR abs:leakage)`, (15) `abs:"SWE-bench" AND (abs:"weak tests" OR abs:"test adequacy" OR abs:overfit OR abs:"incorrect patches")`, (16) `abs:"issue resolution" AND abs:benchmark`; sau đó đọc abstract và comment qua `id_list` cho từng bài được chọn. Chỉ đọc abstract. Bài đang review **chưa qua bình duyệt**, nên mọi đánh giá dưới đây có thể đổi.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| SB1 Audit validity cho benchmark đa ngôn ngữ và "live" | **Bị đe dọa một phần** | SWEPatchTest (ICLR 2027 submission `so4DHZgiyi`, arXiv 2610.18004); Generated-Test Discrepancy Labels (ARR Aug 2026, `jS81UjcuoC`); Between Spoilers and Guesswork (arXiv 2610.22760); Longtail-SWE (arXiv 2611.10304, chưa thấy venue) | SWEPatchTest phát lại test sinh trên nhiều patch ứng viên và có cả SWE-bench Multilingual, nhưng nó đánh giá **test do agent sinh**, không audit test chính thức của benchmark. Longtail-SWE sửa test chặt/lỏng ngay khi dựng 13 ngôn ngữ "đuôi dài", không audit Multi-SWE-bench hay SWE-rebench. 2610.22760 chỉ ra over-specification do gợi ý trong Multi-SWE-bench. Phần lõi (differential testing và kiểm test quá chặt cho Multi-SWE-bench, SWE-bench-Live, SWE-rebench) vẫn chưa thấy. Bài ARR cảnh báo nhãn "patch sai" từ test sinh có validity thấp (0.218) nếu không có nhánh gold patch; SB1 phải thêm đối chứng này (xem SB6) |
| SB2 Probe nhiễm dữ liệu cho mô hình code mở 7–32B | **Bị đe dọa một phần** | Detecting Functional Memorization in Code LMs (ICLR 2027 submission `oNRr3O4ZbT`); Memorization Diagnostics for Code LLMs (arXiv 2612.26569, chưa thấy venue) | `oNRr3O4ZbT` đo nhớ chức năng trên 4 mô hình mở nhưng với hàm trong dữ liệu train, không phải SWE-bench. 2612.26569 cho thấy pass@1 tụt sau biến đổi không phải bằng chứng trực tiếp của nhớ, nên SB2 cần đối chứng kỹ. Ngoài phạm vi "đang review" nhưng phải đọc trước khi làm SB2: BenchChecker (arXiv 2610.19447, đã đăng USENIX Security 2026) dò repository presence và patch presence với StarCoder-15B, StarCoder2-15B, CodeGen2-16B, và theo abstract lọc mẫu nhiễm trên SWE-bench Verified và Multi-SWE-bench làm resolve rate của đa số LLM giảm hơn 20%. Phần còn mở hẹp lại: probe "đoán file không cần repo" cho mô hình code mở đời mới có ngày cắt dữ liệu biết trước, so Verified với Live/rebench |
| SB3 Can thiệp phản thực tế để gỡ gợi ý lời giải | **Bị đe dọa một phần** | Fails Before Repair Is Not Enough (ICLR 2027 submission `4ip2kwi9SM`); Between Spoilers and Guesswork (arXiv 2610.22760); HackDetect (ICLR 2027 submission `LBOKEpNNaD`) | `4ip2kwi9SM` làm đúng phép can thiệp "giấu lời giải rồi chạy lại" và thấy mô hình nhỏ (1.5B) mất 16.9 điểm, mô hình API gần như không đổi, nhưng chỉ trên 81 task Verilog. 2610.22760 thử nhiều mức đặc tả trên benchmark mức repo. HackDetect so điểm có và không có shortcut. Phần còn lại cho SB3: áp phép can thiệp lên SWE-bench Python và Multi-SWE-bench với mô hình nhỏ, đo theo cỡ mô hình. Kết quả của `4ip2kwi9SM` gợi ý hiệu ứng lớn nhất ở mô hình nhỏ, đúng nhóm SB3 nhắm tới |
| SB4 Tập con nhỏ mà vẫn xếp hạng đúng | **Bị đe dọa một phần** | Pairwise Order Stability on SWE-bench Verified (ICLR 2027 submission `4y2KvP4v7b`); How Much of Agent-Benchmark Progress Is Certifiable? (arXiv 2612.36344); swespoke (ICLR 2027 submission `Bu7ASAijFF`) | `4y2KvP4v7b` thấy tập task rút gọn giữ thứ tự **kém** với các cặp cách nhau dưới 2 điểm, và chọn task theo panel submission cũ chỉ giúp khi panel gần sức với hệ thống đang so. 2612.36344 giới hạn claim "tốt hơn trên repo mới" khi chỉ có 12 repo. Hai bài này làm giảm khả năng thành công của SB4 như đã viết: chỉ nên đặt mục tiêu "giữ thứ tự cho các cặp cách xa", kèm báo cáo khoảng phân giải. swespoke chọn task khó bằng TDI, không nhắm giữ thứ hạng |
| SB5 Chất lượng patch ngoài pass/fail | **Có thể đã bị lấp** (phần hiệu năng và chất lượng code) | SWE-PACE (ARR Oct 2026, `SNVMUScyGl`); arXiv 2610.13563; SWE-Quality (ICLR 2027 submission `Nkw7Oa9S9R`); Same Issues, Different Fixes (arXiv 2612.23351) | Hiệu năng patch có SWE-PACE và 2610.13563; chất lượng code có SWE-Quality và 2612.23351. Phần bảo mật của patch đã có benchmark đang review ở hướng code review (VeilPRBench, xem [ai-code-review/gaps.md](../ai-code-review/gaps.md) và VD2 ở [llm-vulnerability-detection/gaps.md](../llm-vulnerability-detection/gaps.md)) |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **SB6** | **Đối chứng gold patch cho các audit đã công bố.** Chạy lại các nhãn "patch sai" của UTBoost, PatchDiff và cờ "overspecified" của STCG với nhánh đối chứng: test sinh phải qua patch tham chiếu, môi trường phải chạy được, và báo tỷ lệ đổi kết luận | Bài ARR Aug 2026 `jS81UjcuoC` cho thấy, trong harness của họ, bộ lọc chọn ra môi trường chạy được chứ không phải patch đúng, và validity của bundle test chỉ 0.218. Chưa thấy ai áp đối chứng này ngược lại lên các audit cụ thể trên Verified và Pro trong các nguồn đã tra (truy vấn (4), (5), (12), (15)) | ARR Aug 2026 `jS81UjcuoC`; nối SB1 |

Chủ đề chưa có thư mục `ideas/`, nên không có idea nào bị ảnh hưởng trực tiếp. Bảng "Ưu tiên đề xuất" ở trên giữ nguyên; nếu cập nhật ở vòng sau, SB3 nên gộp vào SB1 với thiết kế theo cỡ mô hình, SB4 nên hạ kỳ vọng, SB5 nên bỏ hoặc chỉ giữ phần bảo mật.
