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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Nguồn và truy vấn (2026-12-23).** OpenReview API `/notes/search`, 25 kết quả đầu mỗi truy vấn, đọc tiêu đề rồi abstract của bài liên quan:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "sparse autoencoder"; (2) "transcoder circuit"; (3) "attribution graph"; (4) "multilingual features sparse autoencoder"; (5) "language steering"; (6) "steering vector baseline"; (7) "SAE evaluation"; (8) "SAE seed stability"; (9) "mechanistic interpretability multilingual"; (10) "Vietnamese".
- ARR 2026 tháng 10 và tháng 8 (chỉ bài công khai): (11) "sparse autoencoder"; (12) "steering multilingual"; (13) "Vietnamese".
- arXiv API (2026-10-01 đến 2026-12-23): (14) `abs:"sparse autoencoder" AND abs:multilingual`; (15) `abs:"sparse autoencoders" AND abs:steering AND abs:baseline`.

Chỉ đọc abstract, chưa đọc toàn văn. Trong ICLR 2027, lọc abstract theo các từ "multilingual", "cross-lingual", "languages", "language-specific" trong kết quả (1)–(10) chỉ còn 6 bài, không bài nào đo SAE trên tiếng Việt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| MI1 SAE công khai "nhìn" tiếng Việt kém đến đâu | **Vẫn mở** | [x1s8c7gC2C](https://openreview.net/forum?id=x1s8c7gC2C); InterpSteer ([jR7OE2TbZd](https://openreview.net/forum?id=jR7OE2TbZd), ARR Aug) | Không thấy bảng fidelity SAE theo ngôn ngữ. x1s8c7gC2C cho thấy so explained variance giữa SAE phải ghi rõ độ sâu gắn SAE và độ thưa đạt được (lệch tới 4.08 lần ở cùng thiết lập), nên MI1 cần cố định các biến này khi so tiếng Việt với tiếng Anh. InterpSteer báo probe đa ngôn ngữ kém tiếng Anh tới 40 điểm, nhưng đo probe chứ không đo SAE |
| MI2 Steering tiếng Việt bằng SAE qua baseline mạnh và baseline ngẫu nhiên | **Bị đe dọa một phần** | Neural FOXP2 ([fRJEfZ3Zbm](https://openreview.net/forum?id=fRJEfZ3Zbm), ARR Oct); SteerScope ([d57mTGAPPY](https://openreview.net/forum?id=d57mTGAPPY)); [8lFvlY4LSF](https://openreview.net/forum?id=8lFvlY4LSF) (ARR Oct); [Yy7liGufTq](https://openreview.net/forum?id=Yy7liGufTq) (ARR Oct) | Neural FOXP2 làm đúng kiểu so sánh MI2 muốn (feature SAE so với steering dense, prompt, LoRA, có hiệu chỉnh kiểm định) cho steering ngôn ngữ đầu ra, sáu ngôn ngữ không có tiếng Việt. SteerScope và 8lFvlY4LSF đặt chuẩn đối chứng chung (tiếng Anh). Phần còn trống của MI2 là steering để tăng **hiệu năng tác vụ** tiếng Việt (như 2608.04904, 2608.30462) với baseline ngẫu nhiên của 2602.14111; chưa thấy ai làm |
| MI3 Attribution graph cho tiếng Việt trên mô hình mở nhỏ | **Vẫn mở** | [v6NPLqdZiA](https://openreview.net/forum?id=v6NPLqdZiA); [W0p7VKbcGO](https://openreview.net/forum?id=W0p7VKbcGO) | Không thấy attribution graph cho tiếng Việt. v6NPLqdZiA làm MI3 rẻ hơn: transcoder ít hơn 17.4 lần tham số decoder cho Gemma-3-4B-IT (cần kiểm có công khai không). W0p7VKbcGO là mô hình đồ chơi một lớp, chỉ gợi giả thuyết về biểu diễn dùng chung |
| MI4 Feature ngôn ngữ có lặp lại qua seed và qua bộ SAE không | **Bị đe dọa một phần** | [mnWmetxuN6](https://openreview.net/forum?id=mnWmetxuN6); [TYTRndMNVu](https://openreview.net/forum?id=TYTRndMNVu) | mnWmetxuN6 đưa ra điểm ổn định cho từng feature qua seed, mô hình, lớp, cỡ từ điển, và cho thấy feature không ổn định vẫn nằm trong không gian con tái lập được. TYTRndMNVu đo khôi phục feature qua seed và qua fine-tune. Công cụ đã có; phần còn lại của MI4 chỉ là áp cho feature ngôn ngữ (tiếng Việt) và kiểm steering có bền khi đổi seed, nên novelty giảm. Có thể dùng "steering bằng không gian con" thay cho từng feature làm biến thể |

**Kết quả arXiv (2026-12-23).** Tìm kiếm arXiv có lọc `submittedDate` bị lỗi 429 liên tục, nên chạy lại cùng truy vấn không lọc ngày, sắp theo ngày nộp giảm dần (40 kết quả), rồi tự lọc bài nộp từ 2026-10-01. Liên quan: [arXiv 2611.12538](https://arxiv.org/abs/2611.12538) "Language Defaults Before Content" (arXiv 2026-11, chưa thấy venue): activation patching trên ba LLM cho thấy lớp giữa phát tín hiệu tiếng Anh mặc định trước khi nội dung xuất hiện, ngôn ngữ đích chỉ được chốt ở lớp sau; tín hiệu ngôn ngữ lớp giữa biểu diễn yếu trong feature SAE. Đây là bằng chứng thêm cho MI3 và MI5 (abstract không nêu ngôn ngữ). [arXiv 2612.29416](https://arxiv.org/abs/2612.29416) (Executable annotations of SAE features) có comment ghi Accepted at ICLR 2027, không còn ở trạng thái đang review. Đánh giá ở bảng trên không đổi.

### Gap mới gợi ra từ bài đang review

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **MI5** | **Feature ngôn ngữ tiếng Việt có còn là "công tắc" khi đổi định dạng prompt và khi bị tấn công khôi phục không.** 8lFvlY4LSF cho thấy 73–90% feature chọn theo quy tắc chuẩn im lặng hoặc luôn bật khi đổi định dạng prompt. iTSq5A4muv cho thấy clamp feature SAE có thể bị vượt bằng nhiễu residual nhỏ. Kiểm feature tiếng Việt do LangFIR (2604.03532) tìm ra: tỷ lệ còn hoạt động đúng qua các định dạng prompt (chat template, không template, có system prompt), và mức nhiễu cần để khôi phục câu trả lời tiếng Anh khi đang kẹp sang tiếng Việt | Hai bài thử trên tác vụ phân loại, an toàn và IOI tiếng Anh theo abstract, không xét feature ngôn ngữ. Chưa thấy bài kiểm độ bền của feature ngôn ngữ trong các truy vấn (4), (5), (9), (12) ngày 2026-12-23 | [8lFvlY4LSF](https://openreview.net/forum?id=8lFvlY4LSF) (ARR Oct 2026 submission); [iTSq5A4muv](https://openreview.net/forum?id=iTSq5A4muv) (ICLR 2027 submission); cả hai chưa qua bình duyệt |

Chưa có idea trong `ideas/` nên không có idea nào bị ảnh hưởng.
