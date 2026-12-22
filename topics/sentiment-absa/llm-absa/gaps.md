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
