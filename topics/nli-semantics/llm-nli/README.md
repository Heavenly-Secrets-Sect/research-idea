---
title: "Chủ đề: Suy luận ngôn ngữ tự nhiên (NLI) trong kỷ nguyên LLM"
type: topic
topic: nli-semantics/llm-nli
status: active
owner:
date: 2026-12-22
---

# NLI trong kỷ nguyên LLM

**Natural language inference (NLI**, còn gọi là recognizing textual entailment) là bài toán: cho một **premise** (tiền đề) và một **hypothesis** (giả thuyết), xác định hypothesis được suy ra (**entailment**), mâu thuẫn (**contradiction**) hay không xác định (**neutral**). Trong kỷ nguyên LLM, NLI có ba vai trò: (1) một benchmark để đo LLM, vốn bị nghi chứa **artifact** (dấu vết bề mặt trong dữ liệu, ví dụ từ phủ định báo hiệu contradiction) và đã bão hòa; (2) một thành phần trong kiểm tra **factual consistency** (tính nhất quán sự thật: đầu ra có được tài liệu nguồn ủng hộ không), như SummaC, AlignScore, MiniCheck; (3) một tác vụ để nghiên cứu **human label variation** (người gán nhãn bất đồng một cách hợp lý) và suy luận bằng RL. Mảng NLI đa ngôn ngữ và tiếng Việt có ViNLI, ViANLI.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22 (web search và mở trang arXiv hoặc ACL Anthology), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| NLI cho factual consistency (nền tảng) | [Laban et al., SummaC, TACL 2022, arXiv 2111.09525](https://arxiv.org/abs/2111.09525) | NLI thất bại trước đó vì lệch độ hạt (câu so với tài liệu). Cắt tài liệu thành câu rồi gộp điểm; SummaCConv đạt balanced accuracy 74.4%, hơn trước khoảng 5%. Ra trước 2023, giữ lại vì là nền tảng |
| NLI cho factual consistency | [Zha et al., AlignScore, ACL 2023, arXiv 2305.16739](https://arxiv.org/abs/2305.16739) | Hàm alignment thống nhất học từ khoảng 4.7M mẫu gộp NLI, QA, paraphrase, fact verification... RoBERTa 355M ngang hoặc hơn metric dùng ChatGPT và GPT-4 trên 19 dataset zero-shot |
| NLI cho factual consistency | [Tang et al., MiniCheck, EMNLP 2024, arXiv 2404.10774](https://arxiv.org/abs/2404.10774) | Fact-checker cỡ nhỏ huấn luyện trên dữ liệu tổng hợp do GPT-4 sinh. MiniCheck-FT5 (770M) đạt mức GPT-4, chi phí thấp hơn 400 lần. Gộp benchmark LLM-AggreFact |
| Độ bền, artifact | [Stacey et al., "Improving the OOD Performance of Closed-Source LLMs on NLI Through Strategic Data Selection", Findings EACL 2026, arXiv 2505.20209](https://arxiv.org/abs/2505.20209) | Tinh chỉnh tăng in-distribution nhưng giảm mạnh ngoài phân phối (OOD). Ưu tiên mẫu khó giúp OOD khó; thay một phần dữ liệu bằng dữ liệu LLM sinh giúp OOD dễ. **Số khác nhau giữa các phiên bản:** snippet bản HTML v1 ghi mức tăng tới 1.5% và 3.7%; abstract bản hiện tại (v2) không ghi số |
| Độ bền, artifact | [Lu et al., FactNLI, Findings EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.1234/) | Dataset NLI tĩnh đã bão hòa. Ghép dần các sự kiện không mâu thuẫn vào premise và hypothesis của SNLI và MNLI; hiệu năng LLM giảm tới 30% |
| LLM làm NLI qua RL | [Miralles-González et al., "Evaluating the Scalability and Adversarial Generalization of GRPO-Trained NLI Models", arXiv 2504.18376](https://arxiv.org/abs/2504.18376) | GRPO huấn luyện chain-of-thought cho NLI ở 7B, 14B, 32B với LoRA/QLoRA, không cần rationale người viết, áp dụng được cho ANLI. Bản 32B lượng tử hóa AWQ chạy trong 22GB bộ nhớ CUDA |
| LLM làm NLI qua RL | [LogicReward, arXiv 2512.18196](https://arxiv.org/abs/2512.18196) (chưa xác minh) | Theo snippet: reward theo từng bước bằng cách dịch sang logic hình thức và kiểm tra bằng theorem prover; tăng 11.6% và 2% so với GPT-4o và o4-mini trên NLI và suy luận logic. Nơi đăng (ICLR 2026) chỉ thấy trong snippet |
| Human label variation | [Chen et al., "A Rose by Any Other Name", Findings ACL 2025, arXiv 2412.13942](https://arxiv.org/abs/2412.13942) | Giải thích do LLM sinh thay được giải thích của người khi ước lượng phân phối nhãn của người trên NLI, kể cả với tập test OOD |
| Human label variation | [Kulmizev et al., "Label and Explanation Variation in LLM-Based Annotation", ACL 2026](https://aclanthology.org/2026.acl-long.752/) | Tổ hợp (ensemble) LLM sinh được phân phối nhãn gần người nhưng có kiểu bất đồng riêng; giải thích dài hơn nhưng kém đa dạng về văn phong. LLM không nên thay thẳng người gán nhãn |
| Đa ngôn ngữ | [Kang et al., "Comparing Hallucination Detection Metrics for Multilingual Generation", arXiv 2402.10496](https://arxiv.org/abs/2402.10496) | Metric dựa trên NLI khớp đánh giá người trong nhiều thiết lập, nhưng bỏ sót hallucination một-sự-kiện và **thất bại ở ngôn ngữ ít tài nguyên** |
| Đa ngôn ngữ | [Poly-FEVER, arXiv 2503.16541](https://arxiv.org/abs/2503.16541) (chưa xác minh) | Theo snippet: 77,973 claim có nhãn, 11 ngôn ngữ, lấy từ FEVER, Climate-FEVER, SciFact |
| Tiếng Việt | [Huynh et al., ViNLI, COLING 2022](https://aclanthology.org/2022.coling-1.339) | Hơn 30,000 cặp premise–hypothesis từ hơn 800 bài báo, 13 chủ đề. Hệ thống tốt nhất còn kém người 14.20% accuracy |
| Tiếng Việt | [Huynh et al., ViANLI và NLIMoE, arXiv 2406.17716](https://arxiv.org/abs/2406.17716) | NLI đối kháng tiếng Việt đầu tiên, hơn 10,000 cặp, theo trang arXiv được nhận ở Expert Systems with Applications. **Số không khớp giữa các nguồn:** abstract bản hiện tại (v3) ghi XLM-R Large 45.5%, NLIMoE 47.3%; một snippet khác ghi mô hình mạnh nhất chỉ đạt 48.4% |
| Tiếng Việt | [ViHealthNLI, SIGUL 2024](https://aclanthology.org/2024.sigul-1.48.pdf) (chưa xác minh) | Theo snippet: NLI miền y tế tiếng Việt, lập luận rằng ViNLI là open-domain nên không hợp cho ứng dụng chuyên ngành |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **MiniCheck (arXiv 2404.10774, EMNLP 2024).** Công thức "dữ liệu tổng hợp + mô hình nhỏ" cho fact-checking, có code và benchmark; là khuôn trực tiếp cho checker tiếng Việt (NL1).
2. **Miralles-González et al. (arXiv 2504.18376).** GRPO cho NLI ở 7–32B, chạy được trong khoảng 22GB, khớp ràng buộc GPU của nhóm (NL2).
3. **ViANLI (arXiv 2406.17716).** Benchmark đối kháng tiếng Việt sẵn có, làm testbed cho NL1 và NL2.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra: OpenReview API (`/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission`, 25 kết quả đầu mỗi truy vấn) và arXiv API (bài nộp 2026-09-01 → 2026-12-23, có đọc trường comment). Truy vấn đánh số ở mục C của [gaps.md](gaps.md). Chỉ đọc abstract. Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Grounding tiếng Việt | [ViOMuRe, arXiv 2612.27085](https://arxiv.org/abs/2612.27085) | arXiv 2026-12, chưa thấy venue (abstract ghi dữ liệu sẽ công bố khi bài được nhận) | Benchmark QA có trích dẫn nhiều tài liệu đầu tiên cho tiếng Việt: 5,452 mục do LLM sinh, 6 miền, bằng chứng mức câu, hai chế độ phải từ chối trả lời. Chấm trên tập vàng 188 mục do người kiểm. LLM verifier được thử bỏ sót phần lớn lỗi cần suy luận qua nhiều đoạn. 13 mô hình: câu trả lời đúng thường không trích dẫn từng câu |
| Kiểm chứng claim tiếng Việt | [ViFinFactCheck, arXiv 2612.09879](https://arxiv.org/abs/2612.09879) | arXiv 2026-12, chưa thấy venue | 10,034 cặp claim–bằng chứng tài chính tiếng Việt (Supported, Refuted, NEI), claim do LLM sinh có kiểm soát nhãn, LLM thứ hai gán lại, người phân xử; κ = 0.84 trên 200 cặp. Có bằng chứng vàng thì gần bão hòa (encoder 92.7–93.6%, LLM 92.9–95.2%); mô hình chỉ đọc claim đạt 77%. Trên 286 claim tự nhiên, macro-F1 chỉ 54–58 (encoder) và 61–76 (LLM). LLM dùng để kiểm nhãn đạt điểm cao nhất chủ yếu nhờ lặp lại nhãn của chính nó |
| Visual entailment tiếng Việt | [OpenViVE, arXiv 2611.30161](https://arxiv.org/abs/2611.30161) | arXiv 2026-11, chưa thấy venue | 62,268 cặp ảnh–giả thuyết tiếng Việt từ 10,378 ảnh. Pipeline lai LLM–người có tinh chỉnh theo PMI giảm shortcut chỉ-đọc-giả-thuyết: độ chính xác lớp Contradiction khi chỉ đọc giả thuyết giảm từ 96% xuống 66%. PhoBERT-ConvNeXt đạt 84.84% accuracy; PhoBERT hơn XLM-R |
| Factual consistency ngoài tiếng Anh | [Evaluating Hallucination in Korean News Summarization: A Fine-Grained Benchmark and Metric Analysis](https://openreview.net/forum?id=ApQpS43NW0) | ARR Aug 2026 submission (công khai trên OpenReview) | Benchmark factual consistency tóm tắt tin tức tiếng Hàn, 15 loại lỗi, LLM hỗ trợ gán nhãn cộng đồng thuận nhiều judge và người phân xử. So metric lexical, NLI, alignment, tách atomic fact, LLM-as-a-judge: mỗi metric mạnh ở loại lỗi khác nhau, dùng một metric để lại điểm mù có hệ thống |
| Fact-checker ở điều kiện thật | [Rethinking the Evaluation of LLM Fact-Checkers](https://openreview.net/forum?id=7ymjWOpX8E) | ARR Oct 2026 submission (công khai trên OpenReview) | JSFactCheckBench tiếng Nhật: 1,913 claim, có thời điểm tham chiếu và mức quan trọng. Cả 6 LLM kiểm claim trả lời trực tiếp câu hỏi kém hơn claim phụ; điểm giảm khi phải tìm nội dung trong nguồn dài hơn hoặc nhiều nguồn, và (với 4 mô hình mở) khi thêm câu hỏi và câu trả lời xung quanh |
| Shortcut hay ghi nhớ trên NLI | [Shortcuts or Memorisation? Revisiting Data Corruption in NLU with LLMs, arXiv 2611.16843](https://arxiv.org/abs/2611.16843) | arXiv 2026-11 (bản v2), chưa thấy venue | 8 LLM và encoder fine-tune trên GLUE và ba vòng ANLI. Bỏ hết danh từ: giữ 36–72% hiệu năng trên mức ngẫu nhiên ở MNLI nhưng chỉ 14–29% ở ANLI. Không thấy liên hệ giữa mức phơi nhiễm (đếm n-gram trong dữ liệu pretrain) và độ bền. 368 mục mới do người kiểm cho thấy độ bền đến từ shortcut của dataset, không phải ghi nhớ |
| Phân phối nhãn do LLM nói ra | [Auditing Verbalized Distributions Under Human Label Variation](https://openreview.net/forum?id=zvcXTo9sC0) | ARR Oct 2026 submission (công khai trên OpenReview) | Đặt ba tiêu chí cho phân phối nhãn verbalised (nhất quán nội tại, ổn định khi chạy lại, nhất quán giữa các cách hỏi). Không mô hình nào thỏa ổn định tiêu chí nào; vi phạm nặng nhất đúng ở các mẫu người bất đồng |
| RL cho fact-checking | [Training Fact-Checkers with Reinforcement Learning](https://openreview.net/forum?id=omauAGDEnW) | ICLR 2027 submission, đang review | FactCheckRL huấn luyện agent kiểm sự thật có tìm kiếm web bằng RL; trên hai tập do người kiểm, hơn hẳn SAFE, VeriScore, FaStFact; dùng làm reward factuality trong RL online |
| Phát hiện hallucination mức span | [Palimpsest: Bidirectional Scoring for Span-Level Hallucination Detection](https://openreview.net/forum?id=fPksGO5qgo) | ICLR 2027 submission, đang review | Dùng masked diffusion LM chấm span bằng ngữ cảnh hai phía. Scorer MDLM 8B ngang AR mạnh nhất (nhiều tham số hơn 3.9 lần) trên BUMP; hơi kém trên LLM-AggreFact |

## Liên hệ với chủ đề khác
- [llm-factuality/hallucination-detection](../../llm-factuality/hallucination-detection/README.md): checker dựa trên NLI là một nhánh lớn của phát hiện hallucination.
- [llm-evaluation/llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): LLM làm NLI judge và chấm factual consistency.
- [llm-reasoning/reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): GRPO cho NLI, reward bằng nhãn entailment.
- [low-resource-nlp/vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): ViNLI, ViANLI, NLI y tế tiếng Việt.
- [information-extraction/llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): IE theo guideline cũng là một dạng suy luận entailment.
- [multimodal-lvlm/lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): kiểm tra nhất quán giữa ảnh và văn bản.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): checker kiểu AlignScore có thể dùng để kiểm câu trả lời RAG có bám nguồn không.
