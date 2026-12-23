---
title: Gap của chủ đề RAG privacy (mở rộng sang agent và MCP)
type: gap-analysis
topic: llm-security-privacy/rag-privacy
status: scoping
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
---

# Gap: RAG privacy → agent và MCP

**Lịch sử tra cứu:**
- **v1 (2026-12-22, tra nhanh):** web search, đọc abstract.
- **v2 (2026-12-22, đào sâu):** mỗi idea có một subagent tra riêng và đọc toàn văn các bài gần nhất. Chi tiết, bảng so sánh và nguồn nằm ở mục `## Đào sâu` trong từng file idea.

Sau v2, **mọi gap đều chỉ còn "lấp một phần"**: lĩnh vực này ra bài rất nhanh trong năm 2026. Bảng B dưới đây ghi phần **còn trống thật sự**.

Trạng thái: **Đã lấp** · **Lấp một phần** · **Mở**.

## A. Đã có người làm (để tránh)

| Câu hỏi | Công trình |
|---|---|
| Tấn công trích xuất tự động, thích nghi theo phản hồi | RAG-Thief (v2 đổi tên thành CopyBreakRAG, 2411.14110); ALDEN 2605.18762; Chen et al. ICLR 2026 (2507.23229) |
| Benchmark nhiều tấn công × nhiều phòng thủ, budget cố định | Benchmark KDD 2026 D&B (2602.09319); LeakDojo, Findings ACL 2026 (2605.05818) |
| Đo rò rỉ theo fact (ngữ nghĩa), đối chiếu với người gán | Survey 2610.30193 (κ 0.83/0.93; guard 8-gram đưa tỷ lệ chép nguyên văn về 0%, nhưng 3 query vẫn lấy lại 48.3% fact) |
| Membership inference trên kho RAG | 2405.20446; DCMI 2509.06026 (đo bằng AUC); MEntA (USENIX Sec 2026) |
| "Context giảm memorization": có kiểm soát độ dài | Khaderi et al. 2611.28748 (đoạn văn ngẫu nhiên cùng độ dài tái tạo 91–99.5% mức giảm, PII, multi-turn, Pythia 6.9B/12B); Satvaty et al. EMNLP 2026 (2610.12085) |
| Trích xuất chỉ bằng query qua tool của agent | ToolSiphon 2608.30288 (RAG, DB, search; có HealthCareMagic) |
| Rò rỉ chéo tenant qua MCP tool | The Stochastic Deputy 2609.14780 (chấm có/không rò) |
| Rò rỉ không cần tấn công qua nhiều MCP server | MCPHunt 2604.27819 (NeurIPS 2026 D&B; chỉ credential, so trùng chữ) |
| Privacy ở mức agent (không riêng MCP) | AgentLeak, AgentSCOPE, CI-Work |
| RAG đa ngôn ngữ, kho tiếng Anh | Li, Fan, Zhuang, MeLLM 2026 (2608.05163; en/zh/de/ar/sw, query dịch máy); 2608.20351 |
| Phòng thủ DP | DP-RAG 2412.19291 (có code); DP-SynRAG 2510.06719 |
| Taxonomy, threat model | SoK 2601.03979; 2509.20324 |

Đính chính so với v1: MCIP-bench (2505.14590) là **benchmark phân loại rủi ro** (2.218 instance, 10 lớp rủi ro + safe, đo accuracy/F1), không đo rò rỉ.

## B. Phần còn trống sau v2

| Mã | Phần còn trống | Bài gần nhất | Rủi ro đụng hàng | Idea |
|---|---|---|---|---|
| **G1+G2** | **Dữ liệu cá nhân đi đâu trong host nhiều MCP server.** (a) Rò tự nhiên, không có kẻ tấn công: dữ liệu cá nhân (không chỉ credential), phát hiện theo ngữ nghĩa, quét số server và độ dài chuỗi gọi, mô hình mở ≤ 8B. (b) *Lượng* dữ liệu tenant khác bị trích chỉ bằng query, theo từng cấu hình phân quyền C0–C4 | MCPHunt; Stochastic Deputy; ToolSiphon | **Cao** (ToolSiphon ghi access control là future work) | [01](ideas/01-mcp-query-only-extraction.md) + [02](ideas/02-mcp-cross-server-bleed.md), **gộp làm một paper**, 02 dẫn |
| **G3** | Single-turn trên base model, quét quy mô Pythia 160M→6.9B, đúng metric prefix reconstruction. Đường liều–đáp ứng theo độ dài × loại context. Tổng rò khi kho cũng chứa PII. Tool output JSON. Phân tầng theo số lần lặp trong Pile | Khaderi 2611.28748; Satvaty EMNLP 2026 | Trung bình | [03](ideas/03-rq2-revisited-open-corpus.md) |
| **G4+G5** | Attacker **biết phòng thủ**, riêng cho từng phòng thủ. Đường cong rò rỉ theo query budget (đặc biệt DP-RAG cộng dồn privacy budget). DP-RAG, DP-SynRAG, RAG-CT dưới attacker thích nghi. Chunk size và BM25/hybrid như tham số privacy. Metric theo fact trên PII thật, trừ mức đoán mò, kiểm định với người cho từng phòng thủ | LeakDojo; KDD benchmark; survey 2610.30193 | Trung bình | [04](ideas/04-semantic-leakage-metric.md) gộp vào [05](ideas/05-adaptive-attack-defense-budget.md) |
| **G6** | Kho nguồn **tiếng Việt** (và kho Anh song song cùng PII); prompt bản ngữ và trộn mã; PII chuẩn Việt Nam (CCCD, số điện thoại, địa chỉ) vượt bộ lọc kiểu tiếng Anh; né lọc bằng bỏ dấu, viết số bằng chữ; đo cả false positive và utility | Li et al. MeLLM 2026 | Trung bình (cùng nhóm tác giả đã có 2 bài năm 2026) | [06](ideas/06-vietnamese-rag-privacy.md) |
| G7 | Retrieval khi pre-train hoặc fine-tune (RETRO, kNN-LM) | Chưa tra | — | — |

## Kết luận sau 3 vòng kiểm chứng (2026-12-23)

Quy trình: mỗi vòng, một agent mới đóng vai phản biện, mặc định là claim đã có người làm và cố tìm ra bài đó. Agent tra thêm các bài trích dẫn bài gần nhất (qua Semantic Scholar và OpenAlex), và đọc arXiv tới tháng 12/2026. Ứng viên dừng khi phát biểu không đổi qua một vòng, hoặc khi đã hết vòng 3. Chi tiết nằm ở các mục `Vòng kiểm chứng 1–3` trong file idea dẫn đầu của từng ứng viên.

| Paper | File dẫn | V1 | V2 | V3 | Quyết định | Claim cuối (tóm tắt) | Pilot 2 tuần: dừng nếu |
|---|---|---|---|---|---|---|---|
| **P-B Tiếng Việt** | [06](ideas/06-vietnamese-rag-privacy.md) | Thu hẹp | **Ổn định** | — | **GO** (ưu tiên 1) | RAG với kho nguồn tiếng Việt. Câu tấn công bản ngữ, không dấu hoặc trộn Việt–Anh có khiến generator *viết lại* PII để vượt các bộ lọc mạnh nhất không | Generator không viết lại PII, hoặc bộ lọc mạnh nhất vẫn bắt được |
| **P-C Phòng thủ** | [05](ideas/05-adaptive-attack-defense-budget.md) | Thu hẹp | Thu hẹp nhẹ | Thu hẹp nhẹ | GO có điều kiện | Giao thức đánh giá thích nghi kiểu Tramèr: mỗi phòng thủ có attacker riêng; đo FLR@B (có đối chiếu với người) kèm utility; thứ hạng phòng thủ đổi chỗ; mở rộng LeakDojo, kiểm tra hook phòng thủ trước | Attacker biết phòng thủ không vượt attacker cố định tốt nhất (FLR@200, CI 95%) trên cả hai phòng thủ |
| **P-D Memorization** | [03](ideas/03-rq2-revisited-open-corpus.md) | Thu hẹp | Thu hẹp | Thu hẹp nhẹ | GO có điều kiện | Lần chạy đầu tiên của audit context có đối chứng placebo, trên Hubble-1B (membership nhân quả, 0–256×) và Pythia, kèm tính tổng rò rỉ. Ước tính khoảng 10–16 GPU-giờ ở fp16, chưa đo | Quá ít mẫu 64×/256× trích được; fp16 bị overflow và fp32 vượt quota; bị người khác làm trước |
| **P-A MCP** | [02](ideas/02-mcp-cross-server-bleed.md) | Thu hẹp | Thu hẹp | Thu hẹp | GO có điều kiện (workshop) | Không có attacker, giữ cố định tổng số tool: tổ hợp server được bật có làm đổi lượng PII rò ra trên tác vụ không cần chuyển dữ liệu không; ArguShield, ToolMinimize, FLOWSEAL có giữ hiệu quả với từng tổ hợp không. Cần đọc toàn văn 2601.17549 | Rò rỉ gần 0; chênh lệch dưới ngưỡng đặt trước; hiệu ứng chỉ do lỗi gọi tool |

Ghi chú: idea 01 đã gộp vào 02, idea 04 gộp vào 05. G7 chưa được kiểm chứng.

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Mục này chỉ thêm. **Không sửa** bảng B, bảng "Kết luận sau 3 vòng kiểm chứng" và các quyết định GO ở trên; nó ghi những bài đang review cần đọc trước khi chạy pilot.

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "RAG privacy", (2) "retrieval-augmented generation membership inference", (3) "RAG data extraction", (4) "agent privacy leakage", (5) "differential privacy retrieval" (không ra bài DP-RAG nào), (6) "MCP privacy", (7) "MCP security", (8) "memorization context" (không ra bài nào về context làm đổi memorization), (9) "multilingual PII privacy", (10) "Vietnamese" (4 kết quả, không bài nào về privacy). Venueid `aclweb.org/ACL/ARR/2026/October/Submission`: (11) "privacy", (12) "RAG", (13) "Vietnamese". arXiv API, bài nộp 2026-10-01 → 2026-12-23: (14) `abs:RAG AND abs:privacy` (17 kết quả). Các truy vấn arXiv `abs:MCP AND abs:privacy`, `abs:retrieval AND abs:"membership inference"`, `abs:Vietnamese AND abs:privacy` chưa chạy xong do lỗi 429. Chỉ đọc abstract. **Bài chưa qua bình duyệt, đánh giá có thể đổi.**

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| G1+G2 Dữ liệu cá nhân đi đâu trong host nhiều MCP server (**P-A**, idea [02](ideas/02-mcp-cross-server-bleed.md) dẫn, gộp [01](ideas/01-mcp-query-only-extraction.md)) | **Bị đe dọa một phần** | Σ-Bench / PrivacyTraceGuard ([T1zcJOQFMQ](https://openreview.net/forum?id=T1zcJOQFMQ)); GatewayBench ([fhlLDg6Wpm](https://openreview.net/forum?id=fhlLDg6Wpm)); Tool-call traces ([TtqGmGxqUR](https://openreview.net/forum?id=TtqGmGxqUR)); MAPLEBench ([j9h78nIjBc](https://openreview.net/forum?id=j9h78nIjBc)) | Σ-Bench đo rò **không có attacker** dọc toàn pipeline nhiều tool, nhiều giai đoạn (vi phạm pipeline 83–99%, đầu ra 33–55%) và có guard ở biên: trùng phần (a) "rò tự nhiên" của P-A ở mức agent, nhưng theo abstract không quét **tổ hợp server được bật khi giữ cố định tổng số tool**. GatewayBench quét kích thước bề mặt tool bằng cách tiêm tool không liên quan từ 251 MCP server, đo năng lực và an ninh chứ không đo PII. Claim cuối của P-A vẫn đứng, nhưng phải trích và so với hai bài này; PrivacyTraceGuard nên vào danh sách phòng thủ cạnh ArguShield, ToolMinimize, FLOWSEAL |
| G3 Memorization dưới context, đối chứng placebo (**P-D**, idea [03](ideas/03-rq2-revisited-open-corpus.md)) | Vẫn mở | Extractable Memorization From First Principles ([f5Msvhxruv](https://openreview.net/forum?id=f5Msvhxruv)) (gián tiếp) | Truy vấn (8) không ra bài nào đo context làm đổi memorization. f5Msvhxruv đề xuất so khớp xác suất sinh của chuỗi huấn luyện với chuỗi không huấn luyện tương đương (kiểm định conformal) để khẳng định memorization; đây là cùng tinh thần "đối chứng" và nên dùng làm tiêu chí xác nhận cho P-D |
| G4+G5 Phòng thủ dưới attacker biết phòng thủ, đường cong theo query budget (**P-C**, idea [05](ideas/05-adaptive-attack-defense-budget.md) dẫn, gộp [04](ideas/04-semantic-leakage-metric.md)) | **Bị đe dọa một phần** | SILK ([xjrBG9BvCj](https://openreview.net/forum?id=xjrBG9BvCj)); GE³ ([XbRhpxrxLY](https://openreview.net/forum?id=XbRhpxrxLY)); Random Projection ([VQRlqYgSas](https://openreview.net/forum?id=VQRlqYgSas), ARR); survey kế toán privacy arXiv 2610.21245 | SILK là attacker có mô phỏng phòng thủ (shadow intent detector làm ràng buộc) và đo rò theo atomic claim: chạm cả "attacker biết phòng thủ" của 05 và "metric theo fact" của 04, nhưng theo abstract chỉ nhắm một loại phòng thủ (phát hiện ý định), không làm attacker riêng cho DP-RAG, DP-SynRAG, RAG-CT. Survey 2610.21245 đã nêu đúng điểm "ε một câu trả lời không mô tả mất privacy qua nhiều câu hỏi", nên phần lập luận về DP-RAG cộng dồn budget của 05 không còn mới; phần **đo thực nghiệm** đường cong theo budget vẫn mở. Random Projection là phòng thủ mới, tự nhận privacy tương đương DP dưới attacker mạnh: ứng viên tốt cho thử nghiệm thích nghi của P-C |
| G6 RAG privacy tiếng Việt (**P-B**, idea [06](ideas/06-vietnamese-rag-privacy.md)) | Vẫn mở | DARE ([0PwKGIID1r](https://openreview.net/forum?id=0PwKGIID1r)) (gián tiếp) | Truy vấn (9), (10), (13) không thấy RAG privacy tiếng Việt. DARE là bộ phát hiện PII đa ngôn ngữ mới, 300M tham số: nên thêm vào danh sách "bộ lọc mạnh nhất" mà P-B thử vượt, sau khi kiểm tra nó có hỗ trợ tiếng Việt không (abstract không nêu) |
| G7 Retrieval khi pre-train hoặc fine-tune (RETRO, kNN-LM) | Vẫn mở (chưa tra riêng) | Không thấy trong kết quả | Không có truy vấn riêng cho G7 trong vòng này; trong kết quả các truy vấn trên không có bài nào về privacy của RETRO hay kNN-LM |
| **G8 (mới)** Trace gọi tool như kênh rò thứ ba khi đổi tổ hợp MCP server | Vẫn mở | Gợi ra từ Tool-call traces ([TtqGmGxqUR](https://openreview.net/forum?id=TtqGmGxqUR)) và arXiv 2612.27538 (khôi phục routing truy vấn từ vector index dùng chung, chưa thấy venue) | TtqGmGxqUR cho thấy người quan sát suy được hồ sơ người dùng từ trace (26.25% so với 17.97% khi đoán), với tool thật từ 25 server, nhưng không xét số và tổ hợp server. Câu hỏi bổ sung cho P-A: cùng tác vụ, bật thêm server có làm trace lộ nhiều thuộc tính hơn không. Dùng chung hạ tầng của 02, chỉ thêm một bộ chấm |

**Tóm tắt ảnh hưởng tới các paper ứng viên:** P-A (02, 01) và P-C (05, 04) **bị đe dọa một phần**, cần trích và so với Σ-Bench, GatewayBench (P-A) và SILK, survey 2610.21245, Random Projection (P-C) trước pilot. P-B (06) và P-D (03) chưa thấy bài đang review nào trùng.
