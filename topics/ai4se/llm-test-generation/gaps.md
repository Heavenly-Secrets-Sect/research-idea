---
title: Gap của sinh unit test bằng LLM
type: gap-analysis
topic: ai4se/llm-test-generation
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: sinh unit test bằng LLM

**Phạm vi đã tra (2026-12-22):** 9 lần web search, đọc abstract và snippet. Đã tra: CodaMosa, TestPilot, ChatUniTest, CoverUp, TestGen-LLM, ACH, TestGenEval, SWT-bench và nhóm Otter, nghiên cứu về oracle, nghiên cứu coverage vs mutation score. Chưa đọc toàn văn bài nào. Mọi gap "mở" chỉ có nghĩa là **chưa thấy trong các nguồn đã tra**.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| LLM có giúp search-based test generation vượt chững coverage? | Đã lấp | CodaMosa (ICSE 2023) |
| Vòng generate–run–repair có tăng coverage? | Đã lấp | TestPilot, ChatUniTest, CoverUp |
| Triển khai công nghiệp với bộ lọc tự động | Đã lấp | TestGen-LLM (FSE 2024), ACH (FSE Companion 2025) |
| Coverage cao không kéo theo mutation score cao | Đã lấp (nhiều bằng chứng) | TestGenEval, MutGen (2506.02954), 2407.00225 |
| LLM sinh oracle, đo trên bug thật | Lấp một phần | TOGLL, 2601.05542 (GHRB) |
| Agent viết test tái hiện issue | Đã lấp, đang đua leaderboard | SWT-Bench, Otter, e-Otter++ |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **TG1** | **Oracle "đóng băng lỗi" (regression oracle bias).** Khi sinh test từ code đang có lỗi, bao nhiêu assertion khẳng định hành vi sai? Đặc tả (docstring, issue) có giảm tỷ lệ này không? | Nghiên cứu oracle đã tra đo khả năng phát hiện bug nói chung. Chưa thấy bài đo riêng tỷ lệ assertion "khóa" hành vi lỗi trên bug sau ngày cắt dữ liệu, với mô hình mở | chưa viết |
| **TG2** | **Nhiễm dữ liệu trong benchmark sinh test.** TestGenEval dựng trên repo của SWE-bench, nơi đã có dấu hiệu mô hình nhớ (xem SB2). Điểm sinh test có bị thổi phồng không? | Chưa thấy bài so điểm sinh test giữa repo SWE-bench và repo mới (SWE-rebench, Live) trong các nguồn đã tra | chưa viết |
| **TG3** | **Agent viết test tái hiện issue bằng mô hình mở 7–32B.** Các hệ thống đứng đầu SWT-bench chủ yếu dùng mô hình đóng; mô hình mở nhỏ đạt bao nhiêu, lỗi ở bước nào (định vị, dựng môi trường, viết assertion)? | Chưa thấy phân tích lỗi theo bước cho mô hình mở nhỏ trên SWT-bench trong các nguồn đã tra | chưa viết |
| **TG4** | **Tái lập hướng mutation-guided của ACH trên dữ liệu mở.** Phát hiện equivalent mutant và sinh test giết mutant với mô hình mở trên Defects4J hoặc repo Python | ACH chạy trên code nội bộ và (theo một bản render của alphaXiv, chưa xác minh) dùng Llama 3.1 70B. Chưa thấy bản tái lập công khai | chưa viết |
| TG5 | Mutation score làm reward khi RL cho mô hình sinh test | Chưa tra kỹ hướng này; cần tra ở bước `scoping` trước khi kết luận | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| TG1 Oracle đóng băng lỗi | Cao | Thấp (sinh test một lượt, chạy trên cặp buggy/fixed có sẵn) | **Hướng chính** |
| TG2 Nhiễm benchmark sinh test | Trung bình–cao | Thấp | **Làm trước**, gộp chung pipeline với SB2 |
| TG3 SWT-bench với mô hình mở | Trung bình | Trung bình (cần Docker, chạy agent trên SWT-bench Lite) | Thu nhỏ: 1–2 mô hình, tập Lite |
| TG4 Tái lập ACH | Trung bình | Trung bình | Phù hợp luận văn |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "unit test generation", (2) "test oracle", (3) "mutation testing", (4) "test generation reinforcement learning", (5) "reproduction test issue", (6) "unit test LLM", (7) "test case generation", (8) "SWE-bench Verified tests", (9) "contamination code benchmark". ARR: (10) "test generation" (ARR Oct 2026), (11) "code" (ARR Aug 2026). arXiv API, ngày nộp 2026-09-15 → 2026-12-23: (12) `abs:"unit test generation"`, (13) `abs:"test generation" AND abs:LLM`, (14) `abs:"test oracle" OR (abs:"mutation testing" AND abs:LLM)`; rồi đọc abstract và comment qua `id_list`. Chỉ đọc abstract. Bài đang review **chưa qua bình duyệt**.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| TG1 Oracle "đóng băng lỗi" | **Có thể đã bị lấp** (câu hỏi lõi) | On the Risks of using LLM-Generated Tests for Regression Testing (arXiv 2610.11835, chưa thấy venue); TestSuiteBench (ICLR 2027 submission `OFDY4zCy5b`) | 2610.11835 đo đúng tỷ lệ test "fault-enforcing" (8%–17%) trên 145 PR thật và theo dõi chúng qua lịch sử commit. Phần TG1 chưa thấy làm: (a) đặc tả (docstring, issue) có giảm tỷ lệ này không, (b) so theo mô hình mở và bug sau ngày cắt dữ liệu. Nếu giữ TG1 thì phải đổi trọng tâm sang (a) và dùng 2610.11835 làm baseline. Theo abstract, TestSuiteBench sinh test từ đặc tả chứ không từ code, nên là điểm so sánh tự nhiên cho (a) |
| TG2 Nhiễm dữ liệu trong benchmark sinh test | **Vẫn mở** | TeSearch (ICLR 2027 submission `KILO5eVpqf`) dùng TestGenEval mà abstract không bàn nhiễm; Detecting Functional Memorization (ICLR 2027 submission `oNRr3O4ZbT`) là công cụ có thể dùng | Truy vấn (9) không ra bài nào đo nhiễm cho benchmark sinh test. Bài đang review vẫn báo kết quả trên TestGenEval (repo SWE-bench) mà không kiểm nhiễm, nên câu hỏi TG2 vẫn cần thiết |
| TG3 Agent viết test tái hiện bằng mô hình mở 7–32B | **Bị đe dọa một phần** | SWE-Flip (ICLR 2027 submission `Ze6gLD2MEO`, Qwen3.5-9B); ExecCritic (`9EZGmEIfiN`, Qwen-3.5-35B-A3B); LoEC (`ezmbV0t3L4`); Multi-SWT-Bench (`gcpWySPzvc`); SWEPatchTest (`so4DHZgiyi`) | Huấn luyện mô hình mở nhỏ để viết test tái hiện nay là hướng đông (ít nhất ba submission ICLR 2027). Phần còn mở hẹp lại: phân tích lỗi theo bước (định vị, dựng môi trường, assertion) cho mô hình 7–32B **chưa huấn luyện thêm**, chấm bằng metric phân biệt patch (JVR) thay vì chỉ fail-to-pass. Multi-SWT-Bench cho thấy nên báo theo ngôn ngữ |
| TG4 Tái lập mutation-guided kiểu ACH trên dữ liệu mở | **Bị đe dọa một phần** | Beyond Fail-to-Pass / MPE (ICLR 2027 submission `udaDJMHDwy`); TestSuiteBench (`OFDY4zCy5b`); SWE-Flip (`Ze6gLD2MEO`) | Các bài này dùng đột biến patch hoặc mutant theo yêu cầu để làm cứng test hoặc chấm test, trên dữ liệu mở. Chưa thấy bài tái lập phần **phát hiện equivalent mutant** bằng mô hình mở như ACH. TG4 nên thu hẹp vào phần đó |
| TG5 Mutation score làm reward cho RL sinh test | **Bị đe dọa một phần** | SWE-Flip (`Ze6gLD2MEO`): reward đòi test fail trên patch bị làm hỏng; ExecCritic (`9EZGmEIfiN`): reward theo khả năng phân biệt patch đúng/sai; Graded Execution Feedback (`MlYA25pPmb`): reward test theo độ khớp xếp hạng | Ở mức repo, reward kiểu "giết bản đột biến của patch" đã có trong SWE-Flip. Ở mức unit test (mutation score của mutant cổ điển làm reward), chưa thấy trong các nguồn đã tra; TeSearch tối ưu mutation score lúc suy luận chứ không huấn luyện |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **TG6** | **Đo mức "error coupling" khi cùng một mô hình viết cả test và patch.** Cho mô hình mở viết test và patch cho cùng issue, đo tỷ lệ test chấp nhận patch sai của chính nó so với patch sai của mô hình khác, theo cỡ mô hình | `udaDJMHDwy` nêu hiện tượng error coupling và ExecCritic cho thấy test kém làm tụt resolved rate (61.2% → 57.3%), nhưng cả hai đề xuất cách sửa chứ không đo hiện tượng một cách có hệ thống theo mô hình và cỡ mô hình. Chưa thấy bài đo riêng trong các nguồn đã tra (truy vấn (4), (5), (13)) | ICLR 2027 submissions `udaDJMHDwy`, `9EZGmEIfiN`; nối với MN8GotJuVL (bất đối xứng khi tự review) ở [ai-code-review](../ai-code-review/gaps.md) |

Chủ đề chưa có thư mục `ideas/`. Bảng "Ưu tiên đề xuất" giữ nguyên; nếu cập nhật ở vòng sau thì TG1 không còn là "Hướng chính" như đã viết, cần chuyển sang câu hỏi "đặc tả có giảm fault-enforcing không".
