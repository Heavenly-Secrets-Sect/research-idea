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
