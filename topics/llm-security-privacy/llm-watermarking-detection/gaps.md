---
title: Gap của watermark văn bản LLM và phát hiện văn bản AI sinh
type: gap-analysis
topic: llm-security-privacy/llm-watermarking-detection
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: watermark văn bản LLM và phát hiện văn bản AI sinh

**Phạm vi đã tra (2026-12-23):** 7 lần web search ("LLM text watermark low-resource languages multilingual robustness 2025 2026", "SynthID-Text Nature 2024", "SynthID-Text robustness evaluation attacks", "Vietnamese AI-generated text detection dataset", "machine-generated text detection 2026 benchmark paraphrase robustness", "watermark LLM Vietnamese text tokenizer syllable", "diacritics removal attack watermark Unicode normalization"). Mở trang arXiv abs của mọi bài arXiv trong README, trang PMC của bài Nature SynthID-Text, và một phần bản HTML của STEAM (2510.18019) và LUNA (2606.00613). Chủ yếu đọc abstract. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Watermark mức token có kiểm định thống kê, có bản distortion-free | Đã lấp | KGW 2301.10226, 2307.15593, 2306.17439, SynthID-Text (Nature 2024) |
| Watermark có sống sót sau paraphrase không? | Lấp một phần: yếu đi nhưng vẫn bắt được nếu văn bản đủ dài | 2306.04634, SemStamp 2310.03991, DIPPER 2303.13408 |
| Spoofing, scrubbing, tấn công mức ký tự | Đã có | 2402.19361, 2509.09112 (NDSS 2026) |
| Tấn công riêng vào SynthID-Text | Đã có | 2508.20228, 2603.03410 |
| Watermark có sống sót khi dịch sang ngôn ngữ khác không? | Đã lấp cho ngôn ngữ giàu tài nguyên; lấp một phần cho ngôn ngữ ít tài nguyên (có tiếng Việt) | 2402.14007, 2502.16699, STEAM 2510.18019, BanglaLorica 2601.04534 |
| Watermark thích ứng theo đặc điểm ngôn ngữ, detector không cần logit | Đã có (không có tiếng Việt) | STELA 2510.13829 (Anh, Trung, Hàn), LUNA 2606.00613 (6 ngôn ngữ) |
| Watermark không phụ thuộc tokenizer | Đã có | ByteMark 2610.14427, TI-WM 2610.14378 |
| Phát hiện mô hình học từ dữ liệu có watermark | Đã có (tiếng Anh) | 2312.04469, 2402.14904 |
| Detector zero-shot, độ bền trước viết lại | Đã lấp (tiếng Anh) | DetectGPT, Fast-DetectGPT, Binoculars, RAID, PADBen, ARB 2607.29539 |
| Detector văn bản AI tiếng Việt | Đã có | ViDetect 2405.03206, VietBinoculars 2509.26189 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **WM1** | **Tấn công đặc thù chữ Việt vào watermark.** Bỏ dấu thanh, đổi dạng Unicode NFC và NFD (dấu dựng sẵn hay dấu tổ hợp), lỗi gõ Telex/VNI, đặt dấu kiểu cũ hay mới ("hoà"/"hòa"). Đo AUC, TPR@1%FPR của KGW, Unigram, SynthID-Text, X-SIR trên mô hình mở 7–9B, và xem chuẩn hóa ở phía detector có cứu được không | 2509.09112 cho thấy sửa ký tự phá tokenization nên rất hiệu quả, nhưng từ abstract là typo, swap, homoglyph nói chung. Đổi NFC sang NFD giữ nguyên hình thức hiển thị mà đổi toàn bộ byte, nên là phép biến đổi "miễn phí" với tiếng Việt. TI-WM chuẩn hóa byte nhưng chưa thấy thử với tiếng Việt. Search 2026-12-23 ("diacritics removal attack watermark", "watermark Vietnamese tokenizer syllable") không thấy bài nào | chưa viết |
| **WM2** | **Benchmark watermark trên mô hình và tokenizer có tiếng Việt.** So các thuật toán trong MarkLLM cùng SynthID-Text khi sinh trực tiếp tiếng Việt (không chỉ khi bị dịch) trên nhiều tokenizer (Qwen, Gemma, Llama, mô hình Việt), đo theo số token trọn âm tiết và entropy của phân phối | STEAM giải thích thất bại bằng việc tokenizer có ít token trọn từ, và cho số tiếng Việt dưới tấn công dịch với Aya-23-8B. SynthID-Text tự nhận kém khi entropy thấp. LUNA, STELA không có tiếng Việt (bản HTML LUNA không nhắc tiếng Việt). Chưa thấy benchmark sinh trực tiếp tiếng Việt qua nhiều tokenizer trong các nguồn đã tra (2026-12-23) | chưa viết |
| **WM3** | **Detector tiếng Việt khi người viết rồi nhờ LLM sửa.** Dựng benchmark kiểu ARB cho tiếng Việt: bài người viết, LLM sinh trực tiếp, bài người được LLM viết lại, bài LLM được LLM viết lại; đo FPR của ViDetect-style classifier, VietBinoculars, Fast-DetectGPT ở ngưỡng FPR thấp | ARB cho thấy ở tiếng Anh TPR rơi 60–78 điểm với văn bản người được LLM viết lại. VietBinoculars có thử 3 cách viết lại sau sinh, nhưng từ abstract không rõ có kịch bản người viết rồi LLM sửa không. 2304.02819 cho thấy detector bất công với người không bản ngữ, rủi ro tương tự với bài luận học sinh. Dựa trên search 2026-12-23 | chưa viết |
| **WM4** | **Radioactivity trong hệ mô hình tiếng Việt.** Fine-tune mô hình 1–8B trên dữ liệu chỉ dẫn tiếng Việt sinh từ mô hình có watermark (tỷ lệ 1–20%), xem có phát hiện được không và tín hiệu có yếu hơn tiếng Anh do tokenizer | 2402.14904 phát hiện được với 5% dữ liệu có watermark, trên dữ liệu tiếng Anh theo abstract. Nhiều mô hình tiếng Việt học từ dữ liệu tổng hợp (xem synthetic-data và llm-as-judge JG3). Chưa thấy kiểm radioactivity cho ngôn ngữ ít tài nguyên trong các nguồn đã tra (2026-12-23) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| WM1 Tấn công dấu thanh và Unicode | Cao | Thấp: chỉ sinh và chấm, dùng MarkLLM và code SynthID-Text công khai trên 1 GPU | **Làm trước**. Kết quả nhanh, dễ thành bài ngắn |
| WM2 Benchmark watermark sinh trực tiếp tiếng Việt | Trung bình–cao | Thấp–trung bình: inference trên 3–5 mô hình mở | **Hướng chính**, gộp WM1 làm một trục tấn công |
| WM3 Benchmark detector kiểu ARB cho tiếng Việt | Trung bình–cao | Trung bình: cần nguồn văn bản người viết có giấy phép và kiểm tra rò rỉ | Dữ liệu dùng lại được cho vietnamese-llm |
| WM4 Radioactivity tiếng Việt | Trung bình | Trung bình: fine-tune vài mô hình nhỏ bằng LoRA | Làm sau WM2, nối với synthetic-data |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "text watermark", (2) "watermark translation multilingual", (3) "AI-generated text detection paraphrase", (4) "watermark radioactivity" (không trả kết quả), (5) "watermark tokenizer", (6) "machine-generated text detection", (7) "watermark spoofing", (8) "Vietnamese" (4 kết quả, không bài nào về watermark hay detector). Venueid `aclweb.org/ACL/ARR/2026/October/Submission`: (9) "watermark", (10) "machine-generated text detection", (11) "Vietnamese". arXiv API (bài nộp 2026-10-01 → 2026-12-23): `abs:watermark AND abs:LLM`, `abs:"machine-generated text" AND abs:detection`, `abs:Vietnamese AND abs:detection AND abs:generated` đều bị lỗi 429 sau nhiều lần thử, **chưa có kết quả arXiv cho chủ đề này**. Chỉ đọc abstract. **Bài chưa qua bình duyệt, đánh giá có thể đổi.**

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| WM1 Tấn công đặc thù chữ Việt (bỏ dấu, NFC/NFD, Telex, kiểu đặt dấu) | Vẫn mở | ByteMark ([losZJYZ6xK](https://openreview.net/forum?id=losZJYZ6xK)); WordMark ([c2QMZBcoZ1](https://openreview.net/forum?id=c2QMZBcoZ1)) | Hai scheme mới không phụ thuộc tokenizer, theo abstract không thử chữ Việt hay chuẩn hóa Unicode. ByteMark định nghĩa tín hiệu trên byte UTF-8, nên đổi NFC sang NFD (đổi byte, giữ hình thức) là phép thử đầu tiên cần chạy. Nên đưa ByteMark và WordMark vào danh sách scheme của WM1 |
| WM2 Benchmark watermark khi sinh trực tiếp tiếng Việt qua nhiều tokenizer | Vẫn mở | Whose Tokenizer? ([rH77LCJMAG](https://openreview.net/forum?id=rH77LCJMAG)) (không phải bài watermark) | 123 mô hình, 54 tokenizer: lựa chọn tokenizer ảnh hưởng nhiều hơn với ngôn ngữ ít dữ liệu. Củng cố giả thuyết của WM2 nhưng không đo watermark. Không thấy benchmark watermark tiếng Việt |
| WM3 Detector tiếng Việt khi người viết rồi LLM sửa | **Bị đe dọa một phần** | C-HAT-Bench ([HXok21UQfd](https://openreview.net/forum?id=HXok21UQfd)); OpAI-Bench ([dmXYZPyw2C](https://openreview.net/forum?id=dmXYZPyw2C)); MuST ([KSXOVNR6Kw](https://openreview.net/forum?id=KSXOVNR6Kw)) | Thiết kế benchmark đồng sáng tác nay đã có cho tiếng Trung (240.000 biến thể, AUROC giảm 11.0%) và cho tiếng Anh theo từng bước sửa. MuST có 8 ngôn ngữ nhưng abstract không nêu là ngôn ngữ nào: phải mở PDF kiểm tra tiếng Việt. Phần tiếng Việt và FPR ở bài luận học sinh vẫn mở, nhưng đóng góp phương pháp nay hẹp hơn: WM3 phải trích và so với C-HAT-Bench |
| WM4 Radioactivity trong hệ mô hình tiếng Việt | Vẫn mở | Watermark Basins ([zJjpNWymXH](https://openreview.net/forum?id=zJjpNWymXH)); Fingerprinting ([ZExlJYlSn6](https://openreview.net/forum?id=ZExlJYlSn6)) | Có detector distillation mới, black-box, không cần logit, dùng được cho WM4. Theo abstract không xét ngôn ngữ ngoài tiếng Anh |
| **WM5 (mới)** Đặc trưng chính tả có dấu cho detector tiếng Việt | Vẫn mở | Gợi ra từ MOCSA ([Avbkl20BTg](https://openreview.net/forum?id=Avbkl20BTg), ARR Oct 2026) | MOCSA cho thấy đặc trưng grapheme riêng của chữ Ấn mạnh hơn đặc trưng ngữ nghĩa (AUROC 0.9447 so với 0.9095). Câu hỏi: với tiếng Việt, đặc trưng dấu thanh, dấu mũ, kiểu đặt dấu có tách được văn bản người và AI không, và có bền trước tấn công bỏ dấu của WM1 không. Tài nguyên chuẩn hóa teencode: ViTeenNorm ([1BSXku8G6n](https://openreview.net/forum?id=1BSXku8G6n), ARR Oct 2026) |
