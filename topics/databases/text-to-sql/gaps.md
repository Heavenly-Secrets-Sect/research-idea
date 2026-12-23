---
title: Gap của text-to-SQL với LLM
type: gap-analysis
topic: databases/text-to-sql
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: text-to-SQL với LLM

**Phạm vi đã tra (2026-12-23):** 7 lần web search: (1) "annotation errors BIRD Spider 2.0 text-to-SQL benchmark leaderboard error rate 2025 2026 arXiv", (2) "Vietnamese text-to-SQL LLM dataset 2024 2025 ViText2SQL large language model", (3) "text-to-SQL data contamination Spider BIRD LLM memorization study", (4) "text-to-SQL evaluation execution accuracy false positives semantic equivalence metric 2025 2026 ACL EMNLP VLDB", (5) "multilingual text-to-SQL benchmark LLM 2025 2026 low-resource languages Vietnamese schema non-English", (6) "BIRD-Interact OR LiveSQLBench OR Spider 2.0 agent text-to-SQL benchmark 2025 2026 NeurIPS ICLR", (7) "'Vietnamese' 'text-to-SQL' large language models arXiv 2025 OR 2026 benchmark evaluation PhoGPT Qwen". Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API; venue đối chiếu thêm qua OpenReview API, Semantic Scholar API, trang ACL Anthology (ROSE) và trang CIDR (bản "Text-to-SQL Benchmarks are Broken"). DBLP trực tiếp bị chặn bot ngày tra. Chỉ đọc abstract, chưa đọc toàn văn. Đã thấy nhưng không đưa vào bảng chính: C3 2307.07306, PURPLE 2403.20014 (ICDE 2024), XiYan-SQL 2411.08599 (bản mở rộng ở TKDE 2026 theo OpenReview), MCS-SQL 2405.07467 (COLING theo Semantic Scholar), ETM 2407.07313, "Taming SQL Complexity" 2506.09359, Task Contamination 2312.16337 (AAAI 2024; dùng Spider làm một ví dụ), IndicDBBench 2604.13686, SEACrowd 2406.10118 (EMNLP 2024; có gói lại ViText2SQL), Dialect2SQL 2501.11498 (chưa mở trang abs). Chỉ thấy trong kết quả tìm kiếm, chưa mở: ViBIRD (bản dịch BIRD sang tiếng Việt trên Hugging Face, dịch bằng người và GPT, chưa thấy bài báo), ViR² (Vietnam Journal of Science, Technology and Engineering 2025, chọn ví dụ few-shot cho ViText2SQL). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Pipeline prompting và multi-agent trên LLM đóng | Đã lấp | DIN-SQL 2304.11015, DAIL-SQL 2308.15363, MAC-SQL 2312.11242, CHESS 2405.16755, CHASE-SQL 2410.01943 |
| Mô hình mở và dữ liệu tổng hợp | Đã lấp | CodeS 2402.16347, OmniSQL 2503.02240 |
| RL với reward thực thi hoặc reward từng phần | Đã lấp (tiếng Anh) | Reasoning-SQL 2503.23157, SQL-R1 2504.08600, Arctic-Text2SQL-R1 2505.20315 |
| Có cần schema linking khi LLM mạnh | Đã có | RESDSQL 2302.05965, "Death of Schema Linking?" 2408.07702 |
| Benchmark thực tế hơn (doanh nghiệp, hội thoại) | Đã lấp | Spider 2.0 2411.07763, BIRD-INTERACT 2510.05318 |
| Lỗi chú thích trong benchmark | Đã có (tiếng Anh) | Noise in BIRD 2402.12243, Pervasive Annotation Errors 2601.08778 |
| Metric thay EX | Đã có nhiều | FLEX 2409.19014, ROSE (ACL 2026), ETM 2407.07313 |
| Contamination | Đã có (tiếng Anh) | 2402.08100, SPENCE 2604.17771 |
| Text-to-SQL ngoài tiếng Anh | Lấp một phần | MultiSpider 2212.13492, MultiSpider 2.0 2509.24405 (có tiếng Việt), BIRDTurk 2602.03633, ViText2SQL 2010.01891, FinStat2SQL 2506.23273 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **SQL1** | **Rà lỗi chú thích cho benchmark text-to-SQL tiếng Việt.** Áp quy trình của 2601.08778 (chuyên gia + AI reviewer) cho ViText2SQL, phần tiếng Việt của MultiSpider và MultiSpider 2.0, ViBIRD. Tách hai nguồn lỗi: lỗi kế thừa từ SQL vàng gốc (Spider, BIRD) và lỗi do dịch (câu hỏi dịch lệch nghĩa so với SQL, giá trị trong câu hỏi không khớp giá trị trong database). Đo ảnh hưởng tới thứ hạng mô hình | 2601.08778 và 2402.12243 chỉ rà BIRD và Spider 2.0-Snow bằng tiếng Anh. Benchmark tiếng Việt đều là bản dịch, nên kế thừa lỗi gốc và thêm lỗi dịch. Chưa thấy nghiên cứu rà lỗi chú thích cho bản dịch text-to-SQL nào, kể cả tiếng Việt, trong các nguồn đã tra (search 2026-12-23, truy vấn (1), (2), (7)) | chưa viết |
| **SQL2** | **RL reward thực thi cho mô hình nhỏ trên tiếng Việt.** Lấy OmniSQL-7B hoặc Arctic-Text2SQL-R1-7B, so ba cách: dịch câu hỏi sang tiếng Anh rồi chạy (translate-test), SFT trên dữ liệu tiếng Việt, RL với reward EX trên dữ liệu tiếng Việt. Thêm các biến thể đặc thù: câu hỏi không dấu, tên cột tiếng Việt, trộn Anh–Việt | RL cho SQL (Reasoning-SQL, SQL-R1, Arctic) chỉ báo trên benchmark tiếng Anh. BIRDTurk so prompting, agent và SFT cho tiếng Thổ, không có RL (theo abstract). MultiSpider 2.0 có tiếng Việt nhưng chỉ đánh giá LLM lớn và agent. Chưa thấy RL text-to-SQL cho tiếng Việt trong các nguồn đã tra (2026-12-23, truy vấn (2), (5), (7)) | chưa viết |
| **SQL3** | **Metric theo nghĩa có tin được với câu hỏi tiếng Việt?** Đo agreement của FLEX, ROSE và EX với nhãn chuyên gia trên cặp (câu hỏi tiếng Việt, SQL dự đoán), so với cùng cặp ở tiếng Anh | FLEX và ROSE được kiểm trên câu hỏi tiếng Anh. LLM judge phải hiểu ý định người hỏi, nên phụ thuộc ngôn ngữ, khác EX. Chưa thấy đánh giá metric text-to-SQL xuyên ngôn ngữ (2026-12-23, truy vấn (4), (5)) | chưa viết |
| **SQL4** | **Dịch có khử được contamination không?** SQL vàng của ViText2SQL và MultiSpider giống hệt Spider, chỉ câu hỏi đổi ngôn ngữ. Nếu mô hình đã nhớ cặp Spider, điểm tiếng Việt cũng bị thổi phồng. Áp probe cú pháp của SPENCE lên bản tiếng Việt, so độ sụt với bản tiếng Anh | SPENCE chỉ probe Spider, SParC, CoSQL, BIRD tiếng Anh và thấy Spider có dấu hiệu rò rỉ mạnh nhất. Chưa thấy nghiên cứu contamination cho benchmark text-to-SQL dịch (2026-12-23, truy vấn (3)) | chưa viết |
| **SQL5** | **Lỗi SQL vàng trong tập train làm hỏng RL reward EX ra sao.** 2601.08778 đo lỗi ở tập dev; khi RL dùng reward EX trên tập train BIRD có lỗi tương tự, mô hình bị thưởng vì khớp SQL sai. Đo bằng cách sửa một phần tập train (hoặc cài lỗi có kiểm soát) rồi so RL trên dữ liệu sạch và bẩn | Arctic-Text2SQL-R1 chọn reward chỉ dựa trên EX; Reasoning-SQL dùng reward từng phần. Từ abstract không thấy bài nào đo ảnh hưởng của lỗi chú thích tập train lên RL. Đây là gap **tra nông**: chưa chạy truy vấn riêng về "noisy reward text-to-SQL RL" | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| SQL1 Rà lỗi benchmark tiếng Việt | Cao | Thấp–trung bình: không huấn luyện; cần 2–3 người biết SQL và tiếng Việt rà vài trăm mẫu, dùng code công khai của 2601.08778 | **Hướng chính**. Lợi thế rõ của nhóm người Việt; kết quả dùng lại cho SQL3, SQL4 |
| SQL4 Contamination qua bản dịch | Cao | Thấp: chỉ inference với mô hình mở 7–32B, probe theo SPENCE | **Làm trước**: rẻ, nhanh; ghép được thành một bài với SQL1 ("benchmark tiếng Việt tin được đến đâu") |
| SQL2 RL cho tiếng Việt | Trung bình–cao | Trung bình: RL GRPO trên 7B cần vài GPU 80GB hoặc LoRA trên 1–2 GPU 48GB; database SQLite chạy CPU | Làm sau khi có dữ liệu sạch từ SQL1 |
| SQL3 Metric xuyên ngôn ngữ | Trung bình | Thấp nếu đã có nhãn từ SQL1; LLM judge tốn API | Gộp vào bài SQL1 |
| SQL5 Lỗi train và RL | Chưa rõ (tra nông) | Trung bình | Tra kỹ trước; nối với reasoning-rl-verifiable-rewards (reward nhiễu) |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "text-to-SQL", (2) "NL2SQL", (3) "SQL", (4) "database query", (5) "text-to-SQL benchmark", (6) "text-to-SQL evaluation", (7) "multilingual text-to-SQL", (8) "text-to-SQL reinforcement learning". ARR: (9) "text-to-SQL" (ARR Oct 2026), (10) "text-to-SQL" (ARR Aug 2026). arXiv API, ngày nộp 2026-09-15 → 2026-12-23: (11) `abs:"text-to-SQL"` (40 kết quả mới nhất), (12) `abs:NL2SQL`; rồi đọc abstract và comment qua `id_list`. Truy vấn (7) không trả về bài nào về tiếng Việt; không chạy truy vấn riêng chứa từ "Vietnamese" ở vòng này. Chỉ đọc abstract. Bài đang review **chưa qua bình duyệt**.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| SQL1 Rà lỗi chú thích cho benchmark text-to-SQL tiếng Việt | **Vẫn mở** | MoL-SQL (arXiv 2611.22333); BIRD-Platinum (ICLR 2027 submission `wzJJlwuRRa`); IndicDBBench (ARR Oct 2026, `RCKe2cRL1b`) | Không thấy bài nào rà lỗi cho bản dịch tiếng Việt. Gần nhất: MoL-SQL nêu rằng benchmark đa ngôn ngữ hiện có chỉ dịch câu hỏi, không căn chỉnh schema và giá trị, nên không loại trừ được lỗi dịch; họ dựng lại SQL vàng có kiểm tương đương. Đây là lập luận ủng hộ SQL1 và là phương pháp tham khảo cho phần "tách lỗi dịch khỏi lỗi gốc". Abstract MoL-SQL không nêu tiếng Việt có trong bộ hay không |
| SQL2 RL reward thực thi cho mô hình nhỏ trên tiếng Việt | **Vẫn mở** | HarnessSQL (`era2G5o8od`, Qwen3-8B/14B); SQaLe (`wmDr8UmXdG`, GRPO mô hình nhỏ); UniQL (ARR Oct 2026, `pEJoB0CyX3`, SFT Qwen3-8B chuyển phương ngữ) | RL cho mô hình nhỏ tiến nhanh nhưng mọi bài đã đọc đều trên dữ liệu tiếng Anh. IndicDBBench và MoL-SQL đánh giá đa ngôn ngữ mà không huấn luyện RL. Bài mới bổ sung baseline mạnh (HarnessSQL) mà SQL2 phải so |
| SQL3 Metric theo nghĩa có tin được với câu hỏi tiếng Việt | **Vẫn mở** | EviSQL (`5pZ1GY0Cf4`, đánh giá trên ROSE và BIRD); Credit Without Context (arXiv 2612.11688); Conformal abstention (`TFfOE0cToy`) | Các bài đang review làm metric và kiểm SQL tốt hơn EX, đều trên tiếng Anh. 2612.11688 cho thấy EX bị thổi phồng khi mô hình dựa vào tên bảng và khóa quen thuộc, gợi ý thêm một chiều cho SQL3: tên bảng/cột tiếng Việt có làm metric lệch khác không |
| SQL4 Dịch có khử được contamination không | **Vẫn mở** | Credit Without Context (arXiv 2612.11688) gần về ý tưởng | 2612.11688 làm "bản sao mờ" của BIRD (đổi tên database, bảng, khóa) và thấy EX công khai cao hơn bản sao 10.0 điểm (Claude Sonnet 5.5) và 2.9 điểm (GPT-5.4). Bài này đo phụ thuộc vào tên quen, không đo nhiễm qua dịch; có thể dùng như một nhánh đối chứng cho SQL4 |
| SQL5 Lỗi SQL vàng trong tập train làm hỏng RL reward EX | **Bị đe dọa một phần** | BIRD-Platinum / ReViSQL (ICLR 2027 submission `wzJJlwuRRa`); Curing the Silent Rot (`qTKZb5VBzl`, arXiv 2611.26775); Single-Database Rewards Are Hackable (arXiv 2611.34363); Reward Blindness (arXiv 2611.29930) | BIRD-Platinum sửa lỗi ở 61% của 2.5k mẫu train và chỉ ra reward EX thưởng SQL sai nghĩa; context-bank rot cho thấy fine-tune trên bank đã làm sạch hơn tập ngẫu nhiên 2.6 điểm (SFT, không phải RL). 2611.34363 và 2611.29930 bàn reward EX bị hack khi dữ liệu không đủ để lộ lỗi, không phải do SQL vàng sai. Theo abstract, chưa bài nào so RL trên cùng tập train sạch và bẩn có kiểm soát. Phần lõi còn, nhưng dữ liệu BIRD-Platinum (nếu công bố) làm SQL5 rẻ hơn nhiều; cũng cần nhiều seed (2611.34363 cảnh báo một seed đảo dấu kết quả) |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **SQL6** | **Tách nguồn sụt điểm tiếng Việt: câu hỏi, schema hay giá trị.** Dựng phiên bản tiếng Việt theo cách của MoL-SQL (đổi ngôn ngữ của câu hỏi, tên schema và giá trị lưu trữ độc lập, có căn chỉnh thực thể), đo sụt điểm theo từng thành phần, kèm biến thể không dấu | MoL-SQL thấy ngôn ngữ của giá trị lưu trữ làm mất tới 23 điểm; IndicDBBench thấy khoảng cách 9.0 điểm còn nguyên khi đã cho bảng vàng và giá trị. Chưa thấy nghiên cứu tách ba nguồn này cho tiếng Việt trong các nguồn đã tra (truy vấn (7), (9), (10), (11)). Gộp tự nhiên với SQL1 (dùng chung pipeline căn chỉnh) | arXiv 2611.22333; ARR Oct 2026 `RCKe2cRL1b` |

Chủ đề chưa có thư mục `ideas/`. Bảng "Ưu tiên đề xuất" giữ nguyên; các hướng tiếng Việt (SQL1–SQL4) vẫn đứng sau đánh giá ngày 2026-12-23, SQL5 nên tra kỹ BIRD-Platinum trước khi làm.
