---
title: "Chủ đề: LLM trên đồ thị, graph foundation model và GraphRAG"
type: topic
topic: graph-learning/graph-llm
status: active
owner:
date: 2026-12-22
---

# LLM trên đồ thị, graph foundation model và GraphRAG

- **LLM trên đồ thị:** cho LLM đọc đồ thị (dưới dạng văn bản liệt kê cạnh, hoặc qua embedding từ **GNN**, graph neural network) để giải bài toán đồ thị (đường đi ngắn nhất, chu trình) hay tác vụ học trên đồ thị (phân loại nút, dự đoán liên kết).
- **Graph foundation model (GFM):** mô hình pretrain trên nhiều đồ thị khác miền, chuyển giao sang đồ thị và tác vụ mới. Khó ở chỗ mỗi đồ thị có tập nút, cạnh, thuộc tính riêng, không có "từ vựng chung" như văn bản.
- **GraphRAG:** biến thể của **RAG** (retrieval-augmented generation, truy xuất tài liệu rồi sinh câu trả lời) trong đó LLM trích **knowledge graph** (KG, đồ thị tri thức: thực thể và quan hệ) từ kho văn bản, rồi truy xuất theo cấu trúc đồ thị, ví dụ theo cộng đồng (community) để trả lời câu hỏi bao quát cả kho.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22 (web search và arXiv API), chủ yếu đọc abstract. Các arXiv ID đã được đối chiếu tiêu đề và ngày đăng qua arXiv API ngày 2026-12-22, trừ chỗ ghi "(chưa xác minh)". Lưu ý: có **hai** bài cùng dùng tên "GraphRAG-Bench" (2506.05690 và 2506.02404), khi trích phải ghi rõ ID.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| LLM giải bài toán đồ thị | [NLGraph, NeurIPS 2023 spotlight, arXiv 2305.10037](https://arxiv.org/abs/2305.10037); [Talk like a Graph, arXiv 2310.04560](https://arxiv.org/abs/2310.04560) (ICLR 2024 theo hiểu biết chung, chưa xác minh venue) | Benchmark bài toán đồ thị mô tả bằng ngôn ngữ tự nhiên. Cách mã hóa đồ thị thành văn bản (graph encoding) ảnh hưởng mạnh tới kết quả |
| LLM giải bài toán đồ thị | [Rethinking and Benchmarking LLMs for Graph Reasoning, arXiv 2509.24260](https://arxiv.org/abs/2509.24260); [GraphARC, KDD 2026 D&B, arXiv 2605.31031](https://arxiv.org/abs/2605.31031) | 2509.24260: mô hình gốc bị đánh giá thấp; khi chuyển từ "mô phỏng thuật toán" sang "thiết kế thuật toán rồi viết code", gần như giải hết benchmark cũ; đề xuất GraphAlgorithm (239 bài, 3.041 instance). GraphARC: abstract reasoning kiểu ARC trên đồ thị |
| Ghép GNN với LLM | [GraphGPT, SIGIR 2024, arXiv 2310.13023](https://arxiv.org/abs/2310.13023); [LLaGA, arXiv 2402.08170](https://arxiv.org/abs/2402.08170) | Graph instruction tuning: chiếu cấu trúc đồ thị vào không gian token của LLM để làm tác vụ trên nút và cạnh |
| Graph foundation model | [GFM: Concepts, Opportunities and Challenges, TPAMI 2025, arXiv 2310.11829](https://arxiv.org/abs/2310.11829); [Position: GFMs are Already Here, arXiv 2402.02216](https://arxiv.org/abs/2402.02216); [ULTRA, ICLR 2024, arXiv 2310.04562](https://arxiv.org/abs/2310.04562) | Survey và position định nghĩa GFM. ULTRA: foundation model cho suy luận trên KG, chạy trên KG có tập thực thể và quan hệ bất kỳ |
| Graph foundation model | [LangGFM, arXiv 2410.14961](https://arxiv.org/abs/2410.14961); [GFM benchmark, arXiv 2603.10033](https://arxiv.org/abs/2603.10033) | LangGFM: một LLM đơn thuần (đồ thị dạng văn bản) có thể là GFM mạnh, kèm GFMBench 26 dataset. 2603.10033: 8 GFM trên 33 dataset, tách dịch chuyển theo chủ đề (topic domain) và theo định dạng (format domain) |
| GraphRAG | [From Local to Global (Microsoft GraphRAG), arXiv 2404.16130](https://arxiv.org/abs/2404.16130); [LightRAG, arXiv 2410.05779](https://arxiv.org/abs/2410.05779); [HippoRAG, NeurIPS 2024, arXiv 2405.14831](https://arxiv.org/abs/2405.14831) | GraphRAG trả lời câu hỏi toàn cục ("chủ đề chính của kho là gì?") mà RAG thường không làm được. LightRAG làm nhẹ và nhanh hơn. HippoRAG lấy cảm hứng trí nhớ dài hạn của hồi hải mã |
| GraphRAG: tổng quan | [Graph RAG survey, arXiv 2408.08921](https://arxiv.org/abs/2408.08921) | Survey các thành phần: dựng đồ thị, truy xuất theo đồ thị, sinh câu trả lời |
| GraphRAG có thật sự hơn RAG? | [RAG vs. GraphRAG, arXiv 2502.11371](https://arxiv.org/abs/2502.11371); [When to use Graphs in RAG (GraphRAG-Bench), arXiv 2506.05690](https://arxiv.org/abs/2506.05690) (ICLR 2026 theo snippet, chưa xác minh) | Giao thức thống nhất, có phân tích failure mode và thiên lệch đánh giá. Theo snippet search (bản v3): GraphRAG hơn ở câu hỏi cần suy luận nhiều bước và tóm tắt cấp kho, RAG hơn ở chi tiết; kết quả phụ thuộc mạnh vào lựa chọn thiết kế (local hay global search). 2506.05690 xuất phát từ quan sát "GraphRAG thường kém RAG thường trên nhiều tác vụ thực tế" |
| GraphRAG: chi phí và đánh giá | [EffiRAG / When Is Graph Structure Worth Its Cost?, arXiv 2609.18099](https://arxiv.org/abs/2609.18099); [RIKER, arXiv 2601.08847](https://arxiv.org/abs/2601.08847) | EffiRAG (UltraDomain, 120 câu hỏi): được chọn hơn LightRAG-hybrid ở 93 câu, thua 7, hòa 20, và giảm 57% chi phí (0,952 xuống 0,408 USD; đánh giá theo câu trả lời "được ưa hơn"). RIKER sinh tài liệu từ ground truth đã biết để chấm điểm tất định, tránh thiên lệch của LLM-as-judge (dùng LLM làm giám khảo) |
| GraphRAG: privacy | [Exposing Privacy Risks in Graph RAG, arXiv 2508.17222](https://arxiv.org/abs/2508.17222); [GraphSteal, arXiv 2605.28645](https://arxiv.org/abs/2605.28645) | GraphRAG rò rỉ ít văn bản thô hơn nhưng lộ thực thể và quan hệ nhiều hơn RAG thường (theo snippet search của 2508.17222). GraphSteal: tương tác hộp đen dựng lại hơn 90% KG gốc; guardrail hiện có phòng thủ kém |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **RAG vs. GraphRAG (2502.11371)**: giao thức so sánh thống nhất, là khung chuẩn để đặt mọi thí nghiệm GraphRAG (GR1, GR2).
2. **Rethinking and Benchmarking LLMs for Graph Reasoning (2509.24260)**: chỉ ra benchmark cũ yếu hơn vẻ ngoài. Hợp cho nhóm muốn làm phản biện đánh giá, chi phí thấp.
3. **GraphSteal (2605.28645)**: nối thẳng với rag-privacy; là điểm xuất phát cho hướng phòng thủ (GR3).

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API `/notes/search` với `venueid=ICLR.cc/2027/Conference/Submission` và `venueid=aclweb.org/ACL/ARR/2026/October/Submission` (truy vấn ở [gaps.md](gaps.md), mục C). Có thử arXiv API nhưng bị lỗi HTTP 429 suốt phiên tra, nên bảng chưa có preprint arXiv. Forum id lấy từ kết quả API; venue ghi theo trường `venue` của note. Bài ẩn danh, không ghi tác giả. Chỉ đọc title và abstract. **Chưa qua bình duyệt: nội dung, số liệu và kết quả review đều có thể đổi.** Số liệu là số tác giả tự báo cáo trong abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| GraphRAG: chẩn đoán | [InterveneRAG](https://openreview.net/forum?id=2Vgdn8RN2k) | ICLR 2027 submission, đang review | Đo "recoverability": chất lượng câu trả lời đổi bao nhiêu khi sửa riêng từng khâu (dựng đồ thị, truy xuất, dùng bằng chứng). Đồ thị tự động đã chứa khoảng 95% sự kiện hỗ trợ được chú thích, nhưng chọn lại bằng chứng theo chú thích vẫn tăng F1 0.206–0.339: lỗi nằm ở chọn và trình bày bằng chứng nhiều hơn ở dựng đồ thị |
| GraphRAG có hơn RAG? | [RegBench](https://openreview.net/forum?id=5vQJjLkFi8) | ICLR 2027 submission, đang review | 827 câu hỏi chuyên gia trên văn bản quy phạm (DNV Ship Rules, Basel III 12 CFR 217) cần lần theo tham chiếu chéo. Hệ frontier đạt 17–49% và 17–57% strict accuracy. Giữ reader cố định: HippoRAG ngang BM25, local search của GraphRAG thấp hơn BM25 16–18 điểm |
| GraphRAG có hơn RAG? | [When Do Graphs Help Retrieval Agents?](https://openreview.net/forum?id=SbxhdU0FX0) | ARR Oct 2026 submission (công khai trên OpenReview) | Giả thuyết "relational state": đồ thị chỉ có giá trị riêng so với agent truy xuất phẳng khi quan hệ lập ở bước trước phải được giữ, cập nhật hoặc duyệt ở bước sau. Map 89 hệ agentic GraphRAG: các đánh giá hiện có không kiểm tra điều này và **không khớp ngân sách lời gọi hay token** với baseline phẳng; đề xuất giao thức 4 mức |
| GraphRAG: dựng KG | [CoverKG](https://openreview.net/forum?id=rRxWDAkJLt); [CrossAug](https://openreview.net/forum?id=ArgyzOhldB) | ICLR 2027 submission, đang review (cả hai) | CoverKG: reward độ phủ và độ gọn cho bộ trích KG bằng LLM, tính được cho từng chunk, tối ưu bằng RL. CrossAug: bổ sung quan hệ xuyên chunk mà trích theo chunk bỏ sót, dùng GNN chọn vùng cần bù rồi mới gọi LLM |
| GraphRAG: nhiều lượt | [Lost in Conversation or Lost in Translation?](https://openreview.net/forum?id=nIaEd5HBxx) | ICLR 2027 submission, đang review | Biến câu hỏi multi-hop thành hội thoại thiếu thông tin; 10 LLM × 8 hệ truy xuất (gồm GraphRAG), 1,5 triệu hội thoại mô phỏng: giảm tương đối tới 21%, độ thiếu tin cậy tăng 47% |
| GraphRAG: privacy | [Relational Metadata Leakage in GraphRAG (ProvPatch)](https://openreview.net/forum?id=mVRZ9YOWyo) | ICLR 2027 submission, đang review | GraphRAG tăng trích xuất chính xác 28.7 điểm so với dense RAG tương ứng, chủ yếu do "vật chất hóa" quan hệ thành artifact chỉ mục. ProvPatch lần theo nguồn và chỉ sinh lại artifact bị ảnh hưởng: trích xuất chính xác về 0 dưới tấn công thích nghi 5 lượt, chỉ tính lại 9.8–14.1% chỉ mục |
| GraphRAG: privacy | [Stateful Privacy-Utility Measurement (SPriF)](https://openreview.net/forum?id=WgQlxdQzwM) | ICLR 2027 submission, đang review | Bằng chứng hợp lệ cho câu trả lời hiện tại có thể lộ sự kiện cần bảo vệ khi ghép với các lượt trước. Khung offline so các lựa chọn bằng chứng theo trạng thái lịch sử, đo chi phí riêng tư và giá trị câu trả lời tách nhau; 8.206 phép biến đổi bằng chứng |
| GraphRAG: tấn công | [DIVER](https://openreview.net/forum?id=4gec4slkyN) | ICLR 2027 submission, đang review | Trích dần KG của hệ GraphRAG bằng truy vấn ưu tiên thực thể có độ đa dạng cấu trúc cao và vùng lân cận ít bị hỏi; thử trên kho y tế, tiểu thuyết, nông nghiệp |
| GraphRAG: poisoning | [TopoPoison](https://openreview.net/forum?id=QvcaNjWL5j); [SafeG](https://openreview.net/forum?id=UH3WPqYlrS) | ICLR 2027 submission, đang review (cả hai) | TopoPoison: poisoning hộp đen, chỉ thêm tài liệu, dựng lại đồ thị liên quan từ phản hồi. SafeG: phòng thủ suốt vòng đời KG, lọc tài liệu theo độ lệch cấu trúc khi cập nhật KG và kiểm tra độ tin cậy khi suy luận |
| Ghi nhớ cấu trúc đồ thị | [Quantifying Graph Structural Memorization in LLMs](https://openreview.net/forum?id=iACQf5tnua) | ICLR 2027 submission, đang review | Khung đánh giá kiểm soát mức phơi nhiễm: cấu trúc đồ thị càng dễ khôi phục khi LLM càng thấy đồ thị đó nhiều lúc huấn luyện; tấn công "training-graph stealing" hộp đen |
| LLM suy luận đồ thị | [GraphTraceBench](https://openreview.net/forum?id=7tOZWA8N3d) | ICLR 2027 submission, đang review | Benchmark tổng hợp cho suy luận đồ thị tầm xa (đi theo đường, BFS), điều khiển độc lập độ sâu, cỡ, nhiễu; hiệu năng giảm mạnh theo độ sâu, tổng quát hóa theo độ dài kém |
| Graph foundation model | [PairShift](https://openreview.net/forum?id=Np9WkgwUzT); [Pitfalls of Evaluating GFMs for Node Property Prediction](https://openreview.net/forum?id=JN45rEWurK) | ICLR 2027 submission, đang review (cả hai) | PairShift: cặp đồ thị cùng nút, khác mật độ cạnh; G2T-FM và GraphPFN thất bại chuyển giao trung bình 16–17 điểm. Pitfalls: chỉ ra các lỗi phổ biến khi đánh giá GFM (chọn dataset, metric, tổng hợp kết quả, tune baseline) |

## Liên hệ với chủ đề khác
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): GraphRAG mở thêm bề mặt rò rỉ có cấu trúc (thực thể, quan hệ) ngoài văn bản thô.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): kết quả GraphRAG trên câu hỏi mở thường chấm bằng LLM-as-judge (GR2).
- [llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): bước dựng KG trong GraphRAG chính là trích xuất thông tin bằng LLM.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): GraphRAG cho văn bản tiếng Việt (GR1).
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): bài toán đồ thị có đáp án kiểm chứng được, dùng làm phần thưởng có thể xác minh.
