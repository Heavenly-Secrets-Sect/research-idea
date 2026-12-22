---
title: "Chọn parent theo learning progress thay vì ngưỡng p̂ < 1/2: parent nào sinh ra child có ích?"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T7]
tags: [curriculum, learning-progress, unsupervised-environment-design, plr, task-selection, terminal-agents]
target_venue: "Findings ACL/EMNLP, hoặc workshop về open-endedness/agent learning"
repo:
---

# Chọn parent theo learning progress

## Một câu
**Bản cuối (2026-12-23, sau kiểm tra chéo vòng 2): THU HẸP THÊM.** Claim cuối nằm ở mục "Kiểm tra chéo vòng 2" cuối file. Bản thu hẹp vòng 1 bên dưới giữ lại để đối chiếu.

**Bản thu hẹp (2026-12-22, sau kiểm tra novelty vòng 1):** Một nghiên cứu thực nghiệm trên tác vụ terminal. Toán tử sinh child được giữ cố định. Ta đo trực tiếp **giá trị của parent**, tính trên họ tác vụ là Δpass sau khi học trên child của họ đó. Số đo này dùng để trả lời ba câu: (i) luật chọn parent theo pass rate (RTE p̂ < 1/2, frontier Gaussian của Envs-FORGE, dải 1..K−2 của TraceGym) nhạy đến đâu; (ii) đặc trưng rẻ nào dự đoán giá trị parent; (iii) dải p̂ tối ưu có **đổi chiều giữa SFT trên quỹ đạo solver và GRPO** không. Bộ chọn online theo LP chỉ là thí nghiệm phụ, không phải đóng góp phương pháp chính, vì chọn theo LP và progress đã có ở PACE và SPG-Select.

~~Bản cũ:~~ ~~Đo trực tiếp **giá trị của parent** (học trên child của parent đó làm learner tiến bộ bao nhiêu), rồi dùng số đo này để (i) phân tích độ nhạy của luật cố định trong RTE (p̂ < 1/2 và solver pass ≥ 1), và (ii) so luật đó với các luật chọn theo **learning progress (LP)** và **regret** lấy từ curriculum RL (PLR, PAIRED, ALP/MAGELLAN). Ta kiểm tra thêm một giả thuyết: ngưỡng tối ưu phụ thuộc vào cách huấn luyện (SFT hay RL).~~ (đổi trọng tâm từ "đề xuất luật LP/regret" sang "đo giá trị parent và sự phụ thuộc vào SFT hay RL"; xem mục kiểm tra novelty).

## Động lực và gap
- RTE (2612.10994, §3.2 và Appendix C Eq. 2) chọn parent khi tỷ lệ pass của learner dưới 0.5 và solver cố định pass ít nhất một lần. Paper không biện minh cho 0.5 ngoài việc nói nó loại bỏ tác vụ learner đã giải ổn định, và có thể chỉnh được. Số lần thử k cũng không cố định: 4–6 với TerminalLego, 2–4 với TerminalWorld (Appendix C).
- Định nghĩa p̂ không nhất quán: phần mô tả (§3.2) dùng "tỷ lệ lần thử pass", còn Eq. 2 dùng p̂^(k), xác suất có ít nhất một lần thành công trong k lần. Với cùng ngưỡng 0.5, hai định nghĩa chọn ra những tập parent khác nhau. Đây là lý do cụ thể để làm phân tích độ nhạy.
- RTE có trích PLR (Jiang et al., 2010.03934), ACCEL (2203.01302) và UED/PAIRED (2012.02096), nhưng không dùng tín hiệu regret hay LP nào. Paper cũng không có phân tích độ nhạy và không có ablation thành phần (chỉ so theo thế hệ ở Table 6).
- Ngưỡng 0.5 là trực giác đến từ RL, nơi nhóm rollout cần có cả thành công lẫn thất bại để có gradient (DAPO dynamic sampling 2503.14476, online difficulty filtering 2504.03380). Nhưng RTE huấn luyện bằng **SFT trên quỹ đạo solver**. Với SFT, tác vụ mà learner luôn thất bại (p̂ = 0) nhưng solver giải được có thể lại là tác vụ có ích nhất. ~~Chưa ai kiểm chứng điều này.~~ *(đã sửa vòng 2:)* Ở math/reasoning đã có bằng chứng liên quan: GRPO và RFT phản ứng khác nhau với lọc độ khó trên cùng prompt (2610.25812, tác vụ đếm tổng hợp), và ReLIFT (2506.07527) cho rằng SFT có lợi hơn ở câu khó nhất (chỉ thấy qua kết quả tìm kiếm, chưa mở). Chưa thấy ai kiểm chứng cho **chọn parent khi sinh tác vụ terminal**.

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1 (độ nhạy).** Với ngân sách xây tác vụ cố định, kết quả cuối thay đổi thế nào khi:
   - ngưỡng τ ∈ {0.25, 0.5, 0.75, không lọc};
   - định nghĩa p̂ là tỷ lệ pass hay p̂^(k);
   - điều kiện solver là ≥1 hay ≥m lần pass?
   - *H1:* khi huấn luyện bằng SFT, τ cao hơn hoặc không lọc không kém τ = 0.5. Khi huấn luyện bằng GRPO, khoảng p̂ ở giữa thắng rõ.
2. **RQ2 (dự đoán giá trị parent).** Đặc trưng rẻ nào dự đoán tốt nhất mức tiến bộ mà child của một parent mang lại?
   - p̂;
   - độ phương sai p̂(1−p̂);
   - khoảng cách solver − learner (một proxy của regret kiểu PAIRED);
   - ALP = |p̂_t − p̂_{t−1}| giữa hai thế hệ;
   - độ mới về kỹ năng (kiểu OMNI 2306.01711).
   - *H2:* ALP và khoảng cách solver − learner dự đoán tốt hơn p̂ đơn thuần.
3. **RQ3 (chọn online).** Một bộ chọn parent dạng bandit theo ALP trên các họ tác vụ (task family) có vượt luật cố định với cùng ngân sách không?

## Công trình gần nhất và khác biệt
(Tra ngày 2026-12-22; nguồn: arXiv abs/HTML qua web search mở rộng. Các ID đã mở trang abs để kiểm tra.)

| Công trình | Đã làm | Ta thêm |
|---|---|---|
| RTE, 2612.10994 | Luật cố định p̂ < 0.5 và solver ≥ 1; không có độ nhạy, không ablation | Phân tích độ nhạy, đo giá trị parent, thử luật LP/regret |
| Envs-FORGE, 2608.14312 | Ước lượng pass rate của từng seed, dùng MILP chọn hành động tổng hợp hướng tới một "learning frontier", huấn luyện bằng RL | Frontier của họ dựa trên mức pass rate hiện tại; abstract không có tín hiệu LP theo thời gian. Ta đo **giá trị child thực tế** và so SFT với RL |
| CalibForge, 2608.06352 | Vùng "learnable" tương đối với solver: bất đồng giữa nhiều solver, hoặc strong-pass/weak-fail | Họ hiệu chỉnh tác vụ theo hành vi solver; ta đặt câu hỏi parent nào đáng phát triển theo tiến bộ của learner |
| TraceGym, 2612.23755 | Curriculum GRPO, nhân 4 trọng số cho env giải được một phần (§3.3) | Một luật cố định khác; ta so nó trong cùng khung |
| SENTINEL, 2606.12908 | Tiến hóa tác vụ theo điểm yếu (làm khó tác vụ đã thuộc, làm dễ tác vụ chưa giải được), τ-bench, RL | Họ không làm trên terminal và không phân tích ngưỡng; ta đo giá trị parent trực tiếp |
| PACE (progress-aware), 2612.23090 | Curriculum ưu tiên nhóm lỗi giảm nhanh nhất gần đây; ALFWorld/WebShop/QA | Ý tưởng LP gần nhất, nhưng họ dùng để chọn context luyện tập, không phải chọn parent để **sinh tác vụ mới**, và không làm trên terminal |
| MAGELLAN, 2502.07709; Self-Evolving Curriculum, 2505.14970; Kalman curriculum, 2607.27610; Thompson-sampled curriculum, 2611.39369 | Chọn goal/prompt theo LP hoặc độ khó ước lượng; môi trường văn bản hoặc math/reasoning | Chuyển sang chọn parent cho tổng hợp tác vụ terminal, với tín hiệu solver − learner |
| PLR 2010.03934, ACCEL 2203.01302, PAIRED 2012.02096, No Regrets 2408.15099 | Chọn/biến đổi level theo regret trong RL cổ điển | Áp dụng các proxy regret này cho LLM agent và so sánh với nhau |

Khoảng trống còn lại (theo phạm vi đã tra): chưa thấy công trình nào trên tác vụ terminal (i) phân tích độ nhạy của luật chọn parent, (ii) đo giá trị child theo từng parent, hay (iii) chỉ ra ngưỡng chọn phụ thuộc vào SFT hay RL. Lưu ý: SPG-Select (2611.18818) đã được xác minh ngày 2026-12-22 (xem mục kiểm tra novelty).

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:** pool parent từ tác vụ terminal công khai (TMax 2606.23321, Endless Terminals 2601.16443). Toán tử sinh child **được giữ cố định** để biến duy nhất là luật chọn parent. Có thể dùng skill grafting rút gọn (một LLM mở chèn một kỹ năng vào tác vụ, kèm verifier), hoặc một toán tử kiểu RST (mở rộng lời giải tham chiếu, 2608.05466).
- **Mô hình:** learner Qwen3.5-4B (MVP); solver là một model mở lớn hơn. Nếu có thời gian, lặp lại với 9B.
- **Đo giá trị parent (RQ2):**
  - Gom parent thành khoảng vài chục họ tác vụ.
  - Với mỗi họ: sinh child, huấn luyện ngắn (LoRA SFT, hoặc vài bước GRPO), rồi đo Δpass trên held-out cùng họ và trên một tập chung.
  - Dùng thiết kế ghép cặp (paired) và nhiều seed. Tính trên họ tác vụ thay vì từng parent riêng lẻ để giảm nhiễu và chi phí.
- **Thí nghiệm độ nhạy (RQ1):** lưới τ × định nghĩa p̂ × điều kiện solver × {SFT, GRPO}. Ngân sách sinh child bằng nhau giữa các ô.
- **Chọn online (RQ3):** bandit ε-greedy hoặc Thompson trên họ tác vụ, với utility = ALP (theo MAGELLAN), chạy 2–3 thế hệ, so với luật RTE và luật của TraceGym.
- **Metric:**
  - pass@1 và pass@4 trên Terminal-Bench 2.0/2.1;
  - Δpass trên held-out theo họ tác vụ;
  - Spearman giữa từng đặc trưng và giá trị parent;
  - chi phí xây tác vụ (token, GPU-giờ).
- **Baseline:** luật RTE (cả hai định nghĩa p̂), chọn ngẫu nhiên, không lọc, luật của TraceGym, frontier pass-rate kiểu Envs-FORGE (bản rút gọn).

## Rủi ro, chi phí, đạo đức
- **Chi phí đo giá trị parent:** mỗi điểm dữ liệu cần một lần huấn luyện ngắn. Đó là lý do gom theo họ tác vụ và dùng LoRA. Nếu vẫn quá đắt, dùng proxy rẻ hơn (thay đổi log-likelihood của lời giải held-out sau vài bước) và báo rõ đây là proxy.
- **Nhiễu:** pass rate trên terminal dao động mạnh giữa các lần chạy (TraceGym Table 3: Base một lần chạy 46.1–55.1%). Cần nhiều seed và kiểm định ghép cặp. Kết quả âm (luật cố định đã đủ tốt) vẫn có ích và vẫn công bố được dưới dạng phân tích.
- **Phụ thuộc vào toán tử sinh:** kết luận có thể chỉ đúng với toán tử đã chọn. Nên thử ít nhất hai toán tử.
- **Đạo đức:** sandbox cách ly; dùng dữ liệu công khai.

## Bước tiếp theo
- [ ] Đọc toàn văn ~~Envs-FORGE (2608.14312) và~~ CalibForge (2608.06352) (Envs-FORGE đã đọc ở vòng 1 và vòng 2) để lấy hàm mục tiêu chính xác của "frontier" và "learnable zone".
- [x] Đọc toàn văn SPG-Select (2611.18818) và PACE (2612.23090) (2026-12-22, xem mục kiểm tra novelty).
- [ ] Pilot: 10 họ tác vụ, Qwen3.5-4B. Đo độ lệch chuẩn của Δpass giữa các seed để tính số họ và số seed cần dùng.
- [ ] Viết sẵn kế hoạch phân tích (pre-registration nội bộ) cho lưới τ trước khi chạy.

## Kiểm tra novelty vòng 1 (2026-12-22)
Người kiểm tra: reviewer phản biện (cố tìm công trình đã làm trước). Nguồn tra: arXiv abs/HTML, web search chế độ mở rộng, OpenReview/ICLR 2027 (qua Paper Digest), Hugging Face Papers.

### Các truy vấn đã chạy
1. `learning progress task selection environment generation LLM agent curriculum terminal coding 2026`
2. `arXiv 2611.18818` (xác minh SPG-Select)
3. `regret-based task selection LLM agent synthetic environments PLR prioritized level replay LLM agent 2026`
4. `"Environment Evolution for Terminal Agents" arXiv 2609.04128`
5. `which tasks to evolve parent selection task synthesis learner pass rate threshold sensitivity agentic data value per-task influence`
6. `SFT versus RL difficulty filter "zero pass rate" tasks teacher solvable learner fails SFT benefit agent training data selection`
7. `learnability p(1-p) prioritized environment generation LLM agent self-evolving tasks learning progress bandit seed selection 2026 arXiv`
8. `openreview ICLR 2027 terminal agent curriculum start-state intermediate state reinforcement learning` (dùng chung với idea 01)
9. Đọc toàn văn HTML: Envs-FORGE 2608.14312, PACE 2612.23090, SPG-Select 2611.18818, Environment Evolution 2609.04128, TraceGym 2612.23755.

### Công trình gần nhất (đã đọc toàn văn)

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| **Envs-FORGE 2608.14312** (mối đe dọa lớn nhất ở phía terminal) | Frontier Gaussian quanh pass rate 0.5: F = exp(−(p̃−τ)²/2σ²), τ=0.5, σ=0.2 (§3.2 Eq. 2). MILP chọn hành động tổng hợp cho từng seed (§3.3 Eq. 3). p̂ ước lượng một lần, giữ cố định (§3.2). Chỉ GRPO (§3.5). Không có phân tích độ nhạy, "transfer-prior sensitivity" để làm sau (§4.5; *đã sửa vòng 2:* Limitations không nói về độ nhạy, chỉ nói mở rộng seed pool và họ model; "transfer prior" là các Δ_a dịch p̂, không phải τ/σ). Không có so sánh khi tắt **MILP solver** (App. A.4; *đã sửa vòng 2:* "solver" ở đây là bộ giải MILP, không phải solver agent). Không đo giá trị theo seed (App. A.5). Chỉ báo điểm đơn, không có phương sai (Table 1: tb-2.0 29.4 so với Evol-Instruct 25.6) | Không có LP theo thời gian, không có regret, không có SFT, không đo giá trị parent, không có độ nhạy ngưỡng. Envs-FORGE là một baseline phải có, không phải bài làm trước |
| Environment Evolution 2609.04128 | Tiến hóa env terminal qua nhiều thế hệ (độ dài, scenario, skill; §3, §4.1). Parent = env được chấp nhận gần nhất, **không dùng rollout của learner để chọn** (§4.1, §5.5). Scheduler chuyển env khi p̂ > τ = 6/8 với B=8 (§4.2 Eq. 2), không ablation τ hay B. RFT rồi GRPO. TB 2.1 Verified, Qwen3.6-27B/35B-A3B. Abstract báo +14.4/+18.0 điểm, text không nêu baseline step 0 | Không có luật chọn parent theo learner. Ngưỡng không được ablation. Đây là bằng chứng thêm rằng các ngưỡng cố định đang lan rộng mà chưa ai kiểm chứng |
| TraceGym 2612.23755 | Trọng số ×4 cho env có 1..K−2 thành công, K=8 (§3.3, Alg. A.1). Ablation lấy mẫu đều: 53.9 so với 56.2 trên TB 2.1 (Table 3), tác giả nói nằm trong dao động giữa các lần chạy. Không sweep dải hay hệ số ×4 | Một luật cố định khác. Bằng chứng của chính họ cho thấy hiệu ứng của luật chọn có thể nằm trong nhiễu, nên RQ1 có ý nghĩa |
| PACE 2612.23090 | LP theo **nhóm lỗi** (task type × error type), G = r_old − r_recent, cộng một ưu tiên ở mức context (§3.2–3.3, Eqs. 2, 5). **Không sinh tác vụ mới**, chỉ replay context trước lỗi (A.1). ALFWorld/WebShop/Search-QA, Qwen3 1.7B/4B, PPO. ~~Không có baseline ngưỡng pass rate hay regret (Table 1)~~ *(đã sửa vòng 2:* Table 1 có PCL, mà PACE mô tả là "selects intermediate-difficulty prompts using an online value model", tức là một baseline chọn theo độ khó trung gian. Không có baseline regret) | LP để chọn cái để replay, không phải chọn parent để sinh tác vụ. Không phải terminal. Không có SFT |
| SPG-Select 2611.18818 (đã xác minh ID) | Profile MIRT từ kết quả nhị phân. Contextual bandit theo surrogate progress cộng UCB, có cận pseudo-regret (§3). Chọn trong pool **cố định**, **không cập nhật trọng số**: chỉ tích lũy skill/insight (SkillRL, ExpeL, Reflexion; §4.1). ALFWorld/WebShop (Table 1) | Không sinh tác vụ, không huấn luyện mô hình, không phải terminal, không có baseline LP hay ngưỡng |
| RTE 2612.10994 | p̂ < 0.5 và solver ≥ 1 (§3.2, App. C Eq. 2), không có độ nhạy (theo phân tích seed paper trong repo) | Như cũ |

Không tìm thấy công trình nào đo giá trị của từng tác vụ hay từng parent (data valuation, influence) cho dữ liệu agent terminal (truy vấn 5–6). Truy vấn 6 cho thấy bằng chứng về việc lọc zero-pass chỉ có ở phía RL (ví dụ NebulaExp-8B 2606.26671 và TopoCurate 2603.01714, chỉ thấy qua kết quả tìm kiếm, chưa mở). Không thấy bài nào kiểm chứng tác vụ "solver giải được, learner luôn thất bại" có lợi cho SFT. Đây là điểm mạnh nhất còn lại của H1.

### Đánh giá
| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 3 | Chọn task theo LP, progress hay regret cho LLM agent **đã có** (PACE, SPG-Select, MAGELLAN, SEC). Phần còn mới: đo trực tiếp giá trị parent trong bài toán *sinh* tác vụ terminal, và giả thuyết ngưỡng tối ưu đổi chiều giữa SFT và RL |
| Feasibility (≤8 GPU, 4–9B) | 3 | Mỗi điểm giá trị parent cần một lần huấn luyện ngắn (LoRA) cộng đánh giá nhiều seed. Lưới τ × p̂ × solver × {SFT, GRPO} rất đắt. Phải cắt lưới (xem dưới) |
| Impact | 3 | Mọi pipeline đang dùng ngưỡng cố định (RTE, Envs-FORGE, TraceGym, Env-Evolution). Một kết quả "ngưỡng phụ thuộc vào SFT hay RL" hoặc "ngưỡng không quan trọng" đều dùng được ngay |
| Scoop risk | 3 | Chưa thấy ai làm phân tích này. Nhưng Envs-FORGE đã ghi độ nhạy là future work (§4.5), nên một bản v2 có thể chiếm một phần RQ1 |

**Verdict: THU HẸP.** Câu "Một câu" đã được viết lại ở đầu file.

Thay đổi trong câu hỏi nghiên cứu:
- **RQ1 (chính):** cắt lưới còn τ ∈ {0.25, 0.5, không lọc} × {SFT, GRPO} × hai định nghĩa p̂. Điều kiện solver cố định ở ≥1, chỉ thử ≥m nếu còn ngân sách. Thêm hai luật làm điểm so sánh: frontier Gaussian của Envs-FORGE (τ=0.5, σ=0.2) và dải 1..K−2 của TraceGym.
- **RQ2 (chính):** giữ nguyên. Thêm đặc trưng "surrogate progress" kiểu SPG-Select và G kiểu PACE làm ứng viên dự đoán.
- **RQ3 (phụ):** bandit theo ALP chỉ còn là thí nghiệm phụ. Nếu thiếu ngân sách thì bỏ. Không nhận đóng góp về phương pháp chọn theo LP.
- Báo phương sai giữa các seed là bắt buộc. Cả Envs-FORGE (Table 1) lẫn TraceGym (Table 3) đều không đủ để tách hiệu ứng luật chọn khỏi nhiễu. Đó là lý do chính bài này cần tồn tại.

Kill condition: nếu idea 07 (ablation có kiểm soát) cho thấy chọn theo learner không khác chọn ngẫu nhiên ở 4–9B, RQ1 chỉ còn là kết quả âm. Khi đó gộp 02 vào 07.

## Kiểm tra chéo vòng 2 (2026-12-23)
Người kiểm tra: reviewer độc lập vòng 2. Không mặc định tin vòng 1. Đã tự mở arXiv HTML/abs của từng bài trong bảng dưới. Mục nào chỉ thấy qua kết quả tìm kiếm thì ghi rõ.

### Kiểm tra sự thật
| Nhận định vòng 1 | Kết quả | Vị trí nguồn |
|---|---|---|
| Envs-FORGE: F = exp(−(p̃−τ)²/2σ²), τ=0.5, σ=0.2 | ĐÚNG. p̃ = clip(p̂ + Δ_a·γ_d, 0, 1), với Δ_increase=−0.25, Δ_reduce=0.25, Δ_diversify=0 | 2608.14312 §3.2 Eq. 2 |
| Envs-FORGE: p̂ ước lượng một lần rồi giữ cố định; chỉ GRPO | ĐÚNG ("computed before candidate construction and remains fixed during optimization"; "trained with GRPO…"). Không có SFT | 2608.14312 §3.2, §3.5 |
| Envs-FORGE: không có phân tích độ nhạy; "transfer-prior sensitivity" để làm sau (§4.5, Limitations) | ĐÚNG MỘT PHẦN. §4.5 có câu "Expanded component studies can isolate … transfer-prior sensitivity". Limitations không nhắc độ nhạy, chỉ nói "Scaling the seed pool and model family". "Transfer prior" là các Δ_a, không phải τ/σ. **Không có chỗ nào ghi độ nhạy τ/σ là future work** (đã sửa trong bảng vòng 1) | 2608.14312 §4.5, Limitations |
| Envs-FORGE: không so sánh khi tắt solver (A.4); không đo giá trị theo seed (A.5) | ĐÚNG, nhưng dễ hiểu nhầm. "Solver-off" là tắt **bộ giải MILP**, không phải solver agent (đã sửa). A.5 là 5 trace định tính có p̂/F theo seed, không đo pass rate sau khi materialize | 2608.14312 App. A.4, A.5 |
| Envs-FORGE Table 1: tb-2.0 29.4 so với Evol-Instruct 25.6, điểm đơn, không có phương sai | ĐÚNG. Model chính là Qwen 3.5 35B. Có thêm phân tích theo cỡ model 4B/9B/27B/35B trên tb-core | 2608.14312 Table 1 |
| SPG-Select: chọn từ pool cố định, không cập nhật trọng số, MIRT + bandit UCB, ALFWorld/WebShop, không có baseline LP hay ngưỡng | ĐÚNG. "Actor-model parameters remain fixed"; backend SkillRL, ExpeL, Shared Reflexion (bản sửa của Reflexion). Baseline chỉ có Uniform và các biến thể của chính nó | 2611.18818 §3, §4.1, Thm 5.2, Table 1 |
| TraceGym: ×4 cho env có 1..K−2 thành công, K=8; Uniform 53.9 so với 56.2 "within trial-to-trial variation"; không sweep dải hay hệ số | ĐÚNG | 2612.23755 §3.3, Alg. A.1, Table 3, Table 8, §5.6 |
| PACE: G = r_old − r_recent theo (task type × error type); không sinh tác vụ mới; ALFWorld/WebShop/Search-QA, Qwen3 1.7B/4B; không có baseline ngưỡng pass rate hay regret | ĐÚNG phần đầu. **SAI một phần:** Table 1 có PCL, mà PACE mô tả là "selects intermediate-difficulty prompts using an online value model", tức là một baseline chọn theo độ khó. Không có baseline regret (đã sửa trong bảng vòng 1) | 2612.23090 Eq. 2, Related work, Table 1 |
| Environment Evolution: parent = env được chấp nhận gần nhất, không dùng rollout learner; τ=6/8, B=8, không ablation τ/B | ĐÚNG. So sánh duy nhất về scheduler là EL với random trong 50 bước RL đầu (Fig. 5) | 2609.04128 §4.1, §4.2 Eq. 2, §5.5, Fig. 5 |
| RTE: p̂ ở §3.2 là "fraction of its attempts that pass", ở App. C là p̂^(k) "succeeds at least once in k attempts"; 4–6 / 2–4 lần thử | ĐÚNG. 4–6 / 2–4 là số lần thử thực tế trong dữ liệu. §3.2 nói số lần thử "can be chosen to fit the rollout budget". RTE v2 (16/12/2026) vẫn không có độ nhạy hay ablation | 2612.10994v2 §3.2, App. C Eq. 2 |
| RTE trích PLR, ACCEL, PAIRED | ĐÚNG về thực chất. Có trích bài gốc (Jiang 2021; Parker-Holder 2022; Dennis 2020) nhưng text không gọi tên ACCEL hay PAIRED | 2612.10994 Related work |

Tóm tắt: 11 nhận định, 9 đúng hoàn toàn, 2 đúng một phần (Envs-FORGE Limitations/solver-off; PACE baseline). Không có số sai.

### Truy vấn mới (web search chế độ mở rộng, cách diễn đạt khác vòng 1)
1. `difficulty threshold sensitivity task selection SFT distillation vs RL pass rate band agent data`
2. `which tasks to distill: learner pass rate zero teacher solves SFT data selection agent "zone of proximal development" ablation`
3. `goldilocks difficulty data selection differs between supervised fine-tuning and reinforcement learning optimal difficulty study 2026`
4. `"optimal difficulty" SFT versus RL agentic tasks data selection pass rate learner fails teacher succeeds distillation helps most hard tasks agents 2026`
5. `terminal agent task synthesis seed selection value of seed task influence learner progress December 2026 arXiv`
6. `learner-guided task construction terminal agents RL instead of SFT parent selection threshold ablation pass rate 0.5`
7. Semantic Scholar API, citations của Envs-FORGE và RTE: bị lỗi 429, **chưa kiểm được** danh sách bài trích.

### Mối đe dọa mới
| Công trình | Đã làm | Mức đe dọa với claim thu hẹp |
|---|---|---|
| Is it RL or Data? 2610.25812 (đã mở abs) | GRPO và RFT trên cùng prompt, ba tập Easy/Mixed/Curated. Curation làm RFT giảm 2.7 điểm, dữ liệu mixed làm RFT tăng 3.7 điểm. Bằng chứng cho GRPO trên mixed "inconclusive". Tác vụ đếm tổng hợp, Qwen3-4B-Base, 3 seed | **Vừa.** Đây là bằng chứng trực tiếp rằng lọc độ khó tác động khác nhau lên SFT-kiểu-RFT và GRPO, tuy ở bài toán đơn bước. Ý (iii) không còn là giả thuyết hoàn toàn mới. Phần mới là terminal, chọn parent để **sinh** tác vụ, và SFT trên quỹ đạo **solver** (không phải RFT trên rollout của chính learner) |
| ReLIFT 2506.07527; "Why Does RL Generalize Better Than SFT?" (CVPR 2026); Select and Improve 2606.13125 (2606.13125 đã mở abs, hai bài còn lại chỉ thấy qua kết quả tìm kiếm) | Math/VLM: SFT có lợi ở câu khó nhất, RL ở câu dễ hơn (ReLIFT). SFT trên dữ liệu độ khó trung bình bằng RL về OOD (CVPR). RL cần dữ liệu khó hơn SFT (2606.13125, theo kết quả tìm kiếm; abs không nói thẳng) | Vừa. Tiền lệ phải trích cho H1. Không có bài nào trên agent hay terminal |
| TMin 2612.04874 (đã mở HTML) | RL terminal với một pool "learnable" động: giữ tác vụ có pass rate trong 1/8–6/8, loại khi vượt 85%, dưới 5% sau ≥2 lượt, hoặc đủ 6 lượt (§2.2–2.3, Table 4). Ablation duy nhất là cỡ pool (App. C, Fig. 8). Không có độ nhạy ngưỡng, không SFT | **Không scoop**, nhưng củng cố động lực: thêm một luật ngưỡng cố định trên terminal chưa ai kiểm chứng. Thêm vào nhóm baseline. Chạy trên 4 GPU 48 GB, nên hợp với 8 GPU |
| GRAPE / Don't Discard Your Rollouts 2611.26803 (chỉ kết quả tìm kiếm) | Chia prompt theo pass rate: SFT trên prompt toàn đúng, DPO trên prompt mixed | Thấp. Đây là quy tắc chia dữ liệu theo pass rate cho từng phương pháp, không phải phân tích độ nhạy |
| AgentFrontier 2510.24695 (đã mở abs) | Tổng hợp dữ liệu agent ở vùng ZPD ("cannot solve alone but can master with guidance"), dùng cho CPT và post-training | Thấp. Không phải terminal, abstract không có ablation dải độ khó. Nên trích như tiền lệ của ý "tác vụ learner thua, solver thắng" |

Không tìm thấy bài nào (tính đến 2026-12-23) làm sweep ngưỡng chọn parent/seed trong sinh tác vụ terminal, hay so dải tối ưu giữa SFT-trên-solver và GRPO cho tác vụ terminal.

### Nhận định vòng 2
- Điểm mạnh nhất còn lại: **năm** pipeline terminal (RTE, Envs-FORGE, TraceGym, Environment Evolution, TMin) đều dùng ngưỡng hoặc dải cố định (0.5; Gaussian τ=0.5 σ=0.2; 1..K−2; 6/8; 1/8–6/8 + 85%/5%), và **không bài nào** sweep ngưỡng. TraceGym tự nói khác biệt giữa luật chọn nằm trong nhiễu.
- Ý (iii) "dải tối ưu đổi chiều giữa SFT và RL" đã có tiền lệ ở math (2610.25812, ReLIFT). Phải viết lại thành kiểm chứng trên terminal và trong bối cảnh sinh tác vụ, không nhận là phát hiện mới về nguyên lý.
- RQ2 (đặc trưng dự đoán giá trị parent) đắt và nhiễu. Giữ làm phân tích phụ, tính trên cùng các lần chạy của RQ1, không chạy thêm.
- RQ3 (bandit theo ALP): bỏ hẳn. PACE, SPG-Select, MAGELLAN đã phủ, và nó làm loãng câu chuyện.

### Verdict vòng 2: THU HẸP THÊM
**Claim đóng góp cuối (một câu):** Trên tác vụ terminal với toán tử sinh child cố định, ta sweep có kiểm soát nhiễu (nhiều seed, ghép cặp) các luật chọn parent/seed theo pass rate đang được dùng (RTE p̂<0.5 với hai định nghĩa p̂, Gaussian frontier của Envs-FORGE, dải 1..K−2 của TraceGym, dải 1/8–6/8 của TMin, không lọc), dưới hai chế độ huấn luyện là SFT trên quỹ đạo solver và GRPO. Câu hỏi là khác biệt giữa các luật có vượt nhiễu giữa seed không, và dải tối ưu có dịch giữa SFT và RL như kết quả ở math (2610.25812) gợi ý không.

- Lưới tối thiểu: 6 luật (RTE với 2 định nghĩa p̂, Envs-FORGE, TraceGym, TMin, không lọc) × {SFT, GRPO} × ≥3 seed, model 4B. Kết quả âm ("luật nào cũng như nhau trong nhiễu") vẫn là đóng góp, và nên viết sẵn như một kết cục hợp lệ trong kế hoạch phân tích.
- Kill condition bổ sung: nếu Envs-FORGE v2 hoặc TMin v2 công bố sweep ngưỡng có phương sai trên terminal, chỉ còn giữ nhánh SFT so với RL. Nếu nhánh đó cũng có, bỏ idea hoặc gộp vào 07.

**Điểm tiềm năng đóng góp tổng thể: 3/5** (gần 2.5 nếu kết quả âm). Tác động thực tế cao vì mọi pipeline đang dùng ngưỡng cố định, nhưng novelty về nguyên lý thấp và đây thuần là empirical/benchmark study.
**Venue thực tế:** workshop (agent learning / data-centric ML ở NeurIPS hoặc ICLR), hoặc Findings ACL/EMNLP nếu có kết quả dương rõ cho việc dải dịch giữa SFT và RL. Hội nghị chính khó.

`status` giữ nguyên `scoping`.
