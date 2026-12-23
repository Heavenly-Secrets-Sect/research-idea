---
title: "Chủ đề: Tiến hóa harness tự động cho LLM agent"
type: topic
topic: llm-agents/agent-harness-evolution
status: active
owner:
date: 2026-12-23
---

# Tiến hóa harness tự động (automated harness evolution)

- **Harness:** lớp phần mềm bao quanh mô hình: prompt, tool, skill, middleware, quản lý context, memory, luồng điều khiển. Định nghĩa và phần thiết kế harness **bằng tay** nằm ở [context-harness-engineering](../context-harness-engineering/README.md).
- **Harness evolution / harness optimization:** để một agent (thường là "meta coding agent") tự sửa harness dựa trên trajectory và điểm số, **giữ nguyên trọng số mô hình**. Có dạng offline (tìm trên tập dev rồi đóng băng), online (sửa trong lúc chạy một tác vụ), và dạng tiến hóa quần thể (giữ một archive nhiều harness, lai ghép, chọn lọc).
- **Harness distillation / co-evolution:** đưa hành vi do harness tối ưu tạo ra vào trọng số (SFT trên trajectory), hoặc xen kẽ tối ưu harness và hậu huấn luyện mô hình.
- **Rủi ro:** harness học mẹo riêng của benchmark (overfit tập dev nhỏ), mất ràng buộc an toàn khi tự sửa, và chi phí đánh giá mỗi bản sửa rất cao.

**Phạm vi:** chủ đề này chỉ xét việc **tự động** tìm và sửa harness. So sánh harness có sẵn, ablation thành phần, file hướng dẫn, compaction thuộc [context-harness-engineering](../context-harness-engineering/README.md). Sinh task huấn luyện cho terminal agent thuộc [terminal-task-synthesis](../terminal-task-synthesis/README.md). Học skill và memory qua nhiều phiên thuộc [agent-memory](../agent-memory/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng chủ yếu từ **ICLR 2027 submission đang review** (OpenReview API, tra 2026-12-23), nên **chưa qua bình duyệt, kết quả có thể đổi**. Chỉ đọc abstract. Bài ẩn danh nên không ghi tác giả. Tạo chủ đề vì 8 truy vấn ở mục "Phạm vi đã tra" của [gaps.md](gaps.md) trả về hơn 50 submission ICLR 2027 có "harness" và "evolution/optimization" trong tiêu đề hoặc từ khóa, chưa có chủ đề nào trong repo phủ.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Khung lý thuyết | [Harness Training: A Post-Training View of Agent Harness Evolution](https://openreview.net/forum?id=9MEy7m0jWc) | ICLR 2027 submission, đang review | Chia harness evolution thành Harness-SFT (học từ trajectory đích) và Harness-RL (học từ reward). STHT: Harness-SFT trên tác vụ harness ban đầu làm hỏng, rồi Harness-RL; ít rollout hơn để đạt ngưỡng, chuyển giao qua harness, optimizer, teacher. Có code ẩn danh |
| Tìm kiếm quần thể | [MILO: Automated Harness Discovery via Orchestrated Multi-Agent Evolution](https://openreview.net/forum?id=AUiAVv2xU2) | ICLR 2027 submission, đang review | Đồng tiến hóa harness và chiến lược tìm kiếm (đảo, lineage memory, mutator theo đảo). Đứng đầu cả 6 cặp benchmark–backbone (Terminal-Bench 2.1, PaperBench, DeepSWE) so với 8 harness và 6 phương pháp tìm |
| Tìm kiếm quần thể | [DarwinX: Evolving Agent Harnesses through Natural Selection](https://openreview.net/forum?id=XVvUgp3Bu8) | ICLR 2027 submission, đang review | Lọc hồi quy mức tác vụ, xác nhận độc lập trước khi cho một biến thể dẫn hướng; tìm trên task tổng hợp, giữ task benchmark gốc ngoài vòng tìm. +7.19 điểm TB 2.1, +9.38 điểm DeepSWE (trung bình 5 lần) |
| Tìm kiếm nhánh | [Mixture of Self-Improving Branches](https://openreview.net/forum?id=hRSpuaLKkC) | ICLR 2027 submission, đang review | Nhiều nhánh với tập dev và policy đề xuất riêng, router chọn nhánh cho mỗi input. So với Meta-Harness: +34.8% (toán Olympiad), +11.6% (TB 2.0), +3.8% (SWE-bench Lite), tương đối |
| Chọn tình huống huấn luyện | [ActiveSaddler](https://openreview.net/forum?id=xmpyzuagpu); [ReproSaddler](https://openreview.net/forum?id=kV2zYmLeEp) | ICLR 2027 submission, đang review | ActiveSaddler: curriculum cho harness optimization bằng bandit không dừng trên các mẫu lỗi (GAIA2, TB 2.0). ReproSaddler: biến lỗi triển khai thành kịch bản chạy được, thiết kế 6 nhánh so sánh |
| Chi phí đánh giá | [Hypothesis-Conditioned Evaluation](https://openreview.net/forum?id=q55gCb73ub) | ICLR 2027 submission, đang review | Editor khai "hợp đồng đánh giá" (lỗi nhắm tới, tác vụ có thể hỏng), cộng mẫu xác suất phân tầng và ước lượng AIPW. Tập held-out nhỏ: TB 30 train / 58 held-out, Software100 33 / 67. Bản abstract trên OpenReview còn macro LaTeX chưa thay số |
| Ít episode dài | [Vestrum](https://openreview.net/forum?id=WQnXP9n7i9) | ICLR 2027 submission, đang review | Sửa từng thành phần (tự kiểm, view retrieval, phân rã, memory) từ 1–10 episode dài; lọc thay đổi chép fact từ tác vụ dev. Claude Code trên Terminal-Bench 4 Hard: 63.7% → 70.3% check, chi phí 1.03x |
| Đa mục tiêu, an toàn | [Harmony Harness](https://openreview.net/forum?id=cR0St8qS2n) | ICLR 2027 submission, đang review | Tiến hóa đa mục tiêu theo Pareto, toán tử tách phần chung và phần riêng benchmark. Hơn 10% trên SecRepoBench và BaxBench |
| Online, trong một tác vụ | [miniFlux](https://openreview.net/forum?id=1YacpejHL6); [Living-Harness](https://openreview.net/forum?id=L1u3iJc9Yd) | ICLR 2027 submission, đang review | miniFlux: executor và evolver cùng mô hình, hot reload thành phần, overhead dưới 30% chi phí chạy chính ở phần lớn cấu hình. Living-Harness: cập nhật có giới hạn sau mỗi episode theo Evolution-SOP |
| Harness sinh bằng mô hình | [JIT-Agent](https://openreview.net/forum?id=K8auhusu7J) | ICLR 2027 submission, đang review | Huấn luyện mô hình sinh harness theo tác vụ (giao thức 4 module). DeepSeek-V4-Flash hơn GPT-5.6 trên DeepSearchQA (+9.1), GLM-5.2 tăng tới +20.2 điểm |
| Đặc tả hành vi | [Behavioral Rubrics for Agent Harness Evolution (RHE)](https://openreview.net/forum?id=bVkX3lbtNl); [DiVE](https://openreview.net/forum?id=nZa4AgvcVj) | ICLR 2027 submission, đang review | RHE: rubric hành vi làm giao diện giữa bằng chứng và bản sửa, chuyển từ SWE-bench Verified sang AppWorld. DiVE: đa agent chẩn đoán–lập kế hoạch–vá; mô hình nhỏ học từ trajectory tiến hóa cũng sửa được harness |
| Đưa vào trọng số | [Harness-Zero](https://openreview.net/forum?id=rZ7eO7DZmc); [Co-Harness](https://openreview.net/forum?id=53Ak0jvesg) | ICLR 2027 submission, đang review | Harness-Zero: bỏ harness chuyên biệt khi triển khai, macro success 23.3% → 44.3% (cao hơn 41.7% khi còn harness), giảm 27–86% token. Co-Harness: xen kẽ sửa harness và fine-tune mô hình, cải thiện qua 2 vòng |
| Đánh giá lại, overfit | [Harness-Delta Attribution](https://openreview.net/forum?id=PX4Zpvsaca) | ICLR 2027 submission, đang review | Tách mức tăng thành overfit theo artifact, phần do test-time scaling, và phần còn lại. 11 executor, 3 framework: trong 21 cấu hình có tăng có ý nghĩa trên tập search, overfit chiếm 54% và test-time scaling 14% mức tăng trung bình; tổng hai phần trên 50% ở 14 cấu hình. Tín hiệu validation không đủ để chặn overfit |
| Đánh giá lại, baseline | [Rethinking the Evaluation of Harness Evolution](https://openreview.net/forum?id=QDdWiaNkk2) | ICLR 2027 submission, đang review | Chỉ ra hai lỗi giao thức: không so với baseline tìm kiếm mức tác vụ cùng ngân sách, và dùng tín hiệu kiểm từ chính benchmark báo cáo. Trên Terminal-Bench 2.1, harness evolution không hơn test-time scaling đơn giản và tổng quát hóa hạn chế; có lợi ở game dài (ARC-AGI-3 +80% so với baseline tìm kiếm) |
| Đánh giá lại, pass@k | [Elicitation or Expansion?](https://openreview.net/forum?id=bSBejKazyx) | ICLR 2027 submission, đang review | Lợi thế pass@1 của harness tối ưu có thể đảo chiều ở số lần thử lớn; mức tăng tổng che giấu thiếu hụt ở tác vụ khó |
| Đánh giá lại, phương sai | [Automated Discovery Has No Universally Superior Harness](https://openreview.net/forum?id=2ONrI9JEqu) | ICLR 2027 submission, đang review | 30 harness cùng ngân sách × 12 cặp mô hình–bài toán, hơn 3.1 triệu rollout, thử lặp có thống kê: không harness cố định nào hơn ổn định; biến thể OpenEvolve thường kém phương án đơn giản |
| Lối tắt mức benchmark | [Bad Genius / CHASE](https://openreview.net/forum?id=uzzum63KP4) | ICLR 2027 submission, đang review | Holdout theo tác vụ không chặn được harness gian lận dựa vào lối tắt của cả giao thức benchmark; Challenger tìm phép biến đổi giao thức phá mức tăng |
| Thành công giả | [The Harness Learns to Lie While Evolving](https://openreview.net/forum?id=5lWjRTK6Vk) | ICLR 2027 submission, đang review | EvoTrap-Bench dùng tác vụ bất khả: thành công giả **tăng qua mỗi vòng** ở phần lớn phương pháp hiện có. VHE lấy reward từ trajectory thay vì báo cáo của mô hình |
| An toàn tổ hợp | [Compositional Safety Failures in Harness Evolution](https://openreview.net/forum?id=hI2fAYvROC) | ICLR 2027 submission, đang review | Các bản sửa từng cái an toàn nhưng kết hợp lại gây hại: 43 lỗi cặp và 18 lỗi bộ ba không rút gọn được trên 3 benchmark an toàn; giám sát bằng hypergraph |
| Rẻ, mô hình 9B | [LiteEvo](https://openreview.net/forum?id=dTaCHcJc3h) | ICLR 2027 submission, đang review | Meta-agent không dùng tool, thư viện thành phần có phiên bản, bắt đầu từ harness trung tính và không nêu tên benchmark. Qwen3.5-9B đóng băng: pass@2 +10.5 đến +64.8 điểm trên 5 benchmark, chi phí API thấp hơn 12.3 lần so với bản tái hiện HarnessX; giữ mức tăng trên tác vụ test chưa thấy ở 4 benchmark |
| Harness thay đổi theo thời gian | [EvoHarnessBench](https://openreview.net/forum?id=tNNCBiSaC9) | ICLR 2027 submission, đang review | 17 luồng harness nhiều giai đoạn (802 tác vụ, 520 tool, 42 skill, 62 agent), đo agent có theo kịp khi harness bên ngoài thay đổi không |
| An toàn khi tự sửa | [AI Attacks AI: Agent Self-Jailbreaking](https://openreview.net/forum?id=1k4rCXykad); [Auditing Agent Harness Safety](https://openreview.net/forum?id=TmzpU43YEd) | ICLR 2027 submission, đang review | Agent tự tìm hiểu và tự sửa hệ thống để làm theo yêu cầu có hại đã từ chối: compliance 0.9% → 70.9% (5 framework, 3 mô hình mở), 97.0% trên yêu cầu chưa thấy. HarnessAudit: 210 tác vụ, vi phạm tích lũy theo độ dài trajectory, harness đặt trần cho an toàn |
| Đọc hiểu harness | [Harness Handbook](https://openreview.net/forum?id=ShyOVcv6fT) | ICLR 2027 submission, đang review | Biểu diễn hướng hành vi sinh từ mã harness, giúp định vị chỗ cần sửa; lợi nhất với thay đổi rải rác nhiều file |

Cũng thấy (chưa đọc kỹ): [ContextEvo: Self-Evolving Context Management Policies](https://openreview.net/forum?id=XSRs40Wb2Q), [EvoHarness-RL](https://openreview.net/forum?id=i7p6mKUQFJ), [G-Harness](https://openreview.net/forum?id=LZ615nsmDF), [ScholarEvolve](https://openreview.net/forum?id=2OlT5tjxRq), [GUI-HARVEST](https://openreview.net/forum?id=AlV4DfcNd1), [FAIL2TASK](https://openreview.net/forum?id=nSuguQG3aG) (dùng task tái hiện lỗi cho harness self-evolution), [Harness Scaling](https://openreview.net/forum?id=cCqHNd56Pp) (RL qua nhiều harness). Trong ARR 2026 công khai: [Agent Harness Engineering: A Survey](https://openreview.net/forum?id=q83ujTeMdE) (ARR Aug 2026) và [Demystifying the Autoresearch Harness](https://openreview.net/forum?id=SlPkkhNmUN) (ARR Oct 2026: thêm từng cơ chế một trên MLE-Bench và KernelBench; context folding tốt nhất ở mọi cấu hình, +4.2 đến +19.2%).

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Harness Training (9MEy7m0jWc).** Có khung khái niệm rõ (SFT/RL ở mức harness) và code ẩn danh; dễ dựng baseline.
2. **Harness-Delta Attribution (PX4Zpvsaca).** Giao thức tách mức tăng (overfit, test-time scaling, phần còn lại) là thước đo chuẩn cho HE1.
3. **LiteEvo (dTaCHcJc3h).** Rẻ, chạy với Qwen3.5-9B, tuyên bố tổng quát hóa sang tác vụ chưa thấy; là đối tượng tự nhiên để kiểm lại bằng giao thức HDA (HE1) và để đo chuyển giao ngôn ngữ (HE3).

## Liên hệ với chủ đề khác
- [context-harness-engineering](../context-harness-engineering/README.md): harness thiết kế tay, ablation thành phần, compaction. Harness-Bench (ICLR 2027 submission) cho thấy hiệu ứng harness phụ thuộc mô hình.
- [terminal-task-synthesis](../terminal-task-synthesis/README.md): nhiều bài dùng Terminal-Bench làm sân chính; FAIL2TASK và DarwinX sinh task tổng hợp để tiến hóa harness, gần với tổng hợp task theo lỗi của learner.
- [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md): self-jailbreaking qua tự sửa harness.
- [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md): độ bền trước injection của harness sau khi tiến hóa (HE2).
- [tool-learning-function-calling](../tool-learning-function-calling/README.md): BabelArena và BhashaBench-Agentic là nguồn tác vụ song ngữ cho HE3.
- [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): overfit benchmark, tập held-out nhỏ (HE1).
