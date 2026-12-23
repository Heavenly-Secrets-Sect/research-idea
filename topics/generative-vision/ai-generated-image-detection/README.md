---
title: "Chủ đề: Phát hiện ảnh do AI sinh, deepfake và watermark ảnh"
type: topic
topic: generative-vision/ai-generated-image-detection
status: active
owner:
date: 2026-12-23
---

# Phát hiện ảnh do AI sinh, deepfake và watermark ảnh

- **AI-generated image detection (AIGI detection):** phân loại ảnh là thật hay do mô hình sinh (GAN, diffusion, autoregressive). Đây là một nhánh của *image forensics* (pháp chứng ảnh). Cách tiếp cận *passive* (thụ động): chỉ nhìn ảnh, không cần hợp tác của bên sinh ảnh. Có ba họ chính: (1) học dấu vết tần số hoặc dấu vết của phép up-sampling (NPR); (2) dùng đặc trưng của *vision foundation model* đã huấn luyện sẵn như CLIP, DINOv2 rồi chỉ huấn luyện lớp phân loại nhỏ (UnivFD); (3) dựa vào lỗi tái tạo qua chính mô hình sinh (DIRE).
- **Generalization tới generator chưa thấy (unseen generators):** vấn đề trung tâm. Detector học trên một vài generator thường sụt mạnh với generator mới hoặc ảnh thương mại (Midjourney, FLUX, GPT-Image). Một hướng là giảm *dataset bias* (thiên lệch dữ liệu: nội dung, định dạng JPEG, độ phân giải khác nhau giữa ảnh thật và ảnh giả), như B-Free.
- **Robustness với hậu xử lý:** ảnh lan truyền trên mạng xã hội bị nén JPEG, đổi kích thước, cắt. Các phép này xóa dấu vết tần số cao mà detector dựa vào.
- **Explainable detection bằng MLLM:** dùng *multimodal LLM* (mô hình ngôn ngữ lớn đa phương thức) vừa phân loại vừa giải thích bằng lời và khoanh vùng lỗi (artifact).
- **Face forgery / deepfake mặt:** đổi mặt (face swap), tái hiện biểu cảm (face reenactment), sinh mặt toàn phần. Có benchmark thống nhất riêng (DeepfakeBench).
- **Image watermarking (cách *active*, chủ động):** bên sinh ảnh nhúng tín hiệu ẩn khi sinh, sau đó kiểm tra bằng khóa. Ví dụ Stable Signature (fine-tune decoder), Tree-Ring và Gaussian Shading (nhúng vào nhiễu khởi tạo, gọi là *semantic watermark*). Tấn công gồm *removal* (xóa watermark, ví dụ *regeneration*: thêm nhiễu rồi tái tạo bằng diffusion) và *forgery* (giả watermark lên ảnh thật để vu cho bên sinh).

**Phạm vi:** chủ đề này chỉ xét **ảnh tĩnh**. Phát hiện **video** do AI sinh thuộc [video-generation](../video-generation/README.md). Watermark và phát hiện **văn bản** do LLM sinh thuộc [llm-watermarking-detection](../../llm-security-privacy/llm-watermarking-detection/README.md). Phát hiện chỉnh sửa cục bộ (inpainting, ghép) chỉ giữ ở mức benchmark có cả ảnh sinh toàn phần lẫn chỉnh sửa (SIDA, FakeShield). Ở đây chỉ bàn đánh giá, phát hiện và độ bền của watermark; không đề xuất công cụ giả mạo người thật hay né detector để dùng thực tế.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs, OpenAlex và Crossref để xác minh venue). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi trong ngoặc đã đối chiếu với trường comment hoặc journal_ref của arXiv, hoặc với bản ghi OpenAlex/Crossref, trừ khi ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Detector nền tảng | [UnivFD, arXiv 2302.10174](https://arxiv.org/abs/2302.10174) (CVPR 2023) | Detector huấn luyện trên ảnh GAN không phát hiện được ảnh từ generator mới: lớp "real" thành *sink class* chứa mọi thứ không giống giả. Đề xuất phân loại thật/giả mà không học đặc trưng: dùng không gian đặc trưng của mô hình chưa từng được huấn luyện để phân biệt thật/giả (CLIP-ViT), rồi nearest neighbor hoặc linear probe |
| Detector nền tảng | [DIRE, arXiv 2303.09295](https://arxiv.org/abs/2303.09295) (ICCV 2023) | Biểu diễn DIffusion Reconstruction Error: sai khác giữa ảnh và bản tái tạo qua diffusion đã huấn luyện sẵn. Ảnh do diffusion sinh tái tạo được tốt hơn ảnh thật |
| Detector nền tảng | [NPR, arXiv 2312.10461](https://arxiv.org/abs/2312.10461) (CVPR 2024) | Phép up-sampling trong generator tạo dấu vết tổng quát giữa các pixel lân cận (Neighboring Pixel Relationships), không chỉ dấu vết tần số |
| Foundation model | [Raising the Bar ... with CLIP, arXiv 2312.00195](https://arxiv.org/abs/2312.00195) (CVPR Workshops 2024) | Detector nhẹ trên đặc trưng CLIP, chỉ cần vài ảnh từ một generator vẫn khái quát sang DALL-E 3, Midjourney v5, Firefly; không cần tập lớn chuyên biệt |
| Foundation model | [Effort, arXiv 2411.15633](https://arxiv.org/abs/2411.15633) (ICML 2025) | "Asymmetry phenomenon": detector học vội các mẫu giả đơn điệu, không gian đặc trưng bị hạ hạng. Tách không gian con trực giao (SVD) để giữ tri thức tiền huấn luyện, chỉ học phần nhỏ cho thật/giả. Áp cho cả ảnh tự nhiên và mặt |
| Giảm bias dữ liệu | [B-Free, arXiv 2412.17671](https://arxiv.org/abs/2412.17671) (CVPR 2025) | Lỗi chuyển sang thực tế phần lớn do dữ liệu huấn luyện có tương quan giả (nội dung, định dạng, độ phân giải). Tạo ảnh giả từ chính ảnh thật bằng điều kiện của Stable Diffusion để hai lớp chỉ khác ở dấu vết generator |
| Giảm bias dữ liệu | [Community Forensics, arXiv 2411.04125](https://arxiv.org/abs/2411.04125) (CVPR 2025) | Độ đa dạng dữ liệu là rào cản chính. Tập 2,7 triệu ảnh từ 4.803 mô hình khác nhau, tải hàng nghìn mô hình text-to-image mở |
| Tần số, độ phân giải | [SPAI, arXiv 2411.19417](https://arxiv.org/abs/2411.19417) (CVPR 2025) | Coi phân phối phổ của ảnh thật là mẫu bất biến; học tự giám sát bằng tái tạo tần số có mask, ảnh sinh là out-of-distribution. Xử lý ảnh độ phân giải bất kỳ |
| Generalization 2026 | [PROBE, arXiv 2605.24906](https://arxiv.org/abs/2605.24906) (ICML 2026) | Quy mô dữ liệu không đủ; thiếu là độ phủ các biến thể sinh. Chỉnh nhẹ biểu diễn nội tại của generator để tạo mẫu khó gần biên quyết định |
| Generator autoregressive | [PRADA, arXiv 2511.20068](https://arxiv.org/abs/2511.20068) (CVPR 2026 Findings) | Thiếu công trình riêng cho ảnh do generator autoregressive sinh. Dùng tỉ lệ xác suất token có điều kiện và không điều kiện để phát hiện và quy nguồn |
| Benchmark | [GenImage, arXiv 2306.08571](https://arxiv.org/abs/2306.08571) (NeurIPS 2023) | Hơn một triệu cặp ảnh sinh và ảnh thật, nhiều lớp nội dung, nhiều generator; đánh giá chéo generator và trên ảnh suy giảm |
| Benchmark | [AIDE và Chameleon, arXiv 2406.19435](https://arxiv.org/abs/2406.19435) (ICLR 2025) | Tập Chameleon gồm ảnh AI khó với cả người. 9 detector có sẵn gần như đều coi ảnh AI là thật. AIDE kết hợp nhiều expert: đặc trưng mức thấp (patch tần số cao) và ngữ nghĩa (CLIP) |
| Benchmark | [AIGIBench, arXiv 2505.12335](https://arxiv.org/abs/2505.12335) (NeurIPS 2025 Datasets and Benchmarks) | "AIGI detection đã giải xong chưa": 4 tác vụ gồm khái quát đa nguồn, độ bền với suy giảm, tăng cường dữ liệu, tiền xử lý lúc test; có ảnh lấy từ mạng xã hội |
| Benchmark | [Deepfake-Eval-2024, arXiv 2503.02857](https://arxiv.org/abs/2503.02857) (arXiv 2025, trang abs không ghi venue) | Deepfake thật lan truyền năm 2024: 45 giờ video, 56,5 giờ audio, 1.975 ảnh từ 88 website, 52 ngôn ngữ. Detector mở giảm AUC khoảng 45% trên ảnh so với benchmark cũ |
| Benchmark | [Out-of-the-box benchmark, arXiv 2602.07814](https://arxiv.org/abs/2602.07814) (arXiv 2026, chưa thấy venue) | Đánh giá zero-shot 16 phương pháp, 23 biến thể pretrained, 12 tập, 2,6 triệu ảnh. Theo kết quả tìm kiếm (chưa kiểm trong abstract): Flux Dev, Firefly v4, Midjourney v7 chỉ được phát hiện trung bình 18–30% |
| Benchmark | [TextRich, arXiv 2606.19259](https://arxiv.org/abs/2606.19259) (arXiv 2026, chưa thấy venue) | 12.095 ảnh nhiều chữ (văn bản, bố cục) do GPT-Image-2 sinh, nhiều miền. Benchmark cũ chủ yếu ảnh vật thể. Theo kết quả tìm kiếm, nén JPEG là hậu xử lý gây hại nhất |
| MLLM giải thích | [AIGI-Holmes, arXiv 2507.02664](https://arxiv.org/abs/2507.02664) (ICCV 2025) | Holmes-Set gồm dữ liệu SFT có giải thích và dữ liệu preference; huấn luyện 3 giai đoạn (visual expert, SFT, DPO). Kết hợp nhận thức mức thấp với suy luận của MLLM |
| MLLM giải thích | [LEGION, arXiv 2503.15264](https://arxiv.org/abs/2503.15264) (ICCV 2025) | SynthScars: 12.236 ảnh sinh toàn phần có chú thích của chuyên gia (4 loại nội dung, 3 loại artifact, mask và giải thích chi tiết). Khung MLLM vừa khoanh vùng vừa giải thích artifact |
| MLLM giải thích | [FakeVLM, arXiv 2503.14905](https://arxiv.org/abs/2503.14905) (NeurIPS 2025) | MLLM chuyên dụng cho cả ảnh tổng hợp chung và DeepFake mặt, phân loại kèm giải thích artifact bằng ngôn ngữ tự nhiên |
| Mạng xã hội, chỉnh sửa | [SIDA, arXiv 2412.04292](https://arxiv.org/abs/2412.04292) (CVPR 2025) | SID-Set 300K ảnh sinh, bị chỉnh sửa và thật, cho bối cảnh mạng xã hội. MLLM vừa phát hiện, khoanh vùng vừa giải thích. Bản arXiv v3 sửa lại cách tính metric trong bảng |
| Mạng xã hội, chỉnh sửa | [FakeShield, arXiv 2410.02761](https://arxiv.org/abs/2410.02761) (ICLR 2025) | Tác vụ explainable IFDL (image forgery detection and localization): đánh giá thật/giả, sinh mask vùng bị sửa, giải thích căn cứ; gồm Photoshop, DeepFake, AIGC-editing |
| Deepfake mặt | [DeepfakeBench, arXiv 2307.01426](https://arxiv.org/abs/2307.01426) (NeurIPS 2023 Datasets and Benchmarks) | Benchmark thống nhất đầu tiên cho deepfake detection: chuẩn hóa xử lý dữ liệu, cài đặt thí nghiệm và metric để so sánh công bằng |
| Watermark | [Stable Signature, arXiv 2303.15435](https://arxiv.org/abs/2303.15435) (ICCV 2023) | Fine-tune decoder của latent diffusion theo chữ ký nhị phân. Ảnh sinh từ prompt rồi cắt còn 10% nội dung vẫn phát hiện được nguồn với độ chính xác trên 90% ở FPR dưới 10^-6 |
| Watermark | [Tree-Ring, arXiv 2305.20030](https://arxiv.org/abs/2305.20030) (NeurIPS 2023) | Nhúng mẫu vào nhiễu khởi tạo, cấu trúc trong không gian Fourier để bất biến với tích chập, cắt, xoay, lật. Phát hiện bằng đảo ngược quá trình diffusion |
| Watermark, benchmark | [WAVES, arXiv 2401.08573](https://arxiv.org/abs/2401.08573) (ICML 2024) | Benchmark stress-test độ bền watermark: biến dạng thông thường, tấn công dựa diffusion và đối kháng; đo đồng thời mức suy giảm chất lượng ảnh và hiệu quả phát hiện |
| Tấn công watermark | [Regeneration attacks, arXiv 2306.01953](https://arxiv.org/abs/2306.01953) (NeurIPS 2024) | Thêm nhiễu rồi tái tạo bằng denoiser hoặc diffusion. Chứng minh hình thức và thực nghiệm: watermark ẩn mức pixel bị xóa được |
| Tấn công watermark | [Robustness of AI-Image Detectors, arXiv 2310.00076](https://arxiv.org/abs/2310.00076) (ICLR 2024) | Với watermark nhiễu nhỏ có đánh đổi cơ bản giữa tỉ lệ né và tỉ lệ báo nhầm; xét cả detector dạng classifier |
| Tấn công watermark | [Black-box forgery on semantic watermarks, arXiv 2412.03283](https://arxiv.org/abs/2412.03283) (CVPR 2025) | Kẻ tấn công dùng mô hình không liên quan (khác latent space, UNet hay DiT) để giả hoặc xóa Tree-Ring và Gaussian Shading |
| Đánh giá tấn công | [Native Evasion Is Not Removal, arXiv 2612.05397](https://arxiv.org/abs/2612.05397) (arXiv 2026, chưa thấy venue) | Đánh giá removal chỉ bằng detector chuẩn là thổi phồng. Kiểm lại rẻ (đổi số bước inversion, lật dấu nhiễu, nén lại, căn chỉnh) tìm lại watermark ở 41/127 ảnh mà tấn công Imprint tưởng đã xóa; căn chỉnh tìm lại 106/128 |

Thống kê: 28 dòng, 24 dòng có venue đã xác minh (4 dòng arXiv chưa có venue).

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **AIDE và Chameleon, arXiv 2406.19435 (ICLR 2025).** Kết quả âm rõ (gần như mọi detector coi ảnh khó là thật), có code và dữ liệu, mô hình vừa phải. Nền cho AIG1 (benchmark tiếng Việt) và AIG4.
2. **B-Free, arXiv 2412.17671 (CVPR 2025).** Đặt câu hỏi về bias dữ liệu (định dạng, JPEG, độ phân giải), đúng trọng tâm độ bền với nén của mạng xã hội. Cần đọc toàn văn để biết chi phí sinh dữ liệu.
3. **LEGION, arXiv 2503.15264 (ICCV 2025).** SynthScars có mask artifact do chuyên gia vẽ, dùng được làm thước đo kiểm tra lời giải thích của MLLM có trung thực không (AIG2).

## Liên hệ với chủ đề khác
- [video-generation](../video-generation/README.md): phát hiện video sinh (GenVideo, AIGVDBench, BusterX). Ranh giới: khung hình rời rạc đem phân loại như ảnh tĩnh vẫn thuộc chủ đề này.
- [llm-watermarking-detection](../../llm-security-privacy/llm-watermarking-detection/README.md): watermark văn bản (KGW, SynthID-Text). Cùng câu hỏi removal và forgery, khác phương thức.
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): lời giải thích của MLLM detector có thể bịa artifact không tồn tại (AIG2).
- [document-understanding](../../multimodal-lvlm/document-understanding/README.md): ảnh nhiều chữ (TextRich) gần với tài liệu; OCR tiếng Việt cần cho AIG1.
- [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md): khoanh vùng artifact dùng chung kỹ thuật segmentation.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): ảnh có chữ tiếng Việt có dấu là bối cảnh riêng cho AIG1.
