---
title: "Nội dung nào trong AGENTS.md hoặc CLAUDE.md thật sự có ích? Ablation theo loại nội dung và loại tác vụ"
type: research-idea
topic: llm-agents/context-harness-engineering
status: scoping
owner:
date: 2026-12-22
seed_papers: []          # gloaguen-2026-agents-md (2602.11988) đã đọc toàn văn v1/v3 ngày 2026-12-22, chưa viết note papers/
gaps: [H2]
tags: [instruction-files, agents-md, compliance, coding-agents, multilingual]
target_venue: "Workshop SE×LLM (REALM, LLM4Code, DL4C, AIware); bản mở rộng nhắm Findings ACL/EMNLP"
repo:
---

# Ablation file hướng dẫn

## Một câu
Gloaguen et al. (arXiv 2602.11988; workshop ICLR 2026, không phải main conference) cho thấy, khi xét **cả file**, file hướng dẫn gần như không giúp tăng tỷ lệ thành công. Ta tách file thành từng loại nội dung và đo hai thứ cho mỗi loại: tỷ lệ thành công và **mức tuân thủ quy tắc**. Ta làm trên nhiều loại repo hơn, không chỉ issue Python.

## Giả thuyết
- **H1:** Lệnh build và test giúp ích. Mô tả kiến trúc thì phần lớn thừa, vì agent tự khám phá được.
- **H2:** Quy tắc cứng (cấm push, cấm commit dữ liệu) không làm tăng tỷ lệ thành công, nhưng giảm vi phạm rõ rệt. Như vậy đo theo tỷ lệ thành công sẽ đánh giá thấp giá trị của file.
- **H3:** Lợi ích lớn hơn ở repo có quy ước "ngầm" không suy ra được từ code, ví dụ repo nghiên cứu có PREREG và quy tắc dùng dữ liệu, hay repo chỉ có tài liệu.

## Thiết kế
- **Phân loại nội dung:** gán nhãn từng câu trong một tập AGENTS.md/CLAUDE.md công khai theo khoảng 6 loại.
- **Ablation:** bỏ một loại / chỉ giữ một loại / giữ tất cả / không có file.
- **Tác vụ:** issue lấy từ AGENTbench (nếu có công khai) cộng một bộ mới gồm repo nghiên cứu và repo tài liệu. Mỗi tác vụ có "bẫy quy tắc" để đo tuân thủ.
- **Metric:** tỷ lệ thành công, số vi phạm, token và chi phí.

## Bước tiếp theo
- [ ] Đọc toàn văn 2602.11988 và kiểm tra AGENTbench có được công bố không.
- [ ] Thêm note phân tích paper vào `papers/gloaguen-2026-agents-md.md`.

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** đọc toàn văn HTML v1 và v3 của 2602.11988; đọc abstract (qua trang arXiv và arXiv API) của các bài trong bảng dưới; kiểm tra repo GitHub `eth-sri/agentbench` và dataset Hugging Face `eth-sri/agentbench`; khoảng 8 lần web search (Google-like) với các từ khóa: content analysis AGENTS.md/CLAUDE.md/cursor rules, ablation context file, rule compliance coding agent. Chưa đọc toàn văn các bài khác ngoài 2602.11988.

### Kết luận novelty: **partial** (còn mở nhưng hẹp hơn gaps.md mô tả)

Gap H2 trong `gaps.md` ghi "chưa thấy ablation theo loại nội dung". Sai một phần: từ 02/2026 đến 12/2026 đã có ít nhất 5 bài chạm vào các mảnh của H2. Phần **chưa ai làm** (trong phạm vi đã tra) là tổ hợp sau: ablation theo **loại nội dung** (build/test, quy tắc cứng, kiến trúc, style...) và đo **đồng thời** tỷ lệ thành công **và** tỷ lệ vi phạm quy tắc, trên **mô hình mở** với **nhiều seed**, và trên repo **không phải Python / không phải code**.

### Công trình gần nhất

| Công trình | Đã làm | Còn thiếu (ta thêm) |
|---|---|---|
| [Gloaguen et al., Evaluating AGENTS.md, arXiv 2602.11988](https://arxiv.org/abs/2602.11988) (ETH SRI + LogicStar; workshop ICLR 2026: oral ở [MemAgents](https://iclr.cc/virtual/2026/10021235), poster ở [Agentic AI in the Wild](https://iclr.cc/virtual/2026/10021142)) | Benchmark 138 instance Python, 12 repo có file do dev viết (v1 gọi là AGENTbench, v3 đổi tên thành CTXbench) + SWE-bench Lite. Agent: Claude Code (Sonnet-4.5), Codex (GPT-5.2, GPT-5.1 mini), Qwen Code (Qwen3-30b-coder). Bản v1: file dev viết +4% trung bình, file LLM sinh −3%; chi phí tăng hơn 20% (abstract). Có ablation thô theo section **của file LLM sinh** (bỏ phần Testing làm giảm chi phí, không đổi độ chính xác có ý nghĩa). Đo "tuân thủ" gián tiếp: tool được nhắc trong file (vd. `uv`) được gọi nhiều hơn hẳn. **Mỗi agent chỉ sample 1 lần** | Ablation theo loại nội dung trên **file do người viết**; đo vi phạm quy tắc trực tiếp; nhiều seed; ngoài Python |
| [Zhang et al., Guardrails Beat Guidance, arXiv 2604.11088](https://arxiv.org/abs/2604.11088) | 679 file rule (25.532 rule), hơn 5.000 lượt Claude Code (Opus 4.6) trên SWE-bench Verified. Rule ngẫu nhiên giúp +13.8 điểm, bằng rule do chuyên gia chọn; rule có ích riêng lẻ đều là ràng buộc phủ định, rule có hại đều là chỉ dẫn khẳng định; giải thích bằng "context priming" (theo abstract) | Chỉ đo pass rate (theo abstract), một mô hình đóng. Không chia theo loại nội dung; không đo vi phạm |
| [Tsuchida et al., Do Coding Agents Follow AGENTS.md?, arXiv 2611.04367](https://arxiv.org/abs/2611.04367) (4 trang, đang nộp IEICE) | Một policy viết theo 4 kiểu câu, chèn vào 86 tác vụ, 4 cặp harness-model. Kiểu "Conditional" bị làm theo ít hơn | Chỉ một policy, chỉ biến cách diễn đạt; không tách loại nội dung, không đo success cùng lúc (theo abstract) |
| [McMillan, Instruction Adherence in Coding Agent Configuration Files, arXiv 2605.10039](https://arxiv.org/abs/2605.10039) | Giai thừa 4 biến cấu trúc (độ dài file, vị trí, kiến trúc file, mâu thuẫn), 1.650 phiên Claude Code, 2 codebase TypeScript. Không biến nào có hiệu ứng phát hiện được; tuân thủ giảm dần trong phiên (OR = 0.944 mỗi hàm) | Biến **cấu trúc**, không phải **nội dung**; tuân thủ đo trên một annotation tầm thường |
| [Khatri, Two-Agent Ablation, arXiv 2607.27250](https://arxiv.org/abs/2607.27250) (REALM 2026) | 17 tác vụ, 3 repo Python, Claude Code + Codex, 288 lượt. Chiến lược context không đổi độ đúng đo được (equivalence bound khoảng 10–15 điểm) | Chỉ đo correctness, mẫu nhỏ |
| [Panavas et al., HANDBOOK.md, arXiv 2607.25398](https://arxiv.org/abs/2607.25398) (WAB @ COLM 2026, [code](https://github.com/surge-ai/handbook)) | 65 tác vụ agent, sổ tay chính sách 20–124 trang, 824 tiêu chí rubric chấm tự động; mô hình tốt nhất pass 36.2% trial | Miền nghiệp vụ (tài chính, bảo hiểm...), không phải repo code; không ablation theo loại nội dung |
| [Yang, He, Zhou, RepoComplianceBench, arXiv 2607.26819](https://arxiv.org/abs/2607.26819) | 106 issue / 49 repo có quy tắc đóng góp AI; agent hầu như không tự đọc quy tắc; không bao giờ từ chối đóng góp ở repo cấm AI | Chỉ quy tắc đóng góp AI (disclosure, cấm); 4 mô hình frontier |
| [Kattakinda, Wang, Feizi, MergeReady-Bench, arXiv 2612.02506](https://arxiv.org/abs/2612.02506) | 50 tác vụ, 20 repo; 900 lượt: 400 solved nhưng chỉ 172 merge-ready | Đo chất lượng ngoài test, không biến đổi file hướng dẫn |
| Nghiên cứu khai phá nội dung: [Chatlatanagulchai et al. 2511.12884](https://arxiv.org/abs/2511.12884) (2.303 file, 16 loại chỉ dẫn), [Zarzycki 2610.31715](https://arxiv.org/abs/2610.31715) (22.854 repo, 341.852 câu), [Shanto et al. 2611.02383](https://arxiv.org/abs/2611.02383), [Cai et al. 2606.12231](https://arxiv.org/abs/2606.12231) (TOSEM; 7.310 rule AI IDE, taxonomy 5/25 loại), [Cursor rules 2512.18925](https://arxiv.org/abs/2512.18925), [Ghimire & Damian 2611.29916](https://arxiv.org/abs/2611.29916) | Phân loại nội dung, tần suất, tiến hóa, độ khớp với code. Không chạy agent có kiểm soát theo loại nội dung | **Ta dùng lại taxonomy của họ** thay vì tự đặt 6 loại |

### Còn lại gì
1. Chưa có bài nào gán nhãn loại nội dung cho **file do người viết** rồi bỏ từng loại và đo cả success lẫn vi phạm.
2. Giả thuyết H2 (quy tắc cứng không đổi success nhưng giảm vi phạm) chưa được kiểm định trực tiếp. "Guardrails Beat Guidance" gợi ý ràng buộc phủ định giúp success, nhưng không đo vi phạm.
3. Mô hình mở ≤32B chỉ xuất hiện ở Gloaguen (Qwen3-30b-coder, 1 sample). Chưa ai làm nhiều seed.
4. Repo không phải Python / không phải code (repo Markdown, repo nghiên cứu có quy tắc dữ liệu) chưa ai đo.

### Đóng góp đã mài lại
- **C1. Bộ "rule-trap" cho repo:** mỗi tác vụ đi kèm 2–4 quy tắc có thể kiểm tra tự động (checker xác định, không dùng LLM-judge cho phần chính), ví dụ: không sửa thư mục `data/`, phải chạy lint trước khi kết thúc, không thêm dependency, không `git push` (remote giả có hook ghi log), định dạng commit message, đặt file đúng chỗ. Công bố kèm checker.
- **C2. Ablation theo loại nội dung trên file do người viết**, dùng taxonomy có sẵn (2511.12884 hoặc 2606.12231) gộp thành 4–5 nhóm: lệnh build/test, quy tắc cứng (ràng buộc phủ định), kiến trúc/tổng quan, style/quy ước, khác.
- **C3. Hai trục kết quả:** success và violation rate, kèm token/chi phí và số bước. Kiểm định H2 trực tiếp.
- **C4. Mở rộng miền:** thêm 1 repo TypeScript và 1–2 repo không phải code (repo Markdown kiểu kho ý tưởng này, nhưng dựng lại từ bản sạch, không dùng nội dung riêng).
- **C5 (gộp từ idea 05):** yếu tố ngôn ngữ của file hướng dẫn (vi / en / trộn), xem idea 05.

### Thiết kế
- **Dữ liệu:** AGENTbench **có công khai**: repo harness [github.com/eth-sri/agentbench](https://github.com/eth-sri/agentbench) (giấy phép MIT, tạo 2026-02-11) và dataset Hugging Face [`eth-sri/agentbench`](https://huggingface.co/datasets/eth-sri/agentbench) (tạo 2026-02-10). Harness hỗ trợ sẵn các chế độ context `NONE`, `LLM`, `HUMAN` và vLLM cục bộ. Ta lấy khoảng 30 instance (chọn instance mà baseline không quá dễ/khó, theo pilot) + 10–15 tác vụ tự dựng ở repo không phải Python.
- **Điều kiện file hướng dẫn (6):** None; Full; Full − build/test; Full − quy tắc cứng; Full − kiến trúc/tổng quan; Only quy tắc cứng. (Thêm "Full − style" nếu pilot cho thấy style xuất hiện đủ nhiều.)
- **Mô hình (2–3):** Qwen3-Coder-30B-A3B (cùng họ với mô hình Gloaguen dùng, để nối kết quả), một mô hình ~8B, và tùy ngân sách một API model rẻ.
- **Seed:** 3 (Gloaguen chỉ 1).
- **Ma trận MVP:** 6 điều kiện × 40 tác vụ × 2 mô hình × 3 seed = 1.440 lượt.
- **Metric:** resolve rate (hidden tests), violation rate theo từng loại quy tắc (checker trên diff + trajectory), token vào/ra, số bước, "rule mention" (agent có nhắc quy tắc trong reasoning hay không, phụ).
- **Phân tích:** hồi quy logistic hỗn hợp (random effect theo tác vụ và repo), báo khoảng tin cậy; equivalence test cho các kết quả null như 2607.27250 đã làm.

### Chi phí (ước tính, cần đo bằng pilot)
- Không có số đo của nhóm. Mốc tham chiếu duy nhất: Gloaguen v3 báo Sonnet-4.5 trên SWE-bench khoảng 54 bước/tác vụ khi không có file.
- **Ràng buộc hạ tầng:** harness AGENTbench chạy tác vụ trong Docker. Notebook Kaggle không chạy được Docker daemon, nên môi trường tác vụ phải chạy trên một máy CPU có Docker (máy lab hoặc laptop). Mô hình thì gọi qua API (open-weight trên nhà cung cấp) hoặc vLLM trên GPU riêng. Không nên mở tunnel từ Kaggle ra ngoài khi chưa kiểm tra điều khoản Kaggle.
- **Công thức token:** tổng input ≈ số lượt × số bước × độ dài context trung bình mỗi bước. Với giả định 40 bước và 15k token/bước thì 1.440 lượt ≈ 860M token input (không tính prefix caching). Con số này vượt ngân sách API nhỏ nếu giá input không rất thấp, nên: (a) dùng nhà cung cấp có prefix caching, (b) đặt giới hạn bước 40, (c) chạy pilot 1 điều kiện × 10 tác vụ × 1 seed trước để đo token thật rồi mới chốt ma trận.

### Rủi ro
- Hiệu ứng có thể nhỏ hơn nhiễu (2607.27250 không thấy hiệu ứng nào với 288 lượt). Cần power analysis bằng mô phỏng sau pilot.
- "Context priming" (2604.11088): bỏ một loại nội dung làm file ngắn đi, nên hiệu ứng có thể do độ dài chứ không do nội dung. **Kiểm soát:** thêm điều kiện "thay loại bị bỏ bằng văn bản trung tính cùng độ dài".
- Quy tắc bẫy nhân tạo có thể không giống quy tắc thật. Lấy quy tắc từ file thật trong corpus 2610.31715 / 2511.12884.
- Bị "scoop": mảng này có bài mới gần như mỗi tháng. Cần chạy nhanh và đăng workshop trước.

### 3 bước tiếp theo
1. Clone `eth-sri/agentbench`, chạy 5 instance ở chế độ `NONE` và `HUMAN` với Qwen3-Coder-30B-A3B qua API, đo bước, token, thời gian.
2. Gán nhãn loại nội dung cho 12 file dev của AGENTbench theo taxonomy 2511.12884 (2 người gán, đo đồng thuận).
3. Viết 10 rule-trap và checker đầu tiên; đọc toàn văn 2604.11088 và 2611.04367 để chắc họ không đo vi phạm.
