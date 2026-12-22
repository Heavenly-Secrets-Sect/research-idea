---
title: Gap của lượng tử hóa trọng số và activation của LLM
type: gap-analysis
topic: efficient-inference/llm-quantization
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: lượng tử hóa trọng số và activation của LLM

**Phạm vi đã tra (2026-12-23):** 8 lần web search (lượng tử hóa và đa ngôn ngữ ít tài nguyên; lượng tử hóa và an toàn, jailbreak; mô hình suy luận lượng tử hóa; lượng tử hóa cho tiếng Việt với GPTQ, AWQ, GGUF; an toàn đa ngôn ngữ của mô hình lượng tử hóa; suy luận đa ngôn ngữ của mô hình lượng tử hóa; rotation QuaRot, SpinQuant với calibration đa ngôn ngữ; lượng tử hóa mixed-precision cho MoE). Mở trang arXiv abs của mọi bài trong README. Mở bản HTML arXiv của 2407.03211, 2508.20893, 2601.18306 để kiểm tra danh sách ngôn ngữ. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| PTQ trọng số 3–4 bit cho LLM lớn | Đã lấp | GPTQ 2210.17323, AWQ 2306.00978 |
| W8A8 và W4A4 có xử lý outlier | Đã lấp (tiếng Anh) | SmoothQuant 2211.10438, QuaRot 2404.00456, SpinQuant 2405.16406 |
| Mô hình ternary huấn luyện từ đầu | Đã có, mở mã ở cỡ 2B | BitNet b1.58 2402.17764, 2B4T 2504.12285, ParetoQ 2502.02631 |
| Huấn luyện FP8 và FP4 ở quy mô lớn | Đã có | 2409.12517, Quartet 2505.14669, NVFP4 2509.25149 |
| Scaling law cho độ chính xác và lượng tử hóa | Đã có | 2411.04330, 2411.17691 |
| Lượng tử hóa hại ngôn ngữ ngoài tiếng Anh nhiều hơn | Lấp phần lớn, còn mâu thuẫn | 2407.03211, 2508.20893, 2608.09941 nói có hại không đều. 2503.03592 không thấy khác biệt có ý nghĩa (Na Uy, Malayalam, GGUF) |
| Calibration đa ngôn ngữ cho GPTQ, AWQ | Đã có (perplexity) | 2601.18306, 2508.20893 |
| Mô hình suy luận lượng tử hóa | Đã có (tiếng Anh) | 2504.04823, 2606.02011, 2601.14888 |
| Lượng tử hóa làm giảm an toàn, và tấn công qua lượng tử hóa | Đã có (chủ yếu tiếng Anh) | 2403.15447, 2502.15799, 2405.18137 |
| An toàn đa ngôn ngữ dưới NF4, tách suy biến khỏi jailbreak | Đã có một bài | Hadavale, poster GlobalSouthAI NeurIPS 2026 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **QT1** | **Audit lượng tử hóa cho tiếng Việt có người chấm.** Đo cùng mô hình mở 7–32B dưới các định dạng người dùng thực sự tải về (GGUF k-quant Q4_K_M, Q3, Q2; AWQ; GPTQ; W4A4 rotation), trên tác vụ sinh văn bản tiếng Việt, với ba tầng: metric tự động, LLM judge, người chấm. Đo riêng lỗi dấu thanh và lỗi tách từ | 2407.03211 cho thấy người chấm thấy thiệt hại gấp nhiều lần metric tự động, nhưng tiếng Việt chỉ có trong phần tự động (kiểm tra bản HTML ngày 2026-12-23). Iakovenko và Dupont có tiếng Việt nhưng chỉ đánh giá tự động trên họ LLaMA. Bản HTML của 2508.20893 không nhắc tên tiếng Việt (có thể nằm trong hình). Search 2026-12-23 "quantized LLM Vietnamese evaluation GPTQ AWQ GGUF Vietnamese benchmark" không ra bài nào đánh giá riêng tiếng Việt | chưa viết |
| **QT2** | **Kiểu hỏng của mô hình suy luận lượng tử hóa khi suy nghĩ bằng tiếng Việt.** Đo tỷ lệ lặp vòng, không dừng khi đã có đáp án, và chuyển ngôn ngữ giữa chừng theo mức bit (8, 4, 3, 2) và theo ngôn ngữ của bài toán (Anh và Việt, cùng đề dịch song song) | 2504.04823 và 2606.02011 chỉ đo trên benchmark tiếng Anh. 2608.08447 đo độ nhất quán ngôn ngữ nhưng trên 8 ngôn ngữ, và bản HTML không nhắc tới tiếng Việt (kiểm tra 2026-12-23), và không đo kiểu hỏng lặp vòng. Bài NF4 của Hadavale thấy Qwen lặp nhiều ở ngôn ngữ ít tài nguyên. Hai nguồn lệch nhau về độ dài output (2504.04823 nói không dài hơn, 2606.02011 thấy lặp ở 2 bit), nên đo theo từng mức bit là cần. Search 2026-12-23 "quantized reasoning model multilingual non-English chain-of-thought quantization language" không ra bài kết hợp cả ba yếu tố | chưa viết |
| **QT3** | **Rotation học được có "khớp quá" với activation tiếng Anh không.** SpinQuant học ma trận xoay trên calibration tiếng Anh. Kiểm tra W4A4 với rotation học trên tiếng Anh, tiếng Việt và hỗn hợp, so với rotation ngẫu nhiên (QuaRot) không cần dữ liệu | 2601.18306 truy lỗi của một số cặp ngôn ngữ–quantizer về khác biệt phân bố activation giữa ngôn ngữ, nhưng chỉ thử GPTQ và AWQ (lượng tử hóa trọng số) và đo bằng perplexity. Theo kết quả tìm kiếm, SpinQuant tối ưu rotation trên 800 mẫu WikiText2 (chưa đọc toàn văn để xác nhận). Search 2026-12-23 "rotation quantization QuaRot SpinQuant multilingual calibration languages outliers activation" không ra bài nào bàn ngôn ngữ | chưa viết |
| **QT4** | **An toàn tiếng Việt của mô hình lượng tử hóa, tách suy biến khỏi jailbreak.** Mở rộng giao thức của Hadavale (NF4) sang GGUF 2–4 bit và W4A4, thêm over-refusal (từ chối quá mức), trên bộ câu hỏi độc hại tiếng Việt | 2502.15799 và 2403.15447 chủ yếu tiếng Anh và kết luận khác nhau về 4 bit. Bài của Hadavale chỉ có NF4, hai mô hình, và chưa biết có tiếng Việt không (OpenReview chặn truy cập tự động ngày 2026-12-23). Search 2026-12-23 "quantization multilingual safety refusal low-resource languages quantized model jailbreak cross-lingual" chỉ ra bài này | chưa viết |
| **QT5** | **Vì sao ngôn ngữ ít tài nguyên bị hại nhiều hơn dù "huấn luyện ít" hơn.** 2411.17691 và 2411.04330 nói mô hình huấn luyện ít token thì chịu lượng tử hóa tốt hơn. Theo lập luận đó, ngôn ngữ ít token phải ít bị hại. Thực nghiệm (2407.03211, 2508.20893) cho thấy ngược lại. Kiểm tra giả thuyết bằng mô hình mở có công bố số token theo ngôn ngữ, đo thiệt hại theo token-per-language | Chưa thấy bài nào đặt hai nhóm kết quả này cạnh nhau trong các nguồn đã tra (search 2026-12-23 các truy vấn ở trên). Có thể giải thích bằng tokenizer, độ phủ trọng số dùng chung, hoặc calibration tiếng Anh. Đây là gap giải thích, cần đọc toàn văn 2411.17691 trước khi viết idea | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| QT1 Audit tiếng Việt có người chấm | Trung bình–cao | Thấp–trung bình: inference trên 1 GPU 24–80GB, chi phí chính là vài trăm cặp người chấm | **Hướng chính**. Dữ liệu dùng lại được cho QT4 và cho vietnamese-llm |
| QT2 Kiểu hỏng suy luận theo ngôn ngữ | Cao | Thấp: dùng mô hình đã lượng tử hóa công khai của 2504.04823, chỉ cần dịch và kiểm đề toán | **Làm trước**. Kết quả nhanh, tách được thành short paper |
| QT3 Rotation và calibration đa ngôn ngữ | Trung bình–cao | Trung bình: học rotation SpinQuant cho mô hình 7–8B cần vài giờ GPU A100 mỗi lần (theo kết quả tìm kiếm) | Làm sau QT1 để có thước đo tiếng Việt |
| QT4 An toàn tiếng Việt khi lượng tử hóa | Trung bình | Thấp–trung bình: cần bộ prompt độc hại tiếng Việt và nhãn người | Gộp với QT1 nếu dùng chung người chấm |
| QT5 Mâu thuẫn scaling law và đa ngôn ngữ | Cao nếu giải thích được | Thấp nếu chỉ phân tích, cao nếu phải tiền huấn luyện | Bắt đầu bằng phân tích trên checkpoint mở, chưa nên cam kết |
