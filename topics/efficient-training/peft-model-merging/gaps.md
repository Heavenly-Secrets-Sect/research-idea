---
title: Gap của PEFT và model merging
type: gap-analysis
topic: efficient-training/peft-model-merging
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: PEFT và model merging

**Phạm vi đã tra (2026-12-22):** 4 lần web search (merging cho ngôn ngữ ít tài nguyên, merging LoRA và an toàn, đánh giá lại các biến thể LoRA, merging cho tiếng Việt), cộng đối chiếu ID và abstract qua arXiv API. Chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping` (Semantic Scholar, arXiv, ACL Anthology).

Trạng thái: **Đã lấp** · **Lấp một phần** · **Mở** (chưa thấy trong các nguồn đã tra).

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Biến thể LoRA có thật sự hơn LoRA gốc không? | Đã lấp (phần lớn là không, khi chỉnh learning rate) | 2602.04998; theo snippet còn có 2602.09492, 2601.22708 và một bài AACL 2026 short (chưa xác minh) |
| Giảm xung đột khi gộp nhiều task vector | Đã lấp | TIES 2306.01708, DARE 2311.03099, KnOTS 2410.19735 |
| Tự động tìm công thức gộp | Đã lấp | Evolutionary Model Merge 2403.13187 |
| Chuyển năng lực sang ngôn ngữ khác bằng merging | Lấp một phần | Layer Swapping 2410.01335, Merge and Conquer 2603.28263, Faroese 2510.00810, MLM (NeurIPS 2025, chưa xác minh) |
| Giữ an toàn sau fine-tune bằng merging | Lấp một phần | 2412.19512, SafeMERGE 2503.17239 (thí nghiệm tiếng Anh theo snippet) |
| Gộp adapter làm hỏng an toàn | Lấp một phần | Colluding LoRA 2603.12681 (adapter cố ý độc hại) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **PM1** | **Merging để có mô hình tiếng Việt giỏi tác vụ.** So layer swapping, task arithmetic, TIES, DARE giữa một mô hình đã continued pre-training tiếng Việt và một mô hình instruct/reasoning cùng gốc. So với LoRA tiếng Việt, ở 7–14B | Các bài đã tra dùng tiếng Nhật, Faroese, Tây Ban Nha, Hindi và vài ngôn ngữ khác. Web search "Vietnamese model merging OR LoRA merging Vietnamese LLM" ngày 2026-12-22 không thấy paper riêng cho tiếng Việt, chỉ thấy checkpoint gộp trên Hugging Face không kèm bài | chưa viết |
| **PM2** | **Đánh giá lại các phương pháp merging với chuẩn công bằng.** Giống 2602.04998 làm cho LoRA: TIES, DARE có còn hơn task arithmetic khi chỉnh hệ số gộp và chọn checkpoint công bằng không | Chưa tra riêng từ khóa "merging benchmark fair hyperparameter". Có thể đã có benchmark merging. Phải tra lại trước khi chốt | chưa viết |
| **PM3** | **An toàn khi gộp adapter ngôn ngữ vô hại.** Gộp một LoRA tiếng Việt (huấn luyện bình thường, không độc hại) với mô hình instruct có làm giảm tỷ lệ từ chối yêu cầu có hại bằng tiếng Việt hơn tiếng Anh không. Thử SafeMERGE như cách sửa | CoLoRA xét adapter cố ý thiết kế để gây hại. SafeMERGE thử trên Llama-2-7B-Chat với dữ liệu tiếng Anh (theo snippet). Chưa thấy đo an toàn theo ngôn ngữ sau merging trong các nguồn đã tra ngày 2026-12-22 | chưa viết |
| PM4 | **Biến thể PEFT có ảnh hưởng tới khả năng gộp không.** Adapter LoRA, DoRA, PiSSA cho cùng tác vụ có gộp tốt như nhau không | KnOTS bàn gộp LoRA, nhưng chưa tra xem đã ai so theo biến thể. Cần tra lại | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| PM1 Merging tiếng Việt | Trung bình–cao | Thấp (merging không cần GPU huấn luyện; chỉ cần đánh giá; mô hình 7–14B) | **Làm trước**, hợp VLSP và nhóm vietnamese-llm |
| PM3 An toàn theo ngôn ngữ sau merging | Cao | Thấp–trung bình (một LoRA tiếng Việt, benchmark an toàn dịch sang tiếng Việt) | **Hướng chính**, gộp với PM1 thành một paper |
| PM2 Đánh giá lại merging | Trung bình (cần tra lại) | Trung bình (nhiều cấu hình) | Làm sau khi tra novelty |
| PM4 Biến thể PEFT × merging | Thấp–trung bình | Thấp | Có thể là ablation trong PM1 |
