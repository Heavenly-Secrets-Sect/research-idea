---
title: "Chủ đề: Foundation model y tế và (V)LLM y khoa"
type: topic
topic: medical-ai/medical-foundation-models
status: active
owner:
date: 2026-12-23
---

# Foundation model y tế và (V)LLM y khoa

- **Medical foundation model:** mô hình lớn huấn luyện trên dữ liệu y tế quy mô lớn, thường bằng *self-supervised learning* (học tự giám sát, không cần nhãn), rồi dùng lại cho nhiều tác vụ chỉ với ít nhãn. Có ba nhóm: (1) encoder ảnh theo chuyên khoa, ví dụ võng mạc (RETFound) hay giải phẫu bệnh (*computational pathology*: UNI, Virchow, Prov-GigaPath); (2) mô hình ảnh–văn bản kiểu CLIP (BiomedCLIP, CONCH); (3) mô hình *promptable segmentation* (phân đoạn theo gợi ý điểm hoặc hộp) như MedSAM.
- **Medical LLM và medical VLM:** LLM trả lời câu hỏi y khoa (Med-PaLM, Med-PaLM 2) và VLM đọc ảnh y tế rồi hội thoại hoặc viết báo cáo (LLaVA-Med, MedGemma). *WSI* (whole-slide image) là ảnh tiêu bản số hóa có kích thước hàng tỉ pixel, nên mô hình pathology thường mã hóa theo *tile* (mảnh nhỏ) rồi gộp lên mức slide.
- **Đánh giá:** MedQA (câu hỏi kiểu USMLE, kỳ thi cấp phép hành nghề ở Mỹ) gần *bão hòa* (saturated): mô hình đạt điểm rất cao nhưng điều đó không dự báo được hiệu quả khi dùng thật. Hướng mới: benchmark theo tác vụ lâm sàng (MedHELM), rubric do bác sĩ viết (HealthBench), mô phỏng quy trình ra quyết định trên bệnh án thật, và thử nghiệm với người dùng thật.
- **Rủi ro:** *hallucination* (sinh nội dung nghe hợp lý nhưng sai, như mô tả tổn thương không có trên ảnh), thiên lệch theo bệnh viện hoặc máy scan (*domain shift*), và an toàn khi người dân tự dùng để hỏi bệnh.

**Phạm vi:** chủ đề này xét foundation model và (V)LLM **dành riêng cho y tế** cùng cách đánh giá chúng. Phương pháp phát hiện hallucination chung cho LLM thuộc [hallucination-detection](../../llm-factuality/hallucination-detection/README.md); hallucination của LVLM tổng quát thuộc [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md). SAM bản gốc và open-vocabulary segmentation cho ảnh tự nhiên thuộc [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md). Ở đây không đưa ra khuyến cáo lâm sàng; mọi số liệu là số tác giả tự báo cáo.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs, OpenAlex và Crossref để xác minh venue và DOI, ACL Anthology qua kết quả tìm kiếm). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi trong ngoặc đã đối chiếu với trường comment hoặc journal_ref của arXiv, hoặc với bản ghi OpenAlex/Crossref, trừ khi ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Medical LLM | [Med-PaLM, arXiv 2212.13138](https://arxiv.org/abs/2212.13138) (Nature 2023, DOI 10.1038/s41586-023-06291-2) | Benchmark MultiMedQA (6 tập QA có sẵn và HealthSearchQA mới) cùng khung đánh giá của người trên nhiều trục (đúng, hại, thiên lệch). Theo abstract của Med-PaLM 2, Med-PaLM là mô hình đầu tiên vượt ngưỡng "đậu" với 67,2% trên MedQA |
| Medical LLM | [Med-PaLM 2, arXiv 2305.09617](https://arxiv.org/abs/2305.09617) (Nature Medicine 2025, DOI 10.1038/s41591-024-03423-7) | Cải thiện so với Med-PaLM bằng LLM nền tốt hơn, fine-tune y khoa và chiến lược prompting mới; so câu trả lời với bác sĩ theo nhiều trục |
| Medical VLM | [LLaVA-Med, arXiv 2306.00890](https://arxiv.org/abs/2306.00890) (NeurIPS 2023) | Huấn luyện trợ lý hội thoại ảnh y sinh rẻ (trong một ngày) từ cặp hình–chú thích của PubMed Central, dùng GPT-4 sinh dữ liệu instruction-following theo curriculum |
| Medical VLM | [MedGemma, arXiv 2507.05201](https://arxiv.org/abs/2507.05201) (Nature Medicine 2026, theo journal_ref arXiv) | Họ mô hình y tế dựa trên Gemma 3 4B và 27B; vượt rõ mô hình sinh cùng cỡ và tiến gần mô hình chuyên tác vụ |
| Ảnh–văn bản | [BiomedCLIP, arXiv 2303.00915](https://arxiv.org/abs/2303.00915) (NEJM AI 2025) | PMC-15M: 15 triệu cặp ảnh–văn bản y sinh từ 4,4 triệu bài báo, lớn hơn MIMIC-CXR hai bậc. Huấn luyện CLIP y sinh trên đó |
| Võng mạc | [RETFound](https://doi.org/10.1038/s41586-023-06555-x) (Nature 2023, không thấy bản arXiv) | Foundation model cho phát hiện bệnh tổng quát từ ảnh võng mạc (theo tiêu đề). Chỉ xác minh tiêu đề và venue qua Crossref, chưa đọc abstract |
| Pathology | [UNI, arXiv 2308.15474](https://arxiv.org/abs/2308.15474) (Nature Medicine 2024) | Encoder tự giám sát đa dụng cho computational pathology, đánh giá trên nhiều loại mô và nhiều tác vụ |
| Pathology | [CONCH, arXiv 2307.12914](https://arxiv.org/abs/2307.12914) (Nature Medicine 2024) | Mô hình ảnh–văn bản cho pathology, học tương phản từ chú thích hình mô bệnh học; dùng được zero-shot |
| Pathology | [Virchow, arXiv 2309.07778](https://arxiv.org/abs/2309.07778) (Nature Medicine 2024) | ViT 632 triệu tham số, DINOv2, huấn luyện trên 1,5 triệu WSI nhuộm H&E; nhắm phát hiện cả ung thư hiếm |
| Pathology | [Prov-GigaPath](https://doi.org/10.1038/s41586-024-07441-w) (Nature 2024, không thấy bản arXiv) | Foundation model mức toàn slide từ dữ liệu thực tế. Chỉ xác minh tiêu đề và venue qua Crossref, chưa đọc abstract |
| Pathology | [TITAN, arXiv 2411.19666](https://arxiv.org/abs/2411.19666) (Nature Medicine 2025, theo OpenAlex) | Foundation model mức slide, đa phương thức: 335.645 WSI, căn chỉnh với báo cáo giải phẫu bệnh và 423.122 chú thích tổng hợp |
| Pathology, độ bền | [Scanner-induced shifts, arXiv 2601.04163](https://arxiv.org/abs/2601.04163) (arXiv 2026, chưa thấy venue) | 14 pathology FM, 384 WSI ung thư vú scan trên 5 máy. Theo kết quả tìm kiếm: AUC gần như giữ nguyên nhưng embedding và calibration đổi theo máy scan; độ bền không đi theo quy mô dữ liệu hay cỡ mô hình |
| Segmentation | [MedSAM, arXiv 2304.12306](https://arxiv.org/abs/2304.12306) (Nature Communications 2024) | Phân đoạn y tế phổ quát từ 1.570.263 cặp ảnh–mask, 10 modality, hơn 30 loại ung thư; 86 tác vụ kiểm định trong và 60 tác vụ ngoài |
| Đánh giá lâm sàng | [Hager et al.](https://doi.org/10.1038/s41591-024-03097-1) (Nature Medicine 2024, không thấy bản arXiv; có bản medRxiv) | Đánh giá giới hạn của LLM trong ra quyết định lâm sàng. Chỉ xác minh tiêu đề và venue qua Crossref, chưa đọc abstract |
| Đánh giá lâm sàng | [Bean et al., arXiv 2504.18919](https://arxiv.org/abs/2504.18919) (Nature Medicine 2026, DOI 10.1038/s41591-025-04074-y; bản tạp chí đổi tên thành "Reliability of LLMs as medical assistants for the general public") | 1.298 người tham gia, 10 tình huống. LLM tự làm: đúng bệnh 94,9%, đúng hướng xử trí 56,3%. Người dùng có LLM hỗ trợ: dưới 34,5% và dưới 44,2%, không hơn nhóm chứng. Benchmark kiến thức và mô phỏng bệnh nhân không dự báo được lỗi này |
| Đánh giá lâm sàng | [MedHELM, arXiv 2505.23802](https://arxiv.org/abs/2505.23802) (Nature Medicine 2026, theo OpenAlex) | Taxonomy do 29 bác sĩ kiểm định: 5 nhóm, 22 nhóm con, 121 tác vụ; 35 benchmark (17 có sẵn, 18 mới). Theo kết quả tìm kiếm, bản tạp chí ghi 37 benchmark và 9 LLM; hai nguồn khác số, ghi cả hai |
| Đánh giá lâm sàng | [HealthBench, arXiv 2505.08775](https://arxiv.org/abs/2505.08775) (arXiv 2025, chưa thấy venue) | 5.000 hội thoại nhiều lượt, chấm bằng rubric của 262 bác sĩ, 48.562 tiêu chí. (MedHELM mô tả HealthBench là hội thoại một lượt theo kết quả tìm kiếm; mâu thuẫn với abstract HealthBench, ghi cả hai) |
| Đánh giá lâm sàng | [MedXpertQA, arXiv 2501.18362](https://arxiv.org/abs/2501.18362) (ICML 2025) | 4.460 câu hỏi mức chuyên gia, 17 chuyên khoa, 11 hệ cơ quan; có tập văn bản và tập đa phương thức; nhắm tránh bão hòa của MedQA |
| Hallucination | [Med-HALT, arXiv 2307.15343](https://arxiv.org/abs/2307.15343) (CoNLL 2023) | Benchmark hallucination y khoa từ đề thi nhiều nước; hai nhóm test: hallucination do suy luận và do trí nhớ |
| Hallucination | [CARES, arXiv 2406.06007](https://arxiv.org/abs/2406.06007) (NeurIPS 2024 Datasets and Benchmarks) | Đánh giá độ tin cậy Med-LVLM theo 5 trục: trung thực, công bằng, an toàn, riêng tư, độ bền; khoảng 41K cặp QA đóng và mở |
| Hallucination | [HalluCXR, arXiv 2605.20469](https://arxiv.org/abs/2605.20469) (arXiv 2026, chưa thấy venue) | 6 VLM, 856 ảnh MIMIC-CXR, 3 kiểu truy vấn, 15.408 lượt đánh giá; taxonomy 8 loại có mức nguy hiểm lâm sàng. 61,9–82,3% đầu ra có hallucination |
| Tiếng Việt | [ViMedAQA](https://aclanthology.org/2024.acl-srw.31/) (ACL 2024 Student Research Workshop, theo kết quả tìm kiếm, chưa mở trang) | QA y khoa dạng abstractive tiếng Việt, 4 chủ đề (bộ phận cơ thể, bệnh, thuốc, y học); sinh câu hỏi rồi người gán nhãn |
| Tiếng Việt | [VM14K, arXiv 2506.01305](https://arxiv.org/abs/2506.01305) (arXiv 2025, chưa thấy venue) | 14.000 câu trắc nghiệm, 34 chuyên khoa, từ đề thi và bệnh án đã kiểm chứng, có chuyên gia gán nhãn |
| Tiếng Việt | [ViMed-PET, arXiv 2509.24739](https://arxiv.org/abs/2509.24739) (NeurIPS 2025 Datasets and Benchmarks) | 2.757 báo cáo PET/CT toàn thân tiếng Việt kèm ảnh; fine-tune VLM cho sinh báo cáo và VQA |
| Tiếng Việt | [ViX-Ray, arXiv 2603.15513](https://arxiv.org/abs/2603.15513) (arXiv 2026, chưa thấy venue) | 5.400 ảnh X-quang ngực có findings và impression tiếng Việt do bác sĩ một bệnh viện lớn viết. Theo kết quả tìm kiếm, Qwen2.5-VL-7B tốt nhất |
| Tiếng Việt | [En-ViMedNER, arXiv 2608.29890](https://arxiv.org/abs/2608.29890) (EMNLP 2026, theo comment arXiv "to appear") | Corpus NER y sinh song song Anh–Việt gắn nhãn UMLS semantic type: 4.392 cặp abstract PubMed |
| Tiếng Việt | [VietMed, arXiv 2404.05659](https://arxiv.org/abs/2404.05659) (LREC-COLING 2024) | Dữ liệu ASR y khoa tiếng Việt: 16 giờ có nhãn, 1.000 giờ không nhãn y khoa, 1.200 giờ không nhãn tổng quát |

Thống kê: 27 dòng, 22 dòng có venue (trong đó ViMedAQA chỉ theo kết quả tìm kiếm; MedHELM, TITAN theo OpenAlex); 5 dòng arXiv chưa có venue.

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **ViX-Ray, arXiv 2603.15513.** Dữ liệu X-quang ngực tiếng Việt do bác sĩ viết, cỡ vừa (5.400 ảnh), chạy được với VLM 7B. Nền cho MFM1. Cần đọc toàn văn để biết giấy phép và cách tải.
2. **HalluCXR, arXiv 2605.20469.** Taxonomy hallucination 8 loại có mức nguy hiểm, pipeline phát hiện đã đối chiếu với 250 chú thích của người. Dùng làm khung đo cho MFM1.
3. **Bean et al., Nature Medicine 2026 (arXiv 2504.18919).** Kết quả âm rõ: điểm benchmark cao không chuyển thành hiệu quả khi người thật dùng. Khung thiết kế cho MFM3.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions và ARR tháng 10/2026, cùng trang tìm kiếm nâng cao của arXiv (abstract, ngày nộp 2026-10-01 → 2026-12-23); mọi arXiv ID dưới đây đã mở trang abs để đọc abstract và mục Comments. Truy vấn cụ thể ghi ở mục C của [gaps.md](gaps.md). **Các bài này chưa qua bình duyệt, kết quả và trạng thái có thể đổi.** Bài trên OpenReview đang ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract. Không bài nào dưới đây là bằng chứng lâm sàng.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Tiếng Việt, đa phương thức ảnh | [ViMed-Rad / ViMed-Bench, OpenReview L4KwMHm1np](https://openreview.net/forum?id=L4KwMHm1np); bản [arXiv 2612.32104](https://arxiv.org/abs/2612.32104) | **Hai nguồn mâu thuẫn.** OpenReview (truy vấn 2026-12-23) ghi venue "ICLR 2027 Conference Submission"; comment arXiv (v1 2026-12-19) ghi "Accepted at the International Conference on Learning Representations (ICLR) 2027". Chưa đối chiếu được quyết định trên OpenReview | 93.781 ca chụp kèm báo cáo tiếng Việt do bác sĩ X-quang viết: 62.148 X-quang, 13.247 CT, 12.010 MRI, 6.376 PET/CT toàn thân; ảnh DICOM gốc từ PACS bệnh viện. Benchmark gồm sinh báo cáo và VQA dựa trên báo cáo. VLM y khoa hiện có giảm hiệu năng nhất quán khi sinh báo cáo bằng tiếng Việt |
| Hallucination, rò rỉ benchmark | [SAFER (When Text Beats Vision), OpenReview olbdGYAplT](https://openreview.net/forum?id=olbdGYAplT) | ICLR 2027 submission, đang review | Benchmark phát hiện hallucination 8.294 cặp X-quang ngực và báo cáo (OpenI, MIMIC-CXR): bộ phân loại chỉ đọc văn bản đạt AUROC 0,918, hơn mọi VLM (tốt nhất MedGemma-27B 0,707). Rò rỉ chủ yếu do bộ từ thay thế đóng 50 từ dùng khi chèn lỗi |
| Hallucination, giao thức công bằng | [Fair Protocol Reveals Collapse of Medical Hallucination Detectors, OpenReview zeryzsUbdR](https://openreview.net/forum?id=zeryzsUbdR) | ICLR 2027 submission, đang review | Khi khớp độ dài và loại câu trả lời, chia theo ảnh và kiểm soát rò rỉ ngôn ngữ, mọi detector hallucination cho med VQA trước đó về gần ngẫu nhiên (AUROC 0,47–0,57); LLaVA-LoRA đạt 0,885 trên VQA-RAD |
| Hallucination mức cụm từ | [CLEAR (Visually Irrelevant Hallucinations), arXiv 2610.38389](https://arxiv.org/abs/2610.38389) | arXiv 2026-10, chưa thấy venue | Tách câu trả lời thành cụm lâm sàng, grounding từng cụm vào vùng ảnh rồi nhiễu cục bộ vùng đó (can thiệp phản thực tế) để ước lượng rủi ro hallucination; MIMIC-CXR AUPRC từ 85,10% lên 90,23% |
| Hallucination, sửa trong lúc sinh | [Correct Before It Drifts, OpenReview g8ODF0GTa0](https://openreview.net/forum?id=g8ODF0GTa0) | ICLR 2027 submission, đang review | Khi báo cáo đã chứa một câu sai, câu đó thành ngữ cảnh cho các câu sau ("partial-report drift"). Kiểm từng khẳng định mới với ảnh và sửa sớm; giảm lỗi lâm sàng trên MIMIC-CXR và IU-Xray, không cập nhật tham số mô hình sinh |
| Kiểm toán thích nghi FM | [Performance Without Evidence, OpenReview pnWcegvgL8](https://openreview.net/forum?id=pnWcegvgL8) | ICLR 2027 submission, đang review | AUC tăng khi thích nghi ít nhãn không chứng minh mô hình học tổn thương. Che tổn thương so với vùng đối chứng cùng hình dạng, kèm placebo không có tổn thương: adapter không khác null trong 44/48 ô thử |
| Hợp tác với bác sĩ | [MedCOBE, OpenReview OPyh9q0cnB](https://openreview.net/forum?id=OPyh9q0cnB) | ICLR 2027 submission, đang review | 20 LLM giảm mạnh khi tương tác kiểu triển khai, kể cả ca tự giải được. Điểm MedCOBE tương quan với kết quả hợp tác ρ = 0,820, so với 0,409 của độ chính xác tự làm; lỗi chính là chiều theo giả thuyết sai của bác sĩ |
| Mô phỏng bệnh nhân | [PatientLM, OpenReview AxcoO1nZNX](https://openreview.net/forum?id=AxcoO1nZNX) | ICLR 2027 submission, đang review | Bộ mô phỏng bệnh nhân có bộ điều khiển tiết lộ thông tin dần theo kịch bản, để đo trợ lý y khoa khai thác thông tin trong hội thoại nhiều lượt |
| Pathology, máy scan | [Tempering and few-shot calibration of pathology FMs, arXiv 2611.31536](https://arxiv.org/abs/2611.31536) | arXiv 2026-11, chưa thấy venue | Phương pháp fine-tune "tempering" giảm chênh lệch dự đoán giữa máy scan 67,5% (HPV), 69,3% (MSI); đồng thuận phân độ tuyến tiền liệt giữa máy scan từ 42,5% lên 92,7%; so với hiệu chỉnh đặc trưng hậu kỳ tại chỗ |
| Pathology, máy scan | [Same Glass, Different Risk, arXiv 2612.19138](https://arxiv.org/abs/2612.19138) | arXiv 2026-12, chưa thấy venue | 13 FM: scan lại cùng tiêu bản làm bệnh nhân đổi nhóm nguy cơ (κ tới 0,00) trong khi C-index đổi không quá 0,01. LoRA trên TCGA với biến đổi scanner và nhuộm mô phỏng nâng κ lên 0,74–0,80 cho 3/5 FM |
| Pathology, căn chỉnh embedding | [HiLO, OpenReview 5zn6B7POtZ](https://openreview.net/forum?id=5zn6B7POtZ) | ICLR 2027 submission, đang review | Optimal transport phân cấp có dùng nhãn để chuyển embedding tile của FM từ miền nguồn sang miền đích (miền là máy scan hoặc trung tâm), bộ nhớ tuyến tính; leave-one-domain-out trên AGGC2022, BEETLE |
| Pathology, đóng băng FM | [ROPAL, OpenReview TFsYuNqlg6](https://openreview.net/forum?id=TFsYuNqlg6) | ICLR 2027 submission, đang review | Không cần nhãn mô: nhờ MLLM so độ giống sinh học giữa các tile để tạo ưu tiên khoảng cách chéo miền, rồi fine-tune FM bớt phụ thuộc máy scan và nhuộm; 11 tập, 3 FM |

## Liên hệ với chủ đề khác
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): hallucination vật thể của LVLM tổng quát; HalluCXR là bản y khoa.
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): semantic entropy và probe có thể áp cho trả lời y khoa.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): VM14K và ViMedAQA là benchmark tiếng Việt theo miền; vấn đề contamination ở đó áp dụng cho MFM2.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): HealthBench và MedHELM dùng LLM chấm theo rubric.
- [agent-memory](../../llm-agents/agent-memory/README.md): memory poisoning ở EHR agent (2601.05504).
- [speech-llm](../../speech-audio/speech-llm/README.md): VietMed (ASR y khoa tiếng Việt).
- [llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): En-ViMedNER cho trích xuất thực thể y sinh tiếng Việt.
- [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md): SAM, SAM 2 là nền của MedSAM, MedSAM2.
