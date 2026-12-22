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
