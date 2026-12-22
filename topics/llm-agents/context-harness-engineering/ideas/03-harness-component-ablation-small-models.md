---
title: "Thành phần harness nào quan trọng với mô hình mở cỡ nhỏ? Ablation giai thừa"
type: research-idea
topic: llm-agents/context-harness-engineering
status: scoping
owner:
date: 2026-12-22
seed_papers: []
gaps: [H3]
tags: [harness, scaffold, open-models, ablation, swe-bench]
target_venue: "Workshop (DL4C, AIware, LLM4Code); chỉ nhắm Findings nếu bản thu nhỏ cho kết quả tương tác rõ"
repo:
---

# Ablation harness trên mô hình mở cỡ nhỏ

## Một câu
Bật và tắt từng thành phần harness (todo/planning, subagent, compaction, vòng kiểm tra test hoặc lint, bộ tool tối giản hay đầy đủ) theo thiết kế giai thừa, trên 2–3 mô hình mở cỡ 7–32B. Mục tiêu là định lượng đóng góp và tương tác của từng thành phần.

## Động lực
- SWE-Bench Pro V2 (2610.24206, §4.5, Bảng 3): chênh lệch giữa scaffold là 0.9 điểm (GLM-5.3) và 1.7 điểm (Kimi K3), nhưng 7.5 điểm ở Inkling, mô hình điểm thấp nhất trong ba (89.9 trên V2). Đây là ba mô hình gần trần, **không** phải bằng chứng cho mô hình 7–32B. Bài IRT 2611.41619 tách phương sai: mô hình chiếm khoảng 81–91%, scaffold 5–14%, cặp mô hình × scaffold 4–5%, và tác giả mô tả năng lực là "chỉ hơi không cộng tính" (theo abstract). Harness vẫn là hộp đen (lượt chạy công khai).
- Với các nhóm ít GPU, câu hỏi thực tế là: nên đầu tư vào thành phần harness nào cho mô hình nhỏ?

## Thiết kế
- **Harness gốc:** một agent loop mã nguồn mở tối giản (dạng mini-SWE-agent), để bật tắt từng thành phần dễ dàng.
- **Yếu tố:** 5 thành phần nhị phân. Dùng thiết kế fractional factorial (2^(5-1) = 16 cấu hình) để giảm chi phí.
- **Tác vụ:** một tập con nhỏ, đã cố định, của SWE-bench Verified hoặc Terminal-Bench (khoảng 100 tác vụ). Chạy nhiều seed.
- **Phân tích:** mô hình hồi quy với hiệu ứng chính và tương tác bậc hai, cộng chi phí token.

## Rủi ro
- Chi phí cao: 16 cấu hình × 3 mô hình × 100 tác vụ × số seed. Cần tính GPU-giờ trước. Kaggle có thể không đủ.

## Bước tiếp theo
- [ ] Ước tính chi phí cho 1 cấu hình, 1 mô hình, 20 tác vụ.
- [ ] Đọc 2609.00006 để lấy danh sách thành phần harness đã được hệ thống hóa.

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** abstract (trang arXiv + arXiv API) của các bài trong bảng; đọc HTML (qua công cụ trích) của 2609.32459, 2609.20804, 2610.24206 (§4.5) và 2607.03691; khoảng 4 lần web search về component ablation, mini-SWE-agent, small open models + scaffold. Chưa đọc toàn văn đầy đủ bài nào.

### Kết luận novelty: **partial, phần lớn đã có người làm**

Hai bài 09/2026 đã làm đúng "ablation từng thành phần harness trên một harness tối giản" mà idea này đề xuất. Phần còn lại hẹp: (1) thiết kế **giai thừa** có ước lượng **tương tác** (cả hai bài đều thêm/bớt từng thành phần một), (2) **nhiều seed** (cả hai chạy 1 lượt mỗi cấu hình), (3) **vòng kiểm tra test/lint** như một yếu tố (2609.20804 giữ cố định post-edit diagnostics; 2609.32459 không có yếu tố này), (4) mô hình **≤14B** (bài gần nhất chỉ có Nemotron-3 30B là ≤32B).

### Công trình gần nhất

| Công trình | Đã làm | Còn thiếu |
|---|---|---|
| [Hu et al., Beyond the Model: Demystifying Harness Effects in SE Agents, arXiv 2609.32459](https://arxiv.org/abs/2609.32459) | NanoHarness dựng trên mini-SWE-agent. Thêm từng thành phần: tool registry, context compression, explicit planning (kiểu TodoWrite), subagent chung và subagent chuyên tác vụ, lazy skills. Trên ProgramBench (200 tác vụ): subagent chuyên tác vụ +5.91 điểm (Qwen3.7-Max), compression −4.86 điểm, subagent chung làm giảm. Cả NanoHarness: +7.37 (Qwen) và +6.21 (DeepSeek-V4-Pro). Hơn 10B/20B prompt token, ước tính hơn 7.000 USD API | Mô hình API lớn; thêm từng cái một, không ước lượng tương tác; không seed, không CI; không có yếu tố test loop; không công bố code (theo bản HTML) |
| [Fan et al., An Empirical Study of Harness Design for Coding Agents, arXiv 2609.20804](https://arxiv.org/abs/2609.20804) | Harness nhẹ, vòng lặp cố định; biến planning, action space (tool riêng vs bash), context management (5 chiến lược × 4 mức ngân sách window). 176 setting, SWE-Bench Verified (500) + Terminal-Bench 2.1 (89). Mô hình: Nemotron-3 30B/120B/550B, Mistral-Medium-3.5-128B. Planning giúp mô hình yếu, giúp mô hình mạnh tiết kiệm chi phí; rule-based elision trước summarization hiệu quả nhất | 1 lượt/setting; post-edit diagnostics (ruff/pyflakes) **giữ cố định**; không subagent; không có mô hình ≤14B |
| [Bulut, Model or Scaffold? (IRT), arXiv 2611.41619](https://arxiv.org/abs/2611.41619) | 166 lượt SWE-bench Verified + 143 lượt Terminal-Bench 2.0 công khai; mô hình 81–91% phương sai, scaffold 5–14%, cặp 4–5% | Harness hộp đen |
| [Ben Sghaier et al., Don't Blame the LLM, arXiv 2607.03691](https://arxiv.org/abs/2607.03691) | 35 bản Qwen Code, cố định Qwen3-Next-80B-A3B, 50 tác vụ SWE-bench Verified; resolve rate trung bình 30.5%, không có xu hướng có ý nghĩa (Spearman ρ = 0.208, p = 0.231) | So phiên bản, không tách thành phần có kiểm soát |
| [Vats & Golev, The Scaffold Effect, arXiv 2607.22585](https://arxiv.org/abs/2607.22585) | 3 harness (Goose, OpenCode, OpenHands-SDK) × 2 mô hình, 50 tác vụ Terminal-Bench Pro; chênh pass rate 0–8 điểm, token/tác vụ giải được chênh tới 40 lần | Harness nguyên khối |
| [SWE-Bench Pro V2, arXiv 2610.24206](https://arxiv.org/abs/2610.24206) | Spread giữa scaffold: 0.9 / 1.7 / 7.5 điểm cho 3 mô hình gần trần | Không có mô hình nhỏ |
| [DCAS, arXiv 2608.06113](https://arxiv.org/abs/2608.06113); [Bud ContextCompact 2.0, arXiv 2610.25516](https://arxiv.org/abs/2610.25516) | Lần lượt: so no-plan / self-plan / external-plan với Qwen3-Coder-30B-A3B; compaction cho mô hình nhỏ (theo snippet search, chưa mở abstract) | Một thành phần mỗi bài |
| [Barbaste et al., Harness Engineering: 11 systems, arXiv 2609.00006](https://arxiv.org/abs/2609.00006) | Khảo sát mã nguồn 11 harness, 29 design pattern, scaffold tối thiểu 90 dòng | Không chạy thực nghiệm ablation |

### Có khả thi với ngân sách nhóm không? **Bản gốc: không. Bản thu nhỏ: có điều kiện.**

**Giả định (chưa đo, phải thay bằng số pilot):** 40 bước/lượt (Gloaguen v3 báo Sonnet-4.5 khoảng 54 bước trên SWE-bench, ta đặt giới hạn 40); khoảng 300 token output/bước, tức khoảng 12k token output/lượt; có prefix caching nên mỗi bước chỉ prefill phần observation mới, khoảng 1.5k token; mô hình 7–8B lượng tử 4-bit chạy vLLM trên 1 T4, throughput gộp (8 request song song) khoảng 100–200 token output/giây và khoảng 1–2k token prefill/giây.
→ Thời gian GPU mỗi lượt khoảng **1.5–4 phút**. Nếu không có prefix caching (prefill lại toàn bộ 15k token mỗi bước) thì gấp vài lần.

| Kịch bản | Số lượt | GPU-giờ (chỉ phần mô hình 8B) | Ghi chú |
|---|---|---|---|
| Bản gốc: 16 cấu hình × 3 mô hình × 100 tác vụ × 3 seed | 14.400 | khoảng 360–960 (nếu mọi mô hình nhanh như 8B; mô hình 32B chậm hơn nhiều và không vừa 1 T4) | Với quota Kaggle khoảng 30 giờ GPU/tuần (kiểm lại quota hiện tại), mất hơn 12 tuần chỉ riêng phần 8B. **Không khả thi** |
| Thu nhỏ A: giai thừa đầy đủ 2^4 = 16 cấu hình × 30 tác vụ × 2 seed × 1 mô hình 8B cục bộ | 960 | khoảng 24–64 | Ước lượng được mọi tương tác bậc hai (không alias). Khoảng 1–2 tuần quota |
| Thu nhỏ B: 2^(4−1) = 8 cấu hình (resolution IV) × 50 tác vụ × 3 seed × 1 mô hình 8B | 1.200 | khoảng 30–80 | Hiệu ứng chính sạch, tương tác bậc hai bị alias theo cặp |
| Bổ sung: Qwen3-Coder-30B-A3B qua API, 8 cấu hình × 25 tác vụ × 2 seed | 400 | 0 GPU | Token input khoảng 400 × 40 × 15k = 240M nếu không có cache; chi phí = 240 × giá input/1M token + phần output. Chỉ chạy nếu nhà cung cấp có prefix caching |

**Ràng buộc chặn:** SWE-bench và Terminal-Bench cần Docker; Kaggle không cho chạy Docker daemon. Môi trường tác vụ phải chạy trên máy CPU có Docker (máy lab). Phần mô hình chạy trên GPU lab hoặc qua API. Nếu chỉ có Kaggle thì idea này không chạy được như thiết kế.

**Khuyến nghị:** **thu nhỏ, chưa drop.** Chọn kịch bản A (giai thừa đầy đủ 2^4 trên 1 mô hình 8B cục bộ) vì đóng góp mới duy nhất là **tương tác**. Bỏ yếu tố subagent (đắt, và 2609.32459 đã thấy subagent chung làm hại). **Tiêu chí dừng:** nếu pilot cho thấy baseline 8B giải được dưới khoảng 5% tập tác vụ đã chọn (floor effect, không đo được tương tác), chuyển sang tác vụ dễ hơn; nếu vẫn sàn thì đổi status sang `dropped`.

### Đóng góp đã mài lại
- **C1.** Ablation giai thừa đầy đủ 2^4 trên mô hình mở 7–8B, ước lượng hiệu ứng chính và **mọi tương tác bậc hai** bằng hồi quy logistic hỗn hợp (random effect theo tác vụ), kèm CI qua nhiều seed. Hai bài gần nhất không có tương tác và không có seed.
- **C2.** Đưa **vòng kiểm tra (chạy test/lint sau khi sửa)** vào làm yếu tố. Đây là thành phần mà 2609.20804 giữ cố định.
- **C3.** Đường cong chi phí: token và thời gian GPU cho mỗi tác vụ giải được, theo từng cấu hình. Đây là thứ nhóm ít GPU cần.
- **C4 (tùy chọn).** So với một điểm 30B (Qwen3-Coder-30B-A3B qua API) ở 8 cấu hình để xem tương tác mô hình × thành phần có đổi dấu không.

### Thiết kế
- **Harness:** mini-SWE-agent (bash-only; theo snippet của [2604.03515](https://arxiv.org/abs/2604.03515) thì nó không có compaction, cần kiểm lại) làm gốc; mỗi yếu tố là một cờ bật tắt.
- **4 yếu tố nhị phân:** (P) planning/todo; (C) context management: không vs rule-based elision (theo 2609.20804, elision tốt hơn summarization); (V) vòng test/lint sau mỗi lần sửa; (T) bộ tool: bash-only vs bash + tool edit/view có cấu trúc.
- **Tác vụ:** 30 tác vụ SWE-bench Verified ở mức khó thấp nhất theo annotation độ khó của bản Verified (kiểm tra lại trường này trước khi dùng), chọn cố định, công bố danh sách ID.
- **Mô hình:** 1 mô hình 7–8B (ví dụ Qwen3-8B hoặc Qwen2.5-Coder-7B-Instruct). Tránh mô hình đã fine-tune riêng cho một scaffold (ví dụ SWE-agent-LM) vì sẽ thiên vị cấu hình gần scaffold đó.
- **Metric:** resolve rate, token vào/ra, số bước, GPU-giây/lượt, tỷ lệ lỗi theo loại (format lỗi, hết bước, tràn context).

### Rủi ro
- Floor effect ở 7–8B (xem tiêu chí dừng).
- Docker + GPU tách rời: độ trễ mạng giữa máy môi trường và máy mô hình làm tăng wall-clock.
- Kết quả trùng với 2609.20804 (planning giúp mô hình yếu): khi đó giá trị còn lại chỉ là C1 (tương tác) và C2.
- Bài mới ra: hướng này có 2 bài lớn trong 09/2026; khả năng bị lấp tiếp là cao.

### 3 bước tiếp theo
1. Đọc toàn văn 2609.20804 và 2609.32459: lấy kích thước mô hình, giới hạn bước, số token thực tế; xác nhận không có seed và không có tương tác.
2. Pilot: 1 cấu hình (tất cả tắt) × 20 tác vụ × 1 seed với mô hình 8B, đo baseline resolve rate, bước, token, GPU-giây. Thay bảng giả định ở trên bằng số đo.
3. Chốt hạ tầng: máy nào chạy Docker, máy nào chạy mô hình; nếu không có máy Docker thì báo nhóm và cân nhắc `dropped`.
