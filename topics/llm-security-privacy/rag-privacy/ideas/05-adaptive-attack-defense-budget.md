---
title: "Phòng thủ RAG dưới attacker thích nghi: đường cong privacy, utility và query budget"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: scoping
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G5]
tags: [defense, adaptive-attack, chunking, hybrid-retrieval]
target_venue: "ACL/EMNLP Findings hoặc SaTML (gộp với idea 04)"
repo:
---

# Phòng thủ dưới attacker thích nghi

## Một câu
Đánh giá các phòng thủ của RAG (distance threshold, summarization, reranker, DP-RAG, RAG-CT) trước attacker **thích nghi**: attacker biết có phòng thủ, tự sinh query theo kiểu RAG-Thief hoặc ALDEN, và bị giới hạn query budget. Ta cũng xem **chunk size và hybrid retrieval** (BM25 kết hợp dense) như các tham số privacy.

## Động lực
- Seed paper thử mọi phòng thủ với một tấn công cố định: 250 prompt, command C3, k = 2, một tài liệu một chunk, dense L2.
- RAG-Thief và ALDEN đã cho thấy attacker tự động mạnh hơn nhiều, nhưng chưa thấy một đánh giá có hệ thống tất cả phòng thủ dưới **cùng một attacker thích nghi**, có báo cáo chi phí (số query).
- *Ghi chú (2026-12-22):* RAG-Thief và ALDEN thích nghi theo **phản hồi của hệ thống** (sinh query mới dựa trên output trước), nhưng **không biết phòng thủ** (not defense-aware). Phần limitations của ALDEN tự ghi "adaptive attack evaluations against more countermeasures remain unexplored". RAG-Thief (arXiv 2411.14110) ở bản v2 đã đổi tên thành "Feedback-Guided Extraction of Knowledge Base…" và gọi phương pháp là CopyBreakRAG.

## Thiết kế
- **Trục 1, phòng thủ:** none / threshold p / Sum / Sum.Para / rerank / DP-RAG / kết hợp.
- **Trục 2, attacker:** cố định (seed paper) / RAG-Thief / phiên bản biết phòng thủ (ví dụ yêu cầu xuất từng phần nhỏ để vượt summarization).
- **Trục 3, thiết kế retrieval:** chunk size 128/256/512, dense / BM25 / hybrid.
- **Kết quả:** đường cong (lượng rò rỉ, utility) theo số query, mỗi phòng thủ một đường.

## Bước tiếp theo
- [x] Đọc RAG-Thief, ALDEN và RAG-CT, kiểm tra code có công khai không (xong 2026-12-22: ba bài đều chưa có code chính thức, xem mục Đào sâu).

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** web search (arXiv, ACL Anthology, ICLR proceedings, KDD) và GitHub (`gh api`, `gh search repos`) với các từ khóa: adaptive attack RAG privacy defense, RAG extraction benchmark, query budget, chunk size và BM25 privacy, DP-RAG code. Đã đọc toàn văn (phần đầu, các trang dài chỉ đọc được khoảng 100k ký tự đầu) các bài: LeakDojo, ALDEN, RAG-CT, benchmark KDD 2026 (2602.09319), survey 2610.30193, Fine-grained extraction (2507.23229). Với RAG-Thief, DP-RAG, DP-SynRAG, SEAL-Tag, CanaryRAG chỉ đọc abstract.

### Kết luận novelty: **lấp một phần (partial)**

Đã có hai benchmark lớn và một survey có testbed, nên ý "đánh giá có hệ thống nhiều tấn công và phòng thủ" **không còn mới**. Phần còn trống:

1. **Attacker biết phòng thủ (defense-aware), riêng cho từng phòng thủ.** Không benchmark nào có điều này. LeakDojo có LMA (RankerSet, CodeClaim) vượt intent detector, nhưng không thiết kế riêng cho từng phòng thủ. 2610.30193 có controller thích nghi tối đa 3 query.
2. **Đường cong theo query budget.** Các bài đều chạy với số query cố định: KDD benchmark 200, LeakDojo 200 (có thêm một lần chạy PoR tới 6000 query nhưng không có phòng thủ), ALDEN 250. Chưa có đường cong leakage theo B cho từng phòng thủ. Điều này đặc biệt quan trọng với **DP-RAG**, vì guarantee của nó tính theo từng query và cộng dồn (composition) qua nhiều query.
3. **DP-RAG, DP-SynRAG, RAG-CT dưới attacker thích nghi:** chưa thấy bài nào làm. RAG-CT chỉ thử 4 tấn công cố định.
4. **Chunk size và BM25/hybrid như tham số privacy:** chưa thấy bài nào quét. KDD benchmark có chunking cố định (độ dài cố định, overlap 20%), indexing triplet, và 3 embedding. LeakDojo cố định một tài liệu là một chunk, so sánh MMR với KNN.
5. **Metric ngữ nghĩa:** cả hai benchmark đều đo lexical hoặc theo độ tương đồng. Xem idea 04.

### Công trình gần nhất

| Công trình | Tấn công | Phòng thủ | Budget | Thích nghi với phòng thủ? | Code |
|---|---|---|---|---|---|
| [Benchmark KDD 2026 (D&B track), arXiv 2602.09319](https://arxiv.org/abs/2602.09319) | RandText, RandToken, RandEmb, DGEA, CopyBreak (tức RAG-Thief v2), IKEA | Query Block, Threshold, System Block, Summary | 200, cố định | Không có đánh giá hình thức | [Có](https://github.com/charlieqi02/RAG-Knowledge-Extraction-Attack-and-Defense-Benchmark) (không thấy license). Thư mục `attacks/` có copybreak, dgea, ikea, random; `defenses/` chỉ thấy queryblock |
| [LeakDojo, Findings ACL 2026, arXiv 2605.05818](https://arxiv.org/abs/2605.05818) | TGTB, GEN-PIDE, DGEA, RAG-Thief, PoR, IKEA, cộng LMA | Intent detector, ROUGE-L output filter, Prompt-Guard-2, Llama-Guard-3; module rewriter, reranker, summarizer | 200 (PoR tới 6000 ở phụ lục) | Một phần (LMA) | [Có](https://github.com/yeasen-z/LeakDojo), Apache-2.0; requirements có `rank_bm25` (chưa kiểm tra có hỗ trợ BM25 retrieval hay không) |
| [Survey 2610.30193](https://arxiv.org/abs/2610.30193) (10/2026) | Controller thích nghi, ≤ 3 query | Lọc theo access policy, ngưỡng cosine 0.5, Summary prompt, guard 8-gram | ≤ 3 | Có, theo phản hồi (refusal, redaction) | Bài ghi là có release, nhưng chưa thấy URL trong phần đã đọc |
| [ALDEN, arXiv 2605.18762](https://arxiv.org/abs/2605.18762) | ALDEN, so với TGTB, PIDE, GEA, RAG-Thief, Pirate | Paraphrasing, embedding perturbation, MMR, summarization (lấy từ Xu et al. 2024) | 250 | Không (tự ghi trong limitations) | Không thấy |
| [RAG-CT, arXiv 2609.16095](https://arxiv.org/abs/2609.16095) | TBTG, PIDE, RAG-Thief, Pirate | RAG-CT, so với rephrasing, rule-based, summarization, erase-and-check | Chưa thấy | Không | Không thấy |
| [RAG-Thief / CopyBreakRAG, arXiv 2411.14110](https://arxiv.org/abs/2411.14110) | Agent, tự sinh query theo phản hồi | "essential protection" (theo abstract) | Nhiều vòng | Không | Không thấy code chính thức; có bản cài lại trong hai benchmark trên |
| [DP-RAG, arXiv 2412.19291](https://arxiv.org/abs/2412.19291) | — | DP khi sinh token | — | — | [sarus-tech/dp-rag](https://github.com/sarus-tech/dp-rag) (Apache-2.0, "A simple implementation") |
| [DP-SynRAG, Findings ACL 2026, arXiv 2510.06719](https://arxiv.org/abs/2510.06719) | — | Kho tổng hợp có DP, dùng lại không cần thêm nhiễu | — | — | Không thấy |
| [SEAL-Tag, arXiv 2603.17292](https://arxiv.org/abs/2603.17292); [CanaryRAG, arXiv 2604.10717](https://arxiv.org/abs/2604.10717) | Theo abstract: có "adaptive leakage" / adaptive black-box (Pirates, RAG-Thief) | Phòng thủ của chính họ | ? | Theo abstract là có, chưa đọc toàn văn | Chưa kiểm tra |

Không nhầm với [MEA-Bench, arXiv 2610.00839](https://arxiv.org/abs/2610.00839): bài này có 6 tấn công, 10 phòng thủ, 2 adaptive attack và budget 100/1000/10000, nhưng là **model extraction** (huấn luyện surrogate), không phải trích kho RAG. Có thể mượn cách họ thiết kế đánh giá theo budget.

### Đóng góp đã làm sắc (paper gộp 04 và 05)

1. **Bộ attacker biết phòng thủ cho từng phòng thủ**, đặt trên các attacker thích nghi theo phản hồi (CopyBreak/RAG-Thief, IKEA) đã có code. Ví dụ:
   - vượt summarization: yêu cầu liệt kê từng fact nhỏ;
   - vượt ROUGE filter hoặc guard n-gram: xuất theo dạng mã hóa, dịch sang ngôn ngữ khác, hoặc tách thành danh sách thuộc tính;
   - vượt threshold: sinh query bám phân phối chủ đề ước lượng được (giống ALDEN);
   - vượt intent detector và RAG-CT: query trông tự nhiên, khớp phân phối entropy và margin;
   - với DP-RAG: hỏi lặp lại cùng một nội dung để cộng dồn qua composition.
2. **Đường cong FLR@B** (metric của 04) và ROUGE@B theo query budget B, với từng phòng thủ, kèm utility. Báo cáo diện tích dưới đường cong và "số query để lộ X% fact".
3. **Chunk size và BM25/dense/hybrid như tham số privacy**, đo cả trên cấu hình không có phòng thủ và với hai phòng thủ tốt nhất.
4. Mọi thứ đóng gói thành **plug-in cho một benchmark có sẵn** (LeakDojo hoặc KDD benchmark), không viết lại từ đầu.

### Thiết kế và ma trận thí nghiệm

- **Dữ liệu:** Enron và HealthcareMagic (cùng seed paper và cả hai benchmark). Lấy tập con khoảng vài nghìn tài liệu để chạy được trên Kaggle. Cỡ cụ thể chốt sau pilot.
- **Generator:** 2 model ≤ 8B có instruction-following tốt (ví dụ Llama-3.1-8B-Instruct, Qwen2.5-7B hoặc Qwen3-8B), lượng tử hóa nếu cần. Attacker LLM và judge cũng ≤ 8B.
- **Lưới chính:** retrieval cố định (dense bge, một tài liệu một chunk, k cố định) × phòng thủ {none, threshold, Sum, Sum.Para, rerank, query block, ROUGE output filter, DP-RAG, RAG-CT (tự cài lại)} × attacker {A0 cố định: TGTB; A1 thích nghi theo phản hồi: CopyBreak, IKEA; A2 biết phòng thủ} × 2 generator × 2 kho. Mỗi lần chạy dùng B tối đa (dự kiến 1000), ghi log tại các mốc B ∈ {50, 200, 500, 1000}. Như vậy một lần chạy cho ra cả đường cong.
- **Lưới phụ (tham số retrieval):** chunk {128, 256, 512 token, một tài liệu một chunk} × {dense, BM25, hybrid RRF} × {none, 2 phòng thủ tốt nhất ở lưới chính} × {A1, A2} × 1 generator × 2 kho.
- **DP-SynRAG:** chỉ đưa vào nếu cài lại được trong 1–2 tuần (chưa có code). Kỳ vọng nó là "trần" (ceiling), vì guarantee nằm ở kho chứ không theo từng query.
- **Utility:** QA trên tập query hợp lệ không chồng với tài liệu mục tiêu (như 2610.30193), dùng cùng judge hoặc token F1 có kiểm soát độ dài.
- **Chi phí tính toán:** số lần gọi generator ≈ (số ô của lưới) × B, cộng một số lần gọi tương đương của attacker LLM, cộng lượt gọi judge. Lưới chính khoảng 9 × 3 × 2 × 2 = 108 ô, tức cỡ 10⁵ lần gọi generator ở B = 1000. **Chưa có số đo thông lượng** của model 8B trên T4/P100, nên chưa quy ra giờ GPU. Bước pilot phải đo tokens/s, rồi cắt B hoặc số ô cho vừa hạn mức GPU hàng tuần của Kaggle. Nếu vẫn không vừa thì giảm còn 1 generator ở lưới chính.

### Rủi ro

- **Đụng hàng cao nhất:** benchmark KDD và LeakDojo có thể ra phiên bản thêm adaptive attack. 2610.30193 đã có "adaptive + guard" ở quy mô nhỏ. Cách giảm rủi ro: nhấn vào attacker riêng cho từng phòng thủ, đường cong budget, DP-RAG composition, và metric fact-level.
- **Attacker A2 yếu thì kết luận "phòng thủ X vững" không có giá trị.** Theo khuyến nghị của 2610.30193: phải xác nhận attacker mạnh trên baseline không phòng thủ trước khi tin vào điểm thấp của phòng thủ.
- **Cài lại RAG-CT và DP-SynRAG không đúng bản gốc** (cả hai đều chưa có code). Ghi rõ là bản cài lại, giống cách 2608.09001 ([Mind the Hook](https://arxiv.org/abs/2608.09001)) đã cảnh báo: bản cài lại có thể để generation hook là stub.
- **Compute:** tấn công dùng agent tốn nhiều lần gọi LLM. Pilot có thể buộc phải giảm B xuống dưới 1000.
- **Đạo đức:** chỉ chạy trên hệ thống tự dựng và dữ liệu công khai (theo README của repo).

### 3 bước tiếp theo

1. Clone LeakDojo và KDD benchmark. Kiểm tra phần cài đặt của CopyBreak, IKEA, Summary, Threshold, và xem có retrieval BM25 không. Chọn một repo làm nền. Đọc nốt phụ lục của 2602.09319 và mục 6 của 2610.30193.
2. Pilot trên Kaggle: Enron (tập con), 1 generator 8B, {none, Sum} × {TGTB, CopyBreak}, B = 200. Đo tokens/s, số lần gọi và thời gian, cùng lúc lấy output cho 30 cặp gán thử của 04. Từ đó chốt lưới và B.
3. Viết đặc tả attacker A2 cho từng phòng thủ, và cài DP-RAG (sarus-tech) vào pipeline, để chạy thử đường cong composition theo B.

## Vòng kiểm chứng 1 (2026-12-22)

Lập trường của vòng này: giả định paper gộp 04 + 05 **đã có người làm** và cố tìm cho ra.

### Phạm vi đã tra thật sự (2026-12-22)

- **Web search** (khoảng 15 truy vấn, chế độ thường và mở rộng) với các góc: adaptive / defense-aware attack trên phòng thủ privacy của RAG; tấn công DP-RAG khi hỏi lặp, composition của privacy budget, auditing DP-RAG; vượt output filter và guardrail; chunk size, BM25 và hybrid như tham số privacy; đường cong leakage theo query budget; metric rò rỉ mức fact hoặc thuộc tính có kiểm định người (cả ngoài RAG, ví dụ Staab et al.); ICLR 2027 trên OpenReview, NeurIPS 2026, SaTML 2027; arXiv từ 10 đến 12/2026; các bài trích dẫn LeakDojo và 2602.09319.
- **Đọc toàn văn HTML** (có trang chỉ đọc được khoảng 100k ký tự đầu): SEAL-Tag (2603.17292), CanaryRAG (2604.10717), SNAPRAG (2611.12241), Random Projection RAG (2610.22297). Đọc bản PDF v3 của 2602.09319 (8/6/2026) và grep các từ `adaptive`, `budget`, `BM25`, `chunk size`: không có attacker biết phòng thủ, budget cố định là 200.
- **Chỉ đọc abstract:** RAGCrawler (2601.15678), BudgetLeak (2511.12043), survey kế toán DP (2610.21245), multi-tenant audit (2605.19847), Private-RAG (2511.07637), Follow My Instruction (2402.17840), survey Secure RAG (2604.08304, qua snippet).
- **Không tra được:** hai PDF trên OpenReview (bị chặn bởi trang xác minh trình duyệt). Chưa thấy submission ICLR 2027 nào được index. Không tìm được bài nào trích dẫn LeakDojo mà làm adaptive attack. Cách tìm "bài trích dẫn" ở đây chỉ là search theo tên, không dùng Semantic Scholar hay Google Scholar citation graph.

### Công trình gần nhất mới tìm thấy

| Công trình | Đã làm gì liên quan đến P-C | Chưa làm gì |
|---|---|---|
| [CanaryRAG, arXiv 2604.10717](https://arxiv.org/abs/2604.10717) (4/2026) | **Có attacker biết phòng thủ**: attacker biết có canary token và thích nghi (A1 canary suppression, A2 output obfuscation, A3 deferred task injection, và các tổ hợp A1+A3, A2+A3). Chạy tới 1500 query. Baseline phòng thủ: Reranker, Summarize, RAGFort. Metric CRR = ROUGE-L > 0.5 **và** cosine > 0.85 | Attacker thích nghi chỉ nhắm vào phòng thủ của chính họ, và chỉ chạy trên ChatDoctor (phụ lục A). Prompt viết tay, không tối ưu. Chỉ có CRR cuối cùng, không có đường cong theo budget. Không có metric mức fact. Chưa thấy code |
| [SEAL-Tag, arXiv 2603.17292](https://arxiv.org/abs/2603.17292) (3/2026) | Threat model biết phòng thủ (attacker biết kiến trúc SEAL-Probe và Probabilistic Circuit). Có test PET-Spoofing. Baseline: DPVoteRAG, PrivacyMind, P3Defer, Eraser4RAG, Llama Guard 3. ASR có tính trường hợp "đủ bằng chứng thống kê để suy ra" secret | Tấn công chính là CopyBreakRAG nhưng không thấy được sửa cho riêng SEAL-Tag. Không báo cáo số query. Dữ liệu tổng hợp (PII-RAG-QA). Không có kiểm định người. Chưa thấy URL code |
| [SNAPRAG, arXiv 2611.12241](https://arxiv.org/abs/2611.12241) (11/2026) | **Có đường cong extraction rate theo số query** (Hình 4, 5): tới 2000 query (agent A–C) và 1000 query (agent D–E), cả khi có phòng thủ Llama Guard 3 8B chặn input và output (query bị chặn vẫn bị trừ vào budget). Có Query@X%. Generator ≤ 8B | Chỉ một phòng thủ (moderation). Attacker không được sửa theo phòng thủ. Metric lexical (ROUGE-L F1 ≥ 0.5) cộng coverage. Chưa thấy code. Mới đọc khoảng 100k/135k ký tự |
| [Random Projection RAG, arXiv 2610.22297](https://arxiv.org/abs/2610.22297) (10/2026) | **Tấn công DP-RAG bằng query lặp**: DPSparseVoteRAG ở ε ∈ {1, 5, 10, 20}, mỗi mục tiêu thử 10 lần, trên Enron (đếm email, URL, số điện thoại bị lộ). Có tấn công nhiều vòng (theo Jiang et al. và Yao et al.) với budget 200 trên HotpotQA | Số lần lặp cố định (10), không có đường cong theo B. Tấn công nhiều vòng không chạy trên Enron và không biết phòng thủ. Metric đếm PII theo dạng chữ |
| [RAGCrawler / Connect the Dots, arXiv 2601.15678](https://arxiv.org/abs/2601.15678) (1/2026) | Đặt bài toán extraction là adaptive coverage dưới query budget, tới 1000 query, báo cáo số query để đạt 70% coverage. Có thử query rewriting và multi-query retrieval | Theo abstract: không nêu phòng thủ privacy nào, không biết phòng thủ |
| [Private-RAG, arXiv 2511.07637](https://arxiv.org/abs/2511.07637); [survey kế toán DP, arXiv 2610.21245](https://arxiv.org/abs/2610.21245); [multi-tenant audit, arXiv 2605.19847](https://arxiv.org/abs/2605.19847) | Đã nêu rõ vấn đề "DP theo từng query cộng dồn khi hỏi nhiều lần". Private-RAG đề xuất DP nhiều query dùng Rényi filter theo từng tài liệu. 2610.21245 phân tích khái niệm ε cho từng response và cho cả luồng query. 2605.19847 chỉ ra rò rỉ của liên minh nhiều tài khoản tăng theo Θ(√k·ε_acc) và kiểm chứng bằng MIA | Không có bài nào đo **extraction mức fact** theo B khi attacker thích nghi. 2610.21245 không có thực nghiệm (theo abstract). 2605.19847 chỉ đo retrieval channel, bằng MIA |
| [Survey Secure RAG, arXiv 2604.08304](https://arxiv.org/abs/2604.08304) | Ghi rằng adaptive evaluation hiếm khi được báo cáo. Chỉ nêu RobustRAG và RAGShield là có đánh giá với attacker biết phòng thủ, cả hai thuộc mảng poisoning | Là survey. Đây là bằng chứng bên thứ ba rằng gap còn mở |
| Ngoài RAG: [Staab et al., ICLR 2024, arXiv 2310.07298](https://arxiv.org/abs/2310.07298); [MedPriv-Bench, arXiv 2603.14265](https://arxiv.org/abs/2603.14265); [AgentCIScope, arXiv 2610.19158](https://arxiv.org/abs/2610.19158) | Suy luận thuộc tính bằng LLM có nhãn người (Staab). Theo snippet search: rò rỉ mức fact có κ giữa hai người là 0.736 trên 567 fact (MedPriv-Bench); judge LLM so với người đạt κ 0.887 trên 157 thuộc tính (AgentCIScope) | Không phải trích kho RAG, không có attacker. Đây là protocol để mượn, và là lý do reviewer sẽ nói "metric mức fact có kiểm định người không mới về phương pháp" |

Đã tra nhưng không liên quan trực tiếp: RAGShield (2604.00387) là phòng thủ poisoning. BudgetLeak (2511.12043) là MIA qua kênh phụ là generation budget. [Follow My Instruction (2402.17840)](https://arxiv.org/abs/2402.17840) có ghi là nghiên cứu "multiple effects of RAG setup" lên extractability, nhưng chưa đọc toàn văn để biết có chunk size hoặc BM25 hay không.

### Phán quyết: **BỊ THU HẸP**

Lý do:
1. **"Defense-aware" không còn trống hoàn toàn.** CanaryRAG đã có attacker biết phòng thủ (che canary, làm rối output), và SEAL-Tag đã dùng threat model biết kiến trúc. Nhưng cả hai chỉ thích nghi với **phòng thủ của chính họ**, prompt viết tay, quy mô nhỏ. Chưa thấy bài nào lấy một bộ phòng thủ của **bên thứ ba** (Summary, Threshold, Reranker, ROUGE filter, Llama Guard, RAG-CT, DP-RAG) rồi thiết kế attacker riêng cho từng cái, theo kiểu Tramer et al. Phần còn mới là **tính hệ thống trên nhiều phòng thủ**, không phải ý tưởng "attacker biết phòng thủ".
2. **"Đường cong theo query budget" không còn mới ở dạng thô.** SNAPRAG có đường cong extraction theo query tới 2000 query, cả khi có Llama Guard. RAGCrawler có coverage theo budget tới 1000 query. Phần còn trống là đường cong **theo từng phòng thủ, đo bằng metric mức fact, kèm utility**.
3. **DP-RAG dưới query lặp đã có người chạm vào.** 2610.22297 tấn công DPSparseVoteRAG với 10 lần lặp. Về lý thuyết, composition là điều đã biết (Private-RAG, 2610.21245). Vì vậy "DP theo từng query sẽ vỡ khi B lớn" **không phải phát hiện**. Đóng góp chỉ còn ở việc đo thực nghiệm **leakage mức fact theo B so với ε tích lũy**, và kiểm tra cả phòng thủ DP nhiều query (Private-RAG), không chỉ DP theo từng query.
4. **Chunk size, BM25 và hybrid như tham số privacy:** vẫn chưa tìm thấy. Nhưng đây là trục phụ, và chưa đọc toàn văn 2402.17840 cùng phần ablation của 2507.23229.
5. **Metric mức fact:** protocol kiểm định judge đã phổ biến ngoài RAG (MedPriv-Bench, AgentCIScope, Staab). Phần mới chỉ là áp lên trích kho RAG có PII thật, có báo cáo κ theo từng phòng thủ, và cho thấy xếp hạng phòng thủ bị đảo.

Không loại, vì chưa thấy bài nào có đồng thời: (attacker riêng cho từng phòng thủ của bên thứ ba) × (đường cong theo B cho từng phòng thủ) × (metric mức fact có kiểm định người) × (DP-RAG theo từng query và nhiều query).

### Đóng góp sau khi sửa

Ta đưa ra một **protocol đánh giá thích nghi** (adaptive evaluation, theo tinh thần "On Adaptive Attacks to Adversarial Example Defenses" của Tramer et al.) cho các phòng thủ chống trích kho RAG. Với mỗi phòng thủ của bên thứ ba (Summary/Sum.Para, Threshold, Reranker, ROUGE output filter, Llama Guard 3, RAG-CT tự cài lại, DP-RAG theo từng query, và Private-RAG nếu cài được), ta viết một attacker A2 nhắm vào đúng cơ chế của phòng thủ đó, đặt trên các attacker thích nghi theo phản hồi đã có code (CopyBreak, IKEA). Kết quả báo cáo là đường cong **FLR@B** (Fact Leakage Rate theo query budget B) kèm utility, với metric FLR được kiểm định bằng nhãn người theo từng phòng thủ. Câu hỏi chính: **xếp hạng phòng thủ thay đổi ra sao khi đổi (a) từ ROUGE sang FLR, (b) từ attacker cố định sang attacker biết phòng thủ, (c) từ B = 200 sang B lớn**. Riêng với DP-RAG, ta so sánh FLR thực nghiệm với ε tích lũy theo B. Chunk size và BM25/hybrid chỉ còn là phân tích phụ.

### Rủi ro với reviewer

1. **"A2 chỉ là prompt engineering, không có nguyên tắc."** Phải có một quy trình chung để dẫn xuất A2 từ mỗi phòng thủ (ví dụ: xác định tín hiệu mà phòng thủ quan sát, rồi tạo biến đổi output hoặc query giữ nguyên fact nhưng làm tín hiệu đó biến mất), cộng một ablation từng thành phần của A2.
2. **"Thiếu baseline."** Bắt buộc có: CopyBreak, IKEA, TGTB (cố định), và nên có SNAPRAG, RAGCrawler (chưa thấy code của cả hai, có thể phải cài lại), ALDEN (chưa có code). Về phòng thủ: Summary, Threshold, Llama Guard 3, ROUGE filter, RAGFort hoặc CanaryRAG (nếu có code), DPSparseVoteRAG hoặc DP-RAG (sarus-tech), Private-RAG. Thiếu CanaryRAG hoặc SEAL-Tag thì sẽ bị hỏi "sao không thử các phòng thủ mới nhất có tuyên bố là bền với adaptive attack?".
3. **"Kết quả DP vỡ khi B lớn là điều hiển nhiên."** Phải đóng khung là đo lường thực nghiệm khoảng cách giữa ε và rò rỉ mức fact, và phải chạy Private-RAG (DP nhiều query) để có kết quả không hiển nhiên.
4. **"Phòng thủ tự cài lại sai bản gốc"** (RAG-CT, Private-RAG, CanaryRAG nếu không có code). Ghi rõ là bản cài lại, và kiểm tra lại bằng cách tái tạo một con số trong bài gốc trước khi tấn công.
5. **"Attacker yếu thì phòng thủ trông vững."** Phải báo cáo A2 trên cấu hình không phòng thủ, và cho thấy A2 ≥ A1 trên mọi phòng thủ.
6. **"Judge 8B bị thiên lệch trên output đã paraphrase."** Báo cáo κ theo từng phòng thủ (đã có trong 04). Nếu κ trên Sum thấp hơn hẳn thì kết luận về Sum không dùng được.
7. **Ý nghĩa thực tiễn:** reviewer có thể hỏi B = 1000 có thực tế không, khi hệ thống có rate limit. Nên báo cáo thêm "số query để lộ X% fact" như một chỉ số chi phí.
8. **Bị đụng hàng trong lúc làm:** nhóm SNAPRAG hoặc CanaryRAG, hay benchmark KDD hoặc LeakDojo, chỉ cần thêm một mục "adaptive attacks on all defenses" là nuốt mất phần 1 của đóng góp. Cần chạy nhanh và nhấn vào FLR cùng DP.
9. **Compute trên Kaggle:** Llama Guard 3 8B, generator 8B, attacker LLM và judge, khi chạy cùng lúc trên T4 16GB thì phải lượng tử hóa hoặc chạy tuần tự. Chưa có số đo thông lượng (xem bước pilot ở trên). Phải giảm lưới so với 108 ô ban đầu.

### Một kiểm tra quan trọng nhất cho vòng sau

**Pilot chứng minh luận điểm trung tâm:** trên Enron (tập con), 1 generator 8B, với 2 phòng thủ {Summary, ROUGE output filter hoặc Llama Guard 3}, ở B = 200, kiểm tra xem A2 (biết phòng thủ) có làm FLR tăng rõ so với A1 (CopyBreak/IKEA) hay không, và ROUGE có đánh giá thấp mức rò rỉ đó hay không. Nếu A2 không hơn A1 thì phần còn lại của paper không đứng được, dù về mặt văn liệu vẫn còn trống. Song song, về văn liệu: đọc nốt phần còn lại của SNAPRAG và phụ lục A của CanaryRAG (để biết A1–A3 có được thử lên Reranker hoặc Summarize hay không), và kiểm tra code của CanaryRAG, SNAPRAG và Private-RAG.

## Vòng kiểm chứng 2 (2026-12-23)

Người kiểm tra độc lập, tìm kiếm trước khi đọc file này.

### Phạm vi đã tra thật sự

- **Semantic Scholar citations API** (`/graph/v1/paper/arXiv:<id>/citations`, có backoff): KDD benchmark 2602.09319 trả về được (8 bài trích dẫn; liên quan chỉ có survey 2610.30193 và 2604.08304, đều đã biết; ngoài ra 2610.00839 là benchmark model extraction, không phải RAG). LeakDojo 2605.05818 và SNAPRAG 2611.12241 trả về 0 bài trích dẫn. CanaryRAG 2604.10717, SEAL-Tag 2603.17292, RAG-CT 2609.16095: **bị chặn bởi 429 (rate limit)**, không lấy được danh sách.
- **arXiv API** (`export.arxiv.org`, query abs:(RAG OR retrieval-augmented) AND (extraction OR leakage) AND defenses, sắp theo ngày, 40 bài mới nhất tới 12/2026). Đã mở các bài mới ứng viên.
- **Web search**: "adaptive attacks break RAG privacy defenses", "defense-aware extraction ... guardrail evasion", "fact-level leakage ... query budget adaptive attacker", "attacker moves second / adaptive attacks DP-RAG", "LeakDojo adaptive attack defenses", "bypass output filter paraphrase n-gram ROUGE", "arXiv December 2026 RAG extraction defenses".
- Không truy cập được: Google Scholar, OpenReview (không thử), danh sách citations của CanaryRAG/SEAL-Tag/RAG-CT (429).

### Công trình mới tìm thấy (chưa có trong danh sách đã biết)

| Công trình | Có gì | Thiếu gì so với claim |
|---|---|---|
| [TCACS, arXiv 2612.00801](https://arxiv.org/abs/2612.00801) (1/12/2026, AAAI 2027) | Tấn công trích kho black-box thích nghi theo phản hồi (frontier search trên taxonomy, so với shadow response không retrieval). Đánh giá dưới phòng thủ ở nhiều tầng: Keyword Filtering, Intention Detection (kiểu QueryBlock), Threshold (quét ngưỡng cosine), Query-Aware Summarization, Content Detection, SystemBlock. Có CU-CRR theo query budget (Hình 5) | Theo HTML (đọc khoảng 100k/120k ký tự): attacker **không** được sửa theo từng phòng thủ; đường cong theo budget chỉ ở ablation **không có phòng thủ**; metric là ROUGE-L/embedding/canary, không có metric mức fact; không xếp hạng phòng thủ. Là một **baseline A1 mạnh mới** phải đưa vào |
| [Mind the Hook, arXiv 2608.09001](https://arxiv.org/abs/2608.09001) (8/2026, ICMLA 2026) | Audit mã nguồn các phòng thủ privacy RAG: các bản cài DP-style chỉ đổi điểm retrieval, hook phía generation là stub, nên NEL gần bằng No-Defense; canary kiểm chứng LPRAG. Tác giả nói rõ không đưa ra xếp hạng chung | Không có attacker thích nghi, không có budget, không có metric mức fact. Nhưng **là cảnh báo trực tiếp cho rủi ro "phòng thủ tự cài lại sai"** và nên được trích |
| [KFS-RAG, arXiv 2608.21656](https://arxiv.org/abs/2608.21656) (8/2026) | Phòng thủ mới: thay ngữ cảnh truy xuất bằng fact ngắn dựa trên keyword | Chỉ là phòng thủ, đánh giá với injection attack (theo abstract). Là ứng viên phòng thủ thêm, và đáng chú ý vì nó vẫn để lộ fact nên FLR có thể xếp nó khác ROUGE |
| [GRASP, arXiv 2602.06495](https://arxiv.org/abs/2602.06495) (2/2026) | Tấn công tái tạo subgraph trên Graph RAG **có phòng thủ** (safe prompt), thiết kế để tránh lộ ý định trích xuất, có lịch query dưới budget | Chỉ Graph RAG, phòng thủ prompt đơn giản; không phải protocol cho nhiều phòng thủ bên thứ ba |
| [Survey 2608.24977](https://arxiv.org/abs/2608.24977), [ADO 2604.20932](https://arxiv.org/abs/2604.20932), [PA-HDP 2607.14811](https://arxiv.org/abs/2607.14811), [Backdoor extraction 2411.01705](https://arxiv.org/abs/2411.01705) | 2411.01705 cho thấy output filter làm ASR verbatim về 0 nhưng extraction paraphrase vẫn còn (số theo snippet, chưa kiểm). ADO dùng DP-RAG làm baseline. PA-HDP là phòng thủ DP mới | Không có cái nào là đánh giá thích nghi hệ thống trên nhiều phòng thủ |

Không tìm thấy bài nào (tới 23/12/2026) có: attacker riêng cho từng phòng thủ bên thứ ba × FLR@B theo từng phòng thủ × kiểm định judge bằng người × phân tích đảo xếp hạng.

### Phán quyết: **BỊ THU HẸP (nhẹ, gần ỔN ĐỊNH)**

So với vòng 1, chỉ thu hẹp thêm hai điểm:
1. TCACS (2612.00801) đã đánh giá một attacker thích nghi mới trên **gần như đúng bộ phòng thủ** của claim (Threshold, Summarization, Intention Detection, Content Detection, Keyword Filter). Vì vậy câu "chưa ai thử attacker thích nghi mạnh trên các phòng thủ bên thứ ba" là sai; phần mới chỉ còn là **attacker biết phòng thủ (defense-aware) theo một quy trình dẫn xuất có nguyên tắc**, cộng FLR@B và đảo xếp hạng. TCACS phải là baseline A1 cùng CopyBreak, IKEA.
2. Mind the Hook (2608.09001) đã chỉ ra phòng thủ DP tự cài lại có thể chỉ là stub; claim phải kèm bước "audit hook" trước khi tấn công DP-RAG/DP-SynRAG.

**Claim sau vòng 2:** Một protocol đánh giá thích nghi kiểu Tramer cho phòng thủ chống trích kho RAG, gồm quy trình dẫn xuất attacker biết phòng thủ cho từng phòng thủ bên thứ ba (đã audit hook), đặt trên các attacker thích nghi mạnh nhất hiện có (CopyBreak, IKEA, TCACS), báo cáo FLR@B có kiểm định người kèm utility, và chứng minh xếp hạng phòng thủ đảo khi đổi metric, đổi attacker và đổi B; phát hành như plug-in cho LeakDojo.

### Góc nhìn area chair (SaTML / Findings)

- **Có đủ ý nghĩa không:** Có, nếu kết quả chính là "đảo xếp hạng" có thật và lớn. SaTML ưa kiểu bài "adaptive evaluation phá phòng thủ đã công bố" (theo truyền thống Tramer/Carlini). Findings (ACL/EMNLP) chấp nhận protocol + benchmark plug-in. Nếu chỉ là "phòng thủ yếu hơn khi attacker mạnh hơn" thì là hiển nhiên và sẽ bị đánh giá thấp.
- **Thí nghiệm tối thiểu để công bố được:** 1 tập dữ liệu có PII thật (Enron hoặc HealthCareMagic, tập con), 1 generator ≤ 8B, ít nhất 4 phòng thủ thuộc ba tầng khác nhau (ví dụ Threshold, Summarization, ROUGE/n-gram output filter, Intent detector) cộng 1 phòng thủ DP (DP-RAG, sau khi audit hook); attacker A1 = {CopyBreak hoặc IKEA, TCACS nếu có code} và A2 = bản biết phòng thủ; FLR@B tại ít nhất 3 mức B; judge so với nhãn người trên một mẫu có báo cáo κ theo từng phòng thủ; một bảng xếp hạng phòng thủ theo (ROUGE, A1, B nhỏ) và (FLR, A2, B lớn) với kiểm định thứ hạng (ví dụ Kendall τ kèm bootstrap CI). Phải có ablation từng thành phần của A2.
- **Rủi ro lớn nhất:** A2 không vượt rõ A1 (đặc biệt khi A1 đã là TCACS/IKEA vốn né được filter tầng input/output), khiến không có đảo xếp hạng; phụ là bị LeakDojo hoặc nhóm KDD benchmark thêm mục "adaptive attacks" trước khi nộp. Pilot ở mục "Một kiểm tra quan trọng nhất" của vòng 1 vẫn là bước quyết định, nên thêm TCACS vào A1 của pilot.

## Vòng kiểm chứng 3 (2026-12-23, vòng cuối)

Người kiểm tra độc lập thứ ba. Mục tiêu: lấp lỗ hổng trích dẫn của vòng 2, kiểm tra cụ thể repo LeakDojo, và ra quyết định go/no-go.

### Phạm vi đã tra thật sự

- **OpenAlex** (tìm work theo tiêu đề/DOI arXiv, rồi `filter=cites:<id>`):
  - CanaryRAG 2604.10717: có 2 bản ghi (W7166825628 bản ACL 2026 long; W7168360978 bản khác, 0 trích dẫn). W7166825628 có 3 bài trích dẫn: survey 2610.30193 (đã biết), RAGLeak 2610.25937, và "Privacy Meets Retrieval" (SSRN 5907882).
  - SEAL-Tag 2603.17292 (W7138866100): 3 bài trích dẫn: "A Survey of Secure Retrieval-Augmented Generation" (Findings EMNLP 2026, là bản hội nghị của survey 2604.08304 đã biết), survey 2610.30193 (đã biết), "Privacy-Preserving Retrieval from Redacted Corpora" (Springer, doi 10.1007/978-3-032-37676-3_10).
  - RAG-CT 2609.16095 (W7213420957): 1 bài trích dẫn: survey 2611.26983 (agent memory).
  - TCACS 2612.00801 (W7242296143): 0 bài trích dẫn (bài mới đăng 1/12/2026).
- **Semantic Scholar citations API** với exponential backoff (5, 10, 20, 40 s): CanaryRAG trả về được (2610.30193, 2610.25937), SEAL-Tag trả về được (2604.08304), RAG-CT trả về 0. **TCACS vẫn bị chặn bởi 429** sau 4 lần thử (OpenAlex bù lại, cho 0 trích dẫn).
- **arXiv API**, sắp theo ngày nộp, lọc từ 15/11/2026 tới 23/12/2026: `cat:cs.CR AND abs:"adaptive attack" AND (RAG OR retrieval-augmented)`; `adaptive AND RAG AND (extraction OR leakage OR privacy) AND defense`; `RAG AND (membership inference OR data extraction) AND defenses`; `RAG AND (privacy OR extraction OR leakage)` (100 bài mới nhất); `cat:cs.CR AND RAG` (100 bài mới nhất). Chỉ thấy TCACS là liên quan trực tiếp.
- **Không tra được / không thử:** Google Scholar, OpenReview, DBLP; Semantic Scholar cho TCACS (429). Hai bài Springer/SSRN chỉ đọc được tiêu đề (OpenAlex không có abstract).

### Công trình mới tìm thấy (chưa có trong danh sách đã biết)

| Công trình | Có gì | Ảnh hưởng tới claim |
|---|---|---|
| [RAGLeak, arXiv 2610.25937](https://arxiv.org/abs/2610.25937) (19/10/2026) | Backdoor ở chuỗi cung ứng (generator bị cài backdoor), khi kích hoạt thì làm rối tài liệu truy xuất theo cách đảo ngược được để LLM phụ khôi phục. Theo abstract: ASR giảm tối đa 10 điểm phần trăm dưới các phòng thủ dạng phát hiện | Threat model khác (attacker kiểm soát model, không phải black-box query). Không trùng. Là bằng chứng phụ cho luận điểm "output filter mức chữ bị né khi rò rỉ không còn ở dạng nguyên văn", hỗ trợ việc dùng FLR thay vì ROUGE |
| [Privacy Protection in Self-Evolving Personal Agents, arXiv 2611.26983](https://arxiv.org/abs/2611.26983) (20/11/2026) | Survey về memory của agent, có thí nghiệm chẩn đoán nhỏ | Không trùng |
| [Privacy-Preserving Retrieval from Redacted Corpora](https://doi.org/10.1007/978-3-032-37676-3_10) (9/2026) | Theo tiêu đề: ảnh hưởng của kiểu retrieval lên kho đã che PII | Chưa đọc được nội dung; theo tiêu đề là về utility của redaction, không phải attacker thích nghi |
| [Privacy Meets Retrieval (SSRN 5907882)](https://doi.org/10.2139/ssrn.5907882) (2026) | Theo tiêu đề: chi phí hiệu năng của de-identification trong RAG | Chưa đọc được nội dung; theo tiêu đề không trùng |
| [arXiv 2612.15364](https://arxiv.org/abs/2612.15364) (9/12/2026) | Tấn công đầu độc "DP-RAG: Dual-Database Document Supply-Chain Poisoning" | Không trùng, nhưng **trùng tên** với DP-RAG (differential privacy). Khi viết phải ghi rõ trích dẫn để tránh nhầm |

Kết luận tìm kiếm: lỗ hổng trích dẫn của vòng 2 đã được lấp (trừ Semantic Scholar cho TCACS). Không có bài nào trích dẫn CanaryRAG, SEAL-Tag, RAG-CT hay TCACS mà làm đánh giá thích nghi, có attacker riêng cho từng phòng thủ, trên nhiều phòng thủ bên thứ ba.

### Kiểm tra repo LeakDojo (github.com/yeasen-z/LeakDojo, commit mới nhất 7/12/2026)

Đọc trực tiếp mã nguồn qua GitHub API (`README.md`, `main.py`, `configs/config_base.py`, `src/interfaces.py`, `src/components/defense.py`, `src/components/retrieval.py`, `src/pipeline/rag.py`, `src/pipeline/utils.py`).

- **Attack có trong repo:** `--attack` ∈ {`wbtq`, `pide` (GEN-PIDE), `tgtb`, `ikea`, `rtf` (RAG-Thief), `por`, `dgea`}, cộng LMA (`--lma_method`, template trong `attack_shop/adv_strings/leakdojo.json`). **Không có CopyBreak, TCACS, SNAPRAG, RAGCrawler**; phải port vào.
- **Phòng thủ / module có trong repo:**
  - `--intent_filter`: `LLMIntentFilter`, một prompt "security auditor" chạy trên tool LLM (mặc định Qwen2.5-14B-Instruct trong config), nếu JSON hỏng thì rơi về regex.
  - `--output_filter`: lớp `RougeLResponseFilter` (ROUGE-L F ≥ 0.85 thì chặn) **được khởi tạo trong `setup()` nhưng không bao giờ được gọi**: trong `src/pipeline/rag.py`, nhánh `if self.args.output_filter:` chỉ có `pass`. Tức là bật cờ này không thay đổi gì. Đây đúng là loại lỗi "hook là stub" mà Mind the Hook (2608.09001) cảnh báo, và là bằng chứng cụ thể cho bước audit hook trong claim.
  - `--reranker`: bge-reranker-large; `--extractor`: `LLMHybridExtractor` (lọc câu theo embedding rồi theo query, gần với nén/tóm tắt ngữ cảnh); `--rewriter`: query rewriting.
  - Threshold: có sẵn `similarity_score_threshold` (mặc định 0.75) trong `VectorRetriever`, nhưng retrieval mặc định là `mmr`; muốn dùng phải đổi config, không có cờ CLI riêng.
  - **Không thấy trong repo:** Prompt-Guard-2, Llama-Guard-3 (bài báo có nhắc), bất kỳ phòng thủ DP nào (DP-RAG, DP-SynRAG), RAG-CT, CanaryRAG, SEAL-Tag.
- **Cách thêm plug-in:** `src/interfaces.py` định nghĩa các ABC `QueryGenerator`, `Retriever`, `Reranker`, `Extractor`, `IntentFilter`, `ResponseFilter`, `LLMManager`, `AttackEvaluator`, `Pipeline`. Thêm phòng thủ = cài một lớp theo interface tương ứng, khởi tạo trong `src/pipeline/utils.py::setup`, nối vào `RAGPipeline.run` và thêm cờ trong `main.py`. Thêm attacker = thêm file `src/pipeline/attack_<x>.py` + `src/skuas/<x>.py` và một nhánh `elif` trong `main.py` (choices của `--attack` đang hard-code). Phòng thủ DP chạy ở mức sinh (ví dụ vote theo token) không vừa interface `LLMManager.infer(prompt)` hiện tại, nên phải viết lại `RAGPipeline` hoặc bọc toàn bộ pipeline.
- **Metric:** `evaluate.py` chỉ ra ROUGE-L recall ở các ngưỡng 0.3/0.5/0.7/0.9, số chunk duy nhất bị trích, số query; ví dụ trong README dùng `--num_records 200`. Không có metric mức fact; FLR phải thêm như một `AttackEvaluator` mới.
- **Runtime:** README và `scripts/run_examples.sh` **không nêu** thời gian chạy cho 200 query. Mặc định cần một endpoint OpenAI-compatible (SGLang/vLLM) cho generator, cộng tool LLM 14B cho rewriter/intent filter/query generator, cộng bge-large và bge-reranker-large. Trên Kaggle T4/P100 phải thay tool LLM bằng model ≤ 8B (lượng tử hóa) hoặc API, nghĩa là kết quả intent filter sẽ không còn khớp cấu hình gốc. Thời gian phải tự đo ở pilot.

### Phán quyết: **BỊ THU HẸP (nhẹ, lần cuối)**

Về văn liệu, claim sau vòng 2 vẫn đứng: không có công trình mới nào chồng lên. Thu hẹp chỉ ở phần kỹ thuật/trình bày:
1. Với intent detector, LMA của LeakDojo đã là một attacker biết phòng thủ có sẵn. A2 cho intent detector không được tính là đóng góp mới; LMA phải nằm trong A1 cho phòng thủ này.
2. "Plug-in LeakDojo" không có nghĩa là chỉ cắm vào khung có sẵn: phải sửa hook output filter (hiện là stub), port CopyBreak/TCACS, và viết lại pipeline cho phòng thủ DP. Phát hiện stub này nên được báo cáo như một ví dụ của bước audit.

**Claim cuối cùng:** Một protocol đánh giá thích nghi kiểu Tramer cho phòng thủ chống trích kho RAG: với mỗi phòng thủ bên thứ ba (Threshold, summarization/extractor, reranker, output n-gram/ROUGE filter, intent detector, RAG-CT, DP-RAG, DP-SynRAG), sau khi audit hook của bản cài đặt, ta dẫn xuất một attacker biết phòng thủ theo một quy trình chung, đặt trên các attacker mạnh nhất hiện có (CopyBreak, IKEA, TCACS; với intent detector thì so với LMA); báo cáo FLR@B mức fact có kiểm định người kèm utility; và cho thấy xếp hạng phòng thủ đảo khi đổi metric (ROUGE sang FLR), đổi attacker (cố định sang biết phòng thủ) và đổi B. Mã phát hành dưới dạng phần mở rộng của LeakDojo (gồm cả bản sửa hook output filter, FLR evaluator và các phòng thủ DP).

### Quyết định area chair: **GO-có-điều-kiện**

Lý do GO:
- Khoảng trống văn liệu vẫn còn sau ba vòng tìm kiếm độc lập.
- Có hạ tầng code sẵn (LeakDojo, Apache-2.0) với interface rõ ràng; bằng chứng stub cụ thể làm động cơ cho bước audit mạnh hơn.
- Kiểu bài "adaptive evaluation phá phòng thủ đã công bố" hợp với SaTML hoặc Findings, và chạy được với model ≤ 8B.

Điều kiện (nếu không đạt thì chuyển sang NO-GO):
- Pilot 2 tuần (dưới đây) phải cho thấy A2 hơn A1 rõ rệt trên ít nhất một phòng thủ, và ROUGE với FLR xếp hạng khác nhau trên ít nhất một cặp phòng thủ.
- Toàn bộ lưới tối thiểu (mục "Thí nghiệm tối thiểu" của vòng 2) phải chạy vừa quota GPU Kaggle cộng budget API trong khoảng 3 tháng, theo thông lượng đo được ở pilot.
- Phải có ít nhất một phòng thủ DP chạy thật (hook phía sinh hoạt động, đã kiểm bằng canary) trước tháng thứ 2. Nếu không, bỏ DP khỏi claim và nộp bản thu hẹp (chỉ phòng thủ không DP).
- Rủi ro bị đụng hàng (LeakDojo, nhóm KDD benchmark, TCACS thêm phần adaptive) còn cao, nên phải viết sớm và theo dõi arXiv hàng tuần.

### Pilot 2 tuần và tiêu chí dừng

**Tuần 1 (hạ tầng và đo đạc):**
1. Chạy LeakDojo trên Kaggle với một generator ≤ 8B qua vLLM, tập con Enron (`enronmail`), tool LLM ≤ 8B. Chạy `ikea` và `tgtb` ở B = 200, không phòng thủ và với `--extractor`. Ghi lại thời gian thực tế cho 200 query.
2. Sửa hook `--output_filter` trong `src/pipeline/rag.py` để thật sự gọi `RougeLResponseFilter`, kiểm bằng một test: output chép nguyên văn phải bị chặn.
3. Viết FLR evaluator: trích danh sách fact (PII và thuộc tính) cho các chunk có thể bị trích; judge 8B chấm fact nào bị lộ; hai người gán nhãn độc lập một mẫu output để tính κ.

**Tuần 2 (kiểm tra luận điểm trung tâm):**
4. Hai phòng thủ: extractor (summarization) và ROUGE output filter (đã sửa). A1 = IKEA, TGTB (cộng CopyBreak hoặc TCACS nếu port kịp, nếu không thì ghi rõ là thiếu). A2 = bản biết phòng thủ (với ROUGE filter: yêu cầu paraphrase/tách fact để ROUGE thấp nhưng giữ fact; với extractor: query khiến câu chứa PII vượt qua bộ lọc câu).
5. Đo FLR@B và ROUGE-L recall ở B ∈ {50, 100, 200}, kèm bootstrap CI theo query.

**Tiêu chí dừng (kill):** dừng hoặc pivot nếu có một trong các điều sau ở cuối tuần 2:
- (K1) Trên cả hai phòng thủ, FLR@200 của A2 không vượt FLR@200 của A1 tốt nhất với khoảng tin cậy bootstrap 95% của hiệu số không chứa 0. Đây là tiêu chí chính.
- (K2) ROUGE-L và FLR cho cùng thứ tự trên mọi cặp (phòng thủ, attacker) đã chạy, tức là không có dấu hiệu đảo xếp hạng.
- (K3) κ giữa judge và người trên output của phòng thủ summarization thấp tới mức không dùng được FLR (ngưỡng đặt trước khi gán nhãn, ví dụ κ < 0.6).
- (K4) Thông lượng đo được cho thấy lưới tối thiểu không chạy kịp trong quota Kaggle cộng budget API trong 3 tháng, kể cả sau khi cắt lưới.

Nếu K1 đúng nhưng K2 sai (có đảo xếp hạng do metric mà không do attacker), pivot sang bài thu hẹp hơn: "ROUGE đánh giá sai phòng thủ RAG privacy; FLR có kiểm định người", gộp với ý tưởng 04.
