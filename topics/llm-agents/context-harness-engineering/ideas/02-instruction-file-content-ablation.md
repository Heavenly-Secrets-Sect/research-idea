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

## Vòng kiểm chứng 1 (2026-12-22)

**Lập trường:** giả định ý tưởng (02 + phần ngôn ngữ của 05) đã có người làm, và cố tìm cho ra.

### Phạm vi đã tra (2026-12-22)
- **Danh sách bài trích dẫn 2602.11988** qua Semantic Scholar API (60 bài, tới 2026-12-18), lọc theo tiêu đề rồi đọc abstract của khoảng 14 bài liên quan nhất.
- **Khoảng 10 lần web search** với các góc mới: copilot-instructions.md / .cursorrules có thí nghiệm tuân thủ; mining "agent configuration files" (MSR 2026); benchmark rule-following / policy compliance cho coding agent; instruction-file smell; ngôn ngữ system prompt và agent dùng tool; AGENTS.md không phải tiếng Anh (Trung, Nhật, Việt); benchmark coding agent tiếng Việt; OpenReview ICLR 2027; repo không phải code và sandbox không cần Docker.
- **Đọc sâu hơn abstract** (HTML, đọc một phần qua WebFetch) ở 3 bài: SWE-CC 2610.06193 (thiết kế và Table 3–4), Voria et al. 2611.13709 (thiết kế, taxonomy), 2608.11110 (danh sách mô hình, cách thao tác ngôn ngữ).
- **Chưa làm:** chưa đọc toàn văn 2610.21421 và 2612.12229. Không tìm được trang ICLR 2027 trên OpenReview (có thể chưa được index), và chưa duyệt danh sách bài được nhận của MSR, ICSE, FSE, ASE 2026–27 hay các workshop NeurIPS 2026 (ngoài kết quả search trả về). Semantic Scholar chỉ phủ các bài trích dẫn trực tiếp 2602.11988.

### Công trình gần nhất mới tìm thấy (chưa có trong bảng Đào sâu)

| Công trình | Đã làm (theo abstract, trừ chỗ ghi khác) | Chồng lấn với 02/05 |
|---|---|---|
| [Polandra, Higo, Kula, The Role of Agentic Instruction Categories for Code Generation, arXiv 2610.21421](https://arxiv.org/abs/2610.21421) (APSEC 2026) | 5 loại chỉ dẫn (Repository Overview, Function Description, Implementation Detail, Testing, Reconstruction Steps), chạy **cả 31 tổ hợp khác rỗng**, 2 mô hình (Gemma 4, GPT-5.4), 5 thư viện Python do người viết. Tác vụ là **dựng lại cả thư viện** từ file agent. Không variant Gemma 4 nào pass hết test; 12.99% variant GPT-5.4 pass hết | **Chồng lấn trực tiếp với C2 (ablation theo loại nội dung).** Khác ở chỗ: tác vụ dựng lại thư viện, không phải sửa issue; không đo vi phạm quy tắc; không có loại "quy tắc cứng"; chỉ Python; số lượt chạy không ghi trong abstract |
| [Truong et al., SWE-CC, arXiv 2610.06193](https://arxiv.org/abs/2610.06193) | 12 repo (astropy, django, sympy, flask...), 823 policy nguyên tử, mỗi policy có checker xác định, kiểm cả trajectory lẫn patch; 500 tác vụ mở rộng từ SWE-bench Verified; 4 LLM (GPT-5.6 Luna, Gemini 3.7 Flash, DeepSeek V4 Flash, Kimi K2.5) × 2 scaffold (mini-SWE-agent, OpenHands). Vi phạm 43.1% policy áp dụng được (abstract); gần một nửa vi phạm xảy ra ở bước trung gian. **Theo HTML:** so 2 cách đưa policy (Native: link tới tài liệu; Consolidated: một file .md cục bộ). Consolidated tăng compliance khoảng 8.75 điểm, resolve rate lệch dưới khoảng 2%; có bảng theo loại policy (Table 4). Không có điều kiện "không có policy"; không thấy nói chạy lặp | **Chồng lấn mạnh với C1 (rule-trap + checker xác định) và một phần H2:** họ đã cho thấy "compliance đổi, resolve gần như không đổi", nhưng biến họ thay đổi là **cách trình bày**, không phải **có/không có loại nội dung**. C1 của ta không còn mới; nên dùng lại checker của họ |
| [Ling et al., Coding Agents (Don't) Adhere to Process Requirements, arXiv 2612.12229](https://arxiv.org/abs/2612.12229) | 771 yêu cầu quy trình lấy từ 51 nguồn chỉ dẫn, **đột biến ngữ nghĩa** của yêu cầu để đo agent có làm theo thật hay chỉ làm theo thói quen; 4 mô hình, mini-SWE-agent, 100 tác vụ SWE-bench Pro; chấm bằng LLM judge (theo snippet) | Đo tuân thủ quy trình, không đo success, không ablation theo loại nội dung. Thêm áp lực lên C1 |
| [Voria, Kashiwa, Catolino, Palomba, Do They Do as They Are Told?, arXiv 2611.13709](https://arxiv.org/abs/2611.13709) | **Quan sát** (không có thí nghiệm có kiểm soát): 621 snapshot ACF, 6.541 commit do agent viết ở 268 repo, 26 ngôn ngữ lập trình; Copilot, Claude Code, Codex; 4.123 chỉ dẫn có script đo tự động; dùng 19 loại chỉ dẫn của nghiên cứu trước. Tuân thủ chia hai cực, khác nhau theo loại chỉ dẫn và theo agent (theo HTML) | **Đã có "tuân thủ theo loại nội dung"**, nhưng chỉ tương quan, không bỏ loại nào, không đo success. Bản nhân quả của ta phải so với kết quả của họ |
| [Mehtiyev et al., When Instruction Files Go Stale, arXiv 2611.09802](https://arxiv.org/abs/2611.09802) | 3 chỉ dẫn thật, mỗi cái một loại (lệnh test, vị trí code, quy trình thêm component); 3 phiên bản (stale / sửa đúng / **xóa**); 22 tác vụ; 732 trajectory, 2 mô hình; phân tích ở mức tool call | **Đã có thao tác "xóa một chỉ dẫn" có kiểm soát theo loại**, nhưng chỉ 3 chỉ dẫn và câu hỏi là độ cũ (staleness) |
| [Liu, Yang, Zhao, Curating Always-Loaded Context, arXiv 2610.11007](https://arxiv.org/abs/2610.11007) | Mô hình lý thuyết (capacitated assortment): thêm chỉ dẫn không bao giờ làm tăng tuân thủ của chỉ dẫn khác; thực nghiệm cho thấy rule không liên quan, lấy từ file thật, làm giảm tuân thủ | Cho giả thuyết cạnh tranh: bỏ một loại có thể **tăng** tuân thủ các loại còn lại chỉ vì file ngắn đi. Cần điều kiện cùng độ dài |
| [Treude, Canaries in the Harness, arXiv 2612.30697](https://arxiv.org/abs/2612.30697) | Cài một chỉ dẫn "canary" kiểm được tự động; 311 lượt GPT-4.1 mini, 42 tác vụ; canary fail đi cùng bỏ commit nhiều nhất (85% vs 39%) | Phương pháp đo tuân thủ rẻ; dùng được làm metric phụ |
| [Xu, Wu, Stale Instruction Files Override the Code, arXiv 2610.30571](https://arxiv.org/abs/2610.30571) | 40 project Python, file và code mâu thuẫn; Claude Code + Codex, 320 lượt; 90.1% lựa chọn theo file cũ; một câu trong file user-level đẩy tỷ lệ theo code từ 4.2% lên 91.4% | Bằng chứng mạnh là quy tắc trong file được làm theo; không ablation theo loại |
| [He et al., RepoNorm / RepoNormBench, arXiv 2610.07757](https://arxiv.org/abs/2610.07757) | 3 mô hình, 121 tác vụ; norm package tự sinh tăng Norm Compliance Rate 7.42–10.77% (tương đối); success tăng 5.79–9.09 điểm nhưng không đạt mức ý nghĩa | Lại là mẫu "compliance tăng, success không chắc", gần H2 |
| [Lulla et al., On the Impact of AGENTS.md Files on the Efficiency, arXiv 2601.20404](https://arxiv.org/abs/2601.20404) | 10 repo, 124 PR, có/không có AGENTS.md: runtime trung vị −28.64%, output token −16.58%, mức hoàn thành tương đương | Chỉ có/không cả file; dùng làm baseline về chi phí |
| [Arabat, Sayagh, Toward Instructions-as-Code, arXiv 2606.13449](https://arxiv.org/abs/2606.13449); [dos Santos et al., Configuration Smells in AGENTS.md, arXiv 2606.15828](https://arxiv.org/abs/2606.15828) (SCAM 2026); [Patodiya, Context Clash, arXiv 2612.00485](https://arxiv.org/abs/2612.00485); [Yan, When "Do Not" Is Not Deny, arXiv 2608.23550](https://arxiv.org/abs/2608.23550); [Mohsenimofidi et al., arXiv 2510.21413](https://arxiv.org/abs/2510.21413) (MSR 2026) | Mining và quan sát: 15.549 PR agentic trước/sau khi có file (merge rate tăng ≥20% ở 27.7% project, giảm ở 26.35%); 6 smell (Lint Leakage 62%, Context Bloat 42%); khoảng 1/5 repo đủ điều kiện có xung đột giữa các file của các tool; chỉ khoảng 4–16% quy tắc bảo mật trong CLAUDE.md có control tích hợp tương ứng | Không có thí nghiệm ablation. Smell "Lint Leakage" và kết quả của 2608.23550 gợi ý thêm một loại nội dung nên tách riêng: quy tắc mà tool hoặc permission enforce được |
| [Paixão et al., Hidden in Plain Sight: Instruction Stacks, arXiv 2610.37332](https://arxiv.org/abs/2610.37332); [Pan et al., HarnessTax, arXiv 2612.05657](https://arxiv.org/abs/2612.05657) | Instruction stack của 1.886 release (Claude Code, Codex, Gemini CLI, Qwen Code, OpenCode); harness ít ảnh hưởng success nhưng ảnh hưởng nhiều tới chi phí | Nhắc ta: system prompt của harness cũng là nội dung, phải cố định và báo phiên bản |
| [Mukherjee, Bali, Sitaram, Cross-Lingual Policy Retention in Tool-Using Agents, arXiv 2608.11110](https://arxiv.org/abs/2608.11110) (COLM 2026) | 8 mô hình (gồm Qwen3-8B, Gemma-3-4B/27B, Aya-Expanse-8B), 41 ngôn ngữ, 2.38M rollout; agent dưới khoảng 10B mất tính nhất quán chính sách hành động giữa các ngôn ngữ; agent hay đi vòng qua tiếng Anh. Theo HTML: ngôn ngữ thay đổi ở **tác vụ**; không thấy thí nghiệm đổi riêng ngôn ngữ system prompt. Chưa xác nhận có tiếng Việt (danh sách ở appendix) | Gần nhất cho trục ngôn ngữ, nhưng không phải coding agent và không có file hướng dẫn. Kết quả "dưới 10B thì vỡ" là rủi ro cho mô hình 8B của ta |

Phần ngôn ngữ (idea 05): vẫn **không tìm thấy** bài nào đổi ngôn ngữ của **file hướng dẫn coding agent** (en/vi/trộn), tách riêng với ngôn ngữ của yêu cầu. Một nghiên cứu CLAUDE.md còn loại hẳn repo không phải tiếng Anh khi lấy mẫu (theo kết quả search, chưa xác định bài nào), nên đây là khoảng trống thật, dù hẹp.

### Kết luận: **BỊ THU HẸP**
- **C1 (rule-trap + checker xác định) không còn mới.** SWE-CC (823 policy có checker, kiểm cả trajectory lẫn patch), AdhereBench 2612.12229 và RepoNormBench đã làm. Ta nên dùng lại checker hoặc policy của SWE-CC thay vì tự dựng, và chỉ thêm checker cho miền mới.
- **C2 (ablation theo loại nội dung) bị chạm một phần.** 2610.21421 đã chạy đủ tổ hợp 5 loại nội dung, nhưng trên tác vụ dựng lại thư viện, chỉ đo success, không có quy tắc cứng. 2611.13709 đã có tuân thủ theo loại, nhưng chỉ quan sát. 2611.09802 đã xóa chỉ dẫn có kiểm soát, nhưng chỉ 3 chỉ dẫn.
- **H2 đã có bằng chứng gián tiếp.** SWE-CC (đổi cách trình bày policy: compliance tăng khoảng 8.75 điểm, resolve gần như không đổi) và RepoNorm (compliance tăng, success không đạt mức ý nghĩa) cùng ra mẫu "compliance đổi, success không đổi". Kiểm định H2 không còn là phát hiện, chỉ còn là **xác nhận nhân quả theo loại nội dung**.
- **Còn mở (trong phạm vi đã tra):** (a) bỏ từng loại nội dung khỏi **file thật do người viết**, có điều kiện **giữ nguyên độ dài**, và đo **đồng thời** success, vi phạm theo loại quy tắc và chi phí, trên tác vụ sửa issue; (b) mô hình mở ≤32B chạy nhiều seed; (c) repo không phải code; (d) ngôn ngữ của file hướng dẫn × ngôn ngữ yêu cầu, có tiếng Việt.

### Đóng góp sau khi mài lại
Ta không đề xuất benchmark tuân thủ mới. Ta làm **một thí nghiệm nhân quả có kiểm soát độ dài**: lấy file AGENTS.md/CLAUDE.md thật do người viết, bỏ hoặc thay từng loại nội dung (dùng taxonomy 19 loại mà 2611.13709 đã dùng, gộp lại thành 4–5 nhóm) bằng văn bản trung tính cùng độ dài, rồi đo trên cùng một lượt chạy cả resolve rate, tỷ lệ vi phạm theo từng loại quy tắc (dùng lại checker kiểu SWE-CC) và chi phí token. Thí nghiệm dùng mô hình mở ≤32B, ít nhất 3 seed, và chạy trên hai miền: issue Python (lấy tập con AGENTbench/CTXbench hoặc SWE-CC) và repo không phải code (repo Markdown hoặc tài liệu, nơi quy ước không suy ra được từ code). Một nhánh nhỏ đổi ngôn ngữ của file (en / vi / vi giữ thuật ngữ) × ngôn ngữ yêu cầu (en / vi), chỉ trên điều kiện Full và Only quy tắc cứng. Câu hỏi trung tâm: **"loại nội dung nào gánh tuân thủ, loại nào gánh success, và ranh giới này có giữ được ở mô hình nhỏ và khi file không viết bằng tiếng Anh không?"**

### Khả thi khi không có Docker
- **Repo không phải code: khả thi hoàn toàn trên Kaggle.** Tác vụ là sửa hoặc thêm file Markdown, đặt file đúng chỗ, cập nhật bảng chỉ mục, viết commit message. Môi trường chỉ cần `git` và Python chuẩn, không cần cài dependency. Mỗi lượt chạy trên một bản sao repo trong thư mục tạm của notebook. Checker xác định chạy trên `git diff`, `git log` và trajectory. Bẫy "không push" làm bằng một bare remote cục bộ có hook ghi log. Tuy vậy, **success** ở miền này khó chấm xác định, nên cần thiết kế tác vụ có tiêu chí kiểm được bằng script (file tồn tại đúng chỗ, bảng có dòng mới, link hợp lệ...) và hạn chế LLM-judge.
- **Repo Python nhẹ: khả thi một phần.** Chọn instance không cần build nặng và cài vào `venv` riêng cho mỗi tác vụ. Scaffold nên dùng loại có chế độ chạy lệnh trực tiếp trên máy (ví dụ mini-SWE-agent, cần kiểm tra lại chế độ `local` của nó). Bản thân VM Kaggle đã cách ly với máy nhóm, nhưng các lượt chạy vẫn dùng chung filesystem, nên phải reset thư mục sau mỗi lượt. Instance AGENTbench/SWE-CC cần image Docker riêng thì để lại cho máy CPU có Docker, hoặc bỏ.
- **Mô hình:** chạy vLLM trên T4 (fp16). P100 có thể không chạy được vLLM bản mới vì compute capability thấp; **cần kiểm tra** trước khi lập kế hoạch. Mô hình 30B-A3B có vừa 2×T4 ở dạng lượng tử hóa hay không cũng chưa đo. Chưa có số đo token hay thời gian của nhóm, nên pilot là bắt buộc.
- **Đề xuất MVP không cần Docker:** chỉ miền repo Markdown + Python nhẹ, 1 mô hình 8B trên Kaggle + 1 mô hình mở lớn hơn qua API giá rẻ, 3 seed. Bỏ AGENTbench nếu không có máy Docker.

### Rủi ro khi bị reviewer chấm
1. **"Incremental so với SWE-CC / 2610.21421 / 2611.13709."** Phải nói rõ ngay ở phần mở đầu: đây là ablation nhân quả, theo loại nội dung, trên file thật, đo hai trục. Không được trình bày như benchmark mới.
2. **Nhiễu độ dài và context priming** (2604.11088, 2610.11007). Thiếu điều kiện cùng độ dài là bị loại ngay.
3. **Baseline bắt buộc:** None; Full; Full − loại X; Full − loại X + filler cùng độ dài; rule ngẫu nhiên lấy từ file khác (theo 2604.11088); cùng quy tắc đặt ở prompt người dùng thay vì ở file; và nếu có thể, quy tắc được enforce bằng tool/permission (theo 2608.23550) làm cận trên cho tuân thủ.
4. **Floor effect ở mô hình nhỏ.** Nếu mô hình 8B gần như không giải được tác vụ thì không kiểm định được H2 (cần success đủ xa 0%). 2608.11110 còn cho thấy agent dưới khoảng 10B mất tính nhất quán giữa các ngôn ngữ, làm nhánh ngôn ngữ lẫn với năng lực.
5. **Độ tin của success ở repo không phải code.** Nếu dùng LLM-judge, reviewer sẽ hỏi chuyện hiệu chỉnh judge.
6. **Power.** 2607.27250 không thấy hiệu ứng với 288 lượt. Cần power analysis bằng mô phỏng sau pilot và equivalence test cho kết quả null.
7. **Nhánh ngôn ngữ:** chất lượng dịch; hiệu ứng có thể nhỏ với mô hình mạnh; kết quả chỉ ở 1 ngôn ngữ (tiếng Việt) khó tổng quát hóa.
8. **Scoop:** từ 10/2026 đến 12/2026 có ít nhất 8 bài mới trong nhánh này (bảng trên). Tốc độ quan trọng hơn quy mô.

### Kiểm tra quan trọng nhất cho vòng sau
Đọc toàn văn **2610.21421** và **2612.12229** (cùng phần còn lại của SWE-CC 2610.06193) để chắc chắn chưa ai có điều kiện **bỏ một loại nội dung khỏi file và đo cả vi phạm lẫn success trên tác vụ sửa issue**. Nếu một trong ba bài có điều kiện này, kết luận đổi thành BỊ LOẠI cho phần nội dung, và chỉ còn lại nhánh ngôn ngữ (idea 05) cùng miền repo không phải code.

## Vòng kiểm chứng 2 (2026-12-23)

**Lập trường:** reviewer mới, kiểm tra claim đã thu hẹp ở vòng 1 (ablation bỏ từng loại nội dung khỏi file thật + filler cùng độ dài, đo success, vi phạm theo loại quy tắc và chi phí trong cùng lượt chạy; mô hình mở ≤32B, 3 seed; issue Python + repo không phải code; nhánh ngôn ngữ en / vi / vi giữ thuật ngữ × ngôn ngữ yêu cầu).

### Phạm vi đã tra
- **Đọc toàn văn HTML** (qua WebFetch, có trả lời theo câu hỏi cụ thể) của 2610.21421, 2612.12229 (đọc khoảng 100k/102k ký tự đầu) và SWE-CC 2610.06193 (đọc cả hai phần, 184k ký tự).
- **Semantic Scholar citations API:** 2602.11988 (bị 429 ba lần, lần thứ tư thành công, khoảng 60 bài tới 2026-12-18); 2610.06193 (lần đầu 429, lần sau thành công: 2 bài, 2612.12229 và 2611.19549); 2612.12229 (0 bài trích dẫn).
- **arXiv API** (sắp theo ngày nộp, tới 2026-12-20): `all:"AGENTS.md"`, `all:"CLAUDE.md"`, `abs:"context files" AND ablation`, `abs:"instruction files" AND agents`, `abs:compliance AND "coding agents" AND rules`, `abs:"context files" AND "coding agents"`.
- **Web search:** 2 lần (file hướng dẫn không phải tiếng Anh / đa ngôn ngữ; AGENTS.md ablation + length-matched / filler).
- **Mở abstract để kiểm:** 2607.27250 (đọc cả HTML), 2611.04367 (đọc cả HTML), 2605.10039, 2612.27948, 2608.11727, 2612.30917, 2611.02383, 2606.20512, 2610.16859, 2612.33355, 2611.29162, 2612.05657.
- **Chưa làm / bị chặn:** không duyệt OpenReview hay danh sách bài được nhận của hội nghị; chưa đọc toàn văn 2605.10039 (biến "file size" có thể gần với kiểm soát độ dài) và 2610.16859 ANCHOR; Semantic Scholar chỉ phủ trích dẫn trực tiếp.

### Kết quả đọc toàn văn ba bài bắt buộc

| Bài | File thật do người viết? | Bỏ theo loại nội dung? | Filler cùng độ dài? | Checker vi phạm theo loại? | Mô hình / lặp | Success + chi phí cùng lượt? | Non-code / đa ngôn ngữ? |
|---|---|---|---|---|---|---|---|
| [2610.21421](https://arxiv.org/html/2610.21421v1) (APSEC 2026) | **Không**: 31 biến thể AGENTS.md do agent **sinh ra** | Có (31 tổ hợp của 5 loại: overview, function description, implementation detail, testing, reconstruction steps), nhưng không có loại "quy tắc cứng" | **Không**; tác giả tự nhận cùng một loại có thể chứa lượng thông tin khác nhau, và có rò rỉ nội dung giữa các loại | Không | Gemma 4-26B-A4B (mở) + GPT-5.4; **1 lượt** mỗi ô | **Không**: token đo ở bước sinh file (RQ1), test đo ở lượt dựng lại (RQ2) | Không; chỉ 5 thư viện Python; tác vụ dựng lại thư viện, không phải issue |
| [2612.12229](https://arxiv.org/html/2612.12229v1) | Một phần: 11 file `.md` từ CTXbench, 18 từ OpenCode, cùng system prompt và skill; không nhắc CLAUDE.md | **Không**: đột biến từng yêu cầu quy trình (Deletion, Reversion, 3 kiểu chèn) | **Không**: Deletion chỉ xóa rule, phần còn lại giữ nguyên | **LLM judge** (Gemini-3.5-Flash, khoảng 90% khớp với người trên 110 trajectory); chỉ chấm 14 rule bắt buộc; không có bảng theo loại | GLM-5.3-Flash, GPT-5.6-Luna, Qwen-3.8-Flash, DeepSeek-V4.1-Flash; không ghi số tham số; temperature 0, không lặp | Có success (test SWE-bench Pro) trong cùng lượt; **không** báo chi phí agent (chỉ chi phí judge) | Không |
| [SWE-CC 2610.06193](https://arxiv.org/html/2610.06193v1) | Một phần: policy lấy từ tài liệu contributor, PR template và AGENTS.md / CLAUDE.md / copilot-instructions (3/12 repo có policy từ các file này) | **Không**: chỉ đổi cách đưa policy (Native và Consolidated) | Không | **Có**: checker xác định, 8 nhóm (docs/docstring, style, tests, specialized changes, PR/release metadata, git/commit, AI-contribution policy, code quality); 294 exact, 529 approximate | GPT-5.6 Luna, Gemini 3.7 Flash, DeepSeek V4 Flash, Kimi K2.5; không lặp | Resolve rate có; **không** báo chi phí | Không; cần container (appendix nói tới image pull/build) |

**Kết luận phần này:** không bài nào có điều kiện **bỏ một loại nội dung khỏi file thật do người viết, thay bằng filler cùng độ dài, rồi đo vi phạm theo loại (checker xác định), success và chi phí trên cùng lượt chạy**. Điều kiện "nếu có thì BỊ LOẠI" mà vòng 1 đặt ra **không xảy ra**. Có hai điểm vòng 1 viết chưa chính xác, nay sửa: 2610.21421 dùng **file do agent sinh**, không phải file người viết; và họ có một mô hình mở (Gemma 4-26B-A4B), nên "mô hình mở" không còn là điểm khác biệt tuyệt đối, chỉ còn "mô hình mở ≤32B chạy nhiều seed".

### Công trình mới (chưa có trong các bảng trước)

| Công trình | Đã làm (theo abstract, trừ chỗ ghi khác) | Chồng lấn |
|---|---|---|
| [ANCHOR, arXiv 2610.16859](https://arxiv.org/abs/2610.16859) | 358 tác vụ repo đa ngôn ngữ lập trình; taxonomy ràng buộc 10 nhóm / 78 loại (file được sửa, thứ tự workflow, validation, tool use, reporting); judge rule-based + LLM trên diff và trajectory; 19 cấu hình; so cặp có / không có ràng buộc ở 14 cấu hình (task completion trung bình +0.7 điểm) | Gần H2 (ràng buộc không làm đổi success) và gần phần checker theo loại; nhưng ràng buộc là **sinh từ taxonomy**, không phải file thật, không bỏ theo loại, không filler |
| [Harness-IF, arXiv 2608.11727](https://arxiv.org/abs/2608.11727) | Đặt rule lên 5 surface (system prompt, project file, user instruction, tool/skill description...); 60 item, thư viện 642 rule; 12 mô hình frontier | Trục "vị trí đặt rule", trùng với baseline "cùng quy tắc ở prompt người dùng" của ta; không ablation theo loại nội dung |
| [Evaluating Process Rules, arXiv 2612.27948](https://arxiv.org/abs/2612.27948) | 4 rule rút từ sự cố, 12 tác vụ, LLM judge + kernel trace; rule có hiệu lực trên tác vụ gốc nhưng không chuyển sang tác vụ khác (OpenAI agent) | Cảnh báo phương pháp: kiểm rule trên tác vụ khác với tác vụ sinh ra rule |
| [Same Stale Fact, Different Carrier, arXiv 2612.33355](https://arxiv.org/abs/2612.33355) | Cùng một câu stale đặt ở AGENTS.md / README / docstring / comment; 24 tác vụ, 1.608 lượt, 3 mô hình Claude, kế hoạch phân tích cố định trước | Trục "vị trí", không phải "loại"; hữu ích làm mẫu thiết kế pre-registered |
| [Probe-and-Refine Tuning of Repository Guidance, arXiv 2606.20512](https://arxiv.org/abs/2606.20512) | Tinh chỉnh guidance bằng probe bug-fix tổng hợp; Qwen3.5-35B-A3B, Nemotron-3-Nano-30B-A3B | Cho thấy mô hình MoE khoảng 30B chạy được vòng lặp agent kiểu này; không ablation theo loại |
| [Instruction Adherence ... Factorial Study, arXiv 2605.10039](https://arxiv.org/abs/2605.10039) (đã có tên ở phần trước, nay kiểm thêm) | 4 biến cấu trúc (file size, vị trí, kiến trúc file, mâu thuẫn ở file kề); Sonnet/Opus 4.6–4.7; 2 codebase TypeScript; không thấy hiệu ứng rõ | Biến "file size" là đối chứng gần nhất cho filler; cần đọc toàn văn để chắc |
| [Fixed or Deleted?, arXiv 2611.29162](https://arxiv.org/abs/2611.29162); [Runtime Contracts, arXiv 2611.19549](https://arxiv.org/abs/2611.19549); [Beyond AI for SE: Agent Skills Leave the Codebase, arXiv 2612.30917](https://arxiv.org/abs/2612.30917) | Sửa vi phạm rule nhờ feedback ngoài (có chi phí theo lượt); enforce rule ở runtime; khảo sát 253.002 skill ngoài SE (quan sát, không chạy agent) | Gián tiếp. 2612.30917 xác nhận file hướng dẫn ngoài code là phổ biến nhưng chưa ai đo bằng thí nghiệm, nên ủng hộ miền non-code |

Nhánh ngôn ngữ: vẫn **không tìm thấy** bài nào đổi ngôn ngữ tự nhiên của file hướng dẫn coding agent.

### Kết luận: **ỔN ĐỊNH** (giữ claim đã thu hẹp ở vòng 1, sửa hai chi tiết)
Claim giữ nguyên, với hai điều chỉnh khi viết: (1) so với 2610.21421 thì điểm khác là **file thật + filler cùng độ dài + checker theo loại + đo success và chi phí cùng lượt + tác vụ issue + nhiều seed**, không phải "mô hình mở"; (2) nên đặt ANCHOR và Harness-IF làm related work cho phần tuân thủ theo loại và theo vị trí.

### Đánh giá kiểu area chair
- **Ý nghĩa:** trung bình khá. Câu hỏi thực tế ("viết gì vào AGENTS.md thì có ích") được người dùng quan tâm, và nhánh này đã có rất nhiều bài nhưng chưa có ablation nhân quả có kiểm soát độ dài. Đóng góp là phương pháp (kiểm soát độ dài, hai trục đo) cộng với hai miền mới (non-code, tiếng Việt), không phải một hiện tượng mới. Nơi phù hợp: workshop hoặc track ngắn của MSR / ICSE / FSE, REALM, hoặc hội nghị khu vực; khó lên main track nếu chỉ dùng mô hình ≤32B.
- **Thí nghiệm tối thiểu có thể công bố (không cần Docker):** khoảng 10–15 file AGENTS.md/CLAUDE.md thật, gán nhãn 5 loại (2 người gán, báo kappa); 6 điều kiện (None, Full, và Full − X + filler cùng độ dài cho từng loại X; thêm "random rules từ file khác" nếu đủ ngân sách); 2 miền: repo Markdown/docs tự dựng tác vụ có tiêu chí kiểm bằng script, và repo Python nhẹ cài bằng `venv`; 1–2 mô hình mở ≤32B (một 8B, một MoE khoảng 30B nếu vừa phần cứng) với 3 seed; checker xác định trên `git diff`, `git log` và trajectory (dùng lại nhóm policy của SWE-CC khi có thể); đo resolve/success, vi phạm theo loại và token. Nhánh ngôn ngữ chỉ chạy trên Full và Only-hard-rules. Số lượt và chi phí: **chưa đo**, phải pilot.
- **Rủi ro lớn nhất:** **floor effect cộng với thiếu power ở mô hình ≤32B.** Nếu success gần 0 hoặc hiệu ứng nhỏ như 2607.27250 (không thấy hiệu ứng với 288 lượt) và 2605.10039 (không thấy hiệu ứng cấu trúc), thì ma trận 6 điều kiện × 2 miền × 3 seed sẽ ra null không kết luận được. Cần pilot để chọn tác vụ có success ở mức giữa, power analysis bằng mô phỏng, và equivalence test cho kết quả null. Rủi ro thứ hai là scoop: nhánh này có bài mới gần như hàng tuần (2612.27948, 2612.33355 đều ra trong tuần trước).
