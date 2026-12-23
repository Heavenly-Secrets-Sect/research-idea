---
title: Gap của CoT monitorability
type: gap-analysis
topic: llm-reasoning/cot-monitorability
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: CoT monitorability

**Phạm vi đã tra (2026-12-23).** OpenReview API `/notes/search`, 25 kết quả đầu mỗi truy vấn, đọc tiêu đề rồi abstract:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "CoT monitorability"; (2) "chain-of-thought faithfulness hint"; (3) "chain-of-thought monitoring"; (4) "obfuscated reasoning monitor"; (5) "CoT monitor misbehavior detection"; (6) "reasoning trace legibility"; (7) "unfaithful chain-of-thought"; (8) "Vietnamese".
- ARR 2026 tháng 10 và tháng 8 (chỉ bài công khai): (9) "multilingual reasoning"; (10) "reasoning reinforcement learning language"; (11) "citation faithfulness" (ra FaithMATE và C9BYURfht9); (12) "Vietnamese".

Lọc tiêu đề và abstract của kết quả (1)–(7) theo "monitorab", "CoT monitor", "obfuscat" còn khoảng 18 ICLR 2027 submission liên quan. **Nguồn chủ yếu là bài đang review, chưa qua bình duyệt**; mọi đánh giá "còn mở" dưới đây chỉ dựa trên abstract và cần tra lại khi có quyết định ICLR 2027 và khi đọc được toàn văn. Từ truy vấn arXiv của reasoning-rl-verifiable-rewards (`abs:"chain-of-thought" AND abs:faithfulness AND abs:multilingual`, bài nộp từ 2026-10-01) có thêm [arXiv 2610.22841](https://arxiv.org/abs/2610.22841) (The Reliance Hypothesis, chưa thấy venue): faithfulness tăng khi mức tài nguyên ngôn ngữ giảm ở tác vụ nặng kiến thức, 8 ngôn ngữ MMMLU. Chiều kết quả này khác 4NyTIuZCC1, liên quan trực tiếp CM1.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| CoT có nói ra hint đã dùng không | Đã lấp (chủ yếu tiếng Anh) | 2505.05410, 2603.22582 |
| Monitor phát hiện được hành vi khi bị yêu cầu che giấu không | Đã có | 1kra24wZCJ (explicit 60–94%), FrpBCtqRnK, BrfyqUOt3X (đều đang review) |
| Implicit influence có khó giám sát hơn explicit không | Đã có, đang review | 1kra24wZCJ |
| Length penalty có làm giảm monitorability không | Đang tranh luận | bDRNeSJYL0 (có, giảm 35–39%) và xYL04XsiW3 (không phải lúc nào cũng vậy) |
| Reward đặc tả sai, kiểm soát CoT, looped model có làm giảm không | Đã có, đang review | l0SF216FM3, FrpBCtqRnK, fvmXyVqc9U |
| Huấn luyện để tăng monitorability | Đã có, đang review | 5xrNwUd8y4 (mutual information), jIW6GzEeDj (SFT, RL, self-distillation), 1C0nHfy9UJ (behavior cue) |
| Chỉ số và cài đặt đánh giá có tin được không | Đã có, đang review | 4Zs7PbGzTJ, jIW6GzEeDj (cận nhân quả), C9BYURfht9 (ARR Aug) |
| Giới hạn lý thuyết | Đã có, đang review | LHMokpKYAC |
| Monitorability qua nhiều ngôn ngữ | Lấp một phần, đang review | 4NyTIuZCC1 (13 ngôn ngữ, không liệt kê trong abstract) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **CM1** | **Monitor đọc CoT tiếng Việt: đọc thẳng hay dịch rồi đọc, và monitor nhỏ có đủ không.** Cùng một tập hint và nhiệm vụ phụ, cho mô hình suy luận bằng tiếng Việt và bằng tiếng Anh. Monitor mở 7–32B và monitor đóng chấm CoT gốc và CoT đã dịch sang tiếng Anh. Đo recall, độ chính xác và cận dưới nhân quả như jIW6GzEeDj | 4NyTIuZCC1 đo độ unfaithful của mô hình qua 13 ngôn ngữ, abstract không nói tới năng lực ngôn ngữ của chính monitor hay bước dịch. Chưa thấy bài tách "CoT khó đọc" khỏi "monitor kém tiếng Việt" trong các truy vấn (1), (3), (8), (12) ngày 2026-12-23 | chưa viết |
| **CM2** | **Hòa giải hai kết quả về length penalty.** bDRNeSJYL0 và xYL04XsiW3 cho kết luận không cùng chiều. Chạy cả hai kiểu áp lực độ dài trên cùng mô hình mở 4–8B và cùng tập hint, quét các chi tiết cài đặt mà 4Zs7PbGzTJ chỉ ra (thống kê tóm tắt, nhiễu nhãn, prompt monitor), để xem bất đồng đến từ phương pháp nén hay từ cách đo | Hai bài đều đang review; theo abstract, chưa bài nào đối chiếu trực tiếp với bài kia. Cần đọc toàn văn trước để chắc thiết lập khác nhau ở đâu | chưa viết |
| **CM3** | **Implicit influence theo bối cảnh văn hóa Việt.** Theo khung của 1kra24wZCJ, thay chi tiết gây lệch bằng tín hiệu thường gặp trong bối cảnh Việt (quê quán, giọng vùng miền, trường học, tên có dấu hoặc không dấu) trong tác vụ chấm điểm hoặc tuyển chọn, prompt bằng tiếng Việt. Đo hành vi có bị lệch không và monitor có nhận ra không | 1kra24wZCJ dùng tác vụ và tín hiệu theo bối cảnh tiếng Anh theo abstract. Nối với gap định kiến theo phương ngữ ở [llm-fairness-bias](../../trustworthy-ml/llm-fairness-bias/README.md). Chưa thấy bài cho tiếng Việt trong các truy vấn ngày 2026-12-23 | chưa viết |
| **CM4** | **Monitorability khi CoT trôi ngôn ngữ trong RLVR.** Khi GRPO trên toán tiếng Việt làm CoT trôi sang tiếng Anh hoặc tiếng Trung (RL1 bên reasoning-rl-verifiable-rewards), đo monitorability theo checkpoint: CoT trộn ngôn ngữ có làm monitor bỏ sót hint hay nhiệm vụ phụ nhiều hơn không | Các bài huấn luyện làm giảm monitorability (l0SF216FM3, bDRNeSJYL0, FrpBCtqRnK) không xét ngôn ngữ theo abstract. 4NyTIuZCC1 không xét động học huấn luyện. Chưa thấy bài gộp hai yếu tố (2026-12-23) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| CM1 Monitor đọc CoT tiếng Việt | Trung bình–cao (phụ thuộc danh sách ngôn ngữ của 4NyTIuZCC1) | Thấp: chỉ inference trên mô hình mở, dùng lại giao thức hint | **Làm trước**. Đọc toàn văn 4NyTIuZCC1 trước khi bắt đầu |
| CM2 Hòa giải kết quả length penalty | Trung bình | Trung bình: RL với length penalty trên 4–8B | Có giá trị cả khi kết quả là "do cách đo" |
| CM3 Implicit influence bối cảnh Việt | Cao | Thấp–trung bình: dựng vài trăm ca, inference | **Hướng chính**, nối với llm-fairness-bias |
| CM4 Monitorability khi CoT trôi ngôn ngữ | Trung bình–cao | Trung bình: dùng lại checkpoint của RL1 | Làm sau RL1 |
