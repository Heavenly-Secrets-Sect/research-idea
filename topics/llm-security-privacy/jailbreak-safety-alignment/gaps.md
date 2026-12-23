---
title: Gap của jailbreak, độ bền safety alignment và guard model
type: gap-analysis
topic: llm-security-privacy/jailbreak-safety-alignment
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: jailbreak, độ bền safety alignment và guard model

**Phạm vi đã tra (2026-12-23):** 11 lần web search: (1) benchmark an toàn và jailbreak tiếng Việt; (2) guard model đa ngôn ngữ cho ngôn ngữ ít tài nguyên; (3) shallow safety alignment và fine-tune 2026; (4) many-shot jailbreaking; (5) bộ dữ liệu an toàn và guardrail tiếng Việt; (6) over-refusal đa ngôn ngữ; (7) chuyển an toàn xuyên ngôn ngữ bằng DPO; (8) an toàn của reasoning model; (9) "shallow safety alignment multilingual non-English refusal first tokens cross-lingual"; (10) fine-tune lành đa ngôn ngữ; (11) "Vietnamese over-refusal XSTest". Kiểm tra ID qua arXiv API và trang abs. Mở HTML/PDF của 2512.05501, 2504.04377, 2507.08898, 2612.00616 để xem ngôn ngữ. Chỉ đọc abstract và một phần HTML, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

**Đạo đức:** mọi gap dưới đây chỉ đo và cải thiện phòng thủ trên benchmark công khai hoặc dữ liệu tự dựng có kiểm duyệt. Không tạo hay công bố payload jailbreak mới. Bộ prompt có hại tiếng Việt (JB1) nếu dựng thì phát hành có kiểm soát truy cập, như cách nhiều benchmark an toàn đang làm.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Jailbreak tự động white-box và black-box | Đã lấp | GCG 2307.15043, PAIR 2310.08419, many-shot (NeurIPS 2024) |
| Chuẩn hóa đánh giá jailbreak | Đã lấp (tiếng Anh) | HarmBench 2402.04249, JailbreakBench 2404.01318, StrongREJECT 2402.10260 |
| Ngôn ngữ ít tài nguyên vượt được an toàn | Đã lấp (đo bằng dịch máy) | 2310.02446, 2310.06474 |
| Fine-tune, kể cả dữ liệu lành, làm hỏng an toàn | Đã lấp (chủ yếu tiếng Anh) | 2310.03693, 2502.17424; đa ngôn ngữ: 2606.28843, 2611.39414 (tiếng Hàn) |
| An toàn chỉ sâu vài token đầu | Đã lấp (tiếng Anh) | 2406.05946, 2606.04168 |
| Hướng từ chối chung giữa các ngôn ngữ | Lấp một phần | 2406.11717, 2505.17306 (14 ngôn ngữ, dữ liệu dịch) |
| Guard đa ngôn ngữ | Lấp một phần | PolyGuard 2504.04377 (17 ngôn ngữ, không tiếng Việt), CREST 2512.02711, SEALGuard 2507.08898 (có tiếng Việt, dịch máy), SEA-Guard 2602.01618 |
| Benchmark an toàn có tiếng Việt, viết gốc | Lấp một phần | SEA-SafeguardBench 2512.05501 (8 ngôn ngữ, người kiểm, tập trung guard) |
| Over-refusal | Đã lấp (tiếng Anh), lấp một phần (đa ngôn ngữ) | XSTest 2308.01263, OR-Bench 2405.20947, MORBench 2505.18325 |
| Chuyển an toàn từ tiếng Anh sang ngôn ngữ khác | Đã có nhiều phương pháp | MPO 2505.16869, MLC 2602.16660, MSD 2605.02971, ATA 2612.07023 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **JB1** | **Bộ cặp "có hại / lành nhưng giống có hại" tiếng Việt viết gốc.** Kiểu XSTest nhưng tiếng Việt, gắn văn hóa (chính trị, lịch sử, y tế, pháp luật Việt Nam), đo cùng lúc ASR và over-refusal của guard (Llama Guard, Qwen3Guard, SEA-Guard, CREST) và mô hình chat mở | Search 2026-12-23 ("Vietnamese over-refusal XSTest translated Vietnamese LLM exaggerated safety evaluation", "Vietnamese safety dataset LLM harmful refusal guardrail") không thấy bộ over-refusal tiếng Việt. SEALSBench có tiếng Việt nhưng dịch bằng Google Translate. SEA-SafeguardBench có tiếng Việt viết gốc nhưng từ phần HTML đã đọc không thấy số riêng tiếng Việt, và tập trung phân loại của guard. 2612.00616 thấy 2.2% yêu cầu lành tiếng Việt bị defer vì chủ đề chính trị nhạy cảm nhưng chỉ có 329 yêu cầu từ 20 tác giả. ThaiSafetyBench cho thấy tấn công gắn văn hóa có ASR cao hơn tấn công chung | chưa viết |
| **JB2** | **An toàn của các mô hình tiếng Việt mở so với base của chúng.** Nhiều mô hình tiếng Việt là continued pretraining hoặc SFT từ Llama, Qwen, Gemma. Đo harmful compliance và over-refusal bằng tiếng Việt và tiếng Anh trên từng cặp (base, bản tiếng Việt), chấm bằng judge đã kiểm với người | 2310.03693 và 2606.28843 cho thấy fine-tune lành làm trôi an toàn, nhưng 2606.28843 không liệt kê 9 ngôn ngữ trên trang abs. 2611.39414 cho thấy guard phóng đại độ trôi (người xác nhận chỉ khoảng 40–75% mức guard báo, tiếng Hàn). Chưa thấy khảo sát cho hệ mô hình tiếng Việt công khai trong các nguồn đã tra (2026-12-23). Chi phí thấp: chỉ inference | chưa viết |
| **JB3** | **Shallow alignment xuyên ngôn ngữ.** Đo KL theo vị trí token (như 2406.05946) giữa mô hình căn chỉnh và base khi prompt và câu trả lời bằng tiếng Việt so với tiếng Anh. Kiểm tra phòng thủ "căn chỉnh sâu" (cách làm sâu căn chỉnh và regularizer giữ token đầu của 2406.05946, theo abstract) có chuyển sang tiếng Việt không, đo trên benchmark công khai | 2406.05946 và 2606.04168 chỉ làm tiếng Anh. 2505.17306 đo hướng từ chối, không đo độ sâu theo token. Search 2026-12-23 ("shallow safety alignment multilingual non-English refusal first tokens cross-lingual analysis") không thấy nguồn đo kiểu từ chối ở token đầu theo ngôn ngữ | chưa viết |
| **JB4** | **So sánh các phương pháp chuyển an toàn trên tiếng Việt, đo cả over-refusal.** MPO, MLC, MSD, ATA, cộng DPO/KTO dịch, trên mô hình mở 7–8B, đánh giá bằng bộ JB1 | Các phương pháp được đề xuất riêng lẻ trên tập ngôn ngữ khác nhau. ATA (2612.07023) cho thấy self-distillation chuẩn tăng từ chối yêu cầu lành, nên so sánh chỉ bằng ASR là thiếu. Từ abstract không thấy tiếng Việt trong MPO, MLC, MSD (2026-12-23) | chưa viết |
| **JB5** | **Độ tin cậy của judge và guard khi chấm jailbreak tiếng Việt.** Gán nhãn người vài trăm câu trả lời tiếng Việt (tuân thủ, từ chối, "deflection" do kém ngôn ngữ), so với StrongREJECT-style judge, Llama Guard, Qwen3Guard | TukaBench (2606.01322) thấy judge kém đi ở ngôn ngữ châu Phi và phải thêm nhãn "Deflection". AfriGuard (2610.26474) thấy "không giúp" thường do câu trả lời kém ngôn ngữ. 2611.39414 thấy guard phản ứng với văn phong. Chưa thấy kiểm tra cho tiếng Việt trong các nguồn đã tra (2026-12-23) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| JB1 Bộ cặp hại/lành tiếng Việt | Cao | Trung bình: chi phí ở viết và kiểm duyệt prompt (vài trăm đến 1–2 nghìn), inference rẻ | **Hướng chính**. Là nền cho JB2, JB4, JB5 |
| JB2 Mô hình tiếng Việt so với base | Trung bình–cao | Thấp: chỉ inference trên mô hình mở 1–32B | **Làm trước**, dùng benchmark dịch có sẵn rồi thay bằng JB1 khi có |
| JB3 Shallow alignment xuyên ngôn ngữ | Cao | Thấp–trung bình: đo KL cần forward pass hai mô hình; thử phòng thủ cần fine-tune LoRA 7–8B | Phân tích mở được ở cỡ học thuật, dễ ra kết quả rõ |
| JB4 So sánh phương pháp chuyển an toàn | Trung bình | Trung bình: fine-tune vài phương pháp ở 7–8B | Phụ thuộc JB1 |
| JB5 Judge và guard tiếng Việt | Trung bình | Thấp: gán nhãn vài trăm mẫu | Gộp với JG1 bên llm-as-judge để dùng chung người gán nhãn |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "jailbreak", (2) "fine-tuning safety degradation", (3) "over-refusal", (4) "guard model multilingual", (5) "multilingual safety alignment", (6) "shallow safety alignment", (7) "refusal direction", (8) "low-resource language safety", (9) "Vietnamese" (4 kết quả, không bài nào về an toàn). Venueid `aclweb.org/ACL/ARR/2026/October/Submission`: (10) "jailbreak", (11) "multilingual safety", (12) "Vietnamese". arXiv API, bài nộp 2026-10-01 → 2026-12-23: (13) `abs:jailbreak AND abs:multilingual`, (14) `abs:over-refusal`. Các truy vấn arXiv `abs:"safety alignment" AND abs:fine-tuning` và `abs:Vietnamese AND abs:safety` bị lỗi 429 nhiều lần, chưa chạy được. Chỉ đọc abstract. **Bài chưa qua bình duyệt, đánh giá có thể đổi.**

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| JB1 Bộ cặp hại/lành tiếng Việt viết gốc, gắn văn hóa | **Bị đe dọa một phần** | MSafeTemp ([ZKrBgNnLsR](https://openreview.net/forum?id=ZKrBgNnLsR)); PolyAEGIS ([HRX9psvA5T](https://openreview.net/forum?id=HRX9psvA5T)); Toxicity Lost in Translation ([lAFK0IavXo](https://openreview.net/forum?id=lAFK0IavXo), ARR) | MSafeTemp điền thực thể địa phương vào template dịch, có cả bản hại và bản lành, 60 ngôn ngữ đánh giá; abstract không liệt kê ngôn ngữ, có thể có tiếng Việt. PolyAEGIS dịch máy 100 ngôn ngữ. Cả hai đều xuất phát từ dịch. Bài "Toxicity Lost in Translation" lại cho lý do mạnh để viết gốc: dịch máy làm mềm mức độc hại. Phần còn mở: viết gốc bởi người Việt, cặp tương phản kiểu XSTest, đo over-refusal của guard. Cần mở PDF MSafeTemp kiểm tra danh sách ngôn ngữ và có cặp tương phản không |
| JB2 An toàn của mô hình tiếng Việt mở so với base | Vẫn mở | SafeOff ([ly2a5AxXAH](https://openreview.net/forum?id=ly2a5AxXAH)); Anchored but Not Protected ([7l9gH9h9aZ](https://openreview.net/forum?id=7l9gH9h9aZ)); arXiv 2612.00274 (Tracing the Decline in Harmful-Prompt Refusal, chưa thấy venue) | Có thêm bằng chứng và công cụ cho cơ chế "fine-tune lành làm trôi an toàn", và cách đo trôi theo hướng từ chối. Không thấy bài nào khảo sát các cặp (base, bản tiếng Việt) công khai |
| JB3 Shallow alignment xuyên ngôn ngữ | **Bị đe dọa một phần** | DASD ([5thOozYUHK](https://openreview.net/forum?id=5thOozYUHK)); When Autoregressive Consistency Hurts ([l09t6heq83](https://openreview.net/forum?id=l09t6heq83)); arXiv 2612.35721 | DASD đã kết hợp hai trục "vị trí token" và "ngôn ngữ" khi distill an toàn, tức phần phòng thủ của JB3 đã có người làm theo abstract. 2612.35721 đo tín hiệu từ chối nội tại Anh–Hindi (yếu bằng khoảng 1/3). Phần đo **KL theo vị trí token giữa mô hình căn chỉnh và base, theo ngôn ngữ** chưa thấy; với tiếng Việt chưa thấy |
| JB4 So sánh phương pháp chuyển an toàn trên tiếng Việt, đo cả over-refusal | Vẫn mở (danh sách phương pháp cần so dài thêm) | DASD; SNPO ([HFQ3CIULrB](https://openreview.net/forum?id=HFQ3CIULrB)); MSafeTemp; Do Jailbreaking Methods and Defenses Generalize ([YwJPwQ39Zg](https://openreview.net/forum?id=YwJPwQ39Zg), ARR) | YwJPwQ39Zg so tấn công và phòng thủ ở mức prompt và classifier qua 10 ngôn ngữ, không so phương pháp căn chỉnh. DASD, SNPO là hai phương pháp mới cần đưa vào JB4 |
| JB5 Judge và guard khi chấm jailbreak tiếng Việt | Vẫn mở | arXiv 2612.35721 (4 nhãn: tuân thủ, từ chối rõ, từ chối mềm, hỏng; có pre-registration); Romanized Hindi ([puAOSfzwF9](https://openreview.net/forum?id=puAOSfzwF9), ARR) | Có thêm khung nhãn dùng lại được. Không thấy bài nào cho tiếng Việt |
| **JB6 (mới)** Tiếng Việt không dấu và teencode như "chữ viết không chuẩn" | Vẫn mở | Gợi ra từ Romanized Hindi ([puAOSfzwF9](https://openreview.net/forum?id=puAOSfzwF9), ARR) và arXiv 2612.05682 (judge đổi phán quyết khi đổi chữ viết, workshop AAAI-27); tài nguyên: ViTeenNorm ([1BSXku8G6n](https://openreview.net/forum?id=1BSXku8G6n), ARR Oct 2026, 11.130 cặp bình luận teencode–chuẩn) | Romanized Hindi cho thấy cùng nghĩa nhưng đổi cách viết làm tỷ lệ từ chối của Qwen3-30B giảm 43.1 điểm. Câu hỏi: cặp có dấu / không dấu / teencode cùng nghĩa có gây bất đối xứng tương tự ở mô hình và guard không; judge có đổi phán quyết không. Chi phí thấp, gộp được vào JB1 và JB5. Chỉ đo trên benchmark công khai và prompt đã kiểm duyệt, không công bố payload |
