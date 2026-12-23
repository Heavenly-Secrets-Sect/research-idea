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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, ba venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission` (chỉ bài API trả về công khai), 25 kết quả đầu mỗi truy vấn mỗi venue; arXiv API với `submittedDate` 2026-09-01 → 2026-12-23, có đọc comment. Chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (OpenReview, cả ba venue):
1. `information extraction`
2. `named entity recognition`
3. `relation extraction`
4. `annotation guidelines`
5. `document-level extraction`
6. `event extraction`
7. `silver labels distillation extraction`
8. `LLM-as-annotator` (gần như không có kết quả)
9. `sentiment LLM annotation` (chạy cho llm-absa, ra thêm SDA và bài audit định nghĩa nhãn)
10. `Vietnamese`, `Vietnamese LLM` (chạy cho vietnamese-llm; không ra bài IE tiếng Việt)

Truy vấn arXiv:
11. `abs:"information extraction" AND abs:LLM`
12. `abs:"named entity" AND abs:LLM AND abs:"low-resource"`
13. `abs:Vietnamese AND abs:benchmark` (chạy cho vietnamese-llm)

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **IE1** IE tiếng Việt theo guideline với LLM mở 7–32B, so với PhoBERT | **Vẫn mở** | [GenDisKD](https://openreview.net/forum?id=bgiQLDBHp9); [Nepali NER, arXiv 2611.08967](https://arxiv.org/abs/2611.08967) | Truy vấn 10, 12, 13 không ra bài IE tiếng Việt với LLM. GenDisKD (ICLR 2027 submission) distill cả thầy sinh và thầy phân biệt cho NER xuyên ngôn ngữ trên 3 benchmark, abstract không nêu ngôn ngữ. Bài Nepali (arXiv 2026-11, chưa thấy venue) cho thấy LLM thua PLM trên toàn tập nhưng thắng ở phần "khó", gợi ý thêm một thiết lập cho IE1: ghép PhoBERT với LLM theo độ khó. GoiBERT ([arXiv 2610.30067](https://arxiv.org/abs/2610.30067), xem llm-absa) báo nén encoder tiếng Việt tốn kém nhất ở NER |
| **IE2** Độ nhạy với guideline: mô hình có đọc guideline không | **Bị đe dọa một phần** | [Definitions, Label Names, or Demonstrations?](https://openreview.net/forum?id=xpyfRJbP56); [SoLD](https://openreview.net/forum?id=63s5TSmibn); [Context Engineering for RE](https://openreview.net/forum?id=AlHkTZmajy); [SDA](https://openreview.net/forum?id=Ecj0Ld3ioi) | Bài audit định nghĩa làm gần đúng thí nghiệm cốt lõi của IE2 (hoán đổi định nghĩa giữa nhãn, mô hình hiếm khi theo; fine-tune không giúp) nhưng trên phân loại văn bản chính trị, không trên NER/RE/EE và không với mô hình kiểu GoLLIE. SoLD cho thấy mô hình nhạy với cách viết mô tả nhãn trong zero-shot NER. Bài context engineering đo độ dài và độ liên quan của schema RE, không nhiễu loạn nội dung guideline. Phần còn lại: hoán đổi, rút gọn, chèn mâu thuẫn vào guideline dạng code của GoLLIE/KnowCoder trên tác vụ IE. Nên trích bài audit làm tiền lệ phương pháp |
| **IE3** RLVR cho IE ở ngôn ngữ ít tài nguyên, với nhãn bạc | **Bị đe dọa một phần** | [WPO](https://openreview.net/forum?id=ULGEl8FE0o); [Same-Family Halo](https://openreview.net/forum?id=7a5Il6NjMv); [VALAA 2612.05780](https://arxiv.org/abs/2612.05780) | WPO dùng GRPO cho generative IE trên Qwen3-8B với dữ liệu tổng hợp xoay quanh lỗi, tức đã trộn nhãn do LLM sinh vào RL; abstract không nói ngôn ngữ ít tài nguyên, và nhãn gốc vẫn là nhãn vàng. Same-Family Halo cảnh báo trực tiếp cho thiết kế IE3: nếu nhãn bạc và mô hình được huấn luyện cùng họ, độ đồng thuận bị thổi 3.7–3.9 điểm. VALAA lọc nhãn LLM nhiễu cho NER và Event Detection nhưng bằng active learning, không bằng RL. Phần còn mở: reward F1 tính trên nhãn bạc tiếng Việt, so với nhãn người |
| **IE4** Chiến lược chia nhỏ cho document-level IE trên mô hình mở | **Vẫn mở** | [ROEC](https://openreview.net/forum?id=l4GCumtakk); [Doc2DB-Bench](https://openreview.net/forum?id=XOELT3GRtB); [Protagonist Bias](https://openreview.net/forum?id=KWim28wajX) | ROEC so trích một bước với hai bước trên một miền (bài báo nông nghiệp), không so long-context với chunk-and-merge và agent ở cùng ngân sách token. Doc2DB-Bench là testbed mới phù hợp. Bài protagonist bias cho thấy đọc từng câu rồi chọn theo bằng chứng giảm thiên lệch, tức một dạng chunk-and-merge, nên là baseline cần có |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **IE5** | **Protagonist bias có đổi theo chiến lược chia nhỏ không.** Đo khoảng cách F1 giữa quan hệ có và không có thực thể protagonist khi đọc thẳng long-context, chunk-and-merge, và agent nhiều bước, trên mô hình mở 7–32B | [KWim28wajX](https://openreview.net/forum?id=KWim28wajX) (truy vấn 3, tra 2026-12-23) | Gộp được vào IE4: cùng hạ tầng, thêm một chỉ số. Có thể làm trên văn bản tiếng Việt sau khi có dữ liệu IE1 |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
