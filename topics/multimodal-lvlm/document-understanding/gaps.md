---
title: Gap của hiểu tài liệu giàu thị giác và document RAG
type: gap-analysis
topic: multimodal-lvlm/document-understanding
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: hiểu tài liệu giàu thị giác và document RAG

**Phạm vi đã tra (2026-12-22):** 4 lần web search (dataset tài liệu và scene-text tiếng Việt; visual document RAG đa ngôn ngữ; OmniDocBench và document parsing; benchmark đa phương thức tiếng Việt của UIT và các nhóm khác), đối chiếu toàn bộ arXiv ID qua arXiv API, và tìm từ "Vietnam" trong bản HTML của ViDoRe V3 (2601.08620) và VisR-Bench (2508.07493). Chủ yếu đọc abstract, chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| VLM đọc tài liệu không cần OCR riêng | Đã lấp | Pix2Struct (2210.03347), DocOwl 1.5 (2403.12895), GOT-OCR2.0 (2409.01704) |
| Parse PDF quy mô lớn bằng VLM mở, chi phí thấp | Đã lấp | olmOCR (2502.18443), PaddleOCR-VL-1.5 (2601.21957), DeepSeek-OCR (2510.18234) |
| Benchmark parsing đa dạng, có ảnh chụp thật | Đã lấp | OmniDocBench (2412.07626), Real5-OmniDocBench (2601.21957), PureDocBench (2605.07492) |
| Retrieval bằng ảnh trang thay vì văn bản | Đã lấp | ColPali (2407.01449), VisRAG (2410.10594), ViDoRe V2/V3 |
| Visual retrieval đa ngôn ngữ có tiếng Việt | Lấp một phần | VisR-Bench (2508.07493) có tiếng Việt; ViDoRe V3 thì không |
| Scene-text VQA tiếng Việt | Đã lấp (về dữ liệu) | ViTextVQA (2404.10652), ViOCRVQA (2404.18397), ViSignVQA (2512.22218) |
| MLLM nhỏ cho tài liệu tiếng Việt | Lấp một phần | Vintern-1B (2408.12480) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **DU1** | **Visual document retrieval tiếng Việt: vì sao BM25 mạnh và lai ghép thế nào.** Dựng tập truy vấn tiếng Việt kiểu ViDoRe trên tài liệu tiếng Việt thật (văn bản hành chính, báo cáo, sách giáo khoa công khai), so BM25 (có và không tách từ), ColPali/ColQwen, và lai ghép; thử fine-tune ColQwen bằng truy vấn tổng hợp | VisR-Bench cho thấy BM25 hơn nhiều mô hình lớn ở tiếng Việt nhưng không giải thích. ViDoRe V3 không có tiếng Việt. Chưa thấy trong các nguồn đã tra (2026-12-22) benchmark visual RAG riêng cho tiếng Việt | chưa viết |
| **DU2** | **Nén vision token có làm mất dấu tiếng Việt không.** Đo tỷ lệ lỗi dấu thanh, dấu mũ theo tỷ lệ nén (kiểu DeepSeek-OCR) và theo độ phân giải đầu vào, so với chữ Latin không dấu | DeepSeek-OCR báo độ chính xác theo tỷ lệ nén nhưng (theo abstract) không tách theo ngôn ngữ hay loại ký tự. Dấu tiếng Việt là chi tiết nhỏ, có thể nhạy với nén. Chưa thấy bài nào trong các nguồn đã tra | chưa viết |
| **DU3** | **Benchmark document parsing tiếng Việt kiểu Clean / Digital / Real.** Cùng một trang có bản render sạch, bản suy giảm mô phỏng, bản chụp thật; đo text (có dấu), bảng, thứ tự đọc | OmniDocBench và PureDocBench không nêu tiếng Việt trong abstract (chưa kiểm tra danh sách ngôn ngữ trong toàn văn). Các tập tiếng Việt hiện có là VQA, không phải parsing có nhãn cấu trúc | chưa viết |
| DU4 | **Đánh giá lại scene-text VQA tiếng Việt với VLM mở thế hệ mới.** OCR-free (Qwen2.5-VL, InternVL, Vintern) so với pipeline OCR + LLM trên ViTextVQA, ViOCRVQA, ViSignVQA; kiểm tra lại hiệu ứng thứ tự token OCR | Baseline trong các bài dataset là BLIP-2, LaTr, ViT5, và GPT-4 multi-agent (theo abstract). VMMU kết luận lỗi chính không phải OCR, nhưng VMMU là câu hỏi suy luận chứ không phải scene-text VQA | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| DU1 Retrieval tiếng Việt | Cao (theo phạm vi đã tra) | Trung bình (dựng truy vấn, một phần sinh bằng LLM rồi người kiểm; fine-tune ColQwen 2B bằng LoRA trên 1–2 GPU) | **Hướng chính**; nối với rag-privacy và vietnamese-llm |
| DU2 Dấu tiếng Việt khi nén | Cao | Thấp (chỉ inference; có thể render trang tổng hợp để kiểm soát) | **Làm trước**: thí nghiệm nhỏ, kết quả rõ, dùng lại cho DU3 |
| DU3 Benchmark parsing | Trung bình–cao | Trung bình–cao (gán nhãn cấu trúc tốn công) | Bắt đầu từ tài liệu sinh có nguồn (source-traceable) như PureDocBench để giảm gán nhãn tay |
| DU4 Đánh giá lại VQA | Trung bình | Thấp | Hợp luận văn hoặc bài hội nghị trong nước; gộp được vào DU2 |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue ICLR 2027 Submission: (1) "document understanding OCR", (2) "visual document retrieval", (3) "document parsing vision-language", (4) "multilingual document VQA", (5) "optical compression vision tokens text", (6) "chart understanding benchmark", (7) "ColPali late interaction", (8) "Vietnamese OCR", (9) "diacritics OCR", (10) "multilingual visual document retrieval", (11) "BM25 hybrid retrieval document images", (12) "low-resource scene text VQA". OpenReview, venue ARR 2026 October: (13) "document understanding", (14) "Vietnamese". arXiv advanced search (abstract, nộp 2026-10-01 → 2026-12-23, cs): (15) "visual document retrieval", (16) "Vietnamese OCR", (17) "document parsing benchmark", (18) "optical compression OCR tokens". Chỉ đọc abstract. Truy vấn (8), (9), (16) trên ICLR và arXiv không ra bài tiếng Việt về tài liệu; bài tiếng Việt chỉ xuất hiện ở ARR (14).

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| DU1 Visual retrieval tiếng Việt, vì sao BM25 mạnh | **Vẫn mở** | Degradis 2612.20428, F9RSsSAFP8, 2610.41360 | Không thấy benchmark visual RAG tiếng Việt. Degradis cho một giả thuyết đáng thử cho DU1: độ sụt retrieval đi theo lỗi OCR, tức retriever dựa vào "đọc chữ"; nếu đúng với tiếng Việt thì chất lượng đọc dấu giải thích được phần lợi thế của BM25. F9RSsSAFP8 cảnh báo nhãn âm thiếu khi tự dựng truy vấn |
| DU2 Nén vision token có làm mất dấu tiếng Việt không | **Bị đe dọa một phần** | ViDocParse (K79pLsv7SI, ARR), semCER 2610.20461 / tWbJc8j5W3 (ARR), GAOSA (REROni49jT), 2611.30130 | ViDocParse đã đo độ nhạy với dấu tiếng Việt của 17 parser và 5 VLM (bỏ dấu giảm lỗi 1,4–36%), nhưng không theo tỉ lệ nén hay độ phân giải (theo abstract). semCER có sẵn thang mức nghiêm trọng cho lỗi dấu tiếng Việt, dùng thay CER được. Phần còn mở: đường cong lỗi dấu theo tỉ lệ nén kiểu DeepSeek-OCR |
| DU3 Benchmark parsing tiếng Việt kiểu Clean / Digital / Real | **Có thể đã bị lấp** (phần benchmark) | ViDocParse (K79pLsv7SI, ARR), SimDocBench (5UFVwvhO90), PureDocBench (glKPYaKKC5) | ViDocParse là benchmark parsing tiếng Việt có nhãn nội dung, layout, quan hệ cấu trúc trên 1.798 trang. Abstract không nói có bản Clean / Digital / Real của cùng trang. Nếu còn làm, chỉ nên là phần bổ sung: dựng biến thể chụp và suy giảm cho trang ViDocParse theo giao thức SimDocBench hoặc PureDocBench, không dựng benchmark mới từ đầu. Cần đọc toàn văn ViDocParse trước |
| DU4 Đánh giá lại scene-text VQA tiếng Việt | **Vẫn mở** | Không có bài trực tiếp | Không thấy bài đánh giá lại ViTextVQA, ViOCRVQA, ViSignVQA. Có bài gần ở ICLR 2027: SceneFaith (lEwMs312PU), 781 ảnh cảnh sinh tổng hợp, cả 15 VLM đều "sửa" chữ in thành từ hợp ngữ cảnh với tỉ lệ 8,45–58,51%; abstract không nêu ngôn ngữ. Hiện tượng này đáng đo lại trên biển hiệu tiếng Việt (dấu bị "sửa" theo ngữ cảnh) như một trục của DU4 |
| **DU5 (mới)** | **Vẫn mở** | Gợi ra từ RankShift 2611.10679, semCER 2610.20461, ViDocParse (ARR) | **Thứ hạng parser tiếng Việt có giữ nguyên khi đổi cách chấm không.** RankShift cho thấy thứ hạng trên OmniDocBench đổi mạnh theo cách khớp và định dạng ground truth; semCER cho thấy CER đánh giá sai mức nghiêm trọng của lỗi dấu. Chưa thấy ai chấm lại các parser trên dữ liệu tiếng Việt bằng metric có trọng số lỗi dấu và đo độ ổn định thứ hạng (theo abstract, 2026-12-23). Chi phí thấp: chỉ inference, dùng lại dữ liệu ViDocParse nếu được công bố |

**Ảnh hưởng tới ưu tiên.** DU3 nên hạ ưu tiên và đổi thành phần mở rộng của ViDocParse. DU2 vẫn "làm trước" được nhưng phải trích ViDocParse và dùng semCER làm metric chính. DU1 vẫn là hướng chính. Thư mục `ideas/` chưa có, nên không có idea nào bị ảnh hưởng.
