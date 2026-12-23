---
title: "Chủ đề: LLM cho chứng minh định lý hình thức và autoformalization"
type: topic
topic: ai4math/formal-theorem-proving
status: active
owner:
date: 2026-12-23
---

# LLM cho chứng minh định lý hình thức và autoformalization

- **Formal theorem proving (chứng minh định lý hình thức):** LLM viết chứng minh bằng ngôn ngữ của một *proof assistant* (trợ lý chứng minh: phần mềm kiểm tra từng bước suy luận bằng máy), như Lean 4, Isabelle, Coq/Rocq. Chứng minh qua được trình kiểm tra thì chắc chắn đúng, nên kết quả kiểm chứng được tự động và dùng thẳng làm reward cho RL. Hai kiểu chính: *whole-proof generation* (sinh cả chứng minh một lần, như DeepSeek-Prover, Goedel-Prover) và *step-wise / tree search* (sinh từng tactic rồi tìm kiếm trên cây trạng thái, như ReProver, DeepSeek-Prover-V1.5 với MCTS). *Premise selection* là chọn bổ đề có sẵn trong thư viện (Mathlib) để dùng.
- **Autoformalization:** dịch phát biểu (và có thể cả chứng minh) toán viết bằng ngôn ngữ tự nhiên sang ngôn ngữ hình thức. *Statement autoformalization* chỉ dịch phát biểu; *proof autoformalization* dịch cả chứng minh. Khó ở chỗ bản dịch **compile được** chưa chắc **đúng nghĩa** (semantic faithfulness): một phát biểu sai nghĩa, hoặc dễ hơn đề gốc, vẫn có thể được chứng minh.
- **Benchmark:** miniF2F (bài thi olympiad và AMC/AIME), ProofNet (toán đại học), PutnamBench (đề Putnam), cùng các bộ mới hơn như FormalMATH, CombiBench, Ineq-Comp. Hai vấn đề chất lượng đang nổi lên: *misformalization* (phát biểu hình thức trong benchmark sai hoặc lệch đề gốc) và *data contamination* (lời giải benchmark đã có trên mạng, lọt vào dữ liệu huấn luyện).
- **Hệ thống đỉnh:** AlphaProof (Nature 2025) và Seed-Prover dự IMO bằng Lean; trên miniF2F, các prover mở đã lên gần 90% theo báo cáo của chính tác giả.

**Phạm vi:** chủ đề này xét LLM với proof assistant (Lean, Isabelle, Coq) và autoformalization. Kỹ thuật RL tổng quát với verifiable reward (GRPO, pass@k) cho toán **phi hình thức** thuộc [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md); ở đây chỉ giữ phần reward từ trình kiểm tra Lean. Hình học olympiad bằng engine riêng (AlphaGeometry) chỉ nhắc khi gắn với Lean. Kiểm chứng chương trình (Dafny, Verus) không thuộc chủ đề này.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, OpenReview API, Semantic Scholar API). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi "theo Semantic Scholar" là lấy từ trường venue của Semantic Scholar, chưa đối chiếu trang hội nghị.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Benchmark | [miniF2F, arXiv 2109.00110](https://arxiv.org/abs/2109.00110) (ICLR 2022, trước phạm vi, giữ làm mốc) | Benchmark olympiad "cross-system" (cùng bài cho nhiều proof assistant); là thước đo chính của mọi prover sau này |
| Benchmark | [ProofNet, arXiv 2302.12433](https://arxiv.org/abs/2302.12433) (arXiv 2023, chưa thấy venue; OpenReview ghi bị từ chối ở ICLR 2024 và NeurIPS 2023 D&B) | 371 bài toán đại học (giải tích, đại số tuyến tính, đại số trừu tượng, tô pô), mỗi bài có phát biểu Lean 3, phát biểu và chứng minh bằng ngôn ngữ tự nhiên. Đề xuất prompt retrieval và distilled backtranslation |
| Benchmark / hạ tầng | [LeanDojo / ReProver, arXiv 2306.15626](https://arxiv.org/abs/2306.15626) (NeurIPS 2023 D&B, oral) | Môi trường Lean mở, có chú thích premise. ReProver là prover có retrieval chọn premise, huấn luyện chỉ mất một GPU-tuần. Benchmark 98.734 định lý từ thư viện Lean, có split đòi premise chưa thấy khi huấn luyện |
| Benchmark | [PutnamBench, arXiv 2407.11214](https://arxiv.org/abs/2407.11214) (NeurIPS 2024 D&B) | 1.692 bản hình thức hóa thủ công của 640 định lý Putnam, đủ Lean 4 và Isabelle, một phần có Coq. Prover lúc đó chỉ giải được vài bài |
| Benchmark | [miniCTX, arXiv 2408.03350](https://arxiv.org/abs/2408.03350) (ICLR 2025 Oral, theo OpenReview) | Định lý lấy từ project Lean thật, cần ngữ cảnh (định nghĩa, bổ đề trong repo) dài tới hàng chục nghìn token. Khả năng dùng ngữ cảnh không được benchmark cũ đo |
| Benchmark | [FormalMATH, arXiv 2505.02735](https://arxiv.org/abs/2505.02735) (EMNLP 2025 theo Semantic Scholar) | 5.560 bài Lean 4 từ olympiad tới đại học. Pipeline autoformalization có người trong vòng lặp giữ 72.09% phát biểu trước bước người kiểm. Prover mạnh nhất chỉ đạt 16.46% với ngân sách sampling thực tế |
| Benchmark | [Ineq-Comp, arXiv 2505.12680](https://arxiv.org/abs/2505.12680) (NeurIPS 2025 D&B, theo comment arXiv) | Bất đẳng thức sơ cấp được biến đổi có hệ thống (nhân bản biến, viết lại, ghép nhiều bước). Người thấy dễ nhưng phần lớn prover (Goedel, STP, Kimina-7B) gặp khó |
| Benchmark | [OlymMATH, arXiv 2503.21380](https://arxiv.org/abs/2503.21380) (ACL 2026 Main, theo comment arXiv) | 350 bài olympiad song ngữ Anh–Trung; nhánh OlymMATH-LEAN gồm 150 bài Lean 4. Bài lấy từ sách in để giảm contamination |
| Prover (nền) | [Draft, Sketch, and Prove, arXiv 2210.12283](https://arxiv.org/abs/2210.12283) (ICLR theo Semantic Scholar; năm hội nghị chưa đối chiếu, Semantic Scholar ghi 2022 là năm arXiv) | Dùng chứng minh phi hình thức làm bản nháp, sinh sketch hình thức rồi để công cụ tự động lấp các bước nhỏ (Isabelle) |
| Prover (nền) | [Baldur, arXiv 2303.04910](https://arxiv.org/abs/2303.04910) (ESEC/FSE 2023, theo bản DBLP trên OpenReview) | Sinh cả chứng minh và sửa chứng minh lỗi bằng LLM cho Isabelle/HOL, kết hợp được với công cụ tìm kiếm có sẵn |
| Prover | [DeepSeek-Prover, arXiv 2405.14333](https://arxiv.org/abs/2405.14333) (arXiv 2024, chưa thấy venue) | 8 triệu phát biểu Lean 4 kèm chứng minh tổng hợp từ đề thi. DeepSeekMath 7B fine-tune đạt 46.3% (64 mẫu) và 52% cộng dồn trên miniF2F-test; GPT-4 23.0% |
| Prover | [DeepSeek-Prover-V1.5, arXiv 2408.08152](https://arxiv.org/abs/2408.08152) (ICLR 2025, theo OpenReview) | RL từ phản hồi của proof assistant (RLPAF) và RMaxTS (biến thể MCTS có intrinsic reward). miniF2F-test 63.5%, ProofNet 25.3% |
| Prover | [Lean-STaR, arXiv 2407.10040](https://arxiv.org/abs/2407.10040) (ICLR 2025 Spotlight, theo OpenReview) | Học xen kẽ suy nghĩ phi hình thức trước mỗi tactic. Tác giả thừa nhận không loại trừ được việc GPT-4 đã thấy miniF2F (theo kết quả tìm kiếm trích toàn văn, chưa tự đọc) |
| Prover | [STP, arXiv 2502.00212](https://arxiv.org/abs/2502.00212) (ICML 2025, theo OpenReview) | Self-play: một vai đặt giả thuyết (biến thể của bài đã biết), một vai chứng minh, để vượt giới hạn reward thưa khi thiếu dữ liệu |
| Prover | [Goedel-Prover, arXiv 2502.07640](https://arxiv.org/abs/2502.07640) (COLM 2025, theo OpenReview) | Autoformalize bài Numina thành 1.64 triệu phát biểu Lean 4, expert iteration ra hơn 800K chứng minh. Chỉ SFT đạt 57.6% (Pass@32) miniF2F, giải 7 bài PutnamBench (Pass@512) |
| Prover | [Kimina-Prover Preview, arXiv 2504.11354](https://arxiv.org/abs/2504.11354) (arXiv 2025, chưa thấy venue) | RL quy mô lớn từ Qwen2.5-72B với "formal reasoning pattern". miniF2F 80.7% (pass@8192). Mở bản distill 1.5B và 7B |
| Prover | [DeepSeek-Prover-V2, arXiv 2504.21801](https://arxiv.org/abs/2504.21801) (arXiv 2025, chưa thấy venue) | Phân rã bài thành subgoal bằng DeepSeek-V3 làm cold-start cho RL. Bản 671B đạt 88.9% miniF2F-test, giải 49/658 bài PutnamBench. Ra ProverBench 325 bài. (Abstract Goedel-Prover-V2 ghi kỷ lục của DeepSeek-Prover-V2 là 47 bài ở pass@1024; hai nguồn lệch nhau) |
| Prover | [Goedel-Prover-V2, arXiv 2508.03613](https://arxiv.org/abs/2508.03613) (ICLR 2026, theo OpenReview) | Scaffolded data synthesis, tự sửa theo phản hồi compiler, model averaging. Bản 8B đạt 84.6% pass@32 miniF2F; bản 32B 88.1% (90.4% khi tự sửa) và giải 86 bài PutnamBench ở pass@184 |
| Prover | [Seed-Prover, arXiv 2507.23726](https://arxiv.org/abs/2507.23726) (arXiv 2025, chưa thấy venue) | Chứng minh kiểu lemma, tinh chỉnh lặp theo phản hồi Lean. 78.1% bài IMO đã hình thức hóa, bão hòa miniF2F, trên 50% PutnamBench; chứng minh trọn 5/6 bài IMO 2025 |
| Prover | [AlphaProof, Nature 2025, doi 10.1038/s41586-025-09833-y](https://www.nature.com/articles/s41586-025-09833-y) (Nature 2025; chưa thấy bản arXiv; chỉ đọc qua kết quả tìm kiếm) | Agent kiểu AlphaZero học bằng RL trên hàng triệu bài đã autoformalize, thêm test-time RL. Giải 3/5 bài không phải hình học ở IMO 2024. Bảng 1 theo kết quả tìm kiếm: 56.1% PutnamBench ở ngân sách lớn nhất (chưa tự mở bảng) |
| Dữ liệu autoformalization | [Lean Workbook, arXiv 2406.03847](https://arxiv.org/abs/2406.03847) (NeurIPS 2024 D&B, theo OpenReview) | Pipeline lặp sinh và lọc bản dịch tự nhiên ↔ Lean 4; khoảng 57K cặp phát biểu và 21 bài IMO mới |
| Dữ liệu autoformalization | [Herald, arXiv 2410.10878](https://arxiv.org/abs/2410.10878) (ICLR 2025, theo OpenReview) | Dịch Mathlib4 sang ngôn ngữ tự nhiên để có dữ liệu song song. Herald Translator đạt 93.2% (Pass@128) autoformalize phát biểu miniF2F-test, 22.5% trên bộ sách sau đại học nội bộ |
| Đánh giá autoformalization | [FormalAlign, arXiv 2410.10135](https://arxiv.org/abs/2410.10135) (ICLR 2025, theo OpenReview) | Tự động đánh giá độ khớp nghĩa giữa phát biểu tự nhiên và hình thức bằng loss kép. Alignment-Selection Score 99.21% so với GPT-4 88.91% trên FormL4-Basic; 66.39% so với 64.34% trên miniF2F-Valid |
| Đánh giá autoformalization | [BEq+ / ProofNet#, arXiv 2406.07222](https://arxiv.org/abs/2406.07222) (EMNLP 2025, theo comment arXiv) | Metric BEq+ tương quan mạnh với người; ProofNetVerif 3.752 ví dụ có nhãn; ProofNet# là ProofNet đã sửa lỗi; RLM25 gồm 619 cặp toán mức nghiên cứu. Kỹ thuật hiện tại đạt tới 45.1% |
| Đánh giá autoformalization | [ASSESS, arXiv 2509.22246](https://arxiv.org/abs/2509.22246) (ICLR 2026, theo comment arXiv) | Chuyển phát biểu thành cây toán tử, đo TransTED Similarity. Benchmark EPLA 1.247 cặp phát biểu do chuyên gia gán nhãn, lấy từ miniF2F và ProofNet |
| Đánh giá autoformalization | [ShadowBench, arXiv 2608.29270](https://arxiv.org/abs/2608.29270) (EMNLP 2026, theo comment arXiv) | Metric SA-Pass: phát biểu sinh ra phải compile, suy ra từng "shadow" và được hội các shadow suy ra. 178 bài sau đại học đến nghiên cứu; Claude Code (Opus 4.8) với Numina-Lean-Agent compile 61.8% nhưng SA-Pass chỉ 11.2%. SA-Pass khớp chuyên gia 98.8% |
| Chất lượng benchmark | [miniF2F-Lean Revisited, arXiv 2511.03108](https://arxiv.org/abs/2511.03108) (NeurIPS 2025, theo OpenReview) | Đánh giá cả pipeline đọc đề → autoformalize → chứng minh. Hơn nửa số bài có lệch giữa phát biểu hình thức và tự nhiên. Ra miniF2F-v2 đã sửa. Abstract ghi pipeline tốt nhất khoảng 36% ở một câu và "40% trên miniF2F gốc" ở câu sau (hai số lệch nhau trong cùng abstract); trên miniF2F-v2 đạt 70%. Kết quả tìm kiếm trích toàn văn ghi khoảng 40% phát biểu có lỗi, chưa tự kiểm |
| Đa ngôn ngữ (hình thức) | [MMA, arXiv 2311.03755](https://arxiv.org/abs/2311.03755) (arXiv 2023, chưa thấy venue; OpenReview ghi bị từ chối ở ICLR 2024) | Dữ liệu cặp phi hình thức–hình thức tạo bằng dịch ngược. "Multilingual" ở đây là nhiều **ngôn ngữ hình thức** (theo abstract là dữ liệu hình thức đa ngôn ngữ), không phải nhiều ngôn ngữ tự nhiên. Fine-tune cho 16–18% phát biểu chấp nhận được với sửa nhỏ trên miniF2F và ProofNet |
| Tổng quan | [A Survey on Deep Learning for Theorem Proving, arXiv 2404.09939](https://arxiv.org/abs/2404.09939) (COLM 2024, theo OpenReview) | Tổng quan premise selection, proof search, autoformalization, dataset |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **miniF2F-Lean Revisited, arXiv 2511.03108 (NeurIPS 2025).** Có dataset sửa lỗi công khai và khung đánh giá cả pipeline đọc đề → chứng minh. Là khuôn trực tiếp cho FTP1 (làm lại cho đề tiếng Việt) và FTP2.
2. **Goedel-Prover-V2, arXiv 2508.03613 (ICLR 2026).** Prover mở bản 8B chạy được với GPU hạn chế, đủ mạnh để làm đối tượng thử cho FTP2 (probe contamination) và FTP4.
3. **ShadowBench, arXiv 2608.29270 (EMNLP 2026).** Metric SA-Pass cho nghĩa của phát biểu; cần kiểm xem nó có giữ được độ tin cậy khi đề gốc không phải tiếng Anh (FTP3). Cần đọc toàn văn để biết cách sinh shadow có tự động không.

## Liên hệ với chủ đề khác
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): RL với reward kiểm chứng được; Lean là trường hợp reward chặt nhất. Chuyện pass@k và độ đa dạng (Goedel-Prover-V2 dùng model averaging để giữ đa dạng) nối hai chủ đề.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): DeepSeek-Prover, Goedel-Prover, Lean Workbook sống nhờ dữ liệu autoformalize tổng hợp; contamination là mối lo chung.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): đánh giá nghĩa của phát biểu hình thức ngày càng dùng LLM judge; ShadowBench và BEq+ là lựa chọn thay thế có kiểm chứng.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): FTP1 và FTP3 cần biết LLM xử lý thuật ngữ toán tiếng Việt ra sao.
- [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): cùng kiểu vấn đề "benchmark có lỗi và bị rò lời giải" (miniF2F ↔ SWE-bench).
- [text-to-sql](../../databases/text-to-sql/README.md): cùng là dịch ngôn ngữ tự nhiên sang ngôn ngữ hình thức chạy được; cùng gặp lỗi chú thích benchmark và metric "chạy đúng" không bảo đảm "đúng nghĩa".
