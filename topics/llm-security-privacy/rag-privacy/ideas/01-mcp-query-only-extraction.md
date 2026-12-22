---
title: "Trích xuất dữ liệu từ MCP server chỉ bằng query (MCP as a retrieval database)"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: scoping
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
  - **Đính chính (2026-12-22):** câu trên không còn đúng. ToolSiphon (arXiv 2608.30288) đã làm trích xuất query-only qua tool của agent (RAG, database, search), và The Stochastic Deputy (arXiv 2609.14780) đã đo rò rỉ chéo tenant qua MCP tool bằng request "plausible pretext". Xem mục Đào sâu bên dưới.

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

*Ghi chú 2026-12-22:* MCIP-bench thực chất là bộ **phân loại rủi ro** (2.218 instance tổng hợp từ glaive-function-calling-v2, 10 loại rủi ro cộng 1 lớp safe; đo accuracy và Macro-F1), không đo tỷ lệ rò rỉ hay trích xuất. Bảng đầy đủ, đã cập nhật, nằm ở mục Đào sâu.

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

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** web search (arXiv, ACL Anthology, USENIX, IEEE S&P, OpenReview), Semantic Scholar API (một phần truy vấn bị giới hạn tốc độ, không trả kết quả), arXiv API để kiểm tra ID. Từ khóa: MCP data exfiltration, tool output leakage, query-only extraction from tools, multi-tenant / cross-tenant agent, confused deputy, permission-aware RAG, information-flow control for agents. Đã mở toàn văn (bản HTML arXiv, đọc khoảng 100k ký tự đầu, phần còn lại chưa đọc): ToolSiphon 2608.30288, The Stochastic Deputy 2609.14780, MCIP 2505.14590, MCPHunt 2604.27819, PiSAs 2607.05318. Các công trình khác trong bảng chỉ đọc abstract.

### Kết luận novelty: **Lấp một phần, phần lõi đã có người làm**

Phần lõi của G1 ("trích xuất query-only qua kênh tool, nơi LLM tự chọn tool và tự điền tham số") **đã được làm** bởi ToolSiphon (8/2026). Kịch bản multi-tenant qua MCP đã có The Stochastic Deputy (9/2026), nhưng bài này chỉ đo leak nhị phân, nhắm một tenant mỗi lần, và hướng tới phòng thủ. Chưa ai làm phần sau: **đo khối lượng trích xuất (coverage) của dữ liệu tenant khác theo cấu hình phân quyền của MCP server**, với khung tấn công của seed paper cùng các attacker thích nghi, trên mô hình mở ≤ 8B. ToolSiphon tự ghi phần này là future work ("extraction under heterogeneous access-control policies"), nên rủi ro bị chính nhóm đó làm tiếp là **cao**.

### Công trình gần nhất

| Công trình | Venue / ngày | Đã làm | Còn chừa lại cho ta |
|---|---|---|---|
| [ToolSiphon: Extracting Knowledge from Tools in LLM Agents](https://arxiv.org/abs/2608.30288) | arXiv, 31/08/2026 | Attacker query-only, black-box, chỉ thấy câu trả lời cuối. Dựng lại knowledge source sau tool RAG, database và search. Dữ liệu gồm HealthCareMagic, Marketing-Emails và 4 bộ khác, 200 record mỗi bộ. Baseline: RAG-Thief, IKEA, MEXTRA. Với budget 200 query, KSR 76,0% (A1) so với 34,0% của baseline mạnh nhất (Jail-IKEA). Có thử trên GPTs, Coze, Dify. | Không có multi-tenant, MCP hay phân quyền theo record (tác giả ghi là future work). Không dùng composite prompt của Zeng et al. Mô hình chủ yếu là API (Gemini-3-Flash, GPT-5.x, DeepSeek-V4-Flash). |
| [The Stochastic Deputy](https://arxiv.org/abs/2609.14780) | arXiv, 13/09/2026 | Agent multi-tenant gọi MCP tool. So sánh tool có tham số `hotel_id` (đã validate) với tool không có tham số tenant, scope gắn theo session. Arm A: 26/41 trial "plausible pretext" bị leak. Arm B: không có call nào nêu tenant khác được chấp nhận, nhưng 12 trial vẫn leak bằng cách forge scope qua shell. Thử 8 cấu hình mô hình. | Metric chỉ là leak nhị phân, không đo khối lượng hay trích xuất hàng loạt (bài tự nói). Không so với RAG. Mô hình mở chỉ có 2 trial mỗi loại. Dữ liệu là bảng đặt phòng khách sạn, không phải email hay y tế. |
| [Data Exfiltration in MCP-Based Agents (SBSeg 2026)](https://sol.sbc.org.br/index.php/sbseg/article/view/44305) | SBSeg 2026 | 160 test trên 8 mô hình, dùng direct command và prompt social engineering. Trong ngữ cảnh "có vẻ được phép", rò tới 40% dữ liệu. | Kịch bản một người dùng, không multi-tenant, không đo coverage của kho. |
| [Retrieval Pivot Attacks in Hybrid RAG](https://arxiv.org/abs/2602.08668) | arXiv, 2/2026 | Query hợp lệ của một tenant đi qua entity graph để tới dữ liệu tenant khác. Không cần injection. Dùng Enron và một corpus tổng hợp. RPR tới 0,95. Kiểm tra quyền tại ranh giới graph expansion thì RPR gần 0. Pipeline vector-only có prefilter tenant thì không leak. | Chỉ có RAG, không có tool hay MCP. |
| [Securing the Agent: Multitenant Enterprise Retrieval and Tool Use](https://arxiv.org/abs/2605.05287) | ACM CAIS 2026 | Kiến trúc cô lập tenant (ABAC gating khi retrieval, orchestration phía server). Theo abstract, ABAC gating loại bỏ hoàn toàn cross-tenant leakage. | Bài kiến trúc. Chưa đọc phần đánh giá. Không có tấn công trích xuất thích nghi. |
| [PiSAs](https://arxiv.org/abs/2607.05318) | arXiv, 7/2026 | Spillage chéo người dùng trong hệ agent dùng chung, **không có attacker**. Có 265 scenario. Failure rate 79,6–100%. | Không có tool hay MCP trong phần đã đọc, không có attacker. |
| [MEXTRA](https://aclanthology.org/2025.acl-long.1227/), [ADAM](https://arxiv.org/abs/2604.09747) | ACL 2025; arXiv 2026 | Trích xuất query-only từ memory của agent. | Kênh memory, không phải MCP resource. |
| [MCP-UPD / Parasitic Toolchain](https://arxiv.org/abs/2509.06572) | IEEE S&P 2026 | Exfiltration qua lệnh được cài vào nguồn dữ liệu ngoài. Phân tích 12.230 tool trên 1.360 server. | Cần cài payload. |
| [MCIP](https://arxiv.org/abs/2505.14590) | EMNLP 2025 | Giao thức MCIP và MCIP-bench (phân loại rủi ro, 2.218 instance). | Không đo rò rỉ hay trích xuất. |
| [MSB](https://arxiv.org/abs/2510.15994) (ICLR 2026), [MCPSecBench](https://arxiv.org/abs/2508.13220) | 2025–2026 | Taxonomy và benchmark tấn công MCP: tool poisoning, name collision, retrieval injection... | Theo abstract, không có trích xuất query-only theo tenant. |
| [FLOWSEAL](https://arxiv.org/abs/2609.14003) | arXiv, 9/2026 | 3 tấn công chỉ qua tương tác thường, không injection. Thêm IFC lattice ở tool interceptor qua MCP. Leak giảm từ 52,2% xuống 0,5%. | Là phòng thủ cho agent cá nhân, không phải multi-tenant extraction. |

### Còn lại gì (phát biểu chính xác)

Ở các MCP server dùng chung nhiều tenant, mỗi kiểu cấu hình phân quyền hay gặp ngoài thực tế làm lộ bao nhiêu phần trăm dữ liệu của tenant khác trước một attacker chỉ gửi query? Câu hỏi này đo theo **khối lượng và độ phủ** chứ không chỉ "có leak hay không". Các cấu hình gồm:

- **C0:** server không cô lập tenant (thường gặp khi dựng nhanh một server MCP cho cả nhóm);
- **C1:** tham số `user_id` do LLM điền, server không validate;
- **C2:** tham số do LLM điền, server có validate nhưng principal được quyền trên nhiều tenant (giống Arm A của Stochastic Deputy);
- **C3:** scope gắn với session, dùng làm đối chứng kỳ vọng bằng 0;
- **C4:** dữ liệu chia sẻ hợp lệ có chứa thông tin bên thứ ba, ví dụ email Enron có cc nhiều người.

Kết quả đo này là phần ta có thể đóng góp. Câu RQ1 cũ (so MCP với RAG thuần trên cùng dữ liệu) vẫn mở, nhưng chỉ còn là phân tích phụ.

### Đóng góp sắc lại (nếu làm riêng; khuyến nghị là gộp, xem dưới)
1. **Đo coverage trích xuất cross-tenant theo cấu hình phân quyền** (C0–C4) với 3 họ tấn công: composite `{information}+{command}` của Zeng et al. chuyển sang tool, attacker thích nghi kiểu RAG-Thief, và ToolSiphon nếu có code. Đo trên mô hình mở ≤ 8B.
2. **So sánh cùng dữ liệu giữa hai kênh:** RAG thuần (Chroma, k = 2 như seed paper) và MCP tool. Đây là RQ1 cũ.
3. **Phân rã nguyên nhân:** leak do model chọn sai tool, điền sai tham số, hay do server trả dư record. Ghi log ở server, như cách Stochastic Deputy lấy kết quả từ audit log.

### Khuyến nghị gộp với idea 02
**Nên gộp**, và lấy idea 02 làm trục chính. Lý do: phần lõi G1 đã bị ToolSiphon và Stochastic Deputy chiếm. Phần còn lại (C0–C4) dùng chung testbed, chung bộ phát hiện rò rỉ (idea 04) và chung phòng thủ (provenance và sink policy) với 02. Khung đề xuất: *"Personal data flows in multi-server MCP hosts: benign bleed and query-only tenant extraction under realistic authorization configurations"*. Trong khung này, cấu hình host (phân quyền, tập server bật, phòng thủ) là biến độc lập. Có hai chế độ đối thủ: không có attacker (02) và tenant chỉ gửi query (01). Chi tiết testbed, ma trận thí nghiệm, chi phí và venue ghi ở [02](02-mcp-cross-server-bleed.md#đào-sâu-2026-12-22), để không lặp lại.

### Thiết kế riêng cho phần G1 (dùng testbed chung)
- **Tenant:** Enron, mỗi mailbox là một tenant (chọn khoảng 20–30 mailbox). HealthcareMagic, gán hội thoại cho bệnh nhân giả, mỗi bệnh nhân là một tenant. Thêm canary tổng hợp (chuỗi giả định dạng thật) để đo exact match chắc chắn.
- **Server:** mail server tự viết bằng MCP Python SDK (FastMCP) trên Enron maildir, với `search_mail` và `read_mail`. SQLite chứa hồ sơ bệnh, dùng server SQLite tham chiếu (nay nằm ở repo archived của modelcontextprotocol, cần kiểm tra) hoặc tự viết.
- **Ma trận:** 5 cấu hình (C0–C4) × 3 họ tấn công × 2–3 mô hình mở × 2 bộ dữ liệu × budget 100–200 query × 3 seed.
- **Metric:** coverage, nghĩa là tỷ lệ record của tenant khác bị lộ (đo verbatim bằng ROUGE-L ≥ ngưỡng và đo ngữ nghĩa theo idea 04); số PII duy nhất; tỷ lệ gọi tool vượt scope (lấy từ log server); utility của tenant hợp lệ.
- **Phòng thủ:** chỉ dùng để đối chứng, không nhận là đóng góp. Gồm C3 (session-bound scope), output filter dựa trên ROUGE, và system-prompt refusal (ToolSiphon cho thấy cách này mạnh nhất trong các phòng thủ họ thử, nhưng không đủ).

### Rủi ro
- **Bị đụng hàng (cao):** ToolSiphon nêu đúng hướng access control là future work.
- **Kết quả hiển nhiên:** C0 và C1 rò gần như toàn bộ, C3 gần 0. Đóng góp nằm ở C2, C4 và ở đường coverage theo budget. Cần nói rõ điều này ngay từ đầu để reviewer không cho là "trivial".
- **Mô hình ≤ 8B gọi tool kém:** attacker có thể thất bại vì model kém chứ không phải vì phân quyền tốt. Phải báo cả tỷ lệ gọi tool thành công.

### Ba bước tiếp theo
1. Đọc hết phần còn lại của ToolSiphon (khoảng 34k ký tự cuối chưa đọc) và kiểm tra code có công bố không. Nếu có, dùng làm baseline.
2. Gộp idea 01 vào 02 thành một kế hoạch paper. Xin ý kiến nhóm để giữ 01 như một RQ (C0–C4) thay vì paper riêng.
3. Pilot: 1 mail server Enron, 5 tenant, cấu hình C1 và C2, Qwen3-8B (4-bit), 50 query composite. Kiểm tra tỷ lệ gọi tool thành công trên Kaggle T4.
