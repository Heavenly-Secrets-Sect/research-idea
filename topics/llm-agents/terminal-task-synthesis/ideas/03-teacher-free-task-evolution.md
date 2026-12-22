---
title: "Task evolution không cần teacher: tách phần lợi do curriculum khỏi phần lợi do distillation"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: seed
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
Chạy vòng lặp kiểu RTE với hai yếu tố được kiểm soát chéo, (nguồn task: learner-guided hay ngẫu nhiên) × (nguồn trajectory: teacher cố định hay chính learner), để đo xem bao nhiêu phần lợi đến từ việc *chọn task* và bao nhiêu đến từ việc *chưng cất (distillation) từ teacher*. Đồng thời đề xuất một biến thể không cần teacher: learner tự giải task với **thông tin đặc quyền lấy miễn phí từ quá trình dựng task** (kỹ năng được ghép, điểm quyết định, ghi chú của Environment Builder). Đây là điểm mà SWE-growth và JOLT chưa làm.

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
