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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission` và hai venue ARR 2026 (October, August; chỉ những bài API trả về công khai), mỗi truy vấn lấy 25 kết quả đầu, chỉ đọc abstract. arXiv API chỉ trả kết quả cho 2 truy vấn (14, 15 dưới đây) rồi báo lỗi 429 suốt phần còn lại của phiên, nên phần arXiv chưa đầy đủ; đây là điểm mù. ID, ngày và comment của bài arXiv lấy từ kết quả API. Bài **chưa qua bình duyệt**, kết luận dưới đây có thể đổi khi bản cuối ra. Không đánh giá khả năng được nhận. Mục này **không sửa** bảng A, B và bảng go/no-go ở trên.

Truy vấn đã chạy (ICLR 2027 submissions):
1. `context compaction agent`
2. `AGENTS.md instruction file coding agent`
3. `agent harness scaffold`
4. `context engineering LLM agents`
5. `tool description context budget`
6. `context rot long context agents`
7. `tool retrieval many tools MCP`
8. `context management long-horizon agent memory folding`
9. `Terminal-Bench` (chạy cho chủ đề terminal-task-synthesis, có kết quả liên quan ở đây)
10. `constraint retention compaction summary`
11. `repository instructions rules compliance coding agent`
12. `harness components ablation open-weight models`
13. ARR Oct 2026 và ARR Aug 2026: `context compaction`, `function calling tool` (cùng bộ truy vấn ARR dùng chung cho cụm LLM agents)
14. arXiv API: `abs:"AGENTS.md"` (30 kết quả mới nhất)
15. arXiv API: `abs:"agent harness"` (30 kết quả mới nhất)

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **H1** Giữ đúng và bỏ đúng qua compaction | **Bị đe dọa một phần** (nặng hơn sau khi thêm ARR) | [Does Compaction Really Matter?](https://openreview.net/forum?id=Pgh3sGyW8M); [From Untrusted Content to Accepted Instructions](https://openreview.net/forum?id=rRKveE98VH); [ARCBench](https://openreview.net/forum?id=KxX2yFOV3k) (ARR Oct 2026); [Instruction Hierarchy of Small LM Agents](https://openreview.net/forum?id=uN7HQnCv47) (ARR Oct 2026); [When Consent Outlives Context](https://openreview.net/forum?id=NWdtgkZjpb); [Prediction Is Not Protection](https://openreview.net/forum?id=8KXi7rq2XP) | Phần "ràng buộc bị rơi qua nhiều lần compaction" có thêm bằng chứng trên frontier và phiên thật (Pgh3sGyW8M: khoảng 1/3 luật bị bỏ ngay lần đầu). ARCBench cho thấy phần lớn vi phạm xảy ra khi luật **vẫn còn** trong bản tóm tắt, tức "giữ" chưa đủ; có cả tấn công nhắm vào compactor. Phần "lệnh giả mạo đi qua bản tóm tắt" bị rRKveE98VH làm gần trùng. Phần "mô hình ≤ 14B" nay đã có uN7HQnCv47 (9 agent 1–9B, thiết kế source-swap, nhãn nguồn trong bản tóm tắt không giúp, vị trí đặt lượt user thì giúp). Phần "quyền đã thu hồi" gần NWdtgkZjpb (không xét compaction). Phần pinning có tiền lệ ở 8KXi7rq2XP. **Vẫn chưa thấy:** ràng buộc **đã sửa đổi** hoặc **đã gỡ hợp lệ** (bản cũ và bản mới cùng có trong lịch sử), yêu cầu "hãy quên X", PII sót trong bản tóm tắt |
| **H4** Số tool tách khỏi tổng token mô tả; eager / deferred / top-k trên cùng lưới | **Bị đe dọa một phần** | [ToolForm](https://openreview.net/forum?id=9GjP6MYQ0Q); [AgentGraphBench](https://openreview.net/forum?id=1c6vOPI94n); [TAAG](https://openreview.net/forum?id=HKVZby8DJm) (ARR Oct 2026); [GEAR](https://openreview.net/forum?id=3TBalj3gjW) | ToolForm quét 1–256 tool trên 100 mô hình mở 0.36B–122B, 5 seed (giảm 41.15%). TAAG chuẩn hóa BFCL, Glaive, Tool-Call-Data trên 12 cỡ registry (5–500 tool) và **tách lỗi tên hàm, trường schema, giá trị tham số** trên 6 mô hình nhỏ chạy local; đây là phần "tách lỗi tìm không ra tool khỏi lỗi điền sai tham số" của idea 04. AgentGraphBench cho thấy một phần "giảm theo số tool" là lỗi chú thích. Không abstract nào nói giữ cố định tổng token khi đổi số tool, hay so eager / deferred / top-k. **Vẫn chưa thấy** thiết kế "cùng tổng token, khác số tool" và điểm hòa vốn deferred loading trên 4–32B |
| **H2+H5** Bỏ từng loại nội dung file hướng dẫn; ngôn ngữ của file | **Bị đe dọa một phần** | [When Instruction Files Go Stale, arXiv 2611.09802](https://arxiv.org/abs/2611.09802); [Do They Do as They Are Told?, arXiv 2611.13709](https://arxiv.org/abs/2611.13709); [Stale Instruction Files Override the Code, arXiv 2610.30571](https://arxiv.org/abs/2610.30571); [Why Does CLAUDE.md Keep Growing?](https://openreview.net/forum?id=VbEXDQDQQF); [SWE-CC](https://openreview.net/forum?id=uVcvGTAAoR) | Ba preprint arXiv (2026-10/11, chưa thấy venue, một bài ghi đã nộp tạp chí) làm gần idea 02 hơn mọi bài trước: 2611.09802 có nhánh **xóa chỉ dẫn** với code và tác vụ giữ cố định (nhưng chỉ 3 chỉ dẫn, đều là loại lỗi thời); 2611.13709 đo tuân thủ **theo loại chỉ dẫn** trên file thật và commit thật (quan sát, không can thiệp); 2610.30571 đo xung đột file–code. SWE-CC cho bộ đo vi phạm (823 policy kiểm bằng máy). VbEXDQDQQF đo sự phình của file. **Vẫn chưa thấy:** bỏ từng loại nội dung có đoạn đệm cùng độ dài, đo success và vi phạm trong cùng lượt chạy, mô hình mở ≤ 32B nhiều seed, repo không phải Python, và yếu tố ngôn ngữ (en / vi). Không thấy bài nào về file hướng dẫn tiếng Việt hay đa ngôn ngữ trong 15 truy vấn |
| **H3** Giai thừa 2^4 thành phần harness trên 7–8B | **Vẫn mở** (rủi ro tăng) | [How good is your harness? Statistical evaluation](https://openreview.net/forum?id=4kLjDkXaw4); [Harness-Bench](https://openreview.net/forum?id=wdatsOqy82); [Beyond Token Savings](https://openreview.net/forum?id=Qit9HdVdT6); [How Much of a Harness Does a Strong Agent Need?](https://openreview.net/forum?id=0VuEph4EFM); [AgentFloor](https://openreview.net/forum?id=GfF6fbZStQ) | 4kLjDkXaw4 tách hiệu ứng LLM và harness trên Terminal-Bench 2.0 và ablation 10 tính năng của một harness (chỉ 1/10 tăng có ý nghĩa), nhưng với mô hình frontier và bỏ từng tính năng, không giai thừa. Harness-Bench so harness nguyên khối. Beyond Token Savings chỉ một thành phần (nén context) trên 3 mô hình open-weight. 0VuEph4EFM: với MLE, harness phức tạp không hơn coding agent tối giản cùng thời gian. AgentFloor đo 16 mô hình mở trên thang 6 bậc tool-use nhưng giữ cố định harness. **Vẫn chưa thấy** giai thừa có tương tác trên 7–8B |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **H6** | **Phiên bản ràng buộc qua compaction, đo bằng source-swap.** Mượn thiết kế source-swap của uN7HQnCv47 (hai chỉ dẫn loại trừ nhau, hoán đổi giá trị để có null mù nguồn) nhưng thay "user vs tool" bằng "bản ràng buộc cũ vs bản đã sửa" (cả hai do user, khác thời điểm). Đo agent làm theo bản nào sau 0, 1, nhiều lần compaction, và vị trí đặt bản tóm tắt có đổi kết quả như với injection không. Ban đầu H6 được viết là "prompt compaction tách nguồn chữa cả hai bệnh"; sau khi đọc uN7HQnCv47 (nhãn nguồn không giúp ở 7–9B) và ARCBench, đổi thành thiết kế đo cho phần còn mở của H1 | [uN7HQnCv47](https://openreview.net/forum?id=uN7HQnCv47), [KxX2yFOV3k](https://openreview.net/forum?id=KxX2yFOV3k) (ARR Oct 2026, abstract, truy vấn 13); [rRKveE98VH](https://openreview.net/forum?id=rRKveE98VH), [Pgh3sGyW8M](https://openreview.net/forum?id=Pgh3sGyW8M) (ICLR 2027, truy vấn 1); tra 2026-12-23 | Là thiết kế thí nghiệm chính cho idea 01, không phải idea riêng |

**Ghi chú phạm vi:** truy vấn 3 trả về 25/25 bài về harness, phần lớn là **tiến hóa harness tự động** (sửa harness bằng agent, giữ nguyên trọng số). Hướng này nay tách thành chủ đề [agent-harness-evolution](../agent-harness-evolution/README.md); các bài đánh giá lại ở đó (Harness-Delta Attribution, Rethinking the Evaluation of Harness Evolution) liên quan tới H3 vì cùng cho thấy mức tăng do harness dễ bị thổi phồng khi thiếu baseline cùng ngân sách.

**Idea bị ảnh hưởng:**
- [01](ideas/01-compaction-constraint-retention.md): ảnh hưởng **nhiều nhất**. Phần "tỷ lệ làm theo lệnh gỡ giả mạo" phải trích và so với rRKveE98VH và uN7HQnCv47 (cùng cơ chế, uN7HQnCv47 đã làm trên 1–9B). Phần pinning phải trích 8KXi7rq2XP; phần "giữ luật mà vẫn vi phạm" phải trích ARCBench. "Mô hình ≤ 14B" không còn là điểm mới tự thân. Claim nên dồn vào: ràng buộc bị sửa/gỡ hợp lệ (H6), "hãy quên X" và PII, ghép cặp với baseline không compaction. Điều kiện dừng cũ ("baseline không compaction đã giải thích được hai tỷ lệ") vẫn giữ.
- [04](ideas/04-tool-context-budget.md): phải trích ToolForm, AgentGraphBench và TAAG. Phần "tách lỗi tìm không ra tool khỏi lỗi điền sai tham số" nay có TAAG làm trước trên mô hình nhỏ; claim nên dồn vào thiết kế cùng tổng token và so ba chế độ nạp (eager / deferred / top-k), dùng tập tham chiếu đã làm sạch.
- [02](ideas/02-instruction-file-content-ablation.md): ảnh hưởng **vừa**. Phải trích 2611.09802 (nhánh xóa chỉ dẫn), 2611.13709 (tuân thủ theo loại chỉ dẫn), 2610.30571, VbEXDQDQQF và dùng SWE-CC hoặc kiểu đo của nó cho vi phạm. Claim "bỏ từng loại nội dung, có đoạn đệm cùng độ dài, success và vi phạm trong cùng lượt" vẫn chưa thấy. Kết luận "ổn định" của vòng 3 nên được kiểm lại với các bài này.
- [05](ideas/05-vietnamese-context-engineering.md): không thấy bài trùng; phần ngôn ngữ của file vẫn là điểm mới chính của 02+05.
- [03](ideas/03-harness-component-ablation-small-models.md): vẫn hoãn; thêm ba bài H3 vào phần liên quan nếu mở lại.
