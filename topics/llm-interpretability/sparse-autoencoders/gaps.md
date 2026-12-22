---
title: Gap của sparse autoencoder và mechanistic interpretability
type: gap-analysis
topic: llm-interpretability/sparse-autoencoders
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: sparse autoencoder và mechanistic interpretability

**Phạm vi đã tra (2026-12-23):** 7 lần web search ("sparse autoencoders 2026 downstream evaluation", "circuit tracing attribution graphs cross-layer transcoder open-source", "multilingual sparse autoencoder features low-resource language steering", "Vietnamese sparse autoencoder interpretability", "SAE reconstruction error non-English languages", "SAE probing hallucination detection safety baselines 2026", "attribution graph circuit tracing multilingual low-resource"). Kiểm tra metadata arXiv (API hoặc trang abs) của mọi bài trong README, đọc hai trang transformer-circuits.pub của Anthropic, đọc một phần toàn văn của 2604.03532 và 2608.30462 để lấy danh sách ngôn ngữ. Chủ yếu đọc abstract. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| SAE có tách được feature dễ hiểu từ activation LLM không? | Đã lấp (chủ yếu tiếng Anh) | 2309.08600, 2406.04093, Gemma Scope 2408.05147, Llama Scope 2410.20526 |
| Dựng circuit trên feature thưa, đi qua MLP | Đã có | 2403.19647, 2406.11944, 2501.18823, Circuit Tracing (Anthropic 2025) |
| Công cụ mở cho CLT và attribution graph, tự động gom supernode | Đã có | CLT-Forge 2603.21014, 2608.02632 |
| SAE có ổn định và "chính tắc" không? | Đã lấp: không | 2501.16615 (30% feature chung giữa seed), 2502.04878 |
| Benchmark chuẩn cho SAE, proxy metric có dự báo hiệu năng thực tế không? | Đã lấp: không dự báo tốt | SAEBench 2503.09532, 2610.30474 |
| SAE có hơn baseline đơn giản ở steering, probing không? | Đã có kết quả âm tính (tiếng Anh) | AxBench 2501.17148, 2502.16681, 2602.14111 |
| Feature đặc thù ngôn ngữ và steering ngôn ngữ đầu ra | Đã lấp, có tiếng Việt | 2505.05111, 2507.13410, 2510.07213, LangFIR 2604.03532 (12 ngôn ngữ có tiếng Việt), 2605.23036 |
| Steering bằng feature SAE để tăng hiệu năng ngôn ngữ ít tài nguyên | Đã có, có tiếng Việt | 2608.04904 (XCOPA, XNLI, PAWS-X), 2608.30462 (Việt ở MATH500, MMLU-ProX) |
| Circuit đa ngôn ngữ bằng CLT | Lấp một phần | Anthropic Biology (Anh, Pháp, Trung), 2511.10840 (mô hình tự train, 5 ngôn ngữ theo kết quả tìm kiếm) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **MI1** | **SAE công khai "nhìn" tiếng Việt kém đến đâu.** Đo fidelity (explained variance, tăng cross-entropy khi thay activation bằng bản tái tạo), tỷ lệ latent chết và chất lượng auto-interp của Gemma Scope 2, Llama Scope, Qwen3-Instruct SAE trên văn bản tiếng Việt so với bản dịch tiếng Anh song song. So với một SAE nhỏ tự train trên dữ liệu có tiếng Việt | 2605.23036 nói phần lớn SAE train trên dữ liệu chỉ tiếng Anh và SAE đa ngôn ngữ cho steering ổn định hơn, nhưng từ abstract không thấy số fidelity theo từng ngôn ngữ. 2507.18918 đo độ lớn activation, không đo fidelity. Search 2026-12-23 ("SAE reconstruction error non-English languages", "Vietnamese sparse autoencoder") không thấy bảng fidelity theo ngôn ngữ cho tiếng Việt | chưa viết |
| **MI2** | **Steering tiếng Việt bằng SAE có qua được baseline mạnh và baseline ngẫu nhiên không.** Lặp lại 2608.04904 hoặc 2608.30462 trên tác vụ có tiếng Việt (ví dụ XCOPA, MMLU-ProX), thêm prompting, DiffMean (AxBench) và SAE ràng buộc ngẫu nhiên (2602.14111) làm đối chứng | AxBench và 2602.14111 cho thấy ở tiếng Anh SAE không hơn baseline đơn giản hoặc ngẫu nhiên. Từ abstract của 2608.04904, 2608.30462 không thấy so sánh với hai loại đối chứng này (tra 2026-12-23, chưa đọc toàn văn nên có thể bảng phụ lục đã có) | chưa viết |
| **MI3** | **Attribution graph cho tiếng Việt trên mô hình mở nhỏ.** Dùng Circuit-Tracer hoặc CLT-Forge trên mô hình 1–4B, dựng graph cho prompt tiếng Việt và bản dịch Anh (antonym, thủ đô hai bước, phép tính), xem tiếng Việt có đi qua cùng supernode "dùng chung" không và tokenizer chẻ âm tiết ảnh hưởng ra sao | Anthropic chỉ thử Anh, Pháp, Trung. 2511.10840 dùng mô hình tự train và theo kết quả tìm kiếm không có tiếng Việt, nhưng có nêu tokenizer thiên tiếng Anh làm lớp đầu phải "ghép lại từ". Tiếng Việt viết theo âm tiết, có dấu thanh, là trường hợp thử tốt. Search 2026-12-23 ("attribution graph circuit tracing multilingual low-resource") không thấy bài dùng attribution graph cho tiếng Việt | chưa viết |
| **MI4** | **Feature ngôn ngữ có lặp lại qua seed và qua bộ SAE không.** Train vài SAE khác seed trên cùng lớp, kiểm feature tiếng Việt do LangFIR hoặc 2505.05111 tìm ra có xuất hiện lại không, và steering có còn hiệu quả khi đổi seed | 2501.16615 cho thấy chỉ 30% feature chung giữa seed (SAE 131K latent, Llama 3 8B). Các bài steering ngôn ngữ dùng một bộ SAE cố định. Chưa thấy kiểm độ lặp lại của feature ngôn ngữ trong các nguồn đã tra (2026-12-23) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| MI1 Fidelity SAE trên tiếng Việt | Trung bình–cao | Thấp: chỉ cần chạy SAE công khai trên vài triệu token song song; train SAE nhỏ trên 1 GPU | **Làm trước**. Kết quả là nền cho MI2–MI4 |
| MI2 Steering tiếng Việt với đối chứng mạnh | Trung bình–cao | Thấp: inference trên mô hình 4–12B, có code của các bài gốc | **Hướng chính**. Kết quả âm tính hay dương tính đều có giá trị |
| MI3 Attribution graph tiếng Việt | Cao | Trung bình: cần transcoder sẵn cho mô hình nhỏ hoặc tự train CLT bằng CLT-Forge, cộng công phân tích thủ công | Làm sau MI1. Cần kiểm tra mô hình nào đã có transcoder công khai |
| MI4 Độ lặp lại của feature ngôn ngữ | Trung bình | Thấp–trung bình: train 3–5 SAE nhỏ | Gộp được vào MI1 như một ablation |
