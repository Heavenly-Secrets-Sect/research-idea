---
title: "Chủ đề: Machine unlearning cho LLM"
type: topic
topic: llm-security-privacy/machine-unlearning
status: active
owner:
date: 2026-12-22
---

# Machine unlearning cho LLM

- **Machine unlearning:** làm cho mô hình đã huấn luyện "quên" một phần dữ liệu hoặc kiến thức (forget set), mà vẫn giữ năng lực chung (retain set), không phải huấn luyện lại từ đầu. Với LLM, phần lớn phương pháp là *approximate unlearning* (xấp xỉ): fine-tune thêm theo hướng ngược, ví dụ gradient ascent, NPO (Negative Preference Optimization, coi câu trả lời cần quên như phản hồi bị loại trong preference optimization), RMU (làm nhiễu biểu diễn nội bộ khi gặp kiến thức nguy hiểm).
- **Benchmark:** TOFU (tác giả hư cấu, quên thông tin cá nhân của họ), WMDP (kiến thức nguy hiểm về sinh học, hóa học, an ninh mạng), MUSE (đánh giá sáu chiều, gồm rò rỉ privacy và khả năng mở rộng).
- **Cạm bẫy đánh giá:** kiến thức tưởng đã quên có thể quay lại qua *relearning attack* (fine-tune trên một ít dữ liệu liên quan, kể cả dữ liệu vô hại), lượng tử hóa, steering (cộng một vector vào biểu diễn lúc suy luận), hoặc hỏi bằng ngôn ngữ khác. Nhiều bài kết luận unlearning hiện nay chỉ **che** (suppression) chứ không **xóa**.
- **Pháp lý:** quyền được xóa dữ liệu, ví dụ GDPR Điều 17 (right to be forgotten), là một động lực chính. Ở Việt Nam có Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân (chưa xác minh trong lần tra này, cần đọc văn bản gốc trước khi trích).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22, chủ yếu đọc abstract (qua arXiv API) và snippet. Mọi arXiv ID trong bảng đã được đối chiếu tiêu đề và năm trên arXiv.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Phương pháp sớm | [Who's Harry Potter?, arXiv 2310.02238](https://arxiv.org/abs/2310.02238); [NPO, arXiv 2404.05868](https://arxiv.org/abs/2404.05868) | Quên kiến thức về bộ Harry Potter bằng nhãn thay thế; NPO tránh sụp đổ mô hình mà gradient ascent hay gặp |
| Benchmark | [TOFU, arXiv 2401.06121](https://arxiv.org/abs/2401.06121); [WMDP, ICML 2024, arXiv 2403.03218](https://arxiv.org/abs/2403.03218); [MUSE, ICLR 2025, arXiv 2407.06460](https://arxiv.org/abs/2407.06460); [OpenUnlearning, arXiv 2506.12618](https://arxiv.org/abs/2506.12618) | Tác giả hư cấu; kiến thức nguy hiểm, kèm phương pháp RMU; sáu chiều đánh giá; khung thống nhất phương pháp và metric |
| Tính bền | [Eight Methods to Evaluate Robust Unlearning, arXiv 2402.16835](https://arxiv.org/abs/2402.16835); [Unlearning or Obfuscating? (benign relearning), ICLR 2025, arXiv 2406.13356](https://arxiv.org/abs/2406.13356); [An Adversarial Perspective on Machine Unlearning for AI Safety, TMLR, arXiv 2409.18025](https://arxiv.org/abs/2409.18025); [Catastrophic Failure via Quantization, ICLR 2025, arXiv 2410.16454](https://arxiv.org/abs/2410.16454) | Relearning trên bài báo y khoa công khai làm mô hình nói lại kiến thức vũ khí sinh học đã "quên"; tấn công đối kháng phục hồi kiến thức; chỉ cần lượng tử hóa cũng làm lộ lại kiến thức |
| Làm bền hơn | [Distillation Robustifies Unlearning, NeurIPS 2025, arXiv 2506.06278](https://arxiv.org/abs/2506.06278) | Chưng cất mô hình đã unlearn sang mô hình mới để kháng relearning |
| Chính sách, pháp lý | [Machine Unlearning Doesn't Do What You Think, NeurIPS 2025, arXiv 2412.06966](https://arxiv.org/abs/2412.06966); [Governing AI Forgetting, arXiv 2602.14553](https://arxiv.org/abs/2602.14553); [Unlearning at Scale, arXiv 2508.12220](https://arxiv.org/abs/2508.12220); [Models in the dark (GDPR, Annual Privacy Forum 2026), arXiv 2606.05946](https://arxiv.org/abs/2606.05946) | Khoảng cách giữa mục tiêu chính sách và năng lực kỹ thuật; kiểm toán tuân thủ là bài toán kiểm định xác suất; xóa chính xác theo GDPR Điều 17 như bài toán hệ thống. Lưu ý: tiêu đề 2508.12220 trên arXiv hiện là "Unlearning at Scale: State-Exact Trace-Preserving Deletion in Billion-Parameter Language Models", khác tiêu đề trong snippet |
| Đa ngôn ngữ | [Multilingual Unlearning: Transfer, Dynamics, and Reversibility, ICML 2026, arXiv 2606.03291](https://arxiv.org/abs/2606.03291); [Multilingual Amnesia, arXiv 2601.05641](https://arxiv.org/abs/2601.05641); [Cross-Lingual Unlearning, arXiv 2601.06675](https://arxiv.org/abs/2601.06675) | 2606.03291 mở rộng TOFU ra 5 ngôn ngữ: unlearning chủ yếu tác động ở layer giải mã cuối; một vector steering lúc suy luận phục hồi 50% (Qwen) và 90% (Gemma) kiến thức đã quên (theo abstract) |
| Benchmark đa ngôn ngữ | [Knowledge Beyond Language, ACL 2026, arXiv 2605.14404](https://arxiv.org/abs/2605.14404); [CLLPU, arXiv 2609.05976](https://arxiv.org/abs/2609.05976); [μ²-Bench, arXiv 2609.20945](https://arxiv.org/abs/2609.20945) | CLLPU: 10 ngôn ngữ, 800 cặp đơn vị kiến thức, 72.000 câu hỏi, Llama-3.1-8B-Instruct; quên không đủ khi cần quên mọi ngôn ngữ, nhưng lan quá biên khi chỉ cần quên một ngôn ngữ (theo abstract) |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Unlearning or Obfuscating? (ICLR 2025, arXiv 2406.13356):** định nghĩa rõ relearning attack, rẻ để tái lập trên mô hình 7–8B, là phép thử bắt buộc cho mọi idea ở đây.
2. **Multilingual Unlearning: Transfer, Dynamics, and Reversibility (ICML 2026, arXiv 2606.03291):** khung TOFU đa ngôn ngữ, mở rộng được sang tiếng Việt (gap MU1).
3. **Machine Unlearning Doesn't Do What You Think (NeurIPS 2025, arXiv 2412.06966):** nền cho phần pháp lý (gap MU3).

## Liên hệ với chủ đề khác
- [rag-privacy](../rag-privacy/README.md): xóa dữ liệu khỏi kho RAG dễ hơn xóa khỏi trọng số; đây là phương án thay thế unlearning khi dữ liệu cá nhân chỉ nằm trong retrieval.
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): fine-tune LoRA và merging là các thao tác hậu kỳ phổ biến có thể làm kiến thức đã quên quay lại; task negation là một cách unlearning.
- [prompt-injection-agents](../prompt-injection-agents/README.md): cùng tinh thần "đánh giá dưới attacker thích nghi".
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tiếng Việt chưa thấy trong các benchmark unlearning đa ngôn ngữ đã tra.
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): sau unlearning, mô hình có thể bịa thay vì từ chối, cần đo.
