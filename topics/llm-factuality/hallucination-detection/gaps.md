---
title: Gap của phát hiện và giảm hallucination
type: gap-analysis
topic: llm-factuality/hallucination-detection
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: phát hiện và giảm hallucination ở LLM văn bản

**Phạm vi đã tra (2026-12-22):** 6 lần web search (semantic entropy và semantic entropy probe, probe trạng thái bên trong cho văn bản dài, "Why Language Models Hallucinate", reasoning model và hallucination, hallucination đa ngôn ngữ và tiếng Việt, faithfulness của trích dẫn) và mở trang arXiv abs của phần lớn bài trong README. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Phát hiện hallucination black-box bằng lấy nhiều mẫu | Đã lấp | SelfCheckGPT 2303.08896, semantic entropy (Nature 2024) |
| Probe rẻ thay cho lấy nhiều mẫu | Đã lấp (tiếng Anh) | 2406.15927, 2509.03531 |
| Probe có tổng quát hóa ngoài phân phối không | Đang tranh luận | 2509.19372 (không), 2509.03531 (chuyển từ dài sang ngắn được) |
| RL cho suy luận có làm tăng hallucination không | Đã lấp | 2505.24630, 2505.23646 |
| Trích dẫn đúng nhưng không faithful (post-rationalization) | Đã lấp (tiếng Anh) | 2412.18004, 2609.23053 |
| Detector có giảm hiệu năng ở ngôn ngữ ít tài nguyên không | Lấp một phần | 2601.16766 (không rõ có tiếng Việt) |
| Benchmark và shared task tiếng Việt | Đã có | ViHallu 2601.04711 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **HD1** | **Probe trạng thái bên trong cho tiếng Việt và chuyển ngôn ngữ Anh sang Việt.** Huấn luyện probe trên dữ liệu tiếng Anh (ví dụ của 2509.03531), thử trên ViHallu hoặc dữ liệu tiếng Việt tự sinh bằng mô hình mở 7–14B. Đo cần bao nhiêu nhãn tiếng Việt để hết hỏng khi chuyển ngôn ngữ | 2601.16766 nói chuyển ngôn ngữ hỏng nếu không có giám sát trong ngôn ngữ đích, nhưng abstract chỉ nêu tiếng Bengal. Theo abstract, hệ thắng ViHallu dùng prompting và ensemble, không thấy phương pháp white-box. Chưa thấy trong các nguồn đã tra (search 2026-12-22: "multilingual hallucination detection low-resource Vietnamese", "internal states probes long-form") | chưa viết |
| **HD2** | **Semantic entropy khi bước gom cụm theo nghĩa bằng tiếng Việt yếu.** Semantic entropy cần mô hình NLI để quyết định hai câu cùng nghĩa. Với tiếng Việt, NLI kém hơn có làm detector kém đi không, và thay bằng LLM judge hay embedding thì sao | Các bài semantic entropy đã tra đều trên tiếng Anh. Chưa thấy phân tích độ nhạy theo chất lượng NLI ở ngôn ngữ khác trong các nguồn đã tra (2026-12-22) | chưa viết |
| **HD3** | **Faithfulness của trích dẫn trong RAG tiếng Việt.** Nhân giao thức post-rationalization của 2609.23053 (đã chạy trên GPU Kaggle) sang câu hỏi tiếng Việt, ví dụ Wikipedia tiếng Việt hoặc văn bản pháp luật | Hai bài đo post-rationalization đều trên dữ liệu tiếng Anh, theo abstract. Chưa thấy bài tiếng Việt trong các nguồn đã tra (search 2026-12-22: "citation faithfulness attribution post-rationalization") | chưa viết |
| **HD4** | **Phát hiện hallucination ngay trong trace suy luận của reasoning model mở.** Dùng probe mức token để báo lỗi sự thật giữa chừng chuỗi suy nghĩ dài, và thử dừng hoặc quay lui sớm | 2509.03531 cho thấy probe bắt được lỗi trong bài toán suy luận, nhưng không nhắm vào trace thinking. FSPO (2505.24630) can thiệp lúc huấn luyện, không phải lúc suy luận. Dựa trên search 2026-12-22, cần tra kỹ hơn vì hướng này nhiều người làm | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| HD1 Probe tiếng Việt và chuyển ngôn ngữ | Cao | Thấp–trung bình: lấy hidden state của mô hình 7–14B, huấn luyện probe trên CPU hoặc một GPU | **Hướng chính**. Có sẵn dữ liệu ViHallu (cần kiểm tra mô hình nào đã sinh câu trả lời) |
| HD3 Trích dẫn tiếng Việt | Trung bình–cao | Thấp: giao thức đã chạy trên Kaggle | **Làm trước**: nhân bản có kiểm soát, nhanh có kết quả |
| HD2 Semantic entropy và NLI tiếng Việt | Trung bình | Thấp–trung bình (nhiều mẫu mỗi câu hỏi) | Nối với llm-nli |
| HD4 Hallucination trong trace | Trung bình (dễ đã có người làm) | Trung bình | Tra novelty kỹ trước khi đầu tư |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Nguồn và truy vấn (2026-12-23).** OpenReview API `/notes/search`, 25 kết quả đầu mỗi truy vấn, đọc tiêu đề rồi abstract của bài liên quan:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "hallucination detection probe"; (2) "semantic entropy"; (3) "multilingual hallucination detection"; (4) "citation faithfulness attribution"; (5) "hallucination reasoning trace"; (6) "uncertainty estimation LLM"; (7) "cross-lingual hallucination"; (8) "hallucination detection generalization"; (9) "factuality long-form"; (10) "Vietnamese".
- ARR 2026 tháng 10 và tháng 8 (chỉ bài công khai): (11) "hallucination detection"; (12) "citation faithfulness"; (13) "Vietnamese".
- arXiv API (2026-10-01 đến 2026-12-23): (14) `abs:hallucination AND abs:detection AND abs:multilingual`; (15) `abs:citation AND abs:faithfulness AND abs:RAG`.

Chỉ đọc abstract, chưa đọc toàn văn. Truy vấn (3) và (7) trong ICLR 2027 trả về chủ yếu bài đã thấy ở truy vấn trước hoặc bài về cross-lingual transfer nói chung; không thấy detector hallucination đa ngôn ngữ nào.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| HD1 Probe cho tiếng Việt, chuyển Anh sang Việt | **Vẫn mở** | [NLLlXXFWJB](https://openreview.net/forum?id=NLLlXXFWJB); SHaDe ([KdG2bULd3R](https://openreview.net/forum?id=KdG2bULd3R), ARR Oct); [kgDnO2WYhp](https://openreview.net/forum?id=kgDnO2WYhp) | Hai bài đầu chuyển probe **giữa mô hình**, không giữa ngôn ngữ; abstract không nhắc ngôn ngữ ngoài tiếng Anh. Cách ánh xạ tuyến tính không cần nhãn đích của NLLlXXFWJB gợi một baseline cho HD1: ánh xạ hidden state câu tiếng Việt sang không gian câu tiếng Anh song song. kgDnO2WYhp nhắc phải kiểm lối tắt entropy khi đánh giá probe (xem HD5) |
| HD2 Semantic entropy khi NLI tiếng Việt yếu | **Bị đe dọa một phần** | [AwPclR0QPz](https://openreview.net/forum?id=AwPclR0QPz); [KJwkXJ9y93](https://openreview.net/forum?id=KJwkXJ9y93) | AwPclR0QPz cho thấy phương pháp dựa trên consistency kém hơn ngoài tiếng Anh ở cả 17 mô hình (9 ngôn ngữ, abstract không liệt kê) và đề xuất Rosetta; đây là phần "detector kém đi ngoài tiếng Anh" của HD2. KJwkXJ9y93 cho khung lý thuyết khi judge so cặp yếu. Phần còn trống: tách riêng ảnh hưởng của chất lượng mô hình NLI tiếng Việt trong bước gom cụm, và so NLI với LLM judge và embedding |
| HD3 Faithfulness của trích dẫn trong RAG tiếng Việt | **Bị đe dọa một phần** (đổi sau khi có kết quả arXiv, xem dưới bảng) | Right Document, Wrong Sentence ([ZsnW1BmWPu](https://openreview.net/forum?id=ZsnW1BmWPu)); Dutch legal ([t1p6X0ml8y](https://openreview.net/forum?id=t1p6X0ml8y)); PoliRAG-Bench ([emn5ErkMT8](https://openreview.net/forum?id=emn5ErkMT8)); cả ba ARR Oct | ZsnW1BmWPu đo đúng thứ HD3 cần (mức "dựa vào" bằng chứng khi bỏ hoặc thay bằng chứng) nhưng trên dữ liệu tiếng Anh theo abstract. Đã có benchmark trích dẫn cho tiếng Hà Lan (pháp luật) và tiếng Ba Lan (có miền hành chính), nên phần mới của HD3 chỉ còn là ngôn ngữ và miền; cần dùng giao thức đo reliance của ZsnW1BmWPu để có đóng góp phương pháp |
| HD4 Phát hiện hallucination trong trace suy luận | **Vẫn mở** | [9xe4sVWLN7](https://openreview.net/forum?id=9xe4sVWLN7); PHRBench ([2uikfKJq3r](https://openreview.net/forum?id=2uikfKJq3r)) | 9xe4sVWLN7 probe ở prefill và decode cho QA, không nhắm vào trace thinking dài. PHRBench đo hành vi khi tiền đề sai có sẵn trong context, không phát hiện lỗi do chính mô hình sinh giữa trace. Truy vấn (5) không ra bài probe mức token trên trace thinking kèm dừng sớm. Vẫn nên tra lại kỹ vì hướng này đông |

**Kết quả arXiv (2026-12-23).** Tìm kiếm arXiv có lọc `submittedDate` bị lỗi 429 liên tục, nên chạy lại cùng truy vấn không lọc ngày, sắp theo ngày nộp giảm dần (40 kết quả), rồi tự lọc bài nộp từ 2026-10-01. Liên quan nhất: [arXiv 2612.27085](https://arxiv.org/abs/2612.27085) "Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering" (arXiv 2026-12, chưa thấy venue). Benchmark QA có trích dẫn nhiều tài liệu đầu tiên cho tiếng Việt (theo tác giả): 5.452 mục do LLM sinh, tập vàng 188 mục người kiểm, bằng chứng mức câu, hai chế độ không có đáp án; 13 mô hình, câu trả lời đúng thường không dẫn đúng câu ủng hộ. Bài đo **độ đúng và độ ủng hộ** của trích dẫn, abstract không nhắc đo mức "dựa vào" bằng chứng (post-rationalization). Vì vậy HD3 chuyển thành **Bị đe dọa một phần**: dữ liệu tiếng Việt đã có, phần còn lại là giao thức faithfulness (bỏ hoặc thay bằng chứng như ZsnW1BmWPu, 2609.23053) chạy trên ViOMuRe. Các kết quả khác của (14), (15) không liên quan trực tiếp.

### Gap mới gợi ra từ bài đang review

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **HD5** | **Lối tắt entropy của probe khi đổi ngôn ngữ.** kgDnO2WYhp cho thấy probe đoán độ đúng dựa vào lối tắt "entropy lấy mẫu thấp thì đúng". AwPclR0QPz cho thấy tín hiệu consistency thay đổi theo ngôn ngữ. Giả thuyết: ở tiếng Việt, phân phối entropy dịch đi nên probe học trên tiếng Anh hỏng nhiều hơn ở nhóm "sai mà entropy thấp". Đo tách theo nhóm entropy (thấp/cao) × đúng/sai, cho probe tiếng Anh, probe tiếng Việt và detector giảm lối tắt của kgDnO2WYhp. Dùng dữ liệu của HD1 | kgDnO2WYhp thử tám bộ dữ liệu, abstract không nhắc ngôn ngữ ngoài tiếng Anh. AwPclR0QPz không xét probe nội tại. Chưa thấy bài gộp hai ý trong các truy vấn (1), (3), (6), (7), (11) ngày 2026-12-23 | [kgDnO2WYhp](https://openreview.net/forum?id=kgDnO2WYhp), [AwPclR0QPz](https://openreview.net/forum?id=AwPclR0QPz) (ICLR 2027 submission, chưa qua bình duyệt) |

Chưa có idea trong `ideas/` nên không có idea nào bị ảnh hưởng.
