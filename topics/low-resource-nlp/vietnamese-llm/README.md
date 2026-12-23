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

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra: OpenReview API (`/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission`, 25 kết quả đầu mỗi truy vấn) và arXiv API (bài nộp 2026-09-01 → 2026-12-23, có đọc trường comment). Truy vấn đánh số ở mục C của [gaps.md](gaps.md). Chỉ đọc abstract. Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Chọn dữ liệu CPT cho Đông Nam Á | [Not All Low-Resource Data Are Equal: Multi-Dimensional Data Selection for Language Model Pre-Training](https://openreview.net/forum?id=9TZ0lY5lLg) | ARR Oct 2026 submission (công khai trên OpenReview) | 7 ngôn ngữ Đông Nam Á (abstract không liệt kê tên). Người bản ngữ chấm khoảng 1,000 tài liệu FineWeb2 mỗi ngôn ngữ trên 5 chiều (educational value, reasoning, professionalism, cleanliness, cultural nuance); rater chấm 2.1 triệu tài liệu, chọn 350 triệu token để CPT bằng LoRA cho Gemma-3-1B và OLMo-1B. Chọn theo chất lượng cho perplexity thấp hơn chọn ngẫu nhiên "một chút"; thêm chiều cultural nuance không giúp đều; LLM judge đồng thuận với người bản ngữ kém nhất ở chiều cultural nuance |
| Tokenizer cho ngôn ngữ ít dữ liệu | [Whose Tokenizer? When and How Much Tokenizer Choice Matters for Multilingual Language Models](https://openreview.net/forum?id=rH77LCJMAG) | ICLR 2027 submission, đang review | 123 mô hình, 54 tokenizer. Ngôn ngữ càng ít dữ liệu huấn luyện thì lựa chọn tokenizer càng ảnh hưởng tới bits-per-byte (Spearman rho = −0.52 trên 31 ngôn ngữ, −0.69 trên 28 ngôn ngữ có ranh giới từ). Tăng tỷ lệ dữ liệu tokenizer cho ngôn ngữ ít tài nguyên không phải lúc nào cũng có lợi. Huấn luyện từ đầu, không phải mở rộng tokenizer của mô hình có sẵn |
| CPT và độ dẻo (plasticity) | [Can Scale Overcome Plasticity Loss in Large Language Models?](https://openreview.net/forum?id=0H9Qwt6mOj) | ICLR 2027 submission, đang review | Mô hình GPT 5M–314M tham số (không tính embedding) học đa ngôn ngữ liên tục; plasticity loss đo bằng tác vụ dò tiếng Việt giữ riêng. Thời điểm mất plasticity theo scaling law tăng chậm hơn tuyến tính theo cỡ mô hình; cũng thấy mất plasticity khi huấn luyện đa ngôn ngữ dừng (stationary) |
| Neuron theo ngôn ngữ | [CRANE: Functional Selectivity of Language-Conditioned Neurons in Multilingual Large Language Models](https://openreview.net/forum?id=3IKyzFmlQz) | ICLR 2027 submission, đang review | Tìm thành phần đặc hiệu ngôn ngữ trên LLaMA2-7B Base với tiếng Anh, tiếng Trung, tiếng Việt; che các thành phần này gây tác động mạnh hơn lên ngôn ngữ đích so với baseline ở cùng ngân sách che |
| Contamination câu trắc nghiệm | [Benchmark Deja Vu: Debiasing Signals for Multiple-Choice Contamination](https://openreview.net/forum?id=DEo5cLf1K3) | ICLR 2027 submission, đang review | Ba detector có giả thuyết null tường minh, hiệu chỉnh thiên hướng chọn đáp án. Audit 35 mô hình trên MMLU, MMLU-Pro, GPQA Diamond, phần trắc nghiệm của HLE: đa số mô hình có ít nhất một tín hiệu có ý nghĩa thống kê trên MMLU. Dựng testbed WikiCutoffQA và SyntheticSourcesQA, so với 19 phương pháp đã công bố |
| Contamination hộp đen | [Uncovering the Tells: Efficient Black-Box Audits for LLM Data Contamination](https://openreview.net/forum?id=70mhG1dA8H) | ICLR 2027 submission, đang review | Khung black-box dựa trên sinh văn bản, chỉ dò vài token giàu thông tin; cần ít truy vấn hơn khoảng 3 lần so với lấy mẫu vị trí đều; thử trên API thương mại |
| Contamination theo mẫu | [Analyzing LLM Data Contamination from an Ensemble Perspective](https://openreview.net/forum?id=2OS7rGWS5W) | ARR Oct 2026 submission (công khai trên OpenReview) | Độ tự tin của một mô hình không đủ để phát hiện contamination; kết hợp với độ bất định ensemble. Đề xuất UBD khử thổi điểm theo từng mẫu, không cần mô hình sạch tham chiếu; thử trên MMLU-pro và MATH-MCQA |
| Benchmark Đông Nam Á | [DeepSEA, arXiv 2610.26155](https://arxiv.org/abs/2610.26155) | arXiv 2026-10, chưa thấy venue (comment chỉ ghi link code) | Dịch chuyên nghiệp các dataset có sẵn sang 12 ngôn ngữ Đông Nam Á (có tiếng Việt), 5 tác vụ: toán, khoa học, QA, tóm tắt, dịch máy. Mô hình nhỏ giảm mạnh ở ngôn ngữ ít tài nguyên; suy luận và tóm tắt tốt hơn khi đi vòng qua tiếng Anh. Có phân tích fertility của tokenizer theo chữ viết |
| Benchmark đa ngôn ngữ đo gì | [Round-Trip Translation Reveals What Frontier Multilingual Benchmarks Miss](https://openreview.net/forum?id=oIZP1TKjHh) | ICLR 2027 submission, đang review | Benchmark đa ngôn ngữ kiểu MMLU dịch chủ yếu đo suy luận toán và nhớ sự kiện, không đo năng lực ngôn ngữ. Đề xuất dịch đi rồi dịch về (round-trip): tương quan ρ = 0.94 với đánh giá người dùng trên LMArena, không cần bản dịch tham chiếu. Giới thiệu benchmark LiT |
| Judge đa ngôn ngữ | [Primeape: A Multilingual Benchmark for Fine-grained Meta-evaluation of Judge Models](https://openreview.net/forum?id=Lasw9hSmih) | ARR Oct 2026 submission (công khai trên OpenReview) | 2,205 cặp câu trả lời, 7 ngôn ngữ (Anh, Pháp, Tây Ban Nha, Urdu, Hindi, Na Uy Bokmål, Yoruba; không có tiếng Việt), 11k nhãn ưu tiên kèm lý do. Yêu cầu judge giải thích không làm tăng đồng thuận với người; judge có thể giải thích nhất quán cho phán quyết trái với người |

## Liên hệ với chủ đề khác
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): GRPO cho tiếng Việt, cross-lingual collapse (RL1).
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): judge tiếng Việt (JG1), preference leakage (JG3).
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): ViHallu, probe tiếng Việt (HD1).
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): LoRA và model merging để thích nghi ngôn ngữ rẻ, giảm forgetting.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): dữ liệu chỉ dẫn tiếng Việt tổng hợp.
- [llm-absa](../../sentiment-absa/llm-absa/README.md), [llm-nli](../../nli-semantics/llm-nli/README.md), [llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): các tác vụ NLP tiếng Việt dùng LLM.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): idea 05 về context engineering bằng tiếng Việt.
