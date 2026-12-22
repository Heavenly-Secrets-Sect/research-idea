---
title: "Chủ đề: Agentic search và deep research agent"
type: topic
topic: information-retrieval/deep-research-agents
status: active
owner:
date: 2026-12-23
---

# Agentic search và deep research agent

- **Agentic search:** LLM tự quyết định khi nào tìm, tìm gì, đọc trang nào, rồi tìm tiếp dựa trên kết quả. Khác RAG (retrieval-augmented generation, truy xuất một lần rồi sinh) ở chỗ việc tìm kiếm nằm trong vòng suy luận nhiều bước (multi-hop, mỗi bước dựa vào bằng chứng của bước trước).
- **RL cho tìm kiếm nhiều bước:** huấn luyện mô hình gọi công cụ tìm kiếm bằng reinforcement learning (RL) với reward theo kết quả (đáp án đúng hay sai), kiểu Search-R1, ReSearch, DeepResearcher. Thường dùng GRPO và corpus Wikipedia cục bộ hoặc web thật.
- **Deep research agent:** hệ thống chạy hàng chục đến hàng trăm lần gọi công cụ để viết một báo cáo dài có trích dẫn. Cần đánh giá hai thứ: độ đúng của đáp án ngắn (BrowseComp, GAIA, HLE phần cần web) và chất lượng báo cáo dài, gồm *citation accuracy* (câu được trích có thật sự nói điều đó không).
- **Contamination lúc tìm kiếm:** agent có thể tìm thấy chính đáp án benchmark trên web (*search-time contamination*), hoặc trả lời bằng kiến thức có sẵn rồi chỉ tìm để xác nhận. Điều này làm điểm benchmark phản ánh sai khả năng tìm kiếm.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, trang arXiv abs, arXiv API, ACL Anthology), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào. Danh sách ngôn ngữ của XBCP và HyperBrowseComp lấy từ bản HTML trên arXiv (đọc lướt, không phải toàn văn).

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng (benchmark) | [GAIA, arXiv 2311.12983](https://arxiv.org/abs/2311.12983) (2023; trang arXiv không ghi venue); [Humanity's Last Exam, arXiv 2501.14249](https://arxiv.org/abs/2501.14249) (2025, bản v12 tháng 10/2026; trang abs có DOI Nature 10.1038/s41586-025-09962-4) | GAIA: 466 câu cho trợ lý tổng quát, cần duyệt web và công cụ; người đạt 92%, GPT-4 có plugin 15%. HLE: 2,500 câu nhiều lĩnh vực, LLM mạnh nhất vẫn có độ đúng và calibration thấp (abstract không ghi số); hay được chạy ở chế độ có tìm kiếm |
| Nền tảng (trích dẫn) | [ALCE, arXiv 2305.14627](https://arxiv.org/abs/2305.14627) (EMNLP 2023) | Benchmark đầu tiên tự động chấm trích dẫn: fluency, correctness, citation quality. Trên ELI5, mô hình tốt nhất vẫn thiếu trích dẫn hỗ trợ đầy đủ 50% số lần |
| RL cho tìm kiếm | [Search-R1, arXiv 2503.09516](https://arxiv.org/abs/2503.09516) (COLM 2025 theo kết quả tìm kiếm và kỷ yếu; trang arXiv không ghi venue) | RL với reward theo kết quả, mô hình chèn truy vấn tìm kiếm vào suy luận. Trên 7 bộ QA, tăng 41% (Qwen2.5-7B) và 20% (Qwen2.5-3B) so với các baseline RAG |
| RL cho tìm kiếm | [ReSearch, arXiv 2503.19470](https://arxiv.org/abs/2503.19470) (NeurIPS 2025) | Coi tìm kiếm là một phần chuỗi suy luận, không cần dữ liệu giám sát bước suy luận. Qwen2.5-7B và 32B. Tác giả báo reflection và self-correction tự xuất hiện khi RL |
| RL trên web thật, báo cáo | [DeepResearcher, arXiv 2504.03160](https://arxiv.org/abs/2504.03160) (2025; trang arXiv không ghi venue); [WebThinker, arXiv 2504.21776](https://arxiv.org/abs/2504.21776) (NeurIPS 2025) | DeepResearcher: RL end-to-end trên web thật, hơn baseline prompt tới 28.9 điểm và hơn agent RL dựa trên RAG tới 7.2 điểm. WebThinker: reasoning model vừa nghĩ, vừa tìm, vừa viết nháp báo cáo, huấn luyện bằng online DPO lặp; abstract không có số |
| Mô hình nhỏ, ngân sách thấp | [Can David Beat Goliath? (DAVID-GRPO), arXiv 2601.21699](https://arxiv.org/abs/2601.21699) (2026; trang arXiv ghi "Preprint") | Với ít rollout, agent nhỏ học trả lời mà không tìm ("retrieval collapse"). Trên 4 GPU RTX 3090, Qwen2.5-1.5B đạt 22.6 EM trung bình trên 6 bộ multi-hop QA, baseline tốt nhất cùng ngân sách 11.9 |
| Benchmark đáp án ngắn | [BrowseComp, arXiv 2504.12516](https://arxiv.org/abs/2504.12516) (2025; trang arXiv không ghi venue) | 1,266 câu hỏi cần tìm kiếm bền bỉ thông tin khó tìm. Đáp án ngắn, dễ chấm. Cố ý bỏ qua câu trả lời dài |
| Benchmark có corpus cố định | [BrowseComp-Plus, arXiv 2508.06600](https://arxiv.org/abs/2508.06600) (2025; trang arXiv không ghi venue) | Corpus cố định có tài liệu hỗ trợ do người kiểm tra và hard negative. Search-R1 + BM25 đạt 3.86%. GPT-5 đạt 55.9%, lên 70.1% khi dùng retriever Qwen3-Embedding-8B |
| Contamination | [Search-Time Data Contamination, arXiv 2508.13180](https://arxiv.org/abs/2508.13180) (2025; trang arXiv không ghi venue); [LiveBrowseComp, arXiv 2605.28721](https://arxiv.org/abs/2605.28721) (2026; trang arXiv không ghi venue) | 2508.13180: khoảng 3% câu HLE, SimpleQA, GPQA bị agent tìm thấy đáp án gốc trên HuggingFace; chặn HuggingFace làm độ đúng trên phần này giảm khoảng 15%. LiveBrowseComp: agent trả lời được tới 44.5% câu BrowseComp không cần công cụ, hơn nửa truy vấn đến từ giả thuyết nội tại; bộ mới 335 câu dựa trên sự kiện trong 90 ngày, closed-book dưới 2%, điểm có tìm kiếm thấp hơn BrowseComp 25–40 điểm |
| Đánh giá báo cáo dài | [DeepResearch Bench, arXiv 2506.11763](https://arxiv.org/abs/2506.11763) (2025; trang arXiv không ghi venue); [LiveResearchBench, arXiv 2510.14240](https://arxiv.org/abs/2510.14240) (ICLR 2026) | DeepResearch Bench: 100 tác vụ cấp tiến sĩ ở 22 lĩnh vực, chấm báo cáo theo tham chiếu và đếm trích dẫn hiệu quả kèm citation accuracy. LiveResearchBench: 100 tác vụ do chuyên gia soạn (hơn 1,500 giờ công), bộ chấm DeepEval có citation accuracy, đánh giá 17 hệ deep research |
| Độ đúng trích dẫn | [Cited but Not Verified, arXiv 2605.06635](https://arxiv.org/abs/2605.06635) (2026; trang arXiv không ghi venue) | Tách báo cáo Markdown thành cặp trích dẫn–nhận định. Mô hình frontier giữ link hợp lệ trên 94%, liên quan trên 80%, nhưng đúng sự thật chỉ 39–77%. Với hai mô hình frontier, độ đúng fact-check giảm khoảng 42% khi số lần gọi công cụ tăng từ 2 lên 150 |
| Đa ngôn ngữ | [XBCP (Cross-Lingual BrowseComp-Plus), arXiv 2606.15345](https://arxiv.org/abs/2606.15345) (2026; trang arXiv ghi "Preprint") | Giữ câu hỏi tiếng Anh, chuyển bằng chứng sang 12 ngôn ngữ. Độ đúng giảm mạnh, kể cả khi đưa thẳng bằng chứng vàng. Bản HTML liệt kê 12 ngôn ngữ, **không có tiếng Việt** |
| Đa ngôn ngữ | [HyperBrowseComp, arXiv 2610.03574](https://arxiv.org/abs/2610.03574) (2026; trang arXiv không ghi venue) | 423 câu do người viết, 13 ngôn ngữ, có nguồn đa phương thức. Bản HTML cho thấy có tiếng Việt (10 câu tiếng Việt trong mẫu 30 câu đánh giá người), không rõ tổng số câu tiếng Việt. Tốt nhất 31.68% (Bảng 2) |
| Tiếng Việt | [Which Works Best for Vietnamese? (ViRE), Findings EACL 2026](https://aclanthology.org/2026.findings-eacl.110) (ACL Anthology, không thấy bản arXiv); [ViHERMES, arXiv 2602.07361](https://arxiv.org/abs/2602.07361) (ACIIDS 2026) | ViRE: benchmark IR tiếng Việt 6 lĩnh vực, 10 bộ dữ liệu, so sánh lexical, sparse, late-interaction, dense, hybrid; abstract không có số. ViHERMES: multi-hop QA trên quy định y tế tiếng Việt (truy vết sửa đổi, so sánh liên văn bản), truy xuất theo đồ thị quan hệ pháp lý. Cả hai là corpus cố định, không phải tìm kiếm web nhiều bước |

Đã kiểm tra trang abs nhưng không đưa vào bảng cho gọn: Search-o1 (2501.05366), Search, Do not Guess (2604.04651; fine-tune để mô hình nhỏ luôn tìm, hơn agent distillation 17.3 điểm trên Bamboogle theo abstract), LcRL (2601.14896, Findings ACL 2026, RL cho multilingual RAG, abstract không ghi ngôn ngữ), CocoonBench (2611.30727, ba ngôn ngữ không rõ tên). Qua arXiv API: BrowseComp-ZH (2504.19314, 289 câu web tiếng Trung), R1-Searcher (2503.05592), ZeroSearch (2505.04588), WebSailor (2507.02592), DeepResearchGym (2505.19253), DRACO (2602.11685), Dr. Bench (2510.02190), survey 2506.18096. Không có bài nào bị rút.

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **DAVID-GRPO, arXiv 2601.21699.** Thiết lập ngân sách thấp (4 RTX 3090, mô hình 1.5B) khớp với nhóm học thuật. Nền cho DR2 khi chuyển sang corpus tiếng Việt.
2. **BrowseComp-Plus, arXiv 2508.06600.** Khuôn benchmark có corpus cố định, tái lập được. XBCP đã mở rộng sang 12 ngôn ngữ nhưng không có tiếng Việt. Nền cho DR1.
3. **Cited but Not Verified, arXiv 2605.06635.** Parser trích dẫn và khung chấm ba chiều dùng lại được cho DR3. Cần đọc toàn văn để biết parser có công khai không.

## Liên hệ với chủ đề khác
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): Search-R1, ReSearch là RLVR có công cụ. Retrieval collapse tương tự reward hacking.
- [long-context](../../llm-evaluation/long-context/README.md): trajectory hàng trăm lần gọi công cụ tích lũy context rất dài. Kết quả fact-check giảm theo số lần gọi (2605.06635) có thể là context rot.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): compaction và tool budget quyết định agent tìm được bao lâu.
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): trích dẫn sai sự thật là một dạng hallucination có kiểm chứng được.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): DeepResearch Bench, LiveResearchBench, 2605.06635 đều chấm báo cáo bằng LLM judge.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): thiếu benchmark tìm kiếm nhiều bước cho tiếng Việt.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md) và [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md): agent đọc trang web lạ là bề mặt cho indirect prompt injection.
- [graph-llm](../../graph-learning/graph-llm/README.md): ViHERMES và DAVID-GRPO dùng đồ thị liên kết để dựng bằng chứng.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): dữ liệu huấn luyện agent tìm kiếm phần lớn là câu hỏi tổng hợp.
- [agent-memory](../../llm-agents/agent-memory/README.md) (đang viết song song): bộ nhớ dài hạn cho agent nghiên cứu nhiều phiên.
