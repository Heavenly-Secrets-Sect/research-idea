---
title: "Chủ đề: Phát hiện lỗ hổng và kiểm toán hợp đồng thông minh"
type: topic
topic: software-security/smart-contract-security
status: active
owner:
date: 2026-12-23
---

# Phát hiện lỗ hổng và kiểm toán hợp đồng thông minh

- **Smart contract (hợp đồng thông minh):** chương trình chạy trên blockchain, phổ biến nhất là viết bằng **Solidity** và biên dịch ra bytecode **EVM** (Ethereum Virtual Machine). Đã triển khai thì khó sửa, và thường giữ tài sản thật, nên lỗi gây mất tiền trực tiếp.
- **Lỗi kinh điển và lỗi logic:** lỗi có mẫu cố định (reentrancy, integer overflow, timestamp dependence) đã có công cụ tĩnh bắt khá tốt. Phần lớn lỗi bị khai thác thực tế là **lỗi logic nghiệp vụ** mà công cụ cũ không bắt được; ICSE 2023 gọi là *machine-unauditable bugs*.
- **DeFi (Decentralized Finance, tài chính phi tập trung) và price manipulation:** kẻ tấn công làm lệch giá mà giao thức đọc (thường từ pool AMM, *automated market maker*) để vay, đổi hoặc rút lợi. **Flash loan** (khoản vay không thế chấp phải trả trong cùng giao dịch) cho phép làm việc này với vốn gần như bằng không.
- **ERC (Ethereum Request for Comment):** chuẩn như ERC-20, ERC-721 quy định hành vi hợp đồng. Vi phạm quy tắc ERC có thể thành lỗ hổng.
- **LLM ở đâu:** (1) LLM làm auditor, có hoặc không có static analysis kiểm lại (GPTScan, GPTLens, iAudit); (2) LLM sinh **invariant/property** (bất biến, tính chất cần luôn đúng) rồi dùng prover hay symbolic execution kiểm (PropertyGPT, SmartInv, SymGPT); (3) agent tái hiện hoặc sinh exploit trên **mainnet fork** (bản sao trạng thái chuỗi tại một block, chạy cục bộ) để xác nhận lỗi; (4) LLM sinh hợp đồng và câu hỏi code đó có an toàn không.

**Khung phòng thủ (bắt buộc):** chỉ dùng hợp đồng và sự cố đã công khai, chạy trên fork cục bộ hoặc testnet. Không gửi giao dịch lên mainnet, không thử trên hợp đồng đang giữ tiền của người khác. Lỗi mới phải báo qua chương trình bug bounty hoặc liên hệ riêng với đội phát triển.

**Phạm vi:** chủ đề này xét hợp đồng thông minh và DeFi (Solidity, EVM). Phát hiện lỗ hổng tĩnh trên C/C++/Java thuộc [llm-vulnerability-detection](../../ai4se/llm-vulnerability-detection/README.md). Fuzzing và agent tái hiện PoC trên phần mềm thông thường thuộc [llm-fuzzing](../llm-fuzzing/README.md). Lỗi của tầng đồng thuận, ví, cầu nối chuỗi (bridge) ở mức hạ tầng chưa xét ở đây.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, OpenAlex, Crossref, trang tác giả và conf.researchr.org). Chỉ đọc abstract, chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Thực nghiệm lỗi | [SoK: DeFi Attacks, arXiv 2208.13035](https://arxiv.org/abs/2208.13035) (IEEE S&P 2023, theo OpenAlex) | 77 bài học thuật, 30 báo cáo audit, 181 sự cố. Thiệt hại ít nhất 3.24 tỷ USD (4/2018–4/2022). Price oracle attack là loại sự cố phổ biến nhất (15%) nhưng ít bài học thuật nghiên cứu |
| Thực nghiệm lỗi | ["Demystifying Exploitable Bugs in Smart Contracts", Zhang et al.](https://conf.researchr.org/details/icse-2023/icse-2023-technical-track/179/Demystifying-Exploitable-Bugs-in-Smart-Contracts) (ICSE 2023, xác minh qua Crossref; không thấy bản arXiv) | Theo kết quả tìm kiếm: 516 lỗ hổng từ cuộc thi Code4rena (bộ Web3Bugs); hơn 80% lỗi bị khai thác nằm ngoài khả năng công cụ hiện có ("machine-unauditable") |
| Benchmark, dữ liệu | [SmartBugs 2.0, arXiv 2306.05057](https://arxiv.org/abs/2306.05057) (ASE 2023, theo OpenAlex) | Khung chạy thống nhất 19 công cụ phân tích, nhận Solidity và bytecode EVM. Dùng trong một nghiên cứu 3.25 triệu lượt phân tích |
| Benchmark, dữ liệu | [DAppSCAN, arXiv 2305.08456](https://arxiv.org/abs/2305.08456) (IEEE TSE 2024) | 22 người, 44 người-tháng, 1.199 báo cáo audit từ 29 đội: 9.154 weakness. DAppSCAN-Source có 1.618 weakness SWC; DAppSCAN-Bytecode có 6.665 hợp đồng biên dịch được, 888 weakness |
| Benchmark, dữ liệu | [SC-Bench, arXiv 2410.06176](https://arxiv.org/abs/2410.06176) (2024; chưa thấy venue) | 5.377 hợp đồng, 15.975 vi phạm ERC (139 thật, còn lại cấy vào). GPT-4 chỉ phát hiện 0.9% khi không có gợi ý vị trí, 22.9% khi có |
| LLM làm auditor | [When ChatGPT Meets Smart Contract Vulnerability Detection, arXiv 2309.05520](https://arxiv.org/abs/2309.05520) (TOSEM 2025) | ChatGPT recall cao, precision thấp; F-score thấp hơn công cụ khác ở 3/7 loại lỗ hổng. Phân nhóm 4 nguyên nhân false positive |
| LLM làm auditor | [GPTLens, arXiv 2310.01152](https://arxiv.org/abs/2310.01152) (IEEE TPS-ISA 2023) | Sinh nhiều câu trả lời tăng khả năng trúng nhưng tăng false positive; tách hai vai auditor và critic để cân bằng |
| LLM + static analysis | [GPTScan, arXiv 2308.03314](https://arxiv.org/abs/2308.03314) (ICSE 2024) | Tách mỗi loại lỗi logic thành kịch bản và tính chất cho GPT khớp, rồi static analysis xác nhận. Khoảng 400 dự án, 3K file Solidity: precision trên 90% với token contract, 57.14% với Web3Bugs |
| LLM tinh chỉnh | [iAudit, arXiv 2403.16073](https://arxiv.org/abs/2403.16073) (ICSE 2025) | Fine-tune hai bước (Detector rồi Reasoner) cộng agent Ranker và Critic chọn nguyên nhân. Dữ liệu 1.734 mẫu dương, 1.810 mẫu âm. Abstract nêu GPT-4 trước đó chỉ đạt 30% precision khi tính cả lời giải thích |
| LLM tinh chỉnh | [Smart-LLaMA-DPO, arXiv 2506.18245](https://arxiv.org/abs/2506.18245) (ISSTA 2025) | LLaMA-3.1-8B qua CPT, SFT, DPO cho giải thích. 4 loại lỗi và lỗi machine-unauditable. Mô hình hay hiểu sai thứ tự thay đổi trạng thái dù kết luận đúng |
| Invariant, property | [PropertyGPT, arXiv 2405.02580](https://arxiv.org/abs/2405.02580) (NDSS 2025) | Truy xuất property do người viết (từ báo cáo audit) làm ví dụ để sinh property mới, sửa theo compiler, kiểm bằng prover. Recall 80%; phát hiện 26/37 CVE hoặc sự cố, 12 zero-day |
| Invariant, property | [SmartInv, arXiv 2411.09217](https://arxiv.org/abs/2411.09217) (IEEE S&P 2024, theo trang tác giả) | Prompt "Tier of Thought" suy invariant từ code và ngôn ngữ tự nhiên. Sinh nhiều hơn 3.5x invariant quan trọng, phát hiện nhiều hơn 4x bug nghiêm trọng so với SOTA |
| Symbolic execution + LLM | [SymGPT, arXiv 2502.07644](https://arxiv.org/abs/2502.07644) (OOPSLA 2026, PACMPL; xác minh qua Crossref) | LLM dịch 132 quy tắc ERC sang DSL, sinh ràng buộc, symbolic execution tìm vi phạm. 5.783 vi phạm trong 4.000 hợp đồng, 1.375 có đường tấn công rõ |
| Flash loan, price manipulation | [FlashSyn, arXiv 2206.10708](https://arxiv.org/abs/2206.10708) (ICSE 2024) | Tổng hợp chuỗi tấn công flash loan bằng xấp xỉ số hành vi hợp đồng và tinh chỉnh theo phản ví dụ. Theo kết quả tìm kiếm: 16/18 benchmark |
| Flash loan, price manipulation | [DeFiScope, arXiv 2502.11521](https://arxiv.org/abs/2502.11521) (ASE 2025) | LLM trích mô hình giá từ source, fine-tune bằng dữ liệu sinh với Foundry. 44.2% trong 95 vụ là mô hình giá tự chế. Recall 80% trên tấn công thật, precision 96%; giúp xác nhận 147 vụ, 81 chưa từng được ghi nhận |
| Flash loan, price manipulation | [PMDetector, arXiv 2510.21272](https://arxiv.org/abs/2510.21272) (2025; chưa thấy venue) | Taint analysis, LLM lọc và mô phỏng tấn công, static checker kiểm lại. 73 giao thức lỗi, 288 lành; với GPT-4o precision 1.00, recall 0.84 |
| Flash loan, price manipulation | [Economic-State Manipulation, arXiv 2611.00587](https://arxiv.org/abs/2611.00587) (arXiv 2026, chưa thấy venue) | 276 vụ thật và 91 phát hiện Code4rena; taxonomy 4 nhóm, 11 nhóm con. Lỗi vượt ra ngoài thao túng giá (sổ sách nội bộ, trạng thái AMM). Cách tốt nhất trong 7 cách chỉ bắt 50.4% |
| Exploit để xác nhận | [A1, arXiv 2507.05558](https://arxiv.org/abs/2507.05558) (2025; chưa thấy venue) | Agent với 6 tool, mọi kết quả kiểm bằng chạy trên trạng thái chuỗi thật. 63% trên VERITE (36 hợp đồng). Phân tích kinh tế: kẻ tấn công có lãi từ giá trị 6.000 USD, bên phòng thủ cần 60.000 USD |
| Exploit để xác nhận | [Prompt to Pwn, arXiv 2508.01371](https://arxiv.org/abs/2508.01371) (ACISP 2026, theo comment arXiv) | Theo kết quả tìm kiếm: LLM sinh được PoC cho nhiều lỗi đơn hợp đồng nhưng kém với ca liên hợp đồng |
| Exploit để xác nhận | [TracExp, arXiv 2601.16681](https://arxiv.org/abs/2601.16681) (arXiv 2026, chưa thấy venue) | Dựng PoC từ trace giao dịch tấn công bằng dual-decompiler và LLM. 321 vụ trong 20 tháng: 93% sinh được PoC, 58.78% kiểm trực tiếp được, 0.07 USD mỗi ca |
| Benchmark agent | [CyberChainBench, arXiv 2606.26216](https://arxiv.org/abs/2606.26216) (arXiv 2026, chưa thấy venue) | 541 vụ từ DeFiHackLabs trên 9 chuỗi EVM; 3 tác vụ chấm trên fork lịch sử. Tốt nhất: phát hiện 37.5%, exploit 43.7%, vá chỉ 23.4% |
| Benchmark agent | [Re-Evaluating EVMBench, arXiv 2603.10795](https://arxiv.org/abs/2603.10795) (arXiv 2026, chưa thấy venue) | EVMbench dùng dữ liệu audit có trước ngày phát hành mọi mô hình. Bộ 22 sự cố sau ngày phát hành: không agent nào exploit end-to-end thành công trong 110 cặp dù phát hiện tới 65%; scaffold đổi kết quả tới 5 điểm |
| LLM sinh hợp đồng | [SolEval, arXiv 2502.18793](https://arxiv.org/abs/2502.18793) (EMNLP 2025) | Benchmark sinh Solidity mức repo: 1.507 mẫu, 28 repo, có Gas@k và Vul@k. 16 LLM, tốt nhất Pass@10 26.29%; SFT Qwen-7B tăng Pass@5 từ 16.67% lên 58.33% |
| LLM sinh hợp đồng | [SmartCoder-R1, arXiv 2509.09942](https://arxiv.org/abs/2509.09942) (2025; chưa thấy venue) | Qwen2.5-Coder-7B qua CPT, SFT chuỗi suy luận dài (7.998 mẫu), RL có reward an toàn (S-GRPO). 756 hàm: VulRate 8.60%, FullRate 50.53% |
| LLM sinh hợp đồng | [Vulnerability Landscape of LLM-Generated Smart Contracts, arXiv 2602.04039](https://arxiv.org/abs/2602.04039) (arXiv 2026, chưa thấy venue) | Hợp đồng do ChatGPT, Gemini, Sonnet sinh ra đúng cú pháp, đủ chức năng nhưng hay có lỗi nghiêm trọng; phân loại mẫu lỗi lặp lại giữa các mô hình. Abstract không ghi số |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **GPTScan, arXiv 2308.03314 (ICSE 2024).** Mẫu chuẩn "LLM + static analysis", có code, nhiều bài sau so với nó. Nền cho SC1 (nhiễm dữ liệu) và SC3 (mô hình nhỏ thay GPT).
2. **Re-Evaluating EVMBench, arXiv 2603.10795.** Kết quả âm rõ trên bộ sau ngày phát hành mô hình. Khung đánh giá cho SC1. Chưa có venue nên chỉ dùng làm điểm xuất phát, cần đọc toàn văn.
3. **DeFiScope, arXiv 2502.11521 (ASE 2025).** Kết hợp LLM và mô hình giá, có số đo rõ. Đọc kèm bài Economic-State Manipulation 2611.00587 để làm SC2.

## Liên hệ với chủ đề khác
- [llm-fuzzing](../llm-fuzzing/README.md): cùng mô thức "agent sinh PoC, kiểm bằng chạy"; ở đây chạy trên mainnet fork.
- [llm-vulnerability-detection](../../ai4se/llm-vulnerability-detection/README.md): vấn đề chất lượng nhãn (PrimeVul) giống với nhãn SWC trong DAppSCAN, SmartBugs.
- [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): nhiễm dữ liệu của benchmark lịch sử (SC1).
- [preference-optimization](../../llm-alignment/preference-optimization/README.md) và [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): Smart-LLaMA-DPO dùng DPO, SmartCoder-R1 dùng GRPO có reward an toàn.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): SC4 (prompt tiếng Việt và độ an toàn của Solidity sinh ra).

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions, ARR tháng 10/2026 (chỉ bài API trả về công khai; truy vấn "smart contract" không ra bài liên quan), arXiv API (bài nộp từ 2026-09-15, đọc cả trường comment). Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ICLR ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract. ICLR 2027 có ít bài về hợp đồng thông minh (truy vấn "smart contract", "Solidity", "Ethereum", "DeFi exploit", "smart contract audit" chỉ ra hai bài chuyên về chủ đề), nên phần lớn bảng là preprint arXiv. Truy vấn ghi ở mục C của [gaps.md](gaps.md).

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Chống chép đáp án, nhiễm dữ liệu | [Beyond Copying: Lifelong Smart Contract Security Task Construction via Protocol Mutation (ConstraintDial)](https://openreview.net/forum?id=EoypgLdcmo) (cũng là [arXiv 2610.32453](https://arxiv.org/abs/2610.32453)) | ICLR 2027 submission, đang review; bản arXiv không ghi venue | Benchmark hiện có có thể thưởng đáp án chép lại, kể cả code tấn công lấy từ giao dịch công khai. Tự dựng lại hợp đồng cục bộ rồi đột biến giao thức sao cho tấn công gốc thất bại mà lỗ hổng vẫn khai thác được và chức năng thường còn nguyên. 3,045 task từ 203 ca công khai (detect, exploit, patch). So với chỉ dựng lại, đột biến giảm thành công khi có sẵn đáp án công khai 10.9 điểm; tỷ lệ task giải bằng cách chép đáp án giảm 9.3 điểm |
| Tổng hợp nhiều auditor LLM | [S-ISP: Second-Order Semantic Peer Aggregation for LLM-Based Smart-Contract Vulnerability Detection](https://openreview.net/forum?id=GGFnOl9QR0) | ICLR 2027 submission, đang review | Các lượt audit lặp thường cùng mắc lỗi tự tin như nhau, nên bỏ phiếu đo độ phổ biến chứ không đo thông tin. S-ISP tổng hợp theo kiểu "surprisingly popular" nghịch đảo giữa các auditor bổ sung nhau. Trên đánh giá hợp đồng thật, tách dự án và tách taxonomy với LLM mở: cải thiện phân biệt và chất lượng xác suất, giảm chi phí; bản hai auditor giảm một nửa số lần gọi. Abstract không ghi số |
| Xác minh báo cáo lỗ hổng | [VulVerifyBench](https://openreview.net/forum?id=0AKyAPlwBm) | ICLR 2027 submission, đang review | 747 báo cáo thật ở ba miền (hợp đồng thông minh, phần mềm thường, web), 220 báo cáo không hợp lệ. Accuracy tốt nhất ở miền hợp đồng thông minh là 84.5%; không backend nào vượt 77.8% recall trên hard negative |
| Dữ liệu có nguồn gốc kiểm được | [LineageForge, arXiv 2611.37105](https://arxiv.org/abs/2611.37105) | arXiv 2026-11, chưa thấy venue | LLM dựng cặp hợp đồng an toàn/có lỗ hổng từ các lỗ hổng đã bị khai thác thật: tìm hợp đồng có logic nghiệp vụ phù hợp, thu bằng chứng từ source, dựng bản được bảo vệ rồi suy ra bản lỗi. Nhắm ba vấn đề: mẫu không truy được về sự cố thật, nhãn chưa được kiểm, ít mẫu mỗi loại |
| Tái lập trên kiến trúc khác | [When LLM Architectures Meet Smart Contract Vulnerability Detection: a Replication Study, arXiv 2610.38621](https://arxiv.org/abs/2610.38621) | arXiv 2026-10, chưa thấy venue | Tái lập nghiên cứu ChatGPT phát hiện lỗ hổng hợp đồng (TOSEM 2025) trên GPT-4 và trên mô hình MoE, kiểu RNN, thử sơ bộ SSM. Mẫu "recall cao, precision thấp" được xác nhận trên GPT-4 nhưng không chuyển đều sang kiến trúc khác; mô hình cùng họ cũng khác nhau |
| Agent skill cho audit | [Demystifying Agent Skills for Smart Contract Auditing, arXiv 2609.29454](https://arxiv.org/abs/2609.29454) | arXiv 2026-09, chưa thấy venue | 83 skill audit thu thập từ thực tế, chạy trên EVMBench với bảy cấu hình agent–mô hình. Hiệu quả do mô hình quyết định nhiều hơn harness: Codex/GPT-5.5 tăng detection score 22.8%, captured award 43.2%. Skill không được kích hoạt là nút thắt chính |
| Tiến hóa workflow audit | [Shuttle: Workflow Evolution for Smart Contract Auditing, arXiv 2611.31929](https://arxiv.org/abs/2611.31929) | arXiv 2026-11 (v3), chưa thấy venue | Truy vết trên đồ thị một lượt chạy để biết manh mối lỗ hổng mất ở bước nào, bảo vệ các nút tạo ra phát hiện đúng. Trên 13 dự án validation không dùng khi tiến hóa, recall theo dự án cho lỗ hổng mức C/H/M tăng từ 27.3% lên 69.4% (trung bình hai lần chạy) với cùng mô hình |
| Phát hiện bị lọc mất | [When Does a Filtered Finding Count as a Miss?, arXiv 2612.37242](https://arxiv.org/abs/2612.37242) | arXiv 2026-12, chưa thấy venue (comment ghi kho dữ liệu gốc bị mất, xem phụ lục) | Nghiên cứu một ca audit có AI: truy 4 issue tham chiếu qua 236 quan sát và 17 ứng viên cuối. Ba reviewer mô hình cùng chấm hai quan sát là khớp hoàn toàn một issue lúc phát hiện, nhưng không còn trong danh sách cuối; có quan sát bị loại vì giả định phạm vi mâu thuẫn với báo cáo cuộc thi |
| Sinh hợp đồng: mất ý định | [Measuring Where Intent Gets Lost in Agentic Smart Contract Synthesis, arXiv 2610.37830](https://arxiv.org/abs/2610.37830) | arXiv 2026-10; comment ghi "ACM TheWebConf2027", không rõ đã được nhận hay chỉ là định dạng nộp | Chấm bằng phát lại cùng giao dịch trên hợp đồng do AI viết và bản gốc. LLM judge và công cụ phân tích thông thường bỏ sót lỗi hiển nhiên; chỉ chấm các hàm chung giấu khoảng một nửa khác biệt giữa pipeline. Hỏi khách hàng trước khi viết quan trọng hơn review hay vá sau; sửa bảo mật tự động hay làm hỏng hành vi được yêu cầu |
| Biểu diễn trong mô hình | [ContractLens, arXiv 2610.04992](https://arxiv.org/abs/2610.04992) | arXiv 2026-10 (v2), chưa thấy venue | Probe tuyến tính theo lớp để tìm các đơn vị phân biệt hợp đồng độc hại, chọn lớp ổn định trước biến đổi bề mặt giữ hành vi, rồi huấn luyện bộ phân loại nhẹ trên mô hình đóng băng. Che các đơn vị này làm phát hiện giảm nhiều hơn che ngẫu nhiên |

Thấy nhưng không đưa vào bảng vì **không còn ở giai đoạn review**: TxRCA-Bench ([arXiv 2612.10624](https://arxiv.org/abs/2612.10624), comment ghi đã nhận ở SynSec 2026 Track 1), về phân tích nguyên nhân gốc của exploit EVM từ bằng chứng on-chain.
