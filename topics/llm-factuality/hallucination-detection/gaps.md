---
title: Gap của phát hiện và giảm hallucination
type: gap-analysis
topic: llm-factuality/hallucination-detection
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: phát hiện và giảm hallucination ở LLM văn bản

**Phạm vi đã tra (2026-12-22):** 6 lần web search (semantic entropy và semantic entropy probe, probe trạng thái bên trong cho văn bản dài, "Why Language Models Hallucinate", reasoning model và hallucination, hallucination đa ngôn ngữ và tiếng Việt, faithfulness của trích dẫn) và mở trang arXiv abs của phần lớn bài trong README. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Phát hiện hallucination black-box bằng lấy nhiều mẫu | Đã lấp | SelfCheckGPT 2303.08896, semantic entropy (Nature 2024) |
| Probe rẻ thay cho lấy nhiều mẫu | Đã lấp (tiếng Anh) | 2406.15927, 2509.03531 |
| Probe có tổng quát hóa ngoài phân phối không | Đang tranh luận | 2509.19372 (không), 2509.03531 (chuyển từ dài sang ngắn được) |
| RL cho suy luận có làm tăng hallucination không | Đã lấp | 2505.24630, 2505.23646 |
| Trích dẫn đúng nhưng không faithful (post-rationalization) | Đã lấp (tiếng Anh) | 2412.18004, 2609.23053 |
| Detector có giảm hiệu năng ở ngôn ngữ ít tài nguyên không | Lấp một phần | 2601.16766 (không rõ có tiếng Việt) |
| Benchmark và shared task tiếng Việt | Đã có | ViHallu 2601.04711 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **HD1** | **Probe trạng thái bên trong cho tiếng Việt và chuyển ngôn ngữ Anh sang Việt.** Huấn luyện probe trên dữ liệu tiếng Anh (ví dụ của 2509.03531), thử trên ViHallu hoặc dữ liệu tiếng Việt tự sinh bằng mô hình mở 7–14B. Đo cần bao nhiêu nhãn tiếng Việt để hết hỏng khi chuyển ngôn ngữ | 2601.16766 nói chuyển ngôn ngữ hỏng nếu không có giám sát trong ngôn ngữ đích, nhưng abstract chỉ nêu tiếng Bengal. Theo abstract, hệ thắng ViHallu dùng prompting và ensemble, không thấy phương pháp white-box. Chưa thấy trong các nguồn đã tra (search 2026-12-22: "multilingual hallucination detection low-resource Vietnamese", "internal states probes long-form") | chưa viết |
| **HD2** | **Semantic entropy khi bước gom cụm theo nghĩa bằng tiếng Việt yếu.** Semantic entropy cần mô hình NLI để quyết định hai câu cùng nghĩa. Với tiếng Việt, NLI kém hơn có làm detector kém đi không, và thay bằng LLM judge hay embedding thì sao | Các bài semantic entropy đã tra đều trên tiếng Anh. Chưa thấy phân tích độ nhạy theo chất lượng NLI ở ngôn ngữ khác trong các nguồn đã tra (2026-12-22) | chưa viết |
| **HD3** | **Faithfulness của trích dẫn trong RAG tiếng Việt.** Nhân giao thức post-rationalization của 2609.23053 (đã chạy trên GPU Kaggle) sang câu hỏi tiếng Việt, ví dụ Wikipedia tiếng Việt hoặc văn bản pháp luật | Hai bài đo post-rationalization đều trên dữ liệu tiếng Anh, theo abstract. Chưa thấy bài tiếng Việt trong các nguồn đã tra (search 2026-12-22: "citation faithfulness attribution post-rationalization") | chưa viết |
| **HD4** | **Phát hiện hallucination ngay trong trace suy luận của reasoning model mở.** Dùng probe mức token để báo lỗi sự thật giữa chừng chuỗi suy nghĩ dài, và thử dừng hoặc quay lui sớm | 2509.03531 cho thấy probe bắt được lỗi trong bài toán suy luận, nhưng không nhắm vào trace thinking. FSPO (2505.24630) can thiệp lúc huấn luyện, không phải lúc suy luận. Dựa trên search 2026-12-22, cần tra kỹ hơn vì hướng này nhiều người làm | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| HD1 Probe tiếng Việt và chuyển ngôn ngữ | Cao | Thấp–trung bình: lấy hidden state của mô hình 7–14B, huấn luyện probe trên CPU hoặc một GPU | **Hướng chính**. Có sẵn dữ liệu ViHallu (cần kiểm tra mô hình nào đã sinh câu trả lời) |
| HD3 Trích dẫn tiếng Việt | Trung bình–cao | Thấp: giao thức đã chạy trên Kaggle | **Làm trước**: nhân bản có kiểm soát, nhanh có kết quả |
| HD2 Semantic entropy và NLI tiếng Việt | Trung bình | Thấp–trung bình (nhiều mẫu mỗi câu hỏi) | Nối với llm-nli |
| HD4 Hallucination trong trace | Trung bình (dễ đã có người làm) | Trung bình | Tra novelty kỹ trước khi đầu tư |
