---
title: "Chủ đề: LLM tiếng Việt và thích nghi mô hình cho tiếng Việt"
type: topic
topic: low-resource-nlp/vietnamese-llm
status: active
owner:
date: 2026-12-22
---

# LLM tiếng Việt và thích nghi mô hình cho tiếng Việt

Chủ đề này gom các cách làm cho LLM dùng tốt tiếng Việt, và cách đo việc đó:

- **Continued pretraining (CPT, tiền huấn luyện tiếp):** huấn luyện tiếp một mô hình nền (thường là mô hình tiếng Anh hoặc đa ngôn ngữ) trên văn bản tiếng Việt. Rủi ro chính là **catastrophic forgetting** (quên năng lực cũ khi học dữ liệu mới).
- **Tokenizer adaptation (thích nghi bộ tách token):** thêm token tiếng Việt vào tokenizer để một câu tiếng Việt cần ít token hơn, từ đó rẻ và nhanh hơn lúc suy luận. Phải khởi tạo embedding cho token mới.
- **Instruction data (dữ liệu chỉ dẫn):** dữ liệu hỏi–đáp để fine-tune mô hình thành chatbot. Nhiều bộ tiếng Việt được dịch hoặc tổng hợp từ mô hình lớn.
- **Benchmark:** VMLU, ViLLM-Eval, SEA-HELM và các benchmark mới về văn hóa và hallucination.
- **Cultural alignment (căn chỉnh văn hóa):** mô hình hiểu và tôn trọng tri thức, thành ngữ, chuẩn mực của người Việt.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22 (web search và trang arXiv abs hoặc ACL Anthology), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Mô hình huấn luyện từ đầu | [PhoGPT, arXiv 2311.02945](https://arxiv.org/abs/2311.02945) (technical report, 2023) | PhoGPT-4B: 3.7B tham số, huấn luyện từ đầu trên 102B token tiếng Việt, vocab 20,480 token. Bản chat fine-tune trên 70K prompt chỉ dẫn và 290K hội thoại |
| CPT từ LLaMA | [VinaLLaMA, arXiv 2312.11011](https://arxiv.org/abs/2312.11011) (technical report, 2023) | Từ LLaMA-2, huấn luyện thêm 800B token (theo abstract). Snippet thân bài trong kết quả tìm kiếm ghi "hơn 500B token tiếng Việt chất lượng cao", hai con số không khớp, cần đọc toàn văn. Bản chat dùng 1 triệu mẫu tổng hợp |
| CPT và tokenizer | [Vi-Mistral-X, arXiv 2403.15470](https://arxiv.org/abs/2403.15470) (2024) | CPT trên Mistral. Theo snippet thân bài: huấn luyện tokenizer SentencePiece tiếng Việt rồi gộp vào tokenizer gốc. Abstract không có số liệu cụ thể |
| Fine-tune và đánh giá | [Crossing Linguistic Horizons, arXiv 2403.02715](https://arxiv.org/abs/2403.02715) (2024) | Khung đánh giá 10 tác vụ, 31 metric. Mô hình lớn hơn có thể bias hơn và calibration kém hơn. Chất lượng dữ liệu fine-tune là yếu tố chính |
| Benchmark | [ViLLM-Eval, arXiv 2404.11086](https://arxiv.org/abs/2404.11086) (shared task VLSP 2023) | Câu hỏi trắc nghiệm và đoán từ tiếp theo, nhiều độ khó, từ nhân văn đến kỹ thuật |
| Benchmark | [VMLU Benchmarks, ACL 2025](https://aclanthology.org/2025.acl-long.563) | Bốn bộ dữ liệu: kiến thức chung, đọc hiểu, suy luận, hội thoại. Prompt thay đổi kết quả. LLM mở có thể làm judge rẻ cho tiếng Việt. Abstract không nêu số câu hỏi. Bảng so sánh trong bài VMMU ([arXiv 2508.13680](https://arxiv.org/abs/2508.13680), chưa xác minh) ghi VMLU có 10,880 câu |
| Mô hình khu vực | [SeaLLMs 3, arXiv 2407.19672](https://arxiv.org/abs/2407.19672) (2024) | Họ mô hình đa ngôn ngữ Đông Nam Á, có tiếng Việt. Nhấn mạnh an toàn, yếu tố văn hóa, giảm hallucination |
| Benchmark khu vực | [SEA-HELM, arXiv 2502.14301](https://arxiv.org/abs/2502.14301) (2025) | Năm trụ: NLP cổ điển, năng lực riêng của LLM, ngôn ngữ học Đông Nam Á, văn hóa Đông Nam Á, an toàn. Hỗ trợ tiếng Việt, có leaderboard công khai |
| Suy luận tiếng Việt | [GreenMind, arXiv 2504.16832](https://arxiv.org/abs/2504.16832) (2025) | GreenMind-Medium-14B-R1 huấn luyện bằng GRPO trên dữ liệu suy luận tiếng Việt tổng hợp. Hai reward: phát hiện ký tự ngoài ngôn ngữ đích (chống trộn ngôn ngữ) và kiểm tra suy luận khớp đáp án bằng Sentence Transformer |
| Hallucination | [ViHallu Challenge, arXiv 2601.04711](https://arxiv.org/abs/2601.04711) (2026) | 10,000 mẫu, ba nhãn, 111 đội. Hệ tốt nhất macro-F1 84.80% so với 32.83% của baseline encoder |
| Văn hóa | [VIVID, arXiv 2608.03095](https://arxiv.org/abs/2608.03095) (LREC 2026) | 1,636 thành ngữ, tục ngữ. Mô hình chuyên tiếng Việt kém xa mô hình đa ngôn ngữ (VinaLLaMA-7B 0.13 so với GPT-4o 2.46, trang abs không nêu thang điểm). Mô hình tốt nhất dưới 50% điểm tối đa. Judge đồng thuận với người Cohen's kappa 0.792 |
| Tokenizer | [In-Place Tokenizer Expansion, arXiv 2607.15232](https://arxiv.org/abs/2607.15232) (2026) | Nối tiếp các merge BPE trên corpus đa ngôn ngữ, token mới khởi tạo bằng trung bình embedding các token con, rồi huấn luyện hai giai đoạn (chỉ embedding, sau đó CPT toàn mô hình). Tiếng Việt cần ít token hơn khoảng 2.6 lần. Có báo cáo kết quả âm (negative findings) |
| Mô hình quy mô lớn | [VAI-1.3, arXiv 2612.05507](https://arxiv.org/abs/2612.05507) (2026) | Từ Nemotron 3 Super 120B-A12B Base: CPT, SFT hai giai đoạn, RLVR, on-policy distillation, hơn 80B token tiếng Việt. VMLU tăng từ 76.56 lên 85.47 so với bản instruct gốc |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **VMLU Benchmarks, ACL 2025.** Benchmark được dùng nhiều nhất cho tiếng Việt và là nền cho VN1 (contamination). Cần đọc toàn văn để biết nguồn câu hỏi và cách chia tập.
2. **In-Place Tokenizer Expansion, arXiv 2607.15232.** Phương pháp tokenizer rõ ràng, có kết quả âm, có số liệu riêng cho tiếng Việt. Là điểm xuất phát cho VN2 ở quy mô nhỏ.
3. **VIVID, arXiv 2608.03095 (LREC 2026).** Benchmark văn hóa mới nhất, cho thấy mô hình chuyên tiếng Việt chưa chắc hiểu văn hóa tốt hơn (VN3).

## Liên hệ với chủ đề khác
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): GRPO cho tiếng Việt, cross-lingual collapse (RL1).
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): judge tiếng Việt (JG1), preference leakage (JG3).
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): ViHallu, probe tiếng Việt (HD1).
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): LoRA và model merging để thích nghi ngôn ngữ rẻ, giảm forgetting.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): dữ liệu chỉ dẫn tiếng Việt tổng hợp.
- [llm-absa](../../sentiment-absa/llm-absa/README.md), [llm-nli](../../nli-semantics/llm-nli/README.md), [llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): các tác vụ NLP tiếng Việt dùng LLM.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): idea 05 về context engineering bằng tiếng Việt.
