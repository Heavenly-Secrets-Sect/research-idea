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

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`, venueid `ICLR.cc/2027/Conference/Submission` và `aclweb.org/ACL/ARR/2026/October/Submission`) và arXiv API (bài nộp 2026-10-01 → 2026-12-23, đọc cả comment). Truy vấn cụ thể ghi ở [gaps.md](gaps.md), mục C. **Mọi bài dưới đây chưa qua bình duyệt xong, kết quả và cả nội dung có thể đổi.** Bài ICLR 2027 ẩn danh nên không ghi tác giả. Chỉ đọc abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Đa ngôn ngữ | [Linguistic Loopholes in LLM Unlearning: From a 174-Language–Script Benchmark to Coverage-Aware Unlearning](https://openreview.net/forum?id=uHcgRQTtw5) | ICLR 2027 submission, đang review | Benchmark Cross-lingual Unlearning Tensor: 174 cặp ngôn ngữ–chữ viết, 25 kiểu paraphrase. Bài toán "ngân sách ngôn ngữ": chọn một tập ngôn ngữ nguồn để quên lan rộng nhất. COVER giảm residual access ở ngôn ngữ không được giám sát 7.8–27.3% (tương đối) so với chọn đều; có thử trên dữ liệu LORELEI dịch bởi người. Abstract không nêu tiếng Việt có trong danh sách hay không |
| Đa ngôn ngữ | [How Well Does LLM Unlearning Generalize?](https://openreview.net/forum?id=HXWNgUXeAl) | ICLR 2027 submission, đang review | 14 objective, 2 họ mô hình, 8 dạng truy vấn, 4 tấn công bằng prompt, tới 18 ngôn ngữ. Quên không chuyển giữa dạng hỏi-đáp và dạng nguyên văn; chuyển được qua đa số ngôn ngữ, trừ ngôn ngữ ít tài nguyên. Cập nhật ở FFN tổng quát hóa tốt nhất. Phát hành AUGUNLEARNING |
| Đa ngôn ngữ | [LATTE: Language-Aligned Training for Transferable Erasure in Multilingual LLMs](https://openreview.net/forum?id=66NtkqZXik) | ICLR 2027 submission, đang review | Quên chỉ bằng tiếng Anh chuyển tốt hơn sang ngôn ngữ có biểu diễn gần tiếng Anh. LATTE căn biểu diễn các ngôn ngữ ngay lúc fine-tune để sau đó chỉ cần dữ liệu quên một ngôn ngữ. Llama-3.2-3B-Instruct, Qwen2.5-3B-Instruct, tới 10 ngôn ngữ |
| Lượng tử hóa | [Forgetting That Sticks: Quantization-Permanent Unlearning via Circuit Attribution (MANSU)](https://openreview.net/forum?id=bueqgdoyyD) | ICLR 2027 submission, đang review | Lượng tử 4-bit đảo ngược unlearning một cách có hệ thống: cập nhật RMS mỗi tham số thấp hơn 47–828 lần ngưỡng NF4. MANSU dồn cập nhật vào một circuit nhỏ và đặt ngưỡng độ lớn theo bộ lượng tử |
| Tấn công phục hồi | [A Few Bits Break Forgetting: Bit-Flip Relearning Attack (BFRA)](https://openreview.net/forum?id=lWNXJFIYXn) | ICLR 2027 submission, đang review | Phục hồi kiến thức đã quên chỉ bằng vài chục bit flip lúc chạy, không fine-tune. 3 tác vụ, 14 cấu hình mô hình–dữ liệu, 12 phương pháp unlearning |
| Tấn công phục hồi | [Towards Probabilistic Unlearning Attacks on Large Language Models](https://openreview.net/forum?id=fURGNAZBpx) | ICLR 2027 submission, đang review | Thông tin vẫn lộ khi lấy mẫu lặp dù một câu trả lời đơn lẻ có vẻ đã quên. GRPO phục hồi tốt hơn SFT; phá được RULE-NPO. Harry Potter QA, TOFU, WMDP |
| Chống relearning | [CINDER: Twin-Referenced Training for Relearning-Resistant Unlearning](https://openreview.net/forum?id=MrbsY6Iy4J) | ICLR 2027 submission, đang review | Mốc so sánh là "mô hình sinh đôi" huấn luyện không có forget set; mô phỏng tấn công fine-tune ngay trong huấn luyện. Kiểm định non-inferiority có ngưỡng đặt trước, giao thức 8 trục đăng ký trước; mô hình 0.5B, 1.5B, 3B |
| Kiểm toán | [Auditing of Unlearning Algorithms](https://openreview.net/forum?id=qNaZE6FrhA) | ICLR 2027 submission, đang review | Auditor dạng kiểm định giả thuyết dùng membership inference để tính cận dưới thực nghiệm cho tham số zCDP ρ; bác bỏ được chứng nhận sai. Chủ yếu CIFAR-100, có mở rộng tới Llama-3.2-1B trên TOFU |
| Kiểm toán | [Towards Substantive LLM Unlearning: RUMOR và Unlearning Depth](https://openreview.net/forum?id=viLtzsjimG); [TRIAGE](https://openreview.net/forum?id=PlCqBcfwkd) | Cả hai: ICLR 2027 submission, đang review | RUMOR kiểm metric unlearning có phân biệt được mức kiến thức còn sót qua nhiều dạng diễn đạt và dưới tấn công ở mức mô hình không. TRIAGE dùng xấp xỉ Fisher/Hessian để xếp cập nhật thành no-op, cục bộ một phần, lan rộng, phá hủy toàn cục; 12 phương pháp, 4 mô hình, WMDP/TOFU/MUSE |
| Biểu diễn ẩn | [Do LLMs Really Forget? Hidden-State Leakage in Model Unlearning (PARS)](https://openreview.net/forum?id=9pUhrLwSYh) | ICLR 2027 submission, đang review | Đầu ra không lộ nhưng probe trên hidden state vẫn khôi phục được thông tin nhạy cảm (TOFU, MUSE, WMDP). PARS tối thiểu hóa thông tin trích được từ biểu diễn |
| Agent | [When Unlearning Meets the Harness: Helpful Assistance, Harmful Recovery](https://openreview.net/forum?id=wFimNDnUW3) | ICLR 2027 submission, đang review | Với tool unlearning, harness của agent (gợi ý suy luận, sửa đầu ra) khôi phục năng lực đã gỡ mà không đổi tham số, không cần prompt đối kháng |
| Kiểm tra độ bền | [RECAP, arXiv 2612.27494](https://arxiv.org/abs/2612.27494) | arXiv 2026-12, chưa thấy venue (comment trống) | 7 tấn công black-box, 3 chiến lược prompt, 5 backbone, 7 baseline; 252.000 mẫu TOFU và 1.072.980 mẫu WMDP. Adversarial probing black-box phục hồi kiến thức mà đánh giá chuẩn coi là đã quên |

Ghi chú trạng thái: [Mode-Avoiding Unlearning via Negative-Order Rényi Divergence, arXiv 2612.37178](https://arxiv.org/abs/2612.37178) có comment arXiv "Accepted to ICLR 2027", nhưng trên OpenReview ngày 2026-12-23 bài là [ICLR 2027 Conference Submission](https://openreview.net/forum?id=H8S97moUKI) (venueid `ICLR.cc/2027/Conference/Submission`), tức vẫn đang review. Cùng tình huống với 2606.24596 bên [llm-fairness-bias](../../trustworthy-ml/llm-fairness-bias/README.md).

## Liên hệ với chủ đề khác
- [rag-privacy](../rag-privacy/README.md): xóa dữ liệu khỏi kho RAG dễ hơn xóa khỏi trọng số; đây là phương án thay thế unlearning khi dữ liệu cá nhân chỉ nằm trong retrieval.
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): fine-tune LoRA và merging là các thao tác hậu kỳ phổ biến có thể làm kiến thức đã quên quay lại; task negation là một cách unlearning.
- [prompt-injection-agents](../prompt-injection-agents/README.md): cùng tinh thần "đánh giá dưới attacker thích nghi".
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tiếng Việt chưa thấy trong các benchmark unlearning đa ngôn ngữ đã tra.
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): sau unlearning, mô hình có thể bịa thay vì từ chối, cần đo.
