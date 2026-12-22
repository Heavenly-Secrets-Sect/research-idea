---
title: "Chủ đề: Benchmark cho SWE agent (SWE-bench và các biến thể)"
type: topic
topic: ai4se/swe-agent-benchmarks
status: active
owner:
date: 2026-12-22
---

# Benchmark cho SWE agent

**SWE agent** (software engineering agent, agent tự sửa code trong một repository thật) thường được đo bằng bài toán **issue resolution** (giải quyết issue): cho mô tả một issue GitHub và mã nguồn repo, agent phải sinh **patch** (bản vá) sao cho các test ẩn chuyển từ fail sang pass (*FAIL_TO_PASS*) mà không làm hỏng test cũ (*PASS_TO_PASS*). SWE-bench (2023) là khuôn gốc. Sau đó có nhiều biến thể: Verified (lọc thủ công), Multimodal (issue có ảnh), Multilingual / Multi-SWE-bench (ngoài Python), Live và rebench (liên tục lấy task mới), Pro (task dài, có tập riêng tư).

Chủ đề này tập trung vào **phía benchmark**: benchmark có đo đúng năng lực không. Ba nhóm vấn đề validity (tính hợp lệ của phép đo) chính:
- **Solution leakage** (rò lời giải): lời giải hoặc gợi ý nằm sẵn trong issue hay comment.
- **Weak tests** (test yếu): test không đủ chặt nên patch sai vẫn pass; ngược lại, **overspecified tests** (test đòi chi tiết mà issue không nói) làm patch đúng bị đánh trượt.
- **Contamination** (nhiễm dữ liệu): repo và lời giải nằm trong dữ liệu huấn luyện, mô hình "nhớ" thay vì suy luận.

Phần thiết kế harness (vòng lặp agent, tool, compaction) và ảnh hưởng của nó lên điểm số **không** nằm ở đây, xem [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md).

Chủ đề **chưa có seed paper được phân tích kỹ**. Bản đồ dựng từ một lần tra ngày 2026-12-22 (web search và mở trang arXiv), chủ yếu đọc abstract. Một số con số khác nhau giữa các phiên bản arXiv, được ghi cả hai.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Gốc | [SWE-bench, Jimenez et al., ICLR 2024, arXiv 2310.06770](https://arxiv.org/abs/2310.06770) | 2,294 task từ issue và PR thật của 12 repo Python. Kèm tập train và mô hình SWE-Llama |
| Gốc | [SWE-bench Verified (swebench.com, hợp tác với OpenAI)](https://swebench.com/verified) | Tập con 500 task được người duyệt: mô tả rõ, test đúng, giải được |
| Biến thể | [SWE-bench Multimodal, Yang et al., ICLR 2025, arXiv 2410.03859](https://arxiv.org/abs/2410.03859) | Bug trong phần mềm JavaScript có yếu tố hình ảnh. Số task không khớp giữa các nguồn: PDF ghi 617, bản HTML ghi 619, trang swebench.com ghi 517. SWE-agent giải 12% so với 6% của hệ thống kế tiếp |
| Biến thể | [Multi-SWE-bench, Zan et al., NeurIPS 2025 D&B, arXiv 2504.02605](https://arxiv.org/abs/2504.02605) | 7 ngôn ngữ (Java, TS, JS, Go, Rust, C, C++). Abstract arXiv ghi 1,632 instance; trang poster NeurIPS ghi 2,132. Mô hình tốt ở Python nhưng tổng quát hóa kém sang ngôn ngữ khác |
| Biến thể chống nhiễm | [SWE-bench-Live, NeurIPS 2025, arXiv 2505.23419](https://arxiv.org/abs/2505.23419) | Pipeline tự động tạo task và môi trường Docker. Bản đầu 1,319 task / 93 repo; trang NeurIPS ghi 1,890 task / 223 repo. Điểm thấp hơn rõ so với SWE-bench, gợi ý overfit benchmark tĩnh |
| Biến thể chống nhiễm | [SWE-rebench, Badertdinov et al., NeurIPS 2025 D&B, arXiv 2505.20411](https://arxiv.org/abs/2505.20411) | 21,336 task từ 3,468 repo, leaderboard liên tục và đã khử nhiễm. Một số mô hình có điểm Verified có thể bị thổi phồng do nhiễm |
| Biến thể khó | [SWE-Bench Pro, Deng et al., ICML 2026, arXiv 2509.16941](https://arxiv.org/abs/2509.16941) | 1,865 bài từ 41 repo, có tập public, held-out và commercial. Bản v1: GPT-5 cao nhất 23.3% Pass@1; bản v2 / ICML: dưới 45% ở tập public, dưới 20% ở tập riêng |
| Validity: leakage, test yếu | [SWE-Bench+, arXiv 2410.06992](https://arxiv.org/abs/2410.06992) | Abstract v2: 32.67% patch "thành công" là gian lận (lời giải có sẵn trong issue/comment), 31.08% đáng ngờ do test yếu. Một bản khác (kho YorkSpace) ghi 33.47% và 24.70%; cần đối chiếu bản cuối |
| Validity: test yếu | [UTBoost, Yu et al., ACL 2025, arXiv 2506.09289](https://arxiv.org/abs/2506.09289) | Sinh thêm test bằng LLM: 36 task có test không đủ; 28.4% patch ở Lite và 15.7% ở Verified là sai; ảnh hưởng 40.9% (Lite) và 24.4% (Verified) mục leaderboard |
| Validity: test yếu | [Are "Solved Issues" Really Solved Correctly?, Wang, Pradel, Liu, ICSE 2026, arXiv 2503.15223](https://arxiv.org/abs/2503.15223) | 7.8% patch được tính là đúng dù fail bộ test của dev, vì chỉ chạy test file trong PR. Đề xuất PatchDiff (differential testing, so hành vi hai patch bằng test sinh ra) |
| Validity: test quá chặt | [Spec-Test Coverage Gap, Aggarwal & Hu, arXiv 2611.31839](https://arxiv.org/abs/2611.31839) | Hai LLM judge gắn cờ task overspecified: 23% của 500 task Verified, 35% của 731 task Pro public. Nới test thì 61% patch fail trên task bị gắn cờ lại pass; resolve rate tăng tới 12 điểm |
| Contamination | [The SWE-Bench Illusion, Liang et al., arXiv 2506.12286](https://arxiv.org/abs/2506.12286) (listing NeurIPS 2025) | o3 đoán đúng file cần sửa tới 76% chỉ từ issue, không có repo; với repo ngoài SWE-bench giảm còn tới 53%. Coi là dấu hiệu nhớ, chưa phải bằng chứng |
| Contamination | [Does SWE-Bench-Verified Test Agent Ability or Model Memory?, Prathifkumar et al., arXiv 2512.10218](https://arxiv.org/abs/2512.10218) | Hai mô hình Claude tìm file liên quan tốt hơn khoảng 3 lần trên Verified so với BeetleBox và SWE-rebench |
| Thực tiễn | [OpenAI: Why we no longer evaluate SWE-bench Verified (2026)](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) | Ngừng báo cáo Verified vì nhiễm và test lỗi, khuyến nghị dùng SWE-bench Pro (đọc qua snippet, chưa mở trang) |

## Gap và idea
- [gaps.md](gaps.md)
- Chưa có idea.

## Ứng viên seed paper
1. **SWE-Bench+ (arXiv 2410.06992)**: định nghĩa rõ hai loại lỗi (leakage, test yếu) và có công cụ đi kèm. Số liệu khác nhau giữa các phiên bản nên cần đọc toàn văn để chốt.
2. **Are "Solved Issues" Really Solved Correctly? (ICSE 2026)**: phương pháp PatchDiff tái lập được bằng mô hình mở, là nền cho gap SB1.
3. **The SWE-Bench Illusion (arXiv 2506.12286)**: probe nhiễm dữ liệu rẻ (không cần chạy agent), dễ mở rộng sang mô hình mở (gap SB2).

## Liên hệ với chủ đề khác
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): ảnh hưởng của harness lên điểm SWE-bench. Ở đây chỉ bàn phép đo.
- [llm-test-generation](../llm-test-generation/README.md): UTBoost, PatchDiff và SWT-bench đều dùng test sinh bằng LLM để kiểm tra patch.
- [llm-vulnerability-detection](../llm-vulnerability-detection/README.md): patch "đúng" theo test vẫn có thể mở lỗ hổng bảo mật.
- [ai-code-review](../ai-code-review/README.md): review patch của agent là một bộ lọc ngoài test.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): STCG dùng LLM judge để gắn cờ task lỗi.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): SWE-rebench và Multi-SWE-RL là dữ liệu cho RL; test yếu nghĩa là reward bị hack được.
