---
title: "State grafting làm start-state cho RL: học từ trạng thái giữa quỹ đạo có chuyển giao về tác vụ đầy đủ không?"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T3]
tags: [rlvr, grpo, reverse-curriculum, start-state-curriculum, terminal-agents, sft-vs-rl]
target_venue: "Findings ACL/EMNLP hoặc workshop về agent RL"
repo:
---

# State grafting làm start-state cho RL

## Một câu
**Bản cuối (2026-12-23, sau kiểm tra chéo vòng 2): THU HẸP THÊM.** Claim cuối nằm ở mục "Kiểm tra chéo vòng 2" cuối file. Bản thu hẹp vòng 1 bên dưới giữ lại để đối chiếu.

**Bản thu hẹp (2026-12-22, sau kiểm tra novelty vòng 1):** Trên tác vụ terminal, so sánh có kiểm soát (cùng tập start-state, cùng ngân sách) giữa SFT và GRPO khi start-state lấy từ quỹ đạo của learner, **tách theo loại start-state** (continuation, goal-extended, so với recovery/failure-fork kiểu ReTerm), cùng một luật dời độ sâu theo success. Transfer gap về E0 được đo bằng phân rã **Reach/Solve** (mượn giao thức checkpoint handoff của 2609.19636), không chỉ bằng pass@1 cuối. Đóng góp chính là phân tích thực nghiệm. Ta không nhận là người đầu tiên chạy RL từ trạng thái giữa trên terminal, vì ReTerm đã làm việc đó với failure state.

~~Bản cũ:~~ ~~Dùng các trạng thái giữa quỹ đạo mà RTE đã "ghép" (continuation, recovery, goal-extended) làm **phân phối trạng thái khởi đầu (start-state distribution)** cho GRPO, kèm một luật **reverse curriculum** đơn giản dời điểm bắt đầu lùi dần về E0. So sánh có kiểm soát với SFT trên quỹ đạo solver (cách RTE làm), GRPO từ E0, và fork-from-failure (ReTerm), trên cùng một pool tác vụ terminal. Câu hỏi chính: lợi ích học được ở trạng thái giữa có **chuyển giao** về lúc chạy tác vụ đầy đủ từ E0 không, và loại child nào chuyển giao tốt dưới RL so với SFT.~~ (đổi vì ReTerm đã có RL fork-from-failure và so SFT/GRPO/ReTerm-GRPO ở Table 4; xem mục kiểm tra novelty bên dưới).

## Động lực và gap
- RTE (2612.10994) chỉ dùng SFT trên 5.8k quỹ đạo solver, dù mọi tác vụ đều có verifier thực thi được, tức là có sẵn reward kiểm chứng (verifiable reward). Paper không nhắc tới RL, kể cả trong phần Limitations (§Limitations chỉ bàn về ảnh hưởng của seed pool). Kết quả gốc: Terminal-Bench 2.1 pass@1 từ 42.70 lên 62.64, pass@4 từ 61.80 lên 76.40 (Table 2); sau Gen1 là 49.16 (Table 6).
- State grafting (§3.5 *(đã sửa vòng 2: trước ghi §3)*, child bắt đầu từ trạng thái giữa quỹ đạo của learner) về bản chất là một **start-state curriculum**, gần với Reverse Curriculum Generation (Florensa et al., 1707.05300) và R³ (2402.05808). RTE có trích Go-Explore nhưng không đặt state grafting vào khung reverse curriculum, và không có ablation tách state grafting khỏi skill grafting.
- Rủi ro chưa ai đo kỹ trên terminal: học tốt từ trạng thái giữa chưa chắc giúp agent tự đi tới được trạng thái đó khi bắt đầu từ E0 (tạm gọi là **start-to-full transfer gap**).

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1.** Với cùng pool child state-grafted và cùng ngân sách tính toán, SFT (trên quỹ đạo solver), GRPO, và SFT→GRPO cho pass@1 từ E0 khác nhau thế nào?
   - *H1:* SFT→GRPO tốt hơn SFT thuần ở pass@1. GRPO thuần trên model 4–9B chịu thiệt ở child khó vì nhóm rollout toàn thất bại (zero-advantage).
2. **RQ2.** Loại child nào chuyển giao tốt nhất về E0: continuation, recovery hay goal-extended? Câu trả lời có khác nhau giữa SFT và RL không?
   - *H2:* recovery child có lợi nhất cho RL (agent học sửa lỗi do chính mình gây ra, giống ReTerm). goal-extended có lợi cho SFT hơn, vì nó đưa thêm kỹ năng mới.
3. **RQ3.** Một luật dời start-state theo tỷ lệ thành công của learner (bắt đầu gần đích, lùi dần khi success ở độ sâu hiện tại vượt ngưỡng) có thu hẹp transfer gap so với lấy mẫu start-state đều không?
   - *H3:* có. Lấy mẫu đều làm tăng success từ trạng thái giữa, nhưng pass@1 từ E0 tăng ít hơn.

## Công trình gần nhất và khác biệt
(Tra ngày 2026-12-22; nguồn: arXiv abs/HTML qua web search mở rộng, Hugging Face Papers. Các ID trong bảng đã mở trang abs để kiểm tra.)

| Công trình | Đã làm | Ta thêm |
|---|---|---|
| RTE, 2612.10994 | State grafting + skill grafting, chỉ SFT, Qwen3.5-27B | Dùng cùng loại child cho RL, so sánh có kiểm soát với SFT, đo transfer gap theo từng loại child |
| ReTerm, 2610.18484 | ReTerm-GRPO fork từ trạng thái thất bại của chính agent, Qwen3.5-9B, Terminal-Bench 2.0 (theo abstract) | ReTerm chỉ fork từ failure state. Abstract không nói về curriculum theo độ sâu fork, cũng không so với SFT trên cùng trạng thái. Ta thêm continuation/goal-extended, luật dời độ sâu, và đo transfer gap |
| TraceGym, 2612.23755 | Biến lỗi của learner thành môi trường, rồi chạy RFT → curriculum GRPO (tăng trọng số env giải được một phần, §3.3). Rollout bắt đầu từ trạng thái đầu của tác vụ nguồn (§3.2), không replay quỹ đạo | Ta bắt đầu rollout thật sự từ trạng thái giữa quỹ đạo và nghiên cứu luật dời start-state |
| Depth Before Breadth, 2611.24697 | Reverse-to-forward curriculum + advantage decomposition, ALFWorld/WebShop, Qwen2.5-1.5B/7B | Họ không làm trên terminal (môi trường có trạng thái hệ thống tệp và tiến trình, khó replay tất định). Ta cũng so với SFT và đo theo loại child |
| Where to Start, How to Move, 2610.19349 | Guide-assisted GRPO: replay prefix tham chiếu thành công, BFCL/AppWorld | Họ dùng prefix tham chiếu. Ta dùng trạng thái của learner (kể cả thất bại) trên môi trường terminal |
| Prefix Sampling, 2605.05112 | Replay prefix tự sinh để đưa nhóm về pass rate ~50%, mask token replay; SWE-bench Verified, AIME | Mục tiêu của họ là cân bằng nhóm GRPO. Ta xem prefix là curriculum có cấu trúc (loại child, độ sâu) và đo chuyển giao về E0 |
| SPROUT, 2610.14405 | Snapshot sau mỗi lượt và branch để tiết kiệm rollout trong RL cho SWE | Họ dùng snapshot cho hiệu quả tính toán, không xem nó là curriculum. Ta có thể dùng lại kỹ thuật snapshot của họ |
| TMax 2606.23321, SETA 2607.10891, Envs-FORGE 2608.14312, RST 2608.05466 | RL kết quả (outcome-only) trên tác vụ terminal tổng hợp, bắt đầu từ E0 (RST dùng agentic PPO) | Làm baseline "GRPO từ E0" và cung cấp pool tác vụ công khai |

Khoảng trống còn lại (theo phạm vi đã tra): chưa thấy công trình nào so SFT với RL **trên cùng tập start-state lấy từ quỹ đạo learner** cho tác vụ terminal, tách theo loại child, và đo transfer gap về E0.

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:**
  - Pool tác vụ công khai có verifier: TMax (2606.23321; trên HF có bản TMax-15K, số dòng giữa các nguồn chưa khớp nên cần kiểm tra lại), Endless Terminals (2601.16443), CalibForge (2608.06352) nếu đã phát hành.
  - Tái hiện state grafting bản rút gọn: chạy learner k lần, gắn cờ điểm quyết định bằng heuristic (lệnh lỗi đầu tiên, lần cuối file liên quan tới test bị sửa) cộng một LLM mở làm Reviewer. Ba loại child sinh theo mô tả §3 của RTE. RTE chưa phát hành code/tác vụ (tra 2026-12-22), nên phải tự cài.
  - Khôi phục trạng thái: replay lệnh (như 2605.05112) và docker commit snapshot (như SPROUT). Đo tỷ lệ replay không tất định.
- **Mô hình:** Qwen3.5-4B (MVP) và Qwen3.5-9B. Teacher/solver cho nhánh SFT là một model mở lớn hơn chạy được trong 8 GPU. Ghi rõ teacher là model nào (RTE không nêu tên solver).
- **Các nhánh so sánh (ngân sách GPU-giờ bằng nhau):**
  1. SFT trên quỹ đạo solver của child (kiểu RTE).
  2. GRPO chỉ từ E0 trên tác vụ cha (kiểu TMax).
  3. GRPO fork-from-failure (kiểu ReTerm).
  4. GRPO trên child state-grafted, lấy mẫu start-state đều.
  5. GRPO trên child state-grafted với luật dời độ sâu (RQ3).
  6. SFT → (5).
- **Metric:**
  - pass@1 và pass@4 trên Terminal-Bench 2.0/2.1 **từ E0**.
  - Success từ start-state giữa trên tập held-out.
  - Transfer gap = (cải thiện từ start-state) − (cải thiện từ E0).
  - Tách theo loại child; tỷ lệ nhóm GRPO zero-advantage; GPU-giờ.
  - Chạy nhiều seed và báo khoảng tin cậy. TraceGym (Table 3) cho thấy Base một lần chạy dao động 46.1–55.1%, nên khác biệt vài điểm cần kiểm định.
- **Baseline:** nhánh 1–3 ở trên, và model gốc.

## Rủi ro, chi phí, đạo đức
- **Chi phí rollout:** mỗi rollout terminal cần container và nhiều lượt. Với 8 GPU, chỉ model 4–9B và vài trăm đến vài nghìn tác vụ là khả thi. Cần pilot để đo throughput trước khi chốt quy mô (chưa có số).
- **Khôi phục trạng thái:** trạng thái có tiến trình nền, mạng, hay thời gian thực có thể không replay được. Dùng snapshot cho những trường hợp này và báo tỷ lệ loại bỏ.
- **Tự cài RTE:** bản tái hiện state grafting có thể yếu hơn bản gốc. Vì thế ta chỉ kết luận về **so sánh tương đối** giữa các nhánh trên cùng pool, không so số tuyệt đối với RTE.
- **Nhiễm benchmark:** kiểm tra pool tác vụ không trùng với Terminal-Bench (T1 2609.11042 và TraceGym đều tách pool riêng).
- **Đạo đức:** sandbox cách ly, không cho truy cập mạng thật.

## Bước tiếp theo
- [x] Đọc toàn văn ReTerm (2610.18484): fork từ một failure rollout của mỗi nhóm có ít nhất một thất bại (*đã sửa vòng 2:* paper chỉ viết "we sample one failed rollout", không nói phân phối lấy mẫu, nên không khẳng định được là "ngẫu nhiên"), không có curriculum độ sâu, đánh giá trên benchmark đầy đủ (xem mục kiểm tra novelty). Code chưa đọc.
- [x] Đọc §3.3 và Algorithm A.1 của TraceGym, phần movement rule của 2610.19349 (2026-12-22).
- [ ] Pilot: 50 tác vụ TMax, Qwen3.5-4B, đo tỷ lệ replay tất định và throughput rollout trên 8 GPU.
- [ ] Chốt luật dời độ sâu (ngưỡng success, bước dời) trước khi chạy, để tránh chỉnh tham số sau khi đã thấy kết quả.

## Kiểm tra novelty vòng 1 (2026-12-22)
Người kiểm tra: reviewer phản biện (cố tìm công trình đã làm trước). Nguồn tra: arXiv abs/HTML, web search chế độ mở rộng, Hugging Face Papers, GitHub, OpenReview (tìm submission ICLR 2027).

### Các truy vấn đã chạy
1. `terminal agent reinforcement learning start from intermediate state snapshot reverse curriculum 2026`
2. `LLM agent RL reset distribution intermediate states learner trajectory SFT vs RL transfer to full task`
3. `"Reach or Solve" checkpoint handoffs agentic RL arXiv`
4. `terminal bench GRPO branch rollouts from intermediate checkpoints container snapshot fork trajectory`
5. `openreview ICLR 2027 terminal agent curriculum start-state intermediate state reinforcement learning`
6. `huggingface papers terminal agent RL resume from mid-trajectory state recovery continuation goal-extended tasks transfer`
7. `learning progress task selection environment generation LLM agent curriculum terminal coding 2026` (dùng chung với idea 02)
8. Đọc toàn văn HTML: ReTerm 2610.18484, TraceGym 2612.23755, Where-to-Start 2610.19349, Reach-or-Solve 2609.19636v2, Depth Before Breadth 2611.24697v1, VH-GPO 2610.14000, Envs-FORGE 2608.14312. Chỉ đọc abs: Per-Context Reverse Curricula 2607.26417, Shepherd 2605.10913.

### Công trình gần nhất (đã đọc toàn văn trừ khi ghi khác)

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| **ReTerm 2610.18484** (mối đe dọa lớn nhất) | ReTerm-GRPO fork từ failure state của chính policy đang học. Khôi phục bằng snapshot VM, không replay (§3.1). Mỗi update gồm 8 nhóm gốc từ s0 và 2 nhóm recovery (§4.1). Hàng đợi recovery sắp theo độ mới, không theo độ sâu (§3.2). Table 4 trên TB 2.0 với Qwen3.5-9B: Base 20.2, SFT 25.8, GRPO 28.0, ReTerm-GRPO 34.8. Đánh giá trên benchmark đầy đủ (Table 1) | Chỉ có failure state, không có continuation hay goal-extended. Không có curriculum theo độ sâu fork. SFT (dữ liệu teacher ReTerm-10K) và RL **không dùng cùng tập state** (§3.1 so với §3.2). Không đo riêng success từ state fork so với từ E0. *Bổ sung vòng 2:* dữ liệu SFT **cũng lấy từ failure state** (của base model cố định, offline), còn RL lấy failure state của policy đang học (online). ReTerm-GRPO ở Table 4 được khởi tạo từ checkpoint SFT, còn hàng GRPO không ghi điểm khởi tạo, nên so sánh SFT/RL ở Table 4 bị lẫn yếu tố |
| TraceGym 2612.23755 | Môi trường = tác vụ nguồn cộng một artifact văn bản (§3.2). Rollout bắt đầu từ trạng thái đầu đã sửa (suy ra từ §3.2 và Fig. 10, paper không nói thẳng). RFT rồi curriculum GRPO, trọng số ×4 cho env có 1..K−2 thành công (§3.3). Table 3: RFT 51.9, đầy đủ 56.2 trên TB 2.1 | Không có start-state giữa quỹ đạo. Không so SFT với RL trên cùng state |
| Where to Start 2610.19349 | Replay prefix của **guide thành công**, luật Threshold (16 rollout: lùi sớm hơn khi 12–16 thành công, muộn hơn khi 0–1) và Bandit (§2, App. B). Đánh giá luôn từ h=0. BFCL/AppWorld, Qwen3 1.7–8B (Tables 1–4) | Không dùng state của learner. Không báo success từ prefix so với từ h=0. Không có SFT. Không phải terminal |
| Depth Before Breadth 2611.24697 | Reverse theo quỹ đạo tham chiếu (ngưỡng η), sau đó forward từ prefix của policy (§3.2). ALFWorld/WebShop, Qwen2.5 1.5B/7B. Table 2: reverse-only 68.8, thêm forward 74.7 | Không đo transfer gap trực tiếp. Không có SFT. Không phải terminal |
| Reach or Solve 2609.19636 | Giao thức handoff: reacher đi tới frontier ℱ₂, solver tiếp tục. Phân rã thành Reach × Solve (Eq. 7). Chỉ đánh giá, không huấn luyện (App. B). ALFWorld unseen: Reach RL 82.5% so với SFT 13.3% (Table 2a); Solve RL 95.7% so với SFT 56.5% (Table 2b) | Họ không huấn luyện từ start-state. Đây là **công cụ đo** cho transfer gap ta cần, không phải đối thủ. Đã cho thấy khác biệt SFT/RL nằm chủ yếu ở Reach. Điều này làm H3 có cơ sở hơn nhưng cũng là tiền lệ phải trích dẫn |
| VH-GPO 2610.14000 | Teacher tiếp quản từ failure state trong nhóm toàn thất bại, tìm handoff sớm nhất mà student tự giải được (§3.2–3.3). Rollout GRPO có vẻ bắt đầu từ đầu tác vụ. ALFWorld/WebShop | Không có curriculum start-state. Không có SFT. Không phải terminal |
| Shepherd 2605.10913 (chỉ abs) | Trace có thể đảo ngược. Meta-agent chọn điểm fork khi rollout để cải thiện credit assignment, báo "gấp đôi uplift của GRPO" trên TB 2.0 | Fork để gán công (credit assignment), không phải curriculum start-state. Có thể dùng lại làm hạ tầng snapshot |
| Per-Context Reverse Curricula 2607.26417 (chỉ abs) | Mỗi context có bộ điều khiển reset riêng, chuyển giữa start dễ và khó theo success. Robotics | Không phải LLM hay terminal |

### Đánh giá
| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 3 | "RL từ trạng thái giữa trên terminal" **đã có** (ReTerm). Phần còn mới: so SFT/RL trên cùng tập state; tách continuation/goal-extended/recovery; curriculum độ sâu trên terminal; đo Reach/Solve |
| Feasibility (≤8 GPU, 4–9B) | 3 | ReTerm (9B) và TraceGym (4B, Table 4) cho thấy RL terminal ở cỡ này làm được. Chi phí snapshot và rollout vẫn chưa có pilot. Phải tự cài state grafting |
| Impact | 3 | Kết quả phân tích hữu ích cho RTE, ReTerm và các bài sau, nhưng thiên về empirical study |
| Scoop risk | 4 | ReTerm và RTE đều có thể ra bản tiếp theo thêm RL hoặc thêm loại state. Hướng này rất đông (TraceGym, VH-GPO, Shepherd đều mới ra trong 3 tháng) |

**Verdict: THU HẸP.** Câu "Một câu" đã được viết lại ở đầu file.

Thay đổi trong câu hỏi nghiên cứu:
- RQ1 giữ nguyên, nhưng phải ghi rõ ReTerm Table 4 đã so SFT/GRPO/ReTerm-GRPO cho riêng failure state, **với dữ liệu khác nhau**. Đóng góp của ta là kiểm soát: **cùng tập state** cho SFT và RL.
- RQ2 trở thành đóng góp chính. Recovery là baseline (tái hiện ReTerm). Câu hỏi là continuation và goal-extended có thêm gì không.
- RQ3 giữ nguyên. Thêm baseline luật Threshold và Bandit của 2610.19349, áp lên state của learner.
- **RQ4 (mới):** đo transfer gap bằng phân rã Reach/Solve (2609.19636). *(Lưu ý vòng 2: frontier ℱ₂ của họ là trạng thái cách đích đúng hai hành động hợp lệ, định nghĩa được trên ALFWorld/TravelPlanner. Trên terminal không có khái niệm "còn đúng 2 hành động", nên phải tự định nghĩa lại frontier. Xem mục vòng 2.)* Ta hỏi lợi ích từ start-state giữa nằm ở Solve (giải được khi đã tới nơi) hay có lan sang Reach (tự đi tới được trạng thái đó từ E0).
- Nhánh 3 trong MVP (fork-from-failure) nên dùng đúng cấu hình ReTerm: 8 nhóm gốc + 2 nhóm recovery (§4.1), với code github.com/twothsnd/ReTerm.

Kill condition: nếu một bản ReTerm v2 hoặc RTE v2 công bố so sánh SFT/RL theo loại child trên cùng state, bỏ idea này hoặc gộp vào 07.

## Kiểm tra chéo vòng 2 (2026-12-23)
Người kiểm tra: reviewer độc lập vòng 2. Không mặc định tin vòng 1. Đã tự mở arXiv HTML/abs của từng bài trong bảng dưới. Mục nào chỉ thấy qua kết quả tìm kiếm thì ghi rõ.

### Kiểm tra sự thật
| Nhận định vòng 1 | Kết quả | Vị trí nguồn |
|---|---|---|
| ReTerm khôi phục state bằng snapshot VM, không replay | ĐÚNG ("we pause the virtual machine, take a snapshot of its running state…") | 2610.18484 §3.1 |
| ReTerm: mỗi update có 8 nhóm gốc từ s0 và 2 nhóm recovery | ĐÚNG. Mỗi nhóm 16 rollout, batch 160 | 2610.18484 §4.1 |
| Hàng đợi recovery sắp theo độ mới, không theo độ sâu | ĐÚNG. Task mới chèn đầu hàng đợi, bỏ task cũ nhất khi vượt K. Fork point: "sample one failed rollout" mỗi nhóm có thất bại. Paper không nói phân phối lấy mẫu, nên chữ "ngẫu nhiên" ở vòng 1 không kiểm được (đã sửa ở mục Bước tiếp theo) | 2610.18484 §3.2 |
| Table 4 (TB 2.0, Qwen3.5-9B): Base 20.2, SFT 25.8, GRPO 28.0, ReTerm-GRPO 34.8 | ĐÚNG về số. **Bổ sung:** "We subsequently initialize ReTerm-GRPO from the SFT checkpoint". Hàng GRPO không ghi điểm khởi tạo. Hàng SFT/GRPO không ghi tên model, chỉ suy ra từ ngữ cảnh là 9B | 2610.18484 §4.4, Table 4 |
| SFT và RL trong ReTerm không dùng cùng tập state | ĐÚNG, nhưng thiếu ý. Dữ liệu SFT **cũng lấy từ failure state**, "constructed from failures generated by a fixed base model". RL dùng "failure states generated by the evolving policy". Nghĩa là ReTerm đã so SFT với RL trên **cùng loại** state (failure), chỉ khác tập cụ thể và có lẫn yếu tố khởi tạo | 2610.18484 §3.1, §3.2 |
| Reach-or-Solve chỉ đánh giá, không huấn luyện; Reach × Solve ở Eq. 7; ALFWorld unseen Reach RL 82.5 / SFT 13.3, Solve RL 95.7 / SFT 56.5 | ĐÚNG ("without retraining them", App. B; Table 2). **Bổ sung:** frontier ℱ₂ là trạng thái cách đích đúng 2 hành động hợp lệ. Môi trường là ALFWorld và TravelPlanner, không có terminal | 2609.19636v2 §2–3, Eq. 3/4/7, Table 2, App. B |
| TraceGym: rollout bắt đầu từ trạng thái đầu đã sửa, không replay giữa quỹ đạo; Base một lần chạy 46.1–55.1% | ĐÚNG. Môi trường = tác vụ nguồn cộng một artifact văn bản trên clone sạch của e_s. Paper không mô tả replay giữa quỹ đạo | 2612.23755 §3.2, Table 3, §5.6 |
| Where-to-Start: replay prefix của guide thành công; Threshold 12–16 / 0–1 trên 16 rollout; đánh giá từ h=0; không có SFT | ĐÚNG. Bandit ở App. B.4. Baseline chỉ là GRPO/DAPO | 2610.19349 §2, App. B.4 |
| RTE chỉ SFT, không nhắc RL kể cả Limitations; TB 2.1 42.70→62.64 pass@1, 61.80→76.40 pass@4; Gen1 49.16 | ĐÚNG. **Mới:** RTE đã có **v2 (16/12/2026)**. Abstract v2 vẫn chỉ SFT ("5.8k reviewed trajectories for supervised fine-tuning"), không thêm RL. Bản HTML hiện tại không có ablation tách state grafting khỏi skill grafting | 2612.10994v2 abs; HTML Table 2, Table 6, App. D, App. E.1, Limitations |

Tóm tắt: 9/9 nhận định đúng về số liệu. 1 chi tiết không kiểm được (fork "ngẫu nhiên"). 2 chỗ vòng 1 bỏ sót và làm yếu claim (SFT của ReTerm cũng từ failure state; ReTerm-GRPO khởi tạo từ SFT). 1 lỗi vị trí nhỏ (§3 → §3.5). Không có số sai.

### Truy vấn mới (web search chế độ mở rộng, cách diễn đạt khác vòng 1)
1. `SFT vs RL trained on the same start states LLM agent intermediate states controlled comparison 2026 arXiv`
2. `intermediate checkpoint curriculum terminal agent reinforcement learning restart from mid-trajectory snapshot depth curriculum`
3. `agent RL "start state" OR "reset distribution" learner's own trajectories transfer to initial state LLM December 2026`
4. `ReTerm recovery GRPO terminal failure states follow-up continuation states fork curriculum SFT comparison`
5. `learner-guided task construction terminal agents RL instead of SFT parent selection threshold ablation pass rate 0.5` (dùng chung với 02)
6. `terminal agent task synthesis seed selection value of seed task influence learner progress December 2026 arXiv` (dùng chung với 02)
7. Semantic Scholar API, citations của ReTerm 2610.18484: chỉ có 1 bài trích, là 2610.27645 "Latent Failure, Distant Repair" (computer-use agent, không phải terminal, chỉ xem tiêu đề). Gọi API cho RTE, Envs-FORGE, Reach-or-Solve bị lỗi 429 (giới hạn tần suất), nên **chưa kiểm được** danh sách bài trích của ba bài này.

### Mối đe dọa mới
| Công trình | Đã làm | Mức đe dọa với claim thu hẹp |
|---|---|---|
| Thinking Seeds 2601.21476 (chỉ thấy qua kết quả tìm kiếm) | RL on-policy restart từ trạng thái suy luận cũ của chính model, thay phân phối start chỉ-có-prompt bằng phân phối restart. Tác giả để chọn điểm cắt thích nghi theo success làm future work | Thấp–vừa. Khái niệm "start-state lấy từ quỹ đạo learner" đã có ở reasoning, nên phải trích. Không phải agent, không phải terminal, không so SFT |
| Self-Trajectory Augmentation 2304.13424 (ICLR 2023; chỉ kết quả tìm kiếm) | Reset môi trường về state cũ của agent theo Q-function (RL cổ điển) | Thấp. Tiền lệ cần trích cùng 1707.05300 |
| SFT or RL for Tool-Calling Agents? 2609.17848 (chỉ kết quả tìm kiếm) | Nghiên cứu có kiểm soát SFT / GRPO / SFT→RL, Qwen3 0.6B–32B, tool calling | Thấp. Không dùng start-state chung, không phải terminal. Là tiền lệ về phương pháp cho RQ1 |
| Is it RL or Data? 2610.25812 (đã mở abs) | GRPO và RFT trên **cùng prompt, cùng verifier**, ba tập Easy/Mixed/Curated, Qwen3-4B-Base LoRA, tác vụ đếm tổng hợp, 3 seed mỗi nhánh. GRPO hơn RFT 10.9 điểm trên tập Curated | Vừa về phương pháp. Thiết kế "cùng dữ liệu, chỉ khác SFT/RL" đã có ở bài toán đơn bước. Ta khác ở chỗ dùng start-state giữa quỹ đạo trên terminal |
| TMin 2612.04874 (đã mở HTML) | RL cho terminal agent bằng compute học thuật (4 GPU 48 GB), TMin-4B ngang TMax-4B. Không có SFT, không rollout từ trạng thái giữa | Không đe dọa. Là hạ tầng và baseline rẻ hợp với 8 GPU |

Không tìm thấy bài nào (tính đến 2026-12-23) chạy RL hoặc SFT từ **continuation / goal-extended start-state** trên terminal, hay so SFT với RL trên **cùng một tập start-state cố định** theo từng loại state.

### Nhận định vòng 2
- Phần "recovery" gần như đã có trong ReTerm: SFT trên failure state (offline) và RL trên failure state (online), cùng benchmark và model. Kiểm soát "cùng tập state" chỉ là cải tiến nhỏ so với ReTerm ở loại này. Recovery chỉ nên giữ làm baseline tái hiện.
- Phần thật sự mới là **continuation và goal-extended** làm start-state cho RL, so với SFT trên đúng các state đó.
- Phân rã Reach/Solve không chuyển thẳng sang terminal được, vì ℱ₂ cần đếm "còn đúng 2 hành động tới đích". Thay bằng đo hai đại lượng: (a) success khi bắt đầu từ state s đã snapshot; (b) tỷ lệ rollout từ E0 tự đi tới một state "tương đương s" theo verifier trung gian, ví dụ các test con đã pass. Định nghĩa (b) là rủi ro chính về đo lường và phải chốt trong pilot.
- Luật dời độ sâu (RQ3) đã có tiền lệ gần ở Where-to-Start (prefix guide) và Depth Before Breadth. Chỉ nên là nhánh phụ.

### Verdict vòng 2: THU HẸP THÊM
**Claim đóng góp cuối (một câu):** Trên tác vụ terminal, với một tập start-state cố định lấy từ quỹ đạo của learner (snapshot một lần) và ngân sách bằng nhau, ta đo SFT trên quỹ đạo teacher so với GRPO theo từng loại start-state, gồm continuation, goal-extended và recovery (recovery là baseline tái hiện ReTerm), và tách lợi ích thành phần "giải được khi đã ở state" và phần "tự tới được state từ E0". Đây là phân tích thực nghiệm, không phải phương pháp mới.

- RQ1 và RQ2 gộp thành câu hỏi chính. RQ3 (luật độ sâu) là phụ. RQ4 thay Reach/Solve bằng cặp đo (a)/(b) ở trên. Vẫn trích 2609.19636 làm nguồn ý tưởng.
- Bỏ nhánh 6 (SFT→GRPO) khỏi MVP nếu thiếu ngân sách. Nếu giữ, thêm nhánh "SFT→GRPO chuẩn" để không lặp lại lẫn yếu tố khởi tạo như ReTerm Table 4.
- Kill condition cập nhật: RTE đã ra v2 ngày 16/12/2026 mà vẫn chỉ SFT. Nếu RTE v3 hoặc ReTerm v2 thêm RL từ continuation/goal-extended state, bỏ idea.

**Điểm tiềm năng đóng góp tổng thể: 3/5.** Câu hỏi rõ và đo được, nhưng đây là empirical study ở hướng rất đông, và phải tự cài state grafting.
**Venue thực tế:** workshop agent/RL ở NeurIPS hoặc ICLR là chắc nhất. Findings ACL/EMNLP nếu khác biệt giữa các loại state vượt nhiễu giữa seed rõ ràng. Hội nghị chính khó, trừ khi kết quả trái trực giác (ví dụ continuation có hại cho RL).

`status` giữ nguyên `scoping`.
