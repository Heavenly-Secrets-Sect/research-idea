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
**Bản thu hẹp (2026-12-22, sau kiểm tra novelty vòng 1):** Trên tác vụ terminal, so sánh có kiểm soát (cùng tập start-state, cùng ngân sách) giữa SFT và GRPO khi start-state lấy từ quỹ đạo của learner, **tách theo loại start-state** (continuation, goal-extended, so với recovery/failure-fork kiểu ReTerm), cùng một luật dời độ sâu theo success. Transfer gap về E0 được đo bằng phân rã **Reach/Solve** (mượn giao thức checkpoint handoff của 2609.19636), không chỉ bằng pass@1 cuối. Đóng góp chính là phân tích thực nghiệm. Ta không nhận là người đầu tiên chạy RL từ trạng thái giữa trên terminal, vì ReTerm đã làm việc đó với failure state.

~~Bản cũ:~~ ~~Dùng các trạng thái giữa quỹ đạo mà RTE đã "ghép" (continuation, recovery, goal-extended) làm **phân phối trạng thái khởi đầu (start-state distribution)** cho GRPO, kèm một luật **reverse curriculum** đơn giản dời điểm bắt đầu lùi dần về E0. So sánh có kiểm soát với SFT trên quỹ đạo solver (cách RTE làm), GRPO từ E0, và fork-from-failure (ReTerm), trên cùng một pool tác vụ terminal. Câu hỏi chính: lợi ích học được ở trạng thái giữa có **chuyển giao** về lúc chạy tác vụ đầy đủ từ E0 không, và loại child nào chuyển giao tốt dưới RL so với SFT.~~ (đổi vì ReTerm đã có RL fork-from-failure và so SFT/GRPO/ReTerm-GRPO ở Table 4; xem mục kiểm tra novelty bên dưới).

## Động lực và gap
- RTE (2612.10994) chỉ dùng SFT trên 5.8k quỹ đạo solver, dù mọi tác vụ đều có verifier thực thi được, tức là có sẵn reward kiểm chứng (verifiable reward). Paper không nhắc tới RL, kể cả trong phần Limitations (§Limitations chỉ bàn về ảnh hưởng của seed pool). Kết quả gốc: Terminal-Bench 2.1 pass@1 từ 42.70 lên 62.64, pass@4 từ 61.80 lên 76.40 (Table 2); sau Gen1 là 49.16 (Table 6).
- State grafting (§3, child bắt đầu từ trạng thái giữa quỹ đạo của learner) về bản chất là một **start-state curriculum**, gần với Reverse Curriculum Generation (Florensa et al., 1707.05300) và R³ (2402.05808). RTE có trích Go-Explore nhưng không đặt state grafting vào khung reverse curriculum, và không có ablation tách state grafting khỏi skill grafting.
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
- [x] Đọc toàn văn ReTerm (2610.18484): fork từ một failure rollout lấy mẫu ngẫu nhiên, không có curriculum độ sâu, đánh giá trên benchmark đầy đủ (xem mục kiểm tra novelty). Code chưa đọc.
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
| **ReTerm 2610.18484** (mối đe dọa lớn nhất) | ReTerm-GRPO fork từ failure state của chính policy đang học. Khôi phục bằng snapshot VM, không replay (§3.1). Mỗi update gồm 8 nhóm gốc từ s0 và 2 nhóm recovery (§4.1). Hàng đợi recovery sắp theo độ mới, không theo độ sâu (§3.2). Table 4 trên TB 2.0 với Qwen3.5-9B: Base 20.2, SFT 25.8, GRPO 28.0, ReTerm-GRPO 34.8. Đánh giá trên benchmark đầy đủ (Table 1) | Chỉ có failure state, không có continuation hay goal-extended. Không có curriculum theo độ sâu fork. SFT (dữ liệu teacher ReTerm-10K) và RL **không dùng cùng tập state** (§3.1 so với §3.2). Không đo riêng success từ state fork so với từ E0 |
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
- **RQ4 (mới):** đo transfer gap bằng phân rã Reach/Solve (2609.19636). Ta hỏi lợi ích từ start-state giữa nằm ở Solve (giải được khi đã tới nơi) hay có lan sang Reach (tự đi tới được trạng thái đó từ E0).
- Nhánh 3 trong MVP (fork-from-failure) nên dùng đúng cấu hình ReTerm: 8 nhóm gốc + 2 nhóm recovery (§4.1), với code github.com/twothsnd/ReTerm.

Kill condition: nếu một bản ReTerm v2 hoặc RTE v2 công bố so sánh SFT/RL theo loại child trên cùng state, bỏ idea này hoặc gộp vào 07.
