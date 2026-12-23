---
title: Gap của phát hiện lỗ hổng và kiểm toán hợp đồng thông minh
type: gap-analysis
topic: software-security/smart-contract-security
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: phát hiện lỗ hổng và kiểm toán hợp đồng thông minh

**Phạm vi đã tra (2026-12-23):** 10 lần web search: (1) "SymGPT smart contracts symbolic execution large language models USENIX Security 2025 ERC", (2) "FlashSyn flash loan attack synthesis ICSE 2024", (3) "LLM smart contract vulnerability detection benchmark 2025 2026 ICSE OR FSE OR ASE OR ISSTA price manipulation", (4) "price manipulation attack detection DeFi LLM arXiv 2025 2026", (5) "security of LLM-generated Solidity smart contracts empirical study vulnerabilities 2025", (6) "Smart-LLaMA-DPO ... ISSTA 2025 arXiv", (7) "Demystifying Exploitable Bugs in Smart Contracts ICSE 2023 Web3Bugs", (8) "SmartInv multimodal learning smart contract invariant inference IEEE S&P 2024", (9) "smart contract vulnerability benchmark LLM data contamination memorization audit reports DeFiHackLabs leakage", (10) "non-English prompt language effect on security of LLM generated code multilingual prompts vulnerabilities", cộng (11) "SymGPT OOPSLA 2026 dl.acm.org". Kiểm tra ID, tên, ngày, comment và journal_ref của mọi bài arXiv trong README qua arXiv API. Venue kiểm thêm qua OpenAlex (SoK DeFi Attacks, SmartBugs 2.0), Crossref (SymGPT DOI 10.1145/3798217, "Demystifying Exploitable Bugs" DOI 10.1109/icse48619.2023.00061), trang tác giả Columbia (SmartInv). DBLP chặn truy cập tự động. Chỉ đọc abstract, chưa đọc toàn văn.

Thấy nhưng không đưa vào bảng chính: LLM4Vuln 2401.16185 (technical report), Smart-LLaMA 2411.06221 (bản trước của Smart-LLaMA-DPO), LLM-SmartAudit 2410.09381, BlockGPT 2304.12749, survey 2403.14280, "Do you still need a manual smart contract audit?" 2306.12338, PriceSleuth 2506.08561, DeFiFusion 2609.11008, Bastet 2606.03387 (bộ dữ liệu DeFi do chuyên gia gán nhãn), 2607.14816 (sinh code từ prompt đa ngôn ngữ). Chỉ thấy trong kết quả tìm kiếm, chưa mở: bài NDSS MADWeb 2024 so prompt tiếng Nhật và tiếng Anh, tin OpenZeppelin kiểm EVMbench và báo leakage, FTSmartAudit 2410.13918, bài 2407.11019 và 2609.02624. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Phân loại lỗi và sự cố thực tế, lỗi logic vượt khả năng công cụ | Đã lấp | SoK DeFi Attacks 2208.13035, "Demystifying Exploitable Bugs" (ICSE 2023) |
| Benchmark và khung chạy công cụ | Đã lấp (nhãn SWC, dữ liệu trước 2024) | SmartBugs 2.0 2306.05057, DAppSCAN 2305.08456, SC-Bench 2410.06176 |
| LLM thuần làm auditor | Đã lấp, kết quả: recall cao, precision thấp | 2309.05520 (TOSEM 2025), GPTLens 2310.01152 |
| LLM + static analysis hoặc fine-tune | Đã lấp | GPTScan 2308.03314, iAudit 2403.16073, Smart-LLaMA-DPO 2506.18245 |
| LLM sinh invariant/property, kiểm hình thức | Đã có | PropertyGPT 2405.02580, SmartInv 2411.09217, SymGPT 2502.07644 |
| Phát hiện price manipulation, flash loan | Đã có | FlashSyn 2206.10708, DeFiScope 2502.11521, PMDetector 2510.21272 |
| Agent exploit và tái hiện PoC trên fork | Đã có | A1 2507.05558, Prompt to Pwn 2508.01371, TracExp 2601.16681 |
| Benchmark agent end-to-end (phát hiện, exploit, vá) | Lấp một phần | CyberChainBench 2606.26216, Re-Evaluating EVMBench 2603.10795 |
| Nhiễm dữ liệu trong benchmark hợp đồng | Lấp một phần | Bộ 22 sự cố sau ngày phát hành mô hình của 2603.10795; split sau cutoff của CyberChainBench |
| Độ an toàn của Solidity do LLM sinh | Đã có (tiếng Anh) | SolEval 2502.18793 (Vul@k), SmartCoder-R1 2509.09942, 2602.04039 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **SC1** | **Đo ghi nhớ của detector LLM trên benchmark lịch sử.** Lấy các detector có code (GPTScan, Smart-LLaMA-DPO, iAudit, LLM thuần) chạy trên DAppSCAN/Web3Bugs bản gốc và bản biến đổi giữ ngữ nghĩa (đổi tên hợp đồng, hàm, biến; xóa comment; đổi thứ tự hàm), cộng một bộ sự cố sau cutoff. Đo độ sụt precision và recall | 2603.10795 và CyberChainBench làm cho **agent** và dùng split theo thời gian; CyberChainBench tự nhận không loại trừ được nhiễm gián tiếp. Kết quả tìm kiếm ghi chưa thấy nghiên cứu nào đo trực tiếp mức DeFiHackLabs hay báo cáo audit lọt vào dữ liệu huấn luyện. Chưa thấy nghiên cứu biến đổi ngữ nghĩa để đo ghi nhớ cho các detector LLM đã đăng ở ICSE/ISSTA trong các nguồn đã tra (2026-12-23, truy vấn (9)) | chưa viết |
| **SC2** | **Phát hiện economic-state manipulation ngoài thao túng giá.** Dùng LLM sinh invariant về sổ sách nội bộ và trạng thái AMM (theo taxonomy 11 nhóm con của 2611.00587), kiểm bằng fuzzing hoặc symbolic execution trên fork, đánh giá trên bộ 276 vụ của bài đó | 2611.00587 thấy cách tốt nhất trong 7 cách chỉ bắt 50.4% và dữ liệu cũ bị chi phối bởi vài cơ chế thao túng. DeFiScope và PMDetector nhắm vào **giá**; PropertyGPT và SmartInv sinh invariant chung, không nhắm taxonomy ESM. Bài ESM mới đăng 10/2026, nên khả năng nhóm tác giả hay nhóm khác đang làm tiếp là cao. Dựa trên truy vấn (3), (4) ngày 2026-12-23 | chưa viết |
| **SC3** | **Auditor mô hình nhỏ có kiểm bằng static analysis, tính theo chi phí mỗi phát hiện đúng.** Thay GPT trong GPTScan bằng mô hình mở 7–14B (chạy lượng tử hóa trên 1 GPU), so với Smart-LLaMA-DPO (8B) và GPT-4o theo precision, recall và chi phí trên bộ sau cutoff của SC1 | iAudit và Smart-LLaMA-DPO đã fine-tune mô hình cỡ 8B nhưng báo theo F1, từ abstract không thấy so chi phí. PMDetector ghi khoảng 0.03 USD mỗi lần với GPT-4o. Chưa thấy so sánh chi phí trên mỗi phát hiện đúng giữa mô hình nhỏ cục bộ và API trong các nguồn đã tra (2026-12-23, truy vấn (3)); chưa tra riêng truy vấn về chi phí | chưa viết |
| **SC4** | **Prompt tiếng Việt có làm Solidity sinh ra kém an toàn hơn không.** Dịch bộ yêu cầu của SolEval (hoặc tập con) sang tiếng Việt, sinh code bằng 4–6 mô hình, đo Pass@k, Vul@k bằng Slither và công cụ trong SmartBugs, so cặp với tiếng Anh | Theo kết quả tìm kiếm, bài MADWeb 2024 (workshop NDSS) so tiếng Nhật và tiếng Anh với một mô hình và không thấy khác biệt nhất quán; 2607.14816 thử tiếng Trung, Hindi, Tây Ban Nha, Ý nhưng đo chất lượng code chung, không phải hợp đồng. Chưa thấy nghiên cứu nào về độ an toàn của Solidity sinh từ prompt không phải tiếng Anh, hay về tiếng Việt, trong các nguồn đã tra (2026-12-23, truy vấn (5), (10)). Rủi ro: kết quả có thể là "không khác biệt", vẫn báo được nhưng novelty giảm | chưa viết |
| **SC5** | **Vá hợp đồng có kiểm bằng replay và invariant.** Agent sinh bản vá, kiểm bằng phát lại giao dịch tấn công (phải thất bại) và giao dịch hợp lệ (phải còn chạy), cộng invariant sinh ở SC2 | CyberChainBench báo vá là khâu yếu nhất (23.4%, so với 37.5% phát hiện). Phần lớn công trình trong bảng dừng ở phát hiện hoặc PoC. Dựa trên truy vấn (3) ngày 2026-12-23; chưa tra riêng "smart contract automated repair LLM" nên chưa kết luận còn mở | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| SC1 Ghi nhớ của detector LLM | Cao | Thấp: biến đổi code tự động, chỉ inference; mô hình mở chạy trên 1 GPU 24GB, API dùng có giới hạn | **Hướng chính**. Bộ biến đổi và bộ sau cutoff dùng lại cho SC3 |
| SC2 Economic-state manipulation | Cao | Trung bình: cần dựng fork cho từng vụ (Foundry, node RPC lưu trữ), tốn công kỹ thuật hơn GPU | Làm sau khi đọc kỹ 2611.00587 và DeFiScope; kiểm xem nhóm tác giả đã công bố bộ dữ liệu chưa |
| SC3 Auditor nhỏ theo chi phí | Trung bình | Thấp: lượng tử hóa 4-bit, 1 GPU | Ghép vào SC1 thành một bài; hợp với điều kiện GPU hạn chế |
| SC4 Prompt tiếng Việt và an toàn Solidity | Trung bình | Rất thấp: sinh code và chạy Slither trên CPU | Thí nghiệm nhanh cho sinh viên; có thể mở rộng sang nhiều ngôn ngữ để tăng giá trị |
| SC5 Vá có kiểm bằng replay | Trung bình–cao | Trung bình: như SC2 | Tra tài liệu vá hợp đồng trước; nối với FUZ3 bên [llm-fuzzing](../llm-fuzzing/gaps.md) |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "smart contract", (2) "Solidity", (3) "DeFi", (4) "blockchain", (5) "smart contract vulnerability", (6) "Ethereum", (7) "DeFi exploit", (8) "smart contract audit". ARR Oct 2026: (9) "smart contract" (không ra bài liên quan). arXiv API, ngày nộp 2026-09-15 → 2026-12-23: (10) `abs:"smart contract" AND (abs:LLM OR abs:agent OR abs:vulnerability OR abs:audit)`, (11) `abs:DeFi AND (abs:LLM OR abs:agent)`, (12) `abs:"vulnerability detection" AND abs:LLM`; rồi đọc abstract và comment qua `id_list`. (Truy vấn `abs:Solidity` cũng đã chạy nhưng arXiv khớp theo gốc từ "solid" nên kết quả không dùng được.) Chỉ đọc abstract. Bài đang review **chưa qua bình duyệt**.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| SC1 Đo ghi nhớ của detector LLM trên benchmark lịch sử | **Bị đe dọa một phần** | ConstraintDial (ICLR 2027 submission `EoypgLdcmo`, arXiv 2610.32453); ContractLens (arXiv 2610.04992) | ConstraintDial đột biến giao thức để đáp án công khai không còn dùng được và đo mức "chép đáp án" giảm 9.3 điểm; nhưng nó nhắm **agent** (detect, exploit, patch) trên 203 ca công khai, không phải các detector đã đăng như GPTScan, iAudit, Smart-LLaMA-DPO, và biến đổi là đổi giao thức chứ không phải đổi tên giữ ngữ nghĩa. ContractLens dùng biến đổi bề mặt giữ hành vi để chọn lớp ổn định, không để đo ghi nhớ. Phần lõi của SC1 còn mở; ConstraintDial là đối chứng phải so. Xem thêm VD5 ở [llm-vulnerability-detection/gaps.md](../../ai4se/llm-vulnerability-detection/gaps.md) |
| SC2 Economic-state manipulation ngoài thao túng giá | **Vẫn mở** | Không thấy bài liên quan trực tiếp | Truy vấn (3), (7), (11) không ra bài nào về invariant sổ sách nội bộ hay trạng thái AMM ngoài thao túng giá |
| SC3 Auditor mô hình nhỏ có kiểm bằng static analysis, theo chi phí | **Bị đe dọa một phần** | S-ISP (ICLR 2027 submission `GGFnOl9QR0`); Replication Study (arXiv 2610.38621); Agent Skills for Smart Contract Auditing (arXiv 2609.29454) | S-ISP dùng LLM mở và báo giảm chi phí triển khai (bản hai auditor giảm một nửa số lần gọi), có tách dự án. 2610.38621 thử kiến trúc khác GPT (MoE, kiểu RNN) và thấy kết quả không chuyển đều. Chưa thấy bài nào báo **chi phí trên mỗi phát hiện đúng** so mô hình nhỏ cục bộ với API, có static analysis xác nhận như GPTScan |
| SC4 Prompt tiếng Việt và độ an toàn của Solidity sinh ra | **Vẫn mở** | Measuring Where Intent Gets Lost (arXiv 2610.37830) chỉ liên quan gián tiếp | Không thấy bài nào về prompt không phải tiếng Anh cho sinh hợp đồng. 2610.37830 cung cấp cách chấm bằng phát lại giao dịch, đáng dùng thay cho chỉ chạy Slither |
| SC5 Vá hợp đồng có kiểm bằng replay và invariant | **Bị đe dọa một phần** | ConstraintDial (`EoypgLdcmo`, có tác vụ patch); Measuring Where Intent Gets Lost (arXiv 2610.37830) | ConstraintDial có tác vụ patch với kiểm bằng thực thi trên hợp đồng dựng lại. 2610.37830 phát lại giao dịch để đo hành vi và thấy sửa bảo mật tự động hay làm hỏng hành vi được yêu cầu, nhưng trên hợp đồng do AI viết, không phải hợp đồng đã bị khai thác. Phần "phát lại giao dịch tấn công phải thất bại, giao dịch hợp lệ phải còn chạy" trên sự cố thật vẫn chưa thấy làm riêng |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **SC6** | **Phát hiện đúng bị lọc mất trong pipeline audit nhiều tầng.** Đo trên nhiều cuộc thi audit công khai (Code4rena) tỷ lệ issue tham chiếu đã được mô hình mô tả đúng ở bước phát hiện nhưng bị loại ở bước lọc, phân theo nguyên nhân (giả định phạm vi sai, cắt batch, critic tự tin sai) | 2612.37242 chỉ là một ca audit, dữ liệu gốc đã mất; Shuttle (2611.31929) truy vết nơi manh mối mất để tiến hóa workflow, không báo tỷ lệ ở quy mô nhiều dự án. Chưa thấy nghiên cứu định lượng trên nhiều cuộc thi trong các nguồn đã tra (truy vấn (8), (10)) | arXiv 2612.37242, arXiv 2611.31929 |

Chủ đề chưa có thư mục `ideas/`. Bảng "Ưu tiên đề xuất" giữ nguyên; nếu cập nhật ở vòng sau thì SC1 nên định vị rõ khác ConstraintDial (detector đã đăng, biến đổi giữ ngữ nghĩa, so với agent).
