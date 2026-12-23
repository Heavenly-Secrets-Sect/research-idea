---
title: Gap của knowledge editing cho LLM
type: gap-analysis
topic: llm-factuality/knowledge-editing
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: knowledge editing cho LLM

**Phạm vi đã tra (2026-12-23):** 5 lần web search: (1) "knowledge editing Vietnamese OR multilingual low-resource benchmark arXiv 2025 2026", (2) "lifelong sequential model editing collapse 2026 arXiv knowledge editing evaluation", (3) "\"Vietnamese\" knowledge editing large language models", (4) "knowledge editing vs RAG retrieval-based editing comparison benchmark 2025 2026 arXiv", (5) "cross-lingual knowledge editing low-resource languages Southeast Asian Thai Indonesian Vietnamese edit propagation 2025 2026"; thêm một lần tìm tên bài Mirage of Model Editing để lấy venue. Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API hoặc trang abs; venue không có trên arXiv thì tra OpenAlex. Tìm từ khóa trong bản HTML của BMIKE-53 (có tiếng Việt hay không) và ViAdminShift (có chạy ROME, MEMIT, AlphaEdit, WISE hay không: không thấy tên nào; "knowledge editing" chỉ xuất hiện ở phần việc tương lai và tài liệu tham khảo). Chỉ đọc abstract, chưa đọc toàn văn. Một số bài chỉ thấy trong kết quả tìm kiếm, chưa mở trang abs nên không đưa vào bảng chính: SCAN 2603.15226 (có kiểm metadata, chưa có venue), REPAIR 2510.01879, DocTER 2308.09954, "Benchmarking and Rethinking KE" 2505.18690 (có kiểm metadata, chưa thấy venue), X-KDE 2502.14645, "Breaking Boundaries" 2406.11139 (8 ngôn ngữ gồm Hindi, Tamil, Kannada), MKEB/MEMLA 2406.11566, CLICKER (Findings EACL 2026, chỉ thấy trên OpenAlex). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Sửa một hoặc nhiều fact bằng trọng số | Đã lấp | ROME 2202.05262, MEMIT 2210.07229, AlphaEdit 2410.02355, AnyEdit 2502.05628 |
| Sửa qua context hoặc bộ nhớ phụ | Đã lấp | IKE 2305.12740, GRACE 2211.11031, WISE 2405.14768, MeLLo (trong MQuAKE 2305.14795) |
| Ripple effect và câu hỏi nhiều bước | Đã có (chủ yếu tiếng Anh) | MQuAKE 2305.14795, RippleEdits 2307.12976; cross-lingual: CROLIN-MQUAKE 2407.10275, MLaKE 2404.04990 |
| Sửa tuần tự gây quên và sụp | Đã lấp (hiện tượng và cách chữa) | 2401.07453, 2410.18785, RLEdit 2502.05759, StableEdit 2605.11836, NAS 2602.02543 |
| Đánh giá lại trong điều kiện thực tế | Đã có | Mirage/WILD 2502.11177, WikiBigEdit 2503.05683 |
| So editing với RAG | Đã có, kết quả nghiêng về RAG | WikiBigEdit 2503.05683, Revisiting Parameter-Based KE 2606.00570 (ICML 2026) |
| Editing cross-lingual | Lấp một phần | Bi-ZsRE 2309.08952, MLaKE 2404.04990, BMIKE-53 2406.17764 (53 ngôn ngữ, có tiếng Việt, chỉ IKE), CLM-Bench 2601.17397 (gốc văn hóa, chỉ Trung–Anh), survey 2505.14393 |
| Cập nhật kiến thức thật bằng tiếng Việt | Lấp một phần (chỉ probing và RAG) | ViAdminShift 2611.03171 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **KE1** | **Knowledge editing trên cập nhật thật tiếng Việt (ViAdminShift).** Sửa fact "xã/phường X thuộc tỉnh Y" bằng AlphaEdit, MEMIT, WISE, IKE và so với RAG dùng đoạn mới, đánh giá theo giao thức WILD (không teacher forcing). Đo ripple tự nhiên: địa chỉ cũ → tỉnh mới (nhiều bước), địa chỉ không dấu, và câu hỏi có hoặc không có mốc thời gian | ViAdminShift chỉ đo probing và RAG, tự ghi editing là việc tương lai (đã tìm trong bản HTML 2026-12-23). Mọi benchmark ripple và multi-hop đã thấy (MQuAKE, RippleEdits, MLaKE, CROLIN-MQUAKE) dựa trên fact tổng hợp hoặc Wikidata, không có tiếng Việt. Chưa thấy editing trên dữ liệu cập nhật thật tiếng Việt (search 2026-12-23, truy vấn (1), (3), (5)) | chưa viết |
| **KE2** | **Benchmark editing gốc văn hóa Việt, song song Việt–Anh.** Theo cách của CLM-Bench: fact về thực thể Việt (địa danh, nhân vật, tổ chức) viết gốc tiếng Việt rồi căn với tiếng Anh. Đo bản sửa ở tiếng Việt có lan sang tiếng Anh không và ngược lại, cho cả locate-then-edit và IKE | BMIKE-53 có tiếng Việt nhưng gộp từ zsRE, CounterFact, WikiFactDiff (dataset tiếng Anh) và chỉ đánh giá IKE. CLM-Bench chỉ làm Trung–Anh và cho thấy benchmark dịch che lấp hiện tượng misalignment. Survey 2505.14393 nêu độ phủ đánh giá cho ngôn ngữ ít tài nguyên còn mỏng. Chưa thấy benchmark editing gốc tiếng Việt (search 2026-12-23, truy vấn (1), (3), (5)) | chưa viết |
| **KE3** | **Bộ ổn định sửa tuần tự có giữ được khi bản sửa không phải tiếng Anh không.** Chạy chuỗi dài bản sửa tiếng Việt (từ KE1 hoặc KE2) với AlphaEdit, NAS, StableEdit; đo điểm sụp, norm trọng số, và năng lực chung tiếng Việt (ví dụ VMLU) so với chuỗi tiếng Anh cùng nội dung | NAS và StableEdit chỉ báo trên ZsRE và CounterFact (tiếng Anh) theo abstract và kết quả tìm kiếm. Survey 2505.14393 (theo kết quả tìm kiếm) ghi hiệu quả editing nhạy với tokenization ở ngôn ngữ ít tài nguyên. Chưa thấy nghiên cứu collapse cho bản sửa đa ngôn ngữ (search 2026-12-23, truy vấn (2), (5)); cần đọc toàn văn NAS, StableEdit trước khi kết luận | chưa viết |
| **KE4** | **Teacher forcing có thổi phồng kết quả cross-lingual editing không.** Đánh giá lại các phương pháp trên MLaKE, BMIKE-53, CROLIN-MQUAKE bằng sinh tự do (giao thức WILD) thay vì teacher forcing hoặc so xác suất token | Mirage chỉ ra teacher forcing đẩy 38.5% lên 96.8% ở tiếng Anh. Từ abstract không biết các benchmark đa ngôn ngữ đánh giá bằng cách nào; cần đọc toàn văn từng bài để biết. Chưa thấy đánh giá lại multilingual KE theo WILD (search 2026-12-23, truy vấn (1), (4)) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| KE1 Editing trên ViAdminShift | Cao | Thấp–trung bình: dữ liệu đã công bố; editing trên mô hình 7–8B chạy được trên 1 GPU 24–48GB bằng EasyEdit; RAG chỉ cần inference | **Hướng chính, làm trước**. Kết quả có ý nghĩa thực tế (cải cách hành chính thật) |
| KE2 Benchmark gốc văn hóa Việt–Anh | Cao | Trung bình: sinh ứng viên từ Wikidata/Wikipedia tiếng Việt rồi người kiểm (khoảng 1.000 cặp như CLM-Bench) | Làm song song KE1; dữ liệu dùng cho KE3 |
| KE3 Collapse với bản sửa tiếng Việt | Trung bình | Trung bình: chuỗi vài nghìn bản sửa trên 7–8B, lặp nhiều phương pháp | Làm sau khi có dữ liệu KE1 hoặc KE2 |
| KE4 Đánh giá lại cross-lingual KE theo WILD | Trung bình–cao | Thấp: chạy lại phương pháp có sẵn trên benchmark có sẵn, đổi cách chấm | Thí nghiệm nhanh; đọc toàn văn MLaKE, BMIKE-53, CROLIN-MQUAKE trước |
