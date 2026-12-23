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
