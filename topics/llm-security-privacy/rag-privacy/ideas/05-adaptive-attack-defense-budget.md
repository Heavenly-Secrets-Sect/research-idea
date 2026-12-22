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
