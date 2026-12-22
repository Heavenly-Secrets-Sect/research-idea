---
title: "Chủ đề: Trích xuất thông tin sinh (generative IE) với LLM"
type: topic
topic: information-extraction/llm-generative-ie
status: active
owner:
date: 2026-12-22
---

# Trích xuất thông tin sinh với LLM

**Information extraction (IE, trích xuất thông tin)** là bài toán rút ra cấu trúc từ văn bản tự do: thực thể có tên (**NER**, named entity recognition), quan hệ giữa các thực thể (**RE**, relation extraction) và sự kiện cùng các vai tham gia (**EE**, event extraction). Trong kỷ nguyên LLM, hướng chủ đạo là **generative IE**: mô hình *sinh* ra cấu trúc (dạng text, JSON hay code Python) thay vì gán nhãn từng token. Nhánh **universal IE (UIE)** gom mọi tác vụ IE vào một định dạng và một mô hình. Nhánh **instruction-tuned IE** tinh chỉnh LLM trên tập lệnh (instruction) nhiều tác vụ để chạy được với schema chưa thấy (**zero-shot**, không có ví dụ huấn luyện cho schema đó). Gần đây có thêm **RLVR** (reinforcement learning with verifiable rewards, học tăng cường với phần thưởng kiểm tra tự động được, ví dụ F1 so với nhãn vàng) và **document-level IE** (trích xuất trên cả tài liệu dài, không chỉ một câu).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22 (web search và mở trang arXiv hoặc ACL Anthology), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Giới hạn của LLM | [Ma et al., "Large Language Model Is Not a Good Few-shot Information Extractor, but a Good Reranker for Hard Samples!", Findings EMNLP 2023, arXiv 2303.08559](https://arxiv.org/abs/2303.08559) | Prompt thường (không tinh chỉnh) thì LLM là few-shot extractor yếu; mô hình nhỏ đã tinh chỉnh thắng khi có thêm dữ liệu. Đề xuất dùng LLM để rerank mẫu khó, cải thiện trung bình khoảng 2.4% (theo abstract) |
| Giới hạn của LLM | [Han et al., "Is Information Extraction Solved by ChatGPT?", arXiv 2305.14450](https://arxiv.org/abs/2305.14450) | ChatGPT trên 17 dataset, 14 tác vụ con IE: còn cách xa SOTA. Bản sau đổi tên thành "An Empirical Study on Information Extraction using Large Language Models". Nơi đăng chưa xác minh |
| Tổng quan | [Xu et al., "Large Language Models for Generative Information Extraction: A Survey", arXiv 2312.17617](https://arxiv.org/abs/2312.17617) | Phân loại theo tác vụ con (NER, RE, EE) và theo cách học (prompting, fine-tuning, data augmentation), có mục universal IE. Theo trang arXiv, được nhận ở Frontiers of Computer Science |
| Instruction-tuned UIE | [Wang et al., InstructUIE, arXiv 2304.08085](https://arxiv.org/abs/2304.08085) | Đưa IE về text-to-text với instruction. Xây benchmark IE INSTRUCTIONS gồm 32 dataset |
| Instruction-tuned UIE | [Zhou et al., UniversalNER, ICLR 2024, arXiv 2308.03279](https://arxiv.org/abs/2308.03279) | Chưng cất (distillation) khả năng NER của ChatGPT vào LLaMA bằng dữ liệu instruction sinh từ web. Hơn Alpaca và Vicuna trên 30 điểm F1 trung bình, hơn chính ChatGPT 7–9 điểm F1 trên bộ test 43 dataset, 9 miền |
| Instruction-tuned UIE | [Sainz et al., GoLLIE, ICLR 2024, arXiv 2310.03668](https://arxiv.org/abs/2310.03668) | Tinh chỉnh để LLM *làm theo annotation guideline* (hướng dẫn gán nhãn) viết dưới dạng code Python. Zero-shot tốt hơn các cách trước; ablation cho thấy guideline chi tiết là yếu tố quan trọng nhất |
| Code-style UIE | [Li et al., KnowCoder, ACL 2024, arXiv 2403.07969](https://arxiv.org/abs/2403.07969) | Schema viết thành class Python, thư viện hơn 30,000 loại tri thức. Trên schema chưa thấy: tăng tới 12.5% (zero-shot) và 21.9% (low-resource) so với SOTA |
| Đa ngôn ngữ | [Zuo et al., KnowCoder-X, Findings ACL 2025, arXiv 2411.04794](https://arxiv.org/abs/2411.04794) | Dataset song song ParallelNER 257k mẫu (Anh–Trung). Đánh giá 64 benchmark; trên 29 ngôn ngữ chưa thấy, hơn ChatGPT 30.17% và SOTA 20.03% (theo abstract, không nêu tên các ngôn ngữ) |
| RLVR cho IE | [R²GRPO và MimicSFT cho IE khoa học, arXiv 2505.22068](https://arxiv.org/abs/2505.22068) | GRPO (Group Relative Policy Optimization, một thuật toán RL so sánh các câu trả lời trong cùng nhóm) với phần thưởng theo độ liên quan và luật; vượt LLM nền và mô hình supervised chuyên biệt ở RE |
| RLVR cho IE | [Dai et al., R1-RE, arXiv 2507.04642](https://arxiv.org/abs/2507.04642) | Coi RE là bài toán suy luận theo annotation guideline, huấn luyện bằng RLVR. R1-RE-7B đạt khoảng 70% accuracy ngoài miền (OOD), ngang GPT-4o, trên Sem-2010 và một dataset riêng |
| RLVR cho IE | [You et al., LA-RL, arXiv 2607.23420](https://arxiv.org/abs/2607.23420) (07/2026) | Mô hình tự chẩn đoán lỗi theo nhãn lỗi cụ thể (thiếu span, sai nhãn, đảo vai) rồi sửa; SFT rồi hai pha GRPO. Hơn SFT 6.83 F1 trung bình trên SciER RE, khoảng 20 F1 ở RE ngoài miền |
| Document-level IE | [Zhong et al., AOE ("Beyond Isolated Dots"), arXiv 2507.16271](https://arxiv.org/abs/2507.16271) | Trích xuất thành bảng từ tài liệu 64k–1.8M token, 12 tác vụ, 4 miền, 12 LLM. **Số không khớp giữa các phiên bản:** snippet bản v2 ghi LLM tốt nhất đạt Cell F1 28.1% (agent tốt nhất 16.4%); abstract bản hiện tại (v3) ghi 42.7% |
| Document-level IE | [ExtractBench, arXiv 2602.12247](https://arxiv.org/abs/2602.12247) | PDF sang JSON với schema cỡ doanh nghiệp, chấm theo từng key. Chỉ đọc snippet |
| Tiếng Việt | [En-ViMedNER, arXiv 2608.29890](https://arxiv.org/abs/2608.29890) (chưa xác minh) | Corpus NER y sinh song song Anh–Việt. Theo snippet: LLM prompt 3-shot đạt khoảng 36 F1, PhoBERT-base khoảng 51 F1. Chưa mở trang abs |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **GoLLIE (arXiv 2310.03668).** Nền tảng của hướng "làm theo guideline", có code, data và model công khai. Hợp để kiểm tra độ nhạy với guideline (IE2) và chuyển sang tiếng Việt (IE1).
2. **LA-RL (arXiv 2607.23420).** Mới nhất trong nhóm RLVR cho IE, dùng backbone 7B (theo kết quả search), vừa sức GPU của nhóm. Đọc kỹ để biết thiết kế reward và chi phí huấn luyện trước khi làm IE3.
3. **KnowCoder-X (arXiv 2411.04794).** Đại diện cho IE đa ngôn ngữ qua code; cần đọc toàn văn để biết 29 ngôn ngữ chưa thấy có tiếng Việt hay không.

## Liên hệ với chủ đề khác
- [low-resource-nlp/vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): IE tiếng Việt với LLM mở.
- [sentiment-absa/llm-absa](../../sentiment-absa/llm-absa/README.md): ASQP là một dạng IE có cấu trúc (bộ bốn aspect, category, opinion, polarity); dùng chung kỹ thuật sinh cấu trúc và LLM-as-annotator.
- [nli-semantics/llm-nli](../../nli-semantics/llm-nli/README.md): R1-RE và GoLLIE đều coi IE như suy luận theo guideline, gần với NLI.
- [llm-reasoning/reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): RLVR cho IE dùng F1 làm reward.
- [data-centric-ai/synthetic-data](../../data-centric-ai/synthetic-data/README.md): UniversalNER và KnowCoder dựa vào dữ liệu tự sinh hoặc tự gán nhãn.
- [multimodal-lvlm/document-understanding](../../multimodal-lvlm/document-understanding/README.md): IE trên tài liệu dạng ảnh và PDF.
- [graph-learning/graph-llm](../../graph-learning/graph-llm/README.md): đầu ra RE là nguyên liệu dựng knowledge graph.
