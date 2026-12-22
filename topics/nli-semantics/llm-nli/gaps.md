---
title: Gap của NLI trong kỷ nguyên LLM
type: gap-analysis
topic: nli-semantics/llm-nli
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: NLI trong kỷ nguyên LLM

**Phạm vi đã tra (2026-12-22):** 8 lần web search và 7 lần mở trang arXiv hoặc ACL Anthology, đọc abstract và snippet. Chưa đọc toàn văn bài nào. Các truy vấn gồm: AlignScore, MiniCheck, SummaC, ViNLI, độ bền và artifact của LLM trên NLI (2024–2025), human label variation và ChaosNLI (2024–2025), factual consistency và hallucination detection đa ngôn ngữ cho ngôn ngữ ít tài nguyên (2025), LLM suy luận NLI bằng reinforcement learning (2025–2026). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Mô hình NLI có dùng được để chấm factual consistency không? | Đã lấp (tiếng Anh) | SummaC 2111.09525, AlignScore 2305.16739, MiniCheck 2404.10774 |
| Checker nhỏ có đuổi kịp LLM lớn không? | Đã lấp (tiếng Anh) | AlignScore, MiniCheck |
| Metric NLI có chạy được cho ngôn ngữ khác tiếng Anh không? | Lấp một phần (câu trả lời: kém ở ngôn ngữ ít tài nguyên) | Kang et al. 2402.10496 |
| Tinh chỉnh LLM cho NLI có hại OOD không, làm sao giảm? | Lấp một phần | Stacey et al. 2505.20209 |
| Benchmark NLI đã bão hòa với LLM chưa? | Lấp một phần | FactNLI (Findings EMNLP 2026) |
| GRPO cho NLI ở mô hình mở 7–32B | Đã lấp (tiếng Anh, có ANLI) | 2504.18376 |
| LLM có tái tạo được phân phối nhãn của người trên NLI không? | Lấp một phần (tiếng Anh) | 2412.13942, Kulmizev et al. ACL 2026 |
| Benchmark NLI tiếng Việt, kể cả đối kháng | Đã có | ViNLI, ViANLI 2406.17716, ViHealthNLI (chưa xác minh) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **NL1** | **Checker factual consistency cho tiếng Việt kiểu MiniCheck.** Sinh dữ liệu lỗi sự thật tổng hợp bằng LLM mở trên văn bản tiếng Việt, cộng ViNLI/ViANLI, huấn luyện checker nhỏ (PhoBERT, ViT5, hay LLM 1–3B); dựng bộ test grounding tiếng Việt nhỏ có nhãn người | Kang et al. cho thấy metric NLI thất bại ở ngôn ngữ ít tài nguyên. Trong các nguồn đã tra ngày 2026-12-22 (truy vấn "multilingual factual consistency hallucination detection NLI non-English low-resource 2025", "ViNLI"), chưa thấy checker hay benchmark grounding cho tiếng Việt | chưa viết |
| **NL2** | **GRPO cho NLI tiếng Việt và chuyển giao sang ViANLI.** Lặp công thức của 2504.18376 trên ViNLI, đo trên ViANLI và tập ngoài miền (ViHealthNLI) | 2504.18376 làm trên tiếng Anh. ViANLI mới thử XLM-R và NLIMoE. Chưa thấy trong các nguồn đã tra bài RLVR cho NLI tiếng Việt | chưa viết |
| **NL3** | **Checker nhỏ trước premise dài nhiều sự kiện.** Đo AlignScore, MiniCheck và LLM 7–32B trên dữ liệu kiểu FactNLI (premise được ghép thêm sự kiện) | FactNLI chỉ báo mức giảm cho LLM. Chưa thấy trong các abstract đã tra đánh giá các checker nhỏ trên dữ liệu này, trong khi checker nhỏ hay được dùng để kiểm câu trả lời RAG dài | chưa viết |
| **NL4** | **Human label variation cho NLI tiếng Việt.** Thu nhiều nhãn người trên một tập nhỏ của ViNLI, so với phân phối từ ensemble LLM (theo cách của Kulmizev et al.) | Các bài HLV đã tra dùng ChaosNLI và dữ liệu tiếng Anh. Chưa thấy trong các nguồn đã tra một tập NLI tiếng Việt có nhiều nhãn mỗi mẫu | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| NL1 Checker tiếng Việt | Cao | Trung bình (sinh dữ liệu bằng LLM mở, huấn luyện mô hình dưới 1B, cần vài trăm nhãn người cho test) | **Hướng chính**: có ích ngay cho đánh giá RAG và hallucination tiếng Việt |
| NL3 Checker trước premise dài | Trung bình–cao | Thấp (chỉ inference, mô hình và dữ liệu có sẵn nếu FactNLI công bố data) | **Làm trước**: nhanh, cần kiểm FactNLI có công bố data không |
| NL2 GRPO cho NLI tiếng Việt | Trung bình | Trung bình (GRPO 7B với LoRA; bài gốc cho thấy 32B AWQ vừa 22GB) | Làm khi đã có hạ tầng GRPO dùng chung với IE3 và AB4 |
| NL4 HLV tiếng Việt | Trung bình | Thấp về GPU, tốn công gán nhãn người | Hợp workshop, cần quy trình đạo đức khi thu nhãn |
