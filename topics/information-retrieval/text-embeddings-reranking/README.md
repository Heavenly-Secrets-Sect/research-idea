---
title: "Chủ đề: Text embedding và reranking"
type: topic
topic: information-retrieval/text-embeddings-reranking
status: active
owner:
date: 2026-12-23
---

# Text embedding và reranking

- **Text embedding (bi-encoder):** mô hình mã hóa riêng query và document thành một vector (single-vector), rồi so bằng cosine hoặc tích vô hướng. Huấn luyện chủ yếu bằng *contrastive learning* (kéo cặp liên quan lại gần, đẩy *hard negative*, tức mẫu trông giống nhưng không liên quan, ra xa), thường theo hai giai đoạn: pre-train trên cặp văn bản yếu rồi fine-tune trên dữ liệu có nhãn (E5, GTE, BGE).
- **LLM-based embedder:** dùng LLM decoder-only (Mistral, LLaMA, Qwen) làm backbone embedding, thường bỏ causal mask hoặc đổi cách pooling (E5-Mistral, LLM2Vec, NV-Embed, GritLM). Mạnh hơn trên MTEB nhưng tốn bộ nhớ và độ trễ hơn mô hình cỡ BERT.
- **Late interaction (multi-vector):** giữ một vector cho mỗi token và chấm điểm bằng MaxSim giữa token query và token document (ColBERT, XTR; M3 có chế độ multi-vector). Chính xác hơn single-vector nhưng tốn chỗ lưu index.
- **Reranker:** chấm lại top-k ứng viên từ retriever. *Cross-encoder* đọc chung query và document; *LLM reranker* xếp hạng theo kiểu *pointwise* (từng document), *listwise* (cả danh sách, như RankGPT) hoặc có suy luận lúc test (*test-time compute*, như Rank1).
- **Đánh giá:** MTEB/MMTEB (nhiều tác vụ embedding, nhiều ngôn ngữ), *instruction-following retrieval* (query kèm chỉ dẫn chi tiết về thế nào là liên quan: FollowIR, Promptriever), *reasoning-intensive retrieval* (cần suy luận mới tìm đúng tài liệu: BRIGHT).

**Phạm vi:** chủ đề này xét mô hình embedding, reranker và benchmark đánh giá chúng (tầng truy xuất). Agent tự lập kế hoạch tìm kiếm nhiều bước, RL cho tìm kiếm (Search-R1) và benchmark kiểu BrowseComp thuộc [deep-research-agents](../deep-research-agents/README.md). Retrieval trên ảnh tài liệu (ColPali) thuộc [document-understanding](../../multimodal-lvlm/document-understanding/README.md). Rò rỉ dữ liệu từ kho RAG thuộc [rag-privacy](../../llm-security-privacy/rag-privacy/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs/html, OpenAlex để kiểm venue). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue lấy từ comment trên trang arXiv; chỗ nào ghi "theo OpenAlex" là trang arXiv không ghi venue và venue lấy từ bản ghi OpenAlex (location là kỷ yếu hội nghị).

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Embedding nền | [E5, arXiv 2212.03533](https://arxiv.org/abs/2212.03533) (arXiv 2022, chưa thấy venue; trước phạm vi 2023 nhưng là nền) | Contrastive với giám sát yếu trên tập cặp CCPairs. Mô hình đầu tiên vượt BM25 trên BEIR zero-shot mà không dùng dữ liệu nhãn; đánh giá trên 56 dataset BEIR và MTEB |
| Embedding nền | [GTE, arXiv 2308.03281](https://arxiv.org/abs/2308.03281) (arXiv 2023, chưa thấy venue) | Contrastive nhiều giai đoạn trên hỗn hợp dữ liệu lớn. GTE-base 110M vượt API embedding của OpenAI và mô hình lớn hơn 10 lần trên MTEB |
| Embedding nền | [C-Pack/BGE, arXiv 2309.07597](https://arxiv.org/abs/2309.07597) (SIGIR 2024) | Gói tài nguyên embedding tiếng Trung: C-MTEB (6 tác vụ, 35 dataset), dữ liệu huấn luyện C-MTP, họ mô hình C-TEM (BGE). Vượt các embedding tiếng Trung trước đó tới +10% trên C-MTEB lúc phát hành |
| Embedding đa ngôn ngữ | [M3-Embedding, arXiv 2402.03216](https://arxiv.org/abs/2402.03216) (Findings ACL 2024, theo OpenAlex) | Một mô hình làm cả dense, multi-vector và sparse retrieval, hơn 100 ngôn ngữ, đầu vào tới 8.192 token. Self-knowledge distillation gộp điểm của ba chế độ làm tín hiệu thầy |
| LLM embedder | [E5-Mistral, arXiv 2401.00368](https://arxiv.org/abs/2401.00368) (ACL 2024) | Sinh dữ liệu tổng hợp bằng LLM độc quyền cho hàng trăm nghìn tác vụ embedding ở 93 ngôn ngữ, fine-tune LLM decoder-only dưới 1k bước. Kết hợp dữ liệu nhãn đạt SOTA trên BEIR và MTEB |
| LLM embedder | [LLM2Vec, arXiv 2404.05961](https://arxiv.org/abs/2404.05961) (COLM 2024) | Ba bước: bật bidirectional attention, masked next token prediction, contrastive không giám sát. Thử trên 4 LLM 1.3B–8B; SOTA không giám sát trên MTEB |
| LLM embedder | [NV-Embed, arXiv 2405.17428](https://arxiv.org/abs/2405.17428) (ICLR 2025 Spotlight) | Latent attention pooling, bỏ causal mask, contrastive instruction-tuning hai giai đoạn. Đứng số 1 MTEB (56 tác vụ) lúc 24/5 và 30/8/2024 |
| LLM embedder | [GritLM, arXiv 2402.09906](https://arxiv.org/abs/2402.09906) (ICLR 2025, theo OpenAlex) | Một mô hình làm cả sinh văn bản và embedding, phân biệt bằng instruction. GritLM 7B SOTA trên MTEB trong mô hình mở lúc đó; RAG cho tài liệu dài nhanh hơn trên 60% |
| Benchmark | [MTEB, arXiv 2210.07316](https://arxiv.org/abs/2210.07316) (EACL 2023, theo OpenAlex) | Benchmark embedding nhiều tác vụ (retrieval, clustering, classification, STS, reranking...), nền cho leaderboard |
| Benchmark | [MMTEB, arXiv 2502.13595](https://arxiv.org/abs/2502.13595) (ICLR 2025) | Hơn 500 tác vụ, hơn 250 ngôn ngữ, có instruction following, tài liệu dài, code. Mô hình công khai tốt nhất là multilingual-e5-large-instruct chỉ 560M tham số. Có phương pháp downsample giữ thứ hạng |
| Benchmark tiếng Việt | [VN-MTEB, arXiv 2507.21500](https://arxiv.org/abs/2507.21500) (Findings EACL 2026, theo OpenAlex) | 41 dataset, 6 tác vụ, **dịch từ MTEB** bằng pipeline LLM + embedding lọc chất lượng. Mô hình lớn dùng RoPE vượt mô hình dùng absolute positional embedding |
| Benchmark tiếng Việt | ["Which Works Best for Vietnamese?", DOI 10.18653/v1/2026.findings-eacl.110](https://doi.org/10.18653/v1/2026.findings-eacl.110) (Findings EACL 2026; chưa thấy bản arXiv) | So lexical, dense, hybrid trên 6 miền thật (giáo dục, pháp luật, y tế, chăm sóc khách hàng, đời sống, Wikipedia), thêm 2 dataset mới (tư vấn tuyển sinh, chăm sóc khách hàng). Nhấn query không trang trọng, tài liệu nhiễu. (Kết quả tìm kiếm còn ghi có late-interaction và neural-sparse, 10 dataset; abstract trên OpenAlex chỉ nêu lexical, dense, hybrid) |
| Benchmark tiếng Việt | [VCS, arXiv 2503.07470](https://arxiv.org/abs/2503.07470) (PACLIC 38, 2024) | Benchmark Vietnamese Context Search cho retrieval và reranking, kèm hàm mục tiêu mới dựa trên InfoNCE và phân tích ảnh hưởng temperature |
| Reranker tiếng Việt | [ViRanker, arXiv 2509.09131](https://arxiv.org/abs/2509.09131) (arXiv 2025, chưa thấy venue) | Cross-encoder trên BGE-M3 + Blockwise Parallel Transformer, 8 GB dữ liệu, hard negative lai. Trên MMARCO-VI vượt baseline đa ngôn ngữ, sát PhoRanker. Abstract không ghi số |
| Instruction-following | [FollowIR, arXiv 2403.15246](https://arxiv.org/abs/2403.15246) (NAACL 2025, theo OpenAlex) | Dùng narrative của TREC làm chỉ dẫn, metric cặp p-MRR. Retriever hiện có dùng instruction như từ khóa; FollowIR-7B học được sau fine-tune |
| Instruction-following | [Promptriever, arXiv 2409.11136](https://arxiv.org/abs/2409.11136) (ICLR 2025, theo OpenAlex) | Bi-encoder nhắc được như LM, huấn luyện trên gần 500k mẫu instruction từ MS MARCO. +14.3 p-MRR trên FollowIR, +12.9 Robustness@10 trên InstructIR |
| Instruction-following | [mFollowIR, arXiv 2501.19264](https://arxiv.org/abs/2501.19264) (ECIR 2025) | FollowIR đa ngôn ngữ (Nga, Trung, Ba Tư) từ TREC NeuCLIR. Retriever học trên tiếng Anh chuyển khá tốt sang cross-lingual nhưng giảm rõ ở thiết lập đa ngôn ngữ |
| Reasoning-intensive | [BRIGHT, arXiv 2407.12883](https://arxiv.org/abs/2407.12883) (ICLR 2025, theo OpenAlex và trang ICLR proceedings) | 1.384 query thật (kinh tế, tâm lý, toán, code). Mô hình đứng đầu MTEB (59.0 nDCG@10) chỉ đạt 18.3 nDCG@10. Suy luận tường minh về query tăng tới 12.2 điểm |
| Reasoning-intensive | [ReasonIR, arXiv 2504.20595](https://arxiv.org/abs/2504.20595) (arXiv 2025, chưa thấy venue) | Retriever 8B huấn luyện bằng query khó tổng hợp kèm hard negative. BRIGHT 29.9 nDCG@10 không reranker, 36.9 có reranker |
| Reasoning-intensive | [Lighting the Way for BRIGHT, arXiv 2509.02558](https://arxiv.org/abs/2509.02558) (SIGIR 2026 Reproducibility Track) | BM25 có trọng số phía query (BM25Q) là baseline lexical mạnh nhất trên query dài; phát hiện lỗi chất lượng dữ liệu trong corpus BRIGHT. Lợi ích BM25Q chủ yếu riêng cho BRIGHT |
| LLM reranker | [RankGPT, arXiv 2304.09542](https://arxiv.org/abs/2304.09542) (EMNLP 2023) | ChatGPT/GPT-4 xếp hạng listwise cạnh tranh hoặc vượt mô hình có giám sát; tập NovelEval chống contamination; distill thành mô hình 440M vượt mô hình có giám sát 3B trên BEIR |
| LLM reranker | [RepLLaMA/RankLLaMA, arXiv 2310.08319](https://arxiv.org/abs/2310.08319) (SIGIR 2024, theo OpenAlex) | Fine-tune LLaMA làm dense retriever và pointwise reranker trên MS MARCO; biểu diễn được cả tài liệu dài không cần cắt đoạn |
| LLM reranker | [Rank1, arXiv 2502.18418](https://arxiv.org/abs/2502.18418) (COLM 2025) | Reranker dùng test-time compute, distill từ hơn 600k vết suy luận của R1 trên MS MARCO. Mạnh trên tập reasoning và instruction following; bản quantized vẫn tốt |
| Late interaction | [XTR, arXiv 2304.01982](https://arxiv.org/abs/2304.01982) (NeurIPS 2023) | Huấn luyện để lấy token quan trọng trước, chấm điểm chỉ bằng token đã lấy; giai đoạn chấm rẻ hơn ColBERT 2–3 bậc độ lớn; +2.8 nDCG@10 trên BEIR |
| Giới hạn lý thuyết | [LIMIT, arXiv 2508.21038](https://arxiv.org/abs/2508.21038) (ICLR 2026) | Số tập top-k có thể trả về bị chặn bởi số chiều embedding. Dataset LIMIT với query rất đơn giản làm các mô hình SOTA thất bại; kêu gọi vượt khỏi single-vector |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **BRIGHT, arXiv 2407.12883 (ICLR 2025).** Thước đo chuẩn cho reasoning-intensive retrieval, có code và dữ liệu; nền cho EMB1 (bản tiếng Việt). Đọc kèm 2509.02558 để biết lỗi dữ liệu cần tránh.
2. **Rank1, arXiv 2502.18418 (COLM 2025).** Công thức distill reranker suy luận rẻ (dữ liệu công khai, có bản quantized); nền cho EMB2.
3. **VN-MTEB, arXiv 2507.21500 (Findings EACL 2026).** Benchmark tiếng Việt lớn nhất hiện có nhưng dịch máy; điểm xuất phát cho EMB3 (kiểm tra artifact dịch).

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra: OpenReview API (`/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission`, 25 kết quả đầu mỗi truy vấn) và arXiv API (bài nộp 2026-09-01 → 2026-12-23, có đọc trường comment). Truy vấn đánh số ở mục C của [gaps.md](gaps.md). Chỉ đọc abstract. Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Reranker chuyên một ngôn ngữ | [What Helps and What Does Not: A Reproducible Recipe for Training Language-Specific Cross-Encoder Rerankers](https://openreview.net/forum?id=6AqYtLYcHL) | ARR Aug 2026 submission (công khai trên OpenReview) | Công thức huấn luyện cross-encoder 150M trên encoder của một ngôn ngữ đích (abstract không nêu tên ngôn ngữ): chia tập chống rò rỉ, lọc nhất quán, khai thác hard negative có tính false negative, contrastive theo dataset. Trên benchmark 9 dataset kiểm soát contamination, mô hình 150M hơn Qwen3-Reranker 596M, ngang jina-reranker-v3, kém baseline mở mạnh nhất 2.6 NDCG@10. Ablation: hard negative mang phần lớn lợi ích (khoảng 10 NDCG@10), 8 negative mỗi query là đủ; lọc nhất quán không giúp |
| Mô hình suy luận làm nền embedding | [Do Reasoning Models Enhance Embedding Models?](https://openreview.net/forum?id=WWhzFRjakH) | ICLR 2027 submission, đang review | Khởi tạo embedder từ backbone đã RLVR không có lợi nhất quán so với backbone gốc trên MTEB Multilingual, MTEB Code, BRIGHT: chênh lệch trung bình tuyệt đối tối đa 0.67 điểm |
| Retriever cho retrieval cần suy luận | [Revela+: Adapting Multi-Stage Language Modeling Training for Reasoning Retrieval](https://openreview.net/forum?id=AASji9xXIz) | ICLR 2027 submission, đang review | Huấn luyện dense retriever qua cả ba giai đoạn pretrain, SFT, preference tuning của LM mà không có loss xếp hạng; hiệu năng trung bình trên BRIGHT và BEIR tăng ở cả hai lần chuyển giai đoạn, trên 5 encoder thuộc 2 họ mô hình |
| Retriever vòng lặp theo độ sâu | [Loop2Vec, arXiv 2612.07682](https://arxiv.org/abs/2612.07682) | arXiv 2026-12, ghi "Under review at ECIR 2027" | Biến LLM lặp theo độ sâu (looped) thành retriever cho retrieval cần suy luận; trên Ouro, số vòng lặp và thinking token cho kết quả ngang nhau, ghép hai thứ không thêm lợi |
| Hard negative cho instruction-following retrieval | [Natural Hard-Negative Mining from Positives for Instruction-Following Retrieval](https://openreview.net/forum?id=Xzyw3rhZSz) | ARR Oct 2026 submission (công khai trên OpenReview) | Dùng chính passage dương làm hard negative dưới chỉ dẫn khác; từ MS MARCO tạo gần 7K mẫu. Embedder 568M–4B fine-tune trên tập này mạnh trên InstructIR và FollowIR, ngang hoặc hơn retriever lớn hơn nhiều |
| Instruction-aware không cần huấn luyện | [Lend Me Your Eyes: Instruction-Aware Text Embeddings via Attention Relay](https://openreview.net/forum?id=5bCiKjG6tC) | ICLR 2027 submission, đang review | Chuyển trọng số attention của một LLM instruction-tuned sang attention của embedder; với 6 LLM (Qwen3, Llama 3.1, OLMo 3) và 10 embedder khác tokenizer, cỡ, pooling, gần như mọi tổ hợp trở nên instruction-aware |
| Benchmark retrieval cần suy luận xã hội | [Social-BRIGHT: Benchmarking Socially Grounded Reasoning in Information Retrieval](https://openreview.net/forum?id=oRfHyMtGIn) | ARR Oct 2026 submission (công khai trên OpenReview) | 1,942 query, 6 tác vụ, mỗi query có tài liệu đúng và một hard negative cùng chủ đề nhưng sai điều kiện xã hội. Hệ thống mạnh thường đưa tài liệu đúng vào top nhưng hay xếp hard negative cao hơn; huấn luyện theo hướng suy luận lúc giúp lúc hại; chỉ reranker lớn nhất cải thiện được |
| LLM reranker hiệu quả | [AREA: Adaptive Relevance Evidence Allocation For Efficient LLM Reranking](https://openreview.net/forum?id=GgKxm3egaa) | ICLR 2027 submission, đang review | Học chỗ nào cần giữ biểu diễn đầy đủ và mỗi cặp cần bao nhiêu tính toán. BRIGHT: 30.21 nDCG@10 ở tỷ lệ giữ trung bình 0.49, so với 30.10 của bản đầy đủ, tăng tốc 1.33 lần |
| Căn chỉnh đa ngôn ngữ | [Improving Multilingual Semantic Alignment with Multi-Positive Contrastive Learning for Information Retrieval](https://openreview.net/forum?id=s3p9wtHvzI) | ICLR 2027 submission, đang review | Tài liệu liên quan ở một số ngôn ngữ bị xếp thấp hơn bản song song ở ngôn ngữ khác. MuSA căn chỉnh embedding tài liệu song song; trên 13 embedder, giảm độ sâu cần để lấy đủ tài liệu liên quan tới 84.62% |
| Retrieval pháp lý tiếng Việt | [ViLegalExpert, arXiv 2609.39189](https://arxiv.org/abs/2609.39189) | arXiv 2026-09-30, chưa thấy venue | Hơn 172K câu hỏi từ tư vấn thật giữa người dân và luật sư, 34 lĩnh vực, có câu trả lời và bằng chứng pháp lý do chuyên gia kiểm. Hybrid retrieval tốt nhất; ánh xạ câu hỏi tự nhiên sang điều luật vẫn khó |

## Liên hệ với chủ đề khác
- [deep-research-agents](../deep-research-agents/README.md): agent tìm kiếm nhiều bước dùng retriever và reranker của chủ đề này làm công cụ; ReasonIR báo cải thiện RAG trên MMLU, GPQA.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): retriever quyết định tài liệu nào bị lộ; ở đây chỉ xét chất lượng truy xuất.
- [knowledge-editing](../../llm-factuality/knowledge-editing/README.md): editing dựa trên retrieval (MeLLo, CLEVER-CKE) cần retriever lấy đúng fact đã sửa, kể cả cross-lingual.
- [long-context](../../llm-evaluation/long-context/README.md): so sánh LC và RAG phụ thuộc chất lượng retriever.
- [document-understanding](../../multimodal-lvlm/document-understanding/README.md): ColPali là late interaction trên ảnh trang tài liệu.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): reranker suy luận (Rank1) distill từ mô hình suy luận kiểu R1.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tokenizer, dấu thanh và query không dấu ảnh hưởng embedding tiếng Việt (EMB1–EMB3).
