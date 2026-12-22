---
title: "Ngân sách context cho tool: số lượng tool, độ dài mô tả và nạp động"
type: research-idea
topic: llm-agents/context-harness-engineering
status: scoping
owner:
date: 2026-12-22
seed_papers: []
gaps: [H4]
tags: [tool-selection, tool-retrieval, mcp, context-budget, deferred-loading]
target_venue: "Findings (ACL/EMNLP) hoặc workshop về agent / tool use"
repo:
---

# Ngân sách context cho tool

## Một câu
Vẽ **bề mặt** (không chỉ một đường cong) độ chính xác chọn tool và độ chính xác tham số theo hai trục tách rời nhau: **số tool** (10 đến 500) và **tổng token mô tả**. So sánh ba cách đưa tool vào context: nạp sẵn toàn bộ (eager), nạp động (deferred: chỉ đưa tên hoặc tên kèm một dòng tóm tắt, mô hình tự gọi một tool tìm kiếm để lấy schema), và retrieval tool theo embedding (pipeline lấy top-k trước khi gọi mô hình). Đo trên mô hình mở cỡ 8–32B.

## Động lực
- Hai bài năm 2026 (2602.14878, 2602.18914) đo **chất lượng** mô tả tool, không quét số lượng tool.
- Về **số lượng**, các vendor chỉ đưa ra khuyến nghị: OpenAI khuyên "fewer than 20 functions" lúc bắt đầu một lượt và tự gọi đó là gợi ý mềm; tài liệu Tool Search Tool của Anthropic nói khả năng chọn đúng tool giảm khi vượt 30–50 tool. Đã có vài bài đo suy giảm theo số tool khi nạp toàn bộ (LongFuncEval, stress test trong RAG-MCP, MCP Gateway), nhưng các bài này **gộp số tool với tổng token**: thêm tool là thêm token.
- Harness hiện nay (Claude Code, OpenAI Responses `tool_search`, OpenRouter) đã dùng nạp tool động. Anthropic công bố số liệu nội bộ (Opus 4: 49% lên 74%; Opus 4.5: 79.5% lên 88.1%) nhưng không mô tả phương pháp. Các đo đạc công khai còn lại là blog hoặc repo nhỏ, cho kết quả trái chiều, và không có bài nào đo trên mô hình mở cỡ nhỏ. Xem mục Đào sâu.

## Thiết kế (tóm tắt, chi tiết ở mục Đào sâu)
- **Kho tool:** lấy tác vụ có đáp án từ BFCL. Lấy tool gây nhiễu từ schema MCP thật (LiveMCPTool, MCP-Bench) và từ corpus ToolRet. Thêm tool gần trùng chức năng để tăng độ khó.
- **Tác vụ:** câu hỏi một bước, có sẵn đáp án tool và tham số đúng. Chỉ cần đo **bước chọn tool**, không chạy cả tác vụ, nên chi phí rẻ.
- **Biến số:** số tool × độ dài mô tả (ngắn, chuẩn, dài) × chiến lược nạp × mô hình. Thêm điều kiện **cùng tổng token** để tách hiệu ứng số tool khỏi hiệu ứng độ dài.
- **Metric:** độ chính xác chọn tool, độ chính xác tham số (chỉ tính khi đã chọn đúng tool), số tool bịa ra, token đầu vào, số bước phụ, độ trễ.

## Bước tiếp theo
Xem cuối mục Đào sâu.

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** khoảng 12 lần web search (arXiv, ACL Anthology, MDPI, tài liệu vendor, blog và GitHub). Đã mở trang abstract hoặc HTML toàn văn của: LongFuncEval (2505.10570), RAG-MCP (2505.03275), LiveMCPBench (2508.01780), Tool Recommendation / Arcade (2610.23707), Too Many Tools / RPS (Algorithms 19(6):447), cùng bài viết của Anthropic, repo `llm-tool-search-benchmark` và blog agentailor. Với ToolMenuBench, Tool Attention, MCP Gateway, TRACER, Agent-as-a-Tool, Bitter Lesson, 2610.41905, 2602.14878 và 2602.18914 thì mới đọc trang abstract. ToolLLM/ToolBench, Gorilla/APIBench, AnyTool, MCP-Zero, MCP-Universe, MCP-Bench và BFCL mới chỉ thấy qua snippet và trích dẫn ở bài khác, chưa mở lại toàn văn. Các số dưới đây lấy từ đúng những trang đã mở.

### Kết luận novelty: **mở một phần (partial)**

| Câu hỏi | Trạng thái | Bằng chứng |
|---|---|---|
| Độ chính xác giảm khi nạp toàn bộ và tăng số tool? | **Đã có** | LongFuncEval: 8K đến 120K token, khoảng 49 đến 741 tool (Bảng 3), độ chính xác AST giảm 94% (Mistral-Large) và 12.88% (GPT-4o) ở tập simple (Bảng 1). Stress test của RAG-MCP: số trong bài chỉ có dạng heat map (Hình 3). MCP Gateway (2607.15593): theo snippet tìm kiếm, ToolBench giảm từ 100% ở 15 tool xuống 94.4% ở 640 tool; con số này chưa kiểm trong toàn văn. |
| Retrieval theo embedding so với nạp toàn bộ? | **Đã có, cho từng trường hợp riêng** | RAG-MCP (Bảng 1: 43.13% so với 13.62%, một mô hình qwen-max, 20 lượt thử), TRACER (2610.21267), MCP-Zero (2506.01056), ablation k trong LiveMCPBench, RPS (Algorithms 2026). Chưa có bài nào quét số tool một cách có hệ thống cho cả ba chiến lược. |
| Nạp động (mô hình tự gọi tool tìm kiếm) có được đánh giá không? | **Chỉ có bằng chứng yếu, trái chiều** | Anthropic: số liệu nội bộ, không công bố phương pháp. Repo GitHub, 20 tác vụ: deferred **kém hơn** eager ở cả 20/40/80 tool. Blog agentailor, 1342 lượt chạy: độ chính xác gần như không đổi, chênh lệch chủ yếu nằm ở chi phí. Arcade 2610.23707: đo chi phí phiên chạy, không quét số tool, tác giả ghi "found no published evaluation" cho bản của OpenAI và AWS. Tool Attention (2604.21816): benchmark **mô phỏng**, kết quả đầu cuối chỉ là dự phóng. Chưa thấy bài peer-reviewed nào. |
| Tách hiệu ứng **số tool** khỏi hiệu ứng **tổng token mô tả**? | **Chưa thấy** | Mọi bài trên đều tăng số tool kéo theo tăng token. 2602.14878 có thay đổi độ dài mô tả qua ablation thành phần, nhưng giữ cố định bộ 856 tool. |
| Độ chính xác **tham số** tách riêng khỏi độ chính xác chọn tool, theo số tool? | **Chưa thấy** | LongFuncEval dùng AST accuracy gộp tên hàm và tham số. RAG-MCP chỉ nhắc "mis-parameterized" một cách định tính. Blog agentailor chỉ kiểm tool nào được gọi và đáp án cuối. |
| Nạp động trên **mô hình mở ≤32B** (mô hình có biết gọi tool tìm kiếm không)? | **Chưa thấy** | Các đánh giá nạp động đều dùng mô hình đóng của vendor. |

### Bảng công trình gần nhất

| Công trình | Đã làm | Ta thêm |
|---|---|---|
| [LongFuncEval, Kate et al. (IBM), arXiv 2505.10570](https://arxiv.org/abs/2505.10570) (đã mở toàn văn) | Nạp toàn bộ, chèn tool BFCL làm nhiễu cho tới 120K token, thay đổi vị trí tool đúng. 9 mô hình, có các mô hình 8B và 32B. Metric AST gộp | Thêm chiến lược retrieval và nạp động. Tách số tool khỏi token. Tách metric tham số |
| [RAG-MCP, Gan & Sun, arXiv 2505.03275](https://arxiv.org/abs/2505.03275) (đã mở toàn văn) | Stress test N MCP server (một server đúng), so blank / keyword / RAG. Một mô hình, 20 tác vụ web search | Nhiều mô hình mở, cỡ mẫu lớn, có metric tham số, có nạp động |
| [Tool Recommendation (Arcade), arXiv 2610.23707](https://arxiv.org/abs/2610.23707) (đã mở toàn văn) | Retriever 1.2B. Đo chi phí phiên chạy so với danh sách tĩnh 100 tool, trên Codex và Claude Code. Cost model ước lượng danh sách tĩnh rẻ hơn khi dưới khoảng 25–28 tool | Đo độ chính xác (không chỉ chi phí) theo cả lưới số tool, trên mô hình mở |
| [LiveMCPBench, arXiv 2508.01780](https://arxiv.org/abs/2508.01780) (đã mở toàn văn) | 70 server, 527 tool. Agent dùng Route (retrieval) rồi Execute. Lỗi retrieval chiếm 50% số thất bại. Ablation k: k=1 làm Claude-Sonnet-4 giảm từ 78.95% xuống 64.21% | Dùng lại 527 schema làm nguồn tool nhiễu. So Route với nạp toàn bộ và nạp động |
| [Too Many Tools, Too Much Confusion?, Algorithms 19(6):447, 2026](https://www.mdpi.com/1999-4893/19/6/447) (đã mở toàn văn) | Framework RPS, đo recall. Stress test chèn 0–50 tool nhiễu khó (hard negative) | Đo độ chính xác chọn tool của LLM, không chỉ recall của retriever |
| [Anthropic, Advanced tool use (24/11/2025)](https://www.anthropic.com/engineering/advanced-tool-use); [Tool search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) | Số nội bộ: 49→74% (Opus 4), 79.5→88.1% (Opus 4.5), giảm 85% token. Không mô tả phương pháp | Đánh giá công khai, tái lập được |
| [llm-tool-search-benchmark (GitHub)](https://github.com/UmutSahin0/llm-tool-search-benchmark); [agentailor blog](https://blog.agentailor.com/posts/when-to-use-progressive-tool-disclosure) | Eager so với deferred trên mô hình đóng. Repo: 20 tác vụ, deferred kém hơn eager. Blog: 9 đến 336 tool, độ chính xác gần như bằng nhau | Chuẩn hóa thiết kế, cỡ mẫu đủ lớn, mô hình mở |
| Đọc ở mức abstract: [ToolMenuBench 2606.15508](https://arxiv.org/abs/2606.15508), [Tool Attention 2604.21816](https://arxiv.org/abs/2604.21816), [MCP Gateway 2607.15593](https://arxiv.org/abs/2607.15593), [TRACER 2610.21267](https://arxiv.org/abs/2610.21267), [Agent-as-a-Tool 2612.08227](https://arxiv.org/abs/2612.08227), [Retrieval structures 2610.41905](https://arxiv.org/abs/2610.41905), [ToolRet, Findings ACL 2025](https://aclanthology.org/2025.findings-acl.1258) | Lọc menu tool (ToolMenuBench: 32.1% khi lộ toàn bộ tool, 85.7% với CMTF), gating mô phỏng, gateway ở quy mô cloud, retrieval theo trajectory, đánh đổi token, độ đầy đủ khi tác vụ cần nhiều tool, benchmark retrieval 43k tool | Cần đọc toàn văn ToolMenuBench và MCP Gateway để chắc chắn hai bài này không quét số tool × token |

### Phần còn lại cho ta
1. **Bề mặt hai chiều số tool × tổng token**, trong đó có điều kiện cùng tổng token (ít tool mô tả dài, hoặc nhiều tool mô tả ngắn). Câu hỏi: suy giảm đến từ **số lựa chọn** hay từ **độ dài context**?
2. **So ba chiến lược trên cùng một lưới thí nghiệm**: eager, deferred do mô hình tự tìm, và pipeline embedding top-k. Có thêm biến thể deferred "chỉ tên" và "tên kèm một dòng tóm tắt".
3. **Tách lỗi**: chọn sai tool, sai tham số khi đã chọn đúng tool, bịa tên tool (dễ gặp khi chỉ đưa tên, vì theo 2602.18914 có 73% server trùng tên tool), không gọi tool tìm kiếm, viết truy vấn tìm kiếm kém.
4. **Mô hình mở 8–32B**. Đây là nhóm mô hình mà các bài trên ít đo hoặc không đo, và ta chạy được bằng tài nguyên của nhóm.
5. **Điểm hòa vốn**: từ bao nhiêu tool hoặc bao nhiêu token thì nạp động bắt đầu thắng về độ chính xác và về chi phí (có tính prefix caching), đo riêng cho từng mô hình.

### Đóng góp (đã làm sắc)
- C1. Bộ benchmark mở, tái lập được, để đo **tool context budget**. Tác vụ BFCL có đáp án, được ghép với tool nhiễu từ MCP thật theo ba mức tương đồng: ngẫu nhiên, cùng miền, gần trùng. Mỗi tool có ba phiên bản mô tả.
- C2. Bề mặt độ chính xác (tool, tham số) theo số tool × token, kèm hồi quy cho biết hiệu ứng của số tool và của token có tách được hay không.
- C3. Đánh giá công khai đầu tiên (tính tới 2026-12-22, theo phạm vi đã tra) so sánh eager, deferred và embedding retrieval trên mô hình mở, có phân loại lỗi.
- C4. Khuyến nghị thực hành cho harness: ngưỡng nên chuyển sang nạp động với từng cỡ mô hình, và có nên giữ vài tool hay dùng ở dạng nạp sẵn không (docs Anthropic khuyên giữ 3–5 tool).

### Thiết kế chi tiết
- **Tác vụ gốc:** BFCL `simple`, `multiple` và `live_simple` (LongFuncEval dùng 858 mẫu từ các tập này), có bộ chấm AST cho tên hàm và tham số. Bổ sung khoảng 200–300 câu hỏi một bước dựng trên 527 tool của LiveMCPTool: dùng LLM sinh rồi người kiểm lại, để có tác vụ mang phong cách MCP.
- **Tool nhiễu:** schema từ LiveMCPTool (527 tool), MCP-Bench (250 tool) và corpus ToolRet. Tạo ba mức nhiễu: ngẫu nhiên, cùng miền (lọc theo embedding), và gần trùng (top-k tương đồng với tool đúng).
- **Độ dài mô tả:** ngắn (chỉ tên và câu đầu), chuẩn (bản gốc), dài (bổ sung theo kiểu 2602.14878). Đo token thật bằng tokenizer của từng mô hình.
- **Lưới thí nghiệm:** số tool ∈ {10, 25, 50, 100, 200, 500} × độ dài ∈ {ngắn, chuẩn, dài} × chiến lược ∈ {eager, deferred-chỉ-tên, deferred-tên+tóm tắt, embedding top-k với k ∈ {5, 10}, oracle (chỉ đưa tool đúng)}. Thêm lát cắt cùng tổng token: cố định T ∈ {8K, 32K}, thay đổi cặp (số tool, độ dài). Mỗi ô lặp 2 hoán vị vị trí tool, giải mã greedy.
- **Hiện thực deferred:** một tool `search_tools(query)` dùng BM25, có thêm biến thể dùng embedding. Tool này trả về đầy đủ schema của top-k tool. Cho tối đa 3 lượt tìm. Hiện thực theo cơ chế công khai của Anthropic và OpenAI, nhưng tự dựng để chạy được với mô hình mở.
- **Mô hình:** Qwen3-8B, Llama-3.1-8B-Instruct, một mô hình đã tinh chỉnh cho function calling (ToolACE-8B hoặc xLAM-2-8B), Qwen3-32B bản lượng tử hóa nếu vừa bộ nhớ, và 1–2 mô hình API rẻ làm mốc tham chiếu. Embedding: Qwen3-Embedding-0.6B (LiveMCPBench dùng mô hình này) và BGE.
- **Metric:** độ chính xác chọn tool; độ chính xác tham số theo AST, chỉ tính khi đã chọn đúng tool; tỷ lệ tool bịa ra; tỷ lệ không gọi tool; Recall@k của bước retrieval; số lượt tìm; token prefill; độ trễ.
- **Phân tích:** hồi quy logistic có hiệu ứng hỗn hợp (mixed-effects), dạng `đúng ~ log(số tool) + log(token) + chiến lược × mô hình + mức nhiễu + (1|câu hỏi)`. Ước lượng điểm hòa vốn và khoảng tin cậy bằng bootstrap.
- **Chi phí (ước lượng định tính, cần đo ở bản thử):** mỗi lượt là một bước sinh ngắn. Chi phí bị chi phối bởi prefill ở ô eager 500 tool. Với vLLM prefix caching, khối tool dùng chung cho mọi câu hỏi trong một ô, nên phần lớn prefill chỉ tính một lần. Điểm nghẽn có thể là bộ nhớ KV cache trên T4/P100 ở context vài chục nghìn token. Lúc đó cần giới hạn số tool tối đa theo từng mô hình, hoặc chạy ô lớn nhất bằng API. Chưa có số giờ GPU, sẽ đo ở bản thử.
- **Venue:** Findings ACL/EMNLP, hoặc workshop về agent và tool use. Nếu kết quả mỏng thì nhắm hội nghị trong nước (KSE, SoICT). Chưa tra hạn nộp.

### Rủi ro
- **Bị đi trước:** lĩnh vực này ra bài hằng tháng (riêng tháng 10–12/2026 đã có 2610.23707, 2610.21267, 2610.41905, 2612.08227). Cần đọc toàn văn ToolMenuBench và MCP Gateway ngay, và chạy bản thử sớm.
- **Hiệu ứng trần:** có bài thấy độ chính xác gần như không đổi (Agent-as-a-Tool giữ trên 99.6% ở 200 tool, theo snippet; blog agentailor đạt 59/60). Cách giảm rủi ro: dùng nhiễu gần trùng và mô hình nhỏ.
- **Nhiễm dữ liệu:** BFCL đã công khai và có thể nằm trong dữ liệu huấn luyện. Phần tác vụ tự dựng trên MCP dùng để kiểm chéo.
- **Yếu tố gây nhiễu từ cách hiện thực:** chất lượng tool tìm kiếm (BM25 hay embedding, k) ảnh hưởng tới kết quả của deferred. Phải báo cáo riêng cả Recall@k.
- **Giới hạn context của mô hình và phần cứng:** ô 500 tool có thể vượt quá context mô hình hỗ trợ tốt, hoặc vượt bộ nhớ.

### 3 bước tiếp theo
- [ ] Đọc toàn văn ToolMenuBench (2606.15508), MCP Gateway (2607.15593) và TRACER (2610.21267) để xác nhận không bài nào tách số tool khỏi token và không bài nào so nạp động trên mô hình mở. Mở lại cả MCP-Zero và BFCL v4.
- [ ] Dựng kho tool: tác vụ BFCL kèm nhiễu từ LiveMCPTool, MCP-Bench và ToolRet. Đo phân bố token mỗi tool. Sinh ba phiên bản mô tả và kiểm tay 50 mẫu xem nghĩa có giữ nguyên không.
- [ ] Làm thử với Qwen3-8B, số tool ∈ {10, 50, 200}, so eager, embedding top-5 và deferred-chỉ-tên trên 100 câu hỏi. Kiểm tra hiệu ứng trần và đo thời gian GPU thật trên Kaggle.

### Sửa so với bản seed
- Bản seed ghi "hơn khoảng 20 tool thì giảm chất lượng" là phát biểu của một vendor. Thực ra đây là khuyến nghị của OpenAI ("fewer than 20 functions", gợi ý mềm). Anthropic thì nói 30–50 tool.
- Bản seed nói ảnh hưởng của số lượng tool "chưa thấy kiểm chứng có kiểm soát". Câu này **sai**: LongFuncEval, RAG-MCP và MCP Gateway đã đo suy giảm theo số tool khi nạp toàn bộ.
- Bản seed nói "chưa có đánh giá công khai" về nạp động. Câu này **chỉ đúng một phần**: đã có số nội bộ của Anthropic, một repo và một blog đo eager so với deferred, và bài Arcade đo chi phí phiên chạy. Cái còn thiếu là đánh giá có kiểm soát, công khai phương pháp, trên mô hình mở.
- Hàng H4 trong `gaps.md` và hàng tương ứng trong README chủ đề còn giữ hai nhận định trên. Lần này không sửa hai file đó, nên cập nhật ở bước sau.
