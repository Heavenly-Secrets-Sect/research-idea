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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "model merging multilingual"; (2) "model merging safety"; (3) "LoRA merging"; (4) "model merging benchmark evaluation"; (5) "LoRA variants fine-tuning"; (6) "cross-lingual transfer merging"; (7) "model merging low-resource language"; (8) "merging safety alignment language"; (9) "model merging hyperparameter fair comparison"; (10) "DoRA PiSSA merging". Venue ARR: (11) "model merging" (October); (12) "model merging language transfer" (August). arXiv API, bài nộp 2026-10-01 → 2026-12-23: (13) `abs:"model merging"`; (14) `abs:LoRA AND abs:merging`. Chỉ đọc abstract. Bài đang review chưa qua bình duyệt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| PM1 Merging để có mô hình tiếng Việt giỏi tác vụ | **Bị đe dọa một phần** | Alignment-Guided Merging of Language- and Task-Specialized Models ([qgqauoDVuO](https://openreview.net/forum?id=qgqauoDVuO), ARR Oct 2026); Merging Destroys What You Paid to Teach ([EVDlM8XYoM](https://openreview.net/forum?id=EVDlM8XYoM)) | qgqauoDVuO làm đúng khung "gộp mô hình ngôn ngữ với mô hình tác vụ" và đề xuất phương pháp riêng cho đa ngôn ngữ; abstract không nêu ngôn ngữ nào. Phần còn mở: tiếng Việt, cỡ 7–14B, so với LoRA tiếng Việt. Khi làm PM1 phải đưa qgqauoDVuO vào baseline nếu có code. arXiv search (13) còn ra hai bài cùng khuôn cho ngôn ngữ khác, chưa thấy venue: arXiv 2611.10800 (toán tiếng Thổ Nhĩ Kỳ, Turkish-Llama 8B; linear merging cho lợi lớn nhất, GSM8K tới 0.63, TIES lợi ít, Breadcrumbs và Slerp làm giảm) và arXiv 2610.20824 (mô hình 0.6–14B cho tiếng Wolof qua instruction tuning, preference alignment và merging). Hai bài này cho thấy kiểu bài "merging cho một ngôn ngữ" đang nhiều lên, nên PM1 cần câu hỏi so sánh chứ không chỉ là một bản áp dụng cho tiếng Việt |
| PM2 Đánh giá lại merging với chuẩn công bằng | **Bị đe dọa một phần** | Predicting When Model Merging Beats Reverting to the Initialization ([A5IiTiMwPj](https://openreview.net/forum?id=A5IiTiMwPj)); A Broader Look at Model Merging ([xcs1pgDcMN](https://openreview.net/forum?id=xcs1pgDcMN)); Frequency-Domain Fine-Tuning audit ([kEdTlt5VCh](https://openreview.net/forum?id=kEdTlt5VCh), ARR) | A5IiTiMwPj đưa ra một đối chứng bắt buộc (kéo về khởi tạo) và cho thấy merge thường thua đối chứng này; xcs1pgDcMN chỉ ra giới hạn của việc chỉ tìm hệ số. Chưa thấy bài chạy lại TIES, DARE, task arithmetic với ngân sách tìm hệ số và chọn checkpoint ngang nhau như 2602.04998 làm cho LoRA. Phần còn mở hẹp lại; đối chứng của A5IiTiMwPj phải có trong mọi thí nghiệm PM |
| PM3 An toàn khi gộp adapter ngôn ngữ vô hại | **Vẫn mở** | Coordinate Concentration ([O8dieLuYNC](https://openreview.net/forum?id=O8dieLuYNC)); SNPO ([HFQ3CIULrB](https://openreview.net/forum?id=HFQ3CIULrB)); Outside the Purview of the Reward ([ofa4B8yD31](https://openreview.net/forum?id=ofa4B8yD31), ARR) | O8dieLuYNC xác nhận fine-tune vô hại làm giảm refusal và đưa ra phòng thủ dạng mặt nạ tọa độ, nhưng không xét merging hay ngôn ngữ. HFQ3CIULrB xét an toàn theo ngôn ngữ nhưng bằng preference optimization. ofa4B8yD31 thấy merging làm giảm tác vụ trích xuất tiếng Ấn, không đo refusal. Chưa có bài đo refusal theo ngôn ngữ sau khi gộp LoRA ngôn ngữ vô hại. Mặt nạ của O8dieLuYNC là một cách sửa nên thử bên cạnh SafeMERGE |
| PM4 Biến thể PEFT có ảnh hưởng khả năng gộp | **Vẫn mở** | kEdTlt5VCh (ARR); Balanced-KnOTS ([OnetbRCsxH](https://openreview.net/forum?id=OnetbRCsxH)) | kEdTlt5VCh so LoRA, DoRA với PEFT miền tần số nhưng về chất lượng và chi phí, chỉ nhắc merging để bỏ chi phí inference; Balanced-KnOTS chỉ gộp LoRA. Không thấy bài so khả năng gộp giữa LoRA, DoRA, PiSSA |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn gợi ý |
|---|---|---|---|
| PM5 | **Kiến thức đặc thù tiếng Việt có sống sót qua merging không.** Benchmark tác vụ có thể không thấy kiến thức bị mất (EVDlM8XYoM). Đo độ giữ kiến thức sự kiện về Việt Nam (địa danh, luật, văn hóa) mà mô hình continued pre-training tiếng Việt học được, sau khi gộp với mô hình instruct, kèm đối chứng kéo về khởi tạo của A5IiTiMwPj | EVDlM8XYoM dùng specialist đa ngôn ngữ nhưng abstract không nêu ngôn ngữ; chưa thấy đo kiến thức theo ngôn ngữ sau merging trong truy vấn (1)–(14) | EVDlM8XYoM, A5IiTiMwPj (ICLR 2027 submission) |
