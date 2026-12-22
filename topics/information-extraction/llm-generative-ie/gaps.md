---
title: Gap của trích xuất thông tin sinh với LLM
type: gap-analysis
topic: information-extraction/llm-generative-ie
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: trích xuất thông tin sinh với LLM

**Phạm vi đã tra (2026-12-22):** 8 lần web search và 2 lần mở trang arXiv, đọc abstract và snippet. Chưa đọc toàn văn bài nào. Các truy vấn gồm: GoLLIE, KnowCoder, InstructUIE, UniversalNER, survey generative IE, "LLM is not a good few-shot information extractor", RLVR/GRPO cho NER và RE (2025), document-level IE benchmark (2025), "Vietnamese named entity recognition relation extraction LLM 2025". Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| LLM chỉ prompt (không tinh chỉnh) có thay được mô hình IE đã tinh chỉnh không? | Đã lấp (câu trả lời: chưa, ít nhất với mô hình năm 2023) | 2303.08559, 2305.14450 |
| Một mô hình instruction-tuned có làm được nhiều tác vụ IE và schema chưa thấy không? | Đã lấp | InstructUIE 2304.08085, UniversalNER 2308.03279, GoLLIE 2310.03668, KnowCoder 2403.07969 |
| Biểu diễn schema bằng code có giúp không? | Đã lấp | GoLLIE, KnowCoder, KnowCoder-X 2411.04794 |
| RLVR có giúp IE ngoài miền không? | Lấp một phần (chủ yếu RE, tiếng Anh và tiếng Trung) | 2505.22068, R1-RE 2507.04642, LA-RL 2607.23420 |
| LLM có làm tốt IE trên tài liệu rất dài không? | Đã có benchmark, câu trả lời: chưa | AOE 2507.16271, ExtractBench 2602.12247 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **IE1** | **IE tiếng Việt theo guideline với LLM mở 7–32B.** Viết guideline (và schema dạng code kiểu GoLLIE) bằng tiếng Việt hay tiếng Anh thì tốt hơn; so với PhoBERT đã tinh chỉnh trên NER và RE tiếng Việt | Trong các nguồn đã tra ngày 2026-12-22 (truy vấn "Vietnamese named entity recognition relation extraction LLM 2025"), chưa thấy bài về RE tiếng Việt với LLM. Bài NER tiếng Việt gần nhất (En-ViMedNER, chưa xác minh) cho thấy LLM prompt còn thua PhoBERT. KnowCoder-X đánh giá trên ngôn ngữ chưa thấy nhưng abstract không nêu tên ngôn ngữ | chưa viết |
| **IE2** | **Độ nhạy với guideline.** Đổi cách diễn đạt, rút gọn, hay chèn mâu thuẫn vào annotation guideline thì mô hình kiểu GoLLIE thay đổi kết quả bao nhiêu; mô hình có thực sự *đọc* guideline hay chỉ nhớ tên nhãn | GoLLIE có ablation "guideline chi tiết quan trọng", nhưng trong các abstract đã tra chưa thấy thí nghiệm nhiễu loạn (perturbation) có hệ thống lên guideline | chưa viết |
| **IE3** | **RLVR cho IE ở ngôn ngữ ít tài nguyên và với nhãn nhiễu.** Reward F1 khi nhãn vàng lấy từ LLM-as-annotator (LLM gán nhãn thay người) thay vì nhãn người | Các bài RLVR đã tra (2505.22068, 2507.04642, 2607.23420) dùng dataset tiếng Anh, tiếng Trung hoặc dataset riêng có nhãn người. Chưa thấy trong các nguồn đã tra bài nào xét RLVR khi nhãn là nhãn bạc (silver label) | chưa viết |
| **IE4** | **Chiến lược chia nhỏ cho document-level IE trên mô hình mở.** So đọc thẳng long-context với cắt đoạn rồi gộp (chunk-and-merge) và agent nhiều bước, đo cả F1 lẫn chi phí token | AOE và ExtractBench đánh giá chủ yếu LLM frontier. Chưa thấy trong các abstract đã tra một so sánh có kiểm soát trên mô hình mở 7–32B | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| IE2 Độ nhạy guideline | Trung bình–cao | Thấp (chỉ inference GoLLIE và mô hình mở có sẵn) | **Làm trước**: nhanh có kết quả, không cần huấn luyện |
| IE1 IE tiếng Việt theo guideline | Cao (ở mảng tiếng Việt) | Thấp–trung bình (LoRA trên 7–8B, dataset NER công khai như PhoNER_COVID19) | **Hướng chính**, nối với low-resource-nlp/vietnamese-llm. Cần kiểm tra giấy phép dataset |
| IE3 RLVR với nhãn bạc | Trung bình | Trung bình (GRPO trên 7B cần vài GPU, có thể dùng LoRA) | Làm sau IE1, dùng chính dữ liệu bạc của IE1 |
| IE4 Document-level trên mô hình mở | Trung bình | Trung bình–cao (input rất dài) | Thu nhỏ: chọn vài tác vụ của AOE có input ngắn nhất |
