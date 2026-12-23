---
title: Gap của ABSA với LLM
type: gap-analysis
topic: sentiment-absa/llm-absa
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: phân tích cảm xúc theo khía cạnh với LLM

**Phạm vi đã tra (2026-12-22):** 8 lần web search và 4 lần mở trang arXiv hoặc ACL Anthology, đọc abstract và snippet. Chưa đọc toàn văn bài nào. Các truy vấn gồm: survey ABSA với LLM (2024–2025), "Sentiment Analysis in the Era of LLMs: A Reality Check", ASQP với instruction tuning (2024–2025), InstructABSA, LLM data augmentation cho ABSA, LLM-as-an-Annotator, UIT-ViSFD, VLSP 2018 ABSA, "Vietnamese aspect-based sentiment analysis LLM 2025". Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| LLM chỉ prompt có làm tốt ABSA có cấu trúc không? | Đã lấp (thua mô hình tinh chỉnh ở ASQP) | 2305.15005, 2412.02279, Hellwig et al. XLLM 2025 |
| Instruction tuning có giúp ABSA không? | Đã lấp | InstructABSA 2302.08624, ITSCL (Findings EMNLP 2024), S²IT (Findings NAACL 2025), 2412.02279 |
| LLM gán nhãn rồi chưng cất xuống mô hình nhỏ cho TASD/ASQP | Đã lấp (trên các dataset của bài, chủ yếu tiếng Anh theo những gì đã đọc) | LA-ABSA 2603.01778 |
| LLM làm ASQP có bền trước nhiễu cú pháp và logic không? | Lấp một phần (tiếng Anh) | Adaptive Bi-SADA (Findings EMNLP 2026) |
| LLM zero-shot cho ABSA đa ngôn ngữ | Lấp một phần | 2412.12564 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **AB1** | **Dataset ASQP/ACOS tiếng Việt dựng nhờ LLM, người kiểm lại.** Nâng UIT-ViSFD hoặc VLSP 2018 (vốn chỉ có aspect category và polarity) lên bộ bốn có opinion term | UIT-ViSFD có aspect và sentiment, UIT-ViSD4SA có span, VLSP 2018 có entity#attribute và polarity. Trong các nguồn đã tra ngày 2026-12-22 (truy vấn "Vietnamese aspect-based sentiment analysis LLM 2025", "UIT-ViSFD", "VLSP 2018"), chưa thấy dataset bộ bốn tiếng Việt | chưa viết |
| **AB2** | **Độ bền của LLM với ABSA tiếng Việt.** Tập test chẩn đoán kiểu Bi-SADA cộng các hiện tượng riêng của văn bản mạng tiếng Việt: viết không dấu, teencode (kiểu viết tắt, biến âm của giới trẻ), trộn Anh–Việt | Bi-SADA làm trên ASQP và ACOS tiếng Anh. Chưa thấy trong các nguồn đã tra bộ test đối kháng cho ABSA tiếng Việt | chưa viết |
| **AB3** | **LLM-as-annotator cho ABSA tiếng Việt.** Chạy quy trình LA-ABSA với LLM mở (Qwen, Gemma, mô hình tiếng Việt) rồi chưng cất xuống PhoBERT hay ViT5; so với nhãn người trên UIT-ViSFD | LA-ABSA không thấy nhắc tiếng Việt trong abstract. Wu et al. (2412.12564) cho thấy prompt đơn giản thắng ở ngôn ngữ nhiều tài nguyên, chưa rõ với tiếng Việt | chưa viết |
| **AB4** | **RLVR cho structured sentiment.** Dùng F1 trên bộ bốn làm reward, huấn luyện GRPO cho mô hình mở 7B, so với SFT và instruction tuning | Các bài ASQP đã tra dùng SFT, contrastive learning, reward model để căn chỉnh LLM hộp đen (Findings EMNLP 2025, chỉ đọc snippet) hay augmentation. Chưa thấy trong các nguồn đã tra bài dùng RLVR với reward kiểm tra được cho ASQP | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| AB3 LLM-as-annotator tiếng Việt | Trung bình–cao | Thấp (inference LLM mở 7–32B, huấn luyện mô hình dưới 1B trên Kaggle) | **Làm trước**: có code LA-ABSA, dữ liệu UIT-ViSFD công khai cho nghiên cứu |
| AB1 Dataset ASQP tiếng Việt | Cao | Trung bình (cần người kiểm nhãn) | **Hướng chính**, gộp được với AB3 (LLM gán nhãn trước, người sửa). Cần kiểm tra giấy phép UIT-ViSFD và VLSP |
| AB2 Độ bền tiếng Việt | Trung bình–cao | Thấp | Làm sau khi có AB1, hợp workshop |
| AB4 RLVR cho ASQP | Trung bình | Trung bình (GRPO trên 7B) | Tra kỹ lại novelty trước, vì RLVR đang lan nhanh sang mọi tác vụ có cấu trúc |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, ba venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission` (chỉ bài API trả về công khai), 25 kết quả đầu mỗi truy vấn mỗi venue; arXiv API với `submittedDate` 2026-09-01 → 2026-12-23, có đọc comment. Chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (OpenReview, cả ba venue):
1. `aspect-based sentiment`
2. `sentiment analysis`
3. `opinion quadruple`
4. `opinion mining`
5. `aspect sentiment quad`
6. `sentiment LLM annotation`
7. `teencode`
8. `human label variation` (chạy cho llm-nli, ra DisABSA)
9. `Vietnamese` (chạy cho vietnamese-llm, ra ViTeenNorm)

Truy vấn arXiv:
10. `abs:"aspect-based sentiment"`
11. `abs:sentiment AND abs:Vietnamese` (lỗi 429 sau nhiều lần thử lại, chưa có kết quả)

Ngoài diện đang review: [2611.27807](https://arxiv.org/abs/2611.27807) (zero-shot TASD đa ngôn ngữ, 12 ngôn ngữ, 7 mô hình mở 8–35B, prompt một bước tốt nhất) có comment "Accepted to ICAART 2027", nên không đưa vào bảng README; abstract không nêu danh sách ngôn ngữ.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **AB1** Dataset ASQP/ACOS tiếng Việt dựng nhờ LLM, người kiểm lại | **Vẫn mở** | — | Truy vấn 3, 5, 9, 10 không ra dataset bộ bốn tiếng Việt. GoiBERT đánh giá ABSA tiếng Việt nhưng trên benchmark có sẵn (abstract không nêu tên) |
| **AB2** Độ bền của LLM với ABSA tiếng Việt (không dấu, teencode, trộn Anh–Việt) | **Bị đe dọa một phần** | [ViTeenNorm](https://openreview.net/forum?id=1BSXku8G6n) | ViTeenNorm phủ phần teencode: corpus chuẩn hóa và đánh giá ngoại tại trên ba tác vụ phân loại tiếng Việt (có review TMĐT), cho thấy chuẩn hóa thường giúp nhưng không phải luôn luôn. Không làm ABSA có cấu trúc, không có tập đối kháng kiểu Bi-SADA, không xét viết không dấu hay trộn mã. Nên dùng ViTeenNorm làm nguồn biến đổi teencode khi dựng tập test AB2, và thêm điều kiện "chuẩn hóa trước rồi chạy ABSA" làm baseline |
| **AB3** LLM-as-annotator cho ABSA tiếng Việt rồi chưng cất | **Vẫn mở** (có phương pháp mới cần so) | [Same-Family Halo](https://openreview.net/forum?id=7a5Il6NjMv); [Chorus](https://openreview.net/forum?id=1iqj05FMjO); [GoiBERT 2610.30067](https://arxiv.org/abs/2610.30067) | Không bài nào làm LLM gán nhãn ABSA tiếng Việt. GoiBERT chưng cất bằng soft label từ encoder thầy (không phải LLM) và cho thấy soft label out-of-fold là điều kiện để distill có lợi; nên áp cùng nguyên tắc khi LLM gán nhãn tập huấn luyện. Same-Family Halo: không chấm nhãn LLM bằng một LLM cùng họ. Chorus là baseline gộp nhiều annotator LLM |
| **AB4** RLVR cho structured sentiment (F1 bộ bốn làm reward) | **Vẫn mở** | [Intensity-R1](https://openreview.net/forum?id=IQGEQhKtSq) | Intensity-R1 là RL cho sentiment nhưng multimodal và hồi quy cường độ. Ý "reward suy ra từ metric" dùng được cho AB4: F1 bộ bốn có thể tách thành kiểm tra từng phần tử (aspect, category, opinion, polarity). Không thấy bài RL cho ASQP trong truy vấn 1–6 |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **AB5** | **Bất đồng nhãn người trong ABSA tiếng Việt.** Lấy vài trăm cặp bình luận–aspect của UIT-ViSFD, mỗi cặp 5–10 người gán; đo tỷ lệ bất đồng như DisABSA và kiểm tra phân phối verbalised của LLM có gần người không, kèm các kiểm tra độ tin cậy của bài audit verbalised distribution | [d5k23e5Swp](https://openreview.net/forum?id=d5k23e5Swp) (truy vấn 1, 8); [zvcXTo9sC0](https://openreview.net/forum?id=zvcXTo9sC0) (truy vấn 8), tra 2026-12-23 | Gộp được với NL4 bên llm-nli (cùng quy trình thu nhiều nhãn). Chi phí chủ yếu là công gán nhãn |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
