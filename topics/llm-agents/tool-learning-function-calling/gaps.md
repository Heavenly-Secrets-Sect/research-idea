---
title: Gap của tool learning và function calling cho LLM
type: gap-analysis
topic: llm-agents/tool-learning-function-calling
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: tool learning và function calling cho LLM

**Phạm vi đã tra (2026-12-23):** 13 lần web search: (1) "multilingual function calling benchmark low-resource languages tool use 2025 2026 arXiv", (2) "Vietnamese function calling tool use benchmark LLM", (3) "tool hallucination LLM agents benchmark 2026 arXiv unavailable tools refusal", (4) "MCP benchmark Model Context Protocol tool use LLM agents arXiv MCP-Bench MCP-Universe MCPMark venue", (5) "Berkeley Function Calling Leaderboard BFCL ICML 2025 paper openreview", (6) "τ-bench ICLR 2025 openreview", (7) "MASSIVE-Agents benchmark function calling 52 languages", (8) "ToolSandbox Findings NAACL 2025 aclanthology", (9) "MCPMark ICLR 2026", (10) "ReTool ... ICLR 2026", (11) "ToolRL ... NeurIPS 2025", (12) "reinforcement learning tool calling reward abstention penalize hallucinated tool calls GRPO 2026", và (13) "multilingual tool hallucination non-English queries fabricate tools function calling benchmark". Kiểm tra ID, tên, comment venue của mọi bài arXiv trong README qua arXiv API hoặc trang abs; venue đối chiếu qua Semantic Scholar Graph API. DBLP chặn truy cập tự động. Chỉ đọc abstract, chưa đọc toàn văn. Thấy trong kết quả tìm kiếm nhưng chưa mở trang: Agent-Trident (EMNLP 2026 Findings), ToolRLA 2603.01620, ReAgent 2612.02795, MCP-AgentBench 2509.09734, MCPAgentBench 2512.24565, BabelArena 2609.23490, GAIA-v2-LILT 2604.24929, dataset card Multilingual-BFCL. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Dạy LLM gọi API, dữ liệu tool lớn | Đã lấp | Toolformer 2302.04761, ToolLLM 2307.16789, Gorilla 2305.15334, APIGen 2406.18518, ToolACE 2409.00920 |
| Benchmark function calling một lượt và ổn định | Đã lấp | API-Bank 2304.08244, StableToolBench 2403.07714, BFCL (ICML 2025) |
| Tương tác nhiều lượt, có trạng thái, có người dùng | Đã lấp (tiếng Anh) | τ-bench 2406.12045, τ²-bench 2506.07982, ToolSandbox 2408.04682, AppWorld 2407.18901 |
| Benchmark trên server MCP thật | Đã lấp, đang đông | MCP-Bench 2508.20453, MCP-Universe 2508.14704, MCPMark 2509.24002, MCP-Atlas 2602.00933 |
| RL với reward kiểm chứng cho tool use | Đã lấp | ToolRL 2504.13958, ReTool 2504.11536, Tool-N1 2505.00024, PROVE 2606.03892 |
| Tool hallucination và khi nào không gọi | Đã có | ToolBeHonest 2406.20015, When2Call 2504.18851, Reasoning Trap 2510.22977, 2612.15508, AgentAbstain 2607.10059 |
| Reward abstention trong RL tool | Lấp một phần | Theo kết quả tìm kiếm (12), PROVE 2606.03892 có reward cho mẫu không nên gọi tool (R = 1 nếu không gọi); abstract không nhắc, cần đọc toàn văn |
| Function calling đa ngôn ngữ | Lấp một phần | MASSIVE-Agents (52 ngôn ngữ, một lượt), MLCL 2601.05366 (Trung, Hindi, Igbo), Ticket-Bench 2509.14477, ITC 2603.05515, Arabic 2601.05101 |
| Function calling tiếng Việt | Lấp một phần, chưa có paper | Multilingual-BFCL trên Hugging Face (BFCL-VN, 3,641 mẫu non-multi-turn, có metric refusal và hallucination; theo kết quả tìm kiếm (2), (13)); dữ liệu xLAM dịch máy |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **TOOL1** | **Benchmark tool calling nhiều lượt, có trạng thái, bản địa hóa cho tiếng Việt.** Kiểu τ-bench hoặc ToolSandbox nhưng thực thể Việt (địa chỉ phường/xã sau sáp nhập, số điện thoại, VND, ngày âm lịch), người dùng mô phỏng nói tiếng Việt có hoặc không dấu, chấm bằng trạng thái database. Có bản tiếng Anh căn chỉnh để tách ảnh hưởng ngôn ngữ | BFCL-VN (Multilingual-BFCL) là dữ liệu một lượt, không có người dùng mô phỏng, chưa thấy paper. MASSIVE-Agents chỉ một lượt. Ticket-Bench làm bản địa hóa cho 6 ngôn ngữ châu Âu. Chưa thấy benchmark stateful nhiều lượt cho tiếng Việt trong các nguồn đã tra (2026-12-23, truy vấn (1), (2), (13)) | chưa viết |
| **TOOL2** | **Tool hallucination có tăng khi người dùng hỏi bằng tiếng Việt không.** Dịch và bản địa hóa SimpleToolHalluBench (không có tool, chỉ có tool gây nhiễu) và probe tool giả của 2612.15508; đo bịa tool, over-refusal theo ngôn ngữ và theo chế độ reasoning bật/tắt | Reasoning Trap và 2612.15508 chỉ tiếng Anh. MLCL đo lỗi tham số, không đo bịa tool. Multilingual-BFCL có metric hallucination cho tiếng Việt nhưng theo kiểu BFCL (irrelevance), chưa thấy phân tích tương tác giữa reasoning và ngôn ngữ. Dựa trên search 2026-12-23, truy vấn (3), (13); cần đọc dataset card Multilingual-BFCL trước khi kết luận | chưa viết |
| **TOOL3** | **Reward GRPO dùng cặp tác vụ nên làm / nên dừng để phá đánh đổi reliability–capability.** Huấn luyện mô hình 1.5–4B với reward ToolRL cộng các cặp kiểu AgentAbstain (cùng instruction, đổi tool hoặc trạng thái để thành nên dừng). Đo đồng thời BFCL, When2Call, SimpleToolHalluBench | Reasoning Trap báo giảm hallucination bằng prompt hoặc DPO đều làm giảm utility. PROVE có reward abstention (theo kết quả tìm kiếm) nhưng từ abstract không thấy đo tool hallucination. Chưa thấy bài dùng cặp tác vụ đối xứng làm tín hiệu RL trong các nguồn đã tra (2026-12-23, truy vấn (12)). Novelty phụ thuộc vào ToolRLA 2603.01620 và Agent-Trident, chưa mở | chưa viết |
| **TOOL4** | **Sửa parameter value language mismatch bằng huấn luyện rẻ.** MLCL thấy chiến lược inference không về được mức tiếng Anh. Thử LoRA SFT hoặc GRPO với reward chuẩn hóa tham số (giá trị phải đúng quy ước ngôn ngữ-bất biến: ISO date, mã thành phố, tên tiếng Anh của enum) trên tiếng Việt và 3 ngôn ngữ của MLCL | MLCL chỉ thử chiến lược inference-time. TUCAN 2506.23394 fine-tune cho tiếng Bulgaria nhưng từ abstract không nhắm vào lỗi này. Chưa thấy phương pháp huấn luyện nhắm thẳng parameter value language mismatch trong các nguồn đã tra (2026-12-23, truy vấn (1), (13)) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| TOOL4 Sửa lỗi ngôn ngữ của tham số | Trung bình–cao | Thấp: LoRA trên mô hình 1.5–8B, dữ liệu tổng hợp từ BFCL dịch; 1 GPU 24–48 GB | **Làm trước.** Bám code MLCL, kết quả đo được ngay; ra bài nhanh |
| TOOL1 Benchmark stateful tiếng Việt | Cao | Trung bình: dựng môi trường và cơ sở dữ liệu giả, sinh tác vụ bằng LLM rồi người sửa (vài trăm tác vụ); đánh giá chỉ cần inference | **Hướng chính.** Dùng lại cho TOOL2 và TOOL4; có thể gộp phần đơn lượt với BFCL-VN nếu truy cập được |
| TOOL2 Hallucination theo ngôn ngữ | Trung bình | Thấp: dịch benchmark nhỏ, chỉ inference | Thí nghiệm phụ của TOOL1; kiểm tra Multilingual-BFCL trước để tránh trùng |
| TOOL3 Reward cặp act/abstain | Trung bình (nhánh đông) | Trung bình–cao: GRPO nhiều rollout, cần môi trường sandbox | Hoãn đến khi đọc PROVE, ToolRLA, Agent-Trident; nối với reasoning-rl-verifiable-rewards |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn, chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (ICLR 2027 submissions):
1. `function calling`
2. `tool hallucination`
3. `tool use reinforcement learning`
4. `multilingual function calling`
5. `multi-turn tool use benchmark user simulator`
6. `MCP benchmark`
7. `abstention tool calling`
8. `tool calling parameter errors`
9. `tool description context budget`, `tool retrieval many tools MCP` (chạy cho context-harness-engineering, kết quả dùng chung)
10. `Vietnamese function calling`, `tool calling low-resource language`
11. ARR Oct 2026 và ARR Aug 2026 (venue `aclweb.org/ACL/ARR/2026/October/Submission`, `.../August/Submission`, chỉ bài API trả về công khai): `agent memory`, `multi-agent`, `function calling tool`, `GUI agent`, `deep research search agent`, `context compaction`, `Vietnamese`

arXiv API trả lỗi 429 suốt phiên tra, nên chưa quét preprint arXiv 2026-10 → 2026-12. Truy vấn 10 và truy vấn `Vietnamese` trên ARR không ra bài nào về tool calling tiếng Việt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **TOOL1** Benchmark tool calling nhiều lượt, có trạng thái, bản địa hóa tiếng Việt | **Bị đe dọa một phần** (phụ thuộc danh sách ngôn ngữ) | [BhashaBench-Agentic](https://openreview.net/forum?id=f0B8S74VxC); [BabelArena](https://openreview.net/forum?id=FfSqC4oxYz); [PolyAgent](https://openreview.net/forum?id=r36NHd1ouP) | Thiết kế của TOOL1 (nhiều lượt, bản địa hóa văn hóa, kiểm trạng thái, gold trace chung giữa ngôn ngữ) nay đã có cho 19 ngôn ngữ Ấn Độ (BhashaBench), có bản cho lệnh thoại tiếng Hàn ([KoSTA-Bench](https://openreview.net/forum?id=7EbKwUlDlk), ARR Oct 2026) và cho 6 ngôn ngữ trên ToolSandbox (PolyAgent). BabelArena dịch benchmark agent sang 23 ngôn ngữ. **Abstract của BabelArena và PolyAgent không liệt kê ngôn ngữ; nếu có tiếng Việt thì TOOL1 chuyển thành "có thể đã bị lấp" ở phần dịch**. Phần bản địa hóa thực thể Việt (phường/xã sau sáp nhập, VND, âm lịch, không dấu) vẫn chưa thấy. Nên lấy BhashaBench làm khuôn |
| **TOOL2** Tool hallucination có tăng khi hỏi bằng tiếng Việt | **Vẫn mở** | [ToolHallu](https://openreview.net/forum?id=qcx4q4RksZ); [BhashaBench-Agentic](https://openreview.net/forum?id=f0B8S74VxC) | ToolHallu không nói tới ngôn ngữ. BhashaBench ghi nhận một kiểu bịa (tuyên bố gọi tool rồi trả lời như đã gọi) trong bối cảnh đa ngôn ngữ nhưng là case study 2 mô hình, không phải phân tích theo ngôn ngữ × chế độ reasoning. Kiểu lỗi này nên đưa vào taxonomy của TOOL2 |
| **TOOL3** Reward GRPO dùng cặp nên làm / nên dừng | **Bị đe dọa một phần** | [HERA](https://openreview.net/forum?id=aqyvExE4ST); [Learning Authorization for Tool Use](https://openreview.net/forum?id=3ovC6hHof7); [ToolHallu](https://openreview.net/forum?id=qcx4q4RksZ) | Cặp đối xứng "giải được / phải dừng" tạo bằng đột biến môi trường đã có (HERA), nhưng dùng để tiến hóa harness, không để RL. Cặp "cùng thao tác, khác quyền" đã dùng cho DPO (Learning Authorization). ToolHallu dùng reward theo loại lỗi trong RL. **Còn lại:** GRPO trên chính các cặp kiểu HERA, đo đồng thời BFCL, When2Call và hallucination; phải so với TAPS (chọn lọc sau huấn luyện) làm baseline |
| **TOOL4** Sửa parameter value language mismatch bằng huấn luyện rẻ | **Bị đe dọa một phần** | [From Language to Action in Arabic](https://openreview.net/forum?id=I69RgakWvr) (ARR Oct 2026) | Bài ARR này fine-tune mô hình 270M (và 7B) trên corpus function calling tiếng Ả Rập đã sửa (50.751 mẫu, 5 nhóm phương ngữ) để khớp **quy ước tham số** của corpus: 55.5% khớp chặt so với 25.2% của Gemini-2.5-Pro; tự nhận phần lớn lợi thế là do khớp quy ước riêng của corpus, và tổng quát hóa kém khi registry lớn hơn. Tức hướng "huấn luyện rẻ để sửa lỗi quy ước tham số theo ngôn ngữ" đã có cho tiếng Ả Rập. **Còn lại:** tiếng Việt, và mục tiêu là quy ước ngôn ngữ-bất biến (ISO date, mã chuẩn) thay vì quy ước của một corpus; nên đo tổng quát hóa sang registry và benchmark khác ngay từ đầu. BabelArena báo đầu ra có cấu trúc chuyển sang tiếng Anh ở ngôn ngữ ít tài nguyên (chiều ngược lại), nên đo cả hai chiều |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **TOOL5** | **Ngôn ngữ của mô tả và schema tool.** ToolForm và bài MCP metadata cho thấy định dạng và schema tham số đổi mạnh việc chọn và gọi tool, nhưng đều giữ mô tả tiếng Anh. Với người dùng Việt, nên viết mô tả tool, tên tham số, giá trị enum bằng tiếng Anh, tiếng Việt hay song ngữ? Thiết kế giai thừa ngôn ngữ mô tả × ngôn ngữ người dùng, đo chọn tool, độ đúng tham số và lỗi TOOL4 | [9GjP6MYQ0Q](https://openreview.net/forum?id=9GjP6MYQ0Q), [XwILZacNxz](https://openreview.net/forum?id=XwILZacNxz) (abstract, truy vấn 9, tra 2026-12-23) | Rẻ, chỉ inference; nối với H2+H5 của context-harness-engineering (ngôn ngữ của file hướng dẫn) |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
