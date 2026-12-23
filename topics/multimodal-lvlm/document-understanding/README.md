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

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions và ARR tháng 10/2026, cùng trang tìm kiếm nâng cao của arXiv (abstract, ngày nộp 2026-10-01 → 2026-12-23); mọi arXiv ID dưới đây đã mở trang abs để đọc abstract và mục Comments. Truy vấn cụ thể ghi ở mục C của [gaps.md](gaps.md). **Các bài này chưa qua bình duyệt, kết quả và trạng thái có thể đổi.** Bài trên OpenReview đang ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Parsing tiếng Việt | [ViDocParse, OpenReview K79pLsv7SI](https://openreview.net/forum?id=K79pLsv7SI) | ARR Oct 2026 submission (công khai trên OpenReview) | Benchmark parsing tài liệu tiếng Việt: 1.798 trang, 9 loại tài liệu, hai nhóm gán nhãn độc lập rồi phân xử; 17 parser toàn trang và 5 VLM. Độ chính xác chữ không phản ánh độ đúng cấu trúc; bỏ dấu làm giảm lỗi phiên âm từ 1,4% đến 36% tùy hệ thống, tức độ nhạy với dấu tiếng Việt khác nhau nhiều |
| Metric lỗi theo mức nghiêm trọng | [Equal CER, Unequal Damage (semCER), arXiv 2610.20461](https://arxiv.org/abs/2610.20461); cùng bài trên [OpenReview tWbJc8j5W3](https://openreview.net/forum?id=tWbJc8j5W3) | arXiv 2026-10 (v2 2026-12-10), không ghi venue; đồng thời là ARR Oct 2026 submission (công khai trên OpenReview) | CER tính một lỗi chính tả bằng một lỗi sai tên. semCER gán mức nghiêm trọng cho từng chỉnh sửa ký tự bằng LLM judge; kiểm với người đọc ở tiếng Anh, **tiếng Việt**, tiếng Trung. Trên 16 ngôn ngữ, sai dấu thanh gần như không bị phạt ở tiếng Tây Ban Nha nhưng gần bằng sai chữ ở tiếng Telugu |
| Hiểu tài liệu đa ngôn ngữ | [MDU, OpenReview TqKEu7okjH](https://openreview.net/forum?id=TqKEu7okjH) | ARR Oct 2026 submission (công khai trên OpenReview) | 23.146 mẫu, 13 tác vụ, 5 ngôn ngữ châu Âu (không có tiếng Việt); 45 VLM mở. Điểm cao nhất 69.0; khoảng cách giữa ngôn ngữ mạnh nhất và yếu nhất không thu hẹp khi tăng cỡ mô hình |
| Benchmark parsing | [PureDocBench, OpenReview glKPYaKKC5](https://openreview.net/forum?id=glKPYaKKC5) | ICLR 2027 submission, đang review (bản arXiv 2605.07492 đã có trong bảng trên) | Cập nhật trạng thái cho dòng PureDocBench ở bản đồ trên. Abstract bản nộp: 10 miền, 66 tiểu loại, 1.475 trang × 3 bản; 58 mô hình; trung bình giảm 3,34 điểm ở Digital và 11,61 điểm ở Real so với Clean |
| Độ bền khi chụp | [SimDocBench, OpenReview 5UFVwvhO90](https://openreview.net/forum?id=5UFVwvhO90) | ICLR 2027 submission, đang review | Mô phỏng vật lý tờ giấy, path tracing và mô hình camera: 158.496 ảnh đơn yếu tố cho 31 yếu tố thu nhận. Đo ba thứ: độ chính xác, độ nhất quán giữa các ảnh cùng nội dung, khả năng phục hồi khi sửa đầu vào |
| Độ bền khi chụp, biểu đồ | [CaptureChart, OpenReview 6LQD9MHjku](https://openreview.net/forum?id=6LQD9MHjku) | ICLR 2027 submission, đang review | Từ 1.000 biểu đồ CharXiv dựng 32.000 ảnh chụp mô phỏng (30 biến thể, 11 cơ chế); 14 VLM đều giảm so với ảnh chụp sạch, ở cả câu hỏi mô tả, suy luận và câu hỏi bằng chứng |
| Visual retrieval, độ bền | [Degradis, arXiv 2612.20428](https://arxiv.org/abs/2612.20428) | arXiv 2026-12, chưa thấy venue | 12 loại nhiễu × 4 mức trên 13.551 trang (10 tập ViDoRe V1, 2 tập tài chính). Độ sụt retrieval tương quan với CER của OCR độc lập (r = -0.574; -0.78 trên tập tài chính): retriever "đọc" hơn là "nhìn". Blur mạnh nhất giảm nDCG@5 44,6% trên ViDoRe V1 |
| Visual retrieval, huấn luyện | [What Transfers from a VLM Teacher?, OpenReview F9RSsSAFP8](https://openreview.net/forum?id=F9RSsSAFP8) | ICLR 2027 submission, đang review | Dùng VLM teacher để chấm hard negative tốt hơn là làm giàu mẫu dương: ViDoRe v2 nDCG@5 từ 55.2 lên 62.6. Khoảng hai trong bốn ứng viên top bị coi là âm thật ra liên quan (nhãn thiếu) |
| Visual retrieval, kiểm toán benchmark | [Defining Page-Centric Visual Document Retrieval, arXiv 2610.41360](https://arxiv.org/abs/2610.41360) | arXiv 2026-10, chưa thấy venue | Rà 42 benchmark VDR theo 8 tiêu chí; đa số chỉ đo truy xuất từng trang độc lập, ít benchmark cho mức tài liệu hay truy xuất lặp |
| Glyph và tokenizer | [One Glyph, Many Tokens (GAOSA), OpenReview REROni49jT](https://openreview.net/forum?id=REROni49jT) | ICLR 2027 submission, đang review | Một glyph có thể ứng với nhiều token đầu ra; lỗi OCR tăng theo mức phân mảnh token. Thay đường decode nhiều token bằng đơn vị ký tự nguyên tử; thử chủ yếu trên chữ Hán cổ (F1 ký tự đích từ 59,7% sau SFT lên 88,6%) |
| Nén ngữ cảnh bằng ảnh | [When Does Optical Context Compression Pay Off?, arXiv 2611.30130](https://arxiv.org/abs/2611.30130) | arXiv 2026-11 (v2 2026-11-30), chưa thấy venue | Đọc văn bản dạng ảnh làm reasoning VLM nghĩ dài hơn 1,5–3,5 lần, nên tổng chi phí có thể cao hơn đưa text, dù OCR khôi phục 98,7% từ |
| Đánh giá parsing | [RankShift, arXiv 2611.10679](https://arxiv.org/abs/2611.10679) | arXiv 2026-11, chưa thấy venue | Trên OmniDocBench, đổi cách khớp và định dạng ground truth (JSON so với Markdown) làm Kendall tau giữa các bảng xếp hạng xuống khoảng 0.33 (thấp nhất 0.23), so với 0.77 khi chấm cả trang |

## Liên hệ với chủ đề khác
- [lvlm-hallucination](../lvlm-hallucination/README.md): MMLongBench-Doc có câu hỏi không trả lời được; OCR hallucination giao giữa hai chủ đề.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): document RAG bằng ảnh có bề mặt rò rỉ riêng (ảnh trang chứa PII mà không qua bước lọc văn bản).
- [llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): trích xuất trường từ hóa đơn, biểu mẫu là bài toán IE trên tài liệu.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): mô hình ngôn ngữ tiếng Việt làm decoder hoặc reranker.
- [tabular-foundation-models](../../tabular-ml/tabular-foundation-models/README.md): bảng trích từ tài liệu là đầu vào cho mô hình bảng.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): sinh trang tài liệu và truy vấn tổng hợp cho tiếng Việt.
