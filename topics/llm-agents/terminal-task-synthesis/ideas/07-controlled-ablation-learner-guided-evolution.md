---
title: "Lợi ích của Recursive Task Evolution đến từ đâu? Ablation có kiểm soát, cân bằng lượng dữ liệu, ở mô hình 4–9B"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: seed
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
Tái hiện Recursive Task Evolution (RTE, arXiv 2612.10994) ở bản thu nhỏ với learner là Qwen3.5-4B và 9B. Ta tách riêng từng thành phần (cách chọn parent, skill grafting, state grafting) và so với một baseline **không evolve nhưng có cùng lượng dữ liệu** (cân bằng theo số token có tính loss). Như vậy mức tăng điểm có thể gán cho từng thành phần, việc mà paper gốc chưa làm.

## Động lực và gap
- **T1, không gán được lợi ích cho thành phần nào.** RTE không có ablation skill-only, state-only, random-parent hay bỏ learner guidance, và cũng không có baseline cân bằng lượng dữ liệu. Các phép so sánh gần nhất là base model, RST-27B (khoảng 10.8k mẫu so với 5.8k của RTE) và checkpoint Gen1 với Gen2 (Bảng 2, Bảng 6, §5.1 của RTE; đã kiểm tra trên bản HTML v2 ngày 2026-12-22). Gen1 cho pass@1 49.16, Gen2 cho 62.64 trên TB 2.1 (Bảng 6). Gen2 vừa "tiến hóa thêm một vòng" vừa thêm khoảng 2.300 trajectory (chú thích Bảng 6 của RTE), nên không tách được hai nguyên nhân này.
- **T8, chỉ một benchmark, một base model, một scaffold.** Đánh giá chính chỉ dùng Terminal-Bench 2.1 (89 task, 4 seed ghép cặp), base Qwen3.5-27B và scaffold Terminus-2 trong Harbor. Các dòng baseline khác trong Bảng 2 lấy từ paper khác, chạy trên scaffold khác (BashAgent, Vanillux2Agent...). Phần về Qwen3.5-9B (§5.2) chỉ là phân tích định tính 19 cặp mô hình–task trên checkpoint **TMax**, không có mô hình 9B nào được huấn luyện bằng dữ liệu RTE.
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
