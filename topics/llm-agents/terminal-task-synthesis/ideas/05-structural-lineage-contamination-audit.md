---
title: "Kiểm tra nhiễm bẩn theo cấu trúc và theo phả hệ tiến hóa cho corpus task terminal tổng hợp"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: seed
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
Xây một bộ phát hiện **contamination** (nhiễm bẩn: dữ liệu train trùng hoặc gần trùng với tập test) nhiều tầng cho task terminal. Bộ này so sánh cả **artifact thực thi được** (đường dẫn output, cây file, package, các assertion của verifier, tập lệnh của lời giải mẫu), chứ không chỉ chữ của instruction. Ta hiệu chỉnh nó trên một tập biến thể "cài cắm" có nhãn, rồi dùng nó để đo xem quá trình tiến hóa đệ quy (RTE, RST) có trôi dần về phía 89 task của Terminal-Bench 2.1 qua từng thế hệ không. Khác công trình gần nhất ở chỗ: các bài trước chỉ dùng n-gram hoặc shingle trên văn bản, cho từng corpus một, và không theo dõi phả hệ.

## Động lực và gap
- **Gap T4 của seed paper.** RTE (2612.10994) báo Terminal-Bench 2.1 pass@1 tăng từ 42.70 lên 62.64 (abstract) mà không có bước decontamination hay kiểm tra overlap nào với 89 task test. Seed của RTE lấy từ TerminalWorld, Terminal-Lego, các procedural family và kiểu tổng hợp skill như Nemotron-Terminal. Ta chưa biết các nguồn này sạch đến đâu.
- **Kiểm tra theo chữ đã được chứng minh là bỏ sót.** CalibForge (2608.06352, Phụ lục D) dùng 14-gram exact match, rồi 5-shingle Jaccard (ngưỡng 0.30 cho instruction, 0.45 cho verifier/test code), cộng thêm kiểm tra cấu trúc (output path trùng, test function trùng). Dù vậy, một audit cộng đồng sau đó vẫn tìm ra 404 trên 5,431 task là biến thể của các task TB2.1 cụ thể, và lần quét n-gram/shingle chỉ bắt được 32 task trong số đó ([marin issue #10832](https://github.com/marin-community/marin/issues/10832), mở ngày 2026-11-01). Bản v3 của CalibForge đã gỡ 405 task và thừa nhận "our screening missed some variants" (Phụ lục D). Audit trong issue này phải dùng LLM judge so sánh với một "fingerprint" của task test, cộng một model thứ hai để xử lý các cặp còn lưỡng lự.
- **Nhiễm bẩn mềm vẫn làm điểm tăng.** Bài Soft Contamination (2602.12413, abstract) cho thấy semantic duplicate (trùng nội dung nhưng khác chữ) phổ biến trong corpus post-training. Fine-tune trên chúng làm tăng điểm trên phần held-out của cùng benchmark nhưng không chuyển sang benchmark gần nghĩa ("shallow generalization").
- **Kết quả "không ảnh hưởng" hiện có còn yếu.** Issue marin báo: một lần SFT Qwen3.5-4B, 1B token, cho TB2.1 là 18.7 cả khi có lẫn khi bỏ các biến thể. Đây chỉ là một model nhỏ, đo bằng điểm gộp. Điểm gộp có thể che mất hiệu ứng trên đúng các task bị nhiễm.
- **Tiến hóa dẫn dắt bởi learner là một rủi ro riêng.** Ở RTE, task con được chọn theo chỗ learner thất bại. Nếu thất bại của learner tập trung vào những skill mà Terminal-Bench kiểm tra, vòng lặp có thể kéo task con lại gần tập test qua từng vòng, kể cả khi seed ban đầu sạch. Chưa bài nào đo điều này theo độ sâu phả hệ.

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
| TMax (2606.23321) | Kiểm tra overlap bằng cửa sổ 13-gram với TB2.0 và TB-Lite. Theo kết quả tìm kiếm, chỉ TerminalTraj có overlap khác 0 (khoảng 0.5% trên TB2). Chưa đối chiếu với bảng gốc. | Cho thấy (nếu H1 đúng) rằng n-gram đánh giá thấp mức nhiễm. Chạy lại trên cùng các corpus bằng bộ phát hiện có cấu trúc. |
| On Data Engineering for Terminal (2602.21193) | Lọc prompt có 14-gram trùng với TB2.0. | Như trên. |
| Soft Contamination (2602.12413) | Semantic duplicate bằng embedding trên corpus Olmo 3. Fine-tune có kiểm soát cho thấy shallow generalization trên bài toán code và toán. | Chuyển sang task **agentic có môi trường**, nơi phần "trùng" nằm ở môi trường và verifier chứ không chỉ ở văn bản. |
| SWE-Bench Illusion (2506.12286), SWE-rebench (2505.20411) | Probe ghi nhớ (đoán file lỗi khi không có repo). Benchmark lấy task mới liên tục để tránh nhiễm. | Ta không dựng benchmark mới quy mô lớn, mà làm công cụ audit cho **dữ liệu train tổng hợp**, kèm một bộ held-out nhỏ. |
| Hierarchical contamination detection (2511.17602) | Phát hiện nhiều tầng (token, embedding, paraphrase) cho dữ liệu tổng hợp dạng văn bản. | Thêm tầng artifact thực thi được và tầng phả hệ. |
| Terminal-Bench (2601.11868), Benchmarks as Software (2611.08417) | Bài Terminal-Bench nói canary string chỉ là "symbolic safeguard" vì repo công khai. Benchmarks as Software sửa khoảng 30% số task, ra bản TB2.1. | Lượng hóa rủi ro mà các tác giả đã nêu nhưng chưa đo. |

Nhận định novelty, tra ngày 2026-12-22: chưa thấy công trình nào (1) fingerprint task terminal theo artifact môi trường và verifier để phát hiện nhiễm, hoặc (2) đo độ tương đồng với tập test theo độ sâu thế hệ của pipeline tổng hợp đệ quy. Nguồn đã tra liệt kê ở bảng trên. Trong các bài này, issue marin là gần nhất về phương pháp nhưng chỉ xét một corpus và chỉ dùng LLM judge.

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
- [ ] Tải danh sách 405 task đã gỡ của CalibForge và bản decontaminated (link trong marin issue #10832). Kiểm license.
- [ ] Viết trình trích fingerprint artifact cho định dạng task Harbor/Terminal-Bench. Chạy thử trên 89 task TB2.1 và 405 task CalibForge.
- [ ] Đối chiếu bảng overlap của TMax (2606.23321) với số liệu gốc trước khi trích dẫn.
- [ ] Sinh thử 20 biến thể cài cắm, đo recall của n-gram để kiểm tra H1 sớm.
