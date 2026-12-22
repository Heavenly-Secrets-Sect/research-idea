---
title: "Chủ đề: Reasoning model và RL với phần thưởng kiểm chứng được (RLVR)"
type: topic
topic: llm-reasoning/reasoning-rl-verifiable-rewards
status: active
owner:
date: 2026-12-22
---

# Reasoning model và RL với phần thưởng kiểm chứng được

- **Reasoning model (mô hình suy luận):** LLM sinh một chuỗi suy nghĩ dài (chain-of-thought, CoT: các bước suy luận trung gian viết ra trước đáp án) rồi mới trả lời. Ví dụ dòng o1, DeepSeek-R1, Qwen3 ở chế độ thinking.
- **RLVR (Reinforcement Learning with Verifiable Rewards):** huấn luyện bằng học tăng cường, trong đó phần thưởng do một bộ kiểm tra tự động cho ra (đáp án toán đúng hay sai, code qua test hay không), không cần reward model học từ đánh giá của người. Thuật toán phổ biến là **GRPO** (Group Relative Policy Optimization: biến thể của PPO, so sánh các câu trả lời trong cùng một nhóm mẫu thay cho value model) và các biến thể như DAPO, Dr. GRPO.
- **Test-time compute scaling:** tăng lượng tính toán lúc suy luận (sinh nhiều mẫu, suy nghĩ dài hơn, tìm kiếm với verifier) thay vì tăng kích thước mô hình.
- Các vấn đề phụ thuộc: **overthinking** (suy nghĩ quá dài cho câu dễ, tốn token mà không thêm độ chính xác), và **CoT faithfulness** (chuỗi suy luận viết ra có phản ánh đúng lý do thật của đáp án hay không).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22 (web search và trang arXiv abs), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào. Số liệu trong bảng lấy từ abstract trên trang arXiv, trừ chỗ ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [DeepSeekMath, arXiv 2402.03300](https://arxiv.org/abs/2402.03300) (2024) | Giới thiệu GRPO, một biến thể của PPO |
| Nền tảng | [DeepSeek-R1, arXiv 2501.12948](https://arxiv.org/abs/2501.12948) (Nature 645, 2025) | Khả năng suy luận có thể được khuyến khích bằng RL mà không cần ví dụ suy luận do người viết |
| Test-time compute | [Snell et al., arXiv 2408.03314](https://arxiv.org/abs/2408.03314) (ICLR 2025) | Phân bổ compute lúc suy luận theo độ khó câu hỏi hiệu quả hơn best-of-N (lấy câu tốt nhất trong N mẫu) hơn 4 lần. Với câu mà mô hình nhỏ đã làm đúng được một phần, compute lúc suy luận có thể vượt mô hình lớn hơn 14 lần khi so cùng FLOPs |
| Thuật toán RLVR | [DAPO, arXiv 2503.14476](https://arxiv.org/abs/2503.14476) (NeurIPS 2025) | Clip-Higher (tách hai ngưỡng clip để tránh entropy collapse, tức phân phối đầu ra co lại quá sớm) và dynamic sampling. Đạt 50 điểm AIME 2024 với Qwen2.5-32B base, so với 47 của DeepSeek-R1-Zero-Qwen-32B, dùng 50% số bước. Mã nguồn mở trên verl |
| Thuật toán RLVR | [Dr. GRPO, arXiv 2503.20783](https://arxiv.org/abs/2503.20783) (2025) | GRPO gốc có bias tối ưu làm câu trả lời sai dài ra. Bỏ chuẩn hóa theo độ dài và độ lệch chuẩn. Qwen2.5 base đã suy luận tốt khi chưa RL, gợi ý bias từ pretraining. Báo cáo 43.3% AIME 2024 với mô hình 7B |
| RLVR có mở rộng năng lực không | [Yue et al., arXiv 2504.13837](https://arxiv.org/abs/2504.13837) (NeurIPS 2025 oral) | Đo bằng pass@k (xác suất có ít nhất một đáp án đúng trong k mẫu) với k lớn: mô hình RLVR thắng ở k nhỏ, mô hình base đuổi kịp và vượt ở k lớn. RLVR chủ yếu tăng hiệu quả lấy mẫu, distillation mới thêm được mẫu suy luận mới |
| RLVR có mở rộng năng lực không | [Wen et al., arXiv 2506.14245](https://arxiv.org/abs/2506.14245) (ICLR 2026) | Phản biện Yue et al.: đề xuất CoT-Pass@K (cả chuỗi suy luận lẫn đáp án phải đúng). Theo metric này RLVR khuyến khích suy luận đúng ở mọi K đã thử (đến 1024) |
| RLVR có mở rộng năng lực không | [Diversity collapse via overtraining, arXiv 2606.15455](https://arxiv.org/abs/2606.15455) (2026) | Pass@1 tăng còn pass@k với k lớn giảm là do overtraining. Chỉ cập nhật trên bài chưa giải được lần nào thì pass@256 vượt base trên benchmark khó. Đề xuất Bayesian Boundary Gating |
| Tín hiệu thưởng | [Spurious Rewards, arXiv 2506.10947](https://arxiv.org/abs/2506.10947) (2025, bản sửa 2026) | Phần thưởng ngẫu nhiên vẫn tăng MATH-500 của Qwen2.5-Math-7B thêm 21.4 điểm, so với 29.1 điểm khi dùng phần thưởng đúng. Tác giả quy cho bias clipping của GRPO khuếch đại "code reasoning" (tần suất từ 65% lên hơn 90%). Hiệu ứng không chuyển sang Llama3 hay OLMo2. Lưu ý: một bài khác ([arXiv 2512.16912](https://arxiv.org/abs/2512.16912), chưa xác minh, chỉ thấy snippet) cho rằng lợi ích không quy được cho clipping bias. Hai nguồn mâu thuẫn |
| Phương pháp đánh giá | [Position: Hidden Costs and Measurement Gaps of RLVR, arXiv 2509.21882](https://arxiv.org/abs/2509.21882) (2025, bản sửa 2026) | Nhiều lợi ích báo cáo lẫn với chênh lệch ngân sách sinh, thay đổi tỷ lệ trả lời và calibration (độ khớp giữa độ tự tin và độ đúng), và contamination (benchmark lọt vào dữ liệu huấn luyện). Đề xuất chuẩn tối thiểu: so cùng ngân sách, theo dõi phương sai và calibration, sàng lọc contamination |
| Overthinking | [Do NOT Think That Much for 2+3=?, arXiv 2412.21187](https://arxiv.org/abs/2412.21187) (2024); [Stop Overthinking survey, arXiv 2503.16419](https://arxiv.org/abs/2503.16419) (TMLR 2025, theo kết quả tìm kiếm) | Bài đầu đề xuất metric hiệu quả theo kết quả và theo quá trình, và self-training để rút gọn suy luận mà giữ độ chính xác. Survey chia hướng thành: dựa vào mô hình, rút gọn lúc suy luận, và dựa vào prompt |
| CoT faithfulness | [Reasoning Models Don't Always Say What They Think, arXiv 2505.05410](https://arxiv.org/abs/2505.05410) (2025) | Cài gợi ý (hint) vào prompt: mô hình có dùng hint nhưng thường nhắc tới dưới 20% số trường hợp. RL theo kết quả tăng faithfulness một đoạn rồi chững lại |
| CoT faithfulness | [Lie to Me, arXiv 2603.22582](https://arxiv.org/abs/2603.22582) (2026) | 12 reasoning model mở (7B đến 685B), 41,832 lượt chạy. Faithfulness từ 39.7% đến 89.9% tùy mô hình. Mô hình nhắc hint khoảng 87.5% trong thinking token nhưng chỉ khoảng 28.6% trong câu trả lời |
| Suy luận đa ngôn ngữ | [Language Mixing in Reasoning LMs, arXiv 2505.14815](https://arxiv.org/abs/2505.14815) (2025); [Cross-lingual Collapse, arXiv 2506.05850](https://arxiv.org/abs/2506.05850) (2025, bản sửa 2026) | Trộn ngôn ngữ trong trace phụ thuộc ngôn ngữ, độ khó, môn học (15 ngôn ngữ). Khi GRPO trên dữ liệu toán dịch, CoT trôi về ngôn ngữ chiếm ưu thế khi pretraining (thường là tiếng Anh). Reward nhất quán ngôn ngữ giảm trôi nhưng còn đánh đổi giữa độ chính xác và độ trung thành ngôn ngữ |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Yue et al., arXiv 2504.13837 (NeurIPS 2025).** Bài gây tranh luận lớn nhất của nhánh, có phản biện trực tiếp (Wen et al., ICLR 2026) và bài nối tiếp 2026 (2606.15455). Giao thức pass@k chạy được trên mô hình 7B và vài GPU.
2. **Cross-lingual Collapse, arXiv 2506.05850.** Gần nhất với hướng tiếng Việt (RL1, RL2). Cần đọc toàn văn để biết đã thử những ngôn ngữ nào, có tiếng Việt không.
3. **Lie to Me, arXiv 2603.22582.** Giao thức cài hint đơn giản, có code và annotation công khai, dễ nhân sang prompt tiếng Việt (RL3).

## Liên hệ với chủ đề khác
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): LLM judge và generative verifier được dùng làm reward trong RLVR, và có thể bị lừa ("master key").
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): có bằng chứng RL cho suy luận làm tăng hallucination (Li và Ng, NeurIPS 2025).
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): GreenMind (arXiv 2504.16832) huấn luyện mô hình suy luận tiếng Việt bằng GRPO, có reward chống trộn ngôn ngữ.
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): chi phí của trace dài lúc suy luận.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): dữ liệu suy luận tổng hợp và distillation.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): reasoning model được dùng làm lõi của agent.
