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
