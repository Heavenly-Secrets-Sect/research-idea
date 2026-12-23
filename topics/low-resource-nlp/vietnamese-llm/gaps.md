---
title: Gap của LLM tiếng Việt
type: gap-analysis
topic: low-resource-nlp/vietnamese-llm
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: LLM tiếng Việt và thích nghi mô hình

**Phạm vi đã tra (2026-12-22):** 5 lần web search (VMLU, CPT và mở rộng tokenizer tiếng Việt, benchmark văn hóa tiếng Việt, suy luận tiếng Việt bằng GRPO, contamination của benchmark tiếng Việt), cộng 2 lần tra liên quan ở các chủ đề khác (hallucination đa ngôn ngữ, judge đa ngôn ngữ). Mở trang arXiv abs hoặc ACL Anthology của phần lớn bài trong README. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Mô hình tiếng Việt huấn luyện từ đầu hoặc CPT | Đã có nhiều | PhoGPT 2311.02945, VinaLLaMA 2312.11011, Vi-Mistral-X 2403.15470, VAI-1.3 2612.05507 |
| Benchmark kiến thức và đa tác vụ tiếng Việt | Đã có | ViLLM-Eval 2404.11086, VMLU (ACL 2025), 2403.02715, SEA-HELM 2502.14301 |
| Mở rộng tokenizer có số liệu cho tiếng Việt | Đã có (một mô hình MoE 8B) | 2607.15232 |
| Mô hình suy luận tiếng Việt bằng GRPO | Đã có | GreenMind 2504.16832 |
| Benchmark văn hóa và hallucination tiếng Việt | Đã có | VIVID 2608.03095, ViHallu 2601.04711 |
| Contamination trên benchmark đa ngôn ngữ | Lấp một phần, không có VMLU | [Contamination Report for Multilingual Benchmarks, arXiv 2410.16186](https://arxiv.org/abs/2410.16186) (chưa xác minh, chỉ thấy kết quả tìm kiếm) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **VN1** | **Contamination và bão hòa của benchmark tiếng Việt.** VMLU và ViLLM-Eval dùng câu hỏi kiểu đề thi, nhiều đề có thể đã lên web. Kiểm tra mô hình mở (Qwen, Llama, Gemma, mô hình tiếng Việt) có nhớ câu hỏi không, bằng các phương pháp black-box và gray-box trong các survey contamination, và dựng một tập kiểm chứng mới để so | Không thấy bài nào kiểm tra contamination riêng cho VMLU trong các nguồn đã tra (search 2026-12-22: "Vietnamese LLM benchmark data contamination VMLU leakage", "VMLU benchmark"). Bài 2410.16186 xét 7 benchmark đa ngôn ngữ nhưng theo kết quả tìm kiếm không có VMLU. Điểm VMLU của mô hình lớn đã cao (85.47 theo abstract VAI-1.3) | chưa viết |
| **VN2** | **Mở rộng tokenizer và CPT ở quy mô nhỏ.** Với mô hình dense 1.5–8B và vài tỷ token tiếng Việt, mở rộng tokenizer có đáng không, so với giữ tokenizer gốc và chỉ CPT hoặc LoRA. Đo đồng thời: số token mỗi câu, điểm VMLU, điểm tiếng Anh (forgetting), tốc độ suy luận | 2607.15232 làm trên một mô hình MoE 8B với nguồn lực công ty. Vi-Mistral-X và VinaLLaMA mở rộng tokenizer nhưng abstract không có ablation. Chưa thấy so sánh có kiểm soát ở ngân sách của lab nhỏ trong các nguồn đã tra (2026-12-22) | chưa viết |
| **VN3** | **CPT tiếng Việt có giúp hiểu văn hóa không.** VIVID cho thấy mô hình chuyên tiếng Việt kém mô hình đa ngôn ngữ ở thành ngữ, tục ngữ. Tách xem lỗi do mô hình nền nhỏ hay do dữ liệu CPT thiếu văn bản văn hóa, bằng cách so cặp mô hình trước và sau CPT cùng cỡ | Search 2026-12-22 ("Vietnamese cultural benchmark LLM culture alignment") chỉ ra benchmark, chưa thấy công trình về phương pháp cultural alignment cho tiếng Việt | chưa viết |
| **VN4** | **Benchmark tiếng Việt chấm bằng LLM judge có đáng tin không.** VMLU gợi ý dùng LLM mở làm judge; VIVID dùng judge. Cần meta-evaluation có nhãn người | Trùng với JG1 của llm-as-judge, ghi ở đây để liên kết | (xem llm-as-judge JG1) |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| VN1 Contamination benchmark tiếng Việt | Cao | Thấp: chỉ inference trên mô hình mở, cộng công soạn tập kiểm chứng nhỏ | **Làm trước và là hướng chính**: kết quả có ích cho cả cộng đồng NLP tiếng Việt |
| VN2 Tokenizer và CPT quy mô nhỏ | Trung bình | Trung bình–cao (CPT vài tỷ token trên vài GPU là giới hạn trên) | Thu nhỏ: mô hình 1.5B, so ba cấu hình |
| VN3 CPT và văn hóa | Trung bình–cao | Thấp nếu dùng cặp mô hình công khai có sẵn | Phụ thuộc có tìm được cặp mô hình trước và sau CPT không |
| VN4 Judge tiếng Việt | Cao | Thấp–trung bình | Làm chung với llm-as-judge JG1 |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, ba venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission` (chỉ bài API trả về công khai), 25 kết quả đầu mỗi truy vấn mỗi venue; arXiv API với `submittedDate` 2026-09-01 → 2026-12-23, 30 kết quả mới nhất mỗi truy vấn, có đọc comment để biết trạng thái venue. Chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (OpenReview, cả ba venue trừ khi ghi khác):
1. `Vietnamese`
2. `Vietnamese LLM`
3. `Vietnamese benchmark` (ARR Aug lỗi 429)
4. `low-resource language`
5. `Southeast Asian`
6. `tokenizer expansion` (ARR Aug lỗi 429)
7. `continual pretraining language adaptation`
8. `cultural benchmark`
9. `multilingual contamination`
10. `benchmark contamination`
11. `VMLU` (0 kết quả ở cả ba venue)
12. `vocabulary expansion`
13. `language adaptation`

Truy vấn arXiv:
14. `abs:Vietnamese AND abs:benchmark`
15. `abs:"Southeast Asian" AND abs:"language model"`
16. `abs:contamination AND abs:multilingual`
17. Lỗi 429 sau nhiều lần thử lại, chưa có kết quả: `abs:Vietnamese AND abs:"language model"`, `abs:Vietnamese AND abs:LLM`, `abs:Vietnamese AND abs:tokenizer`

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **VN1** Contamination và bão hòa của benchmark tiếng Việt (VMLU, ViLLM-Eval) | **Vẫn mở** (có công cụ mới) | [Benchmark Deja Vu](https://openreview.net/forum?id=DEo5cLf1K3); [Uncovering the Tells](https://openreview.net/forum?id=70mhG1dA8H); [Ensemble Perspective/UBD](https://openreview.net/forum?id=2OS7rGWS5W) | Truy vấn 11 (`VMLU`) không ra bài nào; truy vấn 1, 14 không ra bài contamination cho benchmark tiếng Việt. Ba bài trên chỉ làm trên MMLU, MMLU-Pro, GPQA, HLE, MATH-MCQA. Deja Vu hợp nhất cho VN1 vì VMLU cũng là trắc nghiệm: detector có giả thuyết null hiệu chỉnh thiên hướng chọn đáp án, cộng testbed "trước khi phơi nhiễm đoán ngẫu nhiên" để dựng tập kiểm chứng. Nên dùng Deja Vu và UBD làm baseline thay vì tự chế detector |
| **VN2** Mở rộng tokenizer và CPT ở quy mô nhỏ (1.5–8B) | **Vẫn mở** | [Whose Tokenizer?](https://openreview.net/forum?id=rH77LCJMAG); [Plasticity Loss](https://openreview.net/forum?id=0H9Qwt6mOj); [Multi-Dimensional Data Selection](https://openreview.net/forum?id=9TZ0lY5lLg) | Whose Tokenizer? cho bằng chứng tokenizer quan trọng hơn với ngôn ngữ ít dữ liệu, nhưng huấn luyện từ đầu và đo BPB, không mở rộng tokenizer của mô hình có sẵn; abstract không nêu tiếng Việt có trong 31 ngôn ngữ không. Bài plasticity (tối đa 314M, dò tiếng Việt) gợi ý thêm một biến cần kiểm soát trong VN2: checkpoint huấn luyện càng lâu thì CPT càng kém hiệu quả. Bài chọn dữ liệu CPT 1B giữ tokenizer gốc |
| **VN3** CPT tiếng Việt có giúp hiểu văn hóa không | **Bị đe dọa một phần** | [Multi-Dimensional Data Selection](https://openreview.net/forum?id=9TZ0lY5lLg) | Bài này chọn dữ liệu CPT theo chiều "cultural nuance" do người bản ngữ chấm cho 7 ngôn ngữ Đông Nam Á, và thấy thêm chiều này không giúp đều. Phần đo chỉ là perplexity giữ riêng, không đo benchmark văn hóa (kiểu VIVID), và abstract không nói có tiếng Việt. Câu hỏi của VN3 (tách lỗi do cỡ mô hình nền hay do dữ liệu CPT, đo trên thành ngữ, tục ngữ) vẫn còn; cần mở PDF xem danh sách ngôn ngữ và có công bố rater không |
| **VN4** LLM judge cho benchmark tiếng Việt | **Vẫn mở** | [Primeape](https://openreview.net/forum?id=Lasw9hSmih); [Multi-Dimensional Data Selection](https://openreview.net/forum?id=9TZ0lY5lLg) | Primeape là meta-evaluation judge đa ngôn ngữ có nhãn người nhưng không có tiếng Việt. Bài chọn dữ liệu cho thấy LLM judge lệch người bản ngữ nhiều nhất ở chiều văn hóa, củng cố lý do cần nhãn người cho VN4. Vẫn trùng với JG1 bên llm-as-judge |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **VN5** | **Điểm tiếng Việt trên benchmark dịch đo năng lực tiếng Việt hay chỉ đo suy luận.** Chạy round-trip translation (Anh–Việt–Anh, Việt–Anh–Việt) cho 10–15 mô hình mở, so thứ hạng với điểm VMLU và phần tiếng Việt của DeepSEA, và với một tập nhỏ đánh giá ưu tiên của người Việt | [Round-Trip Translation](https://openreview.net/forum?id=oIZP1TKjHh) (truy vấn 9); [DeepSEA 2610.26155](https://arxiv.org/abs/2610.26155) (truy vấn 14, 15), tra 2026-12-23 | Rẻ: chỉ inference. Bài round-trip cho ρ = 0.94 với LMArena nhưng abstract không nói có tách riêng tiếng Việt. Nối với VN1 (điểm cao có thể do nhớ đề) và VN4 (judge) |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
