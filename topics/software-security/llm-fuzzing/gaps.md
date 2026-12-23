---
title: Gap của LLM hỗ trợ fuzzing và tự động phát hiện lỗ hổng
type: gap-analysis
topic: software-security/llm-fuzzing
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: LLM hỗ trợ fuzzing và tự động phát hiện lỗ hổng

**Phạm vi đã tra (2026-12-23):** 17 lần web search: (1) "CyberGym Evaluating AI Agents' Real-World Cybersecurity Capabilities at Scale ICLR 2026", (2) "NYU CTF Bench NeurIPS 2024 Datasets and Benchmarks track", (3) "SEC-bench NeurIPS 2025 LLM agents real-world software security tasks PoC generation patching", (4) "Fixing Security Vulnerabilities with AI in OSS-Fuzz CodeRover-S ICSE SEIP 2025", (5) "ChatAFL Large Language Model guided Protocol Fuzzing NDSS 2024 ...", (6) "Teams of LLM Agents can Exploit Zero-Day Vulnerabilities accepted venue", (7) "AIxCC cyber reasoning system paper arXiv ATLANTIS Team Atlanta Buttercup Trail of Bits 2025", (8) "OSS-Fuzz-Gen LLM fuzz target generation paper arXiv 2025 evaluation", (9) "LLM fuzzing 2026 arXiv agent fuzz harness generation ICSE 2026 OR FSE 2026 OR USENIX Security 2026", (10) "LLM directed fuzzing agent predicate synthesis Locus arXiv ICSE 2026", (11) "Logs In, Patches Out automated vulnerability repair sanitizer logs LLM USENIX Security 2025", (12) "CKGFuzzer LLM fuzz driver code knowledge graph ICSE 2025 arXiv", (13) tên bản ICSE 2024 của FuzzGPT, (14) "data contamination memorization LLM vulnerability reproduction benchmark OSS-Fuzz CyberGym post-cutoff leakage", (15) "small open-source LLM fuzz driver generation local model 7B cost comparison GPT-4 harness generation", (16) "fine-tuning small language model for fuzz harness generation reinforcement learning compile coverage reward arXiv 2025 2026", (17) "LLM fuzzing Unicode normalization Vietnamese diacritics text processing library bugs". Kiểm tra ID, tên, ngày, comment và journal_ref của mọi bài arXiv trong README qua arXiv API (một số qua trang abs khi API không phản hồi). Venue kiểm thêm qua OpenAlex (FuzzGPT, CovRL, PentestGPT), ACL Anthology (HPTSA), trang usenix.org (SAN2PATCH), conf.researchr.org (CodeRover-S), trang NDSS (ChatAFL). DBLP chặn truy cập tự động nên không dùng được. Chỉ đọc abstract, chưa đọc toàn văn.

Thấy nhưng không đưa vào bảng chính: CKGFuzzer 2411.11532 (không xác minh được venue), LLAMAFUZZ 2406.07714 (comment arXiv ghi AST 2026), survey 2402.00350 và vision paper 2503.00795, harness Java đa agent 2603.08616 (SBFT 2026, workshop của ICSE), QuartetFuzz 2605.21824, SyzHarness 2609.23889, ZeroDayBench 2603.02297 (ICLR 2026 workshop), R1-Fuzz 2509.20384 (đã mở trang abs, chưa thấy venue). Chỉ thấy trong kết quả tìm kiếm, chưa mở: model card RLDriver-32B trên Hugging Face, bài Google "Lessons from Mitigating False Positives in Google's OSS-Fuzz-Gen", FuzzAgent 2605.14431. Buttercup (hạng hai AIxCC) chỉ có blog, không thấy paper. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| LLM sinh và đột biến input cho thư viện, compiler, JS engine | Đã lấp | TitanFuzz 2212.14834, FuzzGPT 2304.02014, Fuzz4All 2308.04748, WhiteFox 2310.15991, DFUZZ 2501.04312, CovRL 2402.12222 |
| LLM suy đặc tả, ngữ pháp (syscall, giao thức) | Đã có | KernelGPT 2401.00563, ChatAFL (NDSS 2024) |
| LLM viết fuzz driver và đánh giá quy mô lớn | Đã lấp (mô hình lớn, đóng) | 2307.12469, PromptFuzz 2312.17677, HarnessAgent 2512.03420, OSS-Fuzz-Gen |
| Giảm crash giả do harness sai | Lấp một phần | FalseCrashReducer 2510.02185 |
| Directed fuzzing có LLM | Đã có | Locus 2508.21302 |
| CRS tìm và vá tự động | Đã lấp (hệ thống lớn, tốn tài nguyên) | ATLANTIS 2509.14589, SoK AIxCC 2602.07666, OSS-CRS 2603.08566 |
| Vá lỗ hổng từ crash và PoC | Đã có | CodeRover-S 2411.03346, SAN2PATCH (USENIX Sec 2025), PatchIsland 2601.17471 |
| Benchmark tái hiện PoC từ lỗ hổng thật | Đã lấp | ARVO 2408.02153, CyberGym 2506.02548, SEC-bench 2506.11791 |
| Benchmark CTF và đo rủi ro tấn công | Đã lấp | Cybench 2408.08926, NYU CTF Bench 2406.05590, EnIGMA 2409.16165, PentestGPT 2308.06782, HPTSA 2406.01637 |
| Benchmark lỗ hổng "chưa thấy" để tránh nhiễm dữ liệu | Lấp một phần, quy mô nhỏ | ZeroDayBench 2603.02297 (22 lỗ hổng cấy vào codebase khác, workshop), phân tích leakage của EnIGMA trên CTF |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **FUZ1** | **Đo nhiễm dữ liệu trong benchmark PoC lấy từ OSS-Fuzz.** Tách CyberGym/ARVO theo ngày công bố lỗ hổng so với training cutoff của từng mô hình, cộng biến thể làm nhiễu (đổi tên hàm, đổi mô tả) để xem tỷ lệ thành công có sụt không | CyberGym và ARVO lấy lỗ hổng lịch sử đã có patch công khai. ZeroDayBench nói benchmark dựa trên CVE lịch sử khó loại trừ ghi nhớ nhưng chỉ làm 22 lỗ hổng mới cấy. EnIGMA phân tích leakage cho CTF, không cho OSS-Fuzz. Chưa thấy nghiên cứu đo post-cutoff leakage riêng cho CyberGym hay tác vụ tái hiện OSS-Fuzz trong các nguồn đã tra (2026-12-23, truy vấn (14)) | chưa viết |
| **FUZ2** | **Mô hình nhỏ (≤8B) sinh fuzz harness, huấn luyện bằng reward kiểm chứng được.** Reward = biên dịch được + tăng coverage hàm đích + phạt "fabricated definitions" và crash giả. Đánh giá trên bộ 86 câu hỏi của 2307.12469 và một phần benchmark OSS-Fuzz-Gen | 2307.12469 chỉ so GPT-4 với WizardCoder-15B và thấy mô hình mở kém hơn rõ (theo kết quả tìm kiếm: 39% driver của WizardCoder dùng ít API hơn OSS-Fuzz so với 14% của GPT-4). R1-Fuzz (7B, RL) làm sinh input dạng text, không phải harness. Theo kết quả tìm kiếm có RLDriver-32B (GRPO, 32B) nhưng chỉ là model card, chưa mở. Chưa thấy bài có venue về mô hình ≤8B sinh harness có reward coverage trong các nguồn đã tra (2026-12-23, truy vấn (15), (16)) | chưa viết |
| **FUZ3** | **Bản vá "qua PoC" có thật sự đủ không.** Lấy patch do agent sinh (CodeRover-S, SEC-bench), fuzz lại bản đã vá trong ngân sách cố định quanh vị trí sửa, đo tỷ lệ patch vẫn còn biến thể crash hoặc làm hỏng chức năng | CodeRover-S chỉ ra CodeBLEU không phản ánh đúng; CyberGym tìm được 18 patch lịch sử (do người viết) chưa đầy đủ; PatchIsland và SEC-bench chấm bằng PoC và test. Từ abstract không thấy ai fuzz lại patch do LLM sinh để đo độ đầy đủ. Chỉ dựa trên abstract và truy vấn (4), (11) ngày 2026-12-23; **chưa tra riêng** "patch overfitting security repair re-fuzzing", phải tra trước khi kết luận | chưa viết |
| **FUZ4** | **Fuzzing có LLM cho thư viện xử lý văn bản tiếng Việt.** Dùng LLM sinh input khó cho tokenizer, bộ chuẩn hóa và tách từ tiếng Việt: dấu thanh dạng tổ hợp và dựng sẵn (NFC/NFD), vị trí dấu kiểu cũ và mới ("hoà"/"hòa"), mã cũ VNI/TCVN3, ký tự điều khiển. Oracle là differential (so nhiều thư viện) và kiểm bất biến (chuẩn hóa hai lần cho cùng kết quả) | Truy vấn (17) không thấy công trình nào về fuzzing thư viện tiếng Việt hay dấu tổ hợp. Kết quả tìm kiếm chỉ nhắc chung rằng chuẩn hóa Unicode không nhất quán có thể gây lỗ hổng. Tác động bảo mật có thể nhỏ (đa số là bug đúng sai, không phải memory safety); cần xác định thư viện có parser native (C/C++, Rust) trước | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| FUZ1 Nhiễm dữ liệu trong benchmark PoC | Cao | Trung bình: CPU và Docker nhiều cho việc dựng và chạy PoC; agent dùng mô hình mở 7–32B qua vLLM hoặc API giá rẻ, chạy trên tập con vài trăm lỗ hổng | **Hướng chính**. Kết quả có ích cho cả cộng đồng đánh giá năng lực an ninh mạng của mô hình; nối với swe-agent-benchmarks |
| FUZ2 Mô hình nhỏ sinh harness | Trung bình–cao | Trung bình–cao: RL trên 3–8B cần 1–2 GPU 24–80GB, và mỗi rollout phải biên dịch và fuzz ngắn (tốn CPU) | **Làm sau FUZ1** nếu xin được GPU. Có thể bắt đầu rẻ bằng SFT trên harness thành công rồi mới RL |
| FUZ3 Patch qua PoC có đủ không | Trung bình | Thấp: chỉ cần CPU để fuzz lại, dùng patch đã công bố trong artifact của CodeRover-S, SEC-bench | Thí nghiệm nhanh; tra thêm tài liệu patch overfitting trước |
| FUZ4 Fuzzing thư viện văn bản tiếng Việt | Trung bình (hẹp) | Rất thấp: chạy trên laptop, LLM nhỏ sinh seed | Dự án nhỏ cho sinh viên; báo lỗi theo responsible disclosure. Khó thành bài hội nghị lớn nếu không tìm được lỗi bảo mật thật |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "fuzzing", (2) "fuzz driver", (3) "fuzz harness", (4) "fuzzing language model", (5) "proof-of-concept vulnerability", (6) "vulnerability reproduction", (7) "cybersecurity agent", (8) "capture the flag", (9) "exploit generation", (10) "contamination code benchmark". ARR Oct 2026: (11) "fuzzing", (12) "vulnerability". arXiv API, ngày nộp 2026-09-15 → 2026-12-23: (13) `abs:fuzzing AND abs:LLM`, (14) `abs:"fuzz driver" OR abs:"fuzz harness"`, (15) `abs:"proof-of-concept" AND abs:vulnerability`, (16) `abs:CyberGym OR abs:"SEC-bench" OR abs:ARVO`; rồi đọc abstract và comment qua `id_list`. Chỉ đọc abstract. Bài đang review **chưa qua bình duyệt**. Không chạy truy vấn riêng cho FUZ4 ở vòng này.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| FUZ1 Nhiễm dữ liệu trong benchmark PoC lấy từ OSS-Fuzz | **Bị đe dọa một phần** | AnonVul (ICLR 2027 submission `xqKOk0O2Ra`); On the Reliability of CyberGym Evaluation (arXiv 2611.25790); Failure Modes in Cybersecurity LLM Benchmarks (`mmV9xVxNO5`) | AnonVul đo đúng hiệu ứng "nhận ra phần mềm" (21.25% → 40.83% khi khôi phục danh tính) nhưng trên lỗ hổng logic nghiệp vụ mức ứng dụng, không phải OSS-Fuzz. 2611.25790 audit validity của CyberGym (22.4% task không nhất quán, PoC trúng nhầm mục tiêu), không đo nhiễm. Chưa thấy bài tách CyberGym/ARVO theo ngày công bố so với cutoff. Bắt buộc bổ sung cho FUZ1: dùng tiêu chí "trúng đúng mục tiêu" của 2611.25790, nếu không độ sụt do nhiễm sẽ lẫn với lỗi tài liệu task |
| FUZ2 Mô hình ≤8B sinh fuzz harness bằng reward kiểm chứng được | **Vẫn mở** | Are We Testing the Target or the Stub? (arXiv 2612.19864); CyberCraft (`fiddnCVvAX`); Analysis of Local Open-Weight LLM Agents (arXiv 2611.06257) | Không thấy bài nào huấn luyện mô hình nhỏ sinh harness. CyberCraft huấn luyện Qwen3.5-9B cho phát hiện và vá, không phải harness. 2612.19864 cung cấp bằng chứng mới quan trọng cho thiết kế reward: "biên dịch được" bị hack bằng stub, nên reward của FUZ2 phải kiểm *target fidelity* (binary có chứa và chạy code đích) chứ không chỉ coverage |
| FUZ3 Bản vá "qua PoC" có đủ không | **Có thể đã bị lấp** (cho lỗi out-of-bounds C/C++) | Blocked Is Not Fixed (arXiv 2612.01207); On the Reliability of LLM-Based Vulnerability Patching Benchmarks (arXiv 2610.10150); DeepDiff (arXiv 2610.39066); MultiPoC-Bench (ARR Oct 2026, `eDxcFxN7KI`) | 2612.01207 tìm bypass của bản vá trong ngân sách cố định và báo tỷ lệ bản vá chưa đầy đủ; 2610.10150 cho thấy qua PoC nhưng ít qua test developer; DeepDiff kiểm hồi quy; MultiPoC-Bench thấy kiểm chức năng thêm làm tụt 4.17–17.50 điểm. Câu hỏi lõi của FUZ3 đã có câu trả lời một phần. Phần còn lại: các loại lỗi khác OOB (use-after-free, integer overflow) và fuzz lại có hướng quanh vị trí sửa cho patch của CodeRover-S/SEC-bench |
| FUZ4 Fuzzing có LLM cho thư viện xử lý văn bản tiếng Việt | **Vẫn mở** | Không có | Không thấy bài nào trong kết quả của các truy vấn đã chạy; vòng này **chưa** chạy truy vấn riêng cho Unicode hay tiếng Việt, nên đánh giá chỉ dựa trên việc không xuất hiện trong kết quả chung |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **FUZ5** | **Đo target fidelity của harness do LLM sinh trên OSS-Fuzz.** Lấy harness công khai từ OSS-Fuzz-Gen và các bài harness (HarnessAgent), kiểm bằng truy vết binary và lúc chạy xem bao nhiêu harness thực ra gọi stub hay định nghĩa bịa thay vì code đích, và crash báo ra có thuộc code đích không | 2612.19864 làm việc này cho Autoware với hai LLM mở; HarnessAgent (2512.03420) nêu "fabricated definitions" nhưng đo theo tỷ lệ thành công. Chưa thấy đo target fidelity ở quy mô OSS-Fuzz trong các nguồn đã tra (truy vấn (2), (3), (14)) | arXiv 2612.19864; làm tiền đề cho reward của FUZ2 |

Chủ đề chưa có thư mục `ideas/`. Bảng "Ưu tiên đề xuất" giữ nguyên; nếu cập nhật ở vòng sau thì FUZ3 nên hạ ưu tiên (hoặc chỉ giữ phần lỗi ngoài OOB), FUZ5 nên làm trước FUZ2.
