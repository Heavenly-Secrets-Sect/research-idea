---
title: "Chủ đề: Text-to-SQL với LLM"
type: topic
topic: databases/text-to-sql
status: active
owner:
date: 2026-12-23
---

# Text-to-SQL với LLM

- **Text-to-SQL (còn gọi NL2SQL):** dịch câu hỏi ngôn ngữ tự nhiên thành truy vấn SQL chạy trên một cơ sở dữ liệu cho trước. Đầu vào gồm câu hỏi, *schema* (danh sách bảng, cột, khóa) và đôi khi *evidence* (kiến thức miền đi kèm, như ở BIRD). Thời LLM, các hệ thống thường là pipeline nhiều bước: *schema linking* (chọn bảng, cột liên quan), sinh nhiều SQL ứng viên, *self-correction* theo lỗi thực thi, rồi *candidate selection* (chọn một ứng viên).
- **Ba họ phương pháp:** (1) prompting và multi-agent trên LLM đóng (DIN-SQL, DAIL-SQL, MAC-SQL, CHESS, CHASE-SQL); (2) fine-tune mô hình mở bằng dữ liệu tổng hợp (CodeS, OmniSQL); (3) RL với reward thực thi (Reasoning-SQL, SQL-R1, Arctic-Text2SQL-R1).
- **Benchmark:** Spider (cross-domain, schema nhỏ), BIRD (database lớn, giá trị "bẩn", có evidence), Spider 2.0 (workflow doanh nghiệp, BigQuery/Snowflake, schema hàng nghìn cột), BIRD-INTERACT (hội thoại nhiều lượt, đủ CRUD). Tiếng Việt có ViText2SQL (dịch tay từ Spider, 2020), phần tiếng Việt của MultiSpider và MultiSpider 2.0.
- **Đánh giá:** *Execution accuracy* (EX, so kết quả chạy SQL dự đoán với SQL vàng) là metric chính. EX có *false positive* (SQL sai nghĩa nhưng tình cờ ra cùng kết quả) và *false negative* (SQL vàng sai, hoặc câu hỏi có nhiều cách hiểu). *Exact set matching* (ESM) so cấu trúc nên phạt SQL đúng nhưng viết khác. Hướng mới: metric theo nghĩa hoặc theo ý định người hỏi, dùng LLM judge (FLEX, ROSE). Nghiên cứu 2024–2026 cho thấy **lỗi chú thích** trong BIRD và Spider 2.0 nhiều tới mức đảo thứ hạng leaderboard.

**Phạm vi:** chủ đề này xét sinh SQL từ ngôn ngữ tự nhiên trên database quan hệ, gồm benchmark, phương pháp, đánh giá, và text-to-SQL ngoài tiếng Anh. QA trên bảng không sinh SQL và LLM làm việc trực tiếp trên bảng thuộc [tabular-foundation-models](../../tabular-ml/tabular-foundation-models/README.md). RL tổng quát với verifiable reward thuộc [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md); ở đây chỉ giữ thiết kế reward riêng cho SQL. Agent dữ liệu tổng quát (phân tích, vẽ biểu đồ) chỉ xét khi đầu ra chính là SQL.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, OpenReview API, Semantic Scholar API, ACL Anthology, trang CIDR). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi "theo Semantic Scholar" là lấy từ trường venue của Semantic Scholar, chưa đối chiếu trang hội nghị.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Benchmark | [BIRD, arXiv 2305.03111](https://arxiv.org/abs/2305.03111) (NeurIPS 2023) | 12.751 cặp câu hỏi–SQL, 95 database tổng 33.4 GB, 37 miền. Nhấn vào giá trị trong database, không chỉ schema |
| Benchmark | [Spider 2.0, arXiv 2411.07763](https://arxiv.org/abs/2411.07763) (ICLR 2025 Oral) | 632 bài workflow doanh nghiệp, database thường hơn 1.000 cột trên BigQuery, Snowflake. Code agent dựa trên o1-preview giải 21.3%, so với 91.2% trên Spider 1.0 và 73.0% trên BIRD. (Kết quả tìm kiếm thấy một survey trích 17.0% cho cùng thiết lập; chưa kiểm, có thể là bản cập nhật) |
| Benchmark | [BIRD-INTERACT, arXiv 2510.05318](https://arxiv.org/abs/2510.05318) (ICLR 2026 Oral) | Môi trường hội thoại có user simulator, knowledge base, đủ CRUD. Bản FULL 600 bài (tới 11.796 lượt tương tác), LITE 300 bài. GPT-5 chỉ xong 8.67% ở c-Interact và 17.00% ở a-Interact |
| Độ bền | [Dr.Spider, arXiv 2301.08881](https://arxiv.org/abs/2301.08881) (ICLR 2023) | 17 loại nhiễu trên database, câu hỏi và SQL dựng trên Spider để chẩn đoán độ bền |
| Prompting | [DIN-SQL, arXiv 2304.11015](https://arxiv.org/abs/2304.11015) (NeurIPS 2023) | Phân rã bài toán thành bài con, có self-correction. Spider holdout EX 85.3 (SOTA trước đó 79.9); BIRD holdout 55.9% |
| Prompting | [DAIL-SQL, arXiv 2308.15363](https://arxiv.org/abs/2308.15363) (PVLDB 2024 theo Semantic Scholar) | So sánh có hệ thống cách biểu diễn câu hỏi, chọn và sắp ví dụ trong prompt. DAIL-SQL đạt 86.6% EX trên leaderboard Spider |
| Đánh giá hệ thống | [NL2SQL360 / "The Dawn of NL2SQL", arXiv 2406.01265](https://arxiv.org/abs/2406.01265) (VLDB 2024, theo comment arXiv) | Khung đánh giá nhiều góc theo miền và đặc tính SQL; tự tìm thiết kế pipeline tốt nhất (SuperSQL: 87% Spider test, 62.66% BIRD test) |
| Multi-agent | [MAC-SQL, arXiv 2312.11242](https://arxiv.org/abs/2312.11242) (COLING 2025 Oral, theo comment arXiv) | Agent phân rã chính, agent chọn sub-database, agent sửa SQL lỗi |
| Multi-agent | [CHESS, arXiv 2405.16755](https://arxiv.org/abs/2405.16755) (arXiv 2024, chưa thấy venue) | 4 agent: Information Retriever, Schema Selector, Candidate Generator, Unit Tester. Schema Selector tăng khoảng 2% và giảm token 5 lần; 71.10% BIRD test với ít hơn khoảng 83% lần gọi LLM |
| Multi-agent | [CHASE-SQL, arXiv 2410.01943](https://arxiv.org/abs/2410.01943) (ICLR 2025, theo OpenReview) | Nhiều bộ sinh (divide-and-conquer, CoT theo query plan, ví dụ tổng hợp theo từng câu hỏi) và bộ chọn cặp đôi đã fine-tune. BIRD 73.0% test, 73.01% dev |
| Schema linking | [RESDSQL, arXiv 2302.05965](https://arxiv.org/abs/2302.05965) (AAAI 2023 Oral) | Tách schema linking khỏi sinh khung SQL: encoder chỉ nhận schema item liên quan nhất |
| Schema linking | ["The Death of Schema Linking?", arXiv 2408.07702](https://arxiv.org/abs/2408.07702) (NeurIPS 2024 TRL workshop Oral, theo OpenReview) | LLM mới dùng tốt schema dù có nhiều cột thừa; bỏ hẳn schema linking khi schema vừa context. Đứng đầu BIRD với 71.83% lúc công bố |
| Mô hình mở | [CodeS, arXiv 2402.16347](https://arxiv.org/abs/2402.16347) (SIGMOD 2024) | Mô hình 1B–15B pre-train riêng cho text-to-SQL, mở hoàn toàn, nhỏ mà mạnh |
| Dữ liệu tổng hợp | [OmniSQL / SynSQL-2.5M, arXiv 2503.02240](https://arxiv.org/abs/2503.02240) (PVLDB 2025, theo bản DBLP trên OpenReview) | 2.5 triệu mẫu trên hơn 16.000 database tổng hợp, có CoT. OmniSQL 7B, 14B, 32B ngang hoặc hơn GPT-4o, DeepSeek-V3 trên 9 dataset |
| RL | [Reasoning-SQL, arXiv 2503.23157](https://arxiv.org/abs/2503.23157) (COLM 2025, theo OpenReview) | Reward từng phần riêng cho SQL: schema linking, AI feedback, n-gram, cú pháp, cùng reward thực thi, huấn luyện bằng GRPO |
| RL | [SQL-R1, arXiv 2504.08600](https://arxiv.org/abs/2504.08600) (NeurIPS 2025, theo comment arXiv) | Reward thiết kế riêng cho NL2SQL; bàn về cold start và dữ liệu tổng hợp. EX 88.6% Spider, 67.1% BIRD |
| RL | [Arctic-Text2SQL-R1, arXiv 2505.20315](https://arxiv.org/abs/2505.20315) (ACL Findings 2026 theo bản ghi trên OpenReview; Semantic Scholar ghi "ACL") | Reward chỉ dựa trên đúng/sai khi thực thi, tránh reward shaping phức tạp. Đứng đầu BIRD; bản 7B hơn hệ thống cỡ 70B trước đó |
| Lỗi chú thích | [Noise in BIRD-Bench, arXiv 2402.12243](https://arxiv.org/abs/2402.12243) (ACL 2024 theo Semantic Scholar) | Nhiễu trong câu hỏi và SQL vàng của BIRD phổ biến, phân bố không đều theo miền. Trên SQL vàng đã sửa, baseline zero-shot vượt các phương pháp prompting SOTA |
| Lỗi chú thích | [Pervasive Annotation Errors, arXiv 2601.08778](https://arxiv.org/abs/2601.08778) (arXiv 2026; một bản tên "Text-to-SQL Benchmarks are Broken" ở [CIDR 2026](https://vldb.org/cidrdb/2026/text-to-sql-benchmarks-are-broken-an-in-depth-analysis-of-annotation-errors.html)) | Chuyên gia kiểm: BIRD Mini-Dev lỗi 52.8%. Spider 2.0-Snow lỗi 62.8% theo abstract arXiv v3, 66.1% theo trang CIDR. Chấm lại agent BIRD trên tập dev đã sửa: abstract arXiv ghi 16 agent, hiệu năng đổi từ −7% đến 31% (tương đối), thứ hạng đổi từ −9 đến +9; trang CIDR ghi 5 phương pháp, −3% đến 31%, đổi tối đa 3 bậc. Hai bản lệch nhau, ghi cả hai |
| Metric | [FLEX, arXiv 2409.19014](https://arxiv.org/abs/2409.19014) (NAACL 2025, theo bản ghi trên OpenReview) | LLM mô phỏng chuyên gia chấm SQL. Cohen's kappa với chuyên gia tăng từ 62 lên 87.04 so với EX |
| Metric | [ROSE, ACL 2026 long 257](https://aclanthology.org/2026.acl-long.257/) (ACL 2026; trang Anthology không ghi arXiv) | Metric theo ý định người hỏi: SQL Prover chấm nghĩa, Adversarial Refuter dùng SQL vàng để phản bác. Trên tập ROSE-VEC, kappa với chuyên gia hơn metric đứng sau gần 24%. Chấm lại 19 phương pháp |
| Contamination | [Data contamination in Text-to-SQL, arXiv 2402.08100](https://arxiv.org/abs/2402.08100) (Findings ACL 2024) | GPT-3.5 tụt mạnh trên dataset mới Termite so với Spider, kể cả khi cắt bớt quan hệ bảng (ATD); gợi ý điểm Spider có phần do đã thấy dữ liệu |
| Contamination | [SPENCE, arXiv 2604.17771](https://arxiv.org/abs/2604.17771) (ACL 2026 Main, theo comment arXiv) | Sinh biến thể cú pháp của truy vấn test trên Spider, SParC, CoSQL, BIRD. Có gradient theo thời gian: Spider có dấu hiệu rò rỉ mạnh nhất, BIRD gần như sạch |
| Đa ngôn ngữ | [MultiSpider, arXiv 2212.13492](https://arxiv.org/abs/2212.13492) (AAAI 2023) | Spider cho 7 ngôn ngữ, có tiếng Việt. Phân tích thách thức từ vựng và cấu trúc theo từng ngôn ngữ |
| Đa ngôn ngữ | [MultiSpider 2.0, arXiv 2509.24405](https://arxiv.org/abs/2509.24405) (arXiv 2025, chưa thấy venue) | Spider 2.0 cho 8 ngôn ngữ, có tiếng Việt. DeepSeek-R1, o1 chỉ đạt 4% EX khi dựa vào suy luận nội tại (so với 60% trên MultiSpider 1.0); baseline agent cộng tác lên 15% |
| Đa ngôn ngữ | [BIRDTurk, arXiv 2602.03633](https://arxiv.org/abs/2602.03633) (EACL 2026 SIGTURK workshop, theo comment arXiv) | Dịch BIRD sang tiếng Thổ, dịch cả tên schema, giữ nguyên ngữ nghĩa SQL. Tiếng Thổ làm tụt hiệu năng đều; agent nhiều bước bền hơn qua ngôn ngữ |
| Tiếng Việt | [ViText2SQL, arXiv 2010.01891](https://arxiv.org/abs/2010.01891) (Findings EMNLP 2020, trước phạm vi, giữ làm mốc) | Dataset text-to-SQL tiếng Việt lớn đầu tiên, dịch tay từ Spider. Tách từ tiếng Việt, NPMI cho schema linking và PhoBERT đều giúp |
| Tiếng Việt | [FinStat2SQL, arXiv 2506.23273](https://arxiv.org/abs/2506.23273) (INLG 2025) | Pipeline text-to-SQL cho báo cáo tài chính theo chuẩn kế toán Việt Nam (VAS), multi-agent mô hình lớn và nhỏ. Mô hình 7B fine-tune đạt 61.33%, dưới 4 giây trên phần cứng phổ thông, hơn GPT-4o-mini. Dữ liệu QA tổng hợp |
| Tổng quan | [Survey Text-to-SQL thời LLM, arXiv 2408.05109](https://arxiv.org/abs/2408.05109) (IEEE TKDE 2025, theo journal-ref arXiv) | Tổng quan theo vòng đời: mô hình, dữ liệu, đánh giá, phân tích lỗi |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Pervasive Annotation Errors, arXiv 2601.08778 (bản CIDR 2026).** Có code và dữ liệu công khai, quy trình chuyên gia + SAR-Agent rà lỗi. Khuôn trực tiếp cho SQL1 (rà lỗi ViText2SQL, MultiSpider tiếng Việt) và SQL5.
2. **SPENCE, arXiv 2604.17771 (ACL 2026).** Phương pháp probe cú pháp rẻ, chỉ cần inference. Nền cho SQL4 (dịch có khử được contamination không).
3. **Arctic-Text2SQL-R1, arXiv 2505.20315.** Reward chỉ dựa trên thực thi, bản 7B mạnh; nền cho SQL2 và SQL5 vì RL với reward EX là nơi lỗi SQL vàng ảnh hưởng thẳng vào huấn luyện.

## Liên hệ với chủ đề khác
- [formal-theorem-proving](../../ai4math/formal-theorem-proving/README.md): cùng là dịch ngôn ngữ tự nhiên sang ngôn ngữ hình thức chạy được; "compile/chạy được" không bảo đảm "đúng nghĩa", và cả hai đều có lỗi chú thích benchmark lớn (miniF2F-v2 ↔ BIRD đã sửa).
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): reward EX là verifiable reward nhưng có nhiễu khi SQL vàng sai (SQL5).
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): FLEX và ROSE dùng LLM judge thay EX; bias của judge áp dụng ở đây.
- [tabular-foundation-models](../../tabular-ml/tabular-foundation-models/README.md): LLM trên bảng không qua SQL.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tách từ, tiếng Việt không dấu, tên cột tiếng Việt ảnh hưởng schema linking (SQL2).
- [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): Spider 2.0 và BIRD-INTERACT gần với agent code; cùng vấn đề test yếu và rò rỉ.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): OmniSQL dựa trên dữ liệu tổng hợp quy mô triệu mẫu.
