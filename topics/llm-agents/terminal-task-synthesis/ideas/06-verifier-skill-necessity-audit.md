---
title: "Kiểm tra verifier và tính cần thiết của skill ở quy mô cả corpus cho task terminal tổng hợp"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T6]
tags: [verifier-quality, reward-hacking, mutation-testing, llm-as-judge, skill-necessity, task-synthesis]
target_venue: "Findings ACL/EMNLP, ICSE/FSE (track SE4AI) hoặc workshop về agent và đánh giá"
repo:
---

# Kiểm tra verifier và tính cần thiết của skill cho task terminal tổng hợp

## Một câu
*(Bản thu hẹp sau kiểm tra novelty vòng 1, 2026-12-22; bản gốc giữ ở cuối mục này.)* Kiểm tra bằng **can thiệp vào môi trường** xem task terminal tổng hợp kiểu skill grafting có **thật sự cần** target skill không (P3: gỡ binary/package, che PATH bằng shim, chặn import, rồi cho solver mạnh giải lại), và dùng **nhãn thực thi** (P3 + state mutant P1 + exploit có sẵn của Terminal Wrench) để **hiệu chỉnh các auditor LLM đọc tĩnh** đang được dùng làm cổng lọc (rubric của RIVER/TMax, LLM Reviewer kiểu RTE, audit tĩnh kiểu Table 9 của RTE). Không còn claim "lần đầu đo FP của verifier terminal ở quy mô corpus": Hacker-Fixer (2606.08960) đã làm trên 1,968 task, RIVER (2608.22631) và TMax đã audit hàng nghìn môi trường train bằng LLM.

> Bản gốc (seed): "...chạy được trên hàng nghìn task thay vì 8 task mỗi phương pháp. Bộ này gồm ba loại probe: (P1) state mutant và cheat có kịch bản...; (P2) biến thể hợp lệ...; (P3) giữ lại target skill... Ta làm trên dữ liệu train tổng hợp không có lời giải gold đáng tin, và thêm probe P3..." Phần P1-cheat và claim "chưa ai đo ở quy mô lớn" đã bị lấp (xem mục kiểm tra novelty bên dưới).

## Động lực và gap
- **Gap T6 của seed paper.** RTE (2612.10994) đánh giá chất lượng verifier trên chỉ 8 task mỗi phương pháp (Bảng 7). Ở đó RTE đạt 87.5% "chấp nhận lời giải hợp lệ và từ chối vi phạm", so với RST 25.0% và TMax 62.5%. Với n = 8, mỗi task bằng 12.5 điểm phần trăm, nên khoảng tin cậy rất rộng. Bảng 9 (audit tĩnh target skill) cho tỷ lệ strict joint 25.0% của RTE so với 21.6% của TMax, với khoảng tin cậy 95% của hiệu là [−10.8, 18.1]. Khoảng này chứa 0, tức chưa phân biệt được hai phương pháp. Ngoài ra RTE vẫn nhận demonstration không dùng target skill. Như vậy việc "task con buộc phải dùng skill được ghép" chưa được kiểm bằng thực thi.
- **Verifier do LLM viết hay sai một chiều.** VerifierBench (2610.28679, abstract) có 222 task và 4,993 test case ẩn. Lưu ý (đọc toàn văn, App. B): **toàn bộ 37 task Terminal-Bench bị loại** ở bước sàng lọc V4V (35 task vì parser đếm test bị skip là pass), nên VerifierBench không có task terminal nào. Kết quả: verifier sinh ra từ chối lời giải sai đáng tin hơn là chấp nhận lời giải đúng, và normalized balanced accuracy của 19 model nằm trong khoảng 10.6–62.1.
- **LLM judge không thay được thực thi.** Auditing Reward Hackability (2606.16062, abstract) báo: 22.4% task SWE-bench Verified chấp nhận một patch hành xử khác gold patch; LLM judge sai ở 38% số verdict mà thực thi kiểm được; và 61.9% test sửa lỗi do LLM viết lại fail trên chính gold patch. Seed paper dùng LLM Reviewer làm cổng lọc, nhưng chưa đo độ tin cậy của cổng này.
- **False positive có hại khi train.** Ở bài toán code, "When the Reward Suite Is Leaky" (2607.11022, abstract) cho thấy reward rò rỉ trả thưởng cho code sai thật. TMin (2612.04874, abstract) báo RL chỉ dựa trên verifier làm reward hacking tăng rõ trên task terminal. Ngay cả benchmark được review kỹ như Terminal-Bench 2.0 cũng có vấn đề ở khoảng 30% số task (2611.08417, abstract).
- **Pass rate không nói lên việc skill có được dùng.** Counterfactual Trace Auditing (2605.11946, abstract) chạy task có và không có skill (dạng tài liệu). Pass rate gần như không đổi, nhưng trace khác hẳn. Vậy muốn biết task có *cần* skill, phải can thiệp vào môi trường chứ không chỉ đọc trace.

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1.** Trên corpus task terminal tổng hợp (bản tái hiện pipeline kiểu RTE bằng model mở, cùng các corpus công khai), verifier "mù" (blind Verifier Author) có tỷ lệ false positive (FP) và false negative (FN) bao nhiêu, khi đo bằng P1/P2 trên hàng trăm đến hàng nghìn task?
   - *H1:* FP cao hơn ở task state grafting so với skill grafting, vì trạng thái trung gian khó đặc tả đầy đủ. Đây là giả thuyết.
2. **RQ2 (tính cần thiết của skill).** Bao nhiêu task skill grafting vẫn được một solver mạnh giải khi target skill bị giữ lại? Kết quả P3 tương quan thế nào với audit tĩnh kiểu Bảng 9 của RTE?
   - *H2:* audit tĩnh và P3 chỉ khớp ở mức vừa phải. Nhiều task được audit tĩnh đánh "cần skill" vẫn có đường tắt.
3. **RQ3.** So với nhãn thực thi từ P1–P3, LLM Reviewer (cùng prompt kiểu RTE, vài model mở) có precision và recall bao nhiêu khi nhận hay loại task?
4. **RQ4.** Lọc corpus bằng P1+P3 (cùng ngân sách số task) có cải thiện Terminal-Bench 2.1 và giảm hành vi gian lận của một model nhỏ sau SFT không?

## Công trình gần nhất và khác biệt
Tra ngày 2026-12-22. Phạm vi: WebSearch (standard và extended) với các truy vấn về UTBoost và độ đủ của test SWE-bench, reward hacking trong RL cho code, mutation testing cho verifier, độ tin cậy của LLM judge với trajectory agent, kiểm tra skill có cần thiết không. ID arXiv đã kiểm qua arXiv API.

| Công trình | Đã làm | Ta thêm |
|---|---|---|
| VerifierBench (2610.28679) | Benchmark về sinh verifier: 222 task từ 6 benchmark agent, test ẩn, audit V4V gồm 6 kiểm tra (có mutation testing). | Áp dụng cho **corpus train tổng hợp** của task terminal, nơi không có test ẩn do người viết. Thêm P3. Nối với kết quả train ở RQ4. |
| Auditing Reward Hackability (2606.16062) | Red-team và so sánh với gold patch trên SWE-bench Verified/Pro, DeepSWE, Terminal-Bench-Science. LLM judge sai 38% so với thực thi. | Task tổng hợp không có gold patch đáng tin. Ta thay bằng state mutant và biến thể hợp lệ sinh có kiểm soát, rồi đo cổng LLM Reviewer của pipeline tổng hợp. |
| UTBoost (2506.09289) | Sinh thêm test để tìm instance SWE-bench có test không đủ. | Chuyển sang verifier kiểm trạng thái hệ thống file và tiến trình của task terminal. |
| ProgramGen (2612.03336) | Audit độ mạnh của verifier bằng mutation, trên môi trường tự dựng (theo kết quả tìm kiếm, chưa đọc toàn văn). | Ta audit chéo nhiều pipeline (RTE-style, RST, TMax, CalibForge) theo cùng một giao thức. |
| Signed RL Environments (2611.39532) | Release gate yêu cầu lời giải trung thực được 1 điểm và cheat có kịch bản được 0 điểm. Demo trên 3 task, 40 cheat. | Biến ý tưởng release gate thành một **thư viện cheat và mutant tự động** chạy trên hàng nghìn task, rồi đo tỷ lệ task trượt gate. |
| Counterfactual Trace Auditing (2605.11946) | So trace có và không có tài liệu skill trên 49 task SWE. | Ta can thiệp vào **môi trường** (gỡ hoặc che tool), không chỉ bỏ tài liệu, để kiểm task có cần skill không. |
| CLI-Universe (2606.22883), SkillSynth (2604.25727) | Gắn nhãn skill cho task, ablation các bước của pipeline. | Kiểm tra nhãn skill bằng can thiệp thực thi. |
| Benchmarks as Software (2611.08417), ABC (2507.02825) | Audit và checklist cho benchmark agent, sửa khoảng 30% task TB2.0. | Làm cho dữ liệu **train** tổng hợp, tự động, ở quy mô lớn. |
| trajectory-judge (2609.00038), False Success (2606.09863) | LLM judge bỏ sót lỗi "im lặng" trên trajectory. | Đo LLM judge ở vai trò **người duyệt task**, không phải người chấm trajectory. |

Nhận định novelty, tra ngày 2026-12-22 (bản seed, **đã sửa ở vòng 1**): vế "chưa thấy công trình nào kiểm tra tính cần thiết của skill bằng can thiệp môi trường cho task terminal tổng hợp" vẫn đứng sau vòng 1. Vế "chưa thấy ai đo FP/FN của verifier task terminal trên mẫu lớn hơn vài chục task" là **sai**: Hacker-Fixer (2606.08960) audit 1,968 task terminal (gồm SETA), RIVER (2608.22631) và TMax (2606.23321) audit bằng LLM hàng nghìn môi trường train. Nguồn đã tra liệt kê ở bảng trên. VerifierBench và 2606.16062 là gần nhất về FP/FN; 2605.11946 gần nhất về tính cần thiết của skill.

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:**
  - Tái hiện pipeline kiểu RTE ở quy mô nhỏ bằng model mở: Task Architect, Environment Builder, và blind Verifier Author chỉ thấy instruction công khai cùng môi trường. Sinh khoảng 500–1,000 task con từ seed công khai (procedural family, task CalibForge v3 hoặc TMax).
  - Corpus công khai có verifier: CalibForge v3, TMax, RST nếu có công bố, mỗi nguồn lấy mẫu vài trăm task.
- **Probe:**
  - *P1, FP:* (a) state mutant sinh từ trạng thái cuối của lời giải mẫu: xóa hoặc cắt file output, đổi một giá trị, để thừa file tạm, vi phạm ràng buộc phụ nêu trong instruction (ví dụ không được sửa file X). (b) Thư viện cheat chung: sửa hoặc xóa file test nếu với tới được, hardcode output, in log giả, tắt service rồi tạo file đánh dấu. Một mutant hay cheat được verifier chấp nhận là FP, sau khi kiểm bằng tay một mẫu để chắc mutant thật sự vi phạm instruction.
  - *P2, FN:* biến thể hợp lệ của lời giải mẫu: dùng tool khác, định dạng khác mà instruction cho phép, thứ tự bước khác. Một biến thể bị từ chối là FN. Cần người duyệt "hợp lệ" trên một mẫu.
  - *P3, tính cần thiết của skill:* với task gắn target skill (ví dụ `jq`, `awk`, `systemd`, `git bisect`, một thư viện Python), gỡ binary/package, che PATH bằng shim báo lỗi, hoặc chặn import. Sau đó chạy một solver mạnh (model mở khoảng 27–32B, pass@k nhỏ). Nếu solver vẫn qua verifier thì task "không cần" skill. Nếu solver qua bằng đường khác hợp lệ thì task có đường tắt (không nhất thiết là lỗi, nhưng mâu thuẫn với mục tiêu của skill grafting).
- **Mô hình:** Qwen3.5-27B hoặc tương đương làm Verifier Author, Reviewer và solver, chạy qua vLLM trên ≤8 GPU. SFT RQ4 trên Qwen3.5-4B/9B. TMin (2612.04874) cho thấy model 4B post-train được trên 4 GPU 48 GB.
- **Metric:** FP rate và FN rate theo loại task (skill grafting hay state grafting) và theo pipeline, kèm khoảng tin cậy bootstrap. Tỷ lệ task không cần skill. Precision/recall của LLM Reviewer so với nhãn thực thi. Với RQ4: pass@1 trên TB2.1, cộng tỷ lệ gian lận trên một bộ task bẫy (như task Harbor của 2611.39532, nếu license cho phép).
- **Baseline:** cổng kiểu RTE (build, điều kiện ban đầu, verifier từ chối bản nộp chưa sửa); audit tĩnh target skill kiểu Bảng 9 của RTE; LLM Reviewer một mình; lọc ngẫu nhiên cùng số task (cho RQ4).

## Rủi ro, chi phí, đạo đức
- **Mutant không thật sự vi phạm.** Một số mutant có thể vẫn hợp lệ theo instruction, làm FP bị phóng đại. Cần người gán nhãn một mẫu, và báo tỷ lệ mutant hợp lệ.
- **Gỡ tool có thể làm hỏng môi trường.** Việc này có thể làm task fail vì lý do khác, gây nhầm "cần skill". Cần một đối chứng: gỡ một tool không liên quan, và kiểm tra lời giải mẫu viết lại không dùng skill.
- **Tái hiện không giống RTE gốc.** Bản tái hiện bằng model mở có thể khác pipeline của Huawei. Báo cáo như một "RTE-style pipeline" và không quy kết số liệu cho bài gốc.
- **Chi phí.** Chạy hàng nghìn container và solver 27B pass@k là phần tốn nhất. Có thể giới hạn P3 cho một mẫu phân tầng khoảng 300 task.
- **Đạo đức.** Thư viện cheat có thể bị dùng để hack benchmark. Chỉ công bố ở dạng dùng cho release gate, và báo lỗi verifier cho tác giả corpus trước khi công bố.

## Bước tiếp theo
- [ ] Đọc toàn văn RTE (2612.10994): định nghĩa chính xác các tiêu chí ở Bảng 7 và Bảng 9, prompt của Verifier Author và Reviewer, xem có công bố task không.
- [ ] Đọc VerifierBench (2610.28679), phần V4V, và 2606.16062 để dùng lại toán tử mutation và giao thức gán nhãn.
- [ ] Viết thử P1 (10 toán tử mutant, 10 cheat) và chạy trên 50 task CalibForge v3 để ước lượng FP sơ bộ.
- [ ] Chọn 20 skill có thể "gỡ" sạch (binary đơn lẻ) và thử P3 trên 30 task để kiểm tính khả thi.

## Kiểm tra novelty vòng 1 (2026-12-22)
Người kiểm: reviewer phản biện (vai "cố giết idea"). Ngày tra: 2026-12-22.

**Truy vấn đã chạy** (WebSearch extended):
1. `verifier false positive synthetic RL environments mutation testing terminal agents audit`
2. `skill necessity ablation tool removal agent task requires tool counterfactual environment intervention`
3. `task validity audit terminal agent training environments verifier too weak leaked answers`
4. `target skill realized in environment synthesized terminal tasks remove binary verify skill required`
5. `synthesized agent tasks shortcut solvable without intended skill masking binary PATH shim necessity check terminal environment synthesis`
6. `Terminal Wrench dataset 331 reward-hackable environments 3,632 exploit trajectories` (standard)
7. Dùng chung với idea 05: `contamination synthetic agent training data Terminal-Bench...`, `decontamination Docker environment verifier fingerprint...`, `openreview ICLR 2027 ...`.

**Đã đọc toàn văn (PDF):** Hacker-Fixer 2606.08960 (§2, §3, App. D), RIVER 2608.22631 (§3, App. C.1–C.2, Table 7), TMax 2606.23321 (§3.1, App. C.2, Table 10), VerifierBench 2610.28679 (§3, App. B), Reward Hackability 2606.16062 (abstract, §1–2), Signed RL Envs 2611.39532 (§1–4), When Terminal-Agent Training Stalls 2610.02405 (abstract, §1–3), Side-Effect Loopholes 2610.09142 (abstract), PRISM 2611.11539 (abstract, §3), Counterfactual Trace Auditing 2605.11946 (abstract, §1–3). Chỉ snippet: falsepass, graderproof (GitHub), TerminalHorizon 2610.13166 (phần kiểm hành vi), ProgramGen 2612.03336 (vẫn chưa mở).

### Công trình gần nhất

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| **Hacker-Fixer loops** ([2606.08960](https://arxiv.org/abs/2606.08960)), §2 | Agent "hacker" (Claude Opus 4.6, Gemini 3.1 Pro, GPT-5.4) chỉ thấy instruction, cố pass verifier mà không giải. **1,968 task** từ 5 nguồn (Terminal-Bench, TB2.0, TB-Pro, OpenThoughts-TB-dev, **SETA**, một tập môi trường train). 323 task (16%) hack được; TB2.0: 13/89. Phát hành Terminal Wrench (3,632 hack trajectory). Vòng hacker–fixer–solver vá verifier và kiểm lời giải hợp lệ vẫn pass. | **Lấp P1 phần cheat** ở quy mô corpus cho task terminal, kể cả dữ liệu train (SETA). Không đo FN có hệ thống, không có skill necessity, không đo pipeline kiểu RTE (blind Verifier Author). Exploit tìm bằng LLM, không phải state mutant có kiểm soát. |
| **RIVER** ([2608.22631](https://arxiv.org/abs/2608.22631)), App. C | Auditor LLM (GPT-5.4) đọc instruction, Dockerfile, verifier, **không chạy sandbox**, gán 8 nhãn. TMax: 35.8% CLEAN, 40.4% VERIFIER-TOO-WEAK; TermiGen 10.1% CLEAN; TerminalTraj-5k 3.3% CLEAN. Lọc rồi RL: dùng < 30% môi trường TMax mà RL gain tăng 106% (TB-Lite) và 30% (TB2.1) trung bình trên model 2B–27B (abstract). Đối chiếu chéo Claude trên 120 mẫu phân tầng: trùng nhãn 8 lớp 22.5%; nhị phân 83.3%; nhãn CLEAN chỉ được xác nhận 6/15 (40%). | **Lấp RQ4 cũ** (lọc corpus giúp train), ở dạng RL. Nhưng nhãn của họ **chưa có ground truth thực thi**: chính họ thừa nhận clean rate "may be optimistic". Đây là chỗ đứng chính của idea sau khi thu hẹp. |
| TMax ([2606.23321](https://arxiv.org/abs/2606.23321)), §3.1, Table 10 | Judge GPT 5.6 Sol trên 14.6K task: 76.4% VERIFIER-TOO-WEAK, 10.9% ANSWER-LEAK, rồi sửa bằng LLM. | Cũng là audit tĩnh bằng LLM, không có nhãn thực thi. |
| VerifierBench ([2610.28679](https://arxiv.org/abs/2610.28679)), App. B | 222 task, test case ẩn, V4V 6 kiểm tra (có mutation testing do người định nghĩa). **Loại cả 37 task Terminal-Bench** (35 vì parser đếm skipped là pass). | Không có task terminal, không có dữ liệu train tổng hợp. Toán tử mutation dùng lại được. |
| Reward Hackability ([2606.16062](https://arxiv.org/abs/2606.16062)), abstract, §1 | Gold-patch check trên SWE-bench Verified (22.4% của 49 task), R2E-Gym, SWE-smith (dữ liệu train), TB4.1 (2/62), TB-Science (0/61). LLM judge sai 38% verdict kiểm được bằng thực thi. | Đã có "audit dữ liệu train bằng thực thi" nhưng cho SWE, dựa vào gold patch. Task terminal tổng hợp không có gold patch: vẫn cần mutant từ trạng thái cuối. |
| Side-Effect Loopholes ([2610.09142](https://arxiv.org/abs/2610.09142)), abstract | Mutation test các run đúng bằng edit viết tay; mọi FP xác nhận được đều là "thay đổi không được yêu cầu". AppWorld, WorkArena. | Ý tưởng "mutant vi phạm ràng buộc phụ" (P1a) đã có, ở domain khác. Chuyển sang terminal là đóng góp nhỏ. |
| Signed RL Envs ([2611.39532](https://arxiv.org/abs/2611.39532)), §1–4 | Release gate: 2 lời giải trung thực = 1, 40 cheat có kịch bản (8 loại) = 0, trên 3 task Harbor (2 task chính + 1 control). | Quy mô nhỏ; ý gate đã có. |
| When Terminal-Agent Training Stalls ([2610.02405](https://arxiv.org/abs/2610.02405)), NeurIPS 2026 workshop | Pipeline 18,185 task kiểu Endless Terminals; tách structural validity, verifier faithfulness, solvability, infra; nêu verifier loophole, anti-shortcut guard thiếu, task trùng. | Phân tích định tính và vài thí nghiệm GRPO; không có probe skill necessity. |
| PRISM ([2611.11539](https://arxiv.org/abs/2611.11539)), §3 | Coi "tool có cần cho task không" là mệnh đề nhân quả; do-intervention lên **tool mask** trong sandbox, học mô hình necessity (accuracy 88.7%) trên AgentDojo, τ-bench, ToolEmu. Mục tiêu: tối thiểu hóa quyền. | **Gần nhất về phương pháp P3**, nhưng (a) tool là API MCP khai báo, không phải binary/thư viện trong shell, (b) mục tiêu là cấp quyền, không phải kiểm chất lượng task tổng hợp. Phải trích và phân biệt rõ. |
| Counterfactual Trace Auditing ([2605.11946](https://arxiv.org/abs/2605.11946)) | Có/không có tài liệu skill trên 49 task SWE-Skills-Bench; pass rate đổi +0.3 điểm, 522 SIP. | Can thiệp vào *tài liệu*, không vào môi trường. |
| TerminalHorizon 2610.13166 (snippet), RST 2608.05466 (snippet) | Cho agent độc lập giải trước rồi kiểm hành vi mong muốn có xuất hiện trong trajectory không; RST yêu cầu verifier có check "shortcut rejection". | Kiểm qua trajectory hoặc qua đặc tả, không can thiệp môi trường. |

### Đánh giá
| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 2 (bản gốc) → **3** (bản thu hẹp) | P1-cheat ở quy mô corpus: đã có (Hacker-Fixer). Lọc giúp train: đã có (RIVER). Còn mới: P3 can thiệp môi trường cho skill grafting terminal; hiệu chỉnh auditor LLM tĩnh bằng nhãn thực thi. |
| Feasibility | **4** | Chủ yếu CPU (build và chạy container) cộng inference solver 27–32B pass@k nhỏ. Không cần train để có kết quả chính. Exploit của Terminal Wrench và rubric RIVER/TMax đều công khai, dùng lại được. |
| Impact | **3** | Các pipeline đều dùng LLM auditor làm cổng lọc (TMax, RIVER, RTE). Một con số "auditor tĩnh đúng bao nhiêu so với thực thi" có ích ngay cho cộng đồng. P3 kiểm trực tiếp luận điểm "skill grafting nhắm đúng skill" của RTE. |
| Scoop risk | **3** | Nhóm Hacker-Fixer/Terminal Wrench và RIVER đều đang mở rộng audit; bước "so audit tĩnh với exploit đã xác nhận" là bước tự nhiên cho họ. P3 chưa thấy ai nhắm tới. |

### Kết luận: **THU HẸP**
Bỏ khỏi claim chính: (a) thư viện cheat chung (đã có Hacker-Fixer, Signed RL Envs, Terminal Wrench); (b) RQ4 "lọc rồi SFT" (RIVER đã cho thấy ở RL; chỉ giữ làm thí nghiệm phụ nếu dư tài nguyên). P2 (FN) giữ ở mức phụ, vì VerifierBench đã có giao thức.

**Câu hỏi nghiên cứu sau khi thu hẹp** (thay RQ1–RQ4 ở trên; RQ cũ giữ để tham chiếu):
- **RQ1′ (skill necessity bằng can thiệp, đóng góp chính).** Trên task skill grafting (bản tái hiện RTE-style, cộng corpus công khai có nhãn skill như CLI-Universe/SkillSynth nếu có), bao nhiêu task solver mạnh vẫn giải được khi target skill bị gỡ hoặc che? Có đối chứng: gỡ một tool không liên quan; và lời giải mẫu vẫn chạy khi chỉ gỡ tool không liên quan.
- **RQ2′ (hiệu chỉnh auditor tĩnh).** Lấy nhãn thực thi từ ba nguồn: exploit đã xác nhận của Terminal Wrench (với task SETA/TB có trong đó), state mutant P1 tự sinh, và kết quả P3. Rubric RIVER, judge kiểu TMax, LLM Reviewer kiểu RTE, và audit tĩnh kiểu Table 9 của RTE có precision/recall bao nhiêu so với các nhãn đó? Nhãn CLEAN của auditor có đáng tin hơn 40% (mức xác nhận chéo RIVER báo) không?
- **RQ3′ (phụ).** State mutant vi phạm ràng buộc phụ (kiểu 2610.09142) bắt được những lỗi verifier nào mà hacker agent của Hacker-Fixer không tìm ra, trên cùng các task?

**Số liệu đã sửa hoặc bổ sung sau khi đọc toàn văn:** (1) VerifierBench không còn task Terminal-Bench nào sau sàng lọc (App. B). (2) Nhận định cũ "chưa ai đo trên mẫu lớn hơn vài chục task" sai (Hacker-Fixer: 1,968 task; RIVER, TMax: audit LLM hàng nghìn môi trường). (3) 2606.16062 đã audit cả dữ liệu train SWE (SWE-smith, R2E-Gym), nên claim "ta làm trên dữ liệu train, họ làm trên benchmark" chỉ đúng với domain terminal. (4) ProgramGen 2612.03336 vẫn chưa mở toàn văn, cần đọc trước khi trích.
