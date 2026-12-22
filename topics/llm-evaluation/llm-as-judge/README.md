---
title: "Chủ đề: Độ tin cậy của LLM-as-a-judge"
type: topic
topic: llm-evaluation/llm-as-judge
status: active
owner:
date: 2026-12-22
---

# Độ tin cậy của LLM-as-a-judge

- **LLM-as-a-judge:** dùng một LLM để chấm đầu ra của LLM khác, theo kiểu chấm điểm từng câu (pointwise) hoặc chọn câu tốt hơn trong một cặp (pairwise). Được dùng để đánh giá benchmark, và ngày càng nhiều làm reward khi huấn luyện (reward model sinh văn bản, verifier trong RLVR).
- **Bias của judge:** *position bias* (thiên vị câu đứng trước hoặc sau), *verbosity bias* (thiên vị câu dài), *self-preference bias* (thiên vị câu do chính mình hoặc mô hình cùng họ sinh ra). Ngoài bias còn có **inconsistency** (cùng đầu vào mà chấm khác nhau giữa các lần chạy hoặc khi đổi prompt).
- **Contamination liên quan:** *benchmark contamination* (câu hỏi benchmark lọt vào dữ liệu huấn luyện) và *preference leakage* (mô hình sinh dữ liệu huấn luyện và mô hình judge có họ hàng nhau, nên judge thiên vị mô hình học trò).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22 (web search và trang arXiv abs), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào. Một bài 2026 có trong kết quả tìm kiếm ("Reliability without Validity", arXiv 2606.19544) đã bị arXiv rút vì không đạt chuẩn nội dung, nên không đưa vào bảng.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, arXiv 2306.05685](https://arxiv.org/abs/2306.05685) (NeurIPS 2023 Datasets and Benchmarks) | Nêu position, verbosity, self-enhancement bias. Judge mạnh đạt trên 80% đồng thuận với người, ngang mức đồng thuận giữa người với người |
| Bias độ dài | [Length-Controlled AlpacaEval, arXiv 2404.04475](https://arxiv.org/abs/2404.04475) (COLM 2024) | Hồi quy để loại ảnh hưởng của chênh lệch độ dài. Tương quan Spearman với Chatbot Arena tăng từ 0.94 lên 0.98 |
| Self-preference | [Self-Preference Bias in LLM-as-a-Judge, arXiv 2410.21819](https://arxiv.org/abs/2410.21819) (NeurIPS 2024 Safe GenAI Workshop) | Đề xuất metric đo self-preference. Giả thuyết: judge thích văn bản có perplexity (độ "bất ngờ" của văn bản với mô hình) thấp, dù có phải do nó sinh hay không |
| Bias nhiều loại | [Justice or Prejudice? (CALM), arXiv 2410.02736](https://arxiv.org/abs/2410.02736) (2024) | Liệt kê 12 bias tiềm năng, khung CALM tự động đo từng bias bằng cách sửa đầu vào có nguyên tắc |
| Benchmark cho judge | [JudgeBench, arXiv 2410.12784](https://arxiv.org/abs/2410.12784) (ICLR 2025) | Cặp câu trả lời gán nhãn theo độ đúng khách quan (kiến thức, suy luận, toán, code). Nhiều mô hình mạnh như GPT-4o chỉ hơn đoán ngẫu nhiên một chút |
| Tổng quan | [A Survey on LLM-as-a-Judge, arXiv 2411.15594](https://arxiv.org/abs/2411.15594) (2024, bản sửa 2025) | Cách tăng tính nhất quán, giảm bias, và đánh giá độ tin cậy của judge |
| Contamination | [Preference Leakage, arXiv 2502.01534](https://arxiv.org/abs/2502.01534) (ICLR 2026) | Ba kiểu họ hàng giữa mô hình sinh dữ liệu và judge: cùng mô hình, quan hệ kế thừa, cùng họ. Khó phát hiện hơn length bias hay egocentric bias |
| Contamination | [Survey contamination detection, arXiv 2404.00699](https://arxiv.org/abs/2404.00699) (TMLR 2025, theo kết quả tìm kiếm); [Survey data contamination, arXiv 2502.14425](https://arxiv.org/abs/2502.14425) (2025) | Phân loại phương pháp phát hiện theo mức truy cập mô hình (white-box, gray-box, black-box) và theo việc có biết dữ liệu huấn luyện hay không (chưa mở trang abs, thông tin từ kết quả tìm kiếm) |
| Judge có suy luận | [J1, arXiv 2505.10320](https://arxiv.org/abs/2505.10320) (2025) | Huấn luyện judge "nghĩ trước khi chấm" bằng RL với reward kiểm chứng được, ở cỡ 8B, 32B, 70B. Tác giả nói cách này giảm position bias |
| Độ bền của judge làm reward | [One Token to Fool LLM-as-a-Judge, arXiv 2507.08794](https://arxiv.org/abs/2507.08794) (2025, bản sửa 2026) | "Master key": ký hiệu vô nghĩa hoặc câu mở đầu suy luận chung chung khiến generative reward model cho thưởng sai, kể cả trong RLVR có đáp án tham chiếu |
| Tính nhất quán | [MCJudgeBench, arXiv 2605.03858](https://arxiv.org/abs/2605.03858) (GEM Workshop, ACL 2026) | Chấm từng ràng buộc trong chỉ dẫn nhiều ràng buộc. Judge đúng hơn không nhất thiết ổn định hơn. Suy luận tăng độ đúng nhưng không tăng đều độ ổn định |
| Đa ngôn ngữ | [How Reliable is Multilingual LLM-as-a-Judge?, arXiv 2505.12201](https://arxiv.org/abs/2505.12201) (2025; kết quả tìm kiếm ghi Findings EMNLP 2025, trang arXiv không ghi venue) | 5 mô hình, 5 tác vụ, 25 ngôn ngữ. Fleiss' Kappa trung bình khoảng 0.3, kém nhất ở ngôn ngữ ít tài nguyên. Tăng kích thước hay huấn luyện đa ngôn ngữ không trực tiếp cải thiện |
| Đa ngôn ngữ | [Towards Reliable Multilingual LLMs-as-a-Judge, arXiv 2605.28710](https://arxiv.org/abs/2605.28710) (2026) | Anh, Tây Ban Nha, Basque. Mô hình nhỏ fine-tune ngang mô hình đóng khi có dữ liệu cùng miền. Fine-tune trên dữ liệu khác miền có thể làm hại |
| Đa ngôn ngữ | [Challenges and Recommendations for LLM-as-a-Judge in Multilingual Settings, arXiv 2607.02235](https://arxiv.org/abs/2607.02235) (EMNLP Findings 2026) | Trong 650 bài ACL Anthology có nhắc LLM-as-a-judge, chỉ 33 bài tập trung vào đa ngôn ngữ hoặc ngôn ngữ ít tài nguyên. Phổ biến việc chỉ dùng một judge và tin judge quá mức |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Fu và Liu, arXiv 2505.12201.** Gần nhất với hướng judge tiếng Việt (JG1). Cần đọc toàn văn để biết 25 ngôn ngữ có tiếng Việt không và tác vụ nào.
2. **Preference Leakage, arXiv 2502.01534 (ICLR 2026).** Có code và dữ liệu công khai. Giao thức áp dụng được cho hệ sinh thái mô hình tiếng Việt, nơi nhiều mô hình học từ dữ liệu tổng hợp (JG3).
3. **JudgeBench, arXiv 2410.12784 (ICLR 2025).** Khung tạo cặp câu theo độ đúng khách quan, có thể dịch hoặc dựng lại cho tiếng Việt.

## Liên hệ với chủ đề khác
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): judge và verifier làm reward trong RLVR. Judge có suy luận (J1) dùng chính RLVR.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): VMLU (ACL 2025) gợi ý LLM mở có thể làm judge rẻ cho tiếng Việt. VIVID (LREC 2026) dùng LLM judge.
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): LLM judge thường được dùng để gán nhãn hallucination.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): preference leakage sinh ra từ dữ liệu tổng hợp.
- [ai-code-review](../../ai4se/ai-code-review/README.md) và [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): LLM chấm code và chấm agent.
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): MLLM-as-a-judge có bias tương tự.
