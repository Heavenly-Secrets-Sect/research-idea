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
