---
title: "Context engineering khi người dùng viết tiếng Việt: ngôn ngữ của file hướng dẫn, chi phí token và mức tuân thủ"
type: research-idea
topic: llm-agents/context-harness-engineering
status: scoping
owner:
date: 2026-12-22
seed_papers: []
gaps: [H5, H2]
tags: [multilingual, vietnamese, instruction-following, tokenization]
target_venue: "Chạy chung với idea 02; bài ngắn riêng (nếu đủ kết quả) ở VLSP, PACLIC, hoặc MRL workshop"
repo:
---

# Context engineering cho tiếng Việt

## Một câu
Với cùng một nội dung, viết system prompt và file hướng dẫn bằng tiếng Việt, tiếng Anh, hay trộn hai thứ tiếng (tiếng Việt nhưng giữ thuật ngữ tiếng Anh) thì agent tuân thủ quy tắc, hoàn thành tác vụ và tốn token khác nhau thế nào?

## Động lực
- Nhiều nhóm ở Việt Nam, kể cả nhóm mình, viết CLAUDE.md bằng tiếng Việt và giữ thuật ngữ tiếng Anh. Chưa thấy dữ liệu nào cho biết đây có phải lựa chọn tối ưu không.
- Tiếng Việt có thể tốn nhiều token hơn tiếng Anh với cùng nội dung, nhưng mức chênh **phụ thuộc mạnh vào tokenizer**: với vocabulary đa ngôn ngữ lớn (khoảng 150K) thì gần bằng tiếng Anh (Do, NeurIPS 2026 workshop, xem mục Đào sâu). Vì vậy chi phí token phải đo theo từng tokenizer, không được giả định.

## Thiết kế
- **Nội dung:** một bộ file hướng dẫn và quy tắc, dịch sang 3 biến thể (người dịch kiểm tra lại).
- **Tác vụ:** dùng lại các tác vụ có bẫy quy tắc của idea 01 và 02, kèm yêu cầu người dùng viết bằng tiếng Việt.
- **Metric:** tỷ lệ vi phạm, tỷ lệ thành công, token, và ngôn ngữ của câu trả lời có đúng yêu cầu không.
- **Mô hình:** mô hình mở đa ngôn ngữ, cộng 1 API model.

## Bước tiếp theo
- [ ] Quyết định gộp vào idea 02 hay tách thành bài workshop riêng.

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** khoảng 5 lần web search (prompt language và instruction following, system prompt không phải tiếng Anh, chi phí token tiếng Việt, coding agent đa ngôn ngữ, IFEval tiếng Việt); đọc abstract trên arXiv của các bài trong bảng và trang NeurIPS của bài Tokenization Tax. Chưa đọc toàn văn bài nào.

### Kết luận novelty: **open** (cho đúng câu hỏi của idea), nhưng là đóng góp hẹp

Không thấy công trình nào so **ngôn ngữ của file hướng dẫn / system prompt của coding agent** (vi / en / trộn) theo cả tuân thủ quy tắc, success và token. Các bài gần nhất hoặc đo instruction following đa ngôn ngữ chung chung (không phải agent, không có tiếng Việt được xác nhận), hoặc đo coding agent đa ngôn ngữ nhưng ngôn ngữ nằm ở **đề bài**, không ở **file hướng dẫn**, và không có tiếng Việt.

### Công trình gần nhất

| Công trình | Đã làm | Khác với ta |
|---|---|---|
| [Mason, Imperative Interference, arXiv 2603.25015](https://arxiv.org/abs/2603.25015) | Một system prompt production tách 56 khối, 4 ngôn ngữ, 4 mô hình, 22 probe: các chỉ dẫn "hợp tác" ở tiếng Anh lại "cạnh tranh" ở tiếng Tây Ban Nha; viết lại một khối ở dạng trần thuật giảm 81% phương sai giữa các ngôn ngữ (p = 0.029) | Không phải coding agent, không đo vi phạm trên tác vụ, không có tiếng Việt (theo trang abstract chỉ nêu EN, ES). **Gợi ý thiết kế:** thêm biến "mệnh lệnh vs trần thuật" |
| [Moon et al., Language Shapes Instruction Hierarchy Compliance, arXiv 2607.23545](https://arxiv.org/abs/2607.23545) (EMNLP 2026 Main) | XIH-Bench: 6 ngôn ngữ, 4 miền, 3 setting instruction hierarchy; xung đột khác ngôn ngữ cho tuân thủ cao hơn cùng ngôn ngữ | Không phải agent; 6 ngôn ngữ chưa xác nhận có tiếng Việt. **Liên quan trực tiếp tới biến thể "file tiếng Anh + người dùng tiếng Việt"** |
| [Zhang et al., Cross-Lingual Prompt Steerability, arXiv 2512.02841](https://arxiv.org/abs/2512.02841) | 5 ngôn ngữ, 3 LLM, 3 benchmark; tối ưu system prompt tăng các metric 5–10% | Không phải agent; ngôn ngữ chưa xác nhận |
| [Kim et al., Terminal-Bench-LILT, arXiv 2608.28641](https://arxiv.org/abs/2608.28641) | 300 tác vụ coding agent, 10 ngôn ngữ; mô hình mạnh nhất pass 63.1% | **Không có tiếng Việt**; ngôn ngữ ở đề bài, không ở file hướng dẫn |
| [MAPS, arXiv 2505.15935](https://arxiv.org/abs/2505.15935) | Benchmark agent đa ngôn ngữ (gồm GAIA, SWE-agent); theo snippet, giảm tới 16% ở GAIA khi không phải tiếng Anh | Ngôn ngữ ở đề bài; chưa xác nhận có tiếng Việt |
| [Do, The Tokenization Tax (Vietnamese), NeurIPS 2026 workshop LingPrinciples](https://neurips.cc/virtual/2026/164760) ([OpenReview](https://openreview.net/forum?id=VPRESrue8D)) | 6 mô hình mở 7–9B: fertility tiếng Việt so với tiếng Anh từ 0.83x (VinaLLaMA) tới 1.93x (Mistral 7B); vocabulary đa ngôn ngữ khoảng 150K gần bằng tiếng Anh | Chỉ đo tokenizer, không đo hành vi agent. **Ta dùng làm cơ sở cho phần token** |
| [Petrov et al., arXiv 2305.15425](https://arxiv.org/abs/2305.15425); [Ahia et al., arXiv 2305.13707](https://arxiv.org/abs/2305.13707) | Bất công tokenizer giữa ngôn ngữ, chi phí API | Không có agent |
| Instruction following tiếng Việt: [M-IFEval 2502.04688](https://arxiv.org/abs/2502.04688), [Marco-Bench-MIF 2507.11882](https://arxiv.org/abs/2507.11882) | IFEval đa ngôn ngữ | Chưa xác nhận có tiếng Việt; không phải agent |

### Có nên gộp vào 02 không? **Có: gộp phần thí nghiệm, giữ file này làm đặc tả yếu tố ngôn ngữ.**
- Cùng tác vụ, cùng rule-trap, cùng checker, cùng harness với 02. Chạy riêng sẽ tốn gấp đôi phần hạ tầng.
- Đứng riêng thì đóng góp mỏng cho Findings, nhưng có thể đủ cho một bài ngắn ở VLSP/PACLIC nếu kết quả rõ. Quyết định tách bài sau khi có số.
- Ngôn ngữ chỉ đưa vào **2 điều kiện nội dung của 02** (Full và Only quy tắc cứng), không nhân với cả 6 điều kiện, để giữ chi phí.

### Đóng góp đã mài lại
- **C1.** Đo tác động của ngôn ngữ file hướng dẫn (en / vi / vi giữ thuật ngữ tiếng Anh) lên **violation rate** của coding agent, trên cùng rule-trap của idea 02.
- **C2.** Tách hai câu hỏi hay bị trộn: ngôn ngữ của **file hướng dẫn** và ngôn ngữ của **yêu cầu người dùng** (thiết kế 3 × 2).
- **C3.** Bảng chi phí token **đo thật** theo tokenizer của từng mô hình dùng trong thí nghiệm (không giả định "tiếng Việt tốn hơn").
- **C4 (phụ).** Kiểm tra gợi ý của 2603.25015 bằng một biến thể: quy tắc viết dạng mệnh lệnh vs trần thuật, ở tiếng Việt.

### Thiết kế
- **Yếu tố:** ngôn ngữ file (en, vi, vi-mix) × ngôn ngữ yêu cầu (en, vi) = 6 ô; mỗi ô dùng 2 điều kiện nội dung của 02 (Full, Only quy tắc cứng).
- **Dịch:** 2 người dịch độc lập, 1 người đối chiếu; giữ nguyên lệnh, đường dẫn, tên biến; công bố bản dịch.
- **Tác vụ:** 30 tác vụ có rule-trap của 02 (dùng chung).
- **Mô hình:** 2 mô hình mở của 02 (ví dụ Qwen3-Coder-30B-A3B và một mô hình 8B); thêm 1 mô hình có vocabulary hỗ trợ tiếng Việt tốt nếu chạy được agent (chưa chọn).
- **Ma trận:** 6 ô × 2 điều kiện × 30 tác vụ × 2 mô hình × 2 seed = 1.440 lượt; trong đó ô (en, en) trùng với 02 nên phần thêm là khoảng 1.200 lượt.
- **Metric:** violation rate theo loại quy tắc, resolve rate, token vào (đo bằng tokenizer thật), ngôn ngữ của câu trả lời và commit message có đúng yêu cầu không (detector ngôn ngữ).

### Chi phí
- Cùng hạ tầng và công thức token với idea 02 (Docker trên máy CPU, mô hình qua API hoặc GPU riêng). Phần thêm khoảng 1.200 lượt, tức gần bằng một lần chạy MVP của 02. Nếu ngân sách không đủ: giảm còn 1 mô hình, 2 seed, 20 tác vụ (480 lượt).
- Phần đo tokenizer (C3) gần như không tốn GPU: chỉ cần tokenizer của các mô hình.

### Rủi ro
- Hiệu ứng ngôn ngữ nhỏ hơn nhiễu với mô hình mạnh. Terminal-Bench-LILT gợi ý đổi đề sang tiếng Anh chỉ thay đổi pass rate vừa phải (theo snippet search, chưa xác minh số).
- Chất lượng dịch: một quy tắc dịch sai sẽ bị đọc như hiệu ứng ngôn ngữ. Cần kiểm tra ngược (back-translation) cho từng quy tắc.
- Mô hình 8B có thể yếu tiếng Việt hơn hẳn, lẫn hiệu ứng ngôn ngữ với hiệu ứng năng lực. Báo riêng từng mô hình.

### 3 bước tiếp theo
1. Đếm token cho 12 file dev của AGENTbench và 3 file CLAUDE.md công khai (bản en và bản dịch vi) với tokenizer của các mô hình dự định dùng (không tốn GPU).
2. Mở toàn văn 2607.23545 và 2603.25015 để biết danh sách ngôn ngữ và xem đã có tiếng Việt chưa.
3. Dịch 10 rule-trap đầu tiên của idea 02 sang vi và vi-mix, kiểm tra bằng back-translation.
