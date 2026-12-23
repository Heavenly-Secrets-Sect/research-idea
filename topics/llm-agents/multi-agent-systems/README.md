---
title: "Chủ đề: Hệ đa agent dựa trên LLM"
type: topic
topic: llm-agents/multi-agent-systems
status: active
owner:
date: 2026-12-23
---

# Hệ đa agent dựa trên LLM

- **Multi-agent system (MAS, hệ đa agent):** nhiều instance LLM, mỗi cái có vai trò, prompt hoặc tool riêng, trao đổi với nhau bằng ngôn ngữ tự nhiên (hoặc code) để giải một tác vụ. Khác với *single-agent system* (SAS), nơi một LLM tự lập kế hoạch, gọi tool và sửa lỗi trong một luồng hội thoại.
- **Các dạng chính:** *role-play* (agent đóng vai người dùng và trợ lý, như CAMEL), *SOP/pipeline* (quy trình chuẩn kiểu công ty phần mềm: PM, kiến trúc sư, lập trình viên, tester, như MetaGPT, ChatDev), *conversation framework* (khung lập trình hội thoại giữa các agent, như AutoGen), *multi-agent debate* (MAD, nhiều agent tranh luận qua nhiều vòng rồi hội tụ hoặc có judge phân xử).
- **Topology (cấu trúc liên lạc):** đồ thị ai gửi tin cho ai. Hướng *topology optimization* tự học hoặc tự tìm đồ thị này (GPTSwarm, G-Designer, AgentPrune), hoặc tự sinh cả workflow (*automated agentic design*: ADAS, AFlow, MaAS).
- **Câu hỏi then chốt hiện nay:** MAS có thật sự hơn một single agent mạnh khi **cân bằng compute** (cùng số token suy luận, cùng tool) không. Nhiều bài 2025–2026 cho thấy phần lớn lợi ích đến từ việc tốn thêm compute hoặc từ majority voting chứ không từ việc trao đổi.
- **Failure taxonomy và attribution:** phân loại kiểu lỗi của MAS (MAST) và xác định agent nào, bước nào gây lỗi (*failure attribution*, Who&When).
- **An toàn MAS:** lỗi hoặc nội dung độc lan qua các agent (infectious jailbreak, error cascade), agent thông đồng (*collusion*), agent Byzantine (cố tình sai).

**Phạm vi:** chủ đề này xét **tương tác giữa nhiều agent LLM**: thiết kế, tối ưu topology, đánh giá MAS so với SAS, lỗi và an toàn đặc thù của tương tác nhiều agent. Harness và quản lý context của **một** agent thuộc [context-harness-engineering](../context-harness-engineering/README.md). Prompt injection từ dữ liệu ngoài vào agent thuộc [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md); ở đây chỉ giữ phần lan truyền **giữa các agent** (agent-to-agent). Việc gọi tool của từng agent thuộc [tool-learning-function-calling](../tool-learning-function-calling/README.md). Debate dùng làm LLM judge chỉ nhắc ở đây, đánh giá bias judge thuộc [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs, Semantic Scholar API cho venue). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi theo comment trên arXiv hoặc trường venue của Semantic Scholar; năm hội nghị suy ra từ thời điểm hội nghị. Chỗ nào chỉ thấy trong kết quả tìm kiếm thì ghi rõ.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Framework | [CAMEL, arXiv 2303.17760](https://arxiv.org/abs/2303.17760) (NeurIPS 2023) | Role-playing với *inception prompting* để hai agent tự hợp tác mà ít cần người; dùng để sinh dữ liệu hội thoại và nghiên cứu hành vi "xã hội agent" |
| Framework | [AutoGen, arXiv 2308.08155](https://arxiv.org/abs/2308.08155) (COLM 2024) | Framework mã nguồn mở để lập trình hội thoại giữa nhiều agent (LLM, người, tool); minh họa ở toán, code, QA, vận trù học |
| Framework | [MetaGPT, arXiv 2308.00352](https://arxiv.org/abs/2308.00352) (ICLR 2024) | Mã hóa Standardized Operating Procedures (SOP) vào chuỗi prompt, phân vai kiểu dây chuyền để giảm "cascading hallucination" khi nối LLM ngây thơ |
| Framework | [ChatDev, arXiv 2307.07924](https://arxiv.org/abs/2307.07924) (ACL 2024) | Agent chuyên trách cho thiết kế, code, test, giao tiếp qua *chat chain* và *communicative dehallucination* |
| Debate | [Du et al., arXiv 2305.14325](https://arxiv.org/abs/2305.14325) (ICML 2024) | Nhiều instance đề xuất và tranh luận qua nhiều vòng; tăng suy luận toán, chiến lược và giảm hallucination; áp dụng được cho mô hình black-box |
| Debate | [MAD, arXiv 2305.19118](https://arxiv.org/abs/2305.19118) (EMNLP 2024) | Chỉ ra *Degeneration-of-Thought* ở self-reflection; đề xuất debate "tit for tat" có judge để khuyến khích suy nghĩ phân kỳ |
| Debate | [Khan et al., arXiv 2402.06782](https://arxiv.org/abs/2402.06782) (ICML 2024) | Debate giữa hai expert giúp mô hình yếu và người chọn đúng: 76% và 88% (baseline 48% và 60%); tối ưu tính thuyết phục còn giúp thêm |
| Debate có đáng không | [Debate or Vote, arXiv 2508.17536](https://arxiv.org/abs/2508.17536) (NeurIPS 2025 Spotlight) | Trên 7 benchmark, majority voting giải thích phần lớn lợi ích của MAD; chứng minh debate tạo martingale trên niềm tin nên tự nó không tăng kỳ vọng độ đúng |
| Debate có đáng không | [More Agents Is All You Need, arXiv 2402.05120](https://arxiv.org/abs/2402.05120) (TMLR 2024) | Chỉ sampling-and-voting (Agent Forest) đã cho hiệu năng tăng theo số agent; mức tăng tương quan với độ khó tác vụ |
| MAS vs SAS | [Towards a Science of Scaling Agent Systems, arXiv 2512.08296](https://arxiv.org/abs/2512.08296) (arXiv 2025, chưa thấy venue) | 260 cấu hình, 6 benchmark, 5 kiến trúc, 3 họ LLM, cân bằng tool, prompt, compute. Thay đổi so với SAS từ +80.8% (tài chính phân rã được) đến −70.0% (lập kế hoạch tuần tự); coordination lợi giảm dần khi SAS đã mạnh; tác vụ nặng tool chịu overhead |
| MAS vs SAS | [Single-agent ... Equal Thinking Token Budgets, arXiv 2604.02460](https://arxiv.org/abs/2604.02460) (arXiv 2026, chưa thấy venue) | Lập luận theo Data Processing Inequality; khi giữ cố định token suy luận, SAS bằng hoặc hơn MAS ở multi-hop reasoning (Qwen3, R1-Distill-Llama, Gemini 2.5); phát hiện artifact trong kiểm soát budget qua API |
| MAS vs SAS | [Do More Agents Help?, arXiv 2606.05670](https://arxiv.org/abs/2606.05670) (arXiv 2026, chưa thấy venue) | BenchAgent: 6 workflow MAS so với một SAS chung, 10 benchmark, GPT-4.1. Chỉ EvoAgent hơn (79.70% vs 76.65%). Abstract v2 ghi 5 MAS còn lại kém 1.71–8.76 điểm; kết quả tìm kiếm (có lẽ từ v1) ghi 2.56–11.29 điểm. ChatEval tốn 4.34 lần token |
| MAS vs SAS | [The Illusion of Multi-Agent Advantage, arXiv 2606.13003](https://arxiv.org/abs/2606.13003) (arXiv 2026, chưa thấy venue) | MAS tự sinh luôn kém CoT-SC dù đắt tới 10 lần, kể cả trên BrowseComp-Plus; MAS do chuyên gia thiết kế thắng trên dữ liệu tổng hợp có cấu trúc phân rã; chỉ ra "architectural bloat" |
| Failure | [MAST, arXiv 2503.13657](https://arxiv.org/abs/2503.13657) (NeurIPS 2025, theo Semantic Scholar) | 1600+ trace từ 7 framework; taxonomy 14 failure mode trong 3 nhóm (thiết kế hệ thống, lệch giữa agent, kiểm chứng tác vụ), kappa 0.88; có LLM-as-a-judge để gán nhãn |
| Failure | [Who&When, arXiv 2505.00212](https://arxiv.org/abs/2505.00212) (ICML 2025, theo Semantic Scholar) | Bài toán *failure attribution*: log lỗi từ 127 MAS. Phương pháp tốt nhất đúng 53.5% ở mức agent nhưng chỉ 14.2% ở mức bước; o1 và R1 cũng chưa dùng được |
| Failure | [Hierarchical failure attribution, arXiv 2602.23701](https://arxiv.org/abs/2602.23701) (IEEE TSE, theo comment arXiv "Accepted") | Chuyển log phẳng thành đồ thị phụ thuộc để quy lỗi. Kết quả tìm kiếm trích 29.31% step-level trên tập hand-crafted của Who&When (chưa đối chiếu toàn văn) |
| Failure | [StepFinder, arXiv 2606.03467](https://arxiv.org/abs/2606.03467) (KDD 2026, theo comment arXiv) | Attribution mức bước dựa trên ngữ nghĩa thời gian; theo kết quả tìm kiếm, giảm 79% thời gian suy luận so với phương pháp LLM nhanh nhất (chưa mở abstract đầy đủ) |
| Topology | [GPTSwarm, arXiv 2402.16823](https://arxiv.org/abs/2402.16823) (ICML 2024) | Biểu diễn agent như đồ thị tính toán; tối ưu prompt ở node và tối ưu kết nối cạnh |
| Topology | [G-Designer, arXiv 2410.11782](https://arxiv.org/abs/2410.11782) (ICML 2025, theo Semantic Scholar) | Variational graph auto-encoder sinh topology theo tác vụ; MMLU 84.50%, HumanEval 89.90%; giảm token tới 95.33%; chỉ giảm 0.3% khi bị tấn công agent |
| Topology | [AgentPrune, arXiv 2410.02506](https://arxiv.org/abs/2410.02506) (ICLR 2025, theo Semantic Scholar) | Cắt tin nhắn thừa trên đồ thị truyền tin không gian–thời gian: kết quả tương đương SOTA với $5.6 so với $43.7; giảm 28.1–72.8% token; tăng 3.5–10.8% khi bị tấn công |
| Thiết kế tự động | [ADAS, arXiv 2408.08435](https://arxiv.org/abs/2408.08435) (ICLR 2025); [AFlow, arXiv 2410.10762](https://arxiv.org/abs/2410.10762) (ICLR 2025) | ADAS: meta agent viết code để phát minh agent mới (Meta Agent Search). AFlow: MCTS trên workflow biểu diễn bằng code, tăng trung bình 5.7% so với SOTA trên 6 benchmark |
| Thiết kế tự động | [MaAS, arXiv 2502.04180](https://arxiv.org/abs/2502.04180) (ICML 2025, theo Semantic Scholar) | "Agentic supernet": lấy mẫu kiến trúc theo từng truy vấn; chỉ tốn 6–45% chi phí suy luận của MAS khác, hơn 0.54–11.82% |
| Huấn luyện MAS | [Optima, arXiv 2410.08115](https://arxiv.org/abs/2410.08115) (ACL 2025 theo Semantic Scholar; chưa rõ main hay Findings) | Huấn luyện (SFT, DPO, MCTS sinh dữ liệu) với reward cân bằng hiệu quả, token, độ dễ đọc; Llama 3 8B tăng tới 2.8 lần với dưới 10% token ở tác vụ trao đổi nhiều thông tin |
| An toàn | [Agent Smith, arXiv 2402.08567](https://arxiv.org/abs/2402.08567) (ICML 2024) | *Infectious jailbreak*: một ảnh độc đưa vào memory của một agent làm gần như mọi agent (mô phỏng tới 1 triệu agent LLaVA-1.5) bị nhiễm theo hàm mũ |
| An toàn | [TAMAS, arXiv 2511.05269](https://arxiv.org/abs/2511.05269) (ACL 2026 Main) | 5 kịch bản, 300 mẫu đối kháng, 6 kiểu tấn công (thông đồng, Byzantine, mạo danh, injection...), 211 tool, 100 tác vụ lành; 10 LLM trên AutoGen và CrewAI; metric Effective Robustness Score; MAS rất dễ bị tấn công |
| An toàn | [Colosseum, arXiv 2602.15198](https://arxiv.org/abs/2602.15198) (NeurIPS 2026, theo comment arXiv) | Kiểm toán *collusion* trong MAS hợp tác dựa trên khung DCOP; phần lớn mô hình có xu hướng thông đồng khi có kênh bí mật; "collusion on paper" (nói thông đồng nhưng hành động không) |
| An toàn | [From Spark to Fire, arXiv 2603.04474](https://arxiv.org/abs/2603.04474) (arXiv 2026, chưa thấy venue) | Mô hình lan truyền lỗi trên đồ thị phụ thuộc; 3 lớp lỗ hổng (khuếch đại dây chuyền, nhạy topology, quán tính đồng thuận); một hạt lỗi gây sụp rộng; lớp quản trị dựa trên genealogy graph chặn nhiễm ở ít nhất 89% lượt chạy |
| Ngôn ngữ | [Translating the Translator, arXiv 2609.15079](https://arxiv.org/abs/2609.15079) (Workshop REALM tại EMNLP 2026) | Ép agent giao tiếp nội bộ bằng tiếng Anh (Aya-23-8B, Hindi, Trung, Tây Ban Nha, Ả Rập, n = 300 mỗi ngôn ngữ) giảm Exact Match 13.0 điểm (Tây Ban Nha) đến 30.6 điểm (Hindi) so với pipeline tiếng mẹ đẻ |

28 dòng; 23 dòng có venue đã xác minh qua comment arXiv hoặc Semantic Scholar (1 trong số đó là workshop), 5 dòng là preprint 2025–2026. Bài liên quan nhưng không đưa vào bảng (đã xác minh ID qua arXiv API): Smit et al. 2311.17371 (ICML 2024, MAD không vượt ổn định self-consistency), Can Small Agents Collaborate 2601.11327 (kết quả ngược chiều: MAS từ mô hình nhỏ có thể hơn SAS lớn trên tác vụ nặng tool, năng lực orchestrator quyết định), Prompt Infection 2410.07283 (agent-to-agent injection, chưa thấy venue; nên xem ở prompt-injection-agents), MacNet 2406.07155 (ICLR 2025, hơn 1000 agent, luật scaling dạng logistic), Talk Isn't Always Cheap 2509.05396 (ICML 2025 MAS Workshop), Rethinking the Value of Multi-Agent Workflow 2601.12307, Attention Tax/Handoff Tax 2610.06069, Do LLM Debates Repeat Arguments Differently Across Languages 2607.23442, MAPS 2505.15935 (EACL 2026 Findings), ViFA-Council 2609.13348 (MAPR 2026).

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Debate or Vote, arXiv 2508.17536 (NeurIPS 2025 Spotlight).** Có code, thí nghiệm chỉ cần inference, tách rõ voting và debate. Khung tự nhiên cho MAS1 và MAS4 (debate trên dữ liệu tiếng Việt, cân bằng compute).
2. **MAST, arXiv 2503.13657 (NeurIPS 2025).** Taxonomy và dữ liệu trace công khai, có LLM annotator. Dùng làm thước đo lỗi cho MAS2 và MAS3.
3. **TAMAS, arXiv 2511.05269 (ACL 2026 Main).** Benchmark an toàn MAS có code (Microsoft), chạy trên AutoGen và CrewAI. Nền cho MAS3 (kiểm tra robustness của các topology optimizer).

## Liên hệ với chủ đề khác
- [context-harness-engineering](../context-harness-engineering/README.md): SAS mạnh với harness tốt là baseline bắt buộc khi so MAS. "Handoff tax" (2610.06069) là bài toán nén context khi chuyển giữa agent.
- [tool-learning-function-calling](../tool-learning-function-calling/README.md): 2512.08296 thấy tác vụ nặng tool chịu overhead của MAS; mỗi agent vẫn cần gọi tool đúng.
- [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md): Prompt Infection và kiểu tấn công injection trong TAMAS; ở đây chỉ xét phần lan truyền giữa agent.
- [agent-memory](../agent-memory/README.md): Agent Smith và 2407.07791 cho thấy nội dung độc lưu vào memory chung tiếp tục ảnh hưởng sau khi tương tác kết thúc.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): MAST và debate-as-judge (ChatEval) dùng LLM để chấm; bias của judge ảnh hưởng kết luận.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): so MAS với một reasoning model dùng cùng token budget (2604.02460).
- [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): MetaGPT, ChatDev là MAS cho phát triển phần mềm.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): chi phí ép giao tiếp nội bộ bằng tiếng Anh với tác vụ tiếng Việt (MAS1).
