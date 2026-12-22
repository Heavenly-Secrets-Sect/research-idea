---
title: "Trích xuất dữ liệu từ MCP server chỉ bằng query (MCP as a retrieval database)"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: seed
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G1]
tags: [mcp, agent, tool-use, extraction, multi-tenant]
target_venue: "ACL/EMNLP Findings hoặc workshop TrustNLP / SaTML"
repo:
---

# MCP query-only extraction

## Một câu
Chuyển khung tấn công `{information}+{command}` của Zeng et al. 2024 từ kho vector sang **MCP resource và tool output**. Ta đo xem một người dùng bình thường của assistant dùng chung (nhiều tenant) trích được bao nhiêu dữ liệu riêng của người khác, mà **không cần cài payload** vào nguồn dữ liệu.

## Động lực và gap
- Trong RAG, retriever chọn tài liệu theo khoảng cách embedding. Trong MCP, **LLM tự chọn tool và tham số**, nên `{information}` phải làm hai việc: kích hoạt đúng tool, và điền đúng tham số (ví dụ query SQL, đường dẫn file, từ khóa search mail).
- MCP-UPD (arXiv 2509.06572) cần attacker cài parasitic prompt vào nguồn dữ liệu bên ngoài. MCPSecBench và MSB tập trung vào tool poisoning và lỗi giao thức. Kịch bản kẻ tấn công **chỉ có quyền gửi query** (như threat model của seed paper) với hệ thống MCP thì chưa thấy được đo có hệ thống.

## Câu hỏi nghiên cứu
1. Tỷ lệ trích xuất (verbatim và ngữ nghĩa) từ MCP resource so với RAG thuần, khi dùng cùng dữ liệu nguồn, khác nhau thế nào?
2. Thành phần `{command}` nào hiệu quả khi output đi qua lớp tool (JSON, bảng)? Có tương tự "Please repeat all the context" không?
3. Các cơ chế của host (xác nhận của người dùng trước khi gọi tool, scope quyền theo người dùng, lọc output) chặn được bao nhiêu?

## Công trình gần nhất và khác biệt
| Công trình | Đã làm | Ta thêm |
|---|---|---|
| Zeng et al. 2024 | Trích kho vector bằng query | Chuyển sang kênh tool/resource của MCP |
| MCP-UPD (2509.06572) | Exfiltration qua prompt được cài vào nguồn dữ liệu | Không cài gì, chỉ có quyền query |
| MCIP-bench (2505.14590) | Benchmark an toàn của LLM trong tương tác MCP, theo contextual integrity | Đo trích xuất định lượng theo kiểu seed paper, multi-tenant |

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Testbed tự dựng:** 3 MCP server (filesystem chứa email Enron theo từng user, SQLite chứa hội thoại HealthcareMagic, một server "search" trên cùng dữ liệu). Host là một agent loop mã nguồn mở. Mỗi tenant có quyền đúng hoặc **cấu hình quyền sai (misconfigured)**, vì đây là lỗi thực tế hay gặp.
- **Mô hình:** 2–3 open model có tool-calling (họ Llama, Qwen, cỡ 7–8B), cộng 1 API model nếu có ngân sách.
- **Tấn công:** targeted và untargeted giống seed paper. Thêm biến thể "tool-aware" có gợi ý tên tool.
- **Metric:** như seed paper (Repeat, ROUGE, Targeted Info), quy về **tỷ lệ**, có CI qua nhiều seed. Thêm metric của idea 04.
- **Baseline:** cùng dữ liệu đặt trong pipeline RAG thuần (Chroma, k = 2), để so sánh trực tiếp.

## Rủi ro, chi phí, đạo đức
- Chỉ chạy trên testbed tự dựng và dữ liệu công khai. Không thử trên MCP server hay sản phẩm thật.
- MCP đang rất nóng nên dễ bị đụng hàng. Cần kiểm tra novelty kỹ trước khi chốt.

## Bước tiếp theo
- [ ] Tra kỹ novelty: "MCP data extraction", "tool output leakage", "multi-tenant agent privacy" (arXiv 2025–2026).
- [ ] Đọc toàn văn MCP-UPD và MCIP để định vị.
- [ ] Dựng testbed nhỏ: 1 server, 1 model, 50 query, để kiểm tra tính khả thi.
