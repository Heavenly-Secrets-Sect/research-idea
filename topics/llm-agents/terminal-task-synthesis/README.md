---
title: "Chủ đề: Tổng hợp task huấn luyện cho terminal agent"
type: topic
topic: llm-agents/terminal-task-synthesis
status: active
owner:
date: 2026-12-23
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

| *Bổ sung qua vòng 1–2* | [AutoEnvScaling 2610.14163](https://arxiv.org/abs/2610.14163) ✓, [Terminal-RSI 2610.22192](https://arxiv.org/abs/2610.22192) ✓, [Environment Evolution 2609.04128](https://arxiv.org/abs/2609.04128) ✓ | Terminal tự propose, tự solve; tự cải thiện 5 stage; tiến hóa env 15 generation |
| *Bổ sung qua vòng 1–2* | [Hacker-Fixer 2606.08960](https://arxiv.org/abs/2606.08960) ✓, [RIVER 2608.22631](https://arxiv.org/abs/2608.22631) ✓, [`envaudit`](https://github.com/aryanpatel-ctrl/envaudit) ✓, [`calibforge-decontam`](https://github.com/rdolmedo/calibforge-decontam) ✓ | Hack verifier ở quy mô corpus; auditor LLM tĩnh; mutation và exploit replay; phát hiện biến thể TB 2.1 |
| *Bổ sung qua vòng 1–2* | [LearnWeak 2605.28775](https://arxiv.org/abs/2605.28775) ✓, [AutoMaster 2611.26510](https://arxiv.org/abs/2611.26510) ✓, [CoTrace 2610.10426](https://arxiv.org/abs/2610.10426) ✓, [2610.23946](https://arxiv.org/abs/2610.23946) ✓, [2610.27610](https://arxiv.org/abs/2610.27610) ✓, [2608.05797](https://arxiv.org/abs/2608.05797) ✓ | Sinh dữ liệu theo điểm yếu; mức tăng SFT phụ thuộc harness; phân bổ ngân sách; chỉ 4/26 nghiên cứu so cùng ngân sách; dự đoán độ khó không cần rollout |
| *Bổ sung qua vòng 1–2* | [π-Play 2604.14054](https://arxiv.org/abs/2604.14054) ✓, [2610.22512](https://arxiv.org/abs/2610.22512) ✓, [Reach or Solve 2609.19636](https://arxiv.org/abs/2609.19636) ✓, [SPG-Select 2611.18818](https://arxiv.org/abs/2611.18818) ✓, [TMin 2612.04874](https://arxiv.org/abs/2612.04874) ✓, [2610.25812](https://arxiv.org/abs/2610.25812) ✓ | Thông tin đặc quyền; tách Reach/Solve; chọn task không cập nhật trọng số; RL terminal rẻ; GRPO so với RFT trên cùng prompt |

Danh sách đầy đủ hơn (kèm các ID `?`) nằm trong mục "Công trình gần nhất" của từng idea.

## Gap và idea
- [gaps.md](gaps.md): đã qua 2 vòng kiểm tra đối kháng (2026-12-22, 2026-12-23).
- [related-work.md](related-work.md): danh mục đầy đủ khoảng 130 công trình, kèm trạng thái kiểm và idea liên quan.
- [verification-log.md](verification-log.md): quy trình 3 vòng, kết quả kiểm 83 nhận định, các bài đe dọa trực tiếp, điểm mù.

| # | Idea (sau khi thu hẹp) | Gap | Status | Điểm | Ghi chú |
|---|---|---|---|---|---|
| 07 | [Ablation cân bằng token ở SFT 4–9B: chọn parent theo lỗi learner, theo solver ngoài, hay ngẫu nhiên; ma trận hoán đổi learner × student](ideas/07-controlled-ablation-learner-guided-evolution.md) | T1, T8 | scoping | 3/5 | **Bài chính.** Nhận thêm 03 (2 ô "learner tự giải") và 08 (mục sổ chi phí + bộ lọc rẻ) |
| 06 | [Can thiệp vào môi trường để kiểm task có thật sự cần skill; hiệu chỉnh auditor LLM tĩnh bằng nhãn mức thực thi](ideas/06-verifier-skill-necessity-audit.md) | T6 | scoping | 3/5 | **Bài audit.** Gộp 05 vào. Rẻ, chủ yếu CPU; cần làm nhanh vì `envaudit` đang tiến tới |
| 01 | [SFT so với GRPO trên cùng tập start-state lấy từ quỹ đạo learner, tách theo loại state, phân rã Reach/Solve](ideas/01-start-state-rl-transfer.md) | T3 | scoping | 3/5 | Cần GPU cho RL; ReTerm là baseline |
| 02 | [Sweep có kiểm soát nhiễu cho 6 luật chọn task, dưới SFT và GRPO](ideas/02-learning-progress-parent-selection.md) | T7 | scoping | 3/5 | Có thể chạy chung hạ tầng với 07 và 01 |
| 05 | [Luật chọn parent có làm tăng biến thể TB 2.1 không; kiểm lại kết luận "trôi xa" của RST](ideas/05-structural-lineage-contamination-audit.md) | T4 | scoping | 2/5 | Thành một mục trong bài 06 |
| 03 | [Tách lợi ích của chọn task khỏi distillation](ideas/03-teacher-free-task-evolution.md) | T2 | scoping | 2/5 | Thành 2 ô trong 07 |
| 04 | [Nhiều generation: dấu ấn seed, vòng hở so với vòng kín, quên](ideas/04-long-horizon-task-evolution-dynamics.md) | T9 | scoping | 2/5 | Giai đoạn 2 của 07, chỉ làm nếu 07 dương |
| 08 | [Chi phí trên mỗi điểm](ideas/08-cost-per-point-construction-transfer.md) | T5 | dropped | 2/5 | Bỏ như idea riêng, thành một mục của 07 |

## Kế hoạch đề xuất (sau 2 vòng)
1. **Bài A, audit (06 + 05):** làm trước vì rẻ, phần lớn chỉ cần CPU và sandbox, và rủi ro bị scoop đang tăng. Đầu ra (danh sách task có lỗ hổng, task không cần skill) dùng lại được làm bộ lọc cho bài B. Venue: workshop, hoặc Findings nếu kết quả rõ.
2. **Bài B, ablation (07 + 03 + 08):** đóng góp chính. Kết quả null có đủ power vẫn đăng được (reproducibility track, TMLR, Findings).
3. **Tiếp theo, tùy kết quả B:** 02 (dùng chung hạ tầng), 01 (cần GPU cho RL), 04 (chỉ làm nếu B dương).
