---
title: "State grafting làm start-state cho RL: học từ trạng thái giữa quỹ đạo có chuyển giao về tác vụ đầy đủ không?"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: seed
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
Dùng các trạng thái giữa quỹ đạo mà RTE đã "ghép" (continuation, recovery, goal-extended) làm **phân phối trạng thái khởi đầu (start-state distribution)** cho GRPO, kèm một luật **reverse curriculum** đơn giản dời điểm bắt đầu lùi dần về E0. So sánh có kiểm soát với SFT trên quỹ đạo solver (cách RTE làm), GRPO từ E0, và fork-from-failure (ReTerm), trên cùng một pool tác vụ terminal. Câu hỏi chính: lợi ích học được ở trạng thái giữa có **chuyển giao** về lúc chạy tác vụ đầy đủ từ E0 không, và loại child nào chuyển giao tốt dưới RL so với SFT.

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
- [ ] Đọc toàn văn ReTerm (2610.18484) và code github.com/twothsnd/ReTerm: họ chọn điểm fork thế nào, có curriculum độ sâu không, có đánh giá từ E0 không.
- [ ] Đọc §3.3 và Algorithm 1 của TraceGym, phần movement rule của 2610.19349.
- [ ] Pilot: 50 tác vụ TMax, Qwen3.5-4B, đo tỷ lệ replay tất định và throughput rollout trên 8 GPU.
- [ ] Chốt luật dời độ sâu (ngưỡng success, bước dời) trước khi chạy, để tránh chỉnh tham số sau khi đã thấy kết quả.
