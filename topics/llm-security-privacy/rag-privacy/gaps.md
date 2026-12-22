---
title: Gap của chủ đề RAG privacy (mở rộng sang agent và MCP)
type: gap-analysis
topic: llm-security-privacy/rag-privacy
status: draft
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
---

# Gap: RAG privacy → agent và MCP

**Phạm vi đã tra (2026-12-22):** tra nhanh bằng web search, đọc abstract và snippet, chưa đọc kỹ toàn văn. Mỗi gap ghi là "mở" cần kiểm tra novelty lại trước khi chốt (bước `scoping`), dùng Semantic Scholar, arXiv và ACL Anthology.

Trạng thái: **Đã lấp** (có công trình làm trực tiếp) · **Lấp một phần** · **Mở** (chưa thấy công trình làm trực tiếp trong lần tra này).

## A. Gap đã có người lấp (để biết đường tránh)

| Gap từ seed paper | Trạng thái | Công trình |
|---|---|---|
| Tấn công trích xuất mạnh hơn, tự động hóa ("có thể thiết kế command mạnh hơn") | Đã lấp | RAG-Thief, arXiv 2411.14110 (agent tự sinh query, trích hơn 70% kho); ALDEN, arXiv 2605.18762 (active learning); Chen et al., ICLR 2026 (knowledge asymmetry, arXiv 2507.23229) |
| Membership inference trên kho retrieval | Đã lấp | Anderson et al., arXiv 2405.20446; DCMI, arXiv 2509.06026; MEntA (USENIX Security 2026); phòng thủ dựa trên phát hiện, arXiv 2505.22061 |
| Phòng thủ bằng differential privacy (hạn chế số 3 của tác giả) | Lấp một phần | DP-RAG, arXiv 2412.19291; DP-SynRAG, arXiv 2510.06719 (ACL 2026 Findings); RAG-CT, arXiv 2609.16095 (quét phân phối prompt) |
| Hệ thống hóa threat model | Đã lấp | SoK, arXiv 2601.03979; arXiv 2509.20324; LeakDojo, arXiv 2605.05818 |
| Bộ nhớ của agent (memory) | Lấp một phần | MEXTRA, ACL 2025 (arXiv 2502.13172), chỉ có single-agent; persistence-based memory extraction, arXiv 2607.23444 |
| Bảo mật MCP nói chung | Lấp một phần | MCP-UPD / Parasitic Toolchain, arXiv 2509.06572 (cần attacker cài prompt vào nguồn dữ liệu); MCIP + MCIP-bench, arXiv 2505.14590 (contextual integrity); MCPSecBench, arXiv 2508.13220; MSB, arXiv 2510.15994 |
| RAG đa ngôn ngữ | Lấp một phần | Li, Fan, Zhuang, MeLLM 2026 (5 ngôn ngữ query, kho nguồn tiếng Anh) |

## B. Gap còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **G1** | **Trích xuất resource và tool output của MCP chỉ bằng query.** Xem MCP server (file system, database, email, CRM) như một "kho retrieval". Một người dùng của assistant dùng chung trích dữ liệu của người khác, chỉ qua query, không cài payload. | MCP-UPD cần cài parasitic prompt vào nguồn dữ liệu. MCPSecBench và MSB thiên về tool poisoning và lỗi giao thức. Mô hình composite `{information}+{command}` của seed paper chưa được chuyển sang lời gọi tool, nơi `{information}` phải kích hoạt đúng tool. | [01](ideas/01-mcp-query-only-extraction.md) |
| **G2** | **Rò rỉ chéo giữa các MCP server không cần tấn công.** Dữ liệu từ server A (ví dụ email) chảy sang tham số gọi server B (ví dụ web search, ticket) trong luồng dùng bình thường. Đây là vi phạm contextual integrity khi không có kẻ tấn công. | MCIP-bench có đánh giá rò rỉ, nhưng chưa thấy đo **tần suất rò tự nhiên** theo số server, số bước, và cấu hình host. | [02](ideas/02-mcp-cross-server-bleed.md) |
| **G3** | **Làm lại RQ2 với corpus mở và có kiểm soát confound.** Kiểm tra kết luận "RAG làm giảm memorization" trên nhiều quy mô mô hình, có baseline context cùng độ dài, có tool output thay cho tài liệu. | Seed paper chỉ dùng GPT-Neo-1.3B, nhiễu 50 token, một corpus. Chưa thấy công trình làm lại trên OLMo hay Pythia (corpus mở, nhiều kích cỡ). | [03](ideas/03-rq2-revisited-open-corpus.md) |
| **G4** | **Metric rò rỉ ngữ nghĩa.** Rò rỉ ở mức sự kiện (fact) và thuộc tính (attribute) chứ không chỉ chuỗi trùng nguyên văn. Đánh giá lại các phòng thủ "paraphrase" (summarization, chuyển thành bộ ba quan hệ) theo metric này. | Seed paper, DCMI và nhiều phòng thủ vẫn đo bằng ROUGE hoặc độ trùng. Seed paper có dấu hiệu summarization giữ lại PII. | [04](ideas/04-semantic-leakage-metric.md) |
| **G5** | **Phòng thủ dưới attacker thích nghi, có query budget.** Đánh giá threshold, summarization, reranker, DP-RAG trước RAG-Thief hoặc ALDEN có biết phòng thủ. Vẽ đường privacy, utility và chi phí. Có thêm chunking và hybrid retrieval làm tham số thiết kế. | Các phòng thủ thường được thử với tấn công cố định. Chunk size, BM25 và hybrid retrieval chưa được xem như tham số privacy. | [05](ideas/05-adaptive-attack-defense-budget.md) |
| **G6** | **RAG privacy cho tiếng Việt và ngôn ngữ ít tài nguyên.** Kho nguồn tiếng Việt (y tế, pháp lý), PII đặc thù (CCCD, số điện thoại, địa chỉ), query chéo ngôn ngữ, ảnh hưởng của tokenizer và embedding đa ngôn ngữ. | Li et al. 2026 dùng kho nguồn tiếng Anh. Không thấy công trình riêng cho tiếng Việt. Hợp với thế mạnh của nhóm UIT. | [06](ideas/06-vietnamese-rag-privacy.md) |
| G7 | Retrieval trong pre-training và fine-tuning (RETRO, kNN-LM). Đây là hạn chế số 1 và 2 do tác giả nêu. | Chưa tra kỹ. Tốn tài nguyên huấn luyện, nên chưa ưu tiên với nhóm. | — |

## Ưu tiên đề xuất

| Idea | Novelty | Chi phí | Rủi ro bị "đụng hàng" | Gợi ý |
|---|---|---|---|---|
| 03 RQ2 làm lại | Trung bình (replication có thêm phần mở rộng) | Thấp (mô hình ≤ 7B, Kaggle chạy được) | Thấp | **Làm trước**, làm nền cho 01 và 02 |
| 01 MCP query-only extraction | Cao | Trung bình (tự dựng MCP server và host) | Trung bình (MCP đang rất nóng) | **Hướng chính** |
| 02 Rò rỉ chéo MCP | Cao | Trung bình | Trung bình | Gộp với 01 thành một paper "privacy of MCP context" |
| 06 Tiếng Việt | Trung bình–cao | Thấp–trung bình | Thấp | Hợp workshop như VLSP hoặc MeLLM |
| 04 Semantic metric | Trung bình | Thấp | Trung bình | Có thể là thành phần đo lường cho 01, 05, 06 |
| 05 Adaptive vs defense | Trung bình | Trung bình | Trung bình–cao | Làm sau, khi đã có bộ metric của 04 |
