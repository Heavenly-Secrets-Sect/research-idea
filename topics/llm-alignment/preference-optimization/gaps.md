---
title: Gap của preference optimization và reward over-optimization
type: gap-analysis
topic: llm-alignment/preference-optimization
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: preference optimization và reward over-optimization

**Phạm vi đã tra (2026-12-23):** 8 lần web search: (1) survey DPO và online/offline; (2) reward hacking và length exploitation trong DPO 2026; (3) reward hacking RLHF 2026, phát hiện và giảm thiểu; (4) RLAIF và bias của nhãn AI; (5) online iterative DPO và dữ liệu on-policy; (6) "Vietnamese preference dataset DPO alignment reward model"; (7) "reward model overoptimization multilingual non-English low-resource"; (8) "language confusion preference optimization DPO multilingual". Kiểm tra ID và abstract qua arXiv API và trang abs. Mở bản HTML của 2410.15522 và 2407.02552 để xem danh sách ngôn ngữ. Chỉ đọc abstract và một phần HTML, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Bỏ RM và RL, tối ưu thẳng trên cặp so sánh | Đã lấp | DPO 2305.18290, IPO 2310.12036 |
| Cần ít dữ liệu hơn (nhãn đơn, không reference, gộp SFT) | Đã lấp (tiếng Anh) | KTO 2402.01306, ORPO 2403.07691, SimPO 2405.14734 |
| Over-optimization có quy luật theo cỡ RM và mức tối ưu không | Đã lấp (RLHF và DAA, tiếng Anh) | 2210.10760, 2406.02900 |
| DPO có khai thác độ dài không, chặn thế nào | Đã lấp | 2403.19159, 2502.00814 |
| Online có hơn offline không, vì sao | Lấp một phần, kết quả còn ngược nhau | 2405.08448, 2404.10719, 2508.10530 |
| Nhãn AI thay được nhãn người không | Lấp một phần | RLAIF 2309.00267, Self-Rewarding 2401.10020, khử lệch nhãn AI 2602.08259 |
| RM có kém đi ở ngôn ngữ khác tiếng Anh không | Đã lấp (đo trên dữ liệu dịch) | M-RewardBench 2410.15522 (có tiếng Việt, dịch bằng Google Translate), 2410.18027 |
| Preference optimization đa ngôn ngữ quy mô lớn | Lấp một phần | 2407.02552 (23 ngôn ngữ, dữ liệu dịch bằng NLLB và sinh trực tiếp) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **PO1** | **Preference tiếng Việt gốc so với preference dịch.** Dựng vài nghìn cặp so sánh tiếng Việt viết và gán nhãn gốc (người hoặc judge đã kiểm định), so với cặp dịch từ UltraFeedback. So DPO, KTO, SimPO, ORPO trên mô hình mở 1–8B bằng LoRA | Không tìm thấy bộ preference tiếng Việt gốc đã công bố, chỉ thấy adapter bài tập dùng dữ liệu preference tiếng Anh (search 2026-12-23: "Vietnamese preference dataset DPO alignment reward model arXiv"). 2407.02552 cho thấy câu trả lời dịch bị RM xếp kém 91% số lần, nhưng từ phần HTML đã đọc không thấy kết quả riêng tiếng Việt. Ở Singlish, KTO hiệu quả mẫu hơn DPO (2502.12485), gợi ý so sánh đáng làm khi thiếu cặp | chưa viết |
| **PO2** | **Over-optimization nhanh hơn ở tiếng Việt?** Dựng lại thiết lập gold/proxy của 2210.10760 ở cỡ nhỏ: gold là RM hoặc judge lớn, proxy là RM 1–3B học trên nhãn tiếng Việt. Đo đường cong điểm gold theo KL (best-of-n và DPO) cho tiếng Việt so với tiếng Anh cùng nội dung | 2210.10760 và 2406.02900 chỉ làm tiếng Anh. M-RewardBench và 2410.18027 đo độ chính xác RM đa ngôn ngữ, không đo động học over-optimization. Search 2026-12-23 ("reward model overoptimization multilingual non-English language proxy reward Goodhart low-resource") không thấy bài nào đo over-optimization theo ngôn ngữ | chưa viết |
| **PO3** | **Language drift như một dạng reward hacking.** Khi DPO hoặc SimPO trên mô hình đa ngôn ngữ, policy có chuyển dần sang chêm tiếng Anh hay code-switching mà RM/judge không phạt không. SimPO và chuẩn hóa theo độ dài token có thiên vị theo cách tách token tiếng Việt không | Có bài về language confusion và sửa bằng ORPO hay DPO token-level (theo kết quả tìm kiếm: 2505.19116, TLPO ACL 2026, chưa mở trang abs). CAPO (2511.07691, chưa mở trang abs) nêu DPO thiên vị ngôn ngữ có tokenization ngắn. Search 2026-12-23 ("language confusion preference optimization DPO multilingual model responds in English reward hacking") không thấy bài nào coi language drift là reward hacking và đo theo KL như 2406.02900 | chưa viết |
| **PO4** | **On-policy hay offline khi labeler là judge mở tiếng Việt.** Lặp iterative DPO với judge mở 7–32B làm labeler, so với dữ liệu offline dịch. Đo bias của judge (độ dài, tự thiên vị) truyền sang policy qua từng vòng | 2508.10530 cho thấy lợi ích on-policy phụ thuộc mô hình (3 lần với Llama-3, 0.4 lần với Zephyr theo abstract). 2602.08259 khử lệch nhãn AI nhưng thử trên tác vụ tiếng Anh. Chưa thấy nghiên cứu cho tiếng Việt trong các nguồn đã tra (2026-12-23) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| PO1 Preference tiếng Việt gốc | Cao | Trung bình: chi phí chính là gán nhãn (vài nghìn cặp), huấn luyện LoRA 1–8B rẻ | **Hướng chính**. Bộ dữ liệu dùng lại được cho PO2, PO4 và cho JB4 bên jailbreak-safety-alignment |
| PO2 Over-optimization theo ngôn ngữ | Trung bình–cao | Thấp–trung bình: best-of-n chỉ cần inference, DPO cỡ 1–3B | **Làm trước**: có giao thức sẵn từ 2210.10760 và 2406.02900, kết quả rõ ràng (một đường cong) |
| PO3 Language drift | Trung bình–cao | Thấp: đo trên checkpoint của PO1 hoặc PO2 | Gộp vào PO2 như một chỉ số phụ |
| PO4 On-policy với judge tiếng Việt | Trung bình | Trung bình: nhiều vòng sinh và chấm | Cần JG1 (judge tiếng Việt có nhãn người) bên llm-as-judge để biết judge lệch bao nhiêu |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Nguồn và truy vấn (2026-12-23).** OpenReview API `/notes/search`, 25 kết quả đầu mỗi truy vấn, đọc tiêu đề rồi abstract của bài liên quan:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "direct preference optimization"; (2) "reward overoptimization"; (3) "reward hacking"; (4) "multilingual preference optimization"; (5) "multilingual reward model"; (6) "language confusion"; (7) "length bias DPO"; (8) "on-policy preference data"; (9) "RLAIF AI feedback bias"; (10) "iterative DPO judge"; (11) "translated preference data"; (12) "low-resource language alignment"; (13) "cross-lingual alignment transfer"; (14) "Vietnamese".
- ARR 2026 tháng 10 và tháng 8 (chỉ bài công khai): (15) "preference optimization multilingual"; (16) "reward model"; (17) "Vietnamese".
- arXiv API (2026-10-01 đến 2026-12-23): (18) `abs:"preference optimization" AND abs:multilingual`; (19) `abs:"reward model" AND abs:overoptimization`.

Chỉ đọc abstract, chưa đọc toàn văn. Không thấy bài nào về dữ liệu preference tiếng Việt trong (14) và (17).

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| PO1 Preference tiếng Việt gốc so với preference dịch | **Vẫn mở** | LARA ([nWR1D0oORk](https://openreview.net/forum?id=nWR1D0oORk)), Multilingual Alignment Paradox ([69slXQ9OtF](https://openreview.net/forum?id=69slXQ9OtF)) | Cả hai làm preference đa ngôn ngữ nhưng trên dữ liệu có sẵn hoặc dữ liệu ý kiến có kiểm soát; abstract không nói tới so sánh dữ liệu viết gốc với dữ liệu dịch, cũng không nhắc tiếng Việt. Nên đưa LARA vào danh sách phương pháp so sánh của PO1 (cạnh DPO, KTO, SimPO, ORPO) |
| PO2 Over-optimization nhanh hơn ở tiếng Việt | **Vẫn mở** | Overoptimisation in Iterated RLHF ([0n5Xb3mMZA](https://openreview.net/forum?id=0n5Xb3mMZA)) | Bài dựng lại thiết lập proxy/gold, nhưng trên AlpacaFarm tiếng Anh, policy 410M và 1.4B, và hỏi về nhiều vòng RLHF chứ không về ngôn ngữ. Giao thức gộp dữ liệu và reset policy của bài dùng lại được cho PO2 |
| PO3 Language drift như reward hacking | **Bị đe dọa một phần** | Multilingual Alignment Paradox ([69slXQ9OtF](https://openreview.net/forum?id=69slXQ9OtF)); LARA ([nWR1D0oORk](https://openreview.net/forum?id=nWR1D0oORk)); LEAD ([s2yS6VAWIP](https://openreview.net/forum?id=s2yS6VAWIP)) | 69slXQ9OtF cho thấy chính DPO đẩy policy trả lời bằng tiếng Anh cho câu hỏi ngôn ngữ thiểu số khi dữ liệu lệch, và giải thích rằng so sánh trong cùng ngôn ngữ không ràng buộc xác suất ngôn ngữ đầu ra. Đây là nửa đầu của PO3. LARA phủ ý "chuẩn hóa theo độ dài token thiên vị theo cách tách token" (abstract nêu tokenizer fertility). Phần còn trống: đo drift theo KL budget như 2406.02900, và kiểm RM hoặc judge có phạt drift không |
| PO4 On-policy với judge tiếng Việt làm labeler | **Vẫn mở** | Iterative DPO cycles ([2QmmJhO7ze](https://openreview.net/forum?id=2QmmJhO7ze)); Capability drift ([ofa4B8yD31](https://openreview.net/forum?id=ofa4B8yD31), ARR Oct) | 2QmmJhO7ze là phân tích lý thuyết về chu kỳ khi lặp DPO; ofa4B8yD31 cho thấy RL dùng judge làm trôi năng lực ngoài phạm vi reward ở mô hình đa ngôn ngữ (ngôn ngữ Ấn Độ). Chưa thấy bài cho tiếng Việt hay đo bias của judge truyền qua từng vòng. Hai bài này gợi thêm chỉ số cần theo dõi: năng lực ngoài reward (dịch, trích xuất) qua các vòng |

**Kết quả arXiv (2026-12-23).** Tìm kiếm arXiv có lọc `submittedDate` bị lỗi 429 liên tục, nên chạy lại cùng truy vấn không lọc ngày, sắp theo ngày nộp giảm dần (40 kết quả), rồi tự lọc bài nộp từ 2026-10-01. (18) ra bản arXiv của Multilingual Alignment Paradox ([arXiv 2612.36379](https://arxiv.org/abs/2612.36379), nộp 2026-12-22, cùng nội dung bản ICLR) và các bài không liên quan trực tiếp (TTS, LVLM, dịch máy). (19) không ra bài đo over-optimization theo ngôn ngữ. Đánh giá ở bảng trên không đổi.

### Gap mới gợi ra từ bài đang review

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **PO5** | **Kiểm toán confound độ dài cho preference tiếng Việt khi "độ dài" có nhiều đơn vị.** Hai bài ICLR 2027 cho thấy lợi ích của chọn dữ liệu và phạt độ dài dễ là ảo do độ dài lẫn với cú pháp. Ở tiếng Việt, độ dài theo token, theo âm tiết và theo từ (sau tách từ) lệch nhau đáng kể. Lặp audit của YsS9undoI7 và cách tách thành phần của CQYixubl4w trên cặp preference tiếng Việt (từ PO1), so kết luận khi kiểm soát độ dài theo từng đơn vị | Hai bài chỉ dùng dữ liệu tiếng Anh (UltraFeedback, RewardBench) theo abstract. Chưa thấy bài về confound độ dài trong preference ngoài tiếng Anh trong các truy vấn (4), (7), (15) ngày 2026-12-23 | [YsS9undoI7](https://openreview.net/forum?id=YsS9undoI7), [CQYixubl4w](https://openreview.net/forum?id=CQYixubl4w) (ICLR 2027 submission, chưa qua bình duyệt) |

Chưa có idea trong `ideas/` nên không có idea nào bị ảnh hưởng.
