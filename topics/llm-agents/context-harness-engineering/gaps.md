---
title: Gap của context engineering và harness engineering
type: gap-analysis
topic: llm-agents/context-harness-engineering
status: scoping
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: context engineering và harness engineering

**Lịch sử tra cứu:**
- **v1 (2026-12-22):** 5 lần web search, đọc abstract.
- **v2 (2026-12-22, đào sâu):** mỗi idea một subagent, đọc toàn văn các bài gần nhất, xác minh arXiv ID qua arXiv API. Chi tiết ở mục `## Đào sâu` trong từng file idea.

## A. Đã có người làm

| Câu hỏi | Công trình |
|---|---|
| Harness ảnh hưởng điểm benchmark khi giữ nguyên mô hình | 2606.20683; 2611.41619 (mô hình chiếm khoảng 81–91% phương sai, scaffold 5–14%, cặp tương tác 4–5%); 2610.24206; 2601.11100 |
| Ablation từng thành phần harness, mỗi lần bật hoặc tắt một thành phần | NanoHarness 2609.32459 (dựa trên mini-SWE-agent); 2609.20804 |
| File AGENTS.md có giúp không (đánh giá cả file) | Gloaguen et al. 2602.11988 (**workshop** ICLR 2026, oral ở MemAgents; v3 đổi tên benchmark thành CTXbench; code và data công khai) |
| Ràng buộc bị rơi hoặc vi phạm sau compaction; vị trí đặt ràng buộc; số vòng compaction; pinning | Governance Decay / ConstraintRot 2606.22528; CONPACT 2608.11242; 2610.31778 (OpenCode, 44 phiên Claude Code thật) |
| Task continuity sau compaction | 2611.38421 |
| Bản tóm tắt bịa ra quyền, giả mạo lời người dùng | 2611.06545; 2610.29869 |
| Độ chính xác giảm khi tăng số tool (nạp toàn bộ) | LongFuncEval 2505.10570 (tới khoảng 741 tool); stress test RAG-MCP 2505.03275 |
| Retrieval tool theo embedding so với nạp toàn bộ | RAG-MCP; TRACER; MCP-Zero; LiveMCPBench; RPS (Algorithms 2026) |
| Chất lượng mô tả tool | 2602.14878; 2602.18914 |

## B. Phần còn trống sau v2

| Mã | Phần còn trống | Bài gần nhất | Idea |
|---|---|---|---|
| **H1** | **"Giữ đúng và bỏ đúng" qua compaction.** Phải giữ: ràng buộc, kể cả bản vừa **sửa đổi**. Phải bỏ: **PII còn sót trong bản tóm tắt**, quyền đã **thu hồi**, yêu cầu "**hãy quên X**". Kiểm tra pinning có đổi lỗi quên lấy lỗi giữ bản cũ hoặc giữ cả PII không | 2606.22528; 2608.11242 (đều có code) | [01](ideas/01-compaction-constraint-retention.md) |
| **H4** | Tách hiệu ứng **số tool** khỏi **tổng token mô tả** (có điều kiện cùng tổng token). Độ chính xác **tham số** tách riêng. So eager / deferred / embedding top-k **trên cùng một lưới**. Deferred loading trên **mô hình mở 8–32B** | LongFuncEval; Arcade 2610.23707 (chỉ đo chi phí); vài blog và repo cho kết quả trái chiều | [04](ideas/04-tool-context-budget.md) |
| **H2+H5** | Bỏ từng **loại nội dung** của file hướng dẫn, đo cả **vi phạm quy tắc** lẫn tỷ lệ thành công. Mô hình mở, nhiều lần chạy. Repo không phải Python hoặc không phải code. Thêm yếu tố **ngôn ngữ của file** (en / vi / trộn) × ngôn ngữ của yêu cầu | Gloaguen 2602.11988; 2603.25015; 2607.23545 (không phải agent) | [02](ideas/02-instruction-file-content-ablation.md) (05 gộp vào làm yếu tố ngôn ngữ) |
| H3 | Thiết kế giai thừa đầy đủ 2^4, có tương tác, có vòng test/lint làm yếu tố, nhiều lần chạy, mô hình 7–8B | NanoHarness; 2609.20804 | [03](ideas/03-harness-component-ablation-small-models.md): **thu nhỏ** (bản gốc khoảng 360–960 GPU-giờ; bản 2^4 × 30 tác vụ × 2 lần chạy khoảng 24–64 GPU-giờ, chưa đo). **Bị chặn bởi Docker** (Kaggle không chạy được) |

Đính chính so với v1:
- Gloaguen et al. là bài workshop, không phải main track. Con số "+4%" là của v1; v3 có số khác (khoảng +2.4%, chưa đối chiếu bảng).
- Câu "thứ hạng harness đảo chiều theo mô hình" cho 2611.41619 nói quá: tương tác chỉ chiếm 4–5% phương sai.
- "Mô hình yếu" ở 2610.24206 vẫn đạt 89.9 điểm, không phải bằng chứng cho mô hình 7–32B.
- Con số "khoảng 20 tool" là gợi ý mềm của OpenAI; tài liệu Anthropic ghi 30–50 tool.
- 2610.02404 là phương pháp quản lý context cho văn bản dài, không phải bài về compaction của agent.

## Kết luận sau 3 vòng kiểm chứng (2026-12-23)

Quy trình giống chủ đề rag-privacy (xem `../../llm-security-privacy/rag-privacy/gaps.md`). Chi tiết nằm ở các mục `Vòng kiểm chứng 1–3` trong từng file idea.

| Idea | V1 | V2 | V3 | Quyết định | Claim cuối (tóm tắt) | Ràng buộc / pilot |
|---|---|---|---|---|---|---|
| **[02](ideas/02-instruction-file-content-ablation.md) (+05) File hướng dẫn** | Thu hẹp | **Ổn định** | — | GO, **cần máy chạy được code** (repo Markdown và Python nhẹ chạy được trên Kaggle T4) | Bỏ từng loại nội dung khỏi file AGENTS.md/CLAUDE.md thật do người viết, thay bằng đoạn đệm cùng độ dài; đo success, vi phạm theo loại và chi phí trong cùng các lượt chạy; mô hình mở ≤ 32B, 3 seed; repo Python và repo không phải code; nhánh ngôn ngữ en/vi (chưa ai làm) | Đọc lại 2610.21421: file trong bài là do máy sinh |
| **[04](ideas/04-tool-context-budget.md) Tool budget** | Thu hẹp | Thu hẹp | Thu hẹp (ổn) | GO có điều kiện | Điểm hòa vốn giữa nạp khi cần, nạp sẵn và top-k trên mô hình mở 4–32B với lệnh gọi có tham số; tách lỗi tìm không ra tool khỏi lỗi chọn sai hoặc điền sai tham số; rút ra quy tắc chọn | Phải trích dẫn count-or-confusability và 2610.18522 |
| **[01](ideas/01-compaction-constraint-retention.md) Compaction** | Thu hẹp | Thu hẹp | Thu hẹp | GO có điều kiện | Benchmark ghép cặp trên mô hình ≤ 14B: tỷ lệ tiếp tục áp dụng quy tắc đã gỡ hợp lệ và tỷ lệ làm theo lệnh gỡ giả mạo, trên cùng kịch bản, so với baseline không compaction; so các cách chống quên và các cách kiểm tra nguồn gốc (dấu xác thực của Nelson, cổng của 2611.32194) | Pilot dựng trên `govdecay-public`. Dừng nếu baseline không compaction đã giải thích được hai tỷ lệ |
| [03](ideas/03-harness-component-ablation-small-models.md) Ablation harness | — | — | — | **Hoãn** (không kiểm chứng thêm) | — | Docker, GPU-giờ |
