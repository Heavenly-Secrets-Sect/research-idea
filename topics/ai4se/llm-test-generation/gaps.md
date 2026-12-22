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
