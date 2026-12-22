---
title: "Mỗi điểm benchmark tốn bao nhiêu? Đo chi phí trên mỗi điểm tăng và độ chuyển giao của các pipeline xây task terminal cho mô hình 4–9B"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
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
*(Sửa sau kiểm tra novelty vòng 1, 2026-12-22. Bản cũ là "đường Pareto cho ba pipeline × nhiều benchmark × hai scaffold". Bản mới bỏ phép so ba pipeline tái hiện lại, và gắn với các lượt chạy của idea 07. Xem mục cuối file.)*

Dùng chung các nhánh của idea 07 (RTE-lite, chọn parent ngẫu nhiên, không evolve), ta ghi **sổ chi phí đầy đủ**: token API cho dựng task, verify, thu trajectory, cộng GPU-hour cho rollout của learner, SFT và đánh giá. Từ đó báo **chi phí trên mỗi điểm tăng** ở student 4B/9B. Ta cũng đề xuất và kiểm tra một **bộ lọc rẻ chạy trước bước dựng**: dự đoán parent nào sẽ sinh task con hữu ích, để chỉ tiêu token cho những parent đó.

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

## Kiểm tra novelty vòng 1 (2026-12-22)

**Người kiểm:** reviewer phản biện (subagent). **Phạm vi:** web search (standard và extended), trang abs/HTML trên arXiv, PDF trên project page. Tra từ 2026-12-22 đến 2026-12-23.

### Truy vấn đã chạy
1. `cost per point improvement synthetic environment generation agents budget Pareto terminal-bench` (extended)
2. `budget-constrained synthetic data generation agents total cost data generation plus training compute-optimal environment synthesis` (extended)
3. `dollars per Terminal-Bench point SFT data generation cost comparison TMax RST Nemotron-Terminal pipelines` (extended)
4. `terminal agent training data pipelines "matched budget" OR "cost-matched" OR "equal cost" comparison synthesis 2026 arXiv December` (extended)
5. `compute-matched comparison terminal task synthesis pipelines small models 4B 8B transfer benchmarks scaffold` (extended)
6. `terminal agent SFT data cross-scaffold transfer Terminus-2 mini-swe-agent generalization small models study` (extended)
7. `"Recursive Task Evolution" Li 2026 terminal cited OR critique OR replication December 2026` (extended)
8. `Recursive Task Evolution terminal agents 2612.10994 reproduction ablation` (extended)
9. `AutoEnvScaling Automating the Data Flywheel with Terminal Agents arXiv` (standard)
10. Kiểm trang abs arXiv cho các ID: 2608.27449, 2609.22592, 2602.06820, 2611.22777, 2605.28775, 2610.10426, 2610.23946, 2611.13524, 2610.27610

**Kết quả chính:** không tìm thấy công trình nào báo "chi phí trên mỗi điểm benchmark" cho pipeline xây task terminal, cũng không có phép so nhiều pipeline ở cùng ngân sách đầy đủ (API cộng GPU). Chưa có bản tái hiện hay phê bình RTE.

### Công trình gần nhất
✓ = đã đọc toàn văn HTML/PDF (có thể bị cắt phần cuối, ghi rõ); (abs) = chỉ đọc abstract.

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| How Data Scales in Agentic RL 2610.23946 ✓ (đọc đến khoảng 100k/236k ký tự) | "Định giá" 9 phương pháp tổng hợp (AWM, GenEnv, DreamGym...) bằng discount factor theo trục (Bảng 3, §5). Phân bổ ngân sách tối ưu theo compute (Eq. 6–8), hiệu quả compute tới 1.7×. Qwen3-4B/8B/14B | **Mối đe dọa lớn nhất về khung "định giá phương pháp sinh dữ liệu".** Nhưng: chỉ RL, không có miền terminal, không có metric chi phí trên mỗi điểm benchmark. Phần đọc được không nói rõ chi phí USD có gồm token API sinh dữ liệu hay không. Không so sinh có/không dẫn hướng theo learner (tác giả nói để ngỏ) |
| TraceGym 2612.23755 ✓ (đọc cả phụ lục D) | Sổ chi phí đầy đủ nhất hiện có trong miền terminal. Bảng 13: tổng khoảng 3.653M token (input khoảng 3.499,4M, output khoảng 153,7M). GPU ghi nhận tổng 3.088 H200-hour, gồm rollout của learner 1.163, huấn luyện 1.455 (base sampling 76, RFT 204, GRPO 1.175), đánh giá 470. Mỗi môi trường khoảng 130K input (105K cached) và 4,4K output (Bảng 7). **Không quy ra tiền**, vì "provider prices were not recorded" | Chỉ một pipeline, không chia cho mức tăng điểm, không so pipeline. *Đính chính:* phần động lực ở trên ghi "1.163 H200-hour để sàng lọc (Bảng 7)". Phụ lục D xếp con số này vào mục "learner rollouts (failure collection)" |
| AutoEnvScaling 2610.14163 ✓ (PDF trên project page; ID arXiv lấy từ emergentmind) | Bảng 2: chi phí USD trên mỗi môi trường hợp lệ, cho 8 proposer và 3 cách sinh (Prompt, Prompt + Env Feedback, AutoEnvScaling). Giảm tới 75% so với Prompt. Bảng 3: so với pool Tmax tái sinh **cùng proposer, cùng số bước RL**. Qwen3.5-9B: 19.1 → 27.2/29.2 (Tmax) và 33.5/36.6 (AutoEnvScaling) | Đây là phép so "cùng proposer, cùng bước" gần nhất giữa hai pipeline. Nhưng không cân bằng chi phí API, không có chi phí trên mỗi điểm, chỉ RL, chỉ TB2.1 |
| CoTrace 2610.10426 ✓ (đọc đến khoảng 100k ký tự) | Qwen3.5-4B/9B. GPU-hour mỗi vòng (Bảng 1), chi phí trên mỗi task được "cài đặt" (Bảng 5). Chuyển giao OOD phụ thuộc vào harness: trên TB2.1, SFT 18.3 ± 2.5 so với base 18.7 ± 1.5. SWE-bench Lite: SFT 24.7% dưới mini-swe-agent (§4.3) | Làm **RQ4 cũ mất tính mới**: đã biết mức tăng SFT dễ biến mất khi đổi scaffold ở 9B. Họ không so các pipeline xây task |
| RST 2608.05466 ✓ (đọc đến khoảng 100k ký tự) | Cân bằng token huấn luyện (§5.6, Bảng 5). "$0.05 mỗi task" xuất hiện ở abstract, phần mở đầu ("per passed task") và kết luận ("$50 per 1,000 accepted tasks"), nhưng **không nêu gồm những khoản nào**. Không báo GPU-hour | Xác nhận: chưa có chi phí đầy đủ |
| OpenThoughts-Agent 2606.24855 ✓ (đọc đến khoảng 100k ký tự) | Khoảng 160 GPU-hour (GH200) cho mỗi lượt SFT 10K mẫu. Không có chi phí API, không có đường cong chi phí–hiệu năng | Có thể dùng làm điểm tham chiếu GPU-hour |
| NexForge 2607.14186 ✓, Terminal-Lego/EGS 2606.03461 ✓ | Không báo token hay tiền. NexForge chỉ báo thời gian SFT trên 128 H100 (Bảng 9) | Không đe dọa |
| Selecting Long-Horizon 2610.05831 (abs; HTML trả về 404) | Supervision horizon, tinh chỉnh chọn lọc phần dài, giảm thời gian huấn luyện | RQ3 cũ chỉ là áp dụng phương pháp có sẵn, nên **không tính là đóng góp** |
| The RSI Tax 2611.13524 (abs) | Đưa token của chính quá trình tự cải tiến vào chi phí end-to-end. Một baseline đơn giản đạt bằng hoặc hơn, tiết kiệm 65,6–71,0% token | Bàn về RSI ở harness, không phải dữ liệu huấn luyện. Là tiền lệ khái niệm tốt cho "đưa chi phí dựng vào phép so" |
| Auditing the Product, Not the Recursion 2610.27610 (abs) | Chỉ 4/26 nghiên cứu so ở cùng ngân sách | Ủng hộ động lực |

**Kiểm ID có dấu `?` trước đây (trang abs arXiv, 2026-12-23):** AutoGym 2609.22592 ✓ ("Blueprint-First Generation of Verifiable Agent Gyms"), ScaleEnv 2602.06820 ✓, CrossEnv 2611.22777 ✓, SWE-Prime 2608.27449 ✓ ("Fewer Trajectories, Better Performance", chọn dữ liệu SFT cho SWE). *Đính chính:* abstract của AutoGym, ScaleEnv và CrossEnv **không** nhắc tới chi phí token hay đô la trên mỗi task. Câu ở mục Động lực ("ScaleEnv, CrossEnv, AutoGym báo token hoặc đô la...") chưa được kiểm chứng, cần đọc toàn văn hoặc bỏ đi.

### Đánh giá
| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 2.5 | Metric "chi phí trên mỗi điểm" ở miền terminal thì chưa ai báo, nhưng nó gần với một phép chia số học. Khung định giá phương pháp sinh dữ liệu đã có ở 2610.23946 (RL). RQ3 (horizon) đã có ở 2610.05831. RQ4 (scaffold) đã có ở CoTrace. Phần thực sự mới là **bộ lọc trước khi dựng** (RQ2) và sổ chi phí đầy đủ cho SFT có dẫn hướng theo learner |
| Feasibility (≤ 8 GPU, 4–9B) | 2 nếu giữ bản cũ, 3 nếu thu hẹp | Tái hiện 3 pipeline × 3 mức ngân sách × 2 student × 4 benchmark × 2 scaffold là quá sức. Riêng RTE-lite tốn khoảng 222.0k input token mỗi case (RTE Bảng 8). Tái hiện yếu hơn bản gốc thì phép so dễ bị bác |
| Impact | 3 | Hữu ích thực tế cho nhóm ít tài nguyên. Một bộ lọc trước khi dựng mà tiết kiệm được token là kết quả cụ thể, dùng lại được |
| Scoop risk | 3 | Đã có các bài kế toán chi phí (TraceGym, AutoEnvScaling, 2610.23946, RSI Tax). Rất dễ có nhóm thêm cột "chi phí trên mỗi điểm" vào bài tiếp theo của họ |

### Kết luận: THU HẸP (gộp chạy với idea 07)
- **Bỏ:** phép so Pareto giữa 3 pipeline tái hiện lại (P1, P2, P3). Lý do: tốn kém, dễ bị chê là tái hiện không công bằng, và khung định giá đã có ở 2610.23946. Bỏ RQ3 cũ (horizon) khỏi danh sách đóng góp: dùng 2610.05831 như một lựa chọn thiết kế cố định. Hạ RQ4 cũ (ma trận chuyển giao) xuống thành yêu cầu báo cáo, và trích CoTrace.
- **Câu hỏi nghiên cứu sau khi sửa:**
  1. **RQ1′:** Trên các nhánh của idea 07 (A1 không evolve, A2 parent ngẫu nhiên, A6 RTE-lite), dùng một sổ chi phí thống nhất (token API theo từng giai đoạn, GPU-hour cho rollout của learner, SFT và đánh giá), thì chi phí trên mỗi điểm tăng của từng nhánh là bao nhiêu ở 4B/9B? Giai đoạn nào chiếm phần lớn chi phí? TraceGym cho thấy rollout của learner và RL chiếm phần lớn GPU-hour (phụ lục D). Ta kiểm xem điều đó có đúng với SFT không.
  2. **RQ2′ (đóng góp chính):** Bộ dự đoán rẻ, dùng pass rate của parent, loại skill, độ dài lời giải và loại toán tử, có giảm được token dựng trên mỗi task hữu ích mà không làm giảm điểm (so với không lọc và lọc ngẫu nhiên cùng tỷ lệ) không?
  3. **RQ3′ (tùy chọn, nếu còn ngân sách):** Thêm đúng một pipeline rẻ dùng dữ liệu đã công bố (TMax-SFT hoặc FACET-6k, chi phí dựng coi như 0 nhưng ghi rõ) làm điểm neo, ở cùng token huấn luyện.
- **Câu khẳng định đóng góp còn lại:** "Sổ chi phí end-to-end đầu tiên (API cộng GPU) cho tổng hợp task terminal có dẫn hướng theo learner, chạy SFT ở 4–9B, cộng một bộ lọc trước khi dựng giúp giảm chi phí trên mỗi task hữu ích." Câu này đúng tại ngày tra 2026-12-22/23. Viết thành một mục trong paper của idea 07, hoặc một short paper hay workshop paper riêng.
- **Việc cần làm ngay:** từ pilot của idea 07, ghi log token theo giai đoạn ngay từ đầu (không tính lại sau). Ghi giá API kèm ngày tra. Không chốt các mức ngân sách trước khi có pilot.
