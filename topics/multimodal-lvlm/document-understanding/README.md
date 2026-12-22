---
title: "Chủ đề: Hiểu tài liệu giàu thị giác, OCR-free và document RAG"
type: topic
topic: multimodal-lvlm/document-understanding
status: active
owner:
date: 2026-12-22
---

# Hiểu tài liệu giàu thị giác (visually rich document understanding)

**Visually rich document understanding** là bài toán đọc và hỏi đáp trên tài liệu mà bố cục, bảng, biểu đồ, phông chữ mang thông tin, không chỉ chữ. Gồm: *document parsing* (chuyển trang PDF hoặc ảnh chụp thành văn bản có cấu trúc, đúng thứ tự đọc), *DocVQA / ChartQA / TableQA* (hỏi đáp trên trang tài liệu, biểu đồ, bảng), *scene-text VQA* (hỏi đáp về chữ trong ảnh tự nhiên như biển hiệu), và *document RAG* (retrieval-augmented generation, tìm trang liên quan rồi sinh câu trả lời). Hai xu hướng chính từ 2023: mô hình **OCR-free** (không dùng bộ OCR riêng, VLM đọc thẳng pixel), và **visual retrieval** (nhúng ảnh trang tài liệu thay vì nhúng văn bản trích ra, như ColPali).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22, chủ yếu đọc abstract. Mọi arXiv ID đã được đối chiếu tiêu đề và năm qua arXiv API cùng ngày. Số liệu lấy từ abstract của chính bài đó, trừ khi ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| OCR-free nền | [Pix2Struct, ICML 2023, arXiv 2210.03347](https://arxiv.org/abs/2210.03347); [mPLUG-DocOwl 1.5, arXiv 2403.12895](https://arxiv.org/abs/2403.12895) | Pix2Struct tiền huấn luyện bằng cách parse ảnh chụp màn hình web. DocOwl 1.5 học cấu trúc thống nhất trên 5 miền (tài liệu, web, bảng, biểu đồ, ảnh tự nhiên) với module H-Reducer nén đặc trưng |
| Document parsing bằng VLM | [GOT-OCR2.0, arXiv 2409.01704](https://arxiv.org/abs/2409.01704); [olmOCR, arXiv 2502.18443](https://arxiv.org/abs/2502.18443) | olmOCR: VLM 7B fine-tune trên 260.000 trang; ước tính 176 USD cho một triệu trang, so với hơn 6.240 USD nếu dùng GPT-4o (số của tác giả) |
| Nén context bằng ảnh | [DeepSeek-OCR, arXiv 2510.18234](https://arxiv.org/abs/2510.18234) | "Optical compression": tỷ lệ nén dưới 10 lần (text token so với vision token) đạt độ chính xác OCR 97%; nén 20 lần còn khoảng 60% |
| Parser nhỏ | [PaddleOCR-VL-1.5, arXiv 2601.21957](https://arxiv.org/abs/2601.21957) | VLM 0.9B, 94.5% trên OmniDocBench v1.5 (số của tác giả); đề xuất Real5-OmniDocBench đo độ bền với ảnh chụp méo, nghiêng, chụp màn hình |
| Benchmark parsing | [OmniDocBench, CVPR 2025, arXiv 2412.07626](https://arxiv.org/abs/2412.07626); [PureDocBench, arXiv 2605.07492](https://arxiv.org/abs/2605.07492) | OmniDocBench: 9 nguồn tài liệu, 19 loại layout. PureDocBench: 1.475 trang, mỗi trang có ba bản Clean, Digital, Real; 58 mô hình; điểm tốt nhất trung bình ba track là 79.69/100; trung bình giảm 11.61 điểm từ Clean sang Real |
| Chart | [CharXiv, arXiv 2406.18521](https://arxiv.org/abs/2406.18521) | 2.323 biểu đồ thật từ arXiv. Phần reasoning: GPT-4o 47.1%, mô hình mở tốt nhất 29.2%, người 80.5%. Đổi nhẹ biểu đồ hoặc câu hỏi làm điểm giảm tới 34.5% trên benchmark cũ |
| Tài liệu dài | [MMLongBench-Doc, NeurIPS 2024 D&B, arXiv 2407.01523](https://arxiv.org/abs/2407.01523) | 130 PDF trung bình 49.4 trang; 22.8% câu hỏi không trả lời được (để đo hallucination). GPT-4o F1 42.7%; 12/14 LVLM kém hơn LLM đọc OCR |
| Document RAG | [ColPali, ICLR 2025, arXiv 2407.01449](https://arxiv.org/abs/2407.01449); [VisRAG, arXiv 2410.10594](https://arxiv.org/abs/2410.10594) | ColPali: nhúng ảnh trang thành multi-vector, khớp kiểu *late interaction* (so từng token truy vấn với từng patch, như ColBERT); giới thiệu ViDoRe. VisRAG: retrieval và sinh đều bằng VLM, tăng 20–40% end-to-end so với RAG văn bản |
| Benchmark RAG | [ViDoRe V2, arXiv 2505.17166](https://arxiv.org/abs/2505.17166); [ViDoRe V3, ACL 2026, arXiv 2601.08620](https://arxiv.org/abs/2601.08620) | V1 bão hòa (top trên 90% nDCG@5). V3: khoảng 26.000 trang, 3.099 truy vấn, mỗi truy vấn có 6 ngôn ngữ; mô hình còn yếu với phần tử phi văn bản và grounding chi tiết. Bản HTML không có tiếng Việt (tìm 2026-12-22) |
| RAG đa ngôn ngữ | [VisR-Bench, arXiv 2508.07493](https://arxiv.org/abs/2508.07493) | Hơn 35K cặp QA trên 1.2K tài liệu, 16 ngôn ngữ, **có tiếng Việt**. Theo phần thực nghiệm (bản HTML v2): độ chính xác giảm mạnh ở ngôn ngữ ít tài nguyên, và BM25 làm tốt bất ngờ ở tiếng Việt, hơn nhiều mô hình lớn |
| Tiếng Việt, scene text | [ViTextVQA, Expert Systems with Applications, arXiv 2404.10652](https://arxiv.org/abs/2404.10652); [ViOCRVQA, arXiv 2404.18397](https://arxiv.org/abs/2404.18397); [ViSignVQA, arXiv 2512.22218](https://arxiv.org/abs/2512.22218) | ViTextVQA: hơn 16.000 ảnh, hơn 50.000 QA; thứ tự token OCR ảnh hưởng mạnh. ViOCRVQA: hơn 28.000 ảnh (bìa sách), hơn 120.000 QA; VisionReader EM 0.4116, F1 0.6990. ViSignVQA: 10.762 ảnh biển hiệu, 25.573 QA; thêm text OCR vào câu hỏi tăng F1 tới 209% |
| Tiếng Việt, mô hình và benchmark | [Vintern-1B, arXiv 2408.12480](https://arxiv.org/abs/2408.12480); [VMMU, arXiv 2508.13680](https://arxiv.org/abs/2508.13680) | Vintern-1B: MLLM 1B cho OCR, trích xuất tài liệu tiếng Việt; công bố tập VQA văn bản và sơ đồ sinh bằng Gemini 1.5 Flash. VMMU: 2.5k câu hỏi, 7 tác vụ; mô hình đóng chỉ đạt 66% trung bình (abstract v5) dù OCR tiếng Việt tốt; lỗi chính là grounding và suy luận. Bản v1 (tên ViExam) ghi người thi trung bình 66.54% (theo snippet tìm kiếm), hai con số khác nhau về đối tượng đo |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **ColPali (ICLR 2025).** Nền của document RAG bằng ảnh, có code và mô hình mở, fine-tune được trên GPU nhỏ. Cần đọc kỹ cho DU1 và DU2.
2. **VisR-Bench (arXiv 2508.07493).** Có sẵn phần tiếng Việt và phát hiện BM25 mạnh ở tiếng Việt. Đây là điểm xuất phát trực tiếp cho DU1.
3. **PureDocBench (arXiv 2605.07492).** Thiết kế ba bản Clean, Digital, Real cho cùng trang là khuôn tốt để dựng benchmark parsing tiếng Việt (DU3).

## Liên hệ với chủ đề khác
- [lvlm-hallucination](../lvlm-hallucination/README.md): MMLongBench-Doc có câu hỏi không trả lời được; OCR hallucination giao giữa hai chủ đề.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): document RAG bằng ảnh có bề mặt rò rỉ riêng (ảnh trang chứa PII mà không qua bước lọc văn bản).
- [llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): trích xuất trường từ hóa đơn, biểu mẫu là bài toán IE trên tài liệu.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): mô hình ngôn ngữ tiếng Việt làm decoder hoặc reranker.
- [tabular-foundation-models](../../tabular-ml/tabular-foundation-models/README.md): bảng trích từ tài liệu là đầu vào cho mô hình bảng.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): sinh trang tài liệu và truy vấn tổng hợp cho tiếng Việt.
