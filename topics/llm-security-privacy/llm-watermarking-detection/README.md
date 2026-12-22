---
title: "Chủ đề: Watermark văn bản LLM và phát hiện văn bản do AI sinh"
type: topic
topic: llm-security-privacy/llm-watermarking-detection
status: active
owner:
date: 2026-12-23
---

# Watermark văn bản LLM và phát hiện văn bản do AI sinh

- **Watermark văn bản LLM:** nhúng tín hiệu thống kê vào văn bản ngay lúc sinh, người đọc không thấy nhưng thuật toán có khóa phát hiện được. Kiểu phổ biến là **KGW** (green list): dựa vào token trước để chia từ vựng thành "xanh" và "đỏ", rồi tăng nhẹ xác suất token xanh; detector đếm tỷ lệ token xanh và tính z-score. Kiểu *distortion-free* (không làm lệch phân phối đầu ra) như EXP hay **SynthID-Text** (tournament sampling của Google DeepMind) dùng số ngẫu nhiên có khóa để chọn token.
- **Phát hiện văn bản AI không cần watermark (post-hoc detection):** dựa vào thống kê xác suất của một LLM quan sát. *Zero-shot detector* như DetectGPT (độ cong của log-probability), Fast-DetectGPT, Binoculars (so perplexity giữa hai mô hình họ hàng). Kiểu còn lại là classifier fine-tune trên dữ liệu có nhãn.
- **Tấn công:** *scrubbing* (xóa watermark bằng paraphrase, dịch vòng qua ngôn ngữ khác, sửa ký tự) và *spoofing* (giả watermark để đổ lỗi cho mô hình khác). Với detector post-hoc, tấn công chính là paraphrase và để LLM viết lại văn bản của người.
- **Góc ngôn ngữ ít tài nguyên:** watermark và detector phụ thuộc tokenizer và entropy của phân phối token. Ngôn ngữ bị tokenizer chẻ vụn (ít token trọn từ) thì tín hiệu yếu hơn và dễ mất khi dịch.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, trang arXiv abs, trang PMC của bài Nature SynthID-Text), chủ yếu đọc abstract. Với STEAM (2510.18019) và LUNA (2606.00613) có đọc một phần bản HTML để lấy danh sách ngôn ngữ và số liệu tiếng Việt. Chưa đọc trọn toàn văn bài nào. Phạm vi tách khỏi [machine-unlearning](../machine-unlearning/README.md) và [rag-privacy](../rag-privacy/README.md): ở đây chỉ bàn nguồn gốc văn bản, không bàn dữ liệu huấn luyện bị lộ.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Watermark nền tảng | [A Watermark for Large Language Models (KGW), arXiv 2301.10226](https://arxiv.org/abs/2301.10226) (ICML 2023) | Green list, phát hiện bằng kiểm định thống kê có p-value, không cần truy cập mô hình. Thử trên OPT |
| Watermark nền tảng | [Robust Distortion-free Watermarks, arXiv 2307.15593](https://arxiv.org/abs/2307.15593) (TMLR); [Unigram-Watermark, arXiv 2306.17439](https://arxiv.org/abs/2306.17439) (2023) | Phát hiện được từ 35 token ($p \le 0.01$) dù 40–50% token bị sửa ngẫu nhiên, trên OPT-1.3B và LLaMA-7B; với Alpaca-7B khó hơn do entropy thấp. Unigram dùng một cách chia nhóm cố định, có chứng minh độ bền khi sửa và paraphrase |
| Watermark triển khai thật | [Scalable watermarking for identifying LLM outputs (SynthID-Text), Nature 634:818–823](https://doi.org/10.1038/s41586-024-08025-4) (Dathathri et al., 23/10/2024, không có trên arXiv) | Tournament sampling, chạy trên Gemini. Theo kết quả tìm kiếm có đánh giá người dùng gần 20 triệu phản hồi. Theo bản PMC: hoạt động tốt hơn khi entropy cao, kém khi entropy thấp; câu "nhất quán giữa các ngôn ngữ" dẫn về phụ lục C.7, đánh giá chính dùng prompt tiếng Anh ELI5 |
| Watermark theo ngữ nghĩa | [SemStamp, arXiv 2310.03991](https://arxiv.org/abs/2310.03991) (NAACL 2024) | Watermark mức câu bằng LSH trên không gian embedding, bền hơn với paraphrase so với watermark mức token |
| Độ bền và tấn công | [On the Reliability of Watermarks, arXiv 2306.04634](https://arxiv.org/abs/2306.04634) (ICLR 2024); [Watermark Stealing, arXiv 2402.19361](https://arxiv.org/abs/2402.19361) (ICML 2024); [Character-Level Perturbations Disrupt LLM Watermarks, arXiv 2509.09112](https://arxiv.org/abs/2509.09112) (NDSS 2026) | Sau paraphrase mạnh của người, vẫn phát hiện được sau trung bình 800 token ở FPR 1e-5. Với dưới 50 USD có thể spoof và scrub các scheme mạnh, tỷ lệ thành công trung bình trên 80%. Sửa ký tự (typo, homoglyph) phá tokenization nên ảnh hưởng nhiều token cùng lúc, hiệu quả nhất khi kẻ tấn công ít quyền truy cập detector |
| Tấn công SynthID-Text | [Robustness Assessment of SynthID (SynGuard), arXiv 2508.20228](https://arxiv.org/abs/2508.20228) (TrustCom 2025); [On Google's SynthID-Text: Theoretical Analysis, arXiv 2603.03410](https://arxiv.org/abs/2603.03410) (2026; theo kết quả tìm kiếm có ở ICLR 2026, trang arXiv không ghi) | SynthID-Text dễ bị paraphrase, copy-paste, dịch vòng; SynGuard kết hợp SIR tăng F1 trung bình 11.1%. Chứng minh mean score yếu khi tăng số lớp tournament, đề xuất tấn công layer inflation |
| Watermark qua huấn luyện | [On the Learnability of Watermarks, arXiv 2312.04469](https://arxiv.org/abs/2312.04469) (ICLR 2024); [Watermarking Makes LMs Radioactive, arXiv 2402.14904](https://arxiv.org/abs/2402.14904) (NeurIPS 2024) | Học trò distill được watermark của thầy, nhưng mất khi fine-tune tiếp. Phát hiện được mô hình mở đã fine-tune trên dữ liệu có watermark ($p < 10^{-5}$) dù chỉ 5% văn bản huấn luyện có watermark |
| Watermark đa ngôn ngữ | [Can Watermarks Survive Translation? (CWRA, X-SIR), arXiv 2402.14007](https://arxiv.org/abs/2402.14007) (ACL 2024); [Cross-Lingual Manipulations, arXiv 2502.16699](https://arxiv.org/abs/2502.16699) (Findings EMNLP 2025) | Hỏi bằng ngôn ngữ trung gian rồi dịch sang đích làm AUC về mức đoán ngẫu nhiên; X-SIR là cách phòng. 2502.16699 đánh giá 4 phương pháp trên 4 ngôn ngữ giàu từ vựng dưới tấn công dịch thực tế |
| Watermark cho ngôn ngữ ít tài nguyên | [STEAM, arXiv 2510.18019](https://arxiv.org/abs/2510.18019) (2025, bản sửa 2026) | Watermark "đa ngôn ngữ" chỉ được thử trên ngôn ngữ giàu tài nguyên; ở ngôn ngữ trung bình và ít tài nguyên không bền khi bị dịch, do tokenizer có quá ít token trọn từ. STEAM dò bản dịch ngược tốt nhất, tăng trung bình 0.23 AUC và 37 điểm TPR@1%. Theo bản HTML v2: tiếng Việt xếp nhóm ít tài nguyên; với Aya-23-8B dưới tấn công dịch, AUC tiếng Việt là KGW 0.702, X-SIR 0.762, X-KGW 0.778, STEAM 0.976 (bảng 2–3). Abstract ghi 126 ngôn ngữ ứng viên, bản HTML ghi 133 |
| Watermark cho ngôn ngữ ít tài nguyên | [BanglaLorica, arXiv 2601.04534](https://arxiv.org/abs/2601.04534) (2026, đang review); [LUNA, arXiv 2606.00613](https://arxiv.org/abs/2606.00613) (EMNLP 2026); [STELA, arXiv 2510.13829](https://arxiv.org/abs/2510.13829) (ACL 2026) | Tiếng Bangla: KGW và EXP đạt trên 88% khi không bị tấn công, rơi còn 9–13% sau dịch vòng; watermark nhiều lớp đưa lên 40–50%. LUNA và STELA chỉnh độ mạnh watermark theo entropy nhãn từ loại (POS), detector không cần logit. LUNA thử 6 ngôn ngữ, STELA thử Anh, Trung, Hàn; bản HTML của LUNA không nhắc tiếng Việt |
| Watermark không phụ thuộc tokenizer | [ByteMark, arXiv 2610.14427](https://arxiv.org/abs/2610.14427) (2026); [TI-WM, arXiv 2610.14378](https://arxiv.org/abs/2610.14378) (2026) | ByteMark định nghĩa tín hiệu trên byte UTF-8, một detector chung cho nhiều mô hình có tokenizer khác nhau. TI-WM chấm điểm trên byte đã chuẩn hóa (canonicalized), detector không gọi tokenizer; với tấn công white-box sửa 5% từ, AUC sau tấn công 0.530 (Qwen3-8B) và 0.664 (Gemma 4 E4B), so với 0.410 và 0.489 của Unigram. Tác giả nói rõ các điểm so sánh chưa khớp về chất lượng |
| Detector zero-shot | [DetectGPT, arXiv 2301.11305](https://arxiv.org/abs/2301.11305) (ICML 2023); [Fast-DetectGPT, arXiv 2310.05130](https://arxiv.org/abs/2310.05130) (ICLR 2024); [Binoculars, arXiv 2401.12070](https://arxiv.org/abs/2401.12070) (2024) | DetectGPT nâng AUROC phát hiện tin giả do GPT-NeoX 20B sinh từ 0.81 lên 0.95. Fast-DetectGPT hơn DetectGPT khoảng 75% (tương đối) và nhanh hơn 340 lần. Binoculars bắt trên 90% văn bản ChatGPT ở FPR 0.01% |
| Độ bền của detector | [DIPPER, arXiv 2303.13408](https://arxiv.org/abs/2303.13408) (NeurIPS 2023); [RAID, arXiv 2405.07940](https://arxiv.org/abs/2405.07940) (ACL 2024); [PADBen, arXiv 2511.00416](https://arxiv.org/abs/2511.00416) (2025); [ARB, arXiv 2607.29539](https://arxiv.org/abs/2607.29539) (2026) | DIPPER làm độ chính xác DetectGPT rơi từ 70.3% xuống 4.6% ở FPR 1%. RAID hơn 6 triệu mẫu, 11 mô hình, 11 kiểu tấn công. ARB: Fast-DetectGPT và Binoculars bắt 91.2% và 93.5% văn bản LLM sinh trực tiếp, nhưng chỉ 30.8% và 15.1% văn bản người được LLM viết lại (TPR@1%FPR) |
| Công bằng của detector | [GPT detectors are biased against non-native English writers, arXiv 2304.02819](https://arxiv.org/abs/2304.02819) (2023) | Detector phổ biến gán nhầm bài viết của người không bản ngữ là do AI sinh |
| Tiếng Việt | [ViDetect, arXiv 2405.03206](https://arxiv.org/abs/2405.03206) (2024); [VietBinoculars, arXiv 2509.26189](https://arxiv.org/abs/2509.26189) (2025) | ViDetect: 6.800 bài luận tiếng Việt (3.400 do người viết), thử PhoBERT, ViT5, BARTpho, mDeBERTa, mBERT. VietBinoculars dùng PhoGPT-4B làm cặp observer, performer; AUROC trên 0.99, F1 83.15–94.70% ở FPR 0.06%, thử 48 cấu hình mô hình và giải mã cùng 3 cách viết lại sau sinh |
| Công cụ và tổng quan | [MarkLLM, arXiv 2405.10051](https://arxiv.org/abs/2405.10051) (EMNLP 2024 Demo); [Survey Text Watermarking, arXiv 2312.07913](https://arxiv.org/abs/2312.07913) (2023); [Deployment-Oriented Systematization, arXiv 2607.10103](https://arxiv.org/abs/2607.10103) (IEEE BigData 2026 PSBD) | Toolkit mở cài nhiều thuật toán, 12 công cụ đánh giá. 2607.10103 chỉ ra đánh giá hiện nay thiếu FPR ở quy mô dân số, nhiều khóa và hiệu chỉnh |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **STEAM, arXiv 2510.18019.** Có số liệu tiếng Việt và giải thích thất bại bằng tokenizer. Nền trực tiếp cho WM1 và WM2.
2. **Character-Level Perturbations Disrupt LLM Watermarks, arXiv 2509.09112 (NDSS 2026).** Khung tấn công mức ký tự, mở rộng tự nhiên sang dấu thanh tiếng Việt (WM1).
3. **ARB, arXiv 2607.29539 (2026).** Giao thức benchmark ghép cặp người, LLM, người được LLM viết lại; dựng lại được cho tiếng Việt (WM3).

## Liên hệ với chủ đề khác
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tokenizer tiếng Việt quyết định độ mạnh của watermark và detector; PhoGPT dùng trong VietBinoculars.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): radioactivity cho phép kiểm mô hình có học từ dữ liệu tổng hợp có watermark không; lọc dữ liệu AI sinh khỏi corpus.
- [machine-unlearning](../machine-unlearning/README.md) và [rag-privacy](../rag-privacy/README.md): cùng nhóm bảo mật, nhưng khác bài toán (xóa tri thức, lộ dữ liệu truy xuất).
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): detector zero-shot và phát hiện hallucination cùng dựa vào thống kê xác suất token.
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): watermark sửa bước sampling, cần tương thích với speculative decoding khi triển khai.
- [sparse-autoencoders](../../llm-interpretability/sparse-autoencoders/README.md): probe trên activation nội tại là một hướng phát hiện văn bản AI khác với thống kê xác suất.
- [video-generation](../../generative-vision/video-generation/README.md): phát hiện video do AI sinh là bài toán song song ở ảnh động.
