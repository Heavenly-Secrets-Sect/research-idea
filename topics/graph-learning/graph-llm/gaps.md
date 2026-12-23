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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23)**, OpenReview API `/notes/search`, `venueid=ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn, đọc title rồi đọc abstract các bài liên quan:
(1) "GraphRAG" (API báo 28 kết quả khớp); (2) "knowledge graph retrieval-augmented generation evaluation"; (3) "graph foundation model"; (4) "LLM graph reasoning benchmark"; (5) "GraphRAG privacy attack".
Thêm (6) "GraphRAG" với `venueid=aclweb.org/ACL/ARR/2026/October/Submission` (API báo 7 kết quả khớp, chỉ bài công khai).
Lọc thêm trên toàn bộ kết quả đã tải: không note GraphRAG nào có chữ "Vietnam"/"Vietnamese", và không note GraphRAG nào nhắc LLM-as-judge hay "judge bias" trong abstract (RegBench có dùng một judge độc lập để kiểm thứ hạng). Truy vấn arXiv API (`abs:Vietnamese AND abs:GraphRAG`) bị lỗi HTTP 429 trong phiên tra nên **chưa có kết quả arXiv**. Bài đang review chưa qua bình duyệt, kết luận có thể đổi.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| GR1 GraphRAG tiếng Việt với LLM mở nhỏ | **Vẫn mở** | [CoverKG](https://openreview.net/forum?id=rRxWDAkJLt); [CrossAug](https://openreview.net/forum?id=ArgyzOhldB); [InterveneRAG](https://openreview.net/forum?id=2Vgdn8RN2k) | Không thấy GraphRAG cho tiếng Việt hay ngôn ngữ ngoài tiếng Anh. Ba bài cho công cụ đo chất lượng KG dùng được: độ phủ/độ gọn (CoverKG), quan hệ xuyên chunk bị bỏ sót (CrossAug), và recoverability theo khâu (InterveneRAG). Phát hiện của InterveneRAG (đồ thị chứa ~95% sự kiện cần, lỗi ở khâu chọn bằng chứng) gợi ý GR1 phải tách lỗi trích KG tiếng Việt khỏi lỗi truy xuất, không nên chỉ đo chất lượng KG |
| GR2 Thiên lệch giám khảo khi chấm GraphRAG | **Vẫn mở** | [RegBench](https://openreview.net/forum?id=5vQJjLkFi8) (bằng chứng phụ) | Không thấy bài nào tách phần chênh do judge. RegBench chấm strict accuracy dựa trên mệnh đề nguyên tử và thấy GraphRAG local search kém BM25 16–18 điểm; đây thêm một điểm dữ liệu "chấm bằng ground truth thì GraphRAG không hơn", hỗ trợ giả thuyết của GR2 nhưng không làm thay GR2. [When Do Graphs Help Retrieval Agents?](https://openreview.net/forum?id=SbxhdU0FX0) (ARR Oct 2026 submission, công khai trên OpenReview) ghi nhận đánh giá agentic GraphRAG hiện có không khớp ngân sách lời gọi/token với baseline phẳng; GR2 nên kiểm soát cả ngân sách lẫn judge, vì hai nguồn chênh này có thể chồng nhau |
| GR3 Phòng thủ privacy cho GraphRAG ở mức cấu trúc | **Bị đe dọa một phần** | [ProvPatch](https://openreview.net/forum?id=mVRZ9YOWyo); [SPriF](https://openreview.net/forum?id=WgQlxdQzwM); [DIVER](https://openreview.net/forum?id=4gec4slkyN); [SafeG](https://openreview.net/forum?id=UH3WPqYlrS) | ProvPatch là phòng thủ ở mức chỉ mục/cấu trúc (sinh lại artifact theo nguồn), có đánh giá dưới tấn công thích nghi nhiều lượt. SPriF đo rủi ro theo lịch sử hội thoại, gần với ý "phát hiện chuỗi truy vấn kiểu duyệt". DIVER là tấn công trích KG mạnh hơn để làm đối thủ. Phần còn mở: giới hạn số bước duyệt mỗi truy vấn, làm nhiễu cấu trúc, và phát hiện chuỗi truy vấn kiểu DIVER; phải so với ProvPatch. SafeG là phòng thủ poisoning, khác mục tiêu (toàn vẹn chứ không phải bí mật) |
| GR4 Suy luận trên đồ thị thật, tên thực thể quen thuộc | **Vẫn mở** | [Quantifying Graph Structural Memorization](https://openreview.net/forum?id=iACQf5tnua); [GraphTraceBench](https://openreview.net/forum?id=7tOZWA8N3d) | GraphTraceBench vẫn là đồ thị tổng hợp. iACQf5tnua cho thấy LLM ghi nhớ được cấu trúc đồ thị theo mức phơi nhiễm, một cơ chế "nhớ thay vì suy luận" đúng như GR4 lo ngại, nhưng xét đồ thị được đưa vào huấn luyện, không phải KG thật có tên thực thể nổi tiếng trong pretrain. Khung so "đồ thị đã thấy vs chưa thấy" của họ dùng lại được cho GR4 |
| **GR5 (mới)** GraphRAG trên văn bản pháp luật tiếng Việt có tham chiếu chéo | Mới, gợi ra từ bài đang review | [RegBench](https://openreview.net/forum?id=5vQJjLkFi8) | Văn bản quy phạm tiếng Việt dẫn chiếu dày đặc ("theo quy định tại khoản 2 Điều 5..."). RegBench cho thấy với văn bản quy phạm tiếng Anh, GraphRAG local search còn kém BM25. Câu hỏi: đồ thị dựng **trực tiếp từ cấu trúc dẫn chiếu** (không cần LLM trích) có hơn BM25 và GraphRAG trích bằng LLM trên luật Việt Nam công khai không. Rẻ hơn GR1 vì đồ thị dẫn chiếu trích được bằng luật; dùng chung dữ liệu với GR1. Chưa thấy trong 5 truy vấn trên (tra 2026-12-23) |

Chủ đề chưa có thư mục `ideas/`, nên không có file idea nào bị ảnh hưởng.
