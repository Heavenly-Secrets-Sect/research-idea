---
title: "Chủ đề: RAG privacy (và mở rộng sang agent, MCP)"
type: topic
topic: llm-security-privacy/rag-privacy
status: active
owner:
date: 2026-12-22
---

# RAG privacy

Hệ thống LLM lấy dữ liệu ngoài vào context: RAG, agent memory, và MCP (Model Context Protocol, giao thức chuẩn để LLM host gọi tool và đọc resource từ server bên ngoài). Chủ đề này hỏi ba câu: (a) dữ liệu ngoài đó có bị trích ra không, (b) nó ảnh hưởng thế nào tới rò rỉ dữ liệu huấn luyện, (c) phòng thủ ra sao.

## Seed paper
- [Zeng et al., 2024: The Good and The Bad](papers/zeng-2024-rag-privacy.md)

## Bản đồ công trình liên quan (cập nhật sau đợt đào sâu 2026-12-22; chi tiết ở mục Đào sâu của từng idea)

| Nhánh | Công trình |
|---|---|
| Trích xuất kho RAG | Zeng et al. 2024 (seed); [RAG-Thief / CopyBreakRAG](https://arxiv.org/abs/2411.14110); [Fine-grained extraction via knowledge asymmetry (ICLR 2026)](https://arxiv.org/abs/2507.23229); [ALDEN](https://arxiv.org/abs/2605.18762); [LeakDojo, Findings ACL 2026](https://arxiv.org/abs/2605.05818) (code Apache-2.0); [Benchmark KDD 2026](https://arxiv.org/abs/2602.09319) |
| Rò rỉ ngữ nghĩa | [Survey 2610.30193](https://arxiv.org/abs/2610.30193) (đo theo fact, có đối chiếu với người) |
| Memorization dưới context | [Khaderi et al. 2611.28748](https://arxiv.org/abs/2611.28748); [Satvaty et al., EMNLP 2026](https://aclanthology.org/2026.emnlp-main.2228/) |
| Membership inference | [Is My Data in Your Retrieval Database?](https://arxiv.org/abs/2405.20446); [DCMI](https://arxiv.org/abs/2509.06026); [MEntA, USENIX Security 2026](https://www.usenix.org/system/files/usenixsecurity26-nguyen-nguyen.pdf); [phòng thủ MIA](https://arxiv.org/abs/2505.22061) |
| Phòng thủ | [DP-RAG](https://arxiv.org/abs/2412.19291); [DP-SynRAG](https://arxiv.org/abs/2510.06719); [RAG-CT](https://arxiv.org/abs/2609.16095) |
| Tổng quan, threat model | [SoK RAG privacy](https://arxiv.org/abs/2601.03979); [Formalizing RAG threat model](https://arxiv.org/abs/2509.20324) |
| Agent memory | [MEXTRA, ACL 2025](https://aclanthology.org/2025.acl-long.1227/); [Persistence-based memory extraction](https://arxiv.org/abs/2607.23444) |
| MCP và agent tool | [ToolSiphon](https://arxiv.org/abs/2608.30288); [The Stochastic Deputy](https://arxiv.org/abs/2609.14780); [MCPHunt, NeurIPS 2026 D&B](https://arxiv.org/abs/2604.27819); [MCP-UPD / Parasitic Toolchain](https://arxiv.org/abs/2509.06572); [MCIP](https://arxiv.org/abs/2505.14590) (benchmark phân loại rủi ro); [MCPSecBench](https://arxiv.org/abs/2508.13220); [MSB](https://arxiv.org/abs/2510.15994) |
| Đa ngôn ngữ | [Li, Fan, Zhuang, MeLLM 2026](https://aclanthology.org/2026.mellm-1.28/) (kho tiếng Anh, en/zh/de/ar/sw); [arXiv 2608.20351](https://arxiv.org/abs/2608.20351) |

## Gap và idea
- [gaps.md](gaps.md): danh sách gap, trạng thái và thứ tự ưu tiên.
- Idea:
  1. [MCP query-only extraction](ideas/01-mcp-query-only-extraction.md): `scoping`, gộp với 02 (paper P-A)
  2. [Rò rỉ chéo giữa các MCP server](ideas/02-mcp-cross-server-bleed.md): `scoping`, dẫn paper P-A
  3. [Làm lại RQ2 trên corpus mở](ideas/03-rq2-revisited-open-corpus.md): `scoping` (P-D)
  4. [Metric rò rỉ ngữ nghĩa](ideas/04-semantic-leakage-metric.md): `scoping`, thành phần đo của 05
  5. [Phòng thủ dưới attacker thích nghi](ideas/05-adaptive-attack-defense-budget.md): `scoping` (P-C)
  6. [RAG privacy tiếng Việt](ideas/06-vietnamese-rag-privacy.md): `scoping`, **làm trước** (P-B)

## Dữ liệu công khai dùng được
Enron Email, HealthcareMagic-101 / ChatDoctor, wikitext-103, w3c-email (đều dùng trong seed paper). Corpus mở của Pile / Dolma để kiểm tra memorization (Pythia, OLMo).

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`, venueid `ICLR.cc/2027/Conference/Submission` và `aclweb.org/ACL/ARR/2026/October/Submission`) và arXiv API (bài nộp 2026-10-01 → 2026-12-23, đọc cả comment). Truy vấn ghi ở [gaps.md](gaps.md), mục C. **Mọi bài dưới đây chưa qua bình duyệt xong, kết quả có thể đổi.** Bài ẩn danh nên không ghi tác giả. Chỉ đọc abstract. Mục này chỉ thêm, không thay bảng và kết luận ở trên.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Trích xuất kho RAG | [SILK: Semantic Network-Driven Iterative Query Rewriting for RAG Knowledge Extraction](https://openreview.net/forum?id=xjrBG9BvCj) | ICLR 2027 submission, đang review | Trích xuất ngầm qua câu hỏi lành. Tách phản hồi thành atomic claim để đo lượng kiến thức thu được; một shadow intent detector làm ràng buộc cứng để loại câu hỏi dễ bị chặn; beam search có judge viết lại câu hỏi. Hơn 6 baseline dưới nhiều phòng thủ và cấu hình RAG, tăng tỷ lệ rò trung bình 17% so với phương pháp ngầm tốt nhất |
| Trích xuất kho RAG | [GE³: Grounded Exploitation–Exploration Extraction from Black-Box RAG Systems](https://openreview.net/forum?id=XbRhpxrxLY) | ICLR 2027 submission, đang review | Sinh câu hỏi tấn công từ chính phản hồi để tránh trôi ngữ nghĩa. Kênh rò mới "Echo Knowledge Overflow": đoạn đã truy xuất nhưng không dùng trong câu trả lời lộ ra qua chỉ dẫn viết tiếp. Retrieval Coverage Rate trung bình 0.847 trên mô hình chạy cục bộ, 4 corpus, 12 LLM nạn nhân |
| Membership inference | [When Similarity Misleads: Query Perturbation for Robust MIA in RAG (QP-MIA)](https://openreview.net/forum?id=jStvWPI3DI) | ICLR 2027 submission, đang review | Tài liệu không phải thành viên nhưng tương tự vẫn giúp trả lời đúng nên gây dương tính giả. QP-MIA ghép nhiều câu hỏi điền chỗ trống, thay và đảo một phần, so phản hồi của hai tổ hợp chồng lấn |
| Privacy agent, không attacker | [Contextual Privacy in Agentic Workflows is a Systems Problem: Σ-Bench, PrivacyTrace, PrivacyTraceGuard](https://openreview.net/forum?id=T1zcJOQFMQ) | ICLR 2027 submission, đang review | 677 tình huống đời thường; đồ thị luồng có kiểu ghi mọi vi phạm qua 4 giai đoạn thực thi. Trên 16 agent frontier (85 tình huống): vi phạm trong pipeline 83–99% lượt chạy, rò ở đầu ra 33–55%. Guard lọc giảm rò đầu ra từ 43.8% xuống 17.1% (chặn: 6.7%) nhưng vi phạm pipeline vẫn 80.1% và 77.5% |
| MCP, người quan sát | [How Much Can Tool Calls Reveal About You? Privacy Leakage from Tool-Call Traces](https://openreview.net/forum?id=TtqGmGxqUR) | ICLR 2027 submission, đang review | Benchmark (cũng tên PrivacyTrace, khác bài trên): 1.000 hồ sơ tổng hợp, 4.000 trajectory, tool thật từ 25 MCP server. Suy hồ sơ người dùng từ trace: 26.25% thành công so với 17.97% khi LLM đoán; tham số và kết quả tool là bằng chứng chính; nối trace qua phiên làm tăng rủi ro |
| MCP gateway | [GatewayBench: Unified Capability and Security Evaluation Platform for MCP Gateways](https://openreview.net/forum?id=fhlLDg6Wpm) | ICLR 2027 submission, đang review | 524 tác vụ, 6 lĩnh vực, 11.118 tool thật từ 251 MCP server. So gateway phẳng (đưa hết tool) và phân cấp (meta-tool tìm tool); tiêm có kiểm soát tool không liên quan để quét kích thước bề mặt tool; đo năng lực, hiệu quả, an ninh |
| Đa agent, dài hạn | [MAPLEBench: Multi-Agent Privacy in Long-horizon Executions](https://openreview.net/forum?id=j9h78nIjBc) | ICLR 2027 submission, đang review | 51 tác vụ, sandbox có tool thật, có agent bên thứ ba đối kháng. Thông tin nhạy cảm hay xuất hiện lại sau thời gian dài; chỉ dẫn tăng cường privacy không giảm rò đều đặn, có khi làm tệ hơn |
| Phòng thủ | [Private Retrieval Augmented Generation via Random Projection](https://openreview.net/forum?id=VQRlqYgSas) (arXiv 2610.22297) | ARR Oct 2026 submission (công khai trên OpenReview); arXiv 2026-10 không ghi venue | Chiếu ngẫu nhiên cùng một ma trận cho embedding kho và câu hỏi; giữ độ tương tự có chứng minh. Truy xuất và sinh tốt hơn các phương pháp DP, privacy thực nghiệm tương đương dưới "strong attack models" |
| Tấn công chuỗi cung ứng | [RAGLeak: Supply-Chain Privacy Backdoors in RAG](https://openreview.net/forum?id=U6jC3q5dFb) (arXiv 2610.25937) | ARR Oct 2026 submission (công khai trên OpenReview); arXiv 2026-10 không ghi venue | Backdoor privacy cài từ chuỗi cung ứng, tách việc rò thông tin khỏi việc chép nguyên văn tài liệu đã truy xuất để vừa trung thực vừa khó phát hiện |
| Agent memory | [ADAM: A Systematic Data Extraction Attack on Agent Memory via Adaptive Querying](https://openreview.net/forum?id=qGmAsdVuTU) | ARR Oct 2026 submission (công khai trên OpenReview) | Ước lượng phân phối dữ liệu trong memory của agent, chọn câu hỏi theo entropy; nhắm vào ASR thấp của tấn công memory hiện có |
| DP-RAG, kế toán privacy | [From One Query to Many: A Critical Survey of Privacy Accounting in RAG, arXiv 2610.21245](https://arxiv.org/abs/2610.21245) | arXiv 2026-10 (v2), comment trống, chưa thấy venue | ε báo cho một câu trả lời không mô tả mất privacy qua nhiều câu hỏi; cùng ε có thể là bảo đảm khác nhau tùy đơn vị dữ liệu được bảo vệ, khung thời gian kế toán, đầu ra quan sát được. Chia phương pháp thành privatize lúc truy vấn, kế toán nhiều truy vấn, privatize corpus một lần |
| PII đa ngôn ngữ | [DARE: Efficient Multilingual PII Detection](https://openreview.net/forum?id=0PwKGIID1r) | ICLR 2027 submission, đang review | Encoder hai chiều 300M tham số phát hiện PII đa ngôn ngữ, huấn luyện trên hỗn hợp dữ liệu công khai nhiều ngôn ngữ và nhiều lược đồ nhãn; vượt các mô hình PII mở. Abstract không liệt kê ngôn ngữ |
