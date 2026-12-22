---
title: "Chủ đề: Tổng hợp task huấn luyện cho terminal agent"
type: topic
topic: llm-agents/terminal-task-synthesis
status: active
owner:
date: 2026-12-22
---

# Tổng hợp task huấn luyện cho terminal agent

Terminal agent làm việc qua shell trong sandbox. Mỗi task huấn luyện gồm môi trường chạy được, mục tiêu, và verifier tự động chấm kết quả. Chủ đề này hỏi: làm sao sinh task sao cho mô hình học được nhiều nhất, với chi phí thấp nhất, và kết quả đo được là thật (không bị contamination, verifier không có lỗ hổng)?

**Seed paper:** [RTE, Li et al. 2026, arXiv 2612.10994](papers/li-2026-recursive-task-evolution.md). Bài này chọn task dựa trên lỗi của learner (skill grafting, state grafting), rồi SFT. Qwen3.5-27B đạt 62.64% pass@1 trên Terminal-Bench 2.1.

## Bản đồ công trình liên quan
Tra ngày 2026-12-22. ✓ = đã mở trang abs/HTML hoặc kiểm qua arXiv API; ? = chỉ thấy qua kết quả tìm kiếm, cần xác minh trước khi trích dẫn.

| Nhánh | Công trình | Ý chính (theo abstract hoặc đọc nhanh) |
|---|---|---|
| Tổng hợp task terminal | [RST 2608.05466](https://arxiv.org/abs/2608.05466) ✓ | Tổng hợp đệ quy, khoảng $0.05/task, SFT + agentic PPO |
| Tổng hợp task terminal | [Nemotron-Terminal 2602.21193](https://arxiv.org/abs/2602.21193) ✓ | Terminal-Task-Gen, lọc 14-gram với TB 2.0 |
| Tổng hợp task terminal | [FACET 2608.18580](https://arxiv.org/abs/2608.18580) ✓ | Giữ ý định gốc và trạng thái thực thi khi tổng hợp |
| Tổng hợp task terminal | [CalibForge 2608.06352](https://arxiv.org/abs/2608.06352) ✓ | Chọn vùng learnable theo bất đồng giữa nhiều solver; tự nhận screening bỏ sót biến thể |
| Tổng hợp task terminal | [Terminal-World 2605.20876](https://arxiv.org/abs/2605.20876) ✓, [Terminal-Lego/EGS 2606.03461](https://arxiv.org/abs/2606.03461) ✓ | Skill làm đơn vị tổng hợp; teacher mạnh chưa chắc dạy tốt hơn |
| Tổng hợp task terminal | [WorkBorne 2610.14915](https://arxiv.org/abs/2610.14915) ✓, [TerminalHorizon 2610.13166](https://arxiv.org/abs/2610.13166) ✓, [NexForge 2607.14186](https://arxiv.org/abs/2607.14186) ✓ | Task từ artifact thật, task horizon dài, tổng hợp theo năng lực |
| RL cho terminal | [TMax 2606.23321](https://arxiv.org/abs/2606.23321) ✓, [SETA 2607.10891](https://arxiv.org/abs/2607.10891) ✓, [Endless Terminals 2601.16443](https://arxiv.org/abs/2601.16443) ✓, [T1 2609.11042](https://arxiv.org/abs/2609.11042) ✓ | RL chỉ dùng outcome reward, scale môi trường, mô hình 2B–122B |
| RL theo lỗi của learner | [TraceGym 2612.23755](https://arxiv.org/abs/2612.23755) ✓, [ReTerm 2610.18484](https://arxiv.org/abs/2610.18484) ✓, [Envs-FORGE 2608.14312](https://arxiv.org/abs/2608.14312) ✓ | Lỗi biến thành môi trường RL; fork từ failure state; chọn frontier bằng MILP. **Gần RTE nhất, cần đọc toàn văn** |
| Start-state curriculum | [Reverse Curriculum 1707.05300](https://arxiv.org/abs/1707.05300) ✓, [R³ 2402.05808](https://arxiv.org/abs/2402.05808) ✓, [2611.24697](https://arxiv.org/abs/2611.24697) ✓, [2610.19349](https://arxiv.org/abs/2610.19349) ✓, [Prefix Sampling 2605.05112](https://arxiv.org/abs/2605.05112) ✓ | Bắt đầu từ gần đích rồi lùi dần |
| Curriculum online / UED | [PLR 2010.03934](https://arxiv.org/abs/2010.03934) ✓, [PAIRED 2012.02096](https://arxiv.org/abs/2012.02096) ✓, [ACCEL 2203.01302](https://arxiv.org/abs/2203.01302) ✓, [OMNI 2306.01711](https://arxiv.org/abs/2306.01711) ✓, [MAGELLAN 2502.07709](https://arxiv.org/abs/2502.07709) ✓, [PACE 2612.23090](https://arxiv.org/abs/2612.23090) ✓, [DAPO 2503.14476](https://arxiv.org/abs/2503.14476) ✓ | Chọn task theo regret, learning progress, độ khó vừa phải |
| Self-play, không teacher | [Absolute Zero 2505.03335](https://arxiv.org/abs/2505.03335) ✓, [R-Zero 2508.05004](https://arxiv.org/abs/2508.05004) ✓, [Agent0 2511.16043](https://arxiv.org/abs/2511.16043) ✓, [SWE-growth 2611.23876](https://arxiv.org/abs/2611.23876) ✓, [Self-Play SWE-RL 2512.18552](https://arxiv.org/abs/2512.18552) ?, [SPADE 2608.19197](https://arxiv.org/abs/2608.19197) ✓, [JOLT 2610.10447](https://arxiv.org/abs/2610.10447) ✓ | Proposer/solver tự sinh; tự làm teacher có thông tin đặc quyền |
| Collapse, quên | [Shumailov 2305.17493](https://arxiv.org/abs/2305.17493) ✓, [2603.02218](https://arxiv.org/abs/2603.02218) ✓, [2606.21090](https://arxiv.org/abs/2606.21090) ✓, [PG-SFT 2610.00949](https://arxiv.org/abs/2610.00949) ✓ | Self-play bị stall hoặc collapse; agentic SFT làm giảm năng lực ngoài mục tiêu |
| Contamination | [Terminal-Bench 2601.11868](https://arxiv.org/abs/2601.11868) ✓, [Benchmarks as Software 2611.08417](https://arxiv.org/abs/2611.08417) ✓, [Soft Contamination 2602.12413](https://arxiv.org/abs/2602.12413) ✓, [SWE-rebench 2505.20411](https://arxiv.org/abs/2505.20411) ✓, [marin issue #10832](https://github.com/marin-community/marin/issues/10832) ? | Canary chỉ mang tính tượng trưng; n-gram bỏ sót biến thể của TB 2.1 |
| Verifier, reward hacking | [VerifierBench 2610.28679](https://arxiv.org/abs/2610.28679) ✓, [Reward Hackability 2606.16062](https://arxiv.org/abs/2606.16062) ✓, [UTBoost 2506.09289](https://arxiv.org/abs/2506.09289) ✓, [Signed RL Envs 2611.39532](https://arxiv.org/abs/2611.39532) ✓, [TMin 2612.04874](https://arxiv.org/abs/2612.04874) ✓, [Counterfactual Trace Auditing 2605.11946](https://arxiv.org/abs/2605.11946) ✓ | Audit verifier bằng mutation; LLM judge sai nhiều so với thực thi |
| Dữ liệu hiệu quả | [LIMI 2509.17567](https://arxiv.org/abs/2509.17567) ✓, [OpenThoughts-Agent 2606.24855](https://arxiv.org/abs/2606.24855) ✓, [Selecting Long-Horizon 2610.05831](https://arxiv.org/abs/2610.05831) ✓, [STITCH 2604.00824](https://arxiv.org/abs/2604.00824) ✓ | Ít mẫu tuyển chọn; ablation data recipe; horizon ngắn hơn có thể tốt hơn |

Danh sách đầy đủ hơn (kèm các ID `?`) nằm trong mục "Công trình gần nhất" của từng idea.

## Gap và idea
- [gaps.md](gaps.md)
- Idea:
  1. [State grafting làm start-state cho RL, đo transfer gap](ideas/01-start-state-rl-transfer.md) (T3)
  2. [Chọn parent theo learning progress thay vì ngưỡng 1/2](ideas/02-learning-progress-parent-selection.md) (T7)
  3. [Task evolution không cần teacher: tách curriculum khỏi distillation](ideas/03-teacher-free-task-evolution.md) (T2)
  4. [Chạy dài nhiều generation: dấu ấn seed, collapse, quên](ideas/04-long-horizon-task-evolution-dynamics.md) (T9)
  5. [Audit contamination theo cấu trúc và theo phả hệ](ideas/05-structural-lineage-contamination-audit.md) (T4)
  6. [Audit verifier và tính cần thiết của skill ở quy mô corpus](ideas/06-verifier-skill-necessity-audit.md) (T6)
  7. [Ablation có kiểm soát, cân bằng dữ liệu, mô hình 4–9B](ideas/07-controlled-ablation-learner-guided-evolution.md) (T1, T8)
  8. [Chi phí trên mỗi điểm tăng và độ chuyển giao](ideas/08-cost-per-point-construction-transfer.md) (T5, T8)

## Gợi ý thứ tự làm
- **Rẻ, ra kết quả nhanh, không cần nhiều GPU:** 05 và 06 (audit). Chủ yếu chạy verifier và so khớp, kết quả dùng lại được cho mọi idea khác.
- **Nền móng:** 07. Nếu ablation cho thấy cách chọn theo learner không quan trọng ở 4–9B, các idea 02, 03, 04 cần xem lại.
- **Có tính mới cao nhưng cần GPU cho RL:** 01, 03.
