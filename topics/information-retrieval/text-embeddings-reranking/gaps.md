---
title: Gap của text embedding và reranking
type: gap-analysis
topic: information-retrieval/text-embeddings-reranking
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: text embedding và reranking

**Phạm vi đã tra (2026-12-23):** 6 lần web search: (1) "Vietnamese text embedding benchmark retrieval reranker arXiv 2025 2026", (2) "reasoning-intensive retrieval BRIGHT reranker 2026 arXiv embedding", (3) "Vietnamese reranker cross-encoder LLM listwise reranking Vietnamese retrieval 2025 2026", (4) "multilingual instruction-following retrieval benchmark mFollowIR reasoning retrieval non-English 2025", (5) "multilingual reasoning-intensive retrieval benchmark BRIGHT translated languages 2025 2026 arXiv", (6) "Vietnamese reasoning-intensive OR instruction-following retrieval benchmark embedding LLM reranker". Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API; venue không có trên arXiv thì tra OpenAlex (api.openalex.org, tìm theo tên bài). DBLP chặn truy cập tự động trong phiên này nên không dùng. Chỉ đọc abstract, chưa đọc toàn văn. Một số bài chỉ thấy trong kết quả tìm kiếm, chưa mở trang abs nên không đưa vào bảng chính: DIVER 2508.07995 (có mở metadata, chưa đọc abstract đầy đủ), Reranker-Guided Search 2509.07163, RAR-b 2404.06347, NeuCLIRBench 2511.14758, survey reasoning-intensive retrieval ACL 2026 (aclanthology 2026.acl-long.1949), Vietnamese legal retrieval 2507.14619 và 2409.13699, ViLegalExpert (chỉ thấy trên OpenAlex). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Embedding đa năng bằng contrastive nhiều giai đoạn | Đã lấp | E5 2212.03533, GTE 2308.03281, BGE/C-Pack 2309.07597, M3 2402.03216 |
| Dùng LLM decoder-only làm embedder | Đã lấp | E5-Mistral 2401.00368, LLM2Vec 2404.05961, NV-Embed 2405.17428, GritLM 2402.09906 |
| Benchmark embedding nhiều tác vụ, nhiều ngôn ngữ | Đã lấp | MTEB 2210.07316, MMTEB 2502.13595 |
| Benchmark embedding và retrieval tiếng Việt | Lấp một phần | VN-MTEB 2507.21500 (dịch từ MTEB), ViRE ("Which Works Best for Vietnamese?", Findings EACL 2026), VCS 2503.07470 |
| Retriever làm theo instruction | Đã có (chủ yếu tiếng Anh) | FollowIR 2403.15246, Promptriever 2409.11136; đa ngôn ngữ: mFollowIR 2501.19264 (Nga, Trung, Ba Tư) |
| Retrieval cần suy luận | Đã có (tiếng Anh) | BRIGHT 2407.12883, ReasonIR 2504.20595, baseline tái lập 2509.02558 |
| LLM reranker listwise, pointwise, có suy luận | Đã lấp (tiếng Anh) | RankGPT 2304.09542, RankLLaMA 2310.08319, Rank1 2502.18418 |
| Reranker tiếng Việt | Lấp một phần (cross-encoder) | ViRanker 2509.09131; model card AITeamVN/Vietnamese_Reranker (theo kết quả tìm kiếm, chưa mở) |
| Giới hạn của single-vector embedding | Đã có | LIMIT 2508.21038; late interaction XTR 2304.01982 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **EMB1** | **Benchmark retrieval cần suy luận và làm theo instruction cho tiếng Việt, viết gốc (không dịch).** Query thật từ diễn đàn học tập, tư vấn pháp luật, lập trình tiếng Việt, kèm chỉ dẫn thay đổi tiêu chí liên quan (kiểu FollowIR, đo p-MRR) và tài liệu cần suy luận mới khớp (kiểu BRIGHT) | VN-MTEB dịch từ MTEB nên không có tác vụ reasoning; ViRE và VCS là retrieval thông thường. mFollowIR không có tiếng Việt. Không thấy bản BRIGHT dịch hay viết cho tiếng Việt, cũng không thấy benchmark instruction-following tiếng Việt trong các nguồn đã tra (search 2026-12-23, truy vấn (5), (6)) | chưa viết |
| **EMB2** | **Reranker suy luận nhỏ cho tiếng Việt.** Distill vết suy luận kiểu Rank1 sang mô hình 1.5–4B (Qwen) cho tiếng Việt, so với cross-encoder (ViRanker, bge-reranker-v2-m3) về độ chính xác và độ trễ, trên ViRE và EMB1 | Rank1 chỉ dùng MS MARCO tiếng Anh. Reranker tiếng Việt đã thấy đều là cross-encoder pointwise. Không thấy LLM reranker listwise hoặc reranker suy luận cho tiếng Việt (search 2026-12-23, truy vấn (3)) | chưa viết |
| **EMB3** | **Benchmark dịch có xếp hạng mô hình giống benchmark gốc không.** Đo tương quan thứ hạng (Kendall tau) của 15–20 embedder giữa tác vụ retrieval của VN-MTEB (dịch) và dataset viết gốc tiếng Việt (ViRE, VCS, Zalo legal), tách ảnh hưởng của entity văn hóa và query không dấu | VN-MTEB lọc chất lượng dịch nhưng abstract không báo đối chiếu với dữ liệu gốc. CLM-Bench (bên knowledge editing) chỉ ra benchmark dịch che lấp hiện tượng ngôn ngữ đích. Chưa thấy so sánh thứ hạng dịch và gốc cho embedding tiếng Việt (search 2026-12-23, truy vấn (1)); chưa đọc toàn văn VN-MTEB và ViRE nên có thể phần phân tích đã có | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| EMB1 Benchmark reasoning + instruction tiếng Việt | Cao | Trung bình: chủ yếu công gán nhãn (vài trăm query, mỗi query có tập tài liệu); chạy embedder và reranker chỉ cần inference, 1 GPU 24GB đủ cho mô hình tới 8B | **Hướng chính**. Dữ liệu dùng lại cho EMB2 |
| EMB2 Reranker suy luận nhỏ cho tiếng Việt | Trung bình–cao | Trung bình–cao: sinh vết suy luận bằng API hoặc mô hình mở, LoRA fine-tune 1.5–4B; cần đo độ trễ cẩn thận | Làm sau EMB1; bám code và dữ liệu Rank1 |
| EMB3 Artifact dịch trong VN-MTEB | Trung bình | Thấp: chỉ inference trên dataset có sẵn | Thí nghiệm nhanh, ra kết quả rõ; đọc toàn văn VN-MTEB và ViRE trước để chắc chưa ai làm |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, ba venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission` (chỉ bài API trả về công khai), 25 kết quả đầu mỗi truy vấn mỗi venue; arXiv API với `submittedDate` 2026-09-01 → 2026-12-23, có đọc comment. Chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (OpenReview, cả ba venue):
1. `text embedding`
2. `reranker`
3. `reasoning-intensive retrieval`
4. `instruction-following retrieval`
5. `multilingual retrieval`
6. `embedding benchmark`
7. `machine-translated benchmark`
8. `Vietnamese`, `Vietnamese benchmark` (chạy cho vietnamese-llm; không ra bài retrieval tiếng Việt)

Truy vấn arXiv:
9. `abs:"text embedding" OR abs:reranker`
10. `abs:"reasoning-intensive retrieval"`
11. `abs:Vietnamese AND abs:benchmark` (chạy cho vietnamese-llm; ra ViLegalExpert 2609.39189 và ViMELD 2612.32971, bài sau chưa đọc abstract)

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **EMB1** Benchmark retrieval cần suy luận và làm theo instruction cho tiếng Việt, viết gốc | **Vẫn mở** | [Social-BRIGHT](https://openreview.net/forum?id=oRfHyMtGIn); [Natural Hard-Negative Mining](https://openreview.net/forum?id=Xzyw3rhZSz); [ViLegalExpert 2609.39189](https://arxiv.org/abs/2609.39189) | Các benchmark mới (Social-BRIGHT) và dữ liệu IFIR đều tiếng Anh. ViLegalExpert là query thật tiếng Việt nhưng là retrieval thường (abstract không có instruction hay tầng suy luận); có thể là nguồn query pháp lý cho EMB1. Thiết kế "tài liệu đúng + hard negative cùng chủ đề sai điều kiện" của Social-BRIGHT, và ý dùng passage dương làm negative dưới chỉ dẫn khác, dùng trực tiếp được cho EMB1 |
| **EMB2** Reranker suy luận nhỏ cho tiếng Việt (distill kiểu Rank1 sang 1.5–4B) | **Bị đe dọa một phần** | [Language-Specific Cross-Encoder Recipe](https://openreview.net/forum?id=6AqYtLYcHL); [Do Reasoning Models Enhance Embedding Models?](https://openreview.net/forum?id=WWhzFRjakH); [Loop2Vec 2612.07682](https://arxiv.org/abs/2612.07682) | Bài công thức cross-encoder chuyên một ngôn ngữ cho thấy encoder 150M được huấn luyện kỹ đã hơn Qwen3-Reranker 596M; nếu đúng cho tiếng Việt thì baseline cross-encoder của EMB2 mạnh hơn dự kiến và câu hỏi "LLM suy luận 1.5–4B có đáng chi phí không" càng phải trả lời bằng số. Bài RLVR-embedding (khác bài toán, embedder chứ không phải reranker) cho thấy năng lực suy luận của backbone không tự chuyển thành chất lượng biểu diễn. Chưa thấy reranker suy luận cho tiếng Việt |
| **EMB3** Benchmark dịch (VN-MTEB) có xếp hạng embedder giống dataset viết gốc không | **Vẫn mở** | [FineWeb2-HQ-QA](https://openreview.net/forum?id=cAxKoTWgdW) (gián tiếp) | Truy vấn 7 không ra bài so thứ hạng embedder giữa benchmark dịch và gốc. FineWeb2-HQ-QA (bên synthetic-data) so QA sinh gốc với QA dịch cho pretrain và thấy hai nguồn mạnh ở các mặt khác nhau, là bằng chứng gián tiếp rằng dịch thay đổi phân phối |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **EMB4** | **Instruction-aware không cần huấn luyện với chỉ dẫn tiếng Việt.** Áp Attention Relay với LLM biết tiếng Việt (Qwen3, mô hình tiếng Việt) lên các embedder đa ngôn ngữ (BGE-M3, Qwen3-Embedding), đo p-MRR trên một tập kiểu FollowIR tiếng Việt nhỏ; so với fine-tune bằng hard negative tự nhiên (2 bài dưới) | [5bCiKjG6tC](https://openreview.net/forum?id=5bCiKjG6tC) (truy vấn 1); [Xzyw3rhZSz](https://openreview.net/forum?id=Xzyw3rhZSz) (truy vấn 4), tra 2026-12-23 | Rẻ: phương pháp không cần huấn luyện. Dùng lại tập query của EMB1. Abstract Attention Relay yêu cầu embedder dạng Transformer, không nói có ràng buộc tokenizer chung với LLM (ghi "khác tokenizer") |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
