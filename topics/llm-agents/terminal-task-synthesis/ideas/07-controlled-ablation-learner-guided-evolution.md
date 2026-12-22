---
title: "Lợi ích của Recursive Task Evolution đến từ đâu? Ablation có kiểm soát, cân bằng lượng dữ liệu, ở mô hình 4–9B"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T1, T8]
tags: [terminal-agents, task-synthesis, ablation, reproducibility, sft, small-models, evaluation-methodology]
target_venue: "Findings ACL/EMNLP, hoặc track reproducibility / workshop về agent (ví dụ COLM workshop)"
repo:
---

# Lợi ích của RTE đến từ đâu: ablation có kiểm soát ở quy mô nhỏ

## Một câu
*(Sửa sau kiểm tra novelty vòng 1, 2026-12-22. Bản cũ hứa "ablation từng thành phần + nhiều benchmark, nhiều scaffold"; bản mới thu hẹp, xem mục cuối file.)*

*(Vòng 2, 2026-12-23: thu hẹp thêm. Phép so chính đổi thành "tín hiệu từ chính learner" so với "độ khó do teacher hay solver ngoài hiệu chỉnh" (vì CalibForge 2608.06352). Grafting hạ xuống phân tích phụ. Câu khẳng định cuối nằm ở mục "Kiểm tra chéo vòng 2".)*

Ở learner Qwen3.5-4B (9B chỉ chạy các nhánh chính), với SFT và **cùng số assistant-loss token**, ta đo xem cách chọn parent theo learner của RTE (arXiv 2612.10994) có hơn chọn ngẫu nhiên và chọn chỉ theo độ khó không, toán tử nào (skill grafting hay state grafting kiểu recovery) mang lại mức tăng, và task dẫn hướng bởi learner này có giúp learner khác cỡ như giúp chính nó không. Thiết kế được đăng ký trước, có phân tích độ mạnh thống kê (power), nên một kết quả null cũng báo cáo được.

## Động lực và gap
- **T1, không gán được lợi ích cho thành phần nào.** RTE không có ablation skill-only, state-only, random-parent hay bỏ learner guidance, và cũng không có baseline cân bằng lượng dữ liệu. Các phép so sánh gần nhất là base model, RST-27B (khoảng 10.8k mẫu so với 5.8k của RTE) và checkpoint Gen1 với Gen2 (Bảng 2, Bảng 6, §5.1 của RTE; đã kiểm tra trên bản HTML v2 ngày 2026-12-22). Gen1 cho pass@1 49.16, Gen2 cho 62.64 trên TB 2.1 (Bảng 6). *(Đã sửa vòng 2.)* Chú thích Bảng 6 ghi khoảng 2.300 trong 5.8k trajectory SFT cuối cùng đến từ task dựng ở Gen2, tức là một tập con của 5.8k, không phải "thêm 2.300 trajectory". Dù vậy, checkpoint Gen2 vẫn vừa có task "tiến hóa thêm một vòng" vừa có nhiều dữ liệu hơn checkpoint Gen1 (số mẫu chính xác của Gen1 chưa kiểm), nên vẫn không tách được hai nguyên nhân này.
- **T8, chỉ một benchmark, một base model, một scaffold.** Đánh giá chính chỉ dùng Terminal-Bench 2.1 (89 task, 4 seed ghép cặp), base Qwen3.5-27B và scaffold Terminus-2 trong Harbor. Các dòng baseline khác trong Bảng 2 lấy từ paper khác, chạy trên scaffold khác (BashAgent, Vanillux2Agent...). Phần về Qwen3.5-9B (§5.2) chỉ là phân tích định tính 19 cặp mô hình–task (13 task khác nhau) trên các checkpoint 9B fine-tune bằng **TMax, SWE-Smith, Terminal-Lego và RST** *(đã sửa vòng 2; bản cũ ghi chỉ checkpoint TMax)*. Không có mô hình 9B nào được huấn luyện bằng dữ liệu RTE.
- **Có tiền lệ cho thiết kế cân bằng ngân sách.** RST (2608.05466, §5.6, Bảng 5) cân bằng 36.363.275 assistant-loss token cho sáu bộ dữ liệu trên cùng base Qwen3.5-27B. Kết quả: RST-only 46.82 ± 1.30, các bộ công khai khác 39.70–42.70, base 41.20 ± 1.72 trên TB2. Nhưng RST **không** so dữ liệu đệ quy với dữ liệu một vòng ở cùng ngân sách: Bảng 3 chỉ đo tỷ lệ qua validation. TraceGym (2612.23755, Bảng 3) có control "cùng 225 task nhưng không chỉnh sửa", và tự nhận các chênh lệch của nó "consistent in direction rather than individually significant". Điều này cho thấy ở quy mô này phải chú ý đến phương sai.
- **Vì sao nhóm đại học làm được.** Muốn trả lời "learner guidance có thật sự cần không" thì không cần quy mô 27B với ngữ cảnh 262k. Câu hỏi là quan hệ nhân quả giữa các thành phần, và ta trả lời được ở 4–9B nếu thiết kế thí nghiệm chặt.

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1 (chọn parent).** Khi cân bằng token, chọn parent theo learner (teacher pass ≥ 1 và learner pass@k < 1/2) có tốt hơn chọn ngẫu nhiên, hay tốt hơn chỉ lọc theo độ khó của teacher?
   - H1: có, nhưng mức tăng nhỏ hơn nhiều so với mức RTE báo cáo cho toàn hệ thống. Phần lớn lợi ích đến từ việc có thêm trajectory của teacher (distillation), không phải từ cơ chế chọn.
2. **RQ2 (toán tử sinh con).** Skill grafting, state grafting (continuation, recovery, goal-extended) và cả hai đóng góp bao nhiêu? Với learner nhỏ, loại state grafting nào hữu ích nhất?
   - H2: với learner 4B, state grafting kiểu recovery đóng góp nhiều nhất. Lý do: ReTerm (2610.18484) cho thấy huấn luyện khôi phục lỗi giúp mạnh mô hình 9B, và 2610.05831 cho thấy horizon ngắn khiến agent dừng quá sớm.
3. **RQ3 (learner-specific hay chỉ là độ khó).** Task được evolve theo lỗi của learner A có giúp learner B (khác kích thước) ngang như giúp A không?
   - H3: nếu task tối ưu cho 9B giúp 4B gần bằng task tối ưu cho chính 4B, thì "learner-guided" thực chất chỉ là "chọn task khó vừa phải", không phải cá nhân hóa theo learner.
4. **RQ4 (tổng quát hóa).** Kết luận ở RQ1–3 có giữ nguyên khi đổi benchmark và đổi scaffold không?

## Công trình gần nhất và khác biệt
(Tra ngày 2026-12-22 qua web search và trang abs/HTML trên arXiv. Chưa thấy bản tái hiện, phê bình hay ablation độc lập nào của RTE. Paper mới đăng khoảng hai tuần, v2 ngày 2026-12-16.)

| Công trình | Đã làm | Ta thêm |
|---|---|---|
| RTE (2612.10994) | Chọn parent theo learner, cộng skill grafting và state grafting. Qwen3.5-27B, TB 2.1, Terminus-2 | Ablation từng thành phần, baseline cân bằng token, learner 4B/9B, nhiều benchmark và scaffold |
| RST (2608.05466) | Tổng hợp đệ quy từ seed. Cân bằng token với 6 bộ dữ liệu công khai (§5.6, Bảng 5) | Ta cân bằng token **giữa các biến thể của cùng một pipeline** (evolve và không evolve). Ở RST thì cân bằng giữa các bộ dữ liệu khác nhau |
| TraceGym (2612.23755) | Sinh môi trường từ lỗi của learner, RL. Có control "task gốc không sửa", có Qwen3.5-4B, có đánh giá OOD (Bảng 2–5) | Ta làm SFT theo kiểu RTE với state grafting, so trực tiếp với chọn ngẫu nhiên, và kiểm tra tính learner-specific (RQ3) |
| OpenThoughts-Agent (2606.24855) | Hơn 100 ablation có kiểm soát về nguồn task và độ đa dạng | Họ không nghiên cứu cơ chế chọn task theo learner hay grafting |
| EvoSyn (2610.12593), LEARNWEAK (2605.28775) | Tổng hợp theo phản hồi learner, trên τ²-Bench và computer-use | Miền khác (không phải terminal). Ablation phản hồi learner chưa rõ ràng trong abstract |

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:**
  - Seed pool công khai: FACET-Terminal-Tasks-6k, một phần TMax-SFT/TMax-15K, Nemotron-Terminal-Corpus (phần skill-based). Lấy khoảng vài trăm seed có verifier chạy được.
  - Thư viện skill: dùng bản công khai nếu RTE phát hành (cần kiểm tra). Nếu không có, tự dựng từ skill của Terminal-World hoặc FACET.
  - Chỉ chạy **một thế hệ** để giữ chi phí thấp. Sau đó mở rộng sang hai thế hệ cho cấu hình tốt nhất.
  - Teacher: một mô hình open-weight qua API, giữ cố định cho mọi nhánh. Lưu ý 2606.03461: chọn teacher ảnh hưởng mạnh tới chất lượng học trò, nên không được đổi teacher giữa các nhánh.
- **Mô hình:** learner và student là Qwen3.5-4B và Qwen3.5-9B. Ngữ cảnh SFT giới hạn 32k–64k token. Cắt bớt hoặc chọn prefix theo cách của 2610.05831, nơi horizon 12K đã cho kết quả tốt hơn 16K trên Terminal-Bench. Cách cắt giữ giống nhau cho mọi nhánh.
- **Các nhánh (mọi nhánh có cùng số assistant-loss token):**
  - A0: base model, không SFT.
  - A1: không evolve. Chỉ thu thêm trajectory của teacher trên seed và lặp mẫu cho đủ token. Đây là baseline cân bằng dữ liệu.
  - A2: chọn parent ngẫu nhiên, cộng skill grafting và state grafting.
  - A3: chọn parent chỉ theo độ khó của teacher, bỏ điều kiện về learner.
  - A4: chọn theo learner, chỉ dùng skill grafting.
  - A5: chọn theo learner, chỉ dùng state grafting. Tách thêm ba loại continuation, recovery, goal-extended nếu đủ ngân sách.
  - A6: RTE-lite đầy đủ.
  - A7 (cho RQ3): task do learner 9B dẫn hướng, dùng để huấn luyện 4B, và ngược lại.
- **Metric:**
  - pass@1 và pass@4 với unbiased estimator, như RTE.
  - Khoảng tin cậy 95% bằng paired bootstrap trên task, cộng phân tích phương sai theo seed. Báo cáo cả phương sai do chọn task, vì thêm seed không làm giảm được phần này (xem 2602.22953, 2603.23749; chưa mở toàn văn).
  - Ngoài ra: tỷ lệ task mới giải được so với base, độ dài trajectory, và tỷ lệ khôi phục sau lỗi.
- **Benchmark:**
  - Terminal-Bench 2.1 (89 task) với ít nhất 5 seed.
  - TerminalWorld-Verified (200 task, TraceGym dùng làm OOD).
  - OpenThoughts-TBLite, rẻ hơn, hợp cho mô hình nhỏ.
  - Một tập con SWE-bench Verified để kiểm tra chuyển giao chéo miền.
- **Scaffold:** Terminus-2 (Harbor) và thêm một scaffold khác, ví dụ mini-SWE-agent.
- **Điểm tham chiếu đã công bố (chỉ để định hướng, không dùng làm baseline so trực tiếp):** Qwen3.5-4B đạt 17.2% trên TB 2.1 và 18.0% trên TerminalWorld-Verified (TraceGym, Bảng 2). Ở mức base này, ngưỡng "learner pass@k < 1/2" có thể làm gần như mọi parent đều đạt điều kiện. Cần đo phân bố pass rate trước, và nếu cần thì thử thêm ngưỡng khác (biến phụ).

## Rủi ro, chi phí, đạo đức
- **Tín hiệu bị phương sai che mất.** TB 2.1 chỉ có 89 task. TraceGym ghi base một lần thử dao động 46.1–55.1% (Bảng 3, mô hình 27B). Giảm thiểu bằng nhiều seed, thêm benchmark, và đăng ký trước giả thuyết cùng tiêu chí phân tích trước khi chạy.
- **Chi phí xây task.** RTE tốn 222.0k input token mỗi case, so với 10.6k của bản tái hiện Nemotron-Terminal (Bảng 8). Bản thu nhỏ cần giới hạn số lượt agent. Phải ghi lại chi phí thật, vì kết quả này cũng phục vụ idea 08.
- **GPU.** Tối đa 8 GPU. Với 9B và ngữ cảnh 32–64k, số lượt SFT bị giới hạn. Ước lượng GPU-hour sau pilot và không cam kết số trước. Nếu thiếu, ưu tiên chạy đủ các nhánh ở 4B, còn 9B chỉ chạy A0, A1, A2, A6.
- **Môi trường không tái lập được.** Docker, mạng, phiên bản gói có thể khác nhau giữa các lần chạy. Ghi lại digest của image.
- **Đạo đức.** Chỉ dùng dữ liệu và task công khai, chạy trong sandbox. Không thu dữ liệu người dùng.

## Bước tiếp theo
- [ ] Đọc toàn văn RTE, phần Appendix D–E và đoạn cuối chưa đọc hết (khoảng từ ký tự 100k trở đi của bản HTML). Kiểm tra code, thư viện 517 skill và prompt của các agent xây dựng có được công bố không.
- [ ] Đọc §5.6 của RST và Bảng 3 của TraceGym để học cách cân bằng token và thiết kế control.
- [ ] Pilot: 50 seed, learner 4B, đo phân bố pass@k và tỷ lệ xây task thành công, ghi chi phí token và GPU-hour.
- [ ] Viết bản đăng ký trước (pre-registration) gồm H1–H3, các nhánh và kiểm định thống kê.

## Kiểm tra novelty vòng 1 (2026-12-22)

**Người kiểm:** reviewer phản biện (subagent). **Phạm vi:** web search (standard và extended), trang abs/HTML trên arXiv, arXiv API qua trang abs, project page. Tra từ 2026-12-22 đến 2026-12-23.

### Truy vấn đã chạy
1. `Recursive Task Evolution terminal agents 2612.10994 reproduction ablation` (extended)
2. `ablation learner-guided task synthesis random parent selection data-matched baseline agent SFT` (extended)
3. `random vs targeted task generation agent training weakness-targeted synthetic tasks controlled comparison 2026` (extended)
4. `compute-matched comparison terminal task synthesis pipelines small models 4B 8B transfer benchmarks scaffold` (extended)
5. `terminal agent SFT data cross-scaffold transfer Terminus-2 mini-swe-agent generalization small models study` (extended)
6. `are learner-specific curricula transferable across model sizes synthetic agent tasks generated for one model train another` (extended)
7. `"state grafting" OR "skill grafting" terminal agent` (extended)
8. `openreview ICLR 2027 terminal agent task synthesis data recipe ablation controlled` (standard)
9. `"Recursive Task Evolution" Li 2026 terminal cited OR critique OR replication December 2026` (extended)
10. `AutoMaster autonomous post-training ... 2611.26510`, `AutoEnvScaling ... arXiv` (standard, để lấy ID)

**Kết quả về RTE:** chưa thấy bản tái hiện, phê bình hay ablation độc lập nào của RTE (truy vấn 1, 7, 9). Không tìm thấy trang OpenReview liên quan (truy vấn 8). Chỉ thấy các trang tổng hợp (hyper.ai, AGI Hunt, opentrain.ai) tóm tắt lại abstract.

### Công trình gần nhất
✓ = đã đọc toàn văn HTML/PDF (có thể bị cắt phần cuối, ghi rõ); (abs) = chỉ đọc abstract.

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| TraceGym 2612.23755 ✓ (đọc cả phụ lục D) | Sinh môi trường từ lỗi của Qwen3.6-27B, RFT rồi curriculum GRPO, không dùng teacher. Control ở Bảng 3: RFT-only 51.9, task gốc không sửa 51.9, uniform curriculum 53.9, so với full 56.2 trên TB2.1. Tác giả nói các chênh lệch nằm trong nhiễu (base một lần thử dao động 46.1–55.1). Qwen3.5-4B học bằng GRPO trên pool dựng từ lỗi của **27B**: 17.2→20.2 (TB2.1), 18.0→22.5 (TW) (Bảng 2, 4). Chỉ một seed huấn luyện, một scaffold (Terminus-2) | RL, không phải SFT. Không có nhánh chọn ngẫu nhiên hay cân bằng token. Không so "pool dựng từ lỗi của 4B" với "pool dựng từ lỗi của 27B", nên chưa trả lời RQ3. Không có state grafting |
| AutoEnvScaling 2610.14163 ✓ (PDF trên project page microsoft.github.io/Orchard-Agentic; *vòng 2 đã mở trang abs arXiv*: ID đúng, nộp 2026-10-09) | Proposer đọc rollout của solver để sinh môi trường RL. Bảng 3: cùng số bước huấn luyện, **bỏ solver trajectory khỏi workspace của proposer** làm Qwen3.5-35B-A3B giảm 3.6 điểm (GPT-5.6-sol) và 6.7 điểm (Claude Opus 5), còn 35.3 và 32.6, so với Tmax 34.6 và 35.5. Qwen3.5-9B: base 19.1, Tmax 27.2/29.2, AutoEnvScaling 33.5/36.6 | Đây là **ablation "có/không có phản hồi learner" gần nhất** trong miền terminal, nên H1 không còn hoàn toàn mới. Nhưng: RL, cân bằng theo số bước chứ không theo token, ablation chỉ ở 35B-A3B, không có nhánh chọn ngẫu nhiên hay chỉ theo độ khó, không có toán tử grafting |
| LearnWeak 2605.28775 ✓ (đọc đến khoảng 100k ký tự) | Computer-use (OSWorld), student EvoCUA-8B và OpenCUA-7B. Bảng 6, cùng ngân sách trajectory: zero-shot 40.69, one-shot 48.82, lặp nhưng không có weakness report 45.74, đầy đủ 55.20. Bảng 3: dữ liệu sinh theo lỗi của chính student thắng ở 7/8 so sánh với dữ liệu sinh cho student khác | **Đã trả lời RQ1 và RQ3 ở miền CUA** (có lợi, và có tính đặc thù theo learner). Ở terminal thì chưa ai làm. Khác thêm: họ dùng LoRA, task ngắn, ngân sách rất nhỏ (22–52 trajectory mỗi domain, App. B.3) |
| AutoMaster 2611.26510 ✓ | Qwen3.5-4B/9B, TB2.1, giữ cố định teacher, pool 1.000 task, 512 trajectory. Bảng 1/A4: 4B base 15.73, Vanilla SFT 22.47, Task-Matched SFT 17.98, AutoMaster 28.09. 9B lần lượt 25.47, 26.59, 27.72, 35.58. CI bootstrap ở mục A.6 | Không sinh task mới, chỉ định hình lại demonstration và chọn trajectory. Cân bằng theo số trajectory chứ không theo token. Nhưng là **điểm tham chiếu tốt cho phương sai ở 4B/9B trên TB2.1** (SD qua 3 lượt đánh giá trên TB2.1 là 0.65–2.59 điểm theo Bảng 1/A4; *đã sửa vòng 2*, bản cũ ghi "khoảng 1–3.4" mà không thấy con số 3.4 ở các dòng TB2.1) |
| RST 2608.05466 ✓ (đọc đến khoảng 100k ký tự) | §5.6, Bảng 5: cân bằng 36.363.275 token giữa 6 bộ dữ liệu trên Qwen3.5-27B. Bảng 3 là ablation 2×2 (đệ quy hay không, instruction-first hay solution-first), nhưng chỉ đo tỷ lệ qua validation. Không có so sánh đệ quy với một vòng ở cùng ngân sách huấn luyện. Không có mô hình 4–9B | Xác nhận lại: còn trống phép so "evolve và không evolve trong cùng pipeline, cùng token" |
| OpenThoughts-Agent 2606.24855 ✓ (đọc đến khoảng 100k ký tự) | Hơn 100 ablation trên Qwen3-8B, 10K trajectory mỗi bộ. §3.3: viết lại, ghép, làm khó task **không hơn** baseline giữ nguyên. §3.4: lọc theo độ khó (số token GPT-5 cần) cho khoảng +3 điểm. §3.6: lọc theo số lượt so với subsample ngẫu nhiên ở cùng khoảng 145M token cho +3.5 điểm | Không có chọn task theo learner. Kết quả §3.3 là bằng chứng ngược với RTE (augmentation không giúp ở 8B), nên đáng đưa vào giả thuyết đối chứng. Nhánh A3 (chỉ theo độ khó) của ta tương ứng với §3.4 |
| NexForge 2607.14186 ✓ (đọc đến khoảng 100k ký tự) | Ablation cùng 2.000 task, cùng SFT, trên Qwen3.5-35B-A3B (Bảng 6; *đã sửa vòng 2*: Bảng 5 là độ tương thích directive, không phải ablation. Dấu ± được gọi là SD ở chú thích Bảng 3 nhưng là CI 95% ở Bảng 11, paper không thống nhất): đầy đủ 43.8 ± 4.3, bỏ profile 40.2 ± 5.0, bỏ scenario 42.7 ± 4.2 trên TB2.0 | Không dẫn hướng theo learner. SD khoảng 4–5 điểm cho thấy phải tính power trước |
| Terminal-Lego/EGS 2606.03461 ✓ (đọc đến khoảng 100k ký tự) | Qwen3-8B/32B. Bảng 1: teacher mạnh hơn không cho student tốt hơn. Bảng 5: chọn theo TOR với chọn ngẫu nhiên, 1.1K trajectory: 14.6 so với 13.8 (32B), 7.5 so với 7.1 (8B) | Chọn trajectory theo đặc tính, không chọn task theo learner. Xác nhận teacher phải giữ cố định giữa các nhánh |
| CoTrace 2610.10426 ✓ (đọc đến khoảng 100k ký tự) | Qwen3.5-4B/9B. Mức tăng SFT phụ thuộc harness: trên TB2.1, checkpoint SFT 18.3 ± 2.5 so với base 18.7 ± 1.5 (§4.3). SWE-bench Lite: SFT 24.7% dưới mini-swe-agent, 35.0% dưới harness đồng tiến hóa, base 37.3% (*đã sửa vòng 2*: 37.3% là base cộng harness nó chọn; base dưới mini-swe-agent là 34.7%) | Làm RQ4 cũ (đổi scaffold) mất tính mới, nhưng là lý do bắt buộc phải báo cáo theo nhiều scaffold |
| Trajectory2Gym 2610.33568 (abs + snippet) | Tool-use, chọn theo cấu trúc so với ngẫu nhiên ở cùng token mục tiêu, 8B, mỗi nhánh chạy một lần | Miền khác |
| Auditing the Product, Not the Recursion 2610.27610 (abs) | Mã hóa 114 nghiên cứu RSI. Trong 26 nghiên cứu nói "quy trình cải tiến tốt hơn", chỉ 4 nghiên cứu so ở cùng điểm xuất phát và cùng ngân sách | Ủng hộ động lực phương pháp luận của idea này (có thể trích dẫn) |

ID có dấu `?` trước đây, nay đã kiểm trên trang abs arXiv: LearnWeak 2605.28775 ✓ (tiêu đề "Learn from Weaknesses: Automated Domain Specialization for Small Computer-Use Agents"). EvoSyn 2610.12593 vẫn chưa kiểm.

### Đánh giá
| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 3 | Chưa ai ablation RTE hay state grafting. Nhưng câu hỏi chung "phản hồi learner có giúp không, có đặc thù theo learner không" đã có câu trả lời một phần: AutoEnvScaling (terminal, RL, 35B-A3B), LearnWeak (CUA, có cả cross-student), TraceGym (control nằm trong nhiễu). Phần còn mới là: SFT, cân bằng token, toán tử grafting, 4B/9B, và phép thử chéo learner trong miền terminal |
| Feasibility (≤ 8 GPU, 4–9B) | 3 | SFT 4B ở 32–64k ngữ cảnh làm được. Phần tốn là dựng task: RTE tốn 222.0k input token mỗi case (Bảng 8 của RTE), và cần rollout của learner để chọn parent. Với 7 nhánh × ≥ 5 seed × 2–3 benchmark, khối lượng đánh giá lớn. Nên giới hạn 9B ở 3–4 nhánh |
| Impact | 3 | Hữu ích cho cộng đồng (track reproducibility, Findings, workshop). Một kết quả null có đủ power cũng có giá trị, vì TraceGym và OpenThoughts-Agent §3.3 đều gợi ý khả năng này |
| Scoop risk | 4 | Nhóm RTE có thể thêm ablation ở v3 hoặc bản hội nghị. Nhiều nhóm (Salesforce, Microsoft, RUC) đang ra bài cùng hướng hằng tháng. Câu hỏi về Qwen3.5-4B/9B trên TB2.1 đang rất đông |

### Kết luận: THU HẸP
- **Bỏ khỏi đóng góp chính:** RQ4 ("kết luận có giữ khi đổi benchmark, đổi scaffold"). CoTrace đã cho thấy mức tăng SFT phụ thuộc harness. Ta vẫn đánh giá trên ≥ 2 benchmark và 2 scaffold, nhưng coi đó là yêu cầu báo cáo, không phải câu hỏi nghiên cứu.
- **Đổi H1:** không còn là giả thuyết mới. Viết lại thành một kiểm định so với AutoEnvScaling và LearnWeak: "phản hồi learner còn giúp hay không khi chuyển sang SFT, cân bằng token, learner 4B ở terminal".
- **Câu hỏi nghiên cứu sau khi sửa:**
  1. **RQ1′ (giữ, viết lại):** Ở cùng số assistant-loss token, chọn parent theo learner (A6) có hơn chọn ngẫu nhiên (A2) và hơn chọn chỉ theo độ khó với teacher (A3, tương ứng bộ lọc độ khó ở OpenThoughts-Agent §3.4) không? Đặt trước hiệu ứng nhỏ nhất cần phát hiện (MDE) và số seed cần để đạt power 0.8, dựa trên SD đã công bố (AutoMaster Bảng A4, NexForge Bảng 5).
  2. **RQ2′ (giữ, thu hẹp):** So skill grafting (A4) với state grafting (A5), và trong state grafting so recovery với continuation. Bỏ goal-extended nếu thiếu ngân sách.
  3. **RQ3′ (giữ, là điểm khác biệt mạnh nhất):** Ma trận 2×2, pool dẫn hướng bởi learner {4B, 9B} × student {4B, 9B}, ở cùng token. TraceGym chỉ có một ô (lỗi 27B → học 4B, RL). LearnWeak làm ở CUA. Ở terminal chưa ai làm đủ ma trận.
  4. ~~RQ4~~ → yêu cầu báo cáo (TB2.1, TerminalWorld-Verified, TBLite; Terminus-2 và mini-swe-agent).
- **Câu khẳng định đóng góp còn lại:** "Thí nghiệm có kiểm soát đầu tiên, cân bằng token, với SFT, về cách chọn parent theo learner và các toán tử grafting của RTE ở learner 4–9B. Gồm phép thử chéo learner trong miền terminal, có đăng ký trước và phân tích power." Câu này đúng tại ngày tra 2026-12-22/23.
- **Việc cần làm ngay:** (a) kiểm tra RTE có công bố code, thư viện 517 skill, prompt không; nếu không, ghi rõ là tái hiện lại (reimplementation). (b) Tính MDE từ SD đã công bố trước khi chốt số seed. (c) Theo dõi v3 của 2612.10994 hằng tuần.

## Kiểm tra chéo vòng 2 (2026-12-23)

**Người kiểm:** reviewer độc lập vòng 2 (subagent), không dựa vào kết luận vòng 1. **Phạm vi:** trang abs và HTML trên arXiv (mở trực tiếp), web search chế độ extended. Semantic Scholar API trả lỗi 429 khi tra danh sách paper trích dẫn TraceGym, LearnWeak và AutoEnvScaling, nên phần "ai trích dẫn" chỉ tra được qua web search. Với RTE 2612.10994, API trả về 0 citation.

### Kiểm tra số liệu của vòng 1
| Nhận định vòng 1 | Kết quả | Vị trí nguồn |
|---|---|---|
| AutoEnvScaling có ID arXiv 2610.14163 (vòng 1 chưa mở trang abs) | ĐÚNG. Tiêu đề "AutoEnvScaling: Automating the Data Flywheel with Terminal Agents", Yu, Peng, … Gao, nộp 2026-10-09 | arxiv.org/abs/2610.14163 |
| AutoEnvScaling, Bảng 3: bỏ solver feedback làm 35B-A3B giảm 3.6 và 6.7 điểm, còn 35.3 và 32.6, so với Tmax 34.6 và 35.5. 9B: base 19.1, Tmax 27.2/29.2, AutoEnvScaling 33.5/36.6. Cân bằng theo số bước | ĐÚNG. Full 38.9/39.3, bỏ feedback 35.3/32.6 (avg@5, kèm ±CI). Chú thích ghi "matched training steps", không cân bằng token | Bảng 3, Hình 1, HTML 2610.14163 |
| LearnWeak, Bảng 6: zero-shot 40.69, one-shot 48.82, lặp không có weakness report 45.74, đầy đủ 55.20, cùng ngân sách trajectory | ĐÚNG. Đáng chú ý: bản lặp không có weakness report (45.74) còn **thấp hơn** bản one-shot (48.82) | Bảng 6, §5; ngân sách 22/52/32/38 trajectory mỗi domain ở App. B.3 |
| LearnWeak, Bảng 3: dữ liệu từ lỗi của chính student thắng ở 7/8 | ĐÚNG nếu đếm theo ô (2 student × 4 domain; ngoại lệ là EvoCUA-8B trên VSCode: 72.46 so với 73.91). Paper không tự nêu con số đếm này. Nếu đếm theo từng cặp so sánh thì là 13/14. Huấn luyện bằng LoRA (rank 32) | Bảng 3, §5.1, App. B.1 |
| TraceGym, Bảng 3: RFT-only 51.9, task gốc không sửa 51.9, uniform 53.9, full 56.2; base một lần thử 46.1–55.1; "consistent in direction rather than individually significant" | ĐÚNG, gồm cả câu trích. Trên TerminalWorld-Verified: 46.0, 47.0, không đánh giá, 50.0 | Bảng 3, HTML 2612.23755 |
| TraceGym: Qwen3.5-4B 17.2→20.2 (TB2.1), 18.0→22.5 (TW); không so pool dựng từ lỗi 4B với pool dựng từ lỗi 27B | ĐÚNG. 4B chỉ học GRPO một vòng, không RFT, trên pool dựng từ lỗi của Qwen3.6-27B | Bảng 2, 4 |
| CoTrace: phụ thuộc harness; TB2.1 SFT 18.3 ± 2.5 so với base 18.7 ± 1.5; SWE-bench Lite 24.7% / 35.0% / base 37.3% | ĐÚNG một phần. 37.3% là base cộng harness nó chọn; base dưới mini-swe-agent là 34.7%. §4.3 không ghi kích thước mô hình cho phần chuyển giao (mô hình chính là 9B). Đã sửa ở bảng vòng 1 | §4.3, HTML 2610.10426 |
| AutoMaster, Bảng A4: SD khoảng 1–3.4 | SAI một phần. Trên TB2.1, SD qua 3 lượt đánh giá là 0.65–2.59. Các số trung bình (4B 15.73/22.47/17.98/28.09; 9B 25.47/26.59/27.72/35.58), teacher cố định, 1.000 task và 512 trajectory đều đúng. Đã sửa | Bảng 1, A4, A.6 của 2611.26510 |
| NexForge, Bảng 5: 43.8 ± 4.3, 40.2 ± 5.0, 42.7 ± 4.2 | Số ĐÚNG, sai số bảng: ablation nằm ở **Bảng 6**. Dấu ± không thống nhất (SD hay CI 95%). Đã sửa | Bảng 5, 6, 11 của 2607.14186 |
| "Auditing the Product, Not the Recursion" 2610.27610: 114 nghiên cứu, 4/26 so ở cùng điểm xuất phát và cùng ngân sách | ĐÚNG. Nguyên văn: "only 4 compare earlier and later procedures from identical starting artifacts at a matched budget" | Abstract, arxiv.org/abs/2610.27610 |
| RTE: Gen1 49.16, Gen2 62.64; "Gen2 thêm khoảng 2.300 trajectory" | Số ĐÚNG. Diễn giải SAI: 2.300 là phần trong 5.8k đến từ task Gen2. Đã sửa ở mục Động lực | Bảng 6, HTML v2 2612.10994 |
| RTE §5.2: 19 cặp trên checkpoint TMax | SAI. Checkpoint 9B fine-tune trên TMax, SWE-Smith, Terminal-Lego, RST; 13 task khác nhau. Đã sửa | §5.2 của 2612.10994 |
| RTE không có ablation skill-only, state-only hay random-parent, và không ghi có công bố code hay thư viện 517 skill | ĐÚNG (ở bản v2, 16/12/2026) | §5, HTML v2 |
| RST §5.6, Bảng 5: 36.363.275 token, 46.82 ± 1.30, 39.70–42.70, base 41.20 ± 1.72; Bảng 3 chỉ đo tỷ lệ qua validation | ĐÚNG. Lưu ý thêm: RST tự mâu thuẫn ở SD base trên TB-Hard (±2.52 ở Bảng 4, ±1.53 ở Bảng 5) | §5.6, Bảng 3–5 của 2608.05466 |

**Tổng:** 14 nhận định được kiểm. 9 ĐÚNG, 3 ĐÚNG một phần hoặc sai vị trí (CoTrace, NexForge, AutoMaster), 2 SAI về diễn giải (RTE Bảng 6, RTE §5.2). Không có lỗi nào làm đổi kết luận vòng 1.

### Truy vấn mới (vòng 2, 2026-12-23, extended)
1. `token-matched SFT ablation learner-targeted synthetic tasks small model terminal agent`
2. `cross-learner swap synthetic data targeted to student model weakness transfer to other student agent 2026`
3. `pre-registered study LLM agent training data power analysis seeds Terminal-Bench variance`
4. `"Recursive Task Evolution" terminal agents reproduction OR ablation OR "skill grafting" December 2026`
5. `"TraceGym" OR "LearnWeak" terminal agent learner failures synthetic environments follow-up`
6. `learner-specific vs difficulty-matched task generation terminal agent Qwen3.5-4B 9B SFT controlled comparison random parent`
7. `arXiv December 2026 terminal-bench task synthesis small models data-matched ablation learner feedback`
8. `Qwen3.5-4B terminal agent SFT synthetic tasks cost compute budget comparison pipelines December 2026 arXiv`
9. Semantic Scholar API, danh sách citation của 2612.10994, 2612.23755, 2605.28775, 2610.14163 (chỉ RTE trả kết quả: 0 citation; các ID còn lại bị 429)

**Về RTE:** vẫn chưa có bản tái hiện hay ablation độc lập. Chỉ thấy các trang tóm tắt (aiweekly.co, hyper.ai, bytez, arxivsignals, aipapers.ai, agihunt). TraceGym đã công bố code (github.com/OpenLAIR/TraceGym), có thể dùng lại harness và cách dựng control.

### Mối đe dọa mới
| Công trình | Đã làm | Mức đe dọa với claim đã thu hẹp |
|---|---|---|
| **CalibForge 2608.06352** (v3, 21/12/2026) ✓ (đọc đến khoảng 100k/110k ký tự) | Terminal, SFT đầy đủ trên Qwen3-30B-A3B-Instruct. Bảng 3, mỗi nhánh 1.300 task từ cùng nguồn, số trajectory gần bằng nhau (2.425–2.561): no solver 17.60 ± 0.99, single 23.97 ± 1.98, multi 29.21 ± 1.12, contrastive 30.71 ± 2.28 trên TB2.1 (mean ± SEM, 3 lượt). Solver là **mô hình ngoài** (DeepSeek-V4, GLM-5, Kimi K2.5), không phải student. Paper tự lưu ý ablation chạy trước khi loại 405 task có thể trùng benchmark | **Trung bình–cao với RQ1′.** Paper đã cho thấy, ở SFT terminal và lượng dữ liệu gần cân bằng, hiệu chỉnh độ khó bằng phản hồi solver tạo khác biệt lớn (+13 điểm). Câu hỏi còn lại vì thế hẹp hơn: dùng **chính learner** làm tín hiệu có hơn **solver ngoài hay teacher** (nhánh A3) không? "Có phản hồi hay không có phản hồi" không còn là câu hỏi mới |
| SENTINEL 2606.12908 (abs; v2 ngày 03/12/2026) | Sinh task nhắm vào điểm yếu hiện tại của policy. Tool-use (τ-Knowledge, τ²-Bench), RL, Qwen3.5-27B | Thấp. Khác miền, RL, 27B. Abstract không cho thấy control ngẫu nhiên cân bằng ngân sách hay phép thử chéo learner. Nên trích như công trình liên quan |
| Not All Synthetic Data Is Yours to Learn From 2605.31126 (abs) | Self-training không có prompt: dữ liệu tự sinh tốt nhất, cùng dòng mô hình tốt thứ nhì, khác họ yếu nhất | Thấp với RQ3′, nhưng là **giả thuyết đối chứng quan trọng**: một lợi thế "learner-specific" trong ma trận 2×2 có thể đến từ độ tương thích phân phối, không phải từ việc nhắm vào lỗi. Vì 4B và 9B cùng dòng Qwen3.5, ma trận 2×2 không tách được hai giải thích này. Cần thêm một ô dùng student khác họ, hoặc ghi rõ đây là giới hạn |
| Multiplicity Amnesia 2612.15333, Double Measurement Confound 2609.09218 (snippet) | Đăng ký trước, có phân tích power, trong đánh giá agent | Thấp. Cho thấy "đăng ký trước kèm power" không còn là điểm mới về phương pháp trong cộng đồng agent. Chỉ nên coi đó là chất lượng thực hiện, không phải đóng góp |

### Kết luận vòng 2: THU HẸP THÊM
- **Lý do.** Chưa ai ablation RTE. Nhưng hai câu hỏi "có cần phản hồi không" và "có lợi ích theo learner không" đã có bằng chứng từ bốn phía:
  - AutoEnvScaling: terminal, RL.
  - CalibForge: terminal, SFT, nhưng dùng solver ngoài.
  - LearnWeak: CUA, có ma trận chéo student.
  - TraceGym: terminal, các control nằm trong nhiễu.
- **Khoảng trống còn lại hẹp:** ở SFT terminal, **tín hiệu từ chính learner** có hơn tín hiệu độ khó từ teacher hay solver ngoài khi cân bằng token không, và lợi ích có đặc thù theo learner không.
- **Thay đổi so với vòng 1:**
  - RQ1′ đổi trọng tâm. Phép so chính là A6 (learner) với A3 (độ khó do teacher hay solver ngoài hiệu chỉnh, theo kiểu CalibForge), còn A2 (ngẫu nhiên) là control phụ. Trích CalibForge Bảng 3 làm tiền lệ.
  - RQ3′ giữ làm điểm khác biệt chính, nhưng phải xử lý giải thích "tương thích phân phối" (2605.31126). Hoặc thêm một student khác họ, hoặc thêm control pool dựng từ lỗi của learner B nhưng lọc theo cùng phân bố độ khó.
  - RQ2′ (các toán tử grafting) hạ xuống phân tích phụ. Chỉ chạy A4 và A5 ở 4B.
  - Đăng ký trước và tính power giữ nguyên, nhưng không gọi là đóng góp.
- **Câu khẳng định cuối (đúng tại 2026-12-23):** "Ở SFT cho terminal agent 4B/9B, cân bằng assistant-loss token, ta kiểm tra xem chọn parent theo lỗi của chính learner (như RTE) có hơn chọn theo độ khó do teacher hay solver ngoài hiệu chỉnh và hơn chọn ngẫu nhiên không. Ta cũng kiểm tra bằng ma trận hoán đổi learner × student xem lợi ích có đặc thù theo learner không, hay chỉ là chọn đúng độ khó."
- **Điểm đóng góp tổng: 3/5.** Hữu ích và làm được. Kết quả null có power vẫn đăng được. Nhưng đây là một nghiên cứu xác nhận, không phải phương pháp mới.
- **Venue thực tế:** Findings ACL/EMNLP, workshop agent hay data-centric ML (ICLR/COLM workshop), hoặc TMLR nếu kết quả null được làm chặt.
- **Về việc gộp idea 08:** nên **gộp 08 vào 07** thành một mục, ví dụ "Chi phí và bộ lọc trước khi dựng". Các nhánh A1, A2, A6 đã sinh sẵn log chi phí. Phần còn mới của 08 (bộ lọc trước khi dựng) cần chính dữ liệu pilot của 07. Đứng riêng, 08 không đủ một paper (xem mục vòng 2 trong file 08).

**URL đã đọc ở vòng 2:**
- arxiv.org/abs/2610.14163, arxiv.org/html/2610.14163
- arxiv.org/html/2605.28775
- arxiv.org/html/2612.23755 (cả phần phụ lục)
- arxiv.org/html/2610.10426
- arxiv.org/html/2611.26510
- arxiv.org/html/2607.14186
- arxiv.org/abs/2610.27610
- arxiv.org/html/2612.10994
- arxiv.org/html/2608.05466
- arxiv.org/html/2608.06352
- arxiv.org/abs/2606.12908
- arxiv.org/abs/2605.31126
