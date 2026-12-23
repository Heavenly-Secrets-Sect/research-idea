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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Nguồn và truy vấn (2026-12-23).** OpenReview API `/notes/search`, 25 kết quả đầu mỗi truy vấn, đọc tiêu đề rồi abstract của bài liên quan:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "knowledge editing"; (2) "model editing lifelong"; (3) "multilingual knowledge editing"; (4) "cross-lingual knowledge editing"; (5) "sequential editing collapse"; (6) "knowledge editing evaluation"; (7) "knowledge updating RAG vs editing"; (8) "editing multi-hop ripple"; (9) "Vietnamese".
- ARR 2026 tháng 10 và tháng 8 (chỉ bài công khai): (10) "knowledge editing"; (11) "Vietnamese".
- arXiv API (2026-10-01 đến 2026-12-23): (12) `abs:"knowledge editing" AND abs:multilingual`; (13) `abs:"knowledge editing" AND abs:lifelong`.

Chỉ đọc abstract, chưa đọc toàn văn. Truy vấn (3) và (4) không ra bài knowledge editing đa ngôn ngữ nào trong ICLR 2027; gần nhất là hai bài về xung đột kiến thức giữa ngôn ngữ (Waldo, CLEAR), không sửa trọng số.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| KE1 Editing trên cập nhật thật tiếng Việt (ViAdminShift) | **Vẫn mở** | [WT5Lkttltq](https://openreview.net/forum?id=WT5Lkttltq) (ARR Oct); CODE ([aIkHSqxEGa](https://openreview.net/forum?id=aIkHSqxEGa)) | Không thấy bài sửa kiến thức trên dữ liệu tiếng Việt. WT5Lkttltq có dùng cập nhật thật 2024–2025 (tiếng Anh theo abstract) và cho thấy bản sửa bị xóa ngầm khi mô hình tự cải thiện: nên thêm phép đo "bản sửa còn giữ sau SFT hoặc self-improvement" vào KE1. CODE gợi baseline mới: sửa kèm câu chuyện nhân quả (ở ViAdminShift là thông tin sáp nhập tỉnh) |
| KE2 Benchmark editing gốc văn hóa Việt, song song Việt–Anh | **Vẫn mở** | Waldo ([4bR5VUQ1G3](https://openreview.net/forum?id=4bR5VUQ1G3)); CLEAR ([k3lSZt7hNm](https://openreview.net/forum?id=k3lSZt7hNm), ARR Oct) | Hai bài đo xung đột kiến thức giữa ngôn ngữ ở mức context và niềm tin tham số (5 và 10 ngôn ngữ, abstract không liệt kê), không sửa mô hình. Kết quả "câu trả lời bám tài liệu cùng ngôn ngữ câu hỏi" là giả thuyết cần kiểm cho KE2: bản sửa tiếng Việt có lan sang câu hỏi tiếng Anh không |
| KE3 Bộ ổn định sửa tuần tự với bản sửa không phải tiếng Anh | **Vẫn mở** | HoReN ([nissixw14X](https://openreview.net/forum?id=nissixw14X)), LessEdit ([H3WMI1UjHC](https://openreview.net/forum?id=H3WMI1UjHC)), MoKE ([7hft2Uhpmd](https://openreview.net/forum?id=7hft2Uhpmd)), RECON ([i8RkbVIASJ](https://openreview.net/forum?id=i8RkbVIASJ)) | Thêm bốn editor lifelong mới (tới 50K bản sửa với HoReN), đều báo trên ZsRE, CounterFact, WikiBigEdit (tiếng Anh). Chưa có bài nào đo trên bản sửa đa ngôn ngữ. Danh sách phương pháp cần so trong KE3 nên mở rộng, ít nhất một editor dạng memory ngoài (MoKE hoặc HoReN) và một editor null-space (LessEdit) |
| KE4 Teacher forcing có thổi phồng cross-lingual editing không | **Vẫn mở** | [oauW9dlXcI](https://openreview.net/forum?id=oauW9dlXcI); GATE ([eKG6PCrkf6](https://openreview.net/forum?id=eKG6PCrkf6), ARR Oct) | oauW9dlXcI cho chiều ngược với Mirage (2502.11177): trong thiết lập chatbot thật, phương pháp cổ điển tổng quát hóa trôi chảy. GATE cho thấy bản sửa hỏng khi đổi dạng câu hỏi. Hai bài làm tranh luận về giao thức đánh giá gay gắt hơn, nhưng cả hai chỉ tiếng Anh theo abstract. KE4 nên chạy cả ba kiểu chấm (teacher forcing, WILD, in-the-wild chat) trên cùng benchmark đa ngôn ngữ |

**Kết quả arXiv (2026-12-23).** Tìm kiếm arXiv có lọc `submittedDate` bị lỗi 429 liên tục, nên chạy lại cùng truy vấn không lọc ngày, sắp theo ngày nộp giảm dần (40 kết quả), rồi tự lọc bài nộp từ 2026-10-01. Hai bài liên quan **đã được nhận** (không thuộc nhóm đang review, ghi để đối chiếu): [arXiv 2611.10646](https://arxiv.org/abs/2611.10646) (comment ghi Accepted at NeurIPS 2026) phân rã khoảng hụt lan truyền cross-lingual của ROME, MEMIT, AlphaEdit và thấy nút thắt chính là phần dư trực giao; [arXiv 2612.16371](https://arxiv.org/abs/2612.16371) SLEA (comment ghi bản mở rộng của bài nhận ở AAAI 2027) dùng một key–value chung cho mọi ngôn ngữ, hiệu quả trung bình 0.806 trên 46 ngôn ngữ của BMIKE-53 không dùng khi sửa. Hai bài làm KE2 và KE3 hẹp lại: phương pháp lan truyền cross-lingual đã có, phần mới còn là dữ liệu gốc văn hóa Việt và chuỗi sửa dài bằng tiếng Việt. Đánh giá giữ **Vẫn mở** vì chưa thấy dữ liệu tiếng Việt gốc, nhưng novelty về phương pháp thấp hơn.

### Gap mới gợi ra từ bài đang review

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **KE5** | **Tự bác bỏ bản sửa (epistemic dissonance) trên cập nhật thật tiếng Việt.** ViAdminShift đã ghi nhận ít nhất 20/67 mô hình biết cải cách mà vẫn trả lời theo tỉnh cũ. Sau khi sửa "xã X thuộc tỉnh Y" bằng AlphaEdit, MEMIT, WISE, IKE, đo tỷ lệ mô hình tự phủ nhận bản sửa trong sinh tự do (ví dụ "trước đây thuộc tỉnh Z nên vẫn là tỉnh Z"), có và không có câu dẫn nhân quả (thông tin sáp nhập), và độ bền của bản sửa sau một vòng SFT hoặc self-improvement | CODE (aIkHSqxEGa) đo self-refutation trên dữ liệu tổng hợp tiếng Anh theo abstract. WT5Lkttltq đo bản sửa bị xóa khi tự cải thiện, cũng tiếng Anh. Chưa thấy bài đo hai hiện tượng này cho tiếng Việt hay trên dữ liệu cải cách hành chính trong các truy vấn (1), (6), (9), (10), (11) ngày 2026-12-23 | [aIkHSqxEGa](https://openreview.net/forum?id=aIkHSqxEGa) (ICLR 2027 submission); [WT5Lkttltq](https://openreview.net/forum?id=WT5Lkttltq) (ARR Oct 2026 submission); cả hai chưa qua bình duyệt |

Chưa có idea trong `ideas/` nên không có idea nào bị ảnh hưởng. KE5 có thể gộp vào KE1 như một chỉ số phụ.
