---
title: Gap của phát hiện ảnh do AI sinh, deepfake và watermark ảnh
type: gap-analysis
topic: generative-vision/ai-generated-image-detection
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: phát hiện ảnh do AI sinh, deepfake và watermark ảnh

**Phạm vi đã tra (2026-12-23):** 8 lần web search: (1) "AI-generated image detection 2026 generalization unseen generators CVPR 2026 OR ICLR 2026 arXiv", (2) "AI-generated image detector robustness JPEG compression resizing social media real-world benchmark 2025 2026 in the wild", (3) "Vietnamese deepfake detection dataset OR AI-generated image Vietnamese benchmark", (4) "detect images from autoregressive generators GPT-4o image generation FLUX AI-generated image detection fails 2025 2026", (5) "diffusion image watermark removal attack regeneration forgery Tree-Ring Gaussian Shading 2025 CVPR OR ICLR OR NeurIPS", (6) "explainable AI-generated image detection multimodal LLM reasoning benchmark 2026 ICLR OR CVPR OR NeurIPS AIGI-Holmes", (7) "conformal prediction AI-generated image detection abstain unseen generator selective classification", (8) "faithfulness of explanations multimodal LLM AI-generated image detection counterfactual artifact grounding evaluation". Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API hoặc trang abs. Venue không có trong comment arXiv thì đối chiếu bản ghi OpenAlex (UnivFD, NPR, GenImage, AIDE, FatFormer, B-Free, Effort, SIDA, FakeVLM, DeepfakeBench, DF40, Tree-Ring, Saberi et al., LEGION, FakeBench) hoặc Crossref (DIRE, ICCV 2023). DBLP chặn truy cập tự động, Semantic Scholar trả 429 nên không dùng được. Chỉ đọc abstract, chưa đọc toàn văn.

Thấy trong kết quả tìm kiếm hoặc đã mở trang abs nhưng không đưa vào bảng chính của README: AEROBLADE 2401.17879 (CVPR 2024), ZED 2409.15875 (OpenAlex ghi Lecture Notes in Computer Science, tức kỷ yếu ECCV 2024), FatFormer 2312.16649 (CVPR 2024), FakeBench 2404.13306 (IEEE TIFS 2025 theo OpenAlex), DF40 2406.13495 (NeurIPS 2024 theo OpenAlex), Gaussian Shading 2404.04956 (CVPR 2024), Watermark Anything 2411.07231 (ICLR 2025), final-component detector 2601.20461, ITW-SM 2507.10236 (workshop MAD 2026), DCPT 2604.10102, DailyBench 2607.24016, ForenX 2508.01402 (chưa mở trang abs), 2504.20111, 2506.06018, 2510.05978, và bản tái lập 2609.12909 (chạy lại tấn công Reprompt trên 2 GPU T4 miễn phí). "A Crack in the Bark" (Lin và Juarez, USENIX Security 2025) chỉ thấy qua trang usenix.org trong kết quả tìm kiếm, chưa mở; theo kết quả tìm kiếm, chỉ cần VAE của mô hình đích mà kéo ROC AUC của detector Tree-Ring từ 0,993 xuống 0,153. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Detector khái quát sang generator chưa thấy | Nhiều công trình, chưa giải xong | UnivFD 2302.10174, NPR 2312.10461, CLIP detector 2312.00195, Effort 2411.15633, SPAI 2411.19417, PROBE 2605.24906 |
| Bias dữ liệu huấn luyện (định dạng, nội dung, độ phân giải) | Đã có | B-Free 2412.17671, Community Forensics 2411.04125 |
| Benchmark lớn, ảnh khó, ảnh thương mại | Đã lấp (ảnh tiếng Anh/không chữ) | GenImage 2306.08571, Chameleon 2406.19435, AIGIBench 2505.12335, 2602.07814 |
| Ảnh thật lan truyền trên mạng (in-the-wild) | Lấp một phần | Deepfake-Eval-2024 2503.02857 (52 ngôn ngữ, chủ yếu video và audio, 1.975 ảnh), ITW-SM 2507.10236, SIDA 2412.04292 |
| Độ bền với JPEG, resize | Lấp một phần | AIGIBench, SPAI (độ phân giải bất kỳ), DCPT 2604.10102 |
| Ảnh nhiều chữ do generator mới sinh | Mới bắt đầu | TextRich 2606.19259 (chỉ GPT-Image-2) |
| Generator autoregressive | Mới bắt đầu | PRADA 2511.20068 (cần xác suất token của mô hình) |
| MLLM phát hiện kèm giải thích, khoanh vùng | Đã lấp | AIGI-Holmes 2507.02664, LEGION 2503.15264, FakeVLM 2503.14905, SIDA, FakeShield 2410.02761 |
| Lời giải thích có bám vào vùng ảnh thật không (grounding) | Lấp một phần | FakeXplained (ICLR 2026), FORGE (Findings EMNLP 2026), EviDet 2611.41218, INSIGHT 2511.22351; tất cả theo kết quả tìm kiếm, chưa mở trang |
| Benchmark deepfake mặt thống nhất | Đã lấp | DeepfakeBench 2307.01426, DF40 2406.13495 |
| Watermark khi sinh ảnh | Đã lấp | Stable Signature 2303.15435, Tree-Ring 2305.20030, Gaussian Shading 2404.04956, WAM 2411.07231 |
| Xóa và giả watermark | Đã lấp | Regeneration 2306.01953, Saberi et al. 2310.00076, black-box forgery 2412.03283, "A Crack in the Bark" (USENIX Security 2025, theo kết quả tìm kiếm) |
| Đánh giá tấn công xóa có công bằng không | Mới bắt đầu | Native Evasion 2612.05397 (chỉ watermark dạng nhiễu khởi tạo, SDXL), benchmark WAVES 2401.08573 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **AIG1** | **Benchmark ảnh AI nhiều chữ tiếng Việt qua mạng xã hội Việt Nam.** Ảnh có chữ tiếng Việt có dấu (biển hiệu, hóa đơn, ảnh chụp màn hình tin tức, thông báo, poster) do GPT-Image, Nano-Banana, FLUX sinh, cặp với ảnh thật cùng loại. Mỗi ảnh đi qua chuỗi tải lên và tải xuống thật của Facebook, Zalo, Messenger để có biến dạng nén thật thay vì JPEG mô phỏng. Đo các detector mở (AIDE, B-Free, Effort, SPAI, CLIP detector) và MLLM detector. Không làm ảnh giấy tờ tùy thân để tránh tạo công cụ giả mạo | TextRich làm ảnh nhiều chữ nhưng chỉ một generator, và từ abstract không rõ ngôn ngữ của chữ. Deepfake-Eval-2024 có 52 ngôn ngữ nhưng phần ảnh chỉ 1.975 mẫu và không tập trung vào chữ. Truy vấn (3) không thấy benchmark ảnh AI tiếng Việt nào, chỉ thấy dữ liệu deepfake giọng nói (SEA-Spoof, VSASV ở VLSP 2025) và văn bản (ViDetect) (search 2026-12-23) | chưa viết |
| **AIG2** | **Lời giải thích của MLLM detector có trung thực không.** Dùng mask artifact do chuyên gia vẽ trong SynthScars (LEGION) làm chuẩn: (a) vùng MLLM chỉ ra có trùng artifact thật không; (b) kiểm tra phản thực tế (counterfactual): xóa hoặc vá vùng mô hình nêu là artifact rồi xem quyết định có đổi không; (c) ảnh thật có bị "bịa" artifact không | AIGI-Holmes, LEGION, FakeVLM, SIDA đều tối ưu độ đúng phân loại và chất lượng văn bản giải thích. Từ abstract không thấy bài nào kiểm tra lời giải thích có thật sự là căn cứ của quyết định. Truy vấn (8) "faithfulness of explanations multimodal LLM AI-generated image detection counterfactual artifact grounding evaluation" thấy một cụm bài kiểm tra grounding bằng chú thích vùng, người đánh giá hoặc LLM judge: FakeXplained (ICLR 2026, theo kết quả tìm kiếm), FORGE (Findings EMNLP 2026, theo kết quả tìm kiếm), EviDet 2611.41218 và INSIGHT 2511.22351 (cả hai chưa mở trang abs). Không bài nào trong kết quả mô tả kiểm tra phản thực tế (sửa vùng được nêu rồi xem quyết định có đổi). Phần còn mở hẹp lại thành kiểm tra counterfactual (search 2026-12-23, truy vấn (6), (8)); phải đọc EviDet trước khi kết luận | chưa viết |
| **AIG3** | **Đánh giá removal "có tính phục hồi" cho nhiều họ watermark.** Mở rộng giao thức của Native Evasion (2612.05397) từ watermark dạng nhiễu khởi tạo sang watermark dạng decoder (Stable Signature), post-hoc cục bộ (WAM) và các tấn công trong WAVES. Câu hỏi: tấn công nào thực sự xóa, tấn công nào chỉ làm detector chuẩn không thấy | 2612.05397 chỉ thử Tree-Ring và Gaussian Shading trên SDXL (theo kết quả tìm kiếm và abstract). WAVES đánh giá bằng detector chuẩn của từng scheme. Bản tái lập 2609.12909 cho thấy tấn công forgery chạy được trên 2 GPU T4, nên chi phí thấp. Chưa thấy đánh giá recovery-aware cho Stable Signature hay WAM trong các nguồn đã tra (search 2026-12-23, truy vấn (5)) | chưa viết |
| **AIG4** | **Detector biết từ chối khi gặp generator lạ.** Thay vì ép nhãn thật/giả, dùng selective prediction hoặc conformal prediction (dự đoán có đảm bảo thống kê về tỉ lệ lỗi) trên đặc trưng của detector mở, kiểm soát FPR trên ảnh thật và đo tỉ lệ từ chối trên ảnh của generator chưa thấy (Chameleon, ảnh thương mại trong 2602.07814) | UnivFD chỉ ra lớp "real" là sink class; Chameleon thấy detector coi ảnh khó là thật; theo kết quả tìm kiếm, 2602.07814 thấy Flux Dev, Firefly v4, Midjourney v7 chỉ được phát hiện 18–30%. Các bài trong bảng đều báo accuracy/AP. Lấp một phần: truy vấn (7) "conformal prediction AI-generated image detection abstain unseen generator selective classification" (2026-12-23) thấy 2512.18527 (Scientific Reports 2025 theo kết quả tìm kiếm, chưa mở trang abs): gộp nhiều độ bất định để từ chối, ngưỡng chọn bằng Particle Swarm Optimisation, không có đảm bảo conformal; và RiskGuard-AIGI (bài nộp SOICT 2026 trên EasyChair, chỉ thấy abstract qua kết quả tìm kiếm): chứng nhận ngưỡng theo nhóm nguồn bằng cận Clopper–Pearson. Phần còn lại là so sánh có hệ thống trên Chameleon và ảnh thương mại mới, nhưng novelty thấp | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| AIG1 Benchmark ảnh nhiều chữ tiếng Việt | Cao | Trung bình: chi phí API sinh ảnh (vài nghìn ảnh), công gán nhãn và thu ảnh thật cùng loại, tải lên và tải xuống thủ công hoặc bán tự động; chỉ inference detector (1 GPU 24GB là đủ) | **Hướng chính**. Dữ liệu dùng lại cho AIG2 (MLLM giải thích trên ảnh chữ tiếng Việt) |
| AIG2 Độ trung thực của lời giải thích | Trung bình–cao: grounding đã có người làm, counterfactual chưa thấy | Thấp đến trung bình: inference MLLM 7B có sẵn (AIGI-Holmes, FakeVLM, LEGION nếu có checkpoint) và inpainting để vá vùng | **Làm trước**: không cần huấn luyện, có sẵn mask SynthScars. Cần kiểm tra checkpoint đã công bố |
| AIG3 Removal có tính phục hồi | Trung bình | Thấp: GPU nhỏ, code tấn công và watermark đều mở | Thí nghiệm nhanh; đọc kỹ 2612.05397 trước để tránh trùng; nối với llm-watermarking-detection |
| AIG4 Detector biết từ chối | Thấp: đã có 2512.18527 và RiskGuard-AIGI | Thấp: chỉ cần đặc trưng đã trích của detector mở | Không làm riêng; gộp làm một phần phân tích trong AIG1 |
