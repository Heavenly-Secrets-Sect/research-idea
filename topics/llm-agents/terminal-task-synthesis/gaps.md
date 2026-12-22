---
title: Gap của tổng hợp task cho terminal agent
type: gap-analysis
topic: llm-agents/terminal-task-synthesis
status: draft
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
---

# Gap: tổng hợp task cho terminal agent (xuất phát từ RTE)

**Phạm vi đã tra (2026-12-22):** đọc toàn văn RTE (PDF v2). 4 subagent tra web (search standard và extended, trang abs/HTML của arXiv, arXiv API), mỗi agent phụ trách một nhóm gap. Phần lớn các bài liên quan mới chỉ đọc abstract hoặc HTML từng phần. ID đánh dấu `?` trong [README](README.md) chưa được mở trang abs. Mọi gap "còn mở" cần tra lại ở bước `scoping`, vì lĩnh vực này ra bài hằng tuần.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| RL (GRPO/PPO) trên task terminal tổng hợp có verifier | Đã lấp | TMax 2606.23321, SETA 2607.10891, Envs-FORGE 2608.14312, T1 2609.11042, RST 2608.05466, TraceGym 2612.23755 |
| RL bắt đầu từ trạng thái lỗi của chính learner | Lấp một phần | ReTerm 2610.18484 (fork từ failure state, Qwen3.5-9B) |
| Reverse/start-state curriculum cho LLM agent | Lấp một phần (ngoài terminal) | 2611.24697, 2610.19349, 2605.05112 (ALFWorld, WebShop, BFCL, AppWorld) |
| Sinh task từ lỗi của learner | Lấp một phần | TraceGym 2612.23755 (có 4B, OOD, có báo H200-hour), SENTINEL 2606.12908 (τ-bench) |
| Có teacher so với self-play chỉ có student | Lấp một phần | SWE-growth 2611.23876 (task chèn bug) |
| Decontamination bằng n-gram/shingle | Đã lấp, nhưng có bằng chứng bỏ sót | TMax, Nemotron-Terminal 2602.21193, CalibForge 2608.06352 (phụ lục D, đã gỡ 405 task) |
| Audit verifier bằng mutation (nói chung) | Lấp một phần | VerifierBench 2610.28679, 2606.16062, Signed RL Envs 2611.39532 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **T1** | **Không có ablation thành phần và baseline cân bằng dữ liệu.** Không biết lợi ích đến từ skill grafting, state grafting, cách chọn parent theo learner hay chỉ từ thêm dữ liệu (Gen 2 thêm khoảng 2.300 trajectory, Table 6) | RTE không có ablation. RST so cân bằng token giữa các bộ dữ liệu, nhưng không so đệ quy với một vòng | [07](ideas/07-controlled-ablation-learner-guided-evolution.md) |
| **T2** | **Lẫn với distillation từ teacher.** Solver μ cố định và không nêu tên. Điều kiện "solver pass ít nhất 1 lần" chặn learner ở mức của teacher | SWE-growth đã so có và không có teacher, nhưng không có đối chứng "task ngẫu nhiên + cùng teacher", và chưa ai dùng metadata dựng task làm gợi ý đặc quyền | [03](ideas/03-teacher-free-task-evolution.md) |
| **T3** | **Chỉ dùng SFT.** Child state-grafted chưa được dùng làm start-state cho RL, chưa đo transfer gap từ trạng thái giữa về E₀ | Có RL terminal và có fork-from-failure, nhưng chưa ai so SFT với RL trên cùng tập child, tách theo loại child | [01](ideas/01-start-state-rl-transfer.md) |
| **T4** | **Contamination với Terminal-Bench chưa được kiểm.** Seed (TerminalWorld, Terminal-Lego) cùng domain với TB 2.1 | n-gram bỏ sót biến thể (CalibForge phụ lục D; marin issue #10832). Chưa ai so khớp theo artifact môi trường/verifier hay theo độ sâu phả hệ | [05](ideas/05-structural-lineage-contamination-audit.md) |
| **T5** | **Chi phí.** Input token gấp khoảng 21 lần (222.0k so với 10.6k mỗi case, Table 8). Không báo GPU-hours | Các bài báo chi phí theo mẫu số khác nhau. Chưa ai tính chi phí trên mỗi điểm tăng ở cùng ngân sách | [08](ideas/08-cost-per-point-construction-transfer.md) |
| **T6** | **Chất lượng verifier và tính cần thiết của skill.** Table 7 chỉ có 8 task mỗi phương pháp. Table 9: strict 25.0%, "Realized in env" 47.5% (TMax 67.3%), CI chứa 0 | Chưa ai đo FP/FN của verifier trên toàn corpus task terminal, hay kiểm skill bằng cách can thiệp vào môi trường | [06](ideas/06-verifier-skill-necessity-audit.md) |
| **T7** | **Luật chọn parent p̂ < 1/2 là heuristic cố định.** Không có phân tích độ nhạy. §3.2 và Eq. 2 định nghĩa p̂ không giống nhau | Learning progress mới dùng ở ALFWorld (PACE, MAGELLAN), chưa dùng để chọn parent khi sinh task | [02](ideas/02-learning-progress-parent-selection.md) |
| **T8** | **Một benchmark, một base model, một scaffold.** Chưa có kết quả ở mô hình nhỏ dùng dữ liệu kiểu RTE | TraceGym, TMax, ReTerm có kết quả 4–9B, nhưng không dùng phương pháp RTE | [07](ideas/07-controlled-ablation-learner-guided-evolution.md), [08](ideas/08-cost-per-point-construction-transfer.md) |
| **T9** | **Chỉ 2 generation.** Chưa đo ảnh hưởng của seed, sụp đổ đa dạng, bão hòa, quên kỹ năng ngoài terminal | Các bài về stall và collapse của self-play năm 2026 làm trên math, Lean, code thi đấu, chưa làm trên tổng hợp task terminal | [04](ideas/04-long-horizon-task-evolution-dynamics.md) |

## C. Ghi chú phản biện về số liệu của RTE
- Construction success 73.0% so với 54.9% (Table 8) đến hoàn toàn từ 85 seed mà bản tái hiện Nemotron không build được. Trên 201 seed còn lại, RTE đạt 75.0%, thấp hơn mức 78.1% của bản tái hiện (App. F.1).
- Tính trên mỗi task dựng *thành công*, input token khoảng 304k cho RTE và khoảng 19k cho Nemotron. Đây là phép chia của nhóm (222.0k/0.730 và 10.6k/0.549), không có trong paper.
