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
