---
title: "Task evolution không cần teacher: tách phần lợi do curriculum khỏi phần lợi do distillation"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T2]
tags: [terminal-agents, task-synthesis, self-play, distillation, privileged-self-teacher]
target_venue: "Findings ACL/EMNLP hoặc workshop về agent/self-improvement"
repo:
---

# Task evolution không cần teacher

## Một câu
**(Bản thu hẹp sau kiểm tra novelty vòng 1, 2026-12-22):** Một nghiên cứu có kiểm soát, cân bằng số trajectory, ở chế độ SFT trên task terminal tổng hợp kiểu RTE. Thiết kế giai thừa (factorial) (nguồn task: learner-guided / không guided cùng phân phối seed) × (nguồn trajectory: teacher cố định / learner tự giải có rejection sampling / learner tự giải có thông tin đặc quyền) tách phần lợi của *chọn task* khỏi phần lợi của *distillation*. Trong nhánh có thông tin đặc quyền, ta so **loại** thông tin: metadata dựng task (kỹ năng ghép, điểm graft) so với mã nguồn verifier (cách JOLT làm). Ta **không** còn nhận là người đầu tiên làm task evolution terminal không cần teacher (AutoEnvScaling, TraceGym, Environment Evolution đã làm), cũng không nhận là người đầu tiên dùng thông tin từ quá trình dựng task làm privileged information (π-Play đã làm cho search QA).

*Bản gốc (giữ lại để đối chiếu):* Chạy vòng lặp kiểu RTE với hai yếu tố được kiểm soát chéo, (nguồn task: learner-guided hay ngẫu nhiên) × (nguồn trajectory: teacher cố định hay chính learner), để đo xem bao nhiêu phần lợi đến từ việc *chọn task* và bao nhiêu đến từ việc *chưng cất (distillation) từ teacher*. Đồng thời đề xuất một biến thể không cần teacher: learner tự giải task với **thông tin đặc quyền lấy miễn phí từ quá trình dựng task** (kỹ năng được ghép, điểm quyết định, ghi chú của Environment Builder). Đây là điểm mà SWE-growth và JOLT chưa làm.

## Động lực và gap
- RTE (arXiv 2612.10994) giữ một solver μ cố định và không nêu tên (§3.1, §1). Task chỉ thành parent khi μ giải được ít nhất một lần, và dữ liệu SFT (5.8k trajectory) là trajectory của μ. Như vậy mức tăng pass@1 trên Terminal-Bench 2.1, từ 42.70 lên 62.64 (Table 6, Gen1 = 49.16), lẫn hai thứ: curriculum tốt hơn, và hành vi của một teacher mạnh hơn.
- Theo bản HTML của paper mà tôi đọc ngày 2026-12-22, paper **không có** run nào trong đó learner tự sinh trajectory, **không có** run "task ngẫu nhiên/seed-only + cùng μ", và không có baseline SFT chỉ trên seed task. Bảng so sánh gần nhất là RST-27B, nhưng RST dùng 10.8k mẫu so với 5.8k của RTE (§5.1), nên không phải đối chứng có kiểm soát.
- Trần của phương pháp là μ: task nào μ không giải được thì bị loại. Câu "hướng tới recursive self-improvement" (§6) chỉ đúng khi bỏ được μ. Đây là gap T2.

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1 (tách nguồn lợi):** Với cùng số trajectory SFT, mức tăng do learner-guided task (skill/state grafting) so với task ngẫu nhiên cùng phân phối seed là bao nhiêu, khi trajectory đến từ teacher và khi đến từ learner?
   - H1: Với trajectory từ teacher, phần lớn mức tăng đến từ distillation, nên khoảng cách guided − random nhỏ. Với trajectory từ learner, task chọn khéo quan trọng hơn hẳn, vì learner chỉ học được ở vùng mà nó giải được *đôi khi*.
2. **RQ2 (teacher-free):** Ta thay μ bằng learner π theo ba cách: (a) best-of-k (k lớn) + rejection sampling bằng verifier, giống STaR/ReST-EM; (b) như (a), cộng thêm **khởi động từ trạng thái**: với state-grafted task, learner bắt đầu từ checkpoint trong chính trajectory thành công của nó, giống ReTerm (fork từ trạng thái lỗi); (c) **privileged self-teacher**: learner nhận metadata dựng task làm gợi ý (vd. "task này cần kỹ năng X", lệnh mấu chốt từ Environment Builder). Trajectory thành công được viết lại, bỏ gợi ý, rồi mới đưa vào SFT. Biến thể nào đạt gần nhất với nhánh có teacher?
   - H2: Biến thể (c) thu hẹp được phần lớn khoảng cách với nhánh teacher ở 1–2 generation đầu, vì metadata dựng task là thông tin đặc quyền "miễn phí" mà các phương pháp self-play khác phải tự tạo (hint, hindsight skill).
3. **RQ3 (trần):** Khi bỏ μ, điều kiện parent ("solver pass ≥ 1") đổi thành "learner pass@k_lớn ≥ 1 và pass@k_nhỏ < 1/2". Lượng task đủ điều kiện co lại nhanh tới mức nào qua các generation? Gợi ý đặc quyền có nới được giới hạn đó không?

## Công trình gần nhất và khác biệt
| Công trình | Đã làm | Ta thêm |
|---|---|---|
| RTE, arXiv 2612.10994 | Skill/state grafting, μ cố định, SFT 5.8k trajectory, 2 generation, Terminal-Bench 2.1 | Thiết kế 2×2 tách curriculum khỏi distillation, thêm nhánh không có μ |
| SWE-growth, arXiv 2611.23876 (11/2026) | Self-play SWE có teacher. So với self-play chỉ có student và báo cáo SWE-growth hơn 2.6 điểm (SWE-bench Pro) và 4.1 điểm (TerminalBench 2.1) ở Round 2 (abstract). Dùng SFT cho task student luôn trượt + RL cho task kết quả lẫn lộn | Đây là công trình gần nhất với T2, nhưng nó *bênh* teacher, task là bug injection trong repo, và không có nhánh "task ngẫu nhiên + teacher". Ta làm trên task terminal kiểu RTE (grafting), có đối chứng task ngẫu nhiên, và đề xuất privileged self-teacher thay vì teacher ngoài |
| JOLT, arXiv 2610.10447 (10/2026) | Một policy đóng hai vai: teacher có thông tin đặc quyền và student không có; on-policy distillation; có thử terminal use | JOLT không dựng task. Ta lấy thông tin đặc quyền *từ chính pipeline dựng task* (kỹ năng ghép, điểm graft) và dùng trong SFT/rejection sampling, ít tốn compute hơn RL |
| SEED, arXiv 2607.14777 (7/2026) | Tự distillation từ "hindsight skill" do chính policy rút ra | Nguồn đặc quyền khác: kỹ năng ghép biết trước, không phải hindsight |
| Self-Challenging Agents, arXiv 2506.01716; Agent0, arXiv 2511.16043; R-Zero, arXiv 2508.05004; Absolute Zero, arXiv 2505.03335 | Self-play proposer/solver không dùng dữ liệu ngoài, chủ yếu ở tool-use, math, code | Ta không đòi proposer tự học. Ta giữ pipeline dựng task kiểu RTE và chỉ thay người *giải*, nên tách được biến số |
| Self-Play SWE-RL, arXiv 2512.18552 | Một policy vừa chèn bug vừa sửa bug, không cần teacher, trên SWE-bench | Khác miền (repo Python và terminal tổng quát) và khác cơ chế (grafting từ trajectory của learner) |
| ReTerm, arXiv 2610.18484 | Fork từ trạng thái lỗi của chính agent để tự phục hồi (GRPO), Qwen3.5-9B | Ta dùng ý fork/khởi động từ trạng thái làm một biến thể teacher-free trong vòng task evolution |

*Kiểm tra novelty:* tra ngày 2026-12-22 bằng web search (chế độ standard và extended; kết quả chủ yếu từ arXiv), với các từ khóa: "self-play terminal agent teacher-free", "learner as its own solver terminal", "synthetic task generation beyond distillation controlled study", "self-play proposer solver plateau". Tôi đã mở trang abs của 2611.23876, 2610.10447, 2607.14777, 2610.18484, 2612.10994. **Không thấy** công trình nào (i) làm đối chứng 2×2 task-guided/random × teacher/self trong tổng hợp task terminal, hoặc (ii) dùng metadata dựng task làm privileged hint cho learner tự giải. SWE-growth đã lấp một phần T2 (có so với student-only self-play), nên phải trích dẫn và định vị rõ.

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:** Seed pool là các task terminal công khai có verifier (vd. tập task do Endless Terminals arXiv 2601.16443 hoặc TMax arXiv 2606.23321 công bố; cần kiểm tra license). Bỏ mọi task trùng hoặc gần trùng với Terminal-Bench. Mỗi generation dựng khoảng 500–1,000 task con. Pipeline dựng (Architect/Builder/Verifier Author) dùng một mô hình mở cỡ 27–32B qua vLLM, cố định suốt thí nghiệm.
- **Mô hình:** learner π = Qwen3.5-9B (hoặc một mô hình 4–8B tương đương). Teacher μ cho nhánh có teacher = một mô hình mở mạnh hơn, cố định (vd. Qwen3.5-27B), để mọi nhánh đều tái lập được.
- **Thiết kế:** 2 (task: RTE-guided / random-graft hoặc seed-resample) × 4 (trajectory: μ / π best-of-k / π + khởi động từ trạng thái / π + privileged hint), với **số trajectory SFT bằng nhau** giữa các ô. Chạy 2 generation như RTE, cộng 1 generation thêm cho các nhánh teacher-free (để xem RQ3).
- **Metric:** pass@1 và pass@4 trên Terminal-Bench 2.1. Benchmark này nhỏ, nên chạy ≥ 3 seed huấn luyện và báo khoảng tin cậy bootstrap. Thêm một held-out set task terminal không trùng nguồn. Tỷ lệ task đủ điều kiện làm parent theo generation. Tỷ lệ gợi ý bị rò vào trajectory sau khi viết lại (kiểm bằng grep và LLM judge).
- **Baseline:** base model; SFT chỉ trên seed task (cùng μ); random task + μ (đối chứng distillation thuần); ReST-EM-style self-training trên seed task.

## Rủi ro, chi phí, đạo đức
- **Chi phí:** phần đắt nhất là dựng environment (Docker) và chạy rollout k lớn, chủ yếu tốn CPU và inference. Train SFT 9B vừa 8×A100/H100. Inference cho mô hình dựng task 27–32B nên chạy trên cùng cụm, xen kẽ với train, hoặc dùng API nếu có ngân sách.
- **Rủi ro khoa học:** learner 9B có thể quá yếu, pass@k lớn gần 0 trên task con, khiến nhánh teacher-free không có dữ liệu. Khi đó dùng chính kết quả này làm phát hiện (ngưỡng năng lực ban đầu cần có để bỏ teacher), và thử lại với k lớn hơn hoặc gợi ý mạnh hơn.
- **Rò gợi ý:** trajectory sinh ra khi có hint có thể dựa vào thông tin learner sẽ không có lúc test. Cần bước viết lại và lọc, và báo cáo kết quả có/không lọc.
- **Đạo đức:** sandbox cô lập mạng, không chạy lệnh trên máy thật. Chỉ dùng dữ liệu và mô hình công khai.

## Bước tiếp theo
- [ ] Đọc toàn văn SWE-growth (2611.23876), đặc biệt phần so với student-only, để chốt cách định vị.
- [ ] Kiểm tra RTE đã công bố code, prompt và skill library (517 kỹ năng) chưa. Nếu chưa, viết lại phiên bản tối giản của skill grafting.
- [ ] Pilot: 100 task con × Qwen3.5-9B, đo pass@1/pass@16 có và không có privileged hint, xem khoảng cách có đủ lớn để làm tiếp không.
- [ ] Tạo `gaps.md` và `README.md` cho chủ đề này (ngoài phạm vi lần này).

## Kiểm tra novelty vòng 1 (2026-12-22)

**Người kiểm:** reviewer phản biện (adversarial). Tra ngày 22–23/12/2026 bằng web search (chế độ extended), arXiv HTML, Hugging Face Papers, tìm submission ICLR 2027 trên OpenReview. Mục tiêu là tìm bài đã làm đúng ý này.

**Truy vấn đã chạy:**
1. "teacher-free task synthesis terminal agent learner as its own solver self-improvement 2026"
2. "self-distillation privileged information task construction metadata hints agent rejection sampling rationalization"
3. "curriculum versus distillation disentangle synthetic task generation teacher trajectories controlled study agents"
4. "self-play terminal agent proposer solver environment generation no teacher Terminal-Bench"
5. "generator construction trace privileged hint solver self-distillation synthetic task construction self-play code environment"
6. "huggingface papers teacher-free self-training terminal agent ablation teacher versus self-generated trajectories Terminal-Bench 2.1 random tasks control"
7. "openreview ICLR 2027 self-improving agent task generation collapse long-run iterations environment synthesis"
8. "iterated task synthesis rounds terminal agent diversity decreases across rounds seed pool sensitivity self-evolving environments" (dùng chung với idea 04)

**Đã đọc toàn văn bản HTML** (qua WebFetch, phần lớn bài bị cắt ở khoảng 100k ký tự đầu nên phụ lục cuối có thể chưa đọc): 2610.14163, 2611.23876, 2604.14054, 2610.10447, 2612.23755, 2609.04128, 2607.14777. Chỉ mở trang abs: 2512.18552, 2506.01716.

### Công trình gần nhất

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| **AutoEnvScaling**, arXiv [2610.14163](https://arxiv.org/abs/2610.14163) (10/2026, MSR, có code) | Chạy terminal flywheel với **một policy vừa propose environment vừa solve**, train bằng RL (DPPO, §3.3). Qwen3.6-35B-A3B: TB 2.1 avg@5 tăng 41.1 → 53.3 (§4.3, Fig. 6). Có ablation bỏ solver feedback khỏi proposer, mất 3.6 và 6.7 điểm (§4.2, Table 3; nhãn hàng trong Table 3 có vẻ bị đảo so với text). *(Đã sửa vòng 2: ablation này chạy trên Qwen3.5-35B-A3B với proposer **cố định** là GPT-5.6-sol và Claude Opus 5, không phải ở cấu hình một-policy của §4.3.)* Cold start bằng 600 trajectory proposer, nguồn chưa rõ trong phần đã đọc (§4.3). *(Vòng 2 đọc hết bản HTML, vẫn không thấy paper nêu mô hình sinh 600 trajectory này.)* Solver chỉ thấy instruction, tests và reference solution bị giấu (§3.1) | **Đe dọa mạnh nhất cho luận điểm "teacher-free terminal".** Bài này không có đối chứng task ngẫu nhiên/không guided với cùng solver, không có nhánh teacher-distillation ở cùng pipeline, không dùng metadata dựng task làm gợi ý, và chỉ dùng RL (không có SFT/rejection sampling) |
| **TraceGym**, arXiv [2612.23755](https://arxiv.org/abs/2612.23755) | Environment sinh từ lỗi của Qwen3.6-27B, dựng bằng GPT-5.6-Sol. Train RFT trên rollout pass của chính learner, rồi curriculum GRPO, "không có teacher demonstration" (§5.1, Table 2): TB 2.1 48.8 → 56.2. Control "source task không sửa": 51.9 (Table 3). Tác giả tự nhận các chênh lệch control nằm trong nhiễu (§5.3) | Đã có learner tự sinh tín hiệu và control guided/không guided **với một nguồn trajectory**. Còn thiếu chiều thứ hai (teacher vs self), tức chưa có thiết kế giai thừa. Synthesis một lượt, không đệ quy |
| **Environment Evolution**, arXiv [2609.04128](https://arxiv.org/abs/2609.04128) (Tencent Hunyuan) | Environment tiến hóa off-policy, Claude Opus 5 dựng. Learner Qwen3.6-27B/35B-A3B train bằng RFT trên rollout của chính nó rồi GRPO (§5.4), tăng 14.4 và 18.0 điểm trên TB 2.1 (abstract) | Lại một bài terminal mà learner tự sinh trajectory. Không có nhánh teacher, không có control task ngẫu nhiên với cùng solver (§5.5 chỉ so với co-evolution/ensemble) |
| **SWE-growth**, arXiv [2611.23876](https://arxiv.org/abs/2611.23876) | So student-only self-play, self-play + teacher (SFT trên task student trượt, GRPO trên task kết quả lẫn lộn, không yêu cầu gap dương) và SWE-growth (Table 2). Round 2: Pro 29.1 / 29.9 / 31.7, TB 2.1 13.1 / 14.7 / 17.2. Có ablation fixed-pair gap, no refresh (Table 3). Ngân sách rollout gần bằng nhau (Table 7). Teacher Distillation thuần trên SWE-smith làm TB giảm 11.0 → 9.8 (Table 2) | **Không có** đối chứng "task ngẫu nhiên + cùng teacher" (đã kiểm Table 2, 3). Student không thấy injection patch (App. B.1), và không có gợi ý đặc quyền nào từ quá trình dựng task. Miền là bug injection trong repo SWE, TB chỉ dùng để đo OOD |
| **π-Play**, arXiv [2604.14054](https://arxiv.org/abs/2604.14054) | **Dùng question construction path (QCP) do examiner tạo ra lúc dựng câu hỏi làm privileged information** cho teacher (là EMA của student), qua reverse-KL distillation (Eq. 7, 10, 11). Có ablation không distillation, GT only, Partial QCP (Table 3). Search QA, Qwen3-4B/8B | **Lấp ý (c) "metadata dựng task làm gợi ý đặc quyền" ở mức khái niệm.** Chưa làm trên environment terminal có thực thi, chưa dùng trong vòng SFT/rejection sampling, chưa so với teacher ngoài |
| **JOLT**, arXiv [2610.10447](https://arxiv.org/abs/2610.10447) | Một policy đóng cả teacher-có-PI lẫn student. Với Terminal-Bench, PI là **mã nguồn verifier riêng** của task TMax (§4, App. A). TB 2.1 pass@1: base 5.18, GRPO 8.25, JOLT 6.56, JOLT+ 10.96 (Table 2, một run) | Đã có PI lấy từ artifact của task trên terminal. Không dựng task, không so với teacher ngoài. PI là verifier chứ không phải skill/điểm graft. Ta có thể dùng "PI = verifier source" làm một nhánh so sánh |
| SEED, arXiv [2607.14777](https://arxiv.org/abs/2607.14777) | PI là hindsight skill do chính policy tóm tắt từ trajectory (§3.2–3.3). ALFWorld, WebShop, Search QA. Task cố định (§4.1) | Như bản gốc đã ghi: nguồn PI khác, không có terminal, không có task synthesis |
| Self-Play SWE-RL, arXiv [2512.18552](https://arxiv.org/abs/2512.18552) ✓ (đã xác minh trang abs: Wei và cs., ICML 2026) | Một agent RL vừa chèn vừa sửa bug, không cần issue/test do người viết. SWE-bench Verified +10.4, Pro +7.8 (abstract) | Không có teacher, không có đối chứng chéo |
| Self-Challenging Agents, arXiv [2506.01716](https://arxiv.org/abs/2506.01716) ✓ (đã xác minh: Zhou, Levine, Weston và cs., 6/2025) | Challenger/executor cùng một mô hình, Code-as-Task. Llama-3.1-8B trên M3ToolEval, TauBench (abstract) | Tool-use, không có terminal, không có đối chứng teacher |
| AutoMaster, arXiv [2611.26510](https://arxiv.org/abs/2611.26510) ✓ (vòng 2 đã mở trang abs: Chen và cs., 19/11/2026) | *(Đã sửa vòng 2.)* Skill-FT: chèn skill bằng ngôn ngữ tự nhiên vào rollout của teacher, giữ cố định teacher, task pool, cỡ tập train và công thức SFT. Baseline chính là Vanilla SFT trên trajectory teacher không guided. Abstract **không** nhắc control random-subset (snippet vòng 1 không xác nhận được). Abstract báo giữ skill instruction trong dữ liệu SFT tốt hơn bỏ đi ở cả 6 setting | Không sinh task. Nhưng kết quả "giữ instruction tốt hơn bỏ" đi ngược bước "viết lại, bỏ gợi ý" của nhánh (c), nên phải có ô giữ/bỏ gợi ý |

### Đánh giá

| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 2.5 | Ba thành phần đều đã có người làm riêng lẻ: teacher-free terminal flywheel (AutoEnvScaling, TraceGym, Environment Evolution), teacher vs student-only (SWE-growth), PI từ quá trình dựng task (π-Play) hay từ artifact task trên terminal (JOLT). Phần còn mới là **thiết kế giai thừa cân bằng dữ liệu**, tách curriculum khỏi distillation trên task terminal tổng hợp. Chưa thấy bài nào có ô "task không guided + cùng teacher" trong cùng pipeline (đã kiểm SWE-growth Table 2–3, AutoEnvScaling Table 3, TraceGym Table 3, Environment Evolution §5.5) |
| Feasibility (≤ 8 GPU, 4–9B) | 3 | SFT 9B làm được. Nút thắt là dựng environment (Docker) và rollout với k lớn cho nhánh self. Theo TraceGym-4B (Table 2) và SWE-growth (Qwen3.5-9B làm weak teacher, §5.2), mô hình 4–9B có giải được một phần task terminal. Rủi ro pass@k gần 0 vẫn còn |
| Impact | 3 | Kết quả trả lời câu hỏi mà cả họ RTE/RST/TraceGym còn để ngỏ: lợi đến từ đâu. Thuộc loại analysis paper, hợp Findings hoặc workshop |
| Scoop risk | 4 | Lĩnh vực ra bài hằng tuần. Có ít nhất 3 nhóm lớn (MSR, Tencent, nhóm SWE-growth) đang có pipeline sẵn, chỉ cần thêm một ô đối chứng là xong |

**Kết luận: THU HẸP.**

**Luận điểm đóng góp còn lại (đã thu hẹp):** Trên task terminal tổng hợp kiểu RTE, ở chế độ SFT và với số trajectory bằng nhau, đây là thí nghiệm giai thừa đầu tiên (theo phạm vi đã tra) tách được phần lợi của chọn task theo learner khỏi phần lợi của distillation từ teacher. Thêm vào đó là phép so có kiểm soát **giữa các loại thông tin đặc quyền lấy từ pipeline**: skill được ghép và điểm graft, so với mã nguồn verifier (kiểu JOLT) và không có gợi ý, trong rejection sampling tự giải.

**Câu hỏi nghiên cứu sau khi sửa (thay đổi so với bản gốc):**
- **RQ1 (giữ, thành trọng tâm):** tách nguồn lợi trong thiết kế 2 × 3 (task: guided / không guided) × (trajectory: teacher / self rejection sampling / self + PI), số trajectory bằng nhau. *Sửa:* thêm ô "self" để trở thành giai thừa đầy đủ, và báo cả tương tác (interaction), không chỉ hiệu ứng chính.
- **RQ2 (thu hẹp):** bỏ biến thể (b) "khởi động từ trạng thái", vì ReTerm và RL từ state đã thuộc idea 01. Với (c), không còn hỏi "PI từ quá trình dựng có giúp không" (π-Play đã trả lời ở QA) mà hỏi **loại PI nào giúp nhiều nhất và rò nhiều nhất** trên terminal: skill/điểm graft, verifier source, hay cả hai.
- **RQ3 (giữ nhưng phụ):** điều kiện parent khi bỏ μ làm pool co lại nhanh đến mức nào. Chỉ chạy 2–3 generation. Nếu muốn chạy dài thì chuyển sang idea 04.
- **Bỏ:** mọi câu chữ kiểu "đầu tiên bỏ teacher cho terminal" hay "đầu tiên dùng metadata dựng task làm PI".

**Việc cần làm trước khi sang `approved`:** đọc phần còn lại (offset > 100k) của AutoEnvScaling để xem nguồn 600 trajectory cold start, vì nếu chúng đến từ mô hình mạnh hơn thì bài đó cũng không hẳn là teacher-free. Đọc AutoMaster 2611.26510. Kiểm tra code của AutoEnvScaling (GitHub MSR-Orchard/AutoEnvScaling) để dùng lại pipeline thay vì tự viết.

## Kiểm tra chéo vòng 2 (2026-12-23)

**Người kiểm:** reviewer độc lập vòng 2. Không dựa vào vòng 1: tự mở trang abs/HTML trên arXiv qua WebFetch ngày 2026-12-23. Bản HTML dài hơn 100k ký tự thì đọc thêm bằng offset. Với AutoEnvScaling đã đọc hết, các bài khác chỉ đọc khoảng 100k ký tự đầu.

### Kiểm tra sự thật

| Nhận định vòng 1 | Kết quả | Vị trí nguồn |
|---|---|---|
| AutoEnvScaling có ID arXiv 2610.14163 thật (vòng 1 ở idea 07 ghi "chưa mở trang abs") | ĐÚNG. Trang abs tồn tại: "AutoEnvScaling: Automating the Data Flywheel with Terminal Agents", Yu, Peng, ..., Jaques, Shi, Gao, nộp 9/10/2026 | arxiv.org/abs/2610.14163 |
| AutoEnvScaling §4.3: Qwen3.6-35B-A3B vừa là proposer vừa là solver, TB 2.1 avg@5 41.1 → 53.3 | ĐÚNG. Câu gốc: "We use Qwen3.6-35B-A3B as both proposer and solver" và "raises avg@5 from 41.1 to 53.3, a 12.2-point gain and 6.1 points above Tmax". Abstract cũng ghi +12.2 | §4.3, abstract |
| AutoEnvScaling Table 3: bỏ solver feedback mất 3.6 / 6.7 điểm, nhãn hàng bị đảo so với text | ĐÚNG, nhưng phải nói thêm (đã sửa ở bảng vòng 1): ablation này chạy trên Qwen3.5-35B-A3B với proposer cố định (GPT-5.6-sol, Claude Opus 5), không phải cấu hình tự-propose. Hàng "+ AutoEnvScaling" chứa 35.3 / 32.6, tức số đã ablate. Nhãn "(w/o solver feedback)" lại nằm ở hàng 38.9 / 39.3, là số mà text gọi là bản đầy đủ | §4.2, Table 3 |
| AutoEnvScaling: nguồn 600 trajectory cold start chưa rõ | ĐÚNG (vẫn chưa rõ sau khi đọc hết HTML). Paper chỉ ghi "600 high-quality proposer trajectories". Phụ lục C.2/D.2 liệt kê proposer GPT-6-astra, GPT-5.6-sol, Claude Opus 5, nên nhiều khả năng cold start đến từ một mô hình mạnh hơn. Đây là suy luận, chưa kiểm được | §4.3, App. C.2, D.2 |
| AutoEnvScaling: không có baseline task ngẫu nhiên với cùng solver, không có nhánh teacher distillation | ĐÚNG. So sánh gần nhất là pool Tmax tĩnh, ablation bỏ solver feedback, và run "without proposer training" (bị sụp) | §4.2–4.3 |
| π-Play dùng question construction path (QCP) làm privileged information cho teacher là EMA của student, qua reverse KL. Table 3 có các hàng no-distill / GT / Partial QCP | ĐÚNG. Eq. 7, 10, 11. Table 3 (Qwen3-4B-Instruct, tổng điểm): w/o Distillation 265.5, GT 264.1, GT+Hop 266.9, Partial QCP 273.1, QCP 277.2. Miền search QA, Qwen3-4B / 4B-Instruct / 8B | arxiv.org/html/2604.14054 (v2), Table 3 |
| JOLT: PI là mã nguồn verifier riêng của task TMax. TB 2.1 pass@1 base 5.18, GRPO 8.25, JOLT 6.56, JOLT+ 10.96, một run | ĐÚNG. Table 2 còn có OPSD 2.82 và π-Distill 4.99. Có ghi "one training run per method". Không dựng task, không có teacher ngoài | §4, Table 2 |
| SWE-growth Table 2–3 không có ô "task ngẫu nhiên + cùng teacher" | ĐÚNG. Table 2, Round 2: Student-only 29.1 / 13.1, +Teacher 29.9 / 14.7, SWE-growth 31.7 / 17.2 (Pro / TB 2.1). Teacher Distillation 30.8 / 9.8, base 27.7 / 11.0. Table 3 chỉ có SFT only, GRPO only, No refresh, Fixed-pair gap. Ô gần nhất là "+Teacher": chọn theo kết quả của student, không ngẫu nhiên. Student không thấy injection patch (App. B.1). Paper ghi cỡ dữ liệu Teacher Distillation không khớp: "over 6500" ở chú thích bảng, 6805 ở App. B | Table 2, Table 3, App. B.1 |
| TraceGym: RFT trên rollout của chính learner, "không có teacher demonstration", TB 2.1 48.8 → 56.2. Control task gốc không sửa 51.9. Tác giả tự nhận chênh lệch control nằm trong nhiễu | ĐÚNG. Câu gốc: "consistent in direction rather than individually significant". Base một lần thử dao động 46.1–55.1% | §5.2, §5.3, Table 3 |
| RTE: μ cố định, không nêu tên. Dữ liệu SFT là trajectory của μ. Không có run task ngẫu nhiên + μ, không có SFT chỉ trên seed. Gen1 49.16, Gen2 62.64 | ĐÚNG. "We use a fixed solver μ". Table 5: "A trajectory from the fixed solver can enter training after review". Learner chỉ dùng để review và chọn seed | §3.1, Table 5, Table 6 |
| AutoMaster 2611.26510 có control random-subset (theo snippet) | KHÔNG KIỂM ĐƯỢC từ abstract. Đã sửa ở bảng vòng 1. Abstract chỉ nêu baseline Vanilla SFT với teacher, pool, cỡ tập và công thức cố định | arxiv.org/abs/2611.26510 |

**Tổng:** 10 nhận định được kiểm. 9 ĐÚNG (một cái cần làm rõ cấu hình), 0 SAI, 1 KHÔNG KIỂM ĐƯỢC.

### Truy vấn mới (web search, chế độ extended, 2026-12-23)
1. "teacher vs self-generated trajectories controlled comparison agent SFT synthetic tasks curriculum distillation disentangle"
2. "privileged hints self-distillation terminal agent task construction metadata rejection sampling 2026"
3. "\"curriculum\" effect disentangle \"distillation\" synthetic agent tasks random task baseline same teacher matched trajectories terminal-bench"
4. "closed-loop vs open-loop task generation learner feedback terminal agent environment synthesis rounds" (dùng chung với 04)
5. "arXiv December 2026 recursive task evolution terminal agents ablation learner-guided random tasks teacher-free"
6. "\"Recursive Synthesis for Long-Horizon Terminal Tasks\" OR \"SWE-growth\" cited follow-up ..." (tìm bài trích dẫn RST/SWE-growth)

Đã mở thêm trang abs/HTML: 2610.22192 (Terminal-RSI, HTML), 2610.22512, 2602.04942, 2608.04794, 2610.02710, 2611.26510.

### Đe dọa mới

| Công trình | Liên quan | Mức đe dọa |
|---|---|---|
| **Predicting PI Effectiveness for OPSD**, arXiv [2610.22512](https://arxiv.org/abs/2610.22512) (Zou và cs., 15/10/2026, abs) | So **16 cấu hình PI** trên 3 benchmark agentic nhiều lượt và 3 student. PI thay đổi theo độ dày thông tin và theo năng lực của mô hình sinh PI. Kết luận: PI dày thông tin và PI từ mô hình mạnh hơn giúp nhiều hơn. PI utility có thể bị méo do rò thông tin. Chọn PI theo từng task bằng một metric KL thắng chọn ngẫu nhiên | **Cao đối với RQ2 "loại PI nào giúp nhiều nhất và rò nhiều nhất".** Câu hỏi so loại PI và đo rò đã được làm có hệ thống, dù là on-policy self-distillation và PI lấy từ trajectory, chưa lấy từ metadata dựng task, và abstract không nói có terminal |
| **Privileged, but Biased**, arXiv [2608.04794](https://arxiv.org/abs/2608.04794) (8/2026, abs) | Self-distillation với teacher có PI không cải thiện, thường làm giảm validation accuracy (QA, toán, code, tool use nhiều lượt), do "PI bias" | Trung bình. Là bằng chứng ngược cho H2. Nên dùng rejection sampling có verifier (không distill theo token) và trích dẫn bài này |
| **Terminal-RSI**, arXiv [2610.22192](https://arxiv.org/html/2610.22192) (Tencent và cs., v3 30/10/2026, cùng nhóm tác giả với RST) | Learner tự sinh runbook và trajectory, chỉ giữ cái qua verifier. 5 stage trên pool cố định 3.000 task. Base → Terminal-RSI-27B, TB 2.1 51.70 → 86.52 (Table 2). Không có teacher distillation, không có control task ngẫu nhiên | Trung bình. Thêm một bài "terminal không cần teacher" nữa, nhưng pool cố định nên không đụng trục chọn task |
| AutoMaster, arXiv [2611.26510](https://arxiv.org/abs/2611.26510) | Giữ instruction trong SFT tốt hơn bỏ, ở cả 6 setting | Thấp. Nhưng làm H2 phức tạp hơn: bước "bỏ gợi ý" có thể là sai lựa chọn |
| Self-Verification terminal, arXiv [2609.38812](https://arxiv.org/pdf/2609.38812) (chỉ snippet) | Lấy giao các task mà cả hai cách dựng trajectory đều qua verifier, để có tập cân bằng task và cỡ | Thấp. Đây là mẫu thiết kế tốt cho ô teacher vs self (cùng task, cùng cỡ) |

**Không thấy** bài nào (đến ngày 2026-12-23, trong phạm vi các truy vấn trên) có thiết kế giai thừa (task guided / không guided) × (trajectory teacher / learner tự giải) trên task terminal tổng hợp. Truy vấn 1, 3 và 5 đều không ra bài như vậy.

### Nhận định cuối
- **Kết luận: THU HẸP THÊM.** Bỏ RQ2 "so loại PI" khỏi đóng góp chính, vì 2610.22512 đã so có hệ thống, còn π-Play và JOLT đã có PI từ dựng task và từ verifier. Nhánh PI chỉ giữ lại **một** ô phụ (gợi ý từ metadata dựng task trong rejection sampling, có/không bỏ gợi ý), báo cáo như kết quả phụ.
- **Câu đóng góp cuối:** *Trên task terminal tổng hợp kiểu RTE, ở chế độ SFT và cùng số trajectory, ta làm thí nghiệm 2×2 (task chọn theo learner / task không guided) × (trajectory của teacher cố định / learner tự giải có lọc bằng verifier) để đo phần lợi của chọn task, phần lợi của distillation và tương tác giữa hai thứ. Đến ngày 2026-12-23, chưa thấy bài nào có ô "task không guided + cùng teacher" cạnh ô "self" trong cùng pipeline.*
- **Điểm đóng góp tổng thể:** 2/5 nếu đứng riêng (một phân tích hai yếu tố, mỗi yếu tố đều đã có người làm một phần).
- **Venue thực tế:** workshop (agent, self-improvement) hoặc phụ lục/mục phân tích của một bài Findings. Khó đứng riêng ở main conference.
- **Khuyến nghị gộp: GỘP VÀO IDEA 07.** Hàng "teacher" của thiết kế này (guided vs random, cùng μ) chính là nhánh A6 vs A2 của idea 07. Phần riêng của 03 chỉ là thêm **cột "learner tự giải"** cho hai nhánh A2 và A6 (thêm 2 ô huấn luyện). Gộp lại thì 07 có thêm một trục nhân quả (distillation vs curriculum) với chi phí nhỏ, và tránh việc dựng pipeline hai lần. Nếu nhóm vẫn muốn giữ riêng, 03 chỉ nên làm sau khi 07 có pipeline chạy được.
- **Trạng thái:** giữ `scoping`.
