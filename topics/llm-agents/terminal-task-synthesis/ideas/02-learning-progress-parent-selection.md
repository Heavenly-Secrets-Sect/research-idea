---
title: "Chọn parent theo learning progress thay vì ngưỡng p̂ < 1/2: parent nào sinh ra child có ích?"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: seed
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
Đo trực tiếp **giá trị của parent** (học trên child của parent đó làm learner tiến bộ bao nhiêu), rồi dùng số đo này để (i) phân tích độ nhạy của luật cố định trong RTE (p̂ < 1/2 và solver pass ≥ 1), và (ii) so luật đó với các luật chọn theo **learning progress (LP)** và **regret** lấy từ curriculum RL (PLR, PAIRED, ALP/MAGELLAN). Ta kiểm tra thêm một giả thuyết: ngưỡng tối ưu phụ thuộc vào cách huấn luyện (SFT hay RL).

## Động lực và gap
- RTE (2612.10994, §3.2 và Appendix C Eq. 2) chọn parent khi tỷ lệ pass của learner dưới 0.5 và solver cố định pass ít nhất một lần. Paper không biện minh cho 0.5 ngoài việc nói nó loại bỏ tác vụ learner đã giải ổn định, và có thể chỉnh được. Số lần thử k cũng không cố định: 4–6 với TerminalLego, 2–4 với TerminalWorld (Appendix C).
- Định nghĩa p̂ không nhất quán: phần mô tả (§3.2) dùng "tỷ lệ lần thử pass", còn Eq. 2 dùng p̂^(k), xác suất có ít nhất một lần thành công trong k lần. Với cùng ngưỡng 0.5, hai định nghĩa chọn ra những tập parent khác nhau. Đây là lý do cụ thể để làm phân tích độ nhạy.
- RTE có trích PLR (Jiang et al., 2010.03934), ACCEL (2203.01302) và UED/PAIRED (2012.02096), nhưng không dùng tín hiệu regret hay LP nào. Paper cũng không có phân tích độ nhạy và không có ablation thành phần (chỉ so theo thế hệ ở Table 6).
- Ngưỡng 0.5 là trực giác đến từ RL, nơi nhóm rollout cần có cả thành công lẫn thất bại để có gradient (DAPO dynamic sampling 2503.14476, online difficulty filtering 2504.03380). Nhưng RTE huấn luyện bằng **SFT trên quỹ đạo solver**. Với SFT, tác vụ mà learner luôn thất bại (p̂ = 0) nhưng solver giải được có thể lại là tác vụ có ích nhất. Chưa ai kiểm chứng điều này.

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

Khoảng trống còn lại (theo phạm vi đã tra): chưa thấy công trình nào trên tác vụ terminal (i) phân tích độ nhạy của luật chọn parent, (ii) đo giá trị child theo từng parent, hay (iii) chỉ ra ngưỡng chọn phụ thuộc vào SFT hay RL. Lưu ý: SPG-Select (2611.18818) có bộ chọn tác vụ với cận pseudo-regret cho agent tiến hóa kỹ năng. Kết quả này mới thấy qua kết quả tìm kiếm, **chưa mở abs để kiểm tra**.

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
- [ ] Đọc toàn văn Envs-FORGE (2608.14312) và CalibForge (2608.06352) để lấy hàm mục tiêu chính xác của "frontier" và "learnable zone".
- [ ] Mở abs SPG-Select (2611.18818) và PACE (2612.23090) để kiểm tra phần trùng lặp.
- [ ] Pilot: 10 họ tác vụ, Qwen3.5-4B. Đo độ lệch chuẩn của Δpass giữa các seed để tính số họ và số seed cần dùng.
- [ ] Viết sẵn kế hoạch phân tích (pre-registration nội bộ) cho lưới τ trước khi chạy.
