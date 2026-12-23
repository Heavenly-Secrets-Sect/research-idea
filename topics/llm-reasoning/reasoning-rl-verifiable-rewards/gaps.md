---
title: Gap của reasoning model và RLVR
type: gap-analysis
topic: llm-reasoning/reasoning-rl-verifiable-rewards
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: reasoning model và RLVR

**Phạm vi đã tra (2026-12-22):** 9 lần web search (RLVR và pass@k, biến thể GRPO, spurious reward, RLVR 2026, test-time compute, overthinking, CoT faithfulness và monitorability, suy luận đa ngôn ngữ, DAPO) và mở trang arXiv abs của các bài trong bảng ở README. Chỉ đọc abstract và snippet, chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| RLVR có mở rộng ranh giới năng lực so với mô hình base không (đo bằng pass@k lớn)? | Đang tranh luận, có hai phía | 2504.13837 (không), 2506.14245 (có, theo CoT-Pass@K), 2606.15455 (do overtraining) |
| Phần thưởng sai hoặc ngẫu nhiên có còn giúp không? | Lấp một phần, phụ thuộc họ mô hình | 2506.10947 (chủ yếu Qwen2.5-Math); cơ chế còn tranh cãi (2512.16912, chưa xác minh) |
| Sửa bias độ dài và entropy collapse của GRPO | Đã có nhiều biến thể | DAPO 2503.14476, Dr. GRPO 2503.20783 |
| Phân bổ test-time compute theo độ khó | Đã lấp (ở thiết lập PaLM 2 + PRM) | Snell et al. 2408.03314 |
| Overthinking: đo và rút gọn | Đã có survey | 2412.21187, 2503.16419 |
| CoT có trung thành không (giao thức cài hint) | Đã lấp cho tiếng Anh | 2505.05410, 2603.22582 |
| CoT trôi về tiếng Anh khi RLVR trên ngôn ngữ khác | Đã lấp một phần | 2505.14815, 2506.05850; GreenMind 2504.16832 dùng reward chống trộn ngôn ngữ cho tiếng Việt |
| Chuẩn đánh giá tối thiểu cho kết quả RLVR | Có position paper | 2509.21882 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **RL1** | **Cross-lingual collapse ở tiếng Việt, mô hình mở 7–14B.** Khi GRPO trên dữ liệu toán tiếng Việt, CoT trôi sang tiếng Anh hay tiếng Trung nhanh cỡ nào. Reward nhất quán ngôn ngữ tốn bao nhiêu độ chính xác. Trôi có làm pass@k ở k lớn giảm nhanh hơn không | 2506.05850 nghiên cứu hiện tượng trên dữ liệu dịch, nhưng từ abstract không biết có tiếng Việt không. GreenMind có reward ngôn ngữ nhưng (theo abstract) không đo đường cong trôi theo số bước. Chưa thấy trong các nguồn đã tra (search 2026-12-22: "cross-lingual collapse", "language mixing reasoning", "Vietnamese reasoning GRPO") | chưa viết |
| **RL2** | **Overthinking và chi phí token theo ngôn ngữ.** Cùng câu hỏi, suy luận bằng tiếng Việt và tiếng Anh dài bao nhiêu token, độ chính xác ra sao. Có nên để mô hình nghĩ bằng tiếng Anh rồi trả lời tiếng Việt không | Survey overthinking (2503.16419) và các bài về trộn ngôn ngữ đo độ dài hoặc độ chính xác riêng lẻ. Chưa thấy bài đặt chi phí token theo tokenizer (tiếng Việt thường tốn token hơn) vào cùng phép đo hiệu quả suy luận. Dựa trên search 2026-12-22 | chưa viết |
| **RL3** | **CoT faithfulness khi prompt tiếng Việt.** Nhân giao thức cài hint của 2505.05410 và 2603.22582 sang tiếng Việt: mô hình có nhắc hint ít hơn khi suy luận bằng ngôn ngữ khác ngôn ngữ prompt không | 2603.22582 làm trên MMLU và GPQA tiếng Anh. Có một bài về faithfulness đa ngôn ngữ ([arXiv 2510.09555](https://arxiv.org/abs/2510.09555), chưa xác minh, chỉ thấy snippet) nên gap có thể đã bị lấp một phần, cần đọc kỹ | chưa viết |
| **RL4** | **RLVR quy mô nhỏ đánh giá theo chuẩn tối thiểu.** Chạy GRPO, DAPO, Dr. GRPO trên mô hình 1.5–7B với cùng ngân sách, đo đủ pass@k, calibration, tỷ lệ từ chối trả lời (abstention) và contamination như 2509.21882 đề xuất | Position paper chỉ đề xuất chuẩn. Các bài so sánh biến thể (ví dụ 2601.05002, chỉ thấy snippet) chưa rõ có theo dõi calibration và abstention không. Dựa trên search 2026-12-22 | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| RL1 Cross-lingual collapse tiếng Việt | Cao (nếu 2506.05850 chưa có tiếng Việt) | Trung bình: GRPO trên mô hình 1.5–7B, vài GPU, dùng verl hoặc TRL | **Hướng chính**, nối với vietnamese-llm |
| RL2 Overthinking theo ngôn ngữ | Trung bình–cao | Thấp: chỉ cần suy luận (inference), không huấn luyện | **Làm trước**: nhanh có số liệu, làm nền cho RL1 |
| RL3 Faithfulness tiếng Việt | Trung bình (cần kiểm tra 2510.09555) | Thấp: chỉ inference, giao thức đã có | Hợp workshop |
| RL4 RLVR nhỏ theo chuẩn tối thiểu | Trung bình | Trung bình–cao (nhiều seed, nhiều thuật toán) | Thu nhỏ: một mô hình, ba thuật toán, một benchmark toán |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Nguồn và truy vấn (2026-12-23).** OpenReview API `/notes/search`, mỗi truy vấn lấy 25 kết quả đầu, đọc tiêu đề rồi đọc abstract của bài liên quan:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "RLVR pass@k"; (2) "cross-lingual reasoning language consistency"; (3) "multilingual reasoning reinforcement learning"; (4) "reasoning language mixing"; (5) "overthinking efficient reasoning"; (6) "multilingual reasoning token efficiency"; (7) "chain-of-thought faithfulness hint"; (8) "CoT monitorability"; (9) "GRPO calibration"; (10) "RLVR evaluation reproducibility"; (11) "thinking language English"; (12) "spurious rewards"; (13) "RLVR exploration diversity"; (14) "reasoning in non-English language"; (15) "low-resource language reasoning GRPO"; (16) "Vietnamese"; (17) "Southeast Asian languages".
- ARR 2026 tháng 10 và tháng 8 (venueid `aclweb.org/ACL/ARR/2026/{October,August}/Submission`, chỉ bài công khai): (18) "multilingual reasoning"; (19) "reasoning reinforcement learning language"; (20) "Vietnamese".
- arXiv API (2026-10-01 đến 2026-12-23): (21) `abs:"cross-lingual" AND abs:reasoning AND abs:reinforcement`; (22) `abs:multilingual AND abs:reasoning AND abs:"language consistency"`; (23) `abs:"chain-of-thought" AND abs:faithfulness AND abs:multilingual`; (24) `abs:overthinking AND abs:multilingual`.

Chỉ đọc abstract. Truy vấn (16), (17), (20) không ra bài suy luận nào nhắc tiếng Việt trong tiêu đề. Đánh giá dưới đây chỉ dựa trên abstract, chưa đọc toàn văn; bài nào abstract không liệt kê ngôn ngữ thì chưa biết có tiếng Việt hay không.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| RL1 Cross-lingual collapse ở tiếng Việt | **Bị đe dọa một phần** | ANCHOR ([563GZhn1HY](https://openreview.net/forum?id=563GZhn1HY)); Hidden Language-Consistency ([JQBG7HeR8x](https://openreview.net/forum?id=JQBG7HeR8x), ARR Aug); [BzwvcBDrtY](https://openreview.net/forum?id=BzwvcBDrtY) | ANCHOR trực tiếp xử lý đánh đổi độ chính xác và ngôn ngữ bằng reward có cổng ngôn ngữ (phần "reward nhất quán ngôn ngữ tốn bao nhiêu độ chính xác" của RL1). JQBG7HeR8x đo trôi ngôn ngữ theo độ khó (không theo số bước huấn luyện). BzwvcBDrtY đo pass@128 nhưng với tiếng Hàn và mô hình tự pretrain. Phần còn trống: đường cong trôi theo số bước GRPO trên dữ liệu toán tiếng Việt, và trôi có làm pass@k ở k lớn giảm nhanh hơn không. Cần kiểm danh sách ngôn ngữ của ANCHOR và JQBG7HeR8x khi có toàn văn |
| RL2 Overthinking và chi phí token theo ngôn ngữ | **Bị đe dọa một phần** | L² ([78XCIapk50](https://openreview.net/forum?id=78XCIapk50)), DALECS ([r3Nssz4YT7](https://openreview.net/forum?id=r3Nssz4YT7)), Shared-Context Batching ([UTPe2Lb5O9](https://openreview.net/forum?id=UTPe2Lb5O9)), đều ARR Oct; [TqM6cln06N](https://openreview.net/forum?id=TqM6cln06N) | Ba bài ARR đặt số token và ngôn ngữ suy luận vào cùng phép đo hiệu quả, nhưng theo hướng "dùng nhiều ngôn ngữ để tiết kiệm token", không tách chi phí do tokenizer (cùng nội dung, tiếng Việt tốn bao nhiêu token hơn). Câu hỏi "nghĩ bằng tiếng Anh rồi trả lời tiếng Việt" vẫn chưa thấy bài đo riêng cho tiếng Việt. TqM6cln06N cho thấy cần lấy nhiều lần chạy mỗi bài khi đo độ dài: nên áp vào thiết kế RL2 |
| RL3 CoT faithfulness khi prompt tiếng Việt | **Bị đe dọa một phần** | The Fragility of CoT Monitoring Across Typologically Diverse Languages ([4NyTIuZCC1](https://openreview.net/forum?id=4NyTIuZCC1)) | Bài này làm đúng giao thức cài hint trên 13 ngôn ngữ và 16 mô hình, báo hành vi né tránh rõ hơn ở ngôn ngữ ít tài nguyên. Nếu 13 ngôn ngữ có tiếng Việt thì RL3 gần như đã bị lấp; abstract không liệt kê nên chưa kết luận. Phần có thể còn lại: so sánh khi ngôn ngữ suy luận khác ngôn ngữ prompt (abstract không nhắc) |
| RL4 RLVR quy mô nhỏ theo chuẩn tối thiểu | **Bị đe dọa một phần** | [fnMHUImLl3](https://openreview.net/forum?id=fnMHUImLl3), [cK3DbYVpxo](https://openreview.net/forum?id=cK3DbYVpxo) | fnMHUImLl3 đưa ra noise floor và thủ tục phán quyết cho so sánh pass@k, cho thấy temperature và cách chấm đổi được kết luận. cK3DbYVpxo cho thấy điểm tăng qua checkpoint lẫn với việc trả lời kịp trong ngân sách token và với hành vi của judge. Hai bài phủ phần "phương pháp đo", nhưng không so GRPO, DAPO, Dr. GRPO và không đo calibration hay abstention. RL4 nên dùng thủ tục của fnMHUImLl3 làm chuẩn so sánh |

**Kết quả arXiv (2026-12-23).** Tìm kiếm arXiv có lọc `submittedDate` bị lỗi 429 liên tục, nên chạy lại cùng truy vấn không lọc ngày, sắp theo ngày nộp giảm dần (40 kết quả), rồi tự lọc bài nộp từ 2026-10-01. Truy vấn (21) vẫn lỗi. Liên quan nhất: [arXiv 2610.22841](https://arxiv.org/abs/2610.22841) "The Reliance Hypothesis: Chain-of-Thought Faithfulness Rises as Language Resource Level Falls" (arXiv 2026-10, chưa thấy venue): MMMLU song song 8 ngôn ngữ, 4 mô hình; faithfulness tăng khi mức tài nguyên ngôn ngữ giảm ở tác vụ nặng kiến thức, không thấy ở tác vụ nặng suy luận. Bài này đe dọa thêm RL3 (abstract không liệt kê 8 ngôn ngữ), và cho chiều kết quả trái với 4NyTIuZCC1 (nơi né tránh rõ hơn ở ngôn ngữ ít tài nguyên): cần đọc toàn văn cả hai trước khi viết idea RL3. (22) chỉ ra bài y tế và tài chính, không liên quan RL1. (24) không ra bài nào từ 2026-10.

### Gap mới gợi ra từ bài đang review

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **RL5** | **"Language consistency breakdown" theo độ khó ở tiếng Việt, chỉ cần inference.** Lặp thiết kế của JQBG7HeR8x (thinking-language consistency và answer-language consistency theo 4 mức độ khó) trên đề toán tiếng Việt với các reasoning model mở 7–32B. Tiếng Việt dùng chữ Latin có dấu, là trường hợp kiểm giả thuyết "breakdown mạnh hơn ở chữ không Latin". Kết quả là baseline (trước RL) cho RL1 | JQBG7HeR8x dùng PolyMath 8 ngôn ngữ (abstract không liệt kê tên). Chưa thấy bài đo hiệu ứng này cho tiếng Việt trong các truy vấn (2), (4), (16), (18), (22) ngày 2026-12-23 | [JQBG7HeR8x](https://openreview.net/forum?id=JQBG7HeR8x) (ARR Aug 2026 submission, chưa qua bình duyệt) |

Chưa có idea trong `ideas/` nên không có idea nào bị ảnh hưởng. Nếu viết idea cho RL1 hoặc RL3, cần đọc toàn văn ANCHOR và 4NyTIuZCC1 trước để biết danh sách ngôn ngữ.
