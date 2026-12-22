---
title: "Chủ đề: Preference optimization, reward model và reward over-optimization"
type: topic
topic: llm-alignment/preference-optimization
status: active
owner:
date: 2026-12-23
---

# Preference optimization, reward model và reward over-optimization

- **Preference optimization:** huấn luyện LLM theo dữ liệu so sánh "câu A tốt hơn câu B". **RLHF** (reinforcement learning from human feedback) cổ điển gồm hai bước: học một *reward model* (RM, mô hình chấm điểm câu trả lời) từ nhãn so sánh, rồi tối ưu policy bằng RL (thường là PPO) có phạt KL để không lệch xa mô hình gốc.
- **Direct alignment algorithm (DAA):** bỏ bước RM riêng và tối ưu thẳng trên cặp so sánh. DPO là bài gốc. Các biến thể đổi hàm mất mát: IPO (bỏ giả định Bradley-Terry, tức giả định xác suất thích được suy ra từ hiệu điểm reward), KTO (chỉ cần nhãn tốt/xấu từng câu, không cần cặp), SimPO (bỏ reference model, dùng log-prob trung bình theo độ dài), ORPO (gộp SFT và preference vào một bước, không cần reference model).
- **Online và offline:** offline dùng cặp so sánh thu sẵn, thường do mô hình khác sinh. Online (on-policy) lấy mẫu từ chính policy đang học rồi gán nhãn lại (bằng người, RM hoặc LLM judge) qua nhiều vòng. **RLAIF** (RL from AI feedback) là khi nhãn do LLM sinh thay người.
- **Reward over-optimization / reward hacking:** policy tối ưu điểm của RM proxy quá mức nên điểm proxy tăng mà chất lượng thật đứng yên hoặc giảm (định luật Goodhart). Dạng thường gặp: câu trả lời dài ra (length hacking), xu nịnh (sycophancy), lợi dụng lỗ hổng của judge.

**Phạm vi:** chủ đề này hỏi về thuật toán và tín hiệu preference cho chat và instruction following. Reward kiểm chứng được cho toán và code (RLVR) nằm ở [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md). Độ tin cậy của LLM judge khi làm thước đo nằm ở [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md). Dùng preference optimization để căn chỉnh an toàn (safety alignment) nằm ở [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API và trang arXiv abs), chủ yếu đọc abstract. Với M-RewardBench (2410.15522) và Aya multilingual preference (2407.02552) có mở bản HTML để kiểm tra danh sách ngôn ngữ. Chưa đọc toàn văn bài nào. Venue chỉ ghi khi trang arXiv hoặc trang hội nghị có ghi.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng DAA | [DPO, arXiv 2305.18290](https://arxiv.org/abs/2305.18290) (2023, trang abs không ghi venue) | Tham số hóa lại reward để có policy tối ưu dạng đóng, giải bài toán RLHF bằng một loss phân loại. Không cần lấy mẫu từ LM khi huấn luyện |
| Biến thể DAA | [IPO / ΨPO, arXiv 2310.12036](https://arxiv.org/abs/2310.12036) (2023); [KTO, arXiv 2402.01306](https://arxiv.org/abs/2402.01306) (ICML 2024) | IPO: mục tiêu tổng quát theo xác suất thích cặp, bỏ cả hai xấp xỉ của RLHF. KTO: chỉ cần tín hiệu nhị phân tốt/xấu, ngang hoặc hơn phương pháp dùng cặp ở cỡ 1B đến 30B |
| Biến thể không reference | [ORPO, arXiv 2403.07691](https://arxiv.org/abs/2403.07691) (2024, trang abs ghi Preprint); [SimPO, arXiv 2405.14734](https://arxiv.org/abs/2405.14734) (NeurIPS 2024) | ORPO: phạt odds ratio ngay trong SFT, thử từ 125M đến 7B. SimPO: reward là log-prob trung bình, thêm margin. Hơn DPO tới 6.4 điểm AlpacaEval 2 và 7.5 điểm Arena-Hard |
| Over-optimization | [Scaling Laws for RM Overoptimization, arXiv 2210.10760](https://arxiv.org/abs/2210.10760) (2022, công trình nền); [Overoptimization in DAA, arXiv 2406.02900](https://arxiv.org/abs/2406.02900) (NeurIPS 2024) | Dùng RM "gold" cố định thay người để đo: điểm gold theo mức tối ưu proxy có dạng hàm khác nhau cho RL và best-of-n. DAA không có RM proxy vẫn suy giảm tương tự, thường trước khi hết một epoch |
| Length hacking | [Disentangling Length from Quality in DPO, arXiv 2403.19159](https://arxiv.org/abs/2403.19159) (2024); [Rc-BT, arXiv 2502.00814](https://arxiv.org/abs/2502.00814) (2025) | DPO khai thác độ dài đáng kể, gắn với out-of-distribution bootstrapping. Regularizer theo độ dài cho win rate (khi kiểm soát độ dài) tăng tới 20%. Rc-BT tách sở thích ngữ nghĩa khỏi yêu cầu độ dài |
| Giảm reward hacking | [PAR reward shaping, arXiv 2502.18770](https://arxiv.org/abs/2502.18770) (2025, bản sửa 2026) | Reward nên bị chặn, tăng nhanh rồi bão hòa. PAR (sigmoid trên reward đã căn giữa) thử với PPO trên Gemma2-2B |
| Online và offline | [Online vs offline gap, arXiv 2405.08448](https://arxiv.org/abs/2405.08448) (2024); [Is DPO Superior to PPO?, arXiv 2404.10719](https://arxiv.org/abs/2404.10719) (ICML 2024); [Is On-Policy Data always the Best Choice?, arXiv 2508.10530](https://arxiv.org/abs/2508.10530) (ICLR 2026) | Online hơn offline, không giải thích được chỉ bằng độ phủ hay chất lượng dữ liệu. PPO chỉnh đúng cách hơn DPO trên các testbed. Nhưng on-policy không luôn tốt hơn: hiệu quả khoảng 3 lần với Llama-3 và 0.4 lần với Zephyr so với dữ liệu tĩnh (theo abstract) |
| RLAIF | [RLAIF vs RLHF, arXiv 2309.00267](https://arxiv.org/abs/2309.00267) (ICML 2024); [Self-Rewarding LMs, arXiv 2401.10020](https://arxiv.org/abs/2401.10020) (ICML 2024); [Biased AI Feedback, arXiv 2602.08259](https://arxiv.org/abs/2602.08259) (2026) | RLAIF ngang RLHF ở tóm tắt và hội thoại, kể cả khi labeler cùng cỡ policy. Mô hình tự làm judge cho chính nó qua iterative DPO. 2602.08259: nhãn AI lệch có hệ thống so với nhãn người, đề xuất DB-DPO và DIPO dùng thêm một ít nhãn người để khử lệch |
| Benchmark RM | [RewardBench, arXiv 2403.13787](https://arxiv.org/abs/2403.13787) (2024); [RewardBench 2, arXiv 2506.01937](https://arxiv.org/abs/2506.01937) (ICLR 2026) | Bộ ba prompt-chosen-rejected cho chat, reasoning, safety. Bản 2 dùng prompt người mới, điểm trung bình thấp hơn khoảng 20 so với bản 1 và tương quan cao với hiệu quả downstream (best-of-N, PPO) |
| RM đa ngôn ngữ | [M-RewardBench, arXiv 2410.15522](https://arxiv.org/abs/2410.15522) (ACL 2025 theo ACL Anthology); [Cross-lingual Transfer of RMs, arXiv 2410.18027](https://arxiv.org/abs/2410.18027) (NAACL 2025) | M-RewardBench: 2.87k mẫu, 23 ngôn ngữ, có tiếng Việt. Dịch bằng Google Translate rồi người lọc (theo Appendix B bản HTML). RM kém hơn rõ ở ngôn ngữ không phải tiếng Anh. 2410.18027: RM huấn luyện bằng tiếng Anh hơn RM ngôn ngữ đích trung bình 3–4% trên Multilingual RewardBench |
| Preference đa ngôn ngữ | [RLHF Can Speak Many Languages, arXiv 2407.02552](https://arxiv.org/abs/2407.02552) (2024) | 23 ngôn ngữ. Prompt dịch bằng NLLB 3.3B, câu trả lời sinh trực tiếp hoặc dịch, RM gán nhãn. Câu trả lời dịch bị xếp là câu kém 91% số lần (theo bản HTML). Tiếng Việt nằm trong tập huấn luyện 5 ngôn ngữ ML-5-50K |
| Tổng quan | [DPO survey, arXiv 2410.15595](https://arxiv.org/abs/2410.15595) (TPAMI 2026); [Theoretical unification, arXiv 2601.06108](https://arxiv.org/abs/2601.06108) (2026); [Reward Hacking survey, arXiv 2604.13602](https://arxiv.org/abs/2604.13602) (2026) | 2601.06108 chia phương pháp theo ba trục: mô hình preference, cơ chế regularization, phân phối dữ liệu (online/offline). 2604.13602 đề xuất "Proxy Compression Hypothesis", phủ RLHF, RLAIF, RLVR |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Overoptimization in DAA, arXiv 2406.02900 (NeurIPS 2024).** Có giao thức đo over-optimization theo KL budget cho nhiều objective DAA (abstract không liệt kê tên, cần đọc toàn văn). Dựng lại được ở cỡ nhỏ cho tiếng Việt (PO2).
2. **RLHF Can Speak Many Languages, arXiv 2407.02552.** Gần nhất với hướng preference tiếng Việt. Cần đọc toàn văn để biết kết quả riêng tiếng Việt và tách hiệu ứng của dịch (PO1, PO3).
3. **Is On-Policy Data always the Best Choice?, arXiv 2508.10530 (ICLR 2026).** Giả thuyết "hai giai đoạn" kiểm tra được với ngân sách nhỏ, áp dụng cho mô hình tiếng Việt có ít dữ liệu preference (PO4).

## Liên hệ với chủ đề khác
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): judge vừa làm thước đo (AlpacaEval, Arena-Hard) vừa làm labeler trong RLAIF. Preference leakage (JG3) là cùng hiện tượng nhìn từ phía đánh giá.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): RLVR là nhánh reward kiểm chứng được. Reward hacking survey 2604.13602 gộp cả hai.
- [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md): DPO và KTO được dùng để căn chỉnh an toàn đa ngôn ngữ (MPO, RefusEU, Singlish KTO).
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): mô hình tiếng Việt mở là đối tượng thử nghiệm chính của gap PO1–PO4.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): dữ liệu preference tổng hợp và nhãn AI.
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): DPO với LoRA là cấu hình rẻ nhất cho ngân sách học thuật.
