---
title: "Mỗi điểm benchmark tốn bao nhiêu? Đo chi phí trên mỗi điểm tăng và độ chuyển giao của các pipeline xây task terminal cho mô hình 4–9B"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: seed
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T5, T8]
tags: [terminal-agents, task-synthesis, cost-efficiency, compute-accounting, generalization, small-models, trajectory-truncation]
target_venue: "Findings EMNLP/ACL, hoặc workshop về hiệu quả và đánh giá agent"
repo:
---

# Chi phí trên mỗi điểm tăng và độ chuyển giao của các pipeline xây task terminal

## Một câu
Ta cố định tổng ngân sách gồm token để xây task, token để thu trajectory và GPU-hour cho SFT, rồi so sánh ba pipeline xây task terminal (kiểu RTE nhiều agent, kiểu RST một agent, kiểu Nemotron/TMax theo taxonomy). Đầu ra là đường Pareto giữa chi phí và mức tăng điểm, đo trên nhiều benchmark và hai scaffold cho student 4B/9B. Ta cũng đề xuất một bộ lọc rẻ, chạy **trước** bước xây, để chỉ chi token cho những parent dễ sinh ra task có ích. Hiện chưa paper nào báo cáo "chi phí trên mỗi điểm tăng" xuyên pipeline.

## Động lực và gap
- **T5, chi phí và khả năng mở rộng.**
  - RTE đạt tỷ lệ xây task thành công 73.0%, so với 54.9% của bản tái hiện Nemotron-Terminal. Nhưng input token mỗi case là 222.0k so với 10.6k, gấp khoảng 21 lần. Output token là 8.6k so với 6.7k. Cả hai pipeline dùng GLM-5.2 và cùng harness (Bảng 8 của RTE).
  - Tính thô theo tỷ lệ thành công: mỗi task *thành công* của RTE tốn khoảng 222.0/0.730 ≈ 304k input token, của Nemotron khoảng 10.6/0.549 ≈ 19k. Đây là phép chia của ta, không phải số trong paper.
  - RTE không báo cáo GPU hay tổng compute. Dữ liệu SFT có trajectory trung bình 64.449 token, dài nhất 261.646 token, max sequence length 262.144, tổng 225.57M token có tính loss (Appendix D–E).
  - Các paper khác báo chi phí theo mẫu số khác nhau. RST ghi khoảng $0.05 cho mỗi task được chấp nhận, chưa tính thu trajectory và huấn luyện (2608.05466, abstract và kết luận). TraceGym ghi khoảng 130K input token (105K cached) và 4.4K output token cho mỗi môi trường, cộng 1.163 H200-hour để sàng lọc (2612.23755, Bảng 7). ScaleEnv, CrossEnv, AutoGym báo token hoặc đô la trên mỗi task, mỗi môi trường. Theo kết quả tra ngày 2026-12-22, **không paper nào quy chi phí về mức tăng trên benchmark**.
- **T8, tổng quát hóa.**
  - RTE chỉ đánh giá trên TB 2.1 với Terminus-2 và base 27B.
  - Các bằng chứng chuyển giao chéo benchmark ở mô hình nhỏ đều đến từ pipeline khác. TraceGym-4B tăng +3.0 trên TB 2.1 và +4.5 trên TerminalWorld-Verified (Bảng 2, 4). Bài 2608.00181 dùng mô hình 122B-A10B, huấn luyện trên task MCP và thấy tăng trên SWE-Bench Pro và TB2. ReTerm-9B đạt 34.8% trên TB2.0.
  - Chưa ai so nhiều pipeline xây task trên cùng student nhỏ, cùng nhiều benchmark và nhiều scaffold.
- **Vì sao quan trọng với nhóm đại học.** Nếu một pipeline rẻ hơn khoảng 20 lần mà mức tăng điểm ở 4–9B tương đương, thì đó là lựa chọn thực tế cho các nhóm ít tài nguyên. Còn nếu cách xây tốn kém của RTE mới là yếu tố quyết định, ta cần biết ở quy mô nào điều đó đúng.

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1 (cân bằng ngân sách).** Với cùng tổng ngân sách quy đổi (token API cộng GPU-hour), pipeline nào cho mức tăng pass@1 trung bình cao nhất trên nhiều benchmark ở student 4B/9B?
   - H1: ở 4–9B, pipeline rẻ đạt ít nhất phần lớn mức tăng của pipeline kiểu RTE trên cùng ngân sách. Lợi thế của RTE chủ yếu thể hiện trên TB 2.1, ít hơn trên các benchmark khác.
2. **RQ2 (bộ lọc trước khi xây).** Một bộ dự đoán rẻ có thể ước lượng trước "task con có đạt tiêu chí của learner hay không" (pass@k nằm trong vùng hữu ích) không? Bộ dự đoán dùng đặc trưng sẵn có: pass rate của parent, loại skill, độ dài lời giải tham chiếu. Nếu bỏ các parent có điểm dự đoán thấp, ta tiết kiệm được bao nhiêu token mà không mất điểm?
   - H2: bộ lọc giảm đáng kể số token xây task trên mỗi task hữu ích, mức giảm cụ thể cần đo.
3. **RQ3 (chi phí SFT).** Thay vì huấn luyện trên trajectory đầy đủ (ngữ cảnh tới 262k), ta cắt theo supervision horizon (2610.05831) hoặc nén observation. Cách đó có giữ được mức tăng trong khi giảm GPU-hour không?
   - H3: có một horizon cỡ 16–32k mà từ đó trở lên mức tăng bão hòa ở 4–9B, tương tự mức 12K của 2610.05831.
4. **RQ4 (ma trận chuyển giao).** Mức tăng trên TB 2.1 có tương quan với mức tăng trên TerminalWorld-Verified, TBLite, SWE-bench Verified (tập con) và khi đổi scaffold không? Pipeline nào dễ bị "overfit theo kiểu TB"?

## Công trình gần nhất và khác biệt
(Tra ngày 2026-12-22 qua web search và trang abs/HTML trên arXiv. Chưa thấy công trình nào đo chi phí trên mỗi điểm tăng xuyên nhiều pipeline xây task terminal.)

| Công trình | Đã làm | Ta thêm |
|---|---|---|
| RTE (2612.10994) | Báo token xây task mỗi case và tỷ lệ thành công cho RTE và Nemotron (Bảng 8) | Quy về mức tăng trên benchmark, tính cả chi phí trajectory và SFT, chạy ở 4–9B |
| RST (2608.05466) | Khoảng $0.05 mỗi task. So 6 bộ dữ liệu ở cùng số token (§5.6, Bảng 5) | Ta cân bằng **toàn bộ chi phí**, không chỉ token huấn luyện. Thêm student nhỏ và nhiều benchmark |
| TraceGym (2612.23755) | Báo token mỗi môi trường và H200-hour (Bảng 7, 8). Có 4B, có OOD, SWE-bench và Aider (Bảng 5) | Ta so nhiều pipeline dưới cùng một cách tính chi phí. Thêm bộ lọc trước khi xây |
| Selecting Long-Horizon Trajectories (2610.05831) | Supervision horizon, tinh chỉnh chọn lọc. Horizon 12K tốt hơn 16K trên TB, giảm 30% thời gian huấn luyện | Áp dụng như một trục chi phí (RQ3) trong khung so sánh pipeline |
| OpenThoughts-Agent (2606.24855), DataSense-Bench (2610.12190) | Data recipe có kiểm soát. Chọn dữ liệu tốt hơn ngẫu nhiên chỉ được ít | Họ không tính chi phí xây task. Ta dùng kết luận "chọn lọc chỉ lợi ít" làm giả thuyết đối chứng |
| AutoGym (2609.22592), ScaleEnv (2602.06820), CrossEnv (2611.22777) | Báo chi phí trên mỗi task hoặc môi trường (chỉ đọc qua snippet, chưa mở toàn văn) | Khác miền hoặc không quy về mức tăng điểm |

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu và pipeline:**
  - P1, RTE-lite: nhiều agent, gồm Environment Builder và Verifier Author, chọn parent theo learner. Dùng chung code với idea 07.
  - P2, kiểu RST: một agent mở rộng lời giải tham chiếu rồi chỉnh lại verifier.
  - P3, kiểu taxonomy hay skill: Nemotron Terminal-Task-Gen hoặc TMax. Ưu tiên dùng dữ liệu đã công bố, phần tự sinh thêm thì tính chi phí.
  - Cả ba dùng cùng LLM xây task (một mô hình open-weight qua API), cùng teacher, cùng seed pool.
- **Đơn vị chi phí:**
  - Token API, gồm input, output và cached, tách theo từng giai đoạn: xây, verify, thu trajectory.
  - Đô la theo bảng giá công khai, ghi rõ ngày tra.
  - GPU-hour cho SFT và cho đánh giá.
  - Báo cáo chi phí trên mỗi task thành công và chi phí trên mỗi điểm tăng, so với base, trên từng benchmark.
- **Ngân sách:** chọn 3 mức (thấp, vừa, cao) để vẽ đường cong. Con số cụ thể chốt sau pilot. Không chọn trước.
- **Mô hình:** student là Qwen3.5-4B và 9B. Learner dùng để lọc (cho P1 và bộ lọc ở RQ2) là chính student.
- **Bộ lọc trước khi xây (RQ2):** dùng logistic regression hoặc một mô hình nhỏ, học từ log của pilot. Nhãn là "task con đạt điều kiện learner pass@k < 1/2 và teacher pass ≥ 1". So bốn chế độ: không lọc, lọc ngẫu nhiên cùng tỷ lệ, lọc theo heuristic pass rate của parent, lọc bằng bộ dự đoán.
- **SFT (RQ3):** so ba cách: trajectory đầy đủ đến giới hạn bộ nhớ, cắt ở horizon H ∈ {8k, 16k, 32k}, và tinh chỉnh chọn lọc theo 2610.05831.
- **Metric và benchmark:**
  - pass@1 và pass@4, CI 95% bằng paired bootstrap.
  - TB 2.1 (≥ 5 seed), TerminalWorld-Verified, OpenThoughts-TBLite, tập con SWE-bench Verified.
  - Hai scaffold: Terminus-2 và một scaffold khác.
  - Báo cáo hệ số tương quan hạng của mức tăng giữa các benchmark và scaffold (RQ4).
- **Baseline:** base model. Dữ liệu công khai sẵn có cho SFT với chi phí xây bằng 0, ví dụ TMax-SFT-16.5K và FACET-6k. Cả hai cùng đúng số token huấn luyện như các pipeline.

## Rủi ro, chi phí, đạo đức
- **Khó so công bằng.** Mỗi pipeline có prompt và tham số riêng, và ta tái hiện có thể yếu hơn bản gốc. Giảm thiểu bằng cách công bố code và prompt, ưu tiên dùng code chính thức nếu có, và ghi rõ chỗ nào là reimplementation.
- **Giá API thay đổi.** Báo cáo theo token là chính, đô la chỉ là quy đổi kèm ngày tra.
- **Ngân sách thật có hạn.** Bản thu nhỏ của RTE tốn khoảng 222k input token mỗi case (Bảng 8), nên tổng chi tăng nhanh. Pilot nhỏ trước và đặt trần chi phí cho từng nhánh.
- **Ở quy mô nhỏ, khác biệt có thể nằm trong nhiễu.** Đây vẫn là một kết quả có giá trị nếu báo cáo kèm CI, nhưng cần dùng cẩn thận khi kết luận.
- **Đạo đức.** Chỉ dùng task và môi trường công khai, chạy trong sandbox.

## Bước tiếp theo
- [ ] Tổng hợp mọi số chi phí đã công bố (RTE Bảng 8, TraceGym Bảng 7–8, RST, AutoGym, ScaleEnv, CrossEnv) vào một bảng với mẫu số thống nhất, ghi rõ chỗ không quy đổi được.
- [ ] Kiểm tra code và dữ liệu đã công bố: RTE, RST, TMax (allenai/tmax), FACET (StoKou/FACET-Terminal), Nemotron-Terminal-Corpus.
- [ ] Pilot dùng chung với idea 07: 50 seed, đo token mỗi giai đoạn và tỷ lệ thành công của P1 và P2.
- [ ] Đọc toàn văn 2610.05831 để chọn các giá trị H và giao thức tinh chỉnh chọn lọc.
