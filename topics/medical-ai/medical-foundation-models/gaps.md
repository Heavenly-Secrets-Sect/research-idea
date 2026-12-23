---
title: Gap của foundation model y tế và (V)LLM y khoa
type: gap-analysis
topic: medical-ai/medical-foundation-models
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: foundation model y tế và (V)LLM y khoa

**Phạm vi đã tra (2026-12-23):** 9 lần web search: (1) "Vietnamese medical visual question answering dataset OR Vietnamese medical LLM benchmark 2025 2026", (2) "MedQA saturation benchmark LLM clinical real-world evaluation 2026 Nature Medicine OR NEJM AI", (3) "medical vision language model hallucination benchmark 2025 2026 radiology report generation safety arXiv", (4) tên bài "Clinical knowledge in LLMs does not translate to human interactions" Nature Medicine 2026, (5) "MedHELM Nature Medicine 2026 holistic evaluation; HealthBench published journal", (6) "pathology foundation model benchmark robustness site bias scanner 2025 2026 UNI CONCH Virchow comparison Nature", (7) "ViMedAQA Vietnamese medical abstractive question answering dataset ACL 2024", (8) "cross-lingual hallucination medical vision-language model non-English prompt radiology report same image language comparison", (9) "medical multiple-choice benchmark robustness option shuffling perturbation contamination LLM multilingual Vietnamese VMLU medical". Kiểm tra ID, tên, năm, comment và journal_ref của mọi bài arXiv trong README qua arXiv API hoặc trang abs. Venue đối chiếu qua Crossref (DOI của Med-PaLM, Med-PaLM 2, RETFound, Prov-GigaPath, Bean et al., Hager et al.; BiomedCLIP ở NEJM AI; UNI, CONCH, Virchow ở Nature Medicine) và OpenAlex (LLaVA-Med, TITAN, MedHELM, RadFM). Chỉ đọc abstract, chưa đọc toàn văn.

Thấy hoặc đã mở trang abs nhưng không đưa vào bảng chính của README: Med-Gemini 2404.18416 (arXiv), MedTrinity-25M 2408.02900 (ICLR 2025), RadFM 2308.02463 (Nature Communications 2025 theo OpenAlex), BiomedParse 2405.12971 (Nature Methods), PMC-VQA 2305.10415 (chưa xác minh venue), MedSAM2 2504.03600, AgentClinic 2405.07960 (OpenAlex có bản 2026 trên PMC, chưa rõ tạp chí), MedHEval 2503.02157, Medmarks 2605.01417, bài position về construct validity 2503.10694, hospital bias 2508.14779, ScanGen 2507.22092 (workshop MedAGI tại MICCAI 2025, theo comment arXiv), MedBench 2407.10990 (benchmark y khoa tiếng Trung). VietMed-MCQ 2601.03792 (y học cổ truyền Việt Nam) **đã bị tác giả rút** trên arXiv nên không dùng. Bài NeurIPS 2026 "What Does Language Alter Medical Vision-Language Model Decisions Across Domains? A Seven-Language Chest X-Ray Study" và IndoRad-VQA 2606.03693 chỉ thấy qua kết quả tìm kiếm, chưa mở trang. Nghiên cứu BioNLP 2025 về tương quan điểm benchmark và hiệu quả lâm sàng (702 đánh giá, 85 LLM, Spearman ρ = 0,59) cũng chỉ thấy qua kết quả tìm kiếm. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| LLM y khoa đạt điểm cao trên đề thi | Đã lấp, gần bão hòa | Med-PaLM 2212.13138, Med-PaLM 2 2305.09617, MedGemma 2507.05201; MedXpertQA 2501.18362 làm bộ khó hơn |
| Foundation model ảnh theo chuyên khoa | Đã lấp | RETFound (võng mạc), UNI 2308.15474, CONCH 2307.12914, Virchow 2309.07778, Prov-GigaPath, TITAN 2411.19666 (pathology), MedSAM 2304.12306 (segmentation) |
| VLM y sinh tổng quát | Đã lấp | LLaVA-Med 2306.00890, BiomedCLIP 2303.00915, MedGemma |
| Đánh giá theo tác vụ lâm sàng, không chỉ trắc nghiệm | Đã có | MedHELM 2505.23802, HealthBench 2505.08775, Hager et al. (Nature Medicine 2024), Medmarks 2605.01417 |
| Điểm benchmark có chuyển thành hiệu quả với người dùng thật | Đã có, kết quả âm | Bean et al. 2504.18919 (Nature Medicine 2026) |
| Hallucination và độ tin cậy của Med-LVLM | Đã lấp (tiếng Anh) | Med-HALT 2307.15343, CARES 2406.06007, MedHEval 2503.02157, HalluCXR 2605.20469 |
| Độ bền của pathology FM với máy scan, bệnh viện | Đã có, kèm cách sửa | 2601.04163 (14 FM, 5 máy scan), 2508.14779 (adaptor đối kháng), ScanGen 2507.22092 (MICCAI 2025 workshop) |
| VLM y khoa đổi ngôn ngữ prompt thì sao | Mới bắt đầu, đo độ đúng | Nghiên cứu 7 ngôn ngữ X-quang ngực (NeurIPS 2026), IndoRad-VQA 2606.03693; cả hai theo kết quả tìm kiếm |
| Tài nguyên y khoa tiếng Việt | Lấp một phần | VM14K 2506.01305 (trắc nghiệm), ViMedAQA (QA), ViMed-PET 2509.24739 (PET/CT, NeurIPS 2025), ViX-Ray 2603.15513 (X-quang ngực), En-ViMedNER 2608.29890 (NER), VietMed 2404.05659 (ASR) |
| Độ bền của trắc nghiệm y khoa với xáo trộn đáp án | Đã có | MedBench 2407.10990 (tiếng Trung; kết quả xáo trộn vòng theo kết quả tìm kiếm), Medmarks; theo kết quả tìm kiếm, VM14K có đánh giá robustness |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **MFM1** | **Hallucination của VLM y khoa khi đọc ảnh bằng tiếng Việt.** Dùng ảnh ViX-Ray (và nếu được, ViMed-PET) cho VLM mở cỡ 4–8B (MedGemma 4B, Qwen2.5-VL-7B, Lingshu) sinh báo cáo bằng tiếng Việt và tiếng Anh trên cùng ảnh. Gán nhãn hallucination theo taxonomy 8 loại có mức nguy hiểm của HalluCXR, so tỉ lệ và loại hallucination giữa hai ngôn ngữ | HalluCXR, MedHEval, CARES đều dùng dữ liệu tiếng Anh (HalluCXR dùng MIMIC-CXR). ViX-Ray đánh giá chất lượng báo cáo nhưng từ abstract không thấy phân tích hallucination theo loại. Nghiên cứu 7 ngôn ngữ (NeurIPS 2026) và IndoRad-VQA đo độ đúng, không đo hallucination (theo kết quả tìm kiếm); chưa biết 7 ngôn ngữ có gồm tiếng Việt không. Chưa thấy đo hallucination của VLM y khoa theo ngôn ngữ trên cùng ảnh trong các nguồn đã tra (search 2026-12-23, truy vấn (1), (3), (8)). Phải mở bài NeurIPS 2026 trước khi kết luận | chưa viết |
| **MFM2** | **Điểm trắc nghiệm y khoa tiếng Việt có dự báo được tác vụ mở không.** Chạy cùng một tập LLM (3–14B và API) trên VM14K (trắc nghiệm), ViMedAQA (QA mở) và sinh báo cáo trên ViX-Ray; đo tương quan thứ hạng và tìm loại câu hỏi trắc nghiệm nào dự báo tốt hay kém. Kèm kiểm tra contamination (dò mô hình nhớ câu hỏi) cho VM14K | Bài position 2503.10694 đòi kiểm chứng construct validity (benchmark có đo đúng năng lực nó tuyên bố không) và nghiên cứu BioNLP 2025 (theo kết quả tìm kiếm) đo tương quan benchmark với lâm sàng, đều cho tiếng Anh. VM14K là trắc nghiệm; theo kết quả tìm kiếm, VM14K đã đo robustness, nên phần xáo trộn đáp án không còn mới. Chưa thấy nghiên cứu construct validity cho benchmark y khoa tiếng Việt (search 2026-12-23, truy vấn (2), (9)) | chưa viết |
| **MFM3** | **Thử nghiệm nhỏ với người dùng Việt Nam theo thiết kế Bean et al.** Vài tình huống bệnh thường gặp ở Việt Nam, người tham gia có hoặc không có LLM hỗ trợ, đo đúng bệnh và đúng hướng xử trí. So với điểm khi LLM tự làm và với bệnh nhân mô phỏng bằng LLM nói tiếng Việt | Bean et al. thấy LLM tự làm đúng bệnh 94,9% nhưng người dùng có LLM hỗ trợ dưới 34,5%, và mô phỏng bệnh nhân không dự báo được lỗi này; thử nghiệm làm ở Anh với tiếng Anh. Chưa thấy nghiên cứu tương tự với người dùng tiếng Việt trong các nguồn đã tra (search 2026-12-23, truy vấn (1), (4)) | chưa viết |
| **MFM4** | **Sửa calibration của pathology FM theo máy scan mà không fine-tune.** Trên embedding đã trích (frozen) của UNI, CONCH, Virchow, thử chuẩn hóa đặc trưng theo máy scan lúc test và calibration hậu kỳ (temperature scaling theo nhóm), đo trên dữ liệu đa máy scan công khai | 2601.04163 thấy AUC gần như giữ nguyên nhưng calibration và embedding đổi theo máy scan (theo kết quả tìm kiếm). Cách sửa đã có đều cần huấn luyện thêm: adaptor đối kháng (2508.14779), loss tương phản ScanGen (2507.22092). Novelty thấp đến trung bình: chưa tra riêng "test-time calibration pathology scanner" (2026-12-23, truy vấn (6)) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| MFM1 Hallucination theo ngôn ngữ | Cao (cần đọc bài 7 ngôn ngữ NeurIPS 2026) | Thấp đến trung bình: inference VLM 4–8B trên 1 GPU 24GB; tốn nhất là bác sĩ gán nhãn hallucination cho vài trăm báo cáo | **Hướng chính**. Cần hợp tác với bác sĩ X-quang; kiểm tra giấy phép ViX-Ray |
| MFM2 Construct validity cho benchmark tiếng Việt | Trung bình–cao | Thấp: chỉ inference, dữ liệu đã công bố (cần kiểm tra VM14K đã mở chưa) | **Làm trước**: rẻ, ra kết quả nhanh, dùng lại kết quả sinh báo cáo của MFM1 |
| MFM3 Thử nghiệm với người dùng Việt | Cao | Cao: cần phê duyệt đạo đức, tuyển vài trăm người, bác sĩ viết tình huống | Chỉ làm khi có đối tác y khoa; có thể bắt đầu bằng pilot nhỏ |
| MFM4 Calibration pathology theo máy scan | Thấp–trung bình | Thấp: embedding frozen, không huấn luyện FM | Bài phụ hoặc workshop MICCAI; tra novelty trước |
