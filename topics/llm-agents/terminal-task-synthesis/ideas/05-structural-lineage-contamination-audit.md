---
title: "Kiểm tra nhiễm bẩn theo cấu trúc và theo phả hệ tiến hóa cho corpus task terminal tổng hợp"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T4]
tags: [contamination, decontamination, terminal-bench, task-synthesis, evaluation, benchmark-validity]
target_venue: "Findings ACL/EMNLP hoặc NeurIPS Datasets & Benchmarks; workshop về đánh giá agent"
repo:
---

# Kiểm tra nhiễm bẩn theo cấu trúc và theo phả hệ cho task terminal tổng hợp

## Một câu
*(Bản thu hẹp sau kiểm tra novelty vòng 1, 2026-12-22; bản gốc giữ ở cuối mục này. **Vòng 2 (2026-12-23) đã thu hẹp thêm**: claim cuối nằm ở mục "Kiểm tra chéo vòng 2".)* Đo xem **vòng chọn task theo thất bại của learner** (RTE: solver pass, learner p̂ < 1/2) có **làm giàu** (enrich) các task là biến thể của Terminal-Bench 2.1 hay không, và nhiễm bẩn có **lan theo phả hệ** (task con của parent bị nhiễm cũng bị nhiễm) qua các thế hệ hay không. Bộ phát hiện **không tự xây mới**: dùng lại công cụ công khai `calibforge-decontam` (6 tín hiệu truy hồi + LLM fingerprint judge) và 405 nhãn CalibForge, chỉ bổ sung một tầng artifact *chạy được* (trạng thái container sau build) làm ablation rẻ. Kèm phân tích ảnh hưởng **theo từng task** TB2.1 bị nhiễm, thay vì điểm gộp.

> Bản gốc (seed): "Xây một bộ phát hiện contamination nhiều tầng... so sánh cả artifact thực thi được... Khác công trình gần nhất ở chỗ: các bài trước chỉ dùng n-gram hoặc shingle trên văn bản, cho từng corpus một, và không theo dõi phả hệ." Phần "các bài trước chỉ dùng n-gram/shingle" **sai**: công cụ của audit marin đã dùng file overlap, embedding và LLM judge, chạy được cho mọi corpus định dạng Harbor (xem mục kiểm tra novelty bên dưới).

## Động lực và gap
- **Gap T4 của seed paper.** RTE (2612.10994) báo Terminal-Bench 2.1 pass@1 tăng từ 42.70 lên 62.64 (abstract) mà không có bước decontamination hay kiểm tra overlap nào với 89 task test. Seed của RTE lấy từ TerminalWorld, Terminal-Lego, các procedural family và kiểu tổng hợp skill như Nemotron-Terminal. Ta chưa biết các nguồn này sạch đến đâu.
- **Kiểm tra theo chữ đã được chứng minh là bỏ sót.** CalibForge (2608.06352, Phụ lục D) dùng 14-gram exact match, rồi 5-shingle Jaccard (ngưỡng 0.30 cho instruction, 0.45 cho verifier/test code), cộng thêm kiểm tra cấu trúc (output path trùng, test function trùng). Dù vậy, một audit cộng đồng sau đó vẫn tìm ra 404 trên 5,431 task là biến thể của các task TB2.1 cụ thể, và lần quét n-gram/shingle chỉ bắt được 32 task trong số đó ([marin issue #10832](https://github.com/marin-community/marin/issues/10832), mở ngày 2026-11-01). Bản v3 của CalibForge đã gỡ 405 task và thừa nhận "our screening missed some variants" (Phụ lục D). Audit trong issue này dùng LLM judge so sánh với một "fingerprint" của task test (viết trước khi thấy ứng viên), cộng một model thứ hai để xử lý các cặp còn lưỡng lự. Issue còn ghi một số task mang cả canary GUID của Terminal-Bench trong file khởi đầu. *(Đã đọc toàn văn issue ngày 2026-12-22; xem mục kiểm tra novelty.)*
- **Nhiễm bẩn mềm vẫn làm điểm tăng.** Bài Soft Contamination (2602.12413, abstract) cho thấy semantic duplicate (trùng nội dung nhưng khác chữ) phổ biến trong corpus post-training. Fine-tune trên chúng làm tăng điểm trên phần held-out của cùng benchmark nhưng không chuyển sang benchmark gần nghĩa ("shallow generalization").
- **Kết quả "không ảnh hưởng" hiện có còn yếu.** Issue marin báo: một lần SFT Qwen3.5-4B, 1B token, cho TB2.1 là 18.7 cả khi có lẫn khi bỏ các biến thể. Đây chỉ là một model nhỏ, đo bằng điểm gộp. Điểm gộp có thể che mất hiệu ứng trên đúng các task bị nhiễm.
- **Tiến hóa dẫn dắt bởi learner là một rủi ro riêng.** Ở RTE, task con được chọn theo chỗ learner thất bại. Nếu thất bại của learner tập trung vào những skill mà Terminal-Bench kiểm tra, vòng lặp có thể kéo task con lại gần tập test qua từng vòng, kể cả khi seed ban đầu sạch. *(Đã sửa vòng 2.)* Bản trước ghi "chưa bài nào đo điều này theo độ sâu phả hệ". Ghi như vậy là sai một phần. RST (2608.05466, Table 2) đã đo độ tương đồng giữa task và benchmark theo vòng R1, R5, R10, R15: 0/89 task TB2 có trùng 13-token, Max 5-gram Jaccard < 0.009, và unigram JSD tăng dần qua các vòng. RST kết luận phân phối task "increasingly distinct" so với benchmark. Tuy vậy, đây chỉ là đo **theo chữ**, và luật chọn seed của RST là chọn có giới hạn đa dạng (§4.1), không chọn theo thất bại của learner. Chưa thấy bài nào đo theo phả hệ ở **mức biến thể**, tức không dựa vào chữ.

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1 (bộ phát hiện).** Trên tập biến thể cài cắm có nhãn, recall/precision của (a) n-gram, (b) shingle cộng cấu trúc theo kiểu CalibForge, (c) embedding semantic duplicate, (d) LLM fingerprint judge, (e) fingerprint artifact của ta khác nhau thế nào?
   - *H1:* các biến thể sinh bằng state grafting hoặc skill grafting (đổi văn bản, giữ cấu trúc môi trường và verifier) qua mặt được (a)–(b). Fingerprint artifact bắt được nhiều hơn, với chi phí thấp hơn LLM judge.
2. **RQ2 (mức độ phổ biến).** Trong các corpus task terminal công khai, bao nhiêu phần trăm task là biến thể của task TB2.1 theo bộ phát hiện đã hiệu chỉnh?
3. **RQ3 (trôi theo phả hệ).** Với các pipeline đệ quy (RST 2608.05466, và RTE nếu dữ liệu được công bố hoặc ta tái hiện được), độ tương đồng lớn nhất giữa task con và tập test có tăng theo độ sâu thế hệ không? Có khác nhau giữa việc chọn theo thất bại của learner và việc chọn ngẫu nhiên không?
   - *H3:* chọn theo learner làm độ tương đồng tăng nhanh hơn chọn ngẫu nhiên. Đây là giả thuyết, chưa có số liệu.
4. **RQ4 (ảnh hưởng).** Train một model nhỏ trên corpus có và không có các task bị gắn cờ. Pass rate thay đổi thế nào trên (i) đúng các task TB2.1 bị nhiễm, (ii) các task TB2.1 sạch, (iii) một benchmark terminal khác? Mẫu "tăng ở (i), không tăng ở (iii)" là dấu hiệu shallow generalization.

## Công trình gần nhất và khác biệt
Tra ngày 2026-12-22. Phạm vi: WebSearch (standard và extended) với các truy vấn về contamination của Terminal-Bench và SWE-bench, semantic duplicate, decontamination cho task terminal tổng hợp, fingerprint môi trường. ID arXiv đã kiểm qua arXiv API.

| Công trình | Đã làm | Ta thêm |
|---|---|---|
| CalibForge (2608.06352) và [marin issue #10832](https://github.com/marin-community/marin/issues/10832) | Decontamination bằng n-gram, shingle và cấu trúc (Phụ lục D). Audit cộng đồng bằng LLM fingerprint judge tìm ra 404/5,431 biến thể, n-gram chỉ bắt được 32. Một lần SFT 4B không thấy điểm gộp thay đổi. | Dùng 405 task bị gỡ làm **nhãn thật** để hiệu chỉnh bộ phát hiện. Mở rộng sang nhiều corpus, thêm chiều phả hệ, đo ảnh hưởng theo từng task và nhiều cỡ model. |
| TMax (2606.23321) | Kiểm tra overlap bằng cửa sổ 13-gram (stride 1) trên mô tả task với TB2.0 và TB-Lite (App. C.5, Table 11). TMax 0% với cả hai; chỉ TerminalTraj có overlap khác 0: 0.2% trên TB-Lite, 0.5% trên TB2. TMax **không** chạy với TB2.1 vì coi 2.1 là bản sửa của 2.0 (đã đối chiếu PDF ngày 2026-12-22). | Cho thấy (nếu H1 đúng) rằng n-gram đánh giá thấp mức nhiễm. Chạy lại trên cùng các corpus bằng bộ phát hiện có cấu trúc. |
| On Data Engineering for Terminal (2602.21193) | Lọc prompt có 14-gram trùng với TB2.0. | Như trên. |
| Soft Contamination (2602.12413) | Semantic duplicate bằng embedding trên corpus Olmo 3. Fine-tune có kiểm soát cho thấy shallow generalization trên bài toán code và toán. | Chuyển sang task **agentic có môi trường**, nơi phần "trùng" nằm ở môi trường và verifier chứ không chỉ ở văn bản. |
| SWE-Bench Illusion (2506.12286), SWE-rebench (2505.20411) | Probe ghi nhớ (đoán file lỗi khi không có repo). Benchmark lấy task mới liên tục để tránh nhiễm. | Ta không dựng benchmark mới quy mô lớn, mà làm công cụ audit cho **dữ liệu train tổng hợp**, kèm một bộ held-out nhỏ. |
| Hierarchical contamination detection (2511.17602) | Phát hiện nhiều tầng (token, embedding, paraphrase) cho dữ liệu tổng hợp dạng văn bản. | Thêm tầng artifact thực thi được và tầng phả hệ. |
| Terminal-Bench (2601.11868), Benchmarks as Software (2611.08417) | Bài Terminal-Bench nói canary string chỉ là "symbolic safeguard" vì repo công khai. Benchmarks as Software sửa khoảng 30% số task, ra bản TB2.1. | Lượng hóa rủi ro mà các tác giả đã nêu nhưng chưa đo. |

Nhận định novelty, tra ngày 2026-12-22 (bản seed, **đã sửa ở vòng 1**): ý (1) "fingerprint theo artifact" phần lớn đã có trong `calibforge-decontam` (tín hiệu "shingle and file overlap", "rare identifiers", fingerprint embedding). Nhận định cũ "issue marin chỉ xét một corpus và chỉ dùng LLM judge" là **sai**: công cụ dùng 6 tín hiệu truy hồi rồi mới tới LLM judge, và nhận mọi thư mục task định dạng Harbor. Ý (2) "đo theo độ sâu thế hệ" **đã sửa vòng 2**: RST (2608.05466, Table 2) đã đo theo chữ qua 15 vòng. Phần còn mới là đo ở mức biến thể và so các luật chọn parent với nhau. Xem mục kiểm tra novelty vòng 1 và vòng 2.

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:**
  - Tập test: 89 task của Terminal-Bench 2.1 (công khai, gồm Dockerfile, instruction, test, lời giải mẫu).
  - Nhãn thật yếu: danh sách 405 task bị gỡ khỏi CalibForge (nhãn dương), và một mẫu ngẫu nhiên trong 5,026 task còn lại, cho người gán nhãn lại (nhãn âm, có thể nhiễu).
  - Tập biến thể cài cắm: với khoảng 30 task TB2.1, sinh biến thể có kiểm soát theo 4 kiểu: paraphrase instruction, đổi tên/đường dẫn, skill grafting, state grafting. Phải sinh bằng model mở theo đúng prompt kiểu RTE để giống phân phối thật. Thêm một tập âm gồm các task cùng thể loại nhưng khác lựa chọn đặc trưng.
  - Corpus cần audit: CalibForge (bản gốc nếu còn, và bản v3), dữ liệu TMax, RST (2608.05466) nếu có công bố, CLI-Universe (2606.22883), dữ liệu của 2602.21193. RTE thì tùy việc dữ liệu có được công bố không (chưa kiểm).
- **Bộ phát hiện:** tầng 1 là n-gram/shingle (baseline). Tầng 2 là fingerprint artifact: tập output path, cây file ban đầu đã chuẩn hóa, package và binary cài trong Dockerfile, đích của assertion (file hay giá trị mà verifier kiểm), và tập lệnh dùng trong lời giải mẫu. Gộp bằng Jaccard có trọng số hoặc một classifier nhỏ. Tầng 3 là LLM fingerprint judge (model mở khoảng 27–32B qua vLLM), chỉ chạy trên các cặp tầng 2 gắn cờ, để giảm chi phí.
- **Phả hệ (RQ3):** tái hiện 2–3 vòng tiến hóa kiểu RST/RTE bằng model mở, từ các seed đã lọc sạch. So hai chế độ: chọn theo thất bại của learner và chọn ngẫu nhiên. Đo độ tương đồng lớn nhất với TB2.1 theo từng thế hệ.
- **Ảnh hưởng (RQ4):** SFT Qwen3.5-4B (và 9B nếu đủ tài nguyên) trên CalibForge bản gốc so với bản đã lọc, cùng số token. TMin (2612.04874, abstract) cho thấy post-training model 4B làm được trên 4 GPU 48 GB, nên trong ngân sách ≤8 GPU.
- **Metric:** recall, precision, AUROC của bộ phát hiện trên nhãn cài cắm và nhãn CalibForge. Tỷ lệ task bị gắn cờ trong từng corpus. Δ pass@1 theo từng task trên ba nhóm: nhiễm, sạch, benchmark khác (ví dụ Terminal-Bench-Science 2612.11203, hoặc một bộ held-out nhỏ do nhóm tự viết sau ngày cutoff).
- **Baseline:** 13-gram (TMax), 14-gram (2602.21193), pipeline Phụ lục D của CalibForge, embedding semantic duplicate (2602.12413), LLM judge kiểu marin không có tầng lọc trước.

## Rủi ro, chi phí, đạo đức
- **Nhãn thật nhiễu.** 405 task là kết quả của LLM judge, chưa được người kiểm đầy đủ. Cần người gán lại một mẫu, và báo inter-annotator agreement.
- **Có thể không có hiệu ứng.** RQ4 có thể ra kết quả âm như issue marin. Đó vẫn là phát hiện có giá trị nếu có phân tích theo từng task và nhiều cỡ model, nhưng cần đăng ký trước metric chính để tránh p-hacking.
- **Phụ thuộc vào việc công bố dữ liệu.** RTE và RST có thể không công bố task. Khi đó RQ3 chỉ dựa trên phần tái hiện, nên phải nói rõ giới hạn này.
- **Chi phí.** Chủ yếu là CPU (dựng Docker để trích artifact) và inference cho LLM judge. SFT 4B vài lần là trong khả năng.
- **Đạo đức.** Chỉ dùng dữ liệu công khai. Báo cáo theo kiểu responsible disclosure: gửi danh sách task bị gắn cờ cho tác giả corpus trước khi công bố. Không công bố lại nội dung task test ngoài những gì đã công khai.

## Bước tiếp theo
- [ ] Đọc toàn văn RTE (2612.10994): mục dữ liệu seed, xem có công bố task và verifier không, xem nguồn TerminalWorld và Terminal-Lego có liên quan đến repo Terminal-Bench không.
- [ ] Tải danh sách 405 task đã gỡ của CalibForge và bản decontaminated (link trong marin issue #10832). Kiểm license. *(Vòng 2: cả hai dataset trên HF đều ghi cc-by-4.0. Bản `main` hiện tại của `AweAI-Team/CalibForge` chỉ còn 5,026 task, vì commit `7d6fec0aa7` ngày 2026-11-02 đã gỡ 405 task. Muốn có bản gốc 5,431 task phải lấy revision trước commit đó.)*
- [ ] Viết trình trích fingerprint artifact cho định dạng task Harbor/Terminal-Bench. Chạy thử trên 89 task TB2.1 và 405 task CalibForge.
- [x] Đối chiếu bảng overlap của TMax (2606.23321) với số liệu gốc: đúng (App. C.5, Table 11), nhưng là TB2.0, không phải TB2.1.
- [ ] Sinh thử 20 biến thể cài cắm, đo recall của n-gram để kiểm tra H1 sớm.

## Kiểm tra novelty vòng 1 (2026-12-22)
Người kiểm: reviewer phản biện (vai "cố giết idea"). Ngày tra: 2026-12-22.

**Truy vấn đã chạy** (WebSearch extended trừ khi ghi khác):
1. `contamination synthetic agent training data Terminal-Bench near-duplicate environment 2026`
2. `decontamination Docker environment verifier fingerprint terminal tasks benchmark overlap`
3. `lineage drift recursive synthetic data generation similarity to benchmark test set across generations`
4. `Terminal-Bench 2.1 variants training data LLM judge contamination audit CalibForge removed 405 tasks`
5. `openreview ICLR 2027 contamination agentic benchmark synthetic environments semantic duplicates`
6. `marin-community marin issue 10832 Terminal-Bench variants decontamination` (standard; không ra, nên đọc thẳng bằng `gh issue view`)
7. `structural similarity contamination Dockerfile test.py solution.sh benchmark leakage agentic tasks embedding environment`
8. `self-evolving task synthesis curriculum drift toward benchmark contamination generations agent "evaluation leakage" learner failures`
9. `synthetic task generator reproduces benchmark tasks memorized teacher leakage agentic environment synthesis audit 2026`
10. GitHub: `gh issue view 10832 -R marin-community/marin`, `gh repo view rdolmedo/calibforge-decontam`.

**Đã đọc toàn văn:** CalibForge v3 (PDF, mục 3.1–3.2 và Phụ lục D), TMax (PDF, §3.1, App. C.2, C.5, Table 10–11), marin issue #10832 (toàn văn và comment), README của `rdolmedo/calibforge-decontam`. Chỉ đọc abstract/snippet: Meta-Task 2607.27929, AutoEnvScaling 2610.14163, agent-task-lint (GitHub), Cross-Context Verification 2603.21454.

### Công trình gần nhất

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| [marin issue #10832](https://github.com/marin-community/marin/issues/10832) (mở 2026-11-01, đã đóng) | 404/5,431 task CalibForge là biến thể của task TB2.1 cụ thể (+1 TB-Lite = 405); quét n-gram/shingle chỉ bắt 32. Định nghĩa "variant" rõ ràng (crux, workaround, instance, lựa chọn đặc trưng, template, starter files; cùng genre không tính). Một số task mang canary GUID. SFT Qwen3.5-4B, 1B token: TB2.1 18.7 so với 18.7. | Chỉ một corpus, chỉ điểm gộp, một cỡ model. Không xét phả hệ hay cơ chế chọn task. |
| [`rdolmedo/calibforge-decontam`](https://github.com/rdolmedo/calibforge-decontam) (README) | **Công cụ tổng quát** cho mọi corpus định dạng Harbor. 6 tín hiệu truy hồi trên CPU (TF-IDF instruction, TF-IDF instruction+tests, rare identifiers, shingle và file overlap, embedding instruction, embedding fingerprint) → LLM fingerprint judge (REUSE/WEAK_REUSE/NO_REUSE, 2–8 mẫu) → model thứ hai cho cặp lưỡng lự. Lặp mở rộng cửa sổ tới khi hội tụ. Audit độc lập: precision cặp khoảng 0.8, recall khoảng 0.9. File chỉ đọc dạng text, không chạy container. | Đây là mối đe dọa lớn nhất: **RQ1 (bộ phát hiện mới) và RQ2 (quét nhiều corpus) gần như là dùng lại công cụ này**. Chỉ còn: tầng artifact *sau khi build/chạy* (công cụ không thực thi), và chuyện so sánh có hệ thống các tầng trên nhãn cài cắm. |
| CalibForge v3 ([2608.06352](https://arxiv.org/abs/2608.06352)), Phụ lục D, §3.1–3.2 | 14-gram, rồi 5-shingle Jaccard (ngưỡng 0.30 instruction, 0.45 verifier/test code; đã kiểm trong PDF, trang HTML hiển thị lỗi), cộng output path, test function, task family. Gỡ 405 task (92 multi-solver, 313 contrastive), còn 5,026. Thừa nhận: "the authoring agent had no explicit instruction to exclude benchmark sources, and our screening missed some variants". Chỉ retrain 35B trên dữ liệu đã lọc: TB2.1 **47.57%** (bản gốc, chỉ có trong text §3.2; *đã sửa vòng 2:* Table G1 ghi đúng con số 47.57 ±0.99 cho 35B, nhưng là trên **TB2.0**. Có thể đây là lỗi chép giữa text và bảng, nên ghi cả hai) so với **46.44 ±1.63%** (bản đã lọc, Table 1). Transfer, ablation, GRPO "predate this change and may be affected by overlap". | Không phân tích theo từng task bị nhiễm. Hai con số là hai lần train khác nhau, không phải ablation có kiểm soát. Cơ chế nhiễm được nêu là *web research của authoring agent*, không phải vòng chọn task. |
| TMax ([2606.23321](https://arxiv.org/abs/2606.23321)), App. C.5, Table 11 | 13-gram trên mô tả task với TB2.0 và TB-Lite. TMax 0%; TerminalTraj 0.2% (TB-Lite), 0.5% (TB2). Không chạy với TB2.1. | Chỉ lexical; đúng loại kiểm tra mà issue marin cho thấy bỏ sót phần lớn biến thể. |
| Meta-Task 2607.27929, AutoEnvScaling 2610.14163 (snippet) | n-gram (3/5/8), TF-IDF, khớp technical entity; AutoEnvScaling tự nhận 13-gram không loại được bản paraphrase. | Như trên, lexical. |
| Cross-Context Verification 2603.21454 (snippet) | Độ tương đồng AST (tree edit distance) cho lời giải. | Không phải task môi trường; ý tưởng "so cấu trúc" đã có ở mức code. |
| Các bài recursive degradation (2609.34257, 2606.31991; snippet) | Đo trôi qua thế hệ khi train đệ quy trên dữ liệu tự sinh. | Đo collapse, không đo độ gần với tập test, không có vòng chọn theo learner. |

Không tìm thấy bài nào đo (a) độ gần với tập test theo độ sâu phả hệ của pipeline tổng hợp đệ quy *(đã sửa vòng 2: sai một phần. RST 2608.05466 Table 2 đã đo theo chữ, gồm 13-token, 5-gram Jaccard và unigram JSD, ở R1/R5/R10/R15. Chỉ còn đúng khi nói về đo ở mức biến thể)*, hay (b) việc luật chọn parent theo thất bại của learner có làm giàu task bị nhiễm hay không. Không thấy bài ICLR 2027/OpenReview nào trùng (một lần tra; OpenReview không có search công khai cho submission đang ẩn danh, nên đây là điểm mù).

### Đánh giá
| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 2 (bản gốc) → **3** (bản thu hẹp) | Bộ phát hiện và quét nhiều corpus đã có công cụ công khai làm tốt (P≈0.8, R≈0.9). Còn mới: tương tác giữa luật chọn parent và nhiễm bẩn, lan theo phả hệ, ảnh hưởng theo từng task. |
| Feasibility | **3** | Thí nghiệm "làm giàu" rẻ: chạy learner + solver trên 405 task bị gắn cờ và một mẫu task sạch cùng genre, áp luật B của RTE, đếm tỷ lệ. Phần tái hiện 2–3 thế hệ RTE-style tốn inference (RTE báo 222.0k input token mỗi case, Table 8) nhưng làm được ở vài trăm task với model mở 27–32B trên ≤8 GPU. SFT 4B/9B vài lần là trong khả năng. |
| Impact | **3** | Nếu luật chọn theo learner làm giàu biến thể TB, đó là cảnh báo trực tiếp cho RTE, CalibForge và mọi pipeline "learner-guided". Nếu không, vẫn là kết quả âm có ích nhưng khó đăng ở main track. |
| Scoop risk | **3** | Tác giả công cụ decontam đã quét CalibForge và có thể quét tiếp corpus khác bất kỳ lúc nào (phần RQ2 cũ có rủi ro 4–5). Phần phả hệ/chọn task chưa thấy ai nhắm tới. |

### Kết luận: **THU HẸP**
Bỏ đóng góp "bộ phát hiện mới" làm trọng tâm. Dùng `calibforge-decontam` làm detector chính, nhãn 405 task làm dương tính. Tầng artifact sau build chỉ còn là một ablation nhỏ (có bắt thêm biến thể mà công cụ text bỏ sót không?), không phải claim chính.

**Câu hỏi nghiên cứu sau khi thu hẹp** (thay RQ1–RQ4 ở trên; RQ cũ giữ lại để tham chiếu):
- **RQ1′ (làm giàu do luật chọn, mới).** Trên CalibForge bản gốc, luật parent của RTE (solver pass ≥ 1 lần, learner p̂ < 1/2) chọn task bị gắn cờ với tỷ lệ cao hơn tỷ lệ nền (404/5,431 ≈ 7.4%, phép chia của nhóm) không? So với chọn ngẫu nhiên và chọn theo độ khó thuần (chỉ theo pass rate của solver). Đây là thí nghiệm rẻ nhất, làm trước.
- **RQ2′ (lan theo phả hệ).** Trong bản tái hiện 2–3 thế hệ RTE-style bằng model mở, xuất phát từ seed có trộn một tỷ lệ biết trước task bị gắn cờ: tỷ lệ task con bị detector gắn cờ thay đổi thế nào theo thế hệ, tách theo (a) parent bị nhiễm và parent sạch, (b) skill grafting và state grafting, (c) chọn theo learner và chọn ngẫu nhiên?
- **RQ3′ (ảnh hưởng theo từng task).** SFT 4B và 9B trên CalibForge gốc so với bản đã lọc, cùng ngân sách token. Đo Δ pass theo từng task trên ba nhóm: task TB2.1 có biến thể trong train, task TB2.1 sạch, một benchmark terminal khác. Câu hỏi: con số 18.7 = 18.7 (issue marin) và 47.57 so với 46.44 (CalibForge) có che một hiệu ứng tập trung ở nhóm task bị nhiễm không?
- **RQ4′ (phụ).** Tầng artifact sau build (cây file, binary, đích assertion) có bắt thêm biến thể mà `calibforge-decontam` bỏ sót trên một tập biến thể cài cắm không? Nếu không, ghi rõ là kết quả âm.

**Số liệu đã sửa sau khi đọc toàn văn:** (1) TMax 0.5%/0.2% là với TB2.0/TB-Lite, không phải TB2.1. (2) Nhận định "issue marin chỉ dùng LLM judge, chỉ một corpus" sai ở vế đầu: công cụ có 6 tín hiệu truy hồi. (3) Thêm: CalibForge tự báo 47.57% (bản gốc) và 46.44 ±1.63% (bản lọc) trên TB2.1 cho model 35B. (4) Ngưỡng 0.30/0.45 đã kiểm trong PDF v3, đúng.

## Kiểm tra chéo vòng 2 (2026-12-23)
Người kiểm: reviewer độc lập vòng 2. Không tin sẵn kết quả vòng 1. Mọi nguồn dưới đây đều tự mở lại ngày 2026-12-23: PDF arXiv đọc bằng `pdftotext`, GitHub đọc bằng `gh`, HF đọc bằng HF API.

### Đối chiếu nhận định vòng 1
| Nhận định vòng 1 | Kết quả | Vị trí nguồn |
|---|---|---|
| Issue marin #10832: 404/5,431 task là biến thể TB2.1 (+1 TB-Lite = 405); quét n-gram/shingle chỉ bắt 32; một số task có canary GUID; SFT Qwen3.5-4B 1B token cho 18.7 so với 18.7; issue mở 2026-11-01, đã đóng | **ĐÚNG** | Thân issue (`gh issue view`), tạo 2026-11-01T21:23Z, trạng thái CLOSED. Issue còn ghi: chỉ Snowball v0 từng thấy các task này (229/5,916 episode) |
| `calibforge-decontam`: 6 tín hiệu truy hồi, LLM fingerprint judge (REUSE/WEAK_REUSE/NO_REUSE; 2 mẫu, thêm 6 mẫu nếu có mẫu khác NO_REUSE), model thứ hai cho cặp lưỡng lự, lặp tới khi hội tụ, chỉ đọc file dạng text, P≈0.8, R≈0.9 | **ĐÚNG** | README, mục "How it works" và "The published run". Bổ sung: precision/recall là "independent audit", ở **mức cặp**, README không ghi cỡ mẫu. Lần chạy công bố dùng DeepSeek-V4.1-Flash làm judge (khoảng 21,000 cặp); fingerprint TB2.1 và second opinion do agent Claude Opus viết |
| CalibForge v3 Phụ lục D: 14-gram, 5-shingle Jaccard 0.30/0.45, output path/test function/task family; gỡ 405 task (92 multi-solver + 313 contrastive); câu "our screening missed some variants" | **ĐÚNG** | 2608.06352 Phụ lục D, đoạn "Post-release audit". Phụ lục D cho biết thêm: cơ chế nhiễm là *web research* của authoring agent |
| CalibForge §3.2: TB2.1 47.57% (bản gốc) so với Table 1: 46.44 ±1.63% (bản lọc); transfer, ablation và GRPO "predate this change" | **ĐÚNG, nhưng cần ghi chú** | §3.1 (cuối) và §3.2; Table 1. **Mâu thuẫn:** Table G1 (Historical TB2.0) ghi CalibForge 35B = 47.57 ±0.99 trên **TB2.0**. Hiệu 7.87 điểm trong text khớp với TB2.1 (47.57 − 39.70). Không xác định được con số nào chép sai, nên ghi cả hai |
| TMax App. C.5, Table 11: 13-gram (stride 1) trên mô tả task với TB2.0 và TB-Lite; TMax 0%; TerminalTraj 0.2% (TB-Lite) và 0.5% (TB2); không chạy với TB2.1 | **ĐÚNG** | 2606.23321 App. C.5 và Table 11: "Since Terminal-Bench 2.1 is a modified version of 2.0, we do not run additional decontamination" |
| RTE không có bước decontamination | **ĐÚNG** (trong phạm vi PDF) | 2612.10994: không có từ "contamination", "decontam" hay "overlap" trong toàn văn. Seed lấy từ TerminalWorld (là một **benchmark**), Terminal-Lego và procedural family (§3, dòng "three sources"). PDF không có link công bố task hay code |
| "Chưa bài nào đo độ gần với tập test theo độ sâu phả hệ" | **SAI một phần** (đã sửa ở trên) | RST 2608.05466, Table 2 và đoạn ngay sau: đo R1/R5/R10/R15 với TB2, LHTB, TB Hard. Kết quả: 13-token 0/89, Max J5 < 0.009, JSD tăng |

Tổng kết: 6 nhận định đúng (1 trong số đó có mâu thuẫn số liệu cần ghi chú), 1 nhận định sai một phần.

### Truy vấn mới (WebSearch extended, 2026-12-23)
1. `selection bias toward benchmark variants learner-guided curriculum task synthesis contamination`
2. `contamination propagation recursive data synthesis generations benchmark similarity evolved tasks`
3. `decontamination terminal agent training data Terminal-Bench 2.1 variants LLM judge audit corpora TMax SETA TerminalTraj December 2026`
4. `difficulty filtering pass rate selection enriches contaminated examples benchmark leakage RL data curation 2026`
5. `audit synthetic terminal agent environments LLM judge versus execution agreement ... December 2026 arXiv` (dùng chung với idea 06)
6. Semantic Scholar API: các bài trích dẫn RIVER 2608.22631. Có 6 bài, đã mở 3 bài: TraceGym 2612.23755, ArtRL 2612.21970, Environment Evolution 2609.04128. Tra người trích dẫn CalibForge và RTE bị lỗi 429 (rate limit), nên đây là **điểm mù**.

### Mối đe dọa mới
| Công trình | Đã làm | Mức đe dọa với claim đã thu hẹp |
|---|---|---|
| RST [2608.05466](https://arxiv.org/abs/2608.05466), Table 2 (đọc PDF) | Audit nhiễm bẩn **theo vòng** của pipeline đệ quy: 15 vòng, 37,484 task. Chỉ dùng chữ. Kết luận phân phối task trôi *xa* benchmark. Seed pool chọn theo giới hạn đa dạng (§4.1) | **Cao với RQ2′ dạng cũ.** Phải định vị lại: ta kiểm xem kết luận "trôi xa" của RST theo chữ có còn đúng khi đo ở mức biến thể không. Đây là một phản ví dụ cụ thể có thể kiểm, nếu RST công bố task (chưa kiểm) |
| Tracing the Roots [2604.10480](https://arxiv.org/abs/2604.10480) (abstract) | Dựng đồ thị phả hệ **giữa các dataset** post-training, cho thấy "propagation of benchmark contamination along lineage paths". Chỉ dùng exact match | **Thấp–vừa.** Cụm "lan theo phả hệ" đã có ở mức dataset. Ta làm ở mức task–thế hệ, có luật chọn parent. Phải trích bài này |
| TraceGym [2612.23755](https://arxiv.org/abs/2612.23755) (abstract, §4.2) | Chẩn đoán thất bại của Qwen3.6-27B **trên chính TB2.1**, chép "failure contract" sang task TMax-15K (khác pool với benchmark), rồi đánh giá lại trên TB2.1 (48.8% → 56.2%) | **Không scoop, nhưng là bằng chứng động lực mạnh.** Pipeline dẫn dắt bởi thất bại trên tập test đang được công bố. Đây đúng là kênh rò rỉ mà RQ1′/RQ2′ muốn đo (lần này rò qua *cơ chế lỗi*, không rò qua nội dung task) |
| ArtRL [2612.21970](https://arxiv.org/abs/2612.21970) (abstract, App. D) | Viết lại task online theo rollout của policy. Decontam bằng 13-gram (loại 15/1,250 task) cộng audit tĩnh bằng LLM | Không scoop. Thêm một pipeline "learner-guided" chỉ decontam theo chữ, có thể đưa vào danh sách audit |
| `calibforge-decontam` (đã có ở vòng 1) | Công cụ dùng được cho mọi corpus Harbor | Vẫn là đe dọa lớn nhất với RQ2 cũ (quét nhiều corpus) |

Không tìm thấy bài nào đo việc luật chọn parent theo thất bại của learner có **làm giàu** task là biến thể của benchmark hay không (RQ1′). Truy vấn 1 và 4 đều không ra kết quả trực tiếp. Hai điểm mù: OpenReview đang ẩn danh, và danh sách bài trích dẫn RTE/CalibForge chưa tra được.

### Lưu ý thiết kế mới (từ việc đọc nguồn)
- **Chiều của H1′ chưa rõ.** Các task CalibForge đã qua bước hiệu chỉnh bằng solver. Nếu learner từng thấy TB2.1, task biến thể sẽ *dễ hơn* với learner, và luật p̂ < 1/2 sẽ *loại bớt* chúng (đi ngược với "làm giàu"). Phải đăng ký trước giả thuyết theo hai phía, và tách hai trường hợp: learner đã thấy TB2.1 và learner chưa thấy.
- Bản 5,431 task gốc chỉ còn trong lịch sử commit HF (xem Bước tiếp theo). Release CalibForge **không có thư mục `solution/`** (HF API: 5,026 Dockerfile, 5,026 instruction.md, 0 file `solve.sh`). Không ảnh hưởng RQ1′, nhưng tầng artifact "sau khi chạy lời giải mẫu" ở RQ4′ phải dùng trajectory của solver thay cho lời giải mẫu.

### Kết luận vòng 2: **THU HẸP THÊM**
- **Claim cuối (một câu):** Trên corpus task terminal công khai có nhãn biến thể (405 task CalibForge) và trên pipeline đệ quy, ta đo bằng detector ở mức biến thể (`calibforge-decontam`) xem (i) luật chọn parent theo thất bại của learner kiểu RTE có làm tăng hay giảm tỷ lệ task là biến thể TB2.1 so với chọn ngẫu nhiên và chọn theo độ khó thuần, và (ii) kết luận "trôi xa benchmark qua các vòng" mà RST rút ra theo chữ có còn đúng khi đo ở mức biến thể không.
- Bỏ khỏi claim chính: RQ4′ (tầng artifact), và RQ3′ (ảnh hưởng theo từng task) chỉ giữ làm phụ.
- **Điểm đóng góp tổng: 2/5** khi đứng riêng. RQ1′ rẻ và mới, nhưng là một phép đo hẹp, dễ ra kết quả âm hoặc chưa rõ chiều. RQ2′ phụ thuộc vào việc RST/RTE có công bố task không (chưa kiểm) hoặc vào bản tái hiện.
- **Venue thực tế:** workshop (ví dụ workshop về data contamination hay đánh giá agent ở ACL/NeurIPS). Nếu đứng riêng, khó lên Findings.
- **Gộp với 06:** **Nên gộp**, thành một bài "audit tính hợp lệ của pipeline tổng hợp task terminal dẫn dắt bởi learner" với ba trục: nhiễm bẩn theo luật chọn (05), verifier và skill necessity (06), và auditor tĩnh so với nhãn thực thi (06). Hai idea dùng chung hạ tầng: corpus Harbor, runner container, bản tái hiện RTE-style. Trong bài gộp, 05 là một mục (RQ1′ cùng một phần RQ2′), không phải bài riêng.
- Status: giữ `scoping`.

**Đã đọc ở vòng 2:** marin issue #10832 (toàn văn, cùng comment), README `rdolmedo/calibforge-decontam`, HF `ricdomolm/CalibForge-decontaminated` và `AweAI-Team/CalibForge` (metadata, commit, discussion #3), PDF 2608.06352 (§3.1–3.2, Table 1, Phụ lục D, Table G1), 2606.23321 (App. C.5, Table 11), 2612.10994 (§3, Table 7–9), 2608.05466 (Table 2, §4.1), 2612.23755 (abstract, §4.2), 2612.21970 (abstract, App. D), 2604.10480 (abstract).
