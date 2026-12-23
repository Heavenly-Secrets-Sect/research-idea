---
title: "Chủ đề: Tool learning và function calling cho LLM"
type: topic
topic: llm-agents/tool-learning-function-calling
status: active
owner:
date: 2026-12-23
---

# Tool learning và function calling cho LLM

- **Tool learning / tool use:** dạy LLM dùng công cụ bên ngoài (máy tính, search, API, code interpreter, database) để làm việc mà trọng số mô hình không tự làm tốt. **Function calling** là dạng có cấu trúc: mô hình nhận danh sách hàm kèm schema (thường JSON Schema), rồi sinh lời gọi gồm tên hàm và tham số để hệ thống thực thi.
- **Model Context Protocol (MCP):** chuẩn mở để nối LLM với "server" cung cấp tool và dữ liệu. Benchmark 2025–2026 chuyển từ API giả lập sang server MCP thật, nhiều bước, nhiều server.
- **Các trục đánh giá:** chọn đúng tool, điền đúng tham số (thường chấm bằng so khớp AST, tức cây cú pháp của lời gọi), gọi nhiều bước có trạng thái (*stateful*: lời gọi trước đổi trạng thái thế giới mà lời gọi sau phụ thuộc), tương tác với người dùng (do LLM mô phỏng), độ ổn định qua nhiều lần chạy (*pass^k*: đúng cả k lần).
- **Huấn luyện:** SFT trên dữ liệu tổng hợp (ToolBench, APIGen, ToolACE), rồi RL với reward kiểm chứng được (định dạng đúng, lời gọi đúng, kết quả đúng), thường dùng GRPO (Group Relative Policy Optimization).
- **Tool hallucination:** gọi tool không tồn tại, gọi tool sai khi không cần, bịa tham số; ngược lại là *over-refusal* (từ chối dù có tool phù hợp). Liên quan bài toán *when (not) to call*.
- **Đa ngôn ngữ:** người dùng hỏi bằng ngôn ngữ khác tiếng Anh trong khi tool và schema thường bằng tiếng Anh; lỗi điển hình là điền giá trị tham số bằng ngôn ngữ người dùng.

**Phạm vi:** chủ đề này xét **năng lực gọi tool của mô hình**: dữ liệu, huấn luyện, benchmark function calling và MCP, hallucination khi gọi tool, function calling đa ngôn ngữ. Harness, quản lý context và tool output dài trong một agent thuộc [context-harness-engineering](../context-harness-engineering/README.md). Agent thao tác GUI thuộc [gui-computer-agents](../gui-computer-agents/README.md). Tấn công qua mô tả tool hoặc output tool (tool poisoning, indirect injection) thuộc [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md). Agent search và deep research thuộc [deep-research-agents](../../information-retrieval/deep-research-agents/README.md). Nhiều agent phối hợp thuộc [multi-agent-systems](../multi-agent-systems/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs, Semantic Scholar API cho venue). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi theo comment trên arXiv, Semantic Scholar, hoặc trang hội nghị thấy qua tìm kiếm (ghi rõ khi vậy).

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [Toolformer, arXiv 2302.04761](https://arxiv.org/abs/2302.04761) (NeurIPS 2023) | Mô hình tự học (self-supervised, vài minh họa mỗi API) khi nào gọi API, gọi gì, truyền tham số gì; tool gồm máy tính, QA, search, dịch, lịch |
| Nền tảng | [API-Bank, arXiv 2304.08244](https://arxiv.org/abs/2304.08244) (EMNLP 2023) | 73 API chạy được, 314 hội thoại với 753 lời gọi để đánh giá; tập huấn luyện 1,888 hội thoại từ 2,138 API; Lynx hơn Alpaca hơn 26 điểm |
| Nền tảng | [ToolLLM / ToolBench, arXiv 2307.16789](https://arxiv.org/abs/2307.16789) (ICLR 2024) | 16,464 REST API thật từ RapidAPI (49 nhóm), instruction và lời giải do ChatGPT sinh, tìm kiếm cây DFS, evaluator ToolEval |
| Nền tảng | [Gorilla, arXiv 2305.15334](https://arxiv.org/abs/2305.15334) (NeurIPS 2024, theo Semantic Scholar) | LLaMA fine-tune viết lời gọi API hơn GPT-4; kết hợp retriever tài liệu để theo kịp thay đổi API và giảm hallucination; benchmark APIBench |
| Nền tảng | [ToolQA, arXiv 2306.13304](https://arxiv.org/abs/2306.13304) (NeurIPS 2023, theo Semantic Scholar) | QA cần tool thật sự (13 tool), giảm trùng với dữ liệu pretrain để tách tri thức nội tại khỏi việc dùng tool |
| Benchmark function calling | [StableToolBench, arXiv 2403.07714](https://arxiv.org/abs/2403.07714) (ACL 2024 theo Semantic Scholar; chưa rõ main hay Findings) | Virtual API server có cache và API simulator để khắc phục API thật hay đổi trạng thái; metric solvable pass rate và win rate |
| Benchmark function calling | [BFCL, PMLR v267](https://proceedings.mlr.press/v267/patil25a.html) (ICML 2025, theo trang PMLR thấy qua tìm kiếm; không có bản arXiv) | Berkeley Function Calling Leaderboard: từ gọi hàm đơn tới đánh giá agentic nhiều lượt; leaderboard ghi đang ở V4 (theo kết quả tìm kiếm) |
| Tương tác, stateful | [τ-bench, arXiv 2406.12045](https://arxiv.org/abs/2406.12045) (ICLR 2025, theo proceedings ICLR thấy qua tìm kiếm) | Agent nói chuyện với người dùng do LLM mô phỏng, có API và chính sách miền (retail, airline); chấm bằng trạng thái database cuối; gpt-4o thành công dưới 50%, pass^8 dưới 25% ở retail |
| Tương tác, stateful | [τ²-bench, arXiv 2506.07982](https://arxiv.org/abs/2506.07982) (arXiv 2025, chưa thấy venue) | *Dual-control*: cả agent và người dùng đều dùng tool trên môi trường chung (miền Telecom, mô hình hóa Dec-POMDP); hiệu năng giảm mạnh khi chuyển từ không có người dùng sang dual-control |
| Tương tác, stateful | [ToolSandbox, arXiv 2408.04682](https://arxiv.org/abs/2408.04682) (NAACL 2025 Findings, theo ACL Anthology thấy qua tìm kiếm) | Tool có trạng thái, phụ thuộc trạng thái ngầm giữa tool, user simulator on-policy, chấm theo milestone; khó nhất là State Dependency, Canonicalization, Insufficient Information |
| Tương tác, stateful | [AppWorld, arXiv 2407.18901](https://arxiv.org/abs/2407.18901) (ACL 2024) | 9 app, 457 API, khoảng 100 người dùng giả; 750 tác vụ cần sinh code tương tác; GPT-4o giải khoảng 49% tác vụ thường và khoảng 30% tác vụ khó; kiểm tra cả "collateral damage" |
| Dữ liệu tổng hợp | [APIGen, arXiv 2406.18518](https://arxiv.org/abs/2406.18518) (NeurIPS 2024, theo Semantic Scholar) | 3,673 API chạy được, 21 nhóm; kiểm chứng 3 tầng (định dạng, thực thi, ngữ nghĩa); phát hành 60,000 mẫu (xlam-function-calling-60k); mô hình 7B hơn nhiều bản GPT-4 trên BFCL |
| Dữ liệu tổng hợp | [ToolACE, arXiv 2409.00920](https://arxiv.org/abs/2409.00920) (ICLR 2025, theo Semantic Scholar) | Kho 26,507 API tự tiến hóa, hội thoại sinh bởi nhiều agent, kiểm chứng hai lớp (luật và mô hình); mô hình 8B ngang GPT-4 mới nhất trên BFCL |
| MCP | [MCP-Bench, arXiv 2508.20453](https://arxiv.org/abs/2508.20453) (arXiv 2025, chưa thấy venue) | 28 server MCP thật, 250 tool; tác vụ mơ hồ không nêu tên tool, cần lập kế hoạch nhiều bước và phối hợp liên miền; 20 LLM vẫn gặp khó |
| MCP | [MCP-Universe, arXiv 2508.14704](https://arxiv.org/abs/2508.14704) (arXiv 2025, chưa thấy venue) | 6 miền, 11 server MCP thật, evaluator dựa trên thực thi; GPT-5 43.72%, Grok-4 33.33%, Claude-4.0-Sonnet 29.44% |
| MCP | [MCPMark, arXiv 2509.24002](https://arxiv.org/abs/2509.24002) (ICLR 2026, theo trang ICLR thấy qua tìm kiếm) | 127 tác vụ CRUD có trạng thái đầu và script kiểm chứng; gpt-5-medium 52.56% pass@1, 33.86% pass^4; trung bình 16.2 lượt và 17.4 lời gọi mỗi tác vụ |
| MCP | [MCP-Atlas, arXiv 2602.00933](https://arxiv.org/abs/2602.00933) (arXiv 2026, chưa thấy venue) | 1,000 tác vụ, 36 server MCP thật, 220 tool, có tool gây nhiễu; chấm theo claim; pass rate tới 82.2% ở ngưỡng claim coverage 0.75; taxonomy chẩn đoán 11 nhóm |
| RL cho tool use | [ToolRL, arXiv 2504.13958](https://arxiv.org/abs/2504.13958) (NeurIPS 2025, theo trang NeurIPS thấy qua tìm kiếm) | Khảo sát thiết kế reward (loại, thang, độ mịn, động học) cho chọn và dùng tool với GRPO; hơn base 17% và hơn SFT 15% |
| RL cho tool use | [ReTool, arXiv 2504.11536](https://arxiv.org/abs/2504.11536) (ICLR 2026, theo proceedings ICLR thấy qua tìm kiếm) | Xen thực thi code vào suy luận dài; cold-start SFT rồi RL theo kết quả; mô hình 32B đạt 67% AIME (theo abstract) |
| RL cho tool use | [Nemotron-Research-Tool-N1, arXiv 2505.00024](https://arxiv.org/abs/2505.00024) (arXiv 2025, chưa thấy venue) | Reward nhị phân chỉ xét định dạng và tính đúng của lời gọi; Tool-N1-7B/14B hơn GPT-4o; với 5,518 trace, SFT-rồi-RL không nhất thiết hơn RL thuần |
| RL cho tool use | [PROVE, arXiv 2606.03892](https://arxiv.org/abs/2606.03892) (arXiv 2026, chưa thấy venue) | 20 server MCP có trạng thái, 343 tool để RL thực thi trực tiếp; dữ liệu sinh từ trạng thái server thật; reward nhiều thành phần có phạt dài dòng; GRPO trên Qwen3-4B/8B, Qwen2.5-7B, Granite-4.1-8B, tăng tới +10.2 (BFCL Multi-Turn), +6.8 (τ²-bench) |
| Hallucination, khi nào gọi | [ToolBeHonest, arXiv 2406.20015](https://arxiv.org/abs/2406.20015) (EMNLP 2024, theo Semantic Scholar) | 700 mẫu, 3 kịch bản (thiếu tool cần, tool tiềm năng, tool hạn chế chức năng); Gemini-1.5-Pro 45.3, GPT-4o 37.0 trên thang 100; lỗi chính ở đánh giá khả năng giải |
| Hallucination, khi nào gọi | [When2Call, arXiv 2504.18851](https://arxiv.org/abs/2504.18851) (NAACL 2025) | Đánh giá quyết định gọi tool, hỏi lại, hay thừa nhận không làm được; preference optimization cải thiện nhiều hơn fine-tune thường |
| Hallucination, khi nào gọi | [The Reasoning Trap, arXiv 2510.22977](https://arxiv.org/abs/2510.22977) (ACL 2026 Main) | SimpleToolHalluBench (không có tool, chỉ có tool gây nhiễu). Tăng reasoning bằng RL làm tool hallucination tăng tỷ lệ với hiệu năng, kể cả khi RL trên toán; giảm hallucination bằng prompt hoặc DPO đều làm giảm utility |
| Hallucination, khi nào gọi | [A List a Model May Read Is Not a Lookup, arXiv 2612.15508](https://arxiv.org/abs/2612.15508) (arXiv 2026, chưa thấy venue) | Đưa đủ registry 41 tool vào context xóa gần hết từ chối sai (71% → 0%) nhưng không giảm bịa tool không tồn tại (43% → 54%, p = 0.14); SFT, DPO chỉ học mẹo bề mặt; một retrieval gate không cần huấn luyện chặn được mọi probe |
| Hallucination, khi nào gọi | [AgentAbstain, arXiv 2607.10059](https://arxiv.org/abs/2607.10059) (arXiv 2026, chưa thấy venue) | 263 cặp tác vụ nên làm / nên dừng trong 42 sandbox, 8 kịch bản abstention; 17 LLM, 4 harness; tốt nhất (Gemini 3.1 Pro) chỉ 59.5% paired accuracy |
| Đa ngôn ngữ | [MASSIVE-Agents](https://aclanthology.org/2025.findings-emnlp.1099) (EMNLP 2025 Findings, theo ACL Anthology thấy qua tìm kiếm; chưa thấy bản arXiv) | MASSIVE chuyển sang định dạng BFCL, 52 ngôn ngữ, 47,020 mẫu, 55 hàm; 21 mô hình; theo kết quả tìm kiếm: AST accuracy từ 57.37% (tiếng Anh) xuống 6.81% (Amharic). Chưa đọc trang nên chưa kiểm tra số tiếng Việt |
| Đa ngôn ngữ | [MLCL, arXiv 2601.05366](https://arxiv.org/abs/2601.05366) (ACL 2026) | BFCL mở rộng sang Trung, Hindi, Igbo. Nhiều lỗi xảy ra dù hiểu đúng ý và chọn đúng tool; lỗi chính là *parameter value language mismatch* (điền giá trị bằng ngôn ngữ người dùng); chiến lược inference giảm lỗi nhưng không về được mức tiếng Anh |

28 dòng; 20 dòng có venue (13 xác minh qua comment arXiv hoặc Semantic Scholar, 7 qua trang hội nghị hoặc ACL Anthology thấy trong kết quả tìm kiếm), 8 dòng là preprint 2025–2026. Bài liên quan, đã xác minh ID nhưng không đưa vào bảng: T-Eval 2312.14033 (ACL 2024), Hammer 2410.04587, ToRL 2503.23383, Ticket-Bench 2509.14477 (6 ngôn ngữ châu Âu), Arabic Prompts with English Tools 2601.05101 (workshop IEEE BigData 2025), TUCAN 2506.23394 (tiếng Bulgaria), ITC 2603.05515 (40 quốc gia).

**Tài nguyên tiếng Việt (không phải bài báo):** [Multilingual-BFCL](https://huggingface.co/datasets/qualgo-technologies/Multilingual-BFCL) trên Hugging Face (gated, cần đồng ý chia sẻ thông tin) mô tả BFCL-VN và BFCL-TH, mỗi bộ 3,641 mẫu non-multi-turn, có metric tool-refusal và hallucination; chưa thấy paper kèm theo. Ngoài ra có dữ liệu xLAM dịch sang tiếng Việt (5CD-AI) và mô hình vi-gemma-2-2b-function-calling. Tất cả chỉ thấy qua kết quả tìm kiếm, chưa mở trang.

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **MLCL, arXiv 2601.05366 (ACL 2026).** Benchmark chẩn đoán, có taxonomy lỗi đa ngôn ngữ, xây trên BFCL nên dễ mở rộng sang tiếng Việt. Nền cho TOOL1 và TOOL4.
2. **The Reasoning Trap, arXiv 2510.22977 (ACL 2026 Main).** Kết quả rõ (RL làm tăng tool hallucination), benchmark nhỏ, rẻ. Nền cho TOOL2 và TOOL3.
3. **ToolRL, arXiv 2504.13958 (NeurIPS 2025).** Có code, khảo sát reward có hệ thống, chạy được ở mô hình nhỏ. Khung huấn luyện cho TOOL3 và TOOL4.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra: OpenReview API (`/notes/search`, venue `ICLR.cc/2027/Conference/Submission` và ARR 2026 October/August cho bài API trả về công khai), truy vấn đánh số ở mục C của [gaps.md](gaps.md). Chỉ đọc abstract. Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ẩn danh nên không ghi tác giả. Con số lấy từ abstract trên OpenReview.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Đa ngôn ngữ, nhiều lượt | [BhashaBench-Agentic](https://openreview.net/forum?id=f0B8S74VxC) | ICLR 2027 submission, đang review | 4.258 episode, 82 kịch bản, 17 tool, 19 ngôn ngữ (Ấn Độ, có romanized và trộn Hindi–Anh). Một gold trace dùng chung cho mọi ngôn ngữ; chấm 4 tín hiệu nhân với nhau (thực thi, quy trình, khớp lệnh gọi, policy); scorer được kiểm bằng khoảng 55.000 ca mutation. Phát hiện kiểu lỗi "nói sẽ gọi tool rồi trả lời như đã gọi" kèm trích dẫn bịa |
| Đa ngôn ngữ, agent nói chung | [BabelArena](https://openreview.net/forum?id=FfSqC4oxYz) | ICLR 2027 submission, đang review | Dịch có giữ cấu trúc 4 họ benchmark agent sang 23 ngôn ngữ (abstract không liệt kê), 16.146 mẫu. Ngôn ngữ ít tài nguyên có nhiều lỗi tool-use và control-flow hơn, tốn tới khoảng 2 lần input token, đầu ra có cấu trúc chuyển sang tiếng Anh |
| Đa ngôn ngữ, mobile API | [PolyAgent](https://openreview.net/forum?id=r36NHd1ouP) | ICLR 2027 submission, đang review | Hơn 5.400 truy vấn, 6 ngôn ngữ (không liệt kê), 47 API mobile, chạy trên ToolSandbox có kiểm trạng thái; Qwen giảm mạnh ở vài ngôn ngữ, Gemma ổn định hơn |
| Tool hallucination, RL | [ToolHallu](https://openreview.net/forum?id=qcx4q4RksZ) | ICLR 2027 submission, đang review | Phân rã hallucination khi gọi tool thành các loại lỗi, reward riêng cho từng loại, curriculum từ chọn tool sang lỗi mức tham số. Abstract không ghi số |
| Act / abstain theo cặp | [HERA: Harness–Environment Co-Evolution for Agentic Abstention](https://openreview.net/forum?id=aqyvExE4ST) | ICLR 2027 submission, đang review | Đột biến môi trường để biến tác vụ giải được thành cặp "phải dừng" có kiểm chứng, rồi đồng tiến hóa harness. Abstention 61.7% → 83.3%; harness chuyển sang 19 LLM khác, +15.3 điểm trung bình |
| Act / không act theo quyền | [Learning Authorization for Tool Use](https://openreview.net/forum?id=3ovC6hHof7) | ICLR 2027 submission, đang review | Cặp preference giữ nguyên thao tác, chỉ đổi ai yêu cầu và đã xác nhận chưa; DPO. Trên AgentDojo có kiểm soát, cả 3 lượt Qwen khôi phục đủ 64 hành động hợp lệ, không có thay đổi trạng thái trái phép |
| Abstention, phương pháp | [Strong yet Controllable Abstention without Learning to Abstain (TAPS)](https://openreview.net/forum?id=fyg41v8ETo) | ICLR 2027 submission, đang review | So abstention training với chọn lọc sau huấn luyện ở cùng coverage: lợi thế chủ yếu do trả lời giỏi hơn. TAPS thấp hơn 1.5–9.4 điểm risk (QA factual, không phải tool) |
| Giao diện tool | [ToolForm](https://openreview.net/forum?id=9GjP6MYQ0Q); [MICA: MCP vs CLI](https://openreview.net/forum?id=9HvVpKFITW) | ICLR 2027 submission, đang review | ToolForm: 100 mô hình mở, 129 định dạng schema; hiện schema tham số +57.09%, từ 1 lên 256 tool −41.15%. MICA: cùng năng lực, MCP và CLI cho hành vi khác ở 94.3% trong 2.004 episode; DART +9.0 điểm |
| Chọn tool trong MCP | [What Drives LLM Tool Selection in MCP?](https://openreview.net/forum?id=XwILZacNxz) | ICLR 2027 submission, đang review | Metadata của 367.174 tool MCP; đổi schema tham số làm lệch lựa chọn mạnh và nhất quán nhất, hơn đổi tên hay mô tả |
| Quy ước tham số theo ngôn ngữ | [From Language to Action in Arabic: Reliable Structured Tool Calling via Data-Centric Fine-Tuning](https://openreview.net/forum?id=I69RgakWvr) | ARR Oct 2026 submission (công khai trên OpenReview), đang review | Corpus tiếng Ả Rập đã sửa, 50.751 mẫu, 5 nhóm phương ngữ. Mô hình 270M fine-tune: 55.5% khớp chặt (Gemini-2.5-Pro 25.2%), từ chối đúng 521/522 truy vấn âm; 7B đạt 60.6%. Phần lớn lợi thế đến từ khớp quy ước riêng của corpus |
| Nói thành hành động | [Risk-Aware Spoken Function Calling (RASFC)](https://openreview.net/forum?id=myozwke6Qj) | ICLR 2027 submission, đang review | Lệnh thoại có bất định ASR: thực thi, hỏi lại một câu, hay dừng; 6.000 quan sát audio/ASR |

## Liên hệ với chủ đề khác
- [context-harness-engineering](../context-harness-engineering/README.md): số lượng tool và mô tả tool trong context ảnh hưởng chọn tool; 2612.15508 cho thấy đưa registry vào context không đủ.
- [multi-agent-systems](../multi-agent-systems/README.md): 2512.08296 thấy tác vụ nặng tool chịu overhead khi chia nhiều agent.
- [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md): output tool và mô tả tool MCP là kênh injection.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): GRPO và reward kiểm chứng được; Reasoning Trap cho thấy RL reasoning làm tăng tool hallucination.
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): tool hallucination là dạng hallucination về hành động.
- [terminal-task-synthesis](../terminal-task-synthesis/README.md): sinh tác vụ và môi trường có kiểm chứng, giống PROVE và APIGen.
- [gui-computer-agents](../gui-computer-agents/README.md): ranh giới giữa gọi API/MCP và thao tác giao diện.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): function calling tiếng Việt, tham số ngày tháng, địa chỉ, tiền tệ (TOOL1, TOOL4).
