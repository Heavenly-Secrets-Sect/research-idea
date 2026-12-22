---
title: Gap của LLM trên đồ thị và GraphRAG
type: gap-analysis
topic: graph-learning/graph-llm
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: LLM trên đồ thị, graph foundation model và GraphRAG

**Phạm vi đã tra (2026-12-22):** 4 lần web search (GraphRAG so với RAG thường; GFM và giới hạn suy luận đồ thị của LLM 2026; chi phí dựng KG và chất lượng trích xuất; privacy của GraphRAG) cộng đối chiếu khoảng 25 arXiv ID qua arXiv API (đọc abstract). Chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| LLM có giải được bài toán đồ thị mô tả bằng văn bản không, và cách mã hóa đồ thị ảnh hưởng ra sao? | Đã lấp | NLGraph (2305.10037), Talk like a Graph (2310.04560), 2509.24260 |
| Benchmark suy luận đồ thị cũ có đánh giá đúng LLM không? | Lấp một phần | 2509.24260 (mô hình bị đánh giá thấp do cách prompt), GraphARC (2605.31031) |
| GFM có chuyển giao qua miền và định dạng đồ thị không? | Lấp một phần | 2603.10033, LangGFM (2410.14961) |
| Khi nào GraphRAG hơn RAG thường? | Lấp một phần | 2502.11371, 2506.05690 |
| Chi phí dựng đồ thị có đáng không? | Lấp một phần | EffiRAG (2609.18099); các hệ rẻ hơn như LightRAG (2410.05779) |
| GraphRAG có rò rỉ dữ liệu có cấu trúc không? | Đã lấp (phía tấn công) | 2508.17222, GraphSteal (2605.28645) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **GR1** | **GraphRAG trên văn bản tiếng Việt với LLM mở cỡ nhỏ.** Chất lượng KG do LLM 7–8B trích từ tiếng Việt (tách từ, tên riêng, đồng tham chiếu) và lợi ích của GraphRAG so với RAG thường có còn giữ khi KG nhiễu không? | Các so sánh RAG/GraphRAG đã tra dùng dữ liệu tiếng Anh và LLM mạnh. Dựa trên các search ngày 2026-12-22 (GraphRAG evaluation, chi phí dựng KG), chưa thấy nghiên cứu GraphRAG cho tiếng Việt trong các nguồn đã tra | chưa viết |
| **GR2** | **Thiên lệch giám khảo khi chấm GraphRAG.** Ưu thế của GraphRAG trên câu hỏi toàn cục có một phần đến từ việc LLM-as-judge thích câu trả lời dài, đa dạng không? So chấm bằng judge với chấm bằng ground truth tất định (kiểu RIKER) trên cùng hệ thống | 2502.11371 có nhắc "evaluation biases". RIKER tạo được ground truth tất định. Snippet search nói RIKER thấy GraphRAG dựa cộng đồng thường kém RAG khi chấm bằng ground truth (chưa xác minh trong abstract). Chưa thấy nghiên cứu tách riêng phần chênh do judge trong các nguồn đã tra | chưa viết |
| **GR3** | **Phòng thủ privacy cho GraphRAG ở mức cấu trúc.** Ví dụ giới hạn số bước duyệt đồ thị mỗi truy vấn, làm nhiễu cấu trúc, phát hiện chuỗi truy vấn kiểu duyệt (traversal) | GraphSteal báo cáo guardrail hiện có phòng thủ kém. Các bài đã tra tập trung vào tấn công; chưa thấy phòng thủ được đánh giá có hệ thống trong các nguồn đã tra | chưa viết |
| GR4 | **Suy luận đồ thị trên đồ thị thật thay vì đồ thị ngẫu nhiên tổng hợp.** Mô hình có giải được khi đồ thị là KG thật có tên thực thể quen thuộc (dễ dùng kiến thức nhớ sẵn thay vì suy luận)? | Benchmark đã tra (NLGraph, GraphAlgorithm) phần lớn dùng đồ thị tổng hợp hoặc bài thi lập trình. Cần tra thêm ở `scoping` | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| GR1 GraphRAG tiếng Việt | Cao | Thấp–trung bình (LLM mở lượng tử hóa trên 1–2 GPU tiêu dùng; kho văn bản công khai như Wikipedia tiếng Việt, văn bản pháp luật công khai) | **Hướng chính**, đúng thế mạnh của nhóm |
| GR2 Thiên lệch judge | Cao | Thấp (tái dùng hệ GraphRAG mã mở, chỉ thay cách chấm) | **Làm trước**: nhanh có kết quả, nối với llm-as-judge |
| GR3 Phòng thủ privacy | Trung bình–cao | Trung bình | Gộp với rag-privacy; chỉ chạy trên hệ tự dựng và dữ liệu công khai |
| GR4 Đồ thị thật | Trung bình | Thấp | Cần tra thêm trước khi chốt |
