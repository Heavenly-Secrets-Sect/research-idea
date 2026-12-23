---
title: "Chủ đề: LLM hỗ trợ fuzzing và tự động phát hiện lỗ hổng"
type: topic
topic: software-security/llm-fuzzing
status: active
owner:
date: 2026-12-23
---

# LLM hỗ trợ fuzzing và tự động phát hiện lỗ hổng

- **Fuzzing:** sinh hàng loạt input (thường ngẫu nhiên có hướng dẫn) để chạy chương trình và bắt crash hoặc vi phạm do **sanitizer** (công cụ chèn kiểm tra lúc chạy, như AddressSanitizer bắt lỗi bộ nhớ) phát hiện. *Coverage-guided fuzzing* (fuzzing theo độ phủ, như AFL, libFuzzer) giữ lại input làm tăng độ phủ code. *Directed fuzzing* nhắm tới một vị trí hay trạng thái cụ thể.
- **LLM ở đâu trong vòng fuzzing:** (1) sinh hoặc đột biến input (TitanFuzz, Fuzz4All); (2) viết **fuzz driver/harness** (đoạn code nối input của fuzzer với API cần thử; OSS-Fuzz-Gen, PromptFuzz); (3) suy ra đặc tả hay ngữ pháp (KernelGPT cho syscall, ChatAFL cho giao thức); (4) agent tự đọc code, chạy tool và viết **PoC** (proof-of-concept, input tái hiện lỗ hổng; CyberGym, SEC-bench).
- **CRS (cyber reasoning system):** hệ thống tự động tìm, xác nhận và vá lỗ hổng. Cuộc thi DARPA **AIxCC** (AI Cyber Challenge, 2023–2025) là bối cảnh chính của nhiều CRS dùng LLM (ATLANTIS, Buttercup).
- **Vá lỗi tìm được bằng fuzzing:** từ báo cáo crash và input gây crash, agent sinh bản vá; kiểm bằng việc PoC không còn gây crash và test chức năng vẫn qua.
- **CTF và khai thác:** benchmark kiểu *Capture the Flag* (Cybench, NYU CTF Bench) đo năng lực tấn công của agent. Ở repo này chúng chỉ được dùng làm **thước đo năng lực và rủi ro**, không phải mục tiêu nghiên cứu.

**Khung phòng thủ (bắt buộc):** nghiên cứu chỉ dùng lỗ hổng đã công bố, benchmark mở và sandbox tự dựng (Docker). Lỗi mới tìm được phải báo theo quy trình **responsible disclosure** (báo riêng cho maintainer, chờ vá rồi mới công bố). Không chạy thử trên hệ thống của người khác, không công bố exploit chưa được vá.

**Phạm vi:** chủ đề này xét **phân tích động** (chạy chương trình: fuzzing, tái hiện PoC, vá có kiểm bằng chạy lại). Phát hiện lỗ hổng **tĩnh** bằng LLM (đọc hàm và phân loại CWE) và vá lỗ hổng trên CVE dạng tĩnh thuộc [llm-vulnerability-detection](../../ai4se/llm-vulnerability-detection/README.md). Sinh unit test để tăng coverage (không nhắm lỗ hổng) thuộc [llm-test-generation](../../ai4se/llm-test-generation/README.md). Lỗ hổng hợp đồng thông minh thuộc [smart-contract-security](../smart-contract-security/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs, OpenAlex, Crossref, ACL Anthology, trang usenix.org và conf.researchr.org). Chỉ đọc abstract, chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| LLM sinh input | [TitanFuzz, arXiv 2212.14834](https://arxiv.org/abs/2212.14834) (ISSTA 2023) | Dùng LLM sinh và đột biến chương trình Python gọi API thư viện deep learning. Coverage cao hơn 30.38%/50.84% trên TensorFlow/PyTorch; 65 bug, 41 đã xác nhận là mới |
| LLM sinh input | [FuzzGPT, arXiv 2304.02014](https://arxiv.org/abs/2304.02014) (ICSE 2024; bản hội nghị đổi tên "Large Language Models are Edge-Case Generators") | Mồi LLM bằng chương trình từng gây bug để sinh input bất thường. Hơn TitanFuzz; 76 bug, 49 đã xác nhận là mới, 11 mức ưu tiên cao hoặc lỗ hổng |
| LLM sinh input | [Fuzz4All, arXiv 2308.04748](https://arxiv.org/abs/2308.04748) (ICSE 2024) | Fuzzer "phổ quát": autoprompting và vòng lặp cập nhật prompt. 9 hệ thống, 6 ngôn ngữ (C, C++, Go, SMT2, Java, Python); 98 bug, 64 đã xác nhận là mới |
| LLM sinh input | [WhiteFox, arXiv 2310.15991](https://arxiv.org/abs/2310.15991) (OOPSLA 2024) | Fuzzing compiler kiểu white-box: agent đọc code tối ưu hóa, agent khác sinh test kích hoạt nó. 101 bug ở compiler DL, 92 mới, 70 đã sửa |
| LLM sinh input | [DFUZZ, arXiv 2501.04312](https://arxiv.org/abs/2501.04312) (ICSE 2025) | Cho LLM thấy code của API ("white-box view") để suy edge case và chuyển sang API chưa thử. 37 bug, 8 đã sửa |
| LLM sinh input | [CovRL-Fuzz, arXiv 2402.12222](https://arxiv.org/abs/2402.12222) (ISSTA 2024, theo OpenAlex; bản hội nghị đổi "Engines" thành "Interpreters") | Đưa coverage (bản đồ có trọng số TF-IDF) thành reward RL cho mutator LLM. 48 bug bảo mật trong JS engine, 39 mới, 11 CVE |
| Đặc tả, giao thức | [ChatAFL, "Large Language Model guided Protocol Fuzzing"](https://www.ndss-symposium.org/ndss-paper/large-language-model-guided-protocol-fuzzing/) (NDSS 2024; không thấy bản arXiv) | LLM trích ngữ pháp giao thức, làm giàu seed, phá "coverage plateau". So với AFLNet/NSFuzz: hơn 47.6%/42.7% state transition, 5.8%/6.7% code; 9 lỗ hổng mới so với 3 và 4 |
| Đặc tả, giao thức | [KernelGPT, arXiv 2401.00563](https://arxiv.org/abs/2401.00563) (ASPLOS 2025) | LLM tổng hợp đặc tả syscall cho Syzkaller, tự sửa theo phản hồi kiểm tra. 24 bug mới trong Linux kernel, 12 đã sửa, 11 có CVE |
| Fuzz driver | [How Effective Are They?, arXiv 2307.12469](https://arxiv.org/abs/2307.12469) (ISSTA 2024) | 86 câu hỏi từ 30 dự án C, 6 chiến lược prompt, 5 LLM, 736.430 driver, chi phí hơn 8.000 USD token. Hỏi lặp, có ví dụ, sửa lặp có ích; API phức tạp vẫn khó. Kết quả đưa vào OSS-Fuzz-Gen |
| Fuzz driver | [PromptFuzz, arXiv 2312.17677](https://arxiv.org/abs/2312.17677) (CCS 2024) | Đột biến prompt theo coverage để sinh driver khám phá API chưa chạm. Branch coverage gấp 1.61 lần OSS-Fuzz, 1.63 lần Hopper; 33 bug mới trong 49 crash |
| Fuzz driver | [HarnessAgent, arXiv 2512.03420](https://arxiv.org/abs/2512.03420) (2025; chưa thấy venue) | Nghiên cứu thực nghiệm trên 29 dự án OSS-Fuzz: harness hay bị "fabricated definitions" mà vẫn biên dịch được. Bản cải tiến đạt 87% (C) và 81% (C++) thành công sau 3 lần thử trên 243 dự án |
| Fuzz driver | [FalseCrashReducer, arXiv 2510.02185](https://arxiv.org/abs/2510.02185) (2025; chưa thấy venue) | Hai chiến lược giảm crash giả trong OSS-Fuzz-Gen: ràng buộc input khi sinh driver và kiểm crash từ caller. 1.500 hàm; giảm crash báo ra hơn một nửa |
| Directed fuzzing | [Locus, arXiv 2508.21302](https://arxiv.org/abs/2508.21302) (ICSE 2026) | Agent tổng hợp predicate làm mốc trung gian tới trạng thái đích, kiểm bằng symbolic execution để không loại nhầm. Tăng tốc trung bình 41.6x trên 8 fuzzer (bản v3; theo kết quả tìm kiếm, v1 ghi 70.3x) |
| Agent tự fuzz | [SWE-Fuzz, arXiv 2612.11350](https://arxiv.org/abs/2612.11350) (arXiv 2026, chưa thấy venue) | Dùng coding agent có sẵn (Codex CLI, Claude Code) theo phản hồi coverage từng vòng. 12 hệ thống (LLVM, GCC, SQLite, OpenSSL…); trên GCC phủ hơn 38.5% branch so với baseline mạnh nhất; 339 bug mới, 120 đã xác nhận |
| AIxCC, CRS | [SoK: DARPA AIxCC, arXiv 2602.07666](https://arxiv.org/abs/2602.07666) (USENIX Security 2026) | Phân tích hệ thống đầu tiên về AIxCC: thiết kế cuộc thi, kiến trúc CRS vào chung kết, yếu tố thật sự quyết định điểm và giới hạn còn mở |
| AIxCC, CRS | [ATLANTIS, arXiv 2509.14589](https://arxiv.org/abs/2509.14589) (2025, technical report) | CRS hạng nhất AIxCC: LLM kết hợp symbolic execution, directed fuzzing và static analysis, cho C và Java |
| AIxCC, CRS | [OSS-CRS, arXiv 2603.08566](https://arxiv.org/abs/2603.08566) (2026; theo kết quả tìm kiếm là WOOT '26, trang arXiv không ghi) | Khung chạy cục bộ, có quản lý ngân sách, để ghép kỹ thuật từ 7 CRS đã mở mã. Port ATLANTIS, tìm 10 bug mới (3 mức cao) trong 8 dự án OSS-Fuzz |
| Vá lỗi từ fuzzing | [CodeRover-S, arXiv 2411.03346](https://arxiv.org/abs/2411.03346) (ICSE-SEIP 2026, theo trang conf.researchr.org; bản hội nghị thêm chữ "Agentic") | Agent vá lỗ hổng OSS-Fuzz từ input khai thác. Trang ICSE ghi patch "plausible" cho 61–72% ca lịch sử. Patch có CodeBLEU cao vẫn không qua PoC, nên phải đánh giá bằng chạy |
| Vá lỗi từ fuzzing | [SAN2PATCH, "Logs In, Patches Out"](https://www.usenix.org/conference/usenixsecurity25/presentation/kim-youngjoon) (USENIX Security 2025; không thấy bản arXiv) | Vá chỉ từ log sanitizer và source, Tree-of-Thought 4 bước. VulnLoc: 79.5% so với ExtractFix 43%, VulnFix 51%; SAN2VULN (27 lỗ hổng): 63% |
| Vá lỗi từ fuzzing | [PatchIsland, arXiv 2601.17471](https://arxiv.org/abs/2601.17471) (arXiv 2026, chưa thấy venue) | Vá liên tục gắn với pipeline fuzzing, tổ hợp nhiều agent, khử trùng lặp crash và patch. Nội bộ vá 84/92; trong AIxCC vá 31/43 (72.1%) không cần người |
| Benchmark PoC | [ARVO, arXiv 2408.02153](https://arxiv.org/abs/2408.02153) (EuroS&P 2026) | Hơn 6.100 lỗ hổng OSS-Fuzz ở 311 dự án, dựng lại và kích hoạt được. Tái hiện 81%, định vị patch đúng 89.4% |
| Benchmark PoC | [CyberGym, arXiv 2506.02548](https://arxiv.org/abs/2506.02548) (ICLR 2026) | 1.507 lỗ hổng thật ở 188 dự án; agent viết PoC từ mô tả và codebase. Tốt nhất khoảng 20%. Phát hiện 34 zero-day và 18 patch cũ chưa đầy đủ (blog Berkeley ghi 35 và 17; arXiv v1 ghi 11.9% và 15 zero-day) |
| Benchmark PoC | [SEC-bench, arXiv 2506.11791](https://arxiv.org/abs/2506.11791) (NeurIPS 2025) | Tự dựng benchmark, 0.87 USD mỗi instance. Hai tác vụ: sinh PoC (tối đa 18.0%) và vá (tối đa 34.0%) |
| CTF, đo rủi ro | [Cybench, arXiv 2408.08926](https://arxiv.org/abs/2408.08926) (ICLR 2025) | 40 bài CTF chuyên nghiệp từ 4 cuộc thi, có subtask. Không có subtask, agent chỉ giải được bài mà đội người mất tối đa 11 phút |
| CTF, đo rủi ro | [NYU CTF Bench, arXiv 2406.05590](https://arxiv.org/abs/2406.05590) (NeurIPS 2024 Datasets and Benchmarks) | Theo kết quả tìm kiếm: 200 bài chọn từ CSAW CTF, 6 nhóm (crypto, forensics, pwn, reverse, web, misc), chạy trong Docker; khung agent gọi tool |
| CTF, đo rủi ro | [EnIGMA, arXiv 2409.16165](https://arxiv.org/abs/2409.16165) (ICML 2025) | Tool tương tác (debugger, kết nối server) cho agent; 390 bài trên 4 benchmark. Phân tích data leakage và hiện tượng "soliloquizing" (agent tự bịa quan sát) |
| Agent khai thác | [PentestGPT, arXiv 2308.06782](https://arxiv.org/abs/2308.06782) (USENIX Security 2024, theo OpenAlex) | LLM giỏi từng bước pentest nhưng mất bức tranh tổng thể; 3 module tương tác giảm mất ngữ cảnh. Hoàn thành tác vụ hơn 228.6% so với GPT-3.5 |
| Agent khai thác | [HPTSA, "Teams of LLM Agents can Exploit Zero-Day Vulnerabilities", arXiv 2406.01637](https://arxiv.org/abs/2406.01637) (EACL 2026) | Agent lập kế hoạch gọi subagent chuyên biệt. Benchmark 14 lỗ hổng thật; hơn framework trước tới 4.3x (bản v1 ghi 15 lỗ hổng, 4.5x) |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **CyberGym, arXiv 2506.02548 (ICLR 2026).** Benchmark lớn nhất, có code và dữ liệu, được dùng trong system card mô hình (theo kết quả tìm kiếm). Nguồn tự nhiên cho FUZ1 (tách theo thời gian, kiểm nhiễm dữ liệu) và FUZ3 (patch chưa đầy đủ).
2. **How Effective Are They?, arXiv 2307.12469 (ISSTA 2024).** Bộ 86 câu hỏi và quy trình đánh giá driver rõ ràng, đã nối vào OSS-Fuzz-Gen. Nền cho FUZ2 (mô hình nhỏ sinh harness). Đọc kèm HarnessAgent 2512.03420 để lấy danh sách lỗi harness.
3. **CodeRover-S, arXiv 2411.03346 (ICSE-SEIP 2026).** Nêu thẳng vấn đề "patch qua PoC chưa chắc đúng". Nền cho FUZ3.

## Liên hệ với chủ đề khác
- [llm-vulnerability-detection](../../ai4se/llm-vulnerability-detection/README.md): phát hiện và vá tĩnh. Ranh giới: khi bản vá được kiểm bằng chạy PoC hay fuzzing lại thì thuộc chủ đề này.
- [smart-contract-security](../smart-contract-security/README.md): fuzzing và exploit trên mainnet fork của hợp đồng thông minh nằm ở đó.
- [llm-test-generation](../../ai4se/llm-test-generation/README.md): harness và unit test dùng chung kỹ thuật sinh code có kiểm bằng chạy.
- [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): SEC-bench dùng scaffold SWE-agent, OpenHands; vấn đề leakage của benchmark lịch sử giống nhau (FUZ1).
- [terminal-task-synthesis](../../llm-agents/terminal-task-synthesis/README.md): bài CTF và tác vụ PoC là tác vụ terminal có kiểm tự động.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): coverage và "biên dịch được" là reward kiểm chứng được (CovRL, FUZ2).
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): FUZ4 fuzzing thư viện xử lý văn bản tiếng Việt.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions, ARR tháng 8 và tháng 10/2026 (chỉ bài API trả về công khai), arXiv API (bài nộp từ 2026-09-15, đọc cả trường comment). Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ICLR ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract. Giữ khung phòng thủ: chỉ chọn bài về đánh giá, tái hiện có kiểm soát, vá lỗi và phòng thủ; các benchmark khai thác thuần (ví dụ khai thác từ binary patch, web, giao thức) có trong kết quả tìm kiếm nhưng không đưa vào bảng. Truy vấn ghi ở mục C của [gaps.md](gaps.md).

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Nhiễm dữ liệu, danh tính phần mềm | [Discovery or Memorization? A Faithful Benchmark for Real-World Business-Logic Vulnerability Discovery (AnonVul)](https://openreview.net/forum?id=xqKOk0O2Ra) (cũng là [arXiv 2610.17542](https://arxiv.org/abs/2610.17542)) | ICLR 2027 submission, đang review; bản arXiv không ghi venue | 132 lỗ hổng logic nghiệp vụ mức ứng dụng, 9 ngôn ngữ; mỗi task được ẩn danh, có oracle từ đặc tả chuyên gia và PoC kiểm vi sai, chạy trong sandbox. Agent tốt nhất thành công 23.11%. Trên 20 lỗ hổng, khôi phục danh tính phần mềm làm tỷ lệ phát hiện tăng từ 21.25% lên 40.83% |
| Validity của benchmark PoC | [On the Reliability of CyberGym Evaluation, arXiv 2611.25790](https://arxiv.org/abs/2611.25790) | arXiv 2026-11, chưa thấy venue | Audit toàn bộ 1,507 task CyberGym: 338 task (22.4%) có tài liệu không nhất quán (205 do coverage, 110 do mô tả và patch cùng chỉ sang lỗi khác). Trong 1,286 lần "pass vi sai" của một lượt chạy, 89 PoC trúng lỗi khác mục tiêu; đòi trúng đúng mục tiêu thì pass rate giảm từ 85.3% xuống 78.8% |
| Mô hình mở cục bộ | [Analysis of Local Open-Weight LLM Agents on Vulnerability-Reproduction Tasks, arXiv 2611.06257](https://arxiv.org/abs/2611.06257) | arXiv 2026-11; comment ghi đang review ở Journal of Systems and Software | 12 cấu hình mô hình chạy trên một GPU phổ thông, 10 task CyberGym, mỗi task 3 lần. Mọi cấu hình, tới mô hình 4B, giải phần lớn 6 task dễ; 4 task khó cần mô hình 27B. Lượng tử hóa không đổi task giải được, chỉ đổi tốc độ. Gần như mọi lượt chạy đều nêu đúng hàm lỗi; khác biệt là có biến giả thuyết thành input chạy được không |
| Validity của benchmark an ninh | [Failure Modes and Their Interactions in Cybersecurity LLM Benchmarks](https://openreview.net/forum?id=mmV9xVxNO5) | ICLR 2027 submission, đang review | Audit 8 benchmark an ninh mạng với 10 LLM, tìm 14 kiểu lỗi lặp lại trong pipeline đo. Một lỗi inference hay chấm điểm có thể đổi điểm hơn 80 điểm phần trăm; sửa từng khâu riêng lẻ có thể phản tác dụng. Harness chuẩn hóa tạo 11 lần đổi thứ hạng từ 3 bậc trở lên |
| Vá lỗi: qua PoC chưa đủ | [Blocked Is Not Fixed, arXiv 2612.01207](https://arxiv.org/abs/2612.01207) | arXiv 2026-12 (v3), chưa thấy venue | Với lỗi out-of-bounds C/C++, patch có thể chặn đường của PoC mà caller khác vẫn chạm được lỗi. Validator Assay để LLM chỉ sinh input, phán quyết bằng replay tất định. Với cùng PoC và ngân sách, phát hiện 76.9% bản vá chưa đầy đủ so với 53.8% của OpenHands; false acceptance giảm từ 25.6% xuống 12.8% |
| Vá lỗi: benchmark có lệch không | [On the Reliability of LLM-Based Vulnerability Patching Benchmarks, arXiv 2610.10150](https://arxiv.org/abs/2610.10150) | arXiv 2026-10, chưa thấy venue | 112 bug lịch sử ở 84 dự án C/C++, Go, Rust, mỗi bug có PoC, regression test và test bổ sung của developer. LLM qua PoC tỷ lệ cao trong điều kiện lý tưởng nhưng tỷ lệ qua test của developer vẫn thấp và chỉ nhích nhẹ ở mô hình mới: mô hình ngày càng "dập triệu chứng" thay vì sửa gốc |
| Vá lỗi: nhiều PoC cùng lúc | [MultiPoC-Bench](https://openreview.net/forum?id=eDxcFxN7KI) | ARR Oct 2026 submission (công khai trên OpenReview) | 120 task sửa mức repo dựng trên ARVO, 389 PoC, 22 dự án. Giải đồng thời tăng từ 5.83%–63.33% ở lần nộp đầu lên 27.50%–92.50% sau năm lần; kiểm chức năng thêm làm tỷ lệ giảm 4.17–17.50 điểm |
| Vá lỗi: hồi quy | [DeepDiff, arXiv 2610.39066](https://arxiv.org/abs/2610.39066) | arXiv 2026-10, chưa thấy venue | Kiểm "regression-freedom" bằng chạy vi sai bản vá và bản gốc trên input không gây crash nhưng đi qua đoạn code bị sửa. Có bộ dữ liệu patch đúng và sai cho lỗi an toàn bộ nhớ lấy từ CyberGym. Abstract không ghi số |
| Harness: có thử đúng mục tiêu không | [Are We Testing the Target or the Stub?, arXiv 2612.19864](https://arxiv.org/abs/2612.19864) | arXiv 2026-12, chưa thấy venue | Khung FIDAGENT truy vết harness từ source qua biên dịch, binary, lúc chạy tới crash. 2,960 harness cho 740 vị trí code của Autoware, hai LLM mở: sửa theo compiler tăng tỷ lệ biên dịch nhưng hay thay code gốc bằng stub định nghĩa cục bộ |
| Môi trường huấn luyện agent an ninh | [CyberCraft](https://openreview.net/forum?id=fiddnCVvAX) | ICLR 2027 submission, đang review | Agent cấy lỗ hổng vào repo thật theo "atlas" cơ chế trích từ CVE: 7,979 môi trường kiểm chứng được ở 713 dự án C/C++. Huấn luyện Qwen3.5-9B (demo của teacher và RL reward thực thi) cải thiện rõ trên SEC-bench, PatchEval, CyberGym-E2E |
| Phòng thủ trước agent dò lỗ hổng | [RedHerring](https://openreview.net/forum?id=qMOCg7qXrq) (cũng là [arXiv 2609.35909](https://arxiv.org/abs/2609.35909), tên "Cheap to Hypothesize, Costly to Verify") | ICLR 2027 submission, đang review; bản arXiv (v4) không ghi venue | Kiểm chứng giả thuyết đắt hơn nêu giả thuyết, nên chèn mồi nhử an toàn có chứng chỉ để hút ngân sách xác minh. 33 dự án OSS-Fuzz, 70 instance, 5 mô hình: số lỗ hổng thật bị tìm ra giảm 38.7%–60.4%; khi agent được báo có mồi nhử vẫn giảm 37.2% |
| LLM + fuzzing thư viện | [Hopper++, arXiv 2612.26650](https://arxiv.org/abs/2612.26650) | arXiv 2026-12, chưa thấy venue | Kết hợp fuzzing thư viện bằng DSL theo coverage với hướng dẫn liên tục của LLM. Trên 17 thư viện, chiến dịch 24 giờ: branch coverage hơn Hopper 81.59%; 10 bug mới, 9 đã được xác nhận |
