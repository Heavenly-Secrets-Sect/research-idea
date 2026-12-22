---
title: Gap của diffusion language model
type: gap-analysis
topic: llm-architecture/diffusion-language-models
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: diffusion language model (dLLM)

**Phạm vi đã tra (2026-12-23):** 11 lần web search: KV cache và parallel decoding cho dLLM 2026; RL cho dLLM 2026; dLLM đa ngôn ngữ và ngôn ngữ ít tài nguyên; Diffutron; survey và LLaDA2.0; Gemini Diffusion; giới hạn parallel decoding 2026; so sánh diffusion với AR 2026; tiền huấn luyện diffusion khi dữ liệu hữu hạn cho ngôn ngữ ít tài nguyên; dLLM tiếng Việt; constrained decoding và JSON cho dLLM; parallel decoding với ngôn ngữ ngoài tiếng Anh. Mở trang arXiv abs của khoảng 30 bài, trang Gemini Diffusion, blog DiffusionGemma, và trang proceedings ICLR 2026 của Fast-dLLM. Chỉ đọc abstract và trang giới thiệu, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Masked diffusion có tiệm cận AR về perplexity không | Đã lấp (cỡ nhỏ, tiếng Anh) | SEDD 2310.16834, MDLM 2406.07524 |
| dLLM cỡ 7–8B trở lên có cạnh tranh AR không | Lấp phần lớn | LLaDA 2502.09992, Dream 2508.15487, LLaDA2.0 2512.15745 (100B); 2601.15593 cho thấy vẫn kém AR cùng cỡ |
| Chuyển AR có sẵn thành dLLM | Đã lấp | DiffuLLaMA 2410.17891, Dream 2508.15487, LLaDA2.0 2512.15745 |
| KV cache và parallel decoding không cần huấn luyện | Đã lấp | Fast-dLLM 2505.22618, dKV-Cache 2505.15781 |
| Lai AR–diffusion theo block để có KV cache thật | Đã lấp | BD3-LM 2503.09573, D2F 2508.09192 |
| Parallel decoding mất phụ thuộc giữa token | Đã có cả phân tích lẫn cách sửa (tiếng Anh, toán, code) | ParallelBench 2510.04767, 2601.15593, DEMASK 2604.02560, AXON 2606.04236 |
| RL kiểu GRPO cho dLLM | Đã lấp (toán, lập kế hoạch, code; tiếng Anh) | d1 2504.12216, VRPO 2505.19223, wd1 2507.08838, DMPO 2510.08233, DiPO 2512.22234 |
| dLLM có lợi hơn AR khi dữ liệu hữu hạn không | Đã có, còn tranh luận về cơ chế | 2507.15857, 2511.03276 (ủng hộ); 2510.04071 (cho rằng do nhiễu ngẫu nhiên, AR có dropout làm được tương tự) |
| Đầu ra có cấu trúc (JSON, văn phạm) | Đã có | Constrained decoding 2508.10111; 2601.12979 ghi nhận thất bại ở tool-calling |
| dLLM cho một ngôn ngữ ít tài nguyên cụ thể | Lấp một phần (tiếng Thổ Nhĩ Kỳ, mô hình nhỏ) | Diffutron 2603.20466 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **DLM1** | **Parallel decoding làm hỏng tiếng Việt nhiều hơn tiếng Anh không.** Đo chất lượng theo độ song song (số token mở mỗi bước, ngưỡng confidence của Fast-dLLM) trên cùng nội dung song ngữ Anh–Việt, với LLaDA, Dream, LLaDA2.0-mini, DiffusionGemma. Tách lỗi đặc thù: âm tiết bị tách khỏi từ ghép, dấu thanh sai, token tiếng Anh chen vào. Thêm vài tác vụ kiểu ParallelBench viết bằng tiếng Việt | ParallelBench và 2601.15593 dùng tác vụ tiếng Anh, toán, code. TRAC (2611.25643) chỉ xét dịch Trung–Anh và không đo suy giảm theo ngôn ngữ. Trang Gemini Diffusion cho thấy Global MMLU (Lite) 69.1% so với 79.0% của Gemini 2.0 Flash-Lite, nhưng đó là hai mô hình khác nhau, không tách được tác động của parallel decoding. Chưa thấy đo suy giảm theo ngôn ngữ khi giải mã song song trong các nguồn đã tra (search 2026-12-23: "diffusion LLM multilingual parallel decoding non-English languages quality degradation", "diffusion language model multilingual low-resource language evaluation LLaDA Dream non-English") | chưa viết |
| **DLM2** | **Lợi thế khi dữ liệu hữu hạn, áp vào ngôn ngữ ít tài nguyên thật.** Huấn luyện cặp AR và masked diffusion cỡ nhỏ (khoảng 100–500M) trên một lượng tiếng Việt duy nhất cố định, lặp nhiều epoch, kèm baseline AR có dropout và weight decay theo 2510.04071. Đo cả perplexity lẫn benchmark tiếng Việt. Câu hỏi phụ: crossover có đến sớm hơn với ngôn ngữ ít dữ liệu hơn tiếng Việt không | 2507.15857 và 2511.03276 làm trên dữ liệu tiếng Anh và Python. 2510.04071 phản biện cơ chế nhưng cũng chỉ trên tiếng Anh. Diffutron (2603.20466) khởi từ encoder đa ngôn ngữ, không so sánh có kiểm soát với AR theo số epoch. Chưa thấy thí nghiệm crossover cho ngôn ngữ ít tài nguyên trong các nguồn đã tra (search 2026-12-23: "masked diffusion pretraining low-resource language data-constrained repeated epochs compared autoregressive") | chưa viết |
| **DLM3** | **Chuyển AR sang dLLM có làm mất ngôn ngữ ít tài nguyên không.** So mô hình gốc AR với bản dLLM chuyển từ nó (Dream với Qwen2.5 7B, nguồn khởi tạo theo kết quả tìm kiếm, cần xác nhận trong toàn văn; LLaDA2.0-mini với mô hình AR nguồn, nếu xác định được) trên benchmark tiếng Việt như VMLU, tách theo loại tác vụ. Nếu mất nhiều, thử thêm dữ liệu tiếng Việt vào giai đoạn chuyển đổi | Các bài chuyển đổi (2410.17891, 2508.15487, 2512.15745) báo kết quả tổng, không tách theo ngôn ngữ trong abstract. Chưa thấy đo độ giữ lại theo ngôn ngữ sau khi chuyển AR sang diffusion trong các nguồn đã tra (2026-12-23, cùng các truy vấn ở DLM1). Cần đọc toàn văn Dream và LLaDA2.0 để biết có bảng đa ngôn ngữ không | chưa viết |
| **DLM4** | **RL cho dLLM trên đề toán tiếng Việt với ngân sách nhỏ.** Chạy wd1 hoặc diffu-GRPO trên LLaDA-8B hoặc Dream-7B với đề toán tiếng Việt, đo độ đúng và việc mô hình có giữ được tiếng Việt trong lời giải không (language drift). So với GRPO trên AR cùng cỡ | Mọi bài RL dLLM đã tra báo trên GSM8K, MATH500, Sudoku, Countdown, code. wd1 cần 20 bước RL nên chi phí thấp. Novelty dựa trên các truy vấn RL dLLM chung (2026-12-23); chưa tra riêng "multilingual RL diffusion LLM", cần tra thêm ở bước `scoping` | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| DLM1 Parallel decoding và tiếng Việt | Cao | Thấp: chỉ inference trên dLLM mở 7–8B và DiffusionGemma (3.8B kích hoạt), một GPU 24–80GB | **Làm trước**. Phần tốn công là dựng tác vụ song ngữ và phân loại lỗi |
| DLM2 Dữ liệu hữu hạn cho tiếng Việt | Cao | Trung bình: tiền huấn luyện vài cặp mô hình nhỏ, nhiều epoch, vài GPU trong vài ngày | **Hướng chính**. Kết quả nào cũng có ích: xác nhận hoặc bác lợi thế dLLM cho ngôn ngữ ít dữ liệu |
| DLM3 Chuyển AR sang dLLM mất tiếng Việt | Trung bình–cao | Thấp: inference là chính | Gộp được với DLM1 trong cùng một bộ đánh giá |
| DLM4 RL dLLM cho toán tiếng Việt | Trung bình | Trung bình: RL trên mô hình 8B, cần 1–4 GPU 80GB | Làm sau khi có dữ liệu toán tiếng Việt từ reasoning-rl-verifiable-rewards |
