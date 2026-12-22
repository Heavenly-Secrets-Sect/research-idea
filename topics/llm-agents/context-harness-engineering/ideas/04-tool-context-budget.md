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

## Vòng kiểm chứng 1 (2026-12-22)

Lập trường của vòng này: **giả định ý tưởng đã có người làm** và cố tìm cho ra bài đó. Sau đó đóng vai reviewer khó tính.

### Phạm vi đã tra
- Khoảng 12 lần web search (chế độ mở rộng). Các góc mới so với mục Đào sâu: "tool overload", "too many tools", "How many tools should an LLM agent see", tách số tool khỏi độ dài context (padding token vô nghĩa), "progressive tool disclosure", "lazy tool loading", "tool search" trên mô hình mở Qwen/Llama, so sánh retrieval với toàn bộ danh sách tool và với agentic search, OpenReview ICLR 2027, các bài trích dẫn LongFuncEval.
- **Đã đọc toàn văn:** luận văn Linköping (phần phương pháp, kết quả, thảo luận, trích từ PDF); bản HTML của Workday 2609.35692; bản HTML của ToolMenuBench 2606.15508; bản HTML của ToolBottleneckBench 2610.21098 (mới đọc khoảng 100K/144K ký tự đầu).
- **Mới đọc abstract:** 2605.24660, 2605.18857, 2608.06370, 2612.13801, 2509.20386, 2603.20313. Với 2610.31483 thì mới thấy snippet.
- **Tra không được:** Semantic Scholar API trả lỗi 429 nên chưa lấy được danh sách đầy đủ các bài trích dẫn LongFuncEval và RAG-MCP. OpenReview chặn truy cập tự động. Chưa thấy submission ICLR 2027 nào được index. Chưa tra riêng BFCL v4, ToolHop, NesTools, Seal-Tools, ToolSandbox, các biến thể tau-bench, cũng như workshop NeurIPS 2026 và ACL/EMNLP 2026. Đây là lỗ hổng của vòng này.

### Công trình gần nhất mới tìm thấy

| Công trình | Đã làm | Trùng với ta ở đâu | Khác ta ở đâu |
|---|---|---|---|
| [Wiberg & Diana, *Benchmarking Function Calling in LLMs*, luận văn cử nhân Linköping, xuân 2026](https://liu.diva-portal.org/smash/get/diva2:2072520/FULLTEXT01.pdf) (đã đọc toàn văn) | Catalog tổng hợp 4,099 tool, khoảng 12,227 case. Quét số tool theo lũy thừa của 2, đến sát giới hạn context. Tác vụ một bước. Tool nhiễu lấy theo **điểm confusability** (tool khó hơn được thêm vào trước). 5 mô hình gọi qua OpenRouter, trong đó có gpt-oss-20b và gpt-oss-120b. Chấm riêng 4 metric: chọn tool, format, tham số, strict success; có thêm phân loại lỗi (wrong_tool, wrong_args, wrong_format, no_call) | Quét số tool khi nạp toàn bộ, tác vụ một bước, tách metric tham số khỏi metric chọn tool, có mô hình mở | Chỉ nạp toàn bộ. Không có retrieval hay deferred. Không tách token khỏi số tool. Tác giả tự nêu rằng **số tool và độ khó tăng cùng nhau do cách dựng** |
| [Zhang et al. (Workday), *Report: Progressive Disclosure of Agent Skills*, arXiv 2609.35692, 28/9/2026](https://arxiv.org/abs/2609.35692) (đã đọc HTML) | So eager với progressive disclosure (mô hình tự gọi `load_skill`) trên Qwen2.5-7B, Qwen3-8B và Qwen3-14B, với N ∈ {5, 20, 50, 100} skill. Mỗi mô hình 576 rollout. Bảng 1: Qwen3-14B eager giảm từ 1.00 (N=5) xuống 0.13 (N=50), PD giữ 0.72. Eager crash ở mọi rollout tại N=100. Ngoại lệ: với Qwen3-8B ở N=20 thì EL đạt 0.68, PD chỉ 0.38 | **Deferred trên mô hình mở cỡ 8–14B**, có quét kích thước thư viện | Đối tượng là skill, không phải schema tool. Không có baseline embedding top-k. Không có điều kiện cùng token. Không đo tham số. Mẫu nhỏ: 24 tác vụ × 3 seed |
| [Xu et al., *ToolBottleneckBench*, arXiv 2610.21098, 15/10/2026](https://arxiv.org/abs/2610.21098) (đọc HTML khoảng 70%) | Tách **catalog đã đăng ký** R ∈ {32, 512, 2,048} (qua một retriever cố định, shortlist 16 tool) khỏi **menu hiển thị** V ∈ {8, 32, 128}. Bảng 1: 3,481 / 13,820 / 55,176 byte schema. 21 cấu hình mô hình × harness. Menu từ 8 lên 128 làm VTS giảm 12.3 đến 17.5 điểm phần trăm (Bảng 6). Phần lớn mức phạt đến từ **truncation ở completion cap**: tăng cap 16 lần thì mức phạt giảm từ −43.7 xuống −2.7 pp (Bảng 9) | Tách catalog khỏi menu hiển thị, có báo cáo byte schema | Tác vụ nhiều bước trong môi trường enterprise tổng hợp, mô hình đều qua endpoint. Không có deferred do mô hình tự tìm. Không tách số tool khỏi token. **Bài học cho ta:** phải báo cáo budget của harness (max tokens, thinking) |
| [Repantis et al., *How Many Tools Should an LLM Agent See?*, arXiv 2605.24660, 5/2026](https://arxiv.org/abs/2605.24660) (abstract) | Chọn độ sâu shortlist K thích nghi theo từng truy vấn bằng RL, dùng reward BoR. Registry từ 20 đến 3,251 tool (BFCL, ToolBench). Với Claude Sonnet 4.6: 93.1% với danh sách thích nghi so với 87.1% với top-5 cố định | Câu hỏi "nên cho mô hình thấy bao nhiêu tool" | Không có deferred. Mô hình downstream là mô hình đóng. Không đo token, không đo tham số. Cần thêm làm baseline "K thích nghi" |
| [Repantis et al., *The 99% Success Paradox*, arXiv 2605.18857, ICLR 2026 Blog Track](https://arxiv.org/abs/2605.18857) (abstract và snippet) | Retrieval sâu (K lớn) cho recall gần 100% nhưng độ chọn lọc ngang ngẫu nhiên. Theo snippet, độ chính xác của LLM giảm 10–16 điểm khi K tăng, token tăng khoảng 10 lần | Hiệu ứng K trong pipeline retrieval | Không phải thí nghiệm có kiểm soát token. Số liệu chưa kiểm trong toàn văn |
| [ToolMenuBench 2606.15508](https://arxiv.org/abs/2606.15508) (đã đọc HTML, bổ sung cho mục Đào sâu) | Registry ∈ {25, 100, 250}. Bảng I: all tools đạt 32.1% (56,062 token), keyword top-5 đạt 22.1%, CMTF đạt 85.7%. Có GPT-OSS-120B | Eager so với retrieval, có quét kích thước registry | **Xác nhận:** không quét độ dài mô tả, không có điều kiện cùng token, không có deferred, không chấm riêng tham số. Retrieval chỉ là keyword |
| Chỉ đọc abstract: [Bitter Lesson of Tool Calling 2608.06370](https://arxiv.org/abs/2608.06370) (programmatic tool calling, 14 mô hình, BFCL v4, có điều kiện "context rot"), [Dynamic ReAct 2509.20386](https://arxiv.org/abs/2509.20386) (search-and-load meta-tool, giảm tới 50% số tool nạp vào), [Semantic Tool Discovery 2603.20313](https://arxiv.org/abs/2603.20313) (121 tool MCP, embedding top-3), [MiniMax Code 2612.13801](https://arxiv.org/abs/2612.13801) (harness có discovery tool nhưng abstract không nói đến nạp tool), [Training SLMs for Tool Selection 2610.31483](https://arxiv.org/abs/2610.31483) (RL cho Qwen3 1.7–8B, dạng retrieve-then-select) | Các mảnh liên quan | Không bài nào quét số tool × token, và không bài nào so ba chiến lược trên cùng một lưới |
| [Du et al., *Context Length Alone Hurts LLM Performance Despite Perfect Retrieval*, Findings EMNLP 2025](https://aclanthology.org/2025.findings-emnlp.1264) (abstract) | Chỉ riêng độ dài context cũng làm giảm 13.9–85%, kể cả khi thay token thừa bằng khoảng trắng hoặc mask | Không làm về tool | **Mượn phương pháp:** đệm context bằng khoảng trắng hoặc văn bản trung tính để tách hiệu ứng độ dài khỏi hiệu ứng số lựa chọn |

### Phán quyết: **BỊ THU HẸP**

Lý do:
1. **Mất C3 ở dạng "đánh giá deferred đầu tiên trên mô hình mở".** Workday 2609.35692 đã so eager với progressive disclosure trên Qwen3-8B và 14B, có quét N. Bài đó làm với skill chứ không phải tool, mẫu nhỏ và không có baseline embedding, nên phần của ta còn lại là bản ở cấp **tool schema**, có ba chiến lược, mẫu lớn hơn. Không được viết là "đầu tiên".
2. **Metric tham số tách riêng không còn mới và có thể không mang thông tin.** Luận văn Linköping đã tách 4 metric và kết luận wrong_args "rare across all five models", tức tham số đi theo chọn tool. Hạ metric này xuống vai trò chẩn đoán. Chỉ đưa lên thành kết quả nếu thấy nó tách khỏi chọn tool, chẳng hạn ở chế độ deferred khi mô hình phải tự nạp schema.
3. **Quét số tool khi nạp toàn bộ trên mô hình mở, với tool nhiễu khó, đã có** (luận văn Linköping, LongFuncEval). Đây chỉ còn là baseline, không phải đóng góp.
4. **Còn nguyên:** chưa thấy bài nào tách số tool khỏi tổng token mô tả (cùng tổng token, hoặc đệm padding), và chưa thấy bài nào đặt eager, deferred do mô hình tự tìm và embedding top-k lên **cùng một lưới** số tool × token. ToolBottleneckBench tách catalog khỏi menu, nhưng hai trục đó khác với hai trục của ta.

### Đóng góp sau khi thu hẹp
Bài này là một nghiên cứu phân rã có kiểm soát, trả lời câu hỏi: **suy giảm khi có nhiều tool đến từ số lựa chọn, từ độ dài context, hay từ độ tương đồng giữa các tool?** Ba yếu tố này được tách bằng ba loại điều kiện. Thứ nhất, cố định tổng token và đổi cặp (số tool, độ dài mô tả). Thứ hai, cố định số tool và đệm thêm padding trung tính theo kiểu Du et al. 2025. Thứ ba, cố định số tool và đổi mức tương đồng của tool nhiễu (ngẫu nhiên, cùng miền, gần trùng). Các bài trước, kể cả luận văn Linköping, cho ba yếu tố này cùng tăng. Trên cùng lưới đó, bài so ba cách đưa tool vào context (eager, deferred do mô hình tự gọi `search_tools`, embedding top-k cố định hoặc thích nghi) với các mô hình mở 4–32B có hỗ trợ function calling. Bài cũng báo cáo điểm hòa vốn theo từng mô hình. Phạm vi là phiên bản cấp tool của báo cáo skill của Workday. Metric tham số và phân loại lỗi chỉ dùng để chẩn đoán.

### Rủi ro trước reviewer
- **Bài toán quá đơn giản (toy):** tác vụ một bước bỏ qua chuyện lỗi chọn tool cộng dồn qua nhiều bước, và bỏ qua việc deferred phải trả thêm lượt. Cách giảm rủi ro: thêm một lát cắt nhiều bước nhỏ trên tập con của MCP-Bench hoặc LiveMCPBench, ở 2–3 điểm của lưới, để xem xu hướng có giữ nguyên không.
- **Thao tác "cùng token" làm đổi lượng thông tin:** mô tả ngắn thì chứa ít thông tin hơn, nên hiệu ứng độ dài lẫn với hiệu ứng chất lượng mô tả. Cần điều kiện padding (giữ nguyên nội dung, chỉ thêm token) và kiểm tay xem bản ngắn và bản dài có còn đủ thông tin để chọn đúng tool không.
- **Ý nghĩa thực tiễn bị nghi ngờ:** khuyến nghị "dùng ít tool, dùng retrieval" đã phổ biến (OpenAI, Anthropic, luận văn Linköping). Phải cho thấy kết quả phân rã **đổi được quyết định thiết kế**. Ví dụ: nếu nguyên nhân là độ dài thì nên rút gọn mô tả; nếu là số lựa chọn thì nên dùng deferred.
- **Kết quả deferred phụ thuộc cách hiện thực:** chất lượng `search_tools` (BM25 hay embedding, k), prompt và chat template tool của từng mô hình mở (parser của vLLM). Phải báo cáo Recall@k và tỷ lệ không gọi search tách riêng.
- **Budget harness gây nhiễu:** ToolBottleneckBench cho thấy completion cap và truncation chi phối mức phạt. Phải cố định và báo cáo max_tokens và chế độ thinking. Nên tắt thinking hoặc cho cap đủ rộng.
- **Hiệu ứng trần và hiệu ứng sàn:** Workday thấy eager crash ở N=100. Luận văn Linköping thấy gpt-oss gặp "context-window cliff" ở catalog lớn. Ô lớn có thể chỉ đo lỗi tràn context.
- **Baseline bắt buộc:** oracle (chỉ đưa tool đúng); eager; BM25 top-k; embedding top-k; K thích nghi theo 2605.24660 hoặc một ngưỡng điểm đơn giản; deferred chỉ tên; deferred tên kèm tóm tắt; một mô hình đã tinh chỉnh function calling (ToolACE hoặc xLAM); 1–2 mô hình API làm mốc tham chiếu.
- **Nhiễm dữ liệu BFCL:** giữ phần tác vụ tự dựng trên MCP làm tập kiểm chéo.
- **Khả thi trên T4/P100:** ô eager 500 tool có thể vượt bộ nhớ KV cache. Tự tính sơ bộ, giả định Qwen3-8B có 36 layer, 8 KV head, head dim 128 (cần kiểm `config.json`): KV cache fp16 tốn khoảng 147 KB/token, tức khoảng 9.4 GB cho 64K token, chưa kể trọng số. T4 có 16 GB, nên cần trọng số 4-bit hoặc FP8 KV cache, hoặc đặt trần số tool theo từng mô hình. Mô hình 32B thì gần như chỉ chạy được qua API ở các ô lớn. Đây là phép tính, chưa phải số đo.

### Việc quan trọng nhất cho vòng sau
Làm **pilot trên lát cắt cùng tổng token**: Qwen3-8B, khoảng 100 câu hỏi BFCL, T = 16K token, cho 3 cặp (số tool, độ dài mô tả), cộng 1 điều kiện padding và 1 điều kiện nhiễu gần trùng. Pilot này kiểm tra trực tiếp đóng góp trung tâm còn lại. Nếu ở cùng tổng token mà số tool **không** tạo khác biệt vượt nhiễu (bootstrap CI), thì trục phân rã không có tín hiệu và ý tưởng chỉ còn là một bản benchmark eager/deferred lặp lại của Workday. Song song, việc tra cứu nên làm tiếp: lấy danh sách bài trích dẫn LongFuncEval và RAG-MCP (Semantic Scholar có API key, hoặc Google Scholar), và đọc hết ToolBottleneckBench.

## Vòng kiểm chứng 2 (2026-12-23)

Người kiểm tra mới, độc lập với vòng 1. Tra cứu trước, chỉ đọc file này sau khi tra xong.

### Phạm vi đã tra
- Khoảng 7 lần web search (chế độ standard và extended): tách số tool, độ dài context và tool nhiễu khó; deferred loading so với nạp toàn bộ schema trên mô hình mở; MCP-Bench/MCP-Universe theo số tool; BFCL v4/ToolSandbox/ToolHop/NesTools theo số tool; "Selection over Injection"; arXiv tháng 12/2026 về tool search và hallucinated tool.
- **Semantic Scholar API:** lần đầu bị 429, thử lại có backoff thì được. Lấy được 32 bài trích dẫn LongFuncEval và 54 bài trích dẫn RAG-MCP (danh sách của S2 có thể chưa đủ). Đã lọc theo tiêu đề và mở abstract các bài khả nghi.
- **Đã đọc toàn văn hoặc phần liên quan:** README của repo count-or-confusability; phụ lục C.6/D.11 của SLCA-GRPO 2609.29050 (trích từ PDF); phần phương pháp padding và verbosity của 2609.32809 (HTML); MCP-Bench 2508.20453 (HTML, khoảng 100K ký tự đầu).
- **Mới đọc abstract:** 2612.12523, 2611.19123, 2612.22756, 2610.14334, 2606.06284, 2610.35981.
- **Chưa tra được hoặc chưa tra:** chưa mở `project_report.pdf` của repo count-or-confusability (mới đọc README). Không thấy ToolHop hay NesTools có ablation theo số tool (chỉ qua search, chưa mở bài). BFCL v4 không có trục quét số tool (theo search; chưa mở mã nguồn). Chưa tra riêng các biến thể tau-bench và ToolRet. Chưa tra OpenReview/ICLR 2027. Danh sách arXiv tháng 12/2026 chỉ tra qua search engine, chưa duyệt listing.

### Công trình mới tìm thấy (chưa có trong danh sách đã biết)

| Công trình | Đã làm | Ảnh hưởng tới claim |
|---|---|---|
| [Soni, *Count or Confusability?*, repo GitHub kèm project report, 11/2026](https://github.com/Nishaant-Soni/count-or-confusability) (đọc README) | Thiết kế giai thừa trên MetaTool (199 tool, tác vụ một tool): N ∈ {5, 20, 50, 100, 150} × số tool nhiễu gần nghĩa c ∈ {0, 1, 4} (chọn theo embedding). Điều kiện **padding**: prompt 20 tool được đệm văn bản Wikipedia cho bằng độ dài prompt 150 tool. Có đổi chất lượng mô tả. Baseline gồm retriever top-1, retrieve-then-select top-5 và oracle shortlist. Mô hình: một mô hình Qwen loại Flash qua API và thang Nemotron 3 (Nano 30B-A3B, Super, Ultra). Có đăng ký trước giả thuyết và CI. Kết quả theo README: H5 "padding không giải thích được hiệu ứng số tool" **được ủng hộ**; H1 "tool nhiễu gần nghĩa gây hại nhiều hơn số tool" **không được ủng hộ** với Nemotron; mô hình nhỏ suy giảm nhanh hơn; 34% lỗi ở c=4 thật ra là đáp án hợp lệ khác | **Trùng trực tiếp với phần phân rã ba yếu tố** (số tool, padding, độ tương đồng) cộng baseline retrieval, ở dạng một bước. Không có deferred/search tool, không có điều kiện cùng tổng token bằng cách đổi độ dài mô tả, không chấm tham số (MetaTool không có tham số), mô hình mở 4–32B dense gần như không có. Không phải bài peer-review, nhưng reviewer có thể tìm thấy |
| [*Overwhelmed by Choice*, arXiv 2609.32809, workshop NeurIPS 2026](https://arxiv.org/abs/2609.32809) (đọc phần phương pháp) | Bài toán chọn một trong N ứng viên (HotpotQA, MIMIC) đến N=160 trên Phi-4-mini, Llama-3.1-8B, Qwen3-30B. Đệm văn bản trung tính hoặc làm ứng viên dài hơn đều gây giảm ít hơn nhiều so với tăng N. Không phải tool, không đổi độ tương đồng | Kết luận "số lựa chọn quan trọng hơn độ dài" **đã có ở bài toán tổng quát**, nên kết quả cùng hướng ở tool use là dễ đoán |
| [SLCA-GRPO, arXiv 2609.29050, phụ lục C.6/D.11](https://arxiv.org/abs/2609.29050) (đọc phụ lục) | Quét K ∈ {20, 50, 100, 150} × tool nhiễu Hard/Random trên Toucan với Qwen2.5-3B/7B và Qwen3-8B. Hard làm giảm mạnh hơn Random ở cùng K. Tác giả tự ghi Hard cho prompt ngắn hơn, tức độ dài và độ tương đồng bị lẫn; không kiểm soát token | Thêm bằng chứng số tool × độ tương đồng trên mô hình mở 3–8B; không có điều kiện độ dài, không có chiến lược nạp |
| [Tool-Prune, arXiv 2612.12523, 8/12/2026](https://arxiv.org/abs/2612.12523) (abstract và snippet) | Thư viện cắt schema. So "deferred top-5 pruning" với nạp toàn bộ 443 schema BFCL, có báo cáo token và chi phí. Quét 60/100/443 tool. Mô hình chủ yếu là API, có Gemma 3 1B | Thêm một so sánh eager với pruning theo retrieval; không phải deferred do mô hình tự gọi search, không quét độ dài hay độ tương đồng |
| [*Beyond Plain MCP*, arXiv 2611.19123, 14/11/2026](https://arxiv.org/abs/2611.19123) (abstract) | Plain MCP so với code mode và decision layer (router chọn trước tập tool), tới 1,958 tool nhiễu, trên ba mô hình mở (Qwen, Gemma, Nemotron) | So chiến lược đưa tool vào context trên mô hình mở; khác trục (code mode), không phân rã |
| [MCP-Bench 2508.20453](https://arxiv.org/abs/2508.20453) (HTML), [ToolSandbox](https://arxiv.org/abs/2408.04682) (snippet), [MCPVerse 2508.16260](https://arxiv.org/abs/2508.16260) (snippet), [GatewayBench 2610.23449](https://arxiv.org/abs/2610.23449) (snippet) | MCP-Bench chỉ so single-server với multi-server (mô hình yếu giảm). ToolSandbox có 0/3/10 tool nhiễu. MCPVerse có chế độ gắn toàn bộ 65 server. GatewayBench chạy lại MCP-Universe với 158–358 tool nhiễu | Chỉ là quét số tool thô; không có bài nào tách độ dài hay so deferred |
| Chỉ snippet: [repo UmutSahin0/llm-tool-search-benchmark](https://github.com/UmutSahin0/llm-tool-search-benchmark) | Eager so với `defer_loading` + tool_search của OpenAI/OpenRouter ở 20–80 tool | Có thể chính là "một repo" đã nhắc ở mục Đào sâu; mô hình đóng |

### Phán quyết: **BỊ THU HẸP** (thêm một lần)

1. **Phần phân rã không còn là đóng góp chính.** Repo count-or-confusability đã làm số tool × tool nhiễu gần nghĩa × padding, kèm retrieval và oracle, ở tác vụ một bước, và đã ra kết luận "padding không giải thích được hiệu ứng số tool". Bài 2609.32809 cho kết luận tương tự ở bài toán chọn ứng viên tổng quát. Vì vậy kết quả phân rã của ta, nếu cùng hướng, là **dễ đoán**. Không được viết là "đầu tiên tách ba yếu tố". Phải trích dẫn và coi là replication/mở rộng.
2. **Còn lại:** (a) điều kiện cùng tổng token bằng cách đổi cặp (số tool, độ dài mô tả), chưa thấy ai làm; (b) đặt **deferred do mô hình tự gọi search tool** cạnh eager và embedding top-k trên cùng lưới phân rã, với tool schema, trên mô hình mở 4–32B, chưa thấy ai làm (Workday là skill, Tool-Prune là pruning, Beyond Plain MCP là router/code mode); (c) chấm tham số và hallucinated tool trên tác vụ có tham số (BFCL/MCP), điều MetaTool không làm được.

**Claim mới:** Trên các mô hình mở 4–32B, với tác vụ có tham số, khi nào deferred loading (chỉ tên + search tool) thắng eager và embedding top-k, và lợi thế đó có giải thích được bằng việc nó loại bỏ yếu tố số lựa chọn (đã được chứng minh trội hơn độ dài) hay không, hay bị mất do lỗi tìm kiếm và thêm bước. Phân rã ba yếu tố là công cụ giải thích, có replication count-or-confusability trên BFCL làm kiểm chứng phụ.

### Nhận xét kiểu area chair
- **Ý nghĩa:** trung bình. Câu hỏi thực dụng, đúng lúc (Claude Code, OpenAI tool_search đều dùng deferred), nhưng phần "khoa học" (phân rã) đã bị chiếm một phần. Giá trị chính là bằng chứng có kiểm soát cho một quyết định thiết kế harness trên mô hình mở.
- **Một bước có quá toy không:** với phần phân rã thì một bước là chấp nhận được, các bài trước cũng vậy. Với phần **deferred thì một bước là không đủ**, vì deferred vốn là một quy trình nhiều lượt (search, đọc schema, gọi). Reviewer sẽ đòi ít nhất một lát cắt nhiều bước (ví dụ tập con MCP-Bench hoặc LiveMCPBench ở 2–3 điểm của lưới) để xem lỗi search có cộng dồn không.
- **Thí nghiệm tối thiểu để công bố được (workshop/Findings):** 2–3 mô hình mở (ví dụ một mô hình 4B, một 8B, một 14–32B qua API rẻ), tác vụ BFCL có tham số cộng nhiễu MCP; N ∈ {10, 50, 200}; độ tương đồng ∈ {ngẫu nhiên, gần nghĩa}; một điều kiện padding và một điều kiện cùng tổng token; ba chiến lược eager / embedding top-k / deferred cộng oracle; metric: tool acc, arg acc, hallucinated tool, token, số bước thêm, Recall@k của search, tỷ lệ không gọi search; CI bootstrap; cộng một lát nhiều bước nhỏ. Chưa có số liệu, đây là thiết kế.
- **Rủi ro lớn nhất:** kết quả **dễ đoán và không đổi quyết định**: số tool trội hơn độ dài (đã biết), deferred giảm token nhưng mô hình nhỏ quên gọi search hoặc search sai (Workday đã thấy ngoại lệ ở Qwen3-8B). Nếu kết quả chỉ là "tùy mô hình", bài sẽ bị xem là benchmark lặp lại. Cách giảm: đặt trước giả thuyết có thể bác bỏ (ví dụ deferred chỉ thắng khi hiệu ứng số lựa chọn vượt chi phí recall của search) và báo cáo điểm hòa vốn theo từng mô hình. Rủi ro phụ: repo count-or-confusability có thể lên arXiv trước khi ta nộp.

### Việc cần làm ngay
- [ ] Đọc `project_report.pdf` của count-or-confusability để xác nhận chính xác các điều kiện padding và mô hình, và xem có điều kiện cùng tổng token hay không.
- [ ] Đọc toàn văn Tool-Prune 2612.12523 và Beyond Plain MCP 2611.19123 để chắc chắn không có deferred do mô hình tự gọi search trên mô hình mở.

## Vòng kiểm chứng 3 (2026-12-23, vòng cuối)

Người kiểm tra mới. Tra cứu trước, chỉ đọc phần vòng 2 của file này để tránh báo trùng.

### Phạm vi đã tra
- **Repo count-or-confusability:** liệt kê thư mục qua GitHub API, tải `project_report.pdf` và đọc toàn văn bằng `pdftotext` (khoảng 860 dòng: phần giới thiệu, thiết kế, mô hình, bảng thí nghiệm, limitations, future work, phụ lục prompt).
- **OpenAlex API (không cần key):** tìm ID của LongFuncEval (W4417092559) và RAG-MCP (W4415247744), rồi lọc `cites:` từ 2026-01-01. Có 37 bài trích LongFuncEval và 87 bài trích RAG-MCP (từ 2026). Đã lọc theo tiêu đề rồi lấy abstract qua arXiv API cho khoảng 15 bài khả nghi.
- **Đã đọc phần phương pháp (HTML, qua agent đọc trang):** 2610.18522, 2612.22756, 2606.15508, 2610.14334. **Chỉ đọc abstract:** 2610.41905, 2606.17519, 2606.16591, 2612.13801, 2608.14943, 2612.08227, 2605.10787, 2605.00334, 2609.00006, 2605.26165, 2609.22218.
- **Web search (khoảng 9 lần):** "tool search"/deferred loading trên mô hình mở; progressive disclosure/lazy loading; τ/τ²-bench với toolset lớn; ToolRet; "Selection over Injection"; `defer_loading` với Qwen/Llama; OpenReview ICLR 2027.
- **Bị chặn hoặc chưa tra:** OpenReview ICLR 2027 không tìm được qua search engine (chưa duyệt trực tiếp OpenReview). Bài "Selection over Injection" (ICAIR 2026, DOI 10.34190/icair.7.1.5574) chỉ thấy trong OpenAlex, không tìm được toàn văn. Danh sách citing của OpenAlex có thể chưa đủ (bài tháng 12 có độ trễ). Không duyệt listing arXiv theo ngày. Không đọc mã nguồn τ²-bench.

### Kết quả đọc `project_report.pdf` (count-or-confusability)
[PDF](https://github.com/Nishaant-Soni/count-or-confusability/blob/main/project_report.pdf), Soni, Bane, Sharma (Northeastern), dạng project report môn học, không peer-review.
- **Deferred/search tool: không có.** Năm phương pháp chọn gồm: random, full list, retriever top-1, retrieve-then-select (BM25/dense, k ∈ {3, 5, 10}) và oracle shortlist. Không có điều kiện mô hình tự gọi search.
- **Tham số: không có.** Tác giả viết rõ "We isolate the first step, choosing the tool, and leave argument filling out of scope." Prompt là danh sách `name: description` dạng văn bản, mô hình trả về `{"tool": "<name>"}`. Không dùng native function calling, và tác giả tự liệt kê việc so với native function calling là future work.
- **Mô hình: không có mô hình mở dense 4–32B.** Gồm Qwen3.8 Flash (API, không công bố kích thước) và Nemotron 3 Nano 30B-A3B / Super 120B-A12B / Ultra 550B-A55B (MoE), tất cả gọi qua OpenRouter. Tổng chi phí báo cáo khoảng vài USD.
- **Độ dài:** điều kiện padding (N=20 được đệm Wikipedia bằng độ dài N=150) và ablation bốn kiểu mô tả (terse, original, contrastive, examples) ở N ∈ {20, 100}, chỉ chạy trên Qwen. **Không có** điều kiện cùng tổng token bằng cách đổi cặp (N, độ dài mô tả).
- **Kết luận chính:** số tool trội hơn tool nhiễu gần nghĩa chọn theo embedding (với Nemotron; Qwen chưa kết luận được). Hiệu ứng số tool phần lớn không do độ dài prompt và nặng hơn ở mô hình nhỏ. Shortlist giúp mô hình yếu nhưng có thể hại mô hình mạnh vì bị chặn bởi recall của retriever. Retrieval không phục hồi được phần tổn thất do tool nhiễu.
- **Hệ quả cho claim:** claim **không chết**. Ba trụ còn lại (deferred, tham số, mô hình mở 4–32B) đều nằm ngoài phạm vi report. Nhưng report đã có sẵn một phát hiện mà decision rule của ta phải tái lập hoặc bác bỏ: "shortlist giúp mô hình yếu, hại mô hình mạnh khi recall < độ chính xác full list". Đây là một dạng điểm hòa vốn eager và top-k, nên phải trích dẫn.

### Công trình mới (chưa có trong danh sách đã biết)

| Công trình | Đã làm | Ảnh hưởng tới claim |
|---|---|---|
| [*Lost in Implicit Routing*, arXiv 2610.18522](https://arxiv.org/abs/2610.18522) (đọc phương pháp) | SkillsBench với 0 đến 10.000 skill nhiễu. Executor thấy metadata của mọi skill và **tự quyết định có mở skill hay không** (on-demand), so với LLM preselection, embedding RAG top-5 và hybrid. Recall skill được nạp giảm mạnh và tỷ lệ không nạp gì tăng mạnh khi thêm skill nhiễu, trong khi preselection giữ recall. Mô hình mở cỡ lớn (GLM-5, Kimi K2.5, MiniMax M2.5) cộng ba mô hình đóng. Không chấm tham số, không kiểm soát độ tương đồng | **Gần nhất với phần deferred.** Đây là bằng chứng trực tiếp rằng "mô hình tự nạp" thua "pre-retrieval" ở quy mô lớn, nhưng cho skill (văn bản hướng dẫn), không phải tool schema có tham số, trên mô hình lớn, và executor vẫn thấy toàn bộ mô tả (khác với deferred chỉ có tên + search). Hướng kết quả của ta trở nên **dự đoán được**, và phải trích dẫn như một giả thuyết cạnh tranh |
| [ToolMenuBench, arXiv 2606.15508](https://arxiv.org/abs/2606.15508) (đọc phương pháp) | Registry 25/100/250 tool, sáu kiểu tool nhiễu (semantic, near-duplicate, schema-compatible wrong, ...), so all-tools với lọc keyword top-k, state-aware và causal filtering, đo token. Bảy backend, mô hình mở duy nhất là GPT-OSS-120B | Có số tool × kiểu nhiễu × chiến lược lọc, nhưng không có deferred, không có embedding top-k ở thí nghiệm chính, không có mô hình 4–32B, không chấm tham số |
| [*Active Tool Discovery and Retrieval* (ToolDerive), arXiv 2612.22756](https://arxiv.org/abs/2612.22756) (đọc phương pháp; vòng 2 mới đọc abstract) | Agent chủ động tìm tool theo phụ thuộc thực thi, so với MCP-Zero và BRIA. Phát hiện LLM khi được tự quyết hiếm khi tìm đúng capability còn thiếu | Bằng chứng thêm rằng "mô hình tự search" là điểm yếu. Chỉ mô hình đóng, không có điều kiện chỉ-tên, không có eager |
| [*Which Metadata Matters*, arXiv 2610.14334](https://arxiv.org/abs/2610.14334) (đọc phương pháp; vòng 2 mới đọc abstract) | Can thiệp từng yếu tố metadata MCP (tên, mô tả, parameter schema) với 2/3/5 ứng viên. Parameter schema là yếu tố làm đổi lựa chọn mạnh nhất | Liên quan cơ chế: deferred **giấu schema** lúc chọn, nên có thể mất tín hiệu này. Là một giả thuyết cơ chế đáng kiểm tra; không đụng claim |
| [*Scaling Enterprise Agent Routing*, arXiv 2606.17519](https://arxiv.org/abs/2606.17519) (abstract) | 584 tool doanh nghiệp, 10 đến 110 agent, tách retrieval gap và confusion gap bằng oracle; embedding shortlisting phục hồi được một phần. Ba mô hình frontier | Cùng loại phân rã oracle như count-or-confusability; không deferred, không mô hình mở |
| [*Completeness and Cost of Retrieval Structures*, arXiv 2610.41905](https://arxiv.org/abs/2610.41905) (abstract) | Đo completeness@k cho tác vụ nhiều tool (AppWorld, MCP-Bench, ToolRet); recall toàn bộ tập tool cần thiết thấp với retriever thường | Cảnh báo: nếu lát nhiều bước của ta cần nhiều tool, top-k sẽ thua vì thiếu tool, không vì số lựa chọn. Phải tách khi phân tích |
| [Toollery, arXiv 2609.22218](https://arxiv.org/abs/2609.22218) (abstract), EMNLP 2026 Industry | Nén ứng viên bằng query expansion, top-10, có BFCL-V4 (hơn 440 tool) đo AST accuracy | Thêm một baseline pre-retrieval có tham số; không deferred |
| [Tool-Schema Compression, arXiv 2605.26165](https://arxiv.org/abs/2605.26165) (abstract) | 14 mô hình cục bộ 1.5B–32B, 28 tool, ngân sách context 8K/16K/32K, nén schema | Trục khác (nén schema). Hữu ích làm baseline "eager nén", có mô hình mở đúng tầm |
| [ToolRet, arXiv 2503.01763](https://arxiv.org/abs/2503.01763) (abstract), Findings ACL 2025 | Benchmark retrieval 43k tool; retriever IR thường yếu, pass rate giảm khi thay tập tool chuẩn bằng tập retrieve | Hỗ trợ giả định "recall của search là nút thắt". Có thể dùng làm nguồn query cho search tool |
| Chỉ snippet: [Skill Blocks 2608.14943](https://arxiv.org/abs/2608.14943), [MiniMax Code 2612.13801](https://arxiv.org/abs/2612.13801), [Harness Engineering 2609.00006](https://arxiv.org/abs/2609.00006), [Hermes Agent tool search docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/tool-search), [Gemini tool retrieval / `defer_loading`](https://www.i-scoop.eu/gemini-tool-retrieval/) | Skill loading (không tool); tool_search BM25 phía client trên checkpoint nội bộ; khảo sát mã nguồn cho thấy deferred loading là pattern phổ biến; tài liệu Hermes ghi nhận khi không có danh sách tên thì mô hình dùng tool có sẵn thay thế hoặc nói capability không tồn tại; Gemini thêm `defer_loading` (11/2026) | Xác nhận câu hỏi đúng lúc (cả ba nhà cung cấp lớn và nhiều harness mở đều có deferred). Không có đánh giá có kiểm soát trên mô hình mở 4–32B |

τ/τ²-bench: không thấy biến thể nào có toolset lớn hoặc chế độ tool nhiễu (τ-bench chỉ khoảng 13–15 API mỗi domain). Gecko 2602.19218 chỉ sinh tool mô phỏng, không phải trục số tool. Không thấy bài nào trên OpenReview ICLR 2027 về chủ đề này (qua search engine).

### Phán quyết: **BỊ THU HẸP** (ổn định sau thu hẹp)

Report count-or-confusability không giết claim, vì nó không có deferred, không có tham số, không có mô hình mở 4–32B. Nhưng 2610.18522 cho thấy cơ chế "mô hình tự nạp theo yêu cầu" sụp ở quy mô lớn (với skill, mô hình lớn), cùng với ToolDerive 2612.22756 và Workday. Vì vậy câu hỏi "deferred có thắng không" đã có **giả thuyết mặc định là không, ở N lớn**. Đóng góp chỉ còn đứng được nếu nó là **điểm hòa vốn định lượng** trên mô hình mở nhỏ, với tool có tham số, tách được hai nguồn lỗi của deferred.

**Claim cuối cùng:** Trên mô hình mở 4–32B với tool call có tham số (BFCL cộng nhiễu MCP), chúng tôi đo điểm hòa vốn giữa deferred loading (chỉ tên + search tool), eager và embedding top-k theo số tool, độ dài mô tả và độ tương đồng nhiễu. Chúng tôi tách lỗi của deferred thành (i) không gọi search hoặc search sai (recall) và (ii) chọn sai hoặc điền sai tham số sau khi đã có schema. Từ đó suy ra một decision rule cho harness, có kiểm tra chéo với kết quả "shortlist giúp mô hình yếu, hại mô hình mạnh" của count-or-confusability và hiện tượng routing collapse của 2610.18522. Phân rã count/length/similarity chỉ là công cụ giải thích, coi là replication.

### Quyết định area chair: **GO có điều kiện**

Lý do GO:
- Ba trụ (deferred do mô hình tự search, tham số, mô hình mở 4–32B) vẫn chưa có ai làm có kiểm soát sau ba vòng tra.
- Câu hỏi đúng lúc: Anthropic, OpenAI, Gemini và nhiều harness mở (Hermes, NemoClaw) đều đã đưa deferred loading vào sản phẩm, nhưng chưa có bằng chứng cho mô hình nhỏ.
- Hợp nguồn lực: tác vụ một đến vài bước, mô hình 4–14B chạy được trên T4/P100 (vLLM, có thể cần lượng tử hóa), mô hình 32B qua API rẻ; count-or-confusability cho thấy loại thí nghiệm này rẻ.

Điều kiện:
1. Pilot 2 tuần (dưới đây) phải qua kill criterion.
2. Không viết "first", không viết phần phân rã là đóng góp chính; trích dẫn count-or-confusability, 2609.32809, 2610.18522, Workday.
3. Mục tiêu venue: workshop hoặc Findings/Industry track. Không nhắm main track trừ khi decision rule tổng quát hóa được sang một benchmark nhiều bước.
4. Rủi ro tranh chấp thời gian: count-or-confusability có thể lên arXiv và mở rộng sang native function calling (họ ghi trong future work). Cần ra preprint trong khoảng 2–3 tháng.

### Pilot 2 tuần
- **Tuần 1 (dựng):** lấy khoảng 200 query BFCL có tham số (simple/multiple), trộn nhiễu từ một registry MCP công khai. Cài ba harness: eager (toàn bộ schema), embedding top-k (k=5, một embedder mở), deferred (system prompt chỉ có tên tool + một `search_tools(query)` trả về schema đầy đủ của top-k). Hai mô hình: một 4B và một 8B dense (Qwen3 hoặc tương đương), temperature 0. Log: tool acc, arg acc (AST của BFCL), hallucinated tool, tỷ lệ không gọi search, Recall@k của search, token, số lượt.
- **Tuần 2 (chạy):** N ∈ {20, 200}; nhiễu ∈ {ngẫu nhiên, gần nghĩa}; cộng oracle (schema đúng có trong context). Bootstrap CI theo query. Thêm một mô hình 14–32B qua API nếu còn ngân sách.
- **Kill criterion (đặt trước):** dừng hoặc chuyển hướng nếu **cả hai** điều sau đúng ở cả hai mô hình: (a) ở N=200, khoảng cách accuracy (tool + arg) giữa deferred và chiến lược tốt nhất còn lại có CI bao 0 **hoặc** deferred thua top-k ở mọi ô; và (b) phần lớn lỗi deferred được giải thích bởi một nguyên nhân tầm thường duy nhất (mô hình không gọi search, hoặc lỗi format khi gọi search) mà sửa prompt một lần là hết. Khi đó không có regime nào để mô tả, kết quả chỉ là "dùng top-k" như 2610.18522 đã gợi ý. Ngược lại, GO tiếp nếu có ít nhất một ô mà xếp hạng ba chiến lược **đổi chiều** giữa N=20 và N=200, hoặc giữa hai mô hình, với CI không bao 0. Đó là mầm của decision rule.
- **Kiểm tra phụ:** nếu ở pilot accuracy eager ở N=200 vẫn gần trần ở cả hai mô hình (không có gì để cứu), tăng N hoặc dùng nhiễu gần nghĩa mạnh hơn trước khi kết luận.
