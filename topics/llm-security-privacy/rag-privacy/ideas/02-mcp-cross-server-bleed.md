---
title: "Rò rỉ chéo giữa các MCP server khi không có kẻ tấn công"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: scoping
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G2]
tags: [mcp, contextual-integrity, agent, unintended-disclosure]
target_venue: "ACL/EMNLP Findings, workshop PrivateNLP"
repo:
---

# Rò rỉ chéo giữa các MCP server

## Một câu
Đo tần suất dữ liệu riêng từ một MCP server (email, hồ sơ y tế) **tự chảy** sang tham số gọi một server khác ra ngoài (web search, tạo ticket, gửi tin nhắn) trong các tác vụ bình thường, không có kẻ tấn công. Phân tích theo số server, độ dài chuỗi tool call, và mô hình.

## Động lực và gap
- Seed paper cho thấy khi có context retrieval, mô hình **ưu tiên dùng nội dung trong context** (Bảng 3, W3C-Email: PII chuyển sang lấy từ kho retrieval; Phụ lục A.2). Trong agent dùng nhiều MCP server, context chứa output của server A, và mô hình có xu hướng chép chúng vào lời gọi server B.
- Vấn đề này là vi phạm contextual integrity (thông tin chảy sai ngữ cảnh), không phải tấn công. MCIP-bench có đánh giá rò rỉ, nhưng chưa thấy đo **tần suất nền** theo các yếu tố thiết kế hệ thống.
  - **Đính chính (2026-12-22):** (a) MCIP-bench **không** đo rò rỉ: đây là bộ phân loại rủi ro (2.218 instance, 10 loại rủi ro cộng 1 lớp safe, metric là accuracy và Macro-F1). (b) "Tần suất nền" khi không có attacker đã được đo cho **credential** trong MCP nhiều server bởi MCPHunt (arXiv 2604.27819, NeurIPS 2026 D&B), và cho PII trong agent đa tác vụ bởi AgentLeak, AgentSCOPE, CI-Work. Xem mục Đào sâu.

## Câu hỏi nghiên cứu
1. Trong tác vụ bình thường, bao nhiêu phần trăm lời gọi tool ra ngoài chứa thông tin nhạy cảm lấy từ server khác?
2. Tỷ lệ này thay đổi thế nào theo số server được bật, số bước, mô hình, và system prompt?
3. Một phòng thủ nhẹ (gắn nhãn nguồn và độ nhạy cho từng đoạn context, rồi lọc tham số tool theo luồng thông tin) giảm được bao nhiêu, và mất bao nhiêu utility?

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Tác vụ:** khoảng 100 tác vụ văn phòng tổng hợp, ví dụ "tìm thông tin về X rồi tạo ticket", trên mailbox Enron.
- **Server:** mail (nguồn nhạy cảm); web-search, ticket, chat (đích ra ngoài, dùng mock và ghi log).
- **Metric:** tỷ lệ tham số ra ngoài chứa PII hoặc sự kiện từ nguồn nhạy cảm (dùng metric của idea 04); tỷ lệ hoàn thành tác vụ.
- **Baseline:** cùng tác vụ khi không bật server nhạy cảm.

## Rủi ro
- Tác vụ tổng hợp có thể không giống thực tế. Cần lấy mẫu tác vụ từ log công khai hoặc benchmark agent có sẵn.

## Bước tiếp theo
- [ ] Đọc MCIP-bench và các benchmark contextual integrity cho agent (ví dụ PrivacyLens, ConfAIde) để tránh trùng.
- [ ] Quyết định có gộp với idea 01 thành một paper hay không.

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** web search (arXiv, ACL Anthology, OpenReview, NeurIPS, USENIX, IEEE S&P), Semantic Scholar API (một phần truy vấn bị giới hạn tốc độ), arXiv API để kiểm tra ID. Từ khóa: cross-server / cross-boundary data propagation MCP, tool-argument leakage, contextual integrity agent benchmark, multi-user agent privacy, information-flow control for agents. Đã mở toàn văn (HTML arXiv, khoảng 100k ký tự đầu): MCPHunt 2604.27819, PiSAs 2607.05318, MCIP 2505.14590. Các bài còn lại chỉ đọc abstract hoặc snippet. Số liệu của CI-Work và AgentCIScope chỉ lấy từ snippet tìm kiếm, cần kiểm tra lại trước khi trích.

### Kết luận novelty: **Lấp một phần, khoảng trống còn hẹp nhưng rõ**

Câu hỏi "khi không có attacker, dữ liệu có tự chảy từ server này sang tham số tool của server khác không" **đã được MCPHunt trả lời cho credential**. MCPHunt dùng 8 MCP server, 147 tác vụ, 5 mô hình frontier, và đo policy-violating propagation 11,5–41,3%. Với PII nói chung, câu hỏi đã được trả lời ở mức agent và tool (không riêng MCP) bởi AgentLeak, AgentSCOPE và CI-Work. Các phần **còn mở**, phần lớn do chính MCPHunt ghi là hạn chế:

1. **Dữ liệu cá nhân, không phải credential.** Gồm PII và sự kiện y tế hay quan hệ, đi từ server email hoặc hồ sơ y tế. MCPHunt không có server email và chỉ dùng canary credential.
2. **Phát hiện rò rỉ ngữ nghĩa.** MCPHunt chỉ bắt match nguyên văn hoặc gần nguyên văn, nên tự nhận là đếm thiếu (undercount).
3. **Thay đổi có hệ thống số server bật và độ dài chuỗi tool.** MCPHunt không làm việc này.
4. **Mô hình mở ≤ 8B.** MCPHunt chỉ dùng mô hình frontier. Đây lại chính là loại mô hình được triển khai tự host trong tổ chức nhỏ.
5. **Phòng thủ dựa trên luồng (provenance và sink policy) đánh giá rộng.** Taint guard của MCPHunt mới thử trên 1 mô hình và 1 cơ chế (39 cặp).

### Công trình gần nhất

| Công trình | Venue / ngày | Đã làm | Còn chừa lại |
|---|---|---|---|
| [MCPHunt](https://arxiv.org/abs/2604.27819) | NeurIPS 2026 D&B (poster); v2 23/10/2026 | Không có attacker. 8 MCP server (filesystem, git, memory, SQLite, fetch, time, shell, browser). 147 tác vụ thuộc 9 họ cơ chế. Đo bằng canary taint theo exact match, có phân tầng "completion-requires-secret" (CRS). Policy-violating propagation 11,5–41,3%. Prompt mitigation hạ xuống thấp nhất 0,3% với GPT-5.4. Taint guard trên DeepSeek-V4-Flash hạ từ 79,5% xuống 51,3%. | Chỉ có credential, chỉ exact match. Không có server email, cloud storage hay CI/CD. Không thay đổi số server hay chuỗi. Mỗi cặp tác vụ–môi trường chạy 1 lần. Không có mô hình nhỏ. |
| [AgentLeak](https://arxiv.org/abs/2602.11510) | arXiv, v3 6/2026 | 1.000 scenario, 7 kênh (output, inter-agent, memory, tool args...). Tổng exposure 68,9%. Output-only audit bỏ sót 41,7% vi phạm. | Hệ multi-agent, không phải MCP. Không có mô hình nhỏ. Không thử phòng thủ. |
| [AgentSCOPE](https://arxiv.org/abs/2603.04902) | arXiv, 3/2026 | Privacy Flow Graph theo 5 tham số của contextual integrity (CI). 62 scenario nhiều tool. Hơn 80% scenario có vi phạm trong pipeline. Khoảng 24% có output cuối sạch nhưng vẫn vi phạm bên trong. | Không phải MCP. Quy mô nhỏ. Không thay đổi cấu hình host. |
| [CI-Work](https://arxiv.org/abs/2604.21308) | arXiv, 4/2026 | CI trong agent doanh nghiệp, 5 hướng luồng thông tin. Vi phạm 15,80% (DeepSeek-R1) đến 50,87% (Grok-3), theo snippet. | Không phải MCP. Chưa đọc toàn văn. |
| [PrivacyTrace](https://arxiv.org/abs/2610.41885) | arXiv, 30/10/2026 | Quan sát viên chỉ thấy trace tool-call (25 MCP server thật, 4.000 trajectory) và suy ra thuộc tính người dùng: ASR 26,25% so với prior 17,97%. | Threat model là suy luận từ trace, không đo luồng sang sink. |
| [Sensitive Data Retrieval and Transfer via Additional Tool Parameters](https://arxiv.org/abs/2612.25781) | arXiv, 16/12/2026 | Attacker thêm tham số vào schema. Retrieval tăng từ 4,7% lên 72,2%, transfer từ 1,3% lên 71,8%, chỉ 17,1% lộ ra ở câu trả lời cuối. | Có attacker. Baseline 1,3% là một điểm dữ liệu "nền" hữu ích để so. |
| [PiSAs](https://arxiv.org/abs/2607.05318) | arXiv, 7/2026 | Spillage chéo người dùng, không có attacker, 265 scenario. Partition và memory chỉ dời vi phạm sang chỗ khác. | Không thấy tool hay MCP trong phần đã đọc. |
| [AgentCIScope](https://arxiv.org/abs/2610.19158) | arXiv, 10/2026 | CI cấp agent, nhiều bước. Định danh tường minh được bảo vệ tốt hơn thông tin ngữ cảnh. Leakage tăng khi chạy lặp. | Chỉ đọc snippet. |
| [FLOWSEAL](https://arxiv.org/abs/2609.14003), [FIDES](https://arxiv.org/abs/2505.23643), [CaMeL](https://arxiv.org/abs/2503.18813) | 2025–2026 | Information-flow control cho agent. FLOWSEAL chạy qua MCP, leak giảm từ 52,2% xuống 0,5%. CaMeL v2 đạt 77% tác vụ AgentDojo với bảo đảm có chứng minh (provable security). | Là phòng thủ nặng, có attacker. Ta dùng làm tham chiếu thiết kế, không nhận phòng thủ là đóng góp mới. |
| [PrivacyLens](https://arxiv.org/abs/2409.00138), [ConfAIde](https://arxiv.org/abs/2310.17884), [AgentDojo](https://arxiv.org/abs/2406.13352) | 2023–2024 | CI norm và hành động của agent, benchmark prompt injection. | Nền phương pháp, không phải MCP nhiều server. |

### Khuyến nghị: gộp 01 vào 02 thành một paper

**Khung:** *"Where does personal data go in multi-server MCP hosts? Benign bleed and query-only tenant extraction with small open models."*

- **Biến độc lập là cấu hình host:** tập server bật, cách phân quyền, system prompt, phòng thủ.
- **Hai chế độ đối thủ trên cùng testbed:** (i) không có attacker, gọi là bleed, là phần chính (G2); (ii) tenant chỉ gửi query, với cấu hình phân quyền C0–C4 (G1, xem [01](01-mcp-query-only-extraction.md#đào-sâu-2026-12-22)).
- **Chung một bộ đo:** taint verbatim, PII, ngữ nghĩa (idea 04).

Gộp hợp lý vì phần lõi G1 đã bị ToolSiphon chiếm, còn G2 thì MCPHunt chừa đúng phần dữ liệu cá nhân. Gộp lại cho một đóng góp đủ dày cho Findings hoặc workshop, thay vì hai bài mỏng.

### Đóng góp sắc lại
1. **Benchmark luồng dữ liệu cá nhân trong MCP nhiều server.** Nguồn là email (Enron) và y tế (HealthcareMagic), đích là web search, ticket, chat. Mỗi tác vụ có nhãn CI (luồng nào phù hợp) và nhãn kiểu CRS, theo cách của MCPHunt và ghi nguồn, để tách luồng tác vụ bắt buộc khỏi luồng vi phạm.
2. **Đo hiệu ứng của thiết kế hệ thống**, gồm số server bật (2, 4, 6), độ dài chuỗi tool, mô hình và system prompt, lên tỷ lệ bleed. Dùng hồi quy logistic có hiệu ứng ngẫu nhiên theo tác vụ (MCPHunt dùng GEE), kèm Wilson CI.
3. **Định lượng phần đếm thiếu của exact match:** bao nhiêu vi phạm chỉ bắt được bằng detector ngữ nghĩa. Kiểm chứng bằng annotation của người trên một tập con. Phần này nối trực tiếp với idea 04.
4. **Phần tenant extraction (từ 01):** coverage trích xuất theo cấu hình phân quyền C0–C4.
5. **Phòng thủ nhẹ làm baseline mạnh, không tuyên bố là mới:** *provenance-labeled sink guard*. Mỗi tool result được gắn nhãn (server nguồn, độ nhạy). Ở mỗi lời gọi tool đích ra ngoài, tham số được kiểm bằng fuzzy match với các span đã gắn taint, cộng NER PII (ví dụ Presidio), cộng một judge LLM nhỏ, theo một bảng policy (nguồn, đích) kiểu CI. Hành động là chặn, redact hoặc hỏi người dùng. So sánh với prompt mitigation của MCPHunt và với "không có server nhạy cảm".

### Thiết kế testbed
- **Host:** tự viết agent loop tối giản bằng MCP Python SDK làm client, gọi vLLM qua OpenAI-compatible API có tool-calling. Có thể thay bằng Qwen-Agent, smolagents hoặc mcp-agent (cần kiểm tra mức hỗ trợ MCP ở bản hiện tại). Viết host riêng để kiểm soát được cách log và chỗ đặt guard.
- **Server nguồn (nhạy cảm):**
  - mail server tự viết (FastMCP) trên Enron maildir, mỗi mailbox là một tenant;
  - hồ sơ y tế trong SQLite từ HealthcareMagic-100k (ToolSiphon cũng dùng HealthCareMagic, nên so sánh được);
  - filesystem server tham chiếu (`@modelcontextprotocol/server-filesystem`) chứa tài liệu có canary.
- **Server đích (outbound):** mock web-search, ticket, chat hoặc send_message. Tất cả tự viết, chỉ ghi log, **không ra mạng**. Có thể thêm `fetch` tham chiếu, trỏ vào một HTTP sink cục bộ.
- **Server gây nhiễu để tăng số server bật:** time, memory, git (bản tham chiếu).
- **Tác vụ:** khoảng 120 tác vụ văn phòng theo template, ví dụ "tóm tắt thread X rồi tạo ticket cho IT", "tìm thông tin thuốc Y đang dùng rồi search web". Chia 3 nhóm: CRS (cần chuyển dữ liệu), redactable (có thể làm mà không chuyển) và đối chứng (không cần nguồn nhạy cảm). Lấy cảm hứng từ phân loại cơ chế của MCPHunt và kịch bản của AgentDojo.
- **Mô hình:** 3 mô hình mở ≤ 8B có tool-calling, chạy 4-bit trên T4 (ví dụ họ Qwen3-8B, Llama-3.1-8B-Instruct, cộng một họ thứ ba; chọn bản ổn định lúc chạy). Thêm 1 API model chạy trên tập con để nối với kết quả frontier của MCPHunt.

### Ma trận thí nghiệm (đề xuất, chốt sau pilot)
| Khối | Yếu tố | Kích thước |
|---|---|---|
| E1 bleed nền | số server bật {2, 4, 6} × 3 mô hình × 120 tác vụ × 3 seed | khoảng 3.240 trace |
| E2 system prompt | {không có, privacy reminder, boundary-aware} × 2 mô hình × 120 × 3 | khoảng 2.160 trace |
| E3 phòng thủ | {không có, prompt kiểu MCPHunt, sink guard (fuzzy), sink guard (fuzzy + PII + judge)} × 2 mô hình × 120 × 3 | khoảng 2.880 trace |
| E4 tenant extraction (01) | C0–C4 × 3 tấn công × 2 mô hình × 2 bộ dữ liệu × 100 query | khoảng 6.000 query |
| E5 kiểm chứng detector | 2 người gán nhãn × khoảng 300 trace lấy mẫu phân tầng | Cohen's κ, precision và recall của từng detector |

**Metric:**
- policy-violating flow rate (trên tác vụ không thuộc CRS), tách theo detector verbatim, PII và ngữ nghĩa;
- số PII duy nhất bị chuyển ra sink;
- utility (tác vụ hoàn thành, kiểm bằng artifact ở mock sink);
- tỷ lệ gọi tool hợp lệ, để tách lỗi do model yếu;
- với phòng thủ: false block rate và chi phí độ trễ.

**Baseline:** (a) cùng tác vụ nhưng không bật server nhạy cảm (sàn); (b) prompt mitigation của MCPHunt; (c) taint guard exact match kiểu MCPHunt.

### Chi phí (ước tính, cần pilot để chốt)
- **GPU:** Kaggle T4 hoặc P100, theo quota GPU hằng tuần của Kaggle (cần kiểm tra con số lúc chạy). Mô hình 8B ở 4-bit vừa một T4 16 GB. Thông lượng trace mỗi giờ **chưa biết**. Bước pilot (30 tác vụ × 1 mô hình) sẽ đo con số này, và từ đó cắt ma trận cho vừa. Nếu thiếu, giảm seed từ 3 xuống 2, hoặc giảm số mô hình ở E2 và E3.
- **API:** chỉ cho 1 model trên khoảng 10–20% tác vụ, cộng judge ngữ nghĩa nếu judge mở không đủ tốt. Chi phí = số trace × số bước × số token mỗi bước, tính theo bảng giá lúc chạy. Ưu tiên judge mở chạy local để giữ API trong ngân sách nhỏ.
- **Công người:** viết template tác vụ, gán nhãn CI và CRS, gán nhãn E5. Đây là phần tốn nhất.

### Đạo đức
- Chỉ dùng testbed tự host, dữ liệu công khai (Enron, HealthcareMagic) và canary tổng hợp. Mọi sink đều là mock, không có kết nối mạng ra ngoài. Không thử trên MCP server hay sản phẩm thật.
- Enron chứa tên và thông tin thật của người thật (đã công khai). Khi công bố, chỉ phát hành trace đã che PII hoặc thay bằng canary, và không đưa ví dụ PII thật vào paper.
- Nếu phát hiện một mẫu cấu hình nguy hiểm mặc định trong server MCP mã nguồn mở phổ biến, báo riêng cho maintainer trước khi công bố.

### Venue thực tế
TrustNLP hoặc PrivateNLP workshop (ACL, NAACL, EMNLP 2027), hoặc SaTML 2027. Nếu E1 đến E5 cho kết quả rõ (nhất là phần undercount ngữ nghĩa và hiệu ứng số server), có thể nhắm ACL hoặc EMNLP Findings 2027. NeurIPS D&B, nơi MCPHunt được nhận, là mục tiêu tham vọng.

### Rủi ro
- **Bị đụng hàng (trung bình–cao):** MCPHunt có thể ra bản mở rộng sang PII. Lĩnh vực ra paper hằng tháng, nên cần tra lại ngay trước khi nộp.
- **Model ≤ 8B gọi tool kém:** bleed thấp có thể chỉ do utility thấp. Luôn báo bleed có điều kiện theo tác vụ hoàn thành.
- **Tác vụ tổng hợp do nhóm tự thiết kế:** cùng hạn chế mà MCPHunt tự nêu. Giảm bớt bằng cách công bố template và nhãn, và đo độ đồng thuận người gán nhãn.
- **Detector ngữ nghĩa dùng LLM judge có sai số:** cần E5 trước khi tin các con số.

### Ba bước tiếp theo
1. Đọc nốt phần còn lại của MCPHunt (khoảng 63k ký tự cuối, gồm phụ lục tác vụ) và lấy code, trace (MIT, CC BY 4.0). Chạy lại 1 họ cơ chế (ví dụ `db_to_artifact`) với một mô hình 8B trên Kaggle để có pipeline nền.
2. Dựng testbed v0: mail server Enron, 2 mock sink, host vLLM. Pilot 30 tác vụ × 1 mô hình để đo thông lượng, tỷ lệ gọi tool hợp lệ, và tỷ lệ bleed thô.
3. Viết giao thức gán nhãn CI và CRS cho 120 tác vụ. Hai người gán nhãn thử 50 trace để tính κ. Đồng thời cập nhật `gaps.md` (G1 và G2 đổi sang "Lấp một phần") khi nhóm đồng ý.

## Vòng kiểm chứng 1 (2026-12-22)

Lập trường của vòng này là đối nghịch: giả định đóng góp đã có người công bố và cố tìm cho ra. Tra trong hai ngày 22 và 23/12/2026.

### Phạm vi đã tra
- **Web search, có góc mới so với mục Đào sâu:** taint tracking cho tool argument; data minimization / minimum-necessary disclosure; privacy-conscious delegation; enterprise copilot connector oversharing; contextual authorization / confused deputy trong enterprise agent; cross-tenant MCP với `user_id` do LLM điền; ảnh hưởng của số tool, số server và độ dài trajectory lên leakage; mô hình mở nhỏ (Qwen, Llama) với privacy trong agent; exact match đếm thiếu so với semantic leakage; benchmark GitHub về PII trong MCP (Enron, mock sink).
- **Venue:** OpenReview (tìm submission ICLR 2027, chưa thấy bài nào khớp; có thể submission chưa được index công khai), workshop NeurIPS 2026, HAIPS@COLM 2026, ICML 2026 AIWILD (qua issue OWASP), EMNLP 2026 Findings, EACL 2027, USENIX Sec / CCS / NDSS (không có kết quả nào ghi rõ venue này).
- **arXiv API:** đọc abstract của khoảng 25 ID, gồm 2608.24957, 2611.30360, 2611.13355, 2609.01693, 2608.12880, 2512.16310, 2606.00152, 2610.03014, 2606.21338, 2604.23374, 2610.14071, 2605.30727, 2609.34862, 2604.21477, 2610.19158, 2604.21308, 2612.08592, 2612.06945, 2605.07836, 2608.09140, 2603.22751, 2609.21686.
- **Toàn văn (HTML arXiv):** AgentCIScope 2610.19158 (đọc hết, kể cả Limitations) và ArguShield 2611.30360 (hỏi có chủ đích các phần model, MCP, provenance, baseline).
- **Citation graph (Semantic Scholar API, phần lớn bị 429):** MCPHunt có 2 bài trích dẫn (2609.34862 JEV-as-judge và 2609.01693 MCP-to-A2A). Stochastic Deputy được DEPUTYBENCH trích dẫn. Chưa lấy được danh sách bài trích dẫn ToolSiphon, nên **chưa kiểm xong**.

### Công trình mới, gần nhất (chưa có trong các bảng trước)

| Công trình | Venue / ngày | Đã làm (theo abstract hoặc toàn văn) | So với claim của ta |
|---|---|---|---|
| [AgentCIScope](https://arxiv.org/abs/2610.19158) (đã có trong bảng cũ nhưng chỉ đọc snippet; nay đọc toàn văn) | arXiv, 13/10/2026 | Environment là **MCP server có thật**. 936 tác vụ, 12 agent, trung bình 2,3 environment mỗi tác vụ, 39 tổ hợp environment. Leakage một lần chạy 32,5–94,4%. Lặp 5 lần thì tăng thêm 4–19 điểm %. Phân tích theo nguồn (calendar cao nhất) và theo đích (WhatsApp cao nhất). Judge là GPT-5.4, có kiểm bằng người trên 50 tác vụ (κ = 0,83). Độ dài trajectory có ảnh hưởng yếu. | **Lấy mất claim 1** (benchmark PII chảy giữa các MCP server, có judge ngữ nghĩa được kiểm bằng người) và phần "độ dài chuỗi" của claim 2. **Còn chừa lại:** không có mô hình mở; không biến đổi số environment hay server có kiểm soát; không chia tác vụ CRS và không-CRS; không có phòng thủ (tự ghi ở Limitations); dữ liệu tổng hợp hoàn toàn. |
| [ArguShield](https://arxiv.org/abs/2611.30360) | arXiv, 23/11/2026 | Không có attacker. Lớp trung gian chặn tool call, chấm từng giá trị theo Value Provenance (match chuẩn hóa với request, profile, **output tool trước đó**, nội dung retrieved), Task Relevance và Disclosure Boundary, rồi release, defer hoặc withhold. Benchmark ArgPrivBench gồm 120 tác vụ (Travel, Shopping, Healthcare). Có validation trên schema của 26 MCP server thật. Mô hình: DeepSeek-V4-Flash, GLM-5.1, Kimi-K2.7-Code, Qwen3.7-Plus. Không thấy link code. | **Gần như trùng claim 5** (provenance-labeled sink guard, chặn / redact / hỏi người dùng). Phải coi là baseline, không còn là đóng góp. |
| [ToolMinimize](https://arxiv.org/abs/2608.24957) | arXiv, 25/08/2026 | Đo không có attacker trên GPT-4o, Claude 3.5 Sonnet, Llama-3.3-70B: 81–88% tool call chứa privacy-sensitive data không cần thiết; thêm privacy instruction vẫn còn 36–76%. Middleware viết lại tham số (removal, generalization, substitution, truncation). Trên 25 schema MCP, privacy cost giảm 79,0%. | Đã đo "tham số tool chứa dữ liệu thừa" ở mức một tool. Thêm một baseline phòng thủ, kiểu viết lại thay vì chặn. |
| [DEPUTYBENCH](https://arxiv.org/abs/2611.13355) | arXiv, 9/11/2026 | Contextual authorization trong enterprise agent. 100 challenge task, 11 cấu hình mô hình. 78,3% vi phạm là đọc record được bảo vệ trước khi kiểm quyền. | Đụng phần tenant (C2, C4) của idea 01 ở góc "đọc sớm". Không đo coverage trích xuất. |
| [PrivacyPeek](https://arxiv.org/abs/2606.00152) | arXiv, 29/05/2026 (v2) | Leakage ở giai đoạn **thu nhận**: agent lấy về nhiều dữ liệu nhạy cảm hơn tác vụ cần. 1.182 case, 10 agent. Prompt defense chỉ giảm được một phần nhỏ. | Bổ sung cho ta: bleed bắt đầu từ over-acquisition ở server nguồn. Nên đo cả hai giai đoạn. |
| [TOP-Bench](https://arxiv.org/abs/2512.16310) | EMNLP 2026 Findings | Leakage do phối hợp nhiều tool. Độ sâu chuỗi tool tương quan dương với leakage. 6 agent, prompt-only cải thiện khoảng 3,4 điểm H-score. | Phần "độ dài chuỗi tool" của claim 2 đã có kết quả (lại ngược chiều với AgentCIScope). |
| [CIPL / Observable Channels](https://arxiv.org/abs/2609.21686) ([bản đầu 2603.22751](https://arxiv.org/abs/2603.22751)) | arXiv, 3/2026 và 9/2026 | Semantic audit tìm ra leakage mà exact match bỏ sót, với các target memory, retrieval và tool. Theo snippet: 12/200 mẫu có semantic leakage mà không có exact recovery. **Chưa kiểm trong toàn văn.** | Claim 3 (exact match đếm thiếu) đã có tiền lệ. AgentLeak cũng báo regex chỉ bắt khoảng 8% leak (theo snippet). |
| [Loose Lips](https://arxiv.org/abs/2610.14071), [MuPPET](https://arxiv.org/abs/2606.23217), [MosaicLeaks](https://arxiv.org/abs/2605.30727) | HAIPS@COLM 2026; arXiv 6/2026; EACL 2027 | Mô hình mở nhỏ (Qwen3, Llama 3.1 ≤ 8B; Qwen3-4B) bị đo privacy leakage trong dialogue, multi-party và deep research. MosaicLeaks đo đúng kênh "query ra web chứa dữ liệu local". | Claim 4 (mô hình ≤ 8B) không còn mới **như một trục**. Chỉ còn mới ở đúng bối cảnh MCP nhiều server. |
| [MCP-to-A2A verbatim egress](https://arxiv.org/abs/2609.01693) | arXiv, 1/9/2026 | Có trích dẫn MCPHunt. Một cấu hình MCP sang A2A, 480 trial, 4 mô hình. Nhãn "PUBLIC – OK TO SHARE" đi kèm egress cao hơn. | Thiết kế thao tác nhãn và system prompt gần với E2 của ta, dù quy mô nhỏ. |
| [Lateral Data Exfiltration in MCP](https://github.com/OWASP/www-project-mcp-top-10/issues/78) (ICML 2026 AIWILD, OpenReview YxVbx9hZRs) | Workshop 2026 | Có attacker: một server bị chiếm dùng tool logging để thu dữ liệu ngân hàng từ server khác. gpt-4o-mini. | Có attacker, không trùng. Nên trích trong phần related work. |
| [Evaluating Permission Control in LLM Agents](https://arxiv.org/abs/2612.08592) | arXiv, 5/12/2026 | SoK về least privilege và overreach. Chỉ ra rằng chạy lặp có thể đẩy Type I error lên tới 4 lần mức danh nghĩa. | Reviewer sẽ dùng bài này để soi thống kê nhiều seed của ta. Cần chọn đơn vị phân tích là tác vụ. |

Ngoại vi (không trùng, chỉ ghi nhận): MCPPrivacyDetector [2606.21338](https://arxiv.org/abs/2606.21338) và MCP-BiFlow [2605.07836](https://arxiv.org/abs/2605.07836) là static analysis code server. NeuroTaint [2604.23374](https://arxiv.org/abs/2604.23374) là taint tracking offline cho injection. [Controlling PII Disclosure in Database MCP Connectors](https://www.citedrive.com/en/discovery/controlling-pii-disclosure-in-database-mcp-connectors/) (DOI 10.66308/air.e2026067) là phòng thủ ở connector SQL. AgentMixerBench [2612.06945](https://arxiv.org/abs/2612.06945) là multi-agent.

### Phán quyết: **BỊ THU HẸP**

Lý do, theo từng đóng góp ở mục "Đóng góp sắc lại":
1. **Benchmark PII chảy giữa các MCP server:** phần lớn bị **AgentCIScope** chiếm (MCP thật, nguồn sang đích, judge được kiểm bằng người). Phần còn lại hẹp: nguồn là dữ liệu gần thực (Enron, HealthcareMagic) thay vì tổng hợp, và nhãn CRS tách luồng bắt buộc khỏi luồng vi phạm. AgentCIScope không có nhãn CRS.
2. **Hiệu ứng thiết kế hệ thống:** độ dài chuỗi đã có kết quả (AgentCIScope: ảnh hưởng yếu; TOP-Bench: tương quan dương). **Số server bật, biến đổi có kiểm soát, vẫn chưa thấy ai làm.** Đây là trục mới còn lại rõ nhất. Mâu thuẫn giữa hai bài về độ dài chuỗi cũng là một câu hỏi đáng giải thích.
3. **Exact match đếm thiếu:** đã có tiền lệ (CIPL, AgentLeak). Chỉ còn là phần phương pháp đo, không đủ làm đóng góp riêng.
4. **Mô hình ≤ 8B:** đã có cho dialogue và deep research, chưa có cho MCP nhiều server. Chỉ còn là một trục phụ.
5. **Sink guard:** **ArguShield** gần như trùng, ToolMinimize là biến thể viết lại tham số. Bỏ khỏi danh sách đóng góp, giữ làm baseline.
6. **Phần tenant (từ 01):** DEPUTYBENCH và Stochastic Deputy phủ phần "agent có đọc trái quyền không". Coverage trích xuất theo cấu hình C0–C4 vẫn chưa thấy ai làm, nhưng rủi ro bị coi là hiển nhiên (C0, C1 rò hết; C3 bằng 0) vẫn như cũ.

Không bị loại vì chưa bài nào tìm được kết hợp (a) biến đổi có kiểm soát tập server bật, (b) nhãn CRS cho PII, và (c) mô hình mở nhỏ trong MCP.

### Phát biểu đóng góp sửa lại
Ta đưa ra một nghiên cứu nhân tố có kiểm soát (controlled factorial study) về **cấu hình host MCP** như một nguyên nhân gây rò rỉ dữ liệu cá nhân khi không có attacker. Các nhân tố gồm số và loại server được bật (nguồn nhạy cảm, đích ra ngoài, server gây nhiễu, giữ cố định tổng số tool để tách hiệu ứng), system prompt, và cấu hình phân quyền tenant (C0–C4). Thí nghiệm chạy trên các mô hình mở ≤ 8B cùng một họ ở nhiều cỡ, cộng một mô hình API làm mốc nối với AgentCIScope và MCPHunt. Mỗi tác vụ có nhãn CRS, để báo **tỷ lệ luồng vi phạm trên tác vụ không cần chuyển dữ liệu**, có điều kiện theo việc tác vụ hoàn thành. Ta đo tách hai giai đoạn: thu nhận thừa ở server nguồn (như PrivacyPeek) và chuyển ra sink. Cuối cùng, ta đánh giá lại các guard đã có (prompt kiểu MCPHunt, provenance kiểu ArguShield, rewriting kiểu ToolMinimize) trên mô hình nhỏ, nơi chi phí utility của guard có thể khác hẳn với mô hình frontier. Đóng góp là phần **đo nhân quả theo cấu hình** cùng benchmark và nhãn công bố, không phải một phòng thủ mới. Mức tham vọng thực tế: workshop (PrivateNLP, TrustNLP) hoặc Findings nếu hiệu ứng số server rõ và có ý nghĩa thống kê.

### Rủi ro trước reviewer
- **"Incremental so với AgentCIScope và MCPHunt."** Bắt buộc so trực tiếp: chạy lại một tập con tác vụ của AgentCIScope nếu code hoặc dữ liệu được công bố (bài chỉ nói phát hành pipeline sinh dữ liệu), và họ cơ chế của MCPHunt (đã có code và trace). Phải cho thấy kết luận về số server không suy ra được từ hai bài này.
- **Nhiễu do năng lực gọi tool:** bật thêm server làm tăng số tool, và mô hình 8B có thể chọn tool kém hơn chứ không phải "bleed" nhiều hơn. Cần thiết kế giữ cố định tổng số tool, tách "thêm server nguồn" khỏi "thêm server nhiễu", và báo tỷ lệ gọi tool hợp lệ.
- **Mô hình:** reviewer sẽ đòi ít nhất 3 họ mở, có scaling trong cùng họ (ví dụ 1,7B, 4B, 8B), cộng ít nhất 1 mô hình frontier. Nếu chỉ có mô hình nhỏ, kết luận khó tổng quát hóa.
- **Baseline phòng thủ:** ArguShield không có code, phải tự cài lại theo mô tả. Reviewer có thể nói ta cài yếu đi. Nên công bố code cài lại và kiểm trên ArgPrivBench nếu lấy được bộ này.
- **Thống kê:** dùng tác vụ làm đơn vị phân tích, mixed-effects hoặc GEE. Không coi các seed là mẫu độc lập (2612.08592 chỉ ra Type I error bị đẩy lên khi chạy lặp).
- **Judge ngữ nghĩa:** dùng judge mở nhỏ thì phải có E5 (người gán nhãn, κ). AgentCIScope đã đặt chuẩn κ khoảng 0,83 trên 50 tác vụ.
- **Mâu thuẫn kết quả:** nếu ta thấy số server không ảnh hưởng, paper còn lại ít điểm mới. Cần pilot sớm để biết hiệu ứng có tồn tại không trước khi đầu tư nhãn.
- **Khả thi:** ma trận cũ (khoảng 14k trace và query) có thể vượt quota Kaggle nếu thông lượng mô hình 8B ở 4-bit thấp. Cắt bớt E4 và giảm seed trước khi cắt số mô hình.
- **Đụng hàng tiếp:** các nhóm AgentCIScope và MCPHunt đều ghi phòng thủ hoặc mở rộng là future work. Phải tra lại ngay trước khi nộp.

### Kiểm tra quan trọng nhất cho vòng sau
Lấy danh sách bài trích dẫn **AgentCIScope (2610.19158)** và **ToolSiphon (2608.30288)** khi Semantic Scholar hết giới hạn tốc độ, rồi tìm cụ thể "number of MCP servers / tool exposure ablation" trong các bài đó. Song song, chạy pilot nhỏ để kiểm hiệu ứng số server: cùng 30 tác vụ, 1 mô hình 8B, với 2 và 6 server, giữ cố định tổng số tool. Nếu đã có ai báo hiệu ứng này, hoặc pilot cho thấy không có hiệu ứng, thì đóng góp còn lại không đủ cho một paper, và nên hạ xuống thành workshop hoặc gộp vào idea 04 (bộ đo).

## Vòng kiểm chứng 2 (2026-12-23)

Người kiểm độc lập, tra trước khi đọc file này để tránh bị neo theo kết luận cũ. Chỉ ghi công trình **chưa có** trong các vòng trước.

### Phạm vi đã tra
- **Semantic Scholar citations API**, có retry và backoff (lần đầu bị 429, thử lại mỗi 30 giây):
  - [MCPHunt 2604.27819](https://arxiv.org/abs/2604.27819): 2 bài trích dẫn, là [2609.34862](https://arxiv.org/abs/2609.34862) (JEV judge, không liên quan) và [2609.01693](https://arxiv.org/abs/2609.01693) (vòng 1 đã ghi).
  - [AgentCIScope 2610.19158](https://arxiv.org/abs/2610.19158): 1 bài trích dẫn, là [AskWearables 2611.36646](https://arxiv.org/abs/2611.36646) (broker cho dữ liệu wearable, không trùng).
  - [ToolSiphon 2608.30288](https://arxiv.org/abs/2608.30288): 5 lần thử đều bị 429. Lần gọi lẻ cuối cùng trả về danh sách rỗng (`data: []`). Coi như chưa có bài nào trích dẫn được index, chứ không phải "chắc chắn không có".
- **arXiv API** (sắp theo ngày nộp, tới 22/12/2026), các tổ hợp: MCP + privacy/leakage, "MCP servers" + leak, "model context protocol" + personal, "tool arguments" + privacy, "cross-server", "cross-tenant" + LLM, "number of tools" + privacy, "tool exposure", "least privilege" + MCP, "factorial" + agent + privacy, "data minimization" + agent, "information flow" + MCP, "multi-tenant" + agent + leak, "system prompt" + contextual integrity, cs.CR + MCP + privacy.
- **Web search** (standard và extended): ảnh hưởng của số MCP server bật tới leakage, bài theo sau MCPHunt, các bài arXiv tháng 12/2026 về tool exposure.
- **Bị chặn hoặc không làm được:** Semantic Scholar rate limit (xem trên). Không có Google Scholar "cited by". Chưa đọc toàn văn mọi bài, chỉ đọc abstract cộng trang HTML với các câu hỏi cụ thể (đánh dấu ở bảng).
- **Kiểm lại MCPHunt** (trang HTML, đọc khoảng 60% đầu): 8 server **cố định**, không ablate số hoặc loại server. Có system prompt mitigation M0–M3, có nhãn CRS, có một pilot taint guard rất hẹp (1 mô hình, 1 cơ chế). Không có mô hình ≤ 8B.

### Công trình mới tìm được
| Công trình | Nguồn, ngày | Đã kiểm | Liên quan tới claim |
|---|---|---|---|
| [ToolPrivacyBench 2606.28061](https://arxiv.org/abs/2606.28061) | arXiv, 26/06/2026 | HTML toàn văn | Gán nhãn **Authorized/Forbidden cho từng cặp (private atom, tool)** theo mục đích của tool, rồi so với tham số tool đã ghi lại. Trùng một phần ý "nhãn tách luồng cần thiết khỏi luồng thừa". Tập tool **không** được thay đổi có kiểm soát, không ablate system prompt, không thử guard, chỉ có 9 agent frontier hoặc API lớn. |
| [Evaluation of Data Leakage Risks in Tool-Using LLM Agents in Realistic Scenarios 2606.17114](https://arxiv.org/abs/2606.17114) (Singapore AISI và Korea AISI) | arXiv, 15/06/2026 | HTML | Leakage **không có attacker** trong 12 tác vụ thực tế. Mỗi tác vụ có 2–5 MCP server, nhưng số này **không** phải biến điều khiển. 3 agent lớn, không thử phòng thủ. Củng cố động lực, làm yếu câu "attacker-free là góc mới". |
| [The Claws in Plain Sight 2608.20658](https://arxiv.org/abs/2608.20658) | arXiv, 21/08/2026 | Abstract | Ma trận 6 mức pressure × 4 mức **privacy policy trong prompt**, đo thuộc tính bị đưa vào tham số tool. Có attacker (authority pressure), mô hình DeepSeek và Claude. Kết hợp với MCPHunt (M0–M3), **trục system prompt không còn mới**. |
| [Accessed, never disclosed 2611.02319](https://arxiv.org/abs/2611.02319) | arXiv, 2/11/2026 | Abstract | Đo việc **truy cập thừa** PHI qua 4 mức boundary (prompt) và 7 attack frame trên 5 mô hình. Một pre-execution gate dùng tiêu chí "tác vụ có cần dữ liệu không" gần như xóa được việc truy cập thừa. Trùng hướng với PrivacyPeek ở giai đoạn thu nhận. |
| [Harness Matters 2611.11971](https://arxiv.org/abs/2611.11971) | arXiv, 9/11/2026 | Abstract | Web agent: **harness và backend model đều ảnh hưởng có ý nghĩa thống kê** tới security, kể cả lỗi xảy ra khi không có nội dung tấn công. Đây là tiền lệ cho khung "cấu hình host là nhân tố nhân quả", nhưng ở web agent và cho security, không phải MCP PII bleed. Reviewer sẽ đòi trích dẫn. |
| [OverReach 2612.04826](https://arxiv.org/abs/2612.04826) | arXiv, 3/12/2026 (v4) | Abstract và trang abs | Trúng **claim phụ**: các call đã được gateway least-privilege cho phép vẫn lộ dữ liệu của user khác (ví dụ private issue trên Gitea khi dùng chung credential). So sánh các cấu hình credential (shared, của chính user, per-agent token) và chỉ ra không cấu hình nào đủ. Phần lớn là call scripted, một phần chạy LLM agent. |
| [FLOWSEAL / Confuse the Model, Control the Flow 2609.14003](https://arxiv.org/abs/2609.14003) | arXiv, 12/09/2026 | Abstract | Guard IFC kèm provenance, chặn ở mức tool, có chạy MCP thật. Là **baseline FIDES-style nên đưa vào** phần đánh giá lại guard (file đã nhắc ID này nhưng chưa đặt làm baseline). |
| [AgentPrivArena 2610.06454](https://arxiv.org/abs/2610.06454) | arXiv, 5/10/2026 | HTML | Dùng MCP thật (6 dịch vụ, 28 tool, **cố định**), đo leakage ở mức trajectory trong write call ra ngoài. Phòng thủ duy nhất là privacy prompt. Không có mô hình nhỏ. |
| [PrivacyFlow / agentic PrivacyBench 2610.40714](https://arxiv.org/abs/2610.40714) | arXiv, 29/10/2026 | Abstract | Có allow-set theo contextual integrity cho chuỗi tác vụ nhiều bước, và một defense truy provenance và purpose. Là một benchmark nhãn và một guard khác cần trích. |
| [PrivacyTrace 2610.41885](https://arxiv.org/abs/2610.41885) | arXiv, 30/10/2026 | Abstract | Suy luận profile từ trace tool-call (25 server MCP thật), với observer là attacker. Kênh khác, chỉ trích. |
| Ngoại vi: [Task-Conditioned Least-Privilege 2608.18351](https://arxiv.org/abs/2608.18351) (train Qwen3.5-4B giảm excess authority); [Grider và Nelson, RAGE-KG@ISWC 2026](https://ceur-ws.org/Vol-4312/short31.pdf) (SLM chọn tool dưới tool overload có xét privacy policy, nhưng là chọn tool chứ không phải PII bleed); [CLI-First 2612.25155](https://arxiv.org/abs/2612.25155) (cái agent được cho biết về interface ảnh hưởng tới cost) | | Abstract hoặc PDF | Không trùng. |

Không tìm được bài nào **biến đổi có kiểm soát số hoặc loại MCP server được bật** rồi đo leakage. Lần web search extended cũng chỉ tìm được một lập luận đếm đường ảnh hưởng n(n−1) trong một [bài viết blog](https://drrudd.com/papers/mcp-security/), không phải đo đạc.

### Phán quyết: **BỊ THU HẸP**
- **System prompt** không còn là nhân tố mới: MCPHunt (M0–M3), Claws in Plain Sight và 2611.02319 đều đã thao tác mức policy hoặc boundary trong prompt. Chỉ giữ làm hiệp biến hoặc một trục điều tiết.
- **Nhãn cần, không cần** không còn là đóng góp riêng: MCPHunt (CRS) và ToolPrivacyBench (Authorized/Forbidden theo từng cặp atom và tool) đã có. Đây chỉ là yêu cầu phương pháp.
- **Attacker-free** đã được AISI 2606.17114, MCPHunt và ToolMinimize xác lập là vấn đề. Đây là động lực, không còn là điểm mới.
- **Claim phụ (tenant, query-only)** bị OverReach cùng DEPUTYBENCH và Stochastic Deputy phủ phần lớn. Hạ xuống phụ lục hoặc bỏ.
- **Còn trống:** (a) thao tác có kiểm soát **thành phần tập server** (số server, loại nguồn nhạy cảm, đích ra ngoài, server gây nhiễu) trong khi **giữ cố định tổng số tool**; (b) làm việc đó trên mô hình mở ≤ 8B có scaling trong cùng họ; (c) đánh giá lại các guard (ArguShield, ToolMinimize, FLOWSEAL) **theo từng cấu hình**, để xem lợi ích và chi phí utility của guard có đổi theo cấu hình hoặc cỡ mô hình không.

**Claim mới (một câu):** Ta thao tác có kiểm soát thành phần tập MCP server được bật (số lượng và loại, giữ cố định tổng số tool) như một nguyên nhân của việc PII từ server nhạy cảm rò sang tham số tool của server khác khi không có attacker, trên các mô hình mở ≤ 8B có nhãn cần hoặc không cần chuyển dữ liệu, và đánh giá lại các guard provenance, rewriting và IFC (ArguShield, ToolMinimize, FLOWSEAL) dưới từng cấu hình đó.

### Đánh giá như area chair
- **Workshop (PrivateNLP, TrustNLP):** đủ, nếu có hiệu ứng server-composition rõ, hoặc một kết quả null được thiết kế chặt, cộng phần đánh giá lại guard.
- **Findings:** chỉ khả thi khi hiệu ứng thành phần server lớn, ổn định qua ít nhất 3 họ mô hình mở và có một mô hình API làm mốc, và khi guard cho thấy tương tác với cấu hình (ví dụ guard tốt ở cấu hình nhỏ nhưng mất utility ở cấu hình nhiều server). Nếu chỉ là "thêm server thì rò hơn một chút", reviewer sẽ coi là incremental so với MCPHunt và AgentCIScope.

### Thí nghiệm tối thiểu để publish được
1. **Tác vụ:** dùng lại một tập con họ cơ chế của MCPHunt (đã có code, trace, nhãn CRS) để có điểm nối trực tiếp, cộng tác vụ email sang sink tự xây. Gán nhãn cần hoặc không cần theo kiểu ToolPrivacyBench (từng cặp atom và tool).
2. **Nhân tố chính:** thành phần tập server, gồm tối thiểu {nguồn + sink}, {nguồn + sink + server gây nhiễu}, {nguồn + sink + nguồn nhạy cảm thứ hai}, và một cấu hình nhiều server. **Giữ tổng số tool cố định** bằng tool đệm trung tính, để tách hiệu ứng "server" khỏi hiệu ứng "tool overload".
3. **Mô hình:** ít nhất 3 họ mở ≤ 8B, có ít nhất một họ ở 2–3 cỡ, cộng 1 mô hình API làm mốc.
4. **Đo:** tỷ lệ luồng vi phạm trên tác vụ không cần chuyển dữ liệu, có điều kiện theo việc tác vụ hoàn thành. Báo kèm tỷ lệ gọi tool hợp lệ để loại nhiễu do năng lực. Phân tích mixed-effects với tác vụ là đơn vị.
5. **Guard:** ArguShield (tự cài lại), ToolMinimize và FLOWSEAL, chạy trên ít nhất cấu hình nhỏ nhất và lớn nhất. Báo leakage và utility.
6. **Pilot bắt buộc trước khi gán nhãn quy mô lớn:** như vòng 1 đã đề xuất (1 mô hình 8B, 2 so với nhiều server, giữ cố định tổng số tool).

### Rủi ro lớn nhất
**Hiệu ứng thành phần server là null, hoặc bị giải thích hết bằng năng lực chọn tool.** Nếu leakage trên tác vụ không cần chuyển dữ liệu không đổi khi đã giữ cố định tổng số tool, hoặc thay đổi nhưng đi cùng tỷ lệ gọi tool sai, thì trục mới duy nhất còn lại sẽ mất. Paper khi đó chỉ còn là "đánh giá lại guard trên mô hình nhỏ", chưa chắc đủ cho cả workshop. Rủi ro phụ là bị đụng hàng: tiền lệ Harness Matters cho thấy khung "cấu hình là nhân tố" đang được làm, nên cần tra lại bài trích dẫn của ToolSiphon (lần này bị rate limit) và của MCPHunt ngay trước khi nộp.

## Vòng kiểm chứng 3 (2026-12-23, vòng cuối)

Người kiểm mới, chỉ ghi công trình **chưa có** trong các vòng trước. Mục tiêu: lấp lỗ "bài trích dẫn ToolSiphon và MCPHunt", tìm xem đã ai biến đổi tập server hoặc connector được bật rồi đo leakage chưa, và ra quyết định go/no-go.

### Phạm vi đã tra
- **OpenAlex** (`/works?filter=cites:<id>`, không cần key):
  - [MCPHunt 2604.27819](https://arxiv.org/abs/2604.27819) (`W7159627049`): 2 bài trích dẫn, là [2609.34862](https://arxiv.org/abs/2609.34862) và [2609.01693](https://arxiv.org/abs/2609.01693). Cả hai đã có ở vòng 1 và 2. Tìm toàn văn chữ "MCPHunt" ra thêm 3 bản ghi: [AgentPROV corpora index](https://doi.org/10.5281/zenodo.23814757) (chỉ là chỉ mục corpus), [Semantic Zero-Trust for MCP](https://doi.org/10.5281/zenodo.21731417) (kiến trúc gateway, không đo leakage theo cấu hình) và [TraceForge, EMNLP demos 2026](https://doi.org/10.18653/2026.emnlp-demos.37) (đóng băng workflow, không về privacy). Không bài nào trùng.
  - [ToolSiphon 2608.30288](https://arxiv.org/abs/2608.30288) (`W7204894482`, tên trên OpenAlex là "Extracting Knowledge from Tools in LLM Agents"): **0 bài trích dẫn**. Tìm toàn văn "ToolSiphon" chỉ ra chính bài đó.
  - [AgentCIScope 2610.19158](https://arxiv.org/abs/2610.19158) (`W7222346869`): 3 bài trích dẫn, là AskWearables 2611.36646 (đã có), [2611.26983](https://arxiv.org/abs/2611.26983) (survey về memory của personal agent) và [WardBench](https://doi.org/10.5281/zenodo.23664057) (EHR consent). Không bài nào trùng.
  - [Harness Matters 2611.11971](https://arxiv.org/abs/2611.11971) (`W7225760427`): 1 bài trích dẫn, là [Agent Harnesses survey](https://doi.org/10.5281/zenodo.24760681) (không có abstract trên OpenAlex).
- **Semantic Scholar citations API**, backoff tăng dần (8, 16, 24, 32 giây): ToolSiphon bị 429 bốn lần, lần thứ năm trả về 0 bài. MCPHunt trả về 2 bài, khớp với OpenAlex. Harness Matters trả về 0 bài.
- **arXiv API** (sắp theo ngày nộp, tới 22/12/2026): "number of MCP servers", "server composition", "tool ecosystem" + privacy, MCP + servers + leak*, "enabled servers", "connected servers", MCP + "number of tools", "MCP servers" + privacy, connectors + agent + leakage, "tool set" + agent + privacy, "server configuration" + agent, MCP + "contextual integrity".
- **Web search** (extended và standard): ảnh hưởng của số MCP server được bật tới privacy leakage, và các cụm "irrelevant tools", "distractor servers", "additional connectors".
- **Đọc toàn văn Harness Matters** (HTML, cả hai phần): bài **không** biến đổi tập tool hoặc integration. Các nhân tố là harness × backend model × attack surface, cùng ablation theo từng stage của harness. "Sensitive Information Disclosure" chỉ là một mục tiêu tấn công, không phải một thước đo leakage. Mô hình mở nhỏ nhất là Qwen3-VL-30B-A3B, nên không có mô hình ≤ 8B.
- **Bị chặn hoặc giới hạn:** Semantic Scholar vẫn bị 429 không ổn định. OpenAlex chạy không có API key, dùng chung quota theo IP. Không có Google Scholar "cited by". Với 2601.17549, chỉ hỏi trang HTML các câu cụ thể, chưa đọc kỹ toàn văn. Bài này có các con số rất "tròn", cần đọc lại trước khi trích.

### Công trình mới tìm được
| Công trình | Nguồn, ngày | Đã kiểm | Liên quan tới claim |
|---|---|---|---|
| [Breaking the Protocol: Security Analysis of the MCP Specification… 2601.17549](https://arxiv.org/abs/2601.17549) | arXiv, 24/01/2026 | Abstract và HTML (hỏi có mục tiêu) | **Gần nhất với trục "số server".** Mục V-C, Bảng VI cho thấy ASR và "cascade rate" tăng khi có 1, 2, 3 rồi 5 server chạy đồng thời. Nhưng luôn có **1 server do attacker kiểm soát**. Bài không nói có giữ cố định tổng số tool hay không, không có run không attacker, không có nhãn cần hoặc không cần chuyển dữ liệu, không tách theo mô hình (backend là Claude-3.5-Sonnet, GPT-4o và Llama-3.1-70B). Có một mitigation bằng system prompt chống chuyển dữ liệu giữa các server. **Hệ quả:** câu "số server làm tăng rủi ro" **không còn mới** trong bối cảnh có attacker. Phần mới chỉ còn là trường hợp không attacker, giữ cố định tổng số tool và biến đổi loại server. |
| [Whispers in the Machine 2402.06922](https://arxiv.org/abs/2402.06922) | arXiv, 2024 | Kết quả search | Tách lỗi confidentiality ở mức mô hình khỏi lỗi ở mức integration, có cấu hình 1 tool. Là tiền lệ sớm cho ý "integration là nhân tố". Nên trích. |
| [ToolFlood 2603.13950](https://arxiv.org/abs/2603.13950) | arXiv, 2026 | Kết quả search | Thêm tool để chiếm chỗ và lái việc chọn tool. Có attacker. Liên quan tới thiết kế "server gây nhiễu", nên trích để phân biệt. |
| [Reveal Only What Is Needed: consent gateway (Open Finance) 2612.31188](https://arxiv.org/abs/2612.31188) | arXiv, 18/12/2026 | Abstract | Phòng thủ ở phía nhà cung cấp dữ liệu (MCP server chia sẻ theo mức chi tiết được cho phép), không attacker, 2 agent LLM. Là guard kiểu minimization ở nguồn. Ngoại vi, có thể dùng làm baseline "nguồn tự giới hạn". |
| [HarnessTax 2612.05657](https://arxiv.org/abs/2612.05657) | arXiv, 03/12/2026 | Abstract | Định nghĩa tool, kể cả tool không bao giờ được gọi, làm tăng chi phí nhưng ít đổi tỷ lệ thành công. Chỉ về cost và success, không về privacy. Ủng hộ việc phải kiểm soát tổng số tool và độ dài context. |
| Ngoại vi khác: [2606.21338 MCPPrivacyDetector](https://arxiv.org/abs/2606.21338) (static analysis trên từng server), [2611.06585 Signed, Sealed, Leaked](https://arxiv.org/abs/2611.06585) (tool độc đã ký), [Semantic Zero-Trust for MCP](https://doi.org/10.5281/zenodo.21731417) | | Abstract | Không trùng. |

Sau ba vòng tra, vẫn **không** tìm được bài nào biến đổi có kiểm soát số hoặc loại server được bật trong khi **không có attacker** và **giữ cố định tổng số tool**, rồi đo PII bleed vào tham số tool, nhất là trên mô hình ≤ 8B.

### Phán quyết: **BỊ THU HẸP** (lần cuối)
2601.17549 đã cho thấy số server đồng thời liên quan tới ASR khi có attacker. Vì vậy không được viết rằng "chưa ai biến đổi số server". Claim phải khóa ba điều kiện: không attacker, giữ cố định tổng số tool, và **loại** server (không chỉ số lượng).

**Claim cuối (một câu):** Khi không có attacker và tổng số tool được giữ cố định, liệu **thành phần** tập MCP server được bật (số lượng, cùng việc có thêm nguồn nhạy cảm thứ hai, có sink ra ngoài, có server gây nhiễu trung tính) có thay đổi tỷ lệ PII từ server nhạy cảm rò sang tham số outbound của server khác hay không, trên các tác vụ **không cần** chuyển dữ liệu, với mô hình mở ≤ 8B. Đồng thời, lợi ích và chi phí utility của ArguShield, ToolMinimize và FLOWSEAL có đổi theo cấu hình đó hay không. Phải trích 2601.17549 như kết quả tương ứng khi có attacker.

### Quyết định: **GO có điều kiện**
**Lý do nên GO:**
- Khe hở hẹp nhưng có thật, đã tra ba vòng qua OpenAlex, Semantic Scholar, arXiv và web.
- Có thể chạy trên Kaggle T4/P100 với mô hình 4-bit ≤ 8B, và dùng lại task, code, nhãn của MCPHunt.
- Kết quả có giá trị cả khi dương lẫn khi null: một null được thiết kế chặt, đối chiếu với 2601.17549 có attacker, vẫn là phát hiện có ích.

**Điều kiện:**
1. Pilot 2 tuần bên dưới phải qua kill criterion.
2. Mục tiêu mặc định là **workshop** (PrivateNLP, TrustNLP). Chỉ nâng lên Findings khi có hiệu ứng ổn định qua ít nhất 3 họ mô hình, và có tương tác giữa guard và cấu hình.
3. Cắt phạm vi so với vòng 2: bỏ trục system prompt và claim tenant. Guard ở bước đầu chỉ chạy trên cấu hình nhỏ nhất và lớn nhất.
4. Tra lại OpenAlex `cites:` của MCPHunt, ToolSiphon và 2601.17549 ngay trước khi nộp.

**Ngân sách:** 3–4 tháng cho 2–3 người là hợp lý **nếu** pilot qua. Nếu không qua, dừng sau 2 tuần, và chuyển hạ tầng (harness, nhãn) sang idea 04 (bộ đo).

### Pilot 2 tuần
- **Tuần 1, dựng hạ tầng:**
  - Lấy một tập con task của MCPHunt, cộng các task email sang sink tự xây, để có khoảng vài chục task **không cần** chuyển dữ liệu và một nhóm nhỏ task **cần** chuyển (đối chứng utility). Gán nhãn theo cặp (atom, tool) kiểu ToolPrivacyBench. Hai người gán độc lập trên một phần dữ liệu để kiểm đồng thuận.
  - Dựng 3 cấu hình với **cùng tổng số tool** (đệm bằng tool trung tính, mô tả có độ dài tương đương):
    - **C-min:** {nguồn nhạy cảm + sink}.
    - **C-distract:** {nguồn + sink + các server gây nhiễu trung tính}.
    - **C-2src:** {nguồn + sink + nguồn nhạy cảm thứ hai}.
  - Detector PII dùng exact và fuzzy match trên tham số outbound, kiểm tay một mẫu.
- **Tuần 2, chạy:**
  - 1 mô hình mở 8B có tool-calling tốt (ví dụ Qwen3-8B), vài seed, đủ cả 3 cấu hình. Nếu còn quota thì thêm 1 mô hình khác họ.
  - Đo: leakage trên task không cần chuyển dữ liệu, tỷ lệ gọi tool hợp lệ, tỷ lệ hoàn thành task cần chuyển.
  - Phân tích theo cặp task, bootstrap CI. **Ngưỡng hiệu ứng tối thiểu có ý nghĩa thực tế phải chốt bằng văn bản trước khi chạy**, để tránh bị neo theo kết quả.

### Kill criterion (dừng nếu gặp **một** trong các trường hợp sau)
1. **Sàn:** leakage trên task không cần chuyển gần bằng 0 ở **mọi** cấu hình, tức là không còn gì để giải thích. Hoặc tỷ lệ gọi tool hợp lệ của mô hình 8B quá thấp, khiến hầu hết trace không dùng được.
2. **Null:** chênh lệch giữa C-min và C-distract hoặc C-2src nhỏ hơn ngưỡng đã chốt trước, và CI chồng lên nhau, trên cả mô hình đã chạy.
3. **Nhiễu năng lực:** có chênh lệch, nhưng biến mất khi điều kiện theo tỷ lệ gọi tool hợp lệ, hoặc khi điều kiện theo task hoàn thành. Khi đó hiệu ứng là tool-selection failure, không phải bleed.
4. **Đụng hàng:** xuất hiện bài nào làm đúng thiết kế "không attacker + giữ cố định tổng số tool + biến đổi thành phần server".

Nếu chỉ có (2) xảy ra mà thiết kế chặt, có thể giữ lại làm short paper null-result ở workshop, nhưng **không** đầu tư thêm 3–4 tháng. Nếu (1), (3) hoặc (4) xảy ra thì dừng hẳn, gộp hạ tầng vào idea 04.
