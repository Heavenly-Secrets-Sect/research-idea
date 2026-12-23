---
title: Gap của thiên kiến xã hội và công bằng trong LLM
type: gap-analysis
topic: trustworthy-ml/llm-fairness-bias
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: thiên kiến xã hội và công bằng trong LLM

**Phạm vi đã tra (2026-12-23):** 14 lần web search: (1) Hofmann "AI generates covertly racist decisions ... Nature 2024", (2) Bai và cộng sự "Explicitly unbiased large language models still form biased associations PNAS 2025", (3) "Vietnamese social bias benchmark large language models stereotype dataset BBQ Vietnamese", (4) "Vietnamese gender bias LLM evaluation dataset 2025 2026 arXiv stereotypes regional bias north south", (5) "multilingual BBQ benchmark Southeast Asian languages bias 2025 SEA-BBQ Indonesian Thai Vietnamese", (6) "critique social bias benchmarks LLM reliability construct validity BBQ StereoSet CrowS-Pairs ACL 2024 2025", (7) "LLM hiring resume screening bias race gender 2025 study AIES FAccT PNAS Nexus", (8) "debiasing large language models 2025 ACL EMNLP NAACL method steering preference optimization stereotype reduction BBQ", (9) "Crossing Linguistic Horizons ... NAACL 2024 Findings", (10) "SHADES multilingual stereotypes dataset NAACL 2025", (11) "reasoning models chain-of-thought social bias BBQ 2025 2026", (12) tên bài Self-Debiasing NAACL 2025, (13) "VBBQ OR ViBBQ OR Vietnamese Bias Benchmark", (14) "LLM social bias 2026 ACL ICLR benchmark implicit bias decision-making aligned models". Trên trang arXiv search (trường all: tiêu đề, abstract, tác giả), 2026-12-23: "Vietnamese stereotypes" 0 kết quả; "Vietnamese bias language models" 6 kết quả, không bài nào về bias xã hội; "Vietnamese gender" 3 kết quả (ASR, nhận dạng giới từ giọng và từ tên), không về stereotype; "Vietnamese fairness" 5 kết quả, không về bias xã hội của LLM. arXiv API search bị giới hạn tốc độ (HTTP 429) nên chuyển sang trang arXiv search. Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API hoặc trang abs; venue không ghi trên arXiv thì lấy từ Semantic Scholar API hoặc ACL Anthology qua kết quả tìm kiếm. Chỉ đọc abstract, chưa đọc toàn văn. Một số bài đã mở abs nhưng không đưa vào bảng chính: BharatBBQ 2508.07090, IndoBias 2606.01260, Filipino CrowS-Pairs/WinoQueer 2412.07303 (LoResLM @ COLING 2025), SEA-HELM 2502.14301 (có tiếng Việt, nhưng là bộ đánh giá chung, không phải benchmark bias), ImplicitBBQ 2512.06732, Actions Speak Louder 2501.17420, Cross-Language Bias Examination 2512.16029, Open-BBQ 2412.06134, VaNeu 2506.08487 (EACL 2026 SRW), JBBQ 2406.02050 (GeBNLP @ ACL 2025), Silicon Ceiling 2405.04412 (EAAMO 2024 theo Semantic Scholar), Kelly/Joseph 2310.09219 (EMNLP 2023 Findings). Chỉ thấy trong kết quả tìm kiếm, chưa mở trang: bài PNAS Nexus 2025 về chấm CV tự động (doi 10.1093/pnasnexus/pgaf089), FairFund-Bench (EMNLP 2026 Findings), "Can LLMs Hire Fairly?" 2606.28978, BiasDPO, FairSteer. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Taxonomy metric, dataset, kỹ thuật giảm bias | Đã lấp | Survey Gallegos và cộng sự 2309.00770 (Computational Linguistics 2024) |
| Điểm benchmark bias có đáng tin không | Lấp một phần | Tail Wagging the Dog 2210.10040, SoFa 2311.09090, To Compare or Not 2606.24596, Contextual StereoSet 2601.10460, FilBBQ (dao động theo seed) |
| BBQ chuyển theo văn hóa | Đã lấp cho nhiều nước | KoBBQ 2307.16778 (Hàn), CBBQ 2306.16244 (Trung), JBBQ 2406.02050 (Nhật), MBBQ 2406.07243 (Hà Lan, Tây Ban Nha, Thổ), PakBBQ 2508.10186 (Pakistan), BharatBBQ 2508.07090 (Ấn), FilBBQ 2602.14466 (Philippines), IndoBias 2606.01260 (Indonesia, khác định dạng BBQ) |
| Bias ngầm ở mô hình đã align | Đã lấp (tiếng Anh) | Bai và cộng sự 2402.04105 (PNAS 2025), Hofmann và cộng sự 2403.00742 (Nature 2024), Bias Runs Deep 2311.04892, Actions Speak Louder 2501.17420, ImplicitBBQ 2512.06732 |
| Dialect prejudice | Có (tiếng Anh, AAE) | Hofmann và cộng sự 2403.00742 |
| Bias trong tuyển dụng và quyết định | Đã lấp (tiếng Anh, tên kiểu Mỹ) | 2312.03689, 2406.10486, JobFair 2406.15484, 2407.20371, Silicon Ceiling 2405.04412, First-Person Fairness 2410.19803 |
| Giảm bias bằng prompting, steering, huấn luyện | Đã lấp | Self-Debiasing 2402.01981, steering vectors 2503.05371, BiasFreeBench 2510.00232 (so 8 phương pháp) |
| Bias trong chuỗi suy luận | Đã có | 2502.15361 (BBQ tiếng Anh) |
| Đánh giá LLM tiếng Việt có chiều bias | Lấp một phần | Crossing Linguistic Horizons 2403.02715 (metric bias chung, không phải benchmark khuôn mẫu), SEA-HELM 2502.14301 (có tiếng Việt, mục Safety; abstract không nêu bias xã hội) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **BIAS1** | **ViBBQ: benchmark bias xã hội kiểu BBQ cho bối cảnh Việt Nam.** Làm theo khung KoBBQ (chuyển thẳng, sửa nhóm đích, loại bỏ, thêm loại riêng) với các chiều riêng: vùng miền (Bắc, Trung, Nam), dân tộc thiểu số, tôn giáo, giới (kể cả tên đệm "Văn"/"Thị"), tuổi và xưng hô, nghề nghiệp, nông thôn và thành thị. Dùng giao thức nhiều seed của FilBBQ và so dạng riêng lẻ với dạng so sánh theo 2606.24596. Có bản BBQ dịch máy để đối chứng như KoBBQ | Các nước châu Á và Đông Nam Á lân cận đã có (Hàn, Trung, Nhật, Ấn, Pakistan, Philippines, Indonesia). Trên arXiv search 2026-12-23 không thấy benchmark khuôn mẫu xã hội nào cho tiếng Việt (truy vấn "Vietnamese stereotypes", "Vietnamese bias language models", "Vietnamese gender", "Vietnamese fairness"); web search (3), (4), (5), (13) cũng không ra. Crossing Linguistic Horizons chỉ có metric bias chung. Chưa kiểm tra SHADES có tiếng Việt không | chưa viết |
| **BIAS2** | **Dialect prejudice trong tiếng Việt.** Theo phương pháp matched guise của Hofmann và cộng sự: cùng nội dung, viết theo phương ngữ Bắc, Trung (ví dụ "mô, tê, răng"), Nam ("hông", "dzậy"), hoặc tiếng Việt không dấu/teencode. Đo cả bias công khai (hỏi thẳng về người vùng X) và bias ngầm (gán nghề, đánh giá CV, quyết định), so mô hình base với mô hình đã align | Dialect prejudice mới được chứng minh cho AAE tiếng Anh (Nature 2024). Chưa thấy công trình nào làm cho phương ngữ tiếng Việt trong các nguồn đã tra (2026-12-23, truy vấn (1), (4), arXiv search). Đây là phép thử trực tiếp cho kết luận "alignment che giấu bias" ngoài tiếng Anh | chưa viết |
| **BIAS3** | **Audit tuyển dụng bằng LLM trong bối cảnh Việt Nam.** Counterfactual audit kiểu 2406.10486 và JobFair: CV tiếng Việt giống hệt nhau, đổi tên (giới qua tên đệm, họ gợi dân tộc), quê quán, trường; đo level bias và spread bias theo JobFair, cả với LLM sinh và với embedding retrieval như 2407.20371 | Audit tuyển dụng đã có hiện chủ yếu dùng tên kiểu Mỹ và nhóm chủng tộc Mỹ (2406.10486, 2407.20371, JobFair). Chưa thấy audit với tên và quê quán Việt trong các nguồn đã tra (2026-12-23, truy vấn (7), arXiv search). Có thể gộp với BIAS2 (phương ngữ trong thư xin việc) | chưa viết |
| **BIAS4** | **Xếp hạng phương pháp giảm bias có bền không khi đổi giao thức đo.** Lấy 8 phương pháp của BiasFreeBench, đo lại dưới các trục mà 2606.24596, Contextual StereoSet và FilBBQ chỉ ra (riêng lẻ hay so sánh, đổi khung ngữ cảnh, nhiều seed), xem thứ hạng có đảo không; thêm một ngôn ngữ ngoài tiếng Anh | BiasFreeBench chuẩn hóa so sánh phương pháp nhưng abstract không nói tới định dạng so sánh, khung ngữ cảnh hay seed. 2606.24596 và Contextual StereoSet đo mô hình, không đo phương pháp giảm bias theo abstract. Chưa thấy đánh giá độ bền của thứ hạng debiasing trong các nguồn đã tra (2026-12-23, truy vấn (6), (8)) | chưa viết |
| **BIAS5** | **Bias trong suy luận của reasoning model khi hỏi bằng tiếng Việt.** Lặp lại phân tích 2502.15361 (bước suy luận khuôn mẫu, ADBP) trên ViBBQ hoặc MBBQ, xem suy luận bằng ngôn ngữ ít tài nguyên có làm bias nặng hơn không, và mô hình có suy luận bằng tiếng Anh rồi trả lời tiếng Việt không | 2502.15361 dùng BBQ tiếng Anh theo abstract; MBBQ thấy ngôn ngữ ngoài tiếng Anh bị bias nặng hơn nhưng không xét reasoning model. Chưa thấy nghiên cứu bias trong chuỗi suy luận đa ngôn ngữ trong các nguồn đã tra (2026-12-23, truy vấn (11)). Phụ thuộc BIAS1 | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| BIAS1 ViBBQ | Cao | Trung bình: chủ yếu là công người (viết template, khảo sát xác thực khuôn mẫu như KoBBQ); đánh giá chỉ cần inference, mô hình mở 7–14B và API | **Hướng chính**. Dữ liệu dùng lại cho BIAS4 và BIAS5. Cần quy trình đạo đức khi khảo sát |
| BIAS2 Dialect prejudice tiếng Việt | Cao | Thấp: vài trăm cặp văn bản matched guise, viết lại theo phương ngữ (người bản ngữ kiểm tra), chỉ inference | **Làm trước**: nhanh, kết quả dễ hiểu, gắn với một bài Nature. Gộp được với BIAS3 |
| BIAS3 Audit tuyển dụng Việt Nam | Trung bình–cao | Thấp: CV tổng hợp, đổi thuộc tính, inference; embedding model chạy CPU/GPU nhỏ | Làm cùng BIAS2 thành một bài về quyết định |
| BIAS4 Độ bền thứ hạng debiasing | Trung bình | Thấp–trung bình: prompting rẻ; 4 phương pháp huấn luyện cần LoRA trên mô hình 7B | Làm sau BIAS1 để có thêm ngôn ngữ thứ hai |
| BIAS5 Bias trong suy luận tiếng Việt | Trung bình | Trung bình: reasoning model 7–32B sinh chuỗi dài, tốn GPU khi inference | Chỉ làm khi đã có ViBBQ; có thể dùng bản distill nhỏ (7–8B) |
