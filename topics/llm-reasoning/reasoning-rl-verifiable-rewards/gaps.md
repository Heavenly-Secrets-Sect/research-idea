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
