---
title: Gap của tổng hợp task cho terminal agent
type: gap-analysis
topic: llm-agents/terminal-task-synthesis
status: draft
owner:
date: 2026-12-23
seed_papers: [li-2026-recursive-task-evolution]
---

# Gap: tổng hợp task cho terminal agent (xuất phát từ RTE)

**Quy trình kiểm tra:**
- **Vòng 0 (2026-12-22):** 4 agent dò tài liệu, viết 8 idea.
- **Vòng 1 (2026-12-22):** 4 agent khác đọc theo hướng phản biện, cố tìm bài đã làm trước, đọc toàn văn các bài gần nhất.
- **Vòng 2 (2026-12-23):** 4 agent độc lập, không thấy lập luận vòng 1, mở lại nguồn để kiểm từng nhận định, rồi tìm thêm bài có thể đã làm phần claim sau khi thu hẹp.

Chi tiết (truy vấn, bảng kiểm số liệu, nguồn đã đọc) nằm ở cuối từng file idea, trong mục "Kiểm tra novelty vòng 1" và "Kiểm tra chéo vòng 2".

**Điểm mù chung:**
- Semantic Scholar trả lỗi 429, nên chưa tra hết danh sách bài trích dẫn RTE, TraceGym, Hacker-Fixer.
- OpenReview đang ẩn danh nên không thấy submission mới.
- Nhiều trang HTML bị cắt ở khoảng 100k ký tự, nên phụ lục cuối có thể chưa đọc.

## A. Đã có người làm (sau 2 vòng)

| Câu hỏi | Trạng thái | Công trình chính |
|---|---|---|
| RL trên task terminal tổng hợp có verifier | Đã lấp | TMax 2606.23321, SETA 2607.10891, Envs-FORGE 2608.14312, T1 2609.11042, RST 2608.05466, TraceGym 2612.23755, TMin 2612.04874 |
| RL từ failure state của chính learner, so với SFT | Đã lấp phần recovery | ReTerm 2610.18484 (Table 4; SFT cũng lấy từ failure state) |
| Terminal không cần teacher (tự propose, tự solve) | Đã lấp | AutoEnvScaling 2610.14163 (§4.3), Terminal-RSI 2610.22192, TraceGym |
| Thông tin đặc quyền cho self-distillation, so nhiều loại | Đã lấp | π-Play 2604.14054, JOLT 2610.10447, 2610.22512 (16 cấu hình) |
| Bỏ phản hồi solver hoặc learner khi sinh task thì giảm điểm | Đã lấp | AutoEnvScaling Table 3 (RL), CalibForge 2608.06352 (SFT, solver ngoài), LearnWeak 2605.28775 (computer-use) |
| Đa dạng và độ khó qua nhiều round sinh task (vòng hở) | Đã lấp | RST §4.1, §5.3–5.4 (15 round), Environment Evolution 2609.04128 (15 generation) |
| Trôi khỏi benchmark theo round, đo bằng n-gram | Đã lấp | RST Table 2 |
| Bộ phát hiện biến thể TB 2.1 ở mức task | Đã lấp | `rdolmedo/calibforge-decontam` (P≈0.8, R≈0.9 theo README), marin issue #10832 |
| Hack verifier ở quy mô corpus terminal | Đã lấp | Hacker-Fixer 2606.08960 / Terminal Wrench, RIVER 2608.22631, `envaudit` (GitHub) |
| Mutation và lời giải thay thế để đo FP/FN của verifier | Đã lấp | `envaudit`, VerifierBench 2610.28679 (không có task terminal), Signed RL Envs 2611.39532 |
| Dự đoán độ khó trước khi chạy agent | Đã lấp | 2608.05797 |
| Phân bổ ngân sách sinh dữ liệu (RL, ngoài terminal) | Đã lấp | 2610.23946 |

## B. Còn mở (đã thu hẹp sau 2 vòng)

| Mã | Gap còn lại | Idea | Kết luận |
|---|---|---|---|
| **T1** | Chưa có ablation có kiểm soát, cân bằng token, ở **SFT 4–9B**, so ba cách chọn parent: theo lỗi của learner, theo độ khó do solver ngoài hiệu chỉnh (kiểu CalibForge), và ngẫu nhiên. Chưa có ma trận hoán đổi learner × student. Lưu ý: khoảng 2.300 trong 5.8k trajectory đến từ task Gen 2 (Table 6), paper không nêu số trajectory dùng cho Gen 1 | [07](ideas/07-controlled-ablation-learner-guided-evolution.md) | **Idea chính**, 3/5. Gộp 03 và 08 vào |
| **T2** | Cùng ngân sách, chưa có ô "task không guided + cùng teacher" và ô "learner tự giải có lọc bằng verifier" trên task kiểu RTE | [03](ideas/03-teacher-free-task-evolution.md) | **Gộp vào 07** thành 2 ô huấn luyện thêm, 2/5 nếu đứng riêng |
| **T3** | Trên terminal, chưa có so SFT với GRPO trên **cùng tập start-state**, tách theo loại state (continuation, goal-extended, và recovery làm baseline ReTerm), có phân rã "giải được khi đã ở state" và "tự tới được state từ E₀" | [01](ideas/01-start-state-rl-transfer.md) | Giữ, đã thu hẹp, 3/5. Rủi ro: phải tự định nghĩa frontier cho terminal |
| **T4** | Chưa đo luật chọn parent kiểu RTE làm *tăng* hay *giảm* tỷ lệ biến thể TB 2.1 so với chọn ngẫu nhiên. Chưa kiểm lại ở mức biến thể kết luận "trôi xa benchmark" của RST | [05](ideas/05-structural-lineage-contamination-audit.md) | **Gộp với 06** thành một mục, 2/5 nếu đứng riêng |
| **T5** | Chưa có sổ chi phí end-to-end và chi phí trên mỗi điểm tăng cho tổng hợp task có dẫn hướng theo learner ở 4–9B | [08](ideas/08-cost-per-point-construction-transfer.md) | **Bỏ như idea riêng** (`dropped`), thành một mục báo cáo trong 07 |
| **T6** | Chưa ai kiểm task skill grafting có **thật sự cần** target skill bằng can thiệp vào môi trường (gỡ binary, che PATH, chặn import, có đối chứng gỡ tool không liên quan). Chưa ai đo precision/recall của auditor LLM tĩnh (RIVER, judge TMax, Reviewer RTE) bằng nhãn mức thực thi | [06](ideas/06-verifier-skill-necessity-audit.md) | **Trục của bài audit**, 3/5. Rủi ro bị scoop đang tăng vì `envaudit` cập nhật hằng tuần |
| **T7** | Trên terminal, chưa có sweep có kiểm soát nhiễu (nhiều seed, ghép cặp) cho 6 luật chọn task đang dùng (RTE với hai định nghĩa p̂, Envs-FORGE, TraceGym, TMin, không lọc) dưới cả SFT và GRPO | [02](ideas/02-learning-progress-parent-selection.md) | Giữ, đã thu hẹp, 3/5. Đã bỏ bandit theo LP. Ý "dải tối ưu dịch giữa SFT và RL" đã có tiền lệ ở math/VLM (2610.25812, ReLIFT) |
| **T8** | Chưa có mô hình nhỏ nào được huấn luyện bằng dữ liệu kiểu RTE, chưa có đánh giá trên scaffold hoặc benchmark thứ hai | 07 | Đổi scaffold thành yêu cầu báo cáo (CoTrace 2610.10426 đã cho thấy mức tăng phụ thuộc harness) |
| **T9** | Chưa kiểm tuyên bố "không phụ thuộc seed" của RST: 2–3 seed pool rời nhau, vòng hở so với vòng kín, đo quên ngoài terminal theo generation | [04](ideas/04-long-horizon-task-evolution-dynamics.md) | Giữ, 2/5. Là **giai đoạn 2 của 07**, chỉ làm nếu 07 cho kết quả dương ở 4B. Terminal-RSI (cùng nhóm với RST) làm rủi ro bị scoop tăng |

## C. Ghi chú phản biện về số liệu của RTE
- Construction success 73.0% so với 54.9% (Table 8) đến hoàn toàn từ 85 seed mà bản tái hiện Nemotron không build được. Trên 201 seed còn lại, RTE đạt 75.0%, thấp hơn mức 78.1% của bản tái hiện (App. F.1).
- Tính trên mỗi task dựng *thành công*, input token khoảng 304k cho RTE và khoảng 19k cho Nemotron. Đây là phép chia của nhóm (222.0k/0.730 và 10.6k/0.549), không có trong paper.
- §3.2 và App. C (Eq. 2) định nghĩa p̂ khác nhau: một bên là tỷ lệ lần thử pass, bên kia là xác suất có ít nhất một lần pass trong k lần.
- Đến 2026-12-23 chưa thấy bản tái hiện, bài phê bình hay trang OpenReview nào của RTE.

## D. Đối chiếu với bài đang review (tra 2026-12-23)

Mục này là phần "đối chiếu với bài đang review" của vòng 5; đánh chữ D vì chữ C đã dùng ở trên. Phạm vi: OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn, chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi. Không sửa các bảng A, B, C và kết luận 2 vòng ở trên.

Truy vấn đã chạy (ICLR 2027 submissions):
1. `terminal agent task synthesis`
2. `Terminal-Bench`
3. `environment synthesis agentic reinforcement learning`
4. `verifier reward hacking environment`
5. `benchmark contamination agent tasks`
6. `curriculum task selection learnability agent`
7. `self-play task generation agent`
8. `agentic SFT data selection trajectories`
9. `terminal agent small model supervised fine-tuning`
10. `task difficulty frontier selection agent training`
11. `skill grafting state grafting task evolution` (để tìm submission của seed paper RTE)

**Seed paper RTE (arXiv 2612.10994):** truy vấn 11 trả 25 kết quả, không bài nào là RTE (chủ yếu là skill evolution). Đến 2026-12-23 vẫn chưa thấy RTE trên OpenReview trong phạm vi đã tra. arXiv API trả lỗi 429 suốt phiên, nên chưa quét được preprint arXiv 2026-10 → 2026-12 cho chủ đề này.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **T1** Ablation cân bằng token ở SFT 4–9B, ba cách chọn parent | **Bị đe dọa một phần** | [TerminalEvo](https://openreview.net/forum?id=1q3Qd2E7zC); [OpenTerminal](https://openreview.net/forum?id=7hncu1uD29) | TerminalEvo hỏi đúng câu "môi trường ở frontier của learner có học hiệu quả hơn dưới cùng ngân sách không" và so tín hiệu hành vi với tín hiệu chỉ outcome; abstract không nói cỡ mô hình, không nói có so với solver ngoài hay ngẫu nhiên. OpenTerminal SFT ở đúng 4B và 9B nhưng không chọn task theo learner. **Vẫn chưa thấy** so ba luật chọn parent cân bằng token và ma trận hoán đổi learner × student |
| **T2** Ô "không guided + cùng teacher" và "learner tự giải" | **Vẫn mở** | [Environment Evolution](https://openreview.net/forum?id=UPUhCOlwcr) | Environment Evolution tăng độ khó off-policy, không phụ thuộc rollout on-policy, nhưng dùng RL và mô hình 27B/35B; không có hai ô so sánh của T2 |
| **T3** SFT so với GRPO trên cùng start-state, phân rã Reach/Solve | **Bị đe dọa một phần** | [SCOPE](https://openreview.net/forum?id=1dYqONTHJM); [Depth Before Breadth](https://openreview.net/forum?id=5gA4AaEUiN); [ReTerm](https://openreview.net/forum?id=W8mQp16leK) | SCOPE giao mỗi môi trường từ gốc và từ frontier sau prefix, trên terminal, nhưng chỉ RL. [Frontier-RSI](https://openreview.net/forum?id=kk6kQRpwGm) biến tác vụ chưa giải được thành "prefix task" có tiến độ trung gian đã kiểm (tức start-state), trên coding. Depth Before Breadth đã tách "tới được state" và "giải từ state" bằng cặp advantage, nhưng trên ALFWorld/WebShop. **Vẫn chưa thấy** so SFT với GRPO trên cùng tập start-state terminal, tách theo loại state |
| **T4** Luật chọn parent có làm tăng biến thể TB 2.1 | **Vẫn mở** | [Benchmarks as Software](https://openreview.net/forum?id=waLyaPFdwc) (đã có trong bản đồ) | Truy vấn 5 chủ yếu ra contamination cho QA/MCQ; không thấy bài đo contamination theo phả hệ task tổng hợp |
| **T5** Sổ chi phí, chi phí trên mỗi điểm (đã `dropped`) | **Vẫn mở** | — | Không thấy bài mới; vẫn chỉ là một mục của 07 |
| **T6** Task có thật sự cần skill; precision/recall của auditor tĩnh | **Bị đe dọa một phần** (phía verifier) | [RewardProof](https://openreview.net/forum?id=VXFTF9Je8S); [Weak-to-Strong Verifier Hardening](https://openreview.net/forum?id=0ad4aBnjoQ); [CATCH](https://openreview.net/forum?id=xggDEhWFpH) | RewardProof kiểm tấn công bằng chạy có/không có can thiệp trên 567 môi trường và có giao thức phân loại bằng chứng; đây là kiểu can thiệp mức thực thi gần với 06, nhưng nhắm hack verifier, không nhắm "task có cần target skill không". Hardening loop đã chạy trên Terminal Bench và SETA. CATCH có nhãn vàng mức thực thi cho coding RL. **Vẫn chưa thấy** can thiệp gỡ binary / chặn import để kiểm tính cần thiết của skill, và đo precision/recall của auditor LLM tĩnh bằng nhãn đó |
| **T7** Sweep 6 luật chọn task dưới SFT và GRPO | **Vẫn mở** (rủi ro tăng) | [TrajVal](https://openreview.net/forum?id=tw9ZH6HHxO); [TerminalEvo](https://openreview.net/forum?id=1q3Qd2E7zC) | TrajVal cho thấy learnability khác solvability và tái lập được, nhưng làm trên toán/logic. Là baseline nên thêm vào sweep |
| **T8** Mô hình nhỏ trên dữ liệu kiểu RTE; scaffold thứ hai | **Vẫn mở** (yêu cầu báo cáo chặt hơn) | [When Coding Skills Bind to Their Harness](https://openreview.net/forum?id=l8aeyLANkN); [OpenTerminal](https://openreview.net/forum?id=7hncu1uD29) | Bài harness entanglement cho thấy SFT 9B có thể giảm 9.8 điểm trên harness khác; củng cố quyết định "đổi scaffold thành yêu cầu báo cáo" |
| **T9** Seed independence của RST, vòng hở so với vòng kín, quên | **Bị đe dọa một phần** | [Environment Evolution](https://openreview.net/forum?id=UPUhCOlwcr); [RST](https://openreview.net/forum?id=lheeFMkxHV) | Environment Evolution đặt rõ đối lập off-policy (vòng hở) với co-evolution on-policy (vòng kín). [Frontier-RSI](https://openreview.net/forum?id=kk6kQRpwGm) làm vòng kín có phân loại tác vụ unsolved / frontier / saturated sau mỗi vòng, duy trì cải thiện qua nhiều vòng. Abstract của cả hai không đo dấu ấn seed hay quên ngoài terminal |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **T10** | **Dữ liệu chọn theo lỗi của learner có làm harness entanglement nặng hơn không.** Task kiểu RTE sinh từ lỗi của learner trên một harness cụ thể; nếu lỗi đó gắn với cách harness trình bày tool, SFT trên dữ liệu này có thể tăng điểm native nhưng giảm trên harness khác nhiều hơn dữ liệu chọn ngẫu nhiên. Đo chênh native − held-out cho từng luật chọn parent | [l8aeyLANkN](https://openreview.net/forum?id=l8aeyLANkN) (abstract, truy vấn 8, tra 2026-12-23) | Thêm được vào 07 như một trục đo, gần như không tốn thêm huấn luyện. [One Task, Many Interfaces (CIPR)](https://openreview.net/forum?id=gD64I8FOzS) cho thấy nhiễu giao diện giữ ngữ nghĩa làm agent function calling giảm gần 25%; là cách đo và cách sửa tham khảo |

**Idea bị ảnh hưởng:**
- [07](ideas/07-controlled-ablation-learner-guided-evolution.md): phải trích TerminalEvo và OpenTerminal; nên thêm T10 làm trục đo. Claim cân bằng token + ma trận hoán đổi vẫn chưa thấy.
- [06](ideas/06-verifier-skill-necessity-audit.md) (+[05](ideas/05-structural-lineage-contamination-audit.md)): RewardProof và hardening loop làm phần "verifier có lỗ hổng" kém mới; nên dồn claim vào tính cần thiết của skill và hiệu chỉnh auditor tĩnh.
- [01](ideas/01-start-state-rl-transfer.md): phải trích SCOPE và Depth Before Breadth (phân rã Reach/Solve đã có ở môi trường khác).
- [04](ideas/04-long-horizon-task-evolution-dynamics.md): trích Environment Evolution (vòng hở off-policy).
- [02](ideas/02-learning-progress-parent-selection.md): thêm TrajVal làm baseline.
- [03](ideas/03-teacher-free-task-evolution.md), [08](ideas/08-cost-per-point-construction-transfer.md): không đổi.
