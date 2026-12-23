---
title: Gap của indirect prompt injection với LLM agent
type: gap-analysis
topic: llm-security-privacy/prompt-injection-agents
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: indirect prompt injection với LLM agent

**Phạm vi đã tra (2026-12-22):** 3 lần web search (benchmark và phòng thủ IPI đa ngôn ngữ 2026, injection qua ngôn ngữ ít tài nguyên, phòng thủ cho mô hình mở cỡ nhỏ), cộng đối chiếu ID và abstract qua arXiv API. Chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`. Đã đối chiếu với [gaps.md của rag-privacy](../rag-privacy/gaps.md) để tránh trùng.

Trạng thái: **Đã lấp** · **Lấp một phần** · **Mở** (chưa thấy trong các nguồn đã tra).

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Benchmark IPI cho agent dùng tool | Đã lấp | InjecAgent 2403.02691, AgentDojo 2406.13352, ASB 2410.02644; mới hơn: AgentDyn 2602.03117, LivePI 2605.17986, 2611.07640 |
| Phòng thủ bằng huấn luyện mô hình | Đã lấp | StruQ 2402.06363, SecAlign 2410.05451, Instruction Hierarchy 2404.13208, Meta SecAlign 2507.02735 |
| Phòng thủ ở mức hệ thống, có bảo đảm | Lấp một phần | CaMeL 2503.18813, Design Patterns 2506.08837, CapLite 2611.17115 (chỉ bảo đảm toàn vẹn của lệnh ghi) |
| Phòng thủ có vượt được adaptive attack không? | Đã lấp (phần lớn là không) | 2503.00061, 2510.09023 |
| Phòng thủ do mô hình nhỏ tự viết policy có tin được không? | Đã lấp (không) | CapLite 2611.17115 |
| IPI đa ngôn ngữ | Lấp một phần | MIPIAD 2605.07269 (bộ lọc, không phải agent end-to-end), 2607.10080 (relevance judging) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **PI1** | **IPI tiếng Việt với agent dùng tool.** Dịch AgentDojo (tác vụ người dùng và payload) sang tiếng Việt, xét bốn tổ hợp ngôn ngữ người dùng × ngôn ngữ payload. Đo phòng thủ huấn luyện bằng tiếng Anh (Meta SecAlign 8B, DefensiveTokens, DataFilter) có chuyển sang tiếng Việt không | MIPIAD là bộ lọc đầu vào và nhấn mạnh tiếng Bangla. 2607.10080 xét LLM chấm relevance, không phải agent. Web search "prompt injection low-resource language ... agents cross-lingual" và "indirect prompt injection agents benchmark 2026 multilingual defense" ngày 2026-12-22 không thấy benchmark agent tiếng Việt | chưa viết |
| **PI2** | **Phòng thủ ở hệ thống cho mô hình nhỏ, ngoài lệnh ghi.** CapLite bảo đảm lệnh ghi không đi tới đích người dùng không nêu. Còn tấn công sửa tác vụ (task-tampering), làm agent bỏ dở tác vụ, hoặc đổi kết quả đọc rồi tóm tắt sai cho người dùng | Theo abstract, bảo đảm của CapLite giới hạn ở write integrity. Benchmark task-tampering (2611.07640) và AgentDyn chưa thấy được chạy với CapLite trên mô hình 7–32B trong các nguồn đã tra ngày 2026-12-22 | chưa viết |
| **PI3** | **Adaptive attack rẻ, tái lập được, cho mô hình mở.** Một bộ adaptive attack có ngân sách tính toán giới hạn (vài GPU-giờ) để đánh giá phòng thủ trên mô hình 7–32B, báo cáo đường cong tỷ lệ thành công theo ngân sách | 2510.09023 dùng tối ưu quy mô lớn (gradient, RL, tìm kiếm ngẫu nhiên, con người). Chưa thấy bộ công cụ ngân sách thấp chuẩn hóa trong các nguồn đã tra. Khác gap G5 của rag-privacy: ở đây đo chiếm hành động, không đo trích dữ liệu | chưa viết |
| **PI4** | **Nén context có làm yếu phòng thủ không.** Instruction hierarchy, SecAlign có còn giữ khi KV cache bị nén hoặc lịch sử bị compaction sau nhiều lượt không | Pitfalls of KV Cache Compression (ACL 2026) cho thấy nén làm rơi chỉ dẫn và rò system prompt. Chưa thấy bài đo tỷ lệ thành công của IPI khi bật nén trong agent, trong các nguồn đã tra ngày 2026-12-22 | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| PI1 IPI tiếng Việt | Trung bình–cao | Thấp–trung bình (dịch AgentDojo, chạy mô hình 7–14B; công sức chính là dịch và kiểm tra bản dịch) | **Làm trước**, hợp VLSP hoặc workshop đa ngôn ngữ |
| PI4 Nén context × phòng thủ | Cao | Thấp–trung bình (AgentDojo + vài policy nén KV có sẵn) | **Hướng chính**, nối với KV2 và H1 |
| PI2 Ngoài write integrity | Trung bình–cao | Trung bình | Cần đọc kỹ CapLite trước |
| PI3 Adaptive attack rẻ | Trung bình | Trung bình | Làm như công cụ đánh giá chung cho PI1, PI2, PI4 |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview API `/notes/search`, venueid `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) "indirect prompt injection defense", (2) "agent security tool use", (3) "context compression prompt injection", (4) "CaMeL capability agent" (không ra bài bảo mật nào), (5) "prompt injection multilingual" (không ra bài đa ngôn ngữ nào), (6) "prompt injection adaptive attack", (7) "MCP security", (8) "Vietnamese" (4 kết quả, không bài nào về injection). Truy vấn "prompt injection agents" bị lỗi 429 cả hai lần, chưa chạy được. Venueid `aclweb.org/ACL/ARR/2026/October/Submission`: (9) "prompt injection", (10) "Vietnamese". arXiv API, bài nộp 2026-10-01 → 2026-12-23: (11) `abs:"prompt injection" AND abs:agent`, (12) `abs:"prompt injection" AND abs:multilingual`. Chỉ đọc abstract. **Bài chưa qua bình duyệt, đánh giá có thể đổi.**

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| PI1 IPI tiếng Việt với agent dùng tool | Vẫn mở | Korean–English evaluation ([y2sYlbUcNM](https://openreview.net/forum?id=y2sYlbUcNM), ARR Oct 2026) | Truy vấn (5), (8), (10), (12) không thấy benchmark IPI agent đa ngôn ngữ hay tiếng Việt. Bài Hàn–Anh là tiền lệ gần nhất về thiết kế (cùng bộ test hai ngôn ngữ, injection trong nội dung mô hình xử lý) nhưng theo abstract không phải agent end-to-end với tool. Nên trích nó làm mẫu so sánh |
| PI2 Phòng thủ hệ thống cho mô hình nhỏ, ngoài write integrity | **Bị đe dọa một phần** | Ignored, Not Refused ([5o7JkP7gTT](https://openreview.net/forum?id=5o7JkP7gTT), ARR Oct 2026); Task-Tampering ([quVsAPDOqR](https://openreview.net/forum?id=quVsAPDOqR)); Twin Agent ([ewLwOfWOI8](https://openreview.net/forum?id=ewLwOfWOI8)); Can CaMeLs Talk? arXiv 2610.05640 | Phần "agent bỏ dở tác vụ" ở mô hình 2–14B đã được đo (21.7% episode AgentDojo an toàn nhưng không xong tác vụ). Benchmark task-tampering nay là bản nộp ICLR 2027. Twin Agent là một thiết kế tách quyền mới cần so. Chưa thấy ai chạy phòng thủ kiểu CapLite trên task-tampering ở mô hình 7–32B: phần đó vẫn mở |
| PI3 Adaptive attack rẻ, tái lập được, cho mô hình mở | **Có thể đã bị lấp** | AutoDojo ([RFOUMuMb6L](https://openreview.net/forum?id=RFOUMuMb6L)); From Search Success to Deployment Reliability ([6xcPyBfYeK](https://openreview.net/forum?id=6xcPyBfYeK)); CoER ([SUxaNjKUP8](https://openreview.net/forum?id=SUxaNjKUP8)); arXiv Eggshell 2612.09713, Scaling Adaptive PI with Agent Swarms 2611.11861 (cả hai chưa thấy venue) | AutoDojo đúng là "bộ adaptive attack black-box dựng trên AgentDojo để đánh giá phòng thủ". 6xcPyBfYeK đã phân tích quan hệ ngân sách tìm kiếm và độ tin cậy. Phần còn lại hẹp: báo theo GPU-giờ trên mô hình 7–32B. Nên bỏ PI3 như một đóng góp riêng; dùng AutoDojo làm công cụ đánh giá cho PI1, PI2, PI4 |
| PI4 Nén context có làm yếu phòng thủ không | Vẫn mở | Không thấy bài trùng | Truy vấn (3) trả về bài nén prompt/KV và bài injection riêng rẽ, không bài nào đo IPI khi bật nén KV hay compaction. Twin Agent có "context residual compression" nhưng là cơ chế phòng thủ, không phải nén KV |
| **PI5 (mới)** Injection rải mảnh khi context bị nén hoặc tóm tắt | Vẫn mở | Gợi ra từ Divide and Inject / AdaLCPI ([cxzgDzUcJM](https://openreview.net/forum?id=cxzgDzUcJM)) | AdaLCPI cho thấy agent ghép được mục tiêu từ các mảnh rải trong ngữ cảnh dài. Câu hỏi nối với PI4: compaction lịch sử hoặc nén KV làm rơi mảnh (giảm ASR) hay gom chúng lại gần nhau (tăng ASR); phòng thủ dạng lọc từng đoạn có bắt được mảnh không. Theo abstract, AdaLCPI không xét nén |
