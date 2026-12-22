---
title: "Chủ đề: Bộ nhớ dài hạn cho LLM agent"
type: topic
topic: llm-agents/agent-memory
status: active
owner:
date: 2026-12-23
---

# Bộ nhớ dài hạn cho LLM agent

- **Agent memory dài hạn:** kho lưu bên ngoài mô hình, tồn tại qua nhiều phiên, để agent nhớ người dùng, sự kiện và kinh nghiệm. Thường mô tả bằng vòng *write–manage–read*: ghi gì, sắp xếp và cập nhật ra sao, lấy gì ra khi cần.
- **Các loại memory:** *episodic* (sự kiện cụ thể đã xảy ra, như "hôm qua người dùng đặt vé"), *semantic* (sự thật đã tổng quát hóa, như "người dùng ăn chay"), *core/profile* (thông tin luôn nằm trong prompt). Cách lưu: văn bản thô, ghi chú có liên kết (A-MEM), knowledge graph có thời gian (Zep), hoặc tầng bộ nhớ kiểu hệ điều hành (MemGPT/Letta).
- **Cập nhật và quên:** khi sự thật đổi (người dùng chuyển nhà), memory phải ghi đè hoặc vô hiệu bản cũ. *Forgetting* gồm quên chủ động để gọn kho và xóa theo yêu cầu người dùng (memory unlearning).
- **Rủi ro:** *memory poisoning* (kẻ tấn công cài bản ghi độc vào memory qua truy vấn hoặc qua email, web mà agent đọc, để điều khiển hành động về sau) và rò rỉ thông tin riêng từ memory.

**Phạm vi:** chủ đề này chỉ xét memory **qua nhiều phiên**. Nén lịch sử **trong một phiên** (compaction, observation masking) thuộc [context-harness-engineering](../context-harness-engineering/README.md). Trích xuất dữ liệu riêng từ memory (tính bí mật) thuộc [rag-privacy](../../llm-security-privacy/rag-privacy/README.md); ở đây chỉ giữ poisoning (tính toàn vẹn của memory) và xóa theo yêu cầu.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API và trang arXiv abs). Chỉ đọc abstract, chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [Generative Agents, arXiv 2304.03442](https://arxiv.org/abs/2304.03442) (2023) | Lưu toàn bộ trải nghiệm bằng ngôn ngữ, tổng hợp thành reflection, truy xuất động để lập kế hoạch. Ablation cho thấy observation, planning, reflection đều cần |
| Nền tảng | [MemGPT, arXiv 2310.08560](https://arxiv.org/abs/2310.08560) (2023) | "Virtual context management" kiểu hệ điều hành: chuyển dữ liệu giữa bộ nhớ nhanh (context) và chậm (lưu ngoài). Thử trên phân tích tài liệu dài và chat nhiều phiên. Sau thành Letta |
| Nền tảng | [MemoryBank, arXiv 2305.10250](https://arxiv.org/abs/2305.10250) (2023) | Cập nhật memory theo đường cong quên Ebbinghaus: quên hoặc củng cố theo thời gian và mức quan trọng |
| Kiến trúc | [A-MEM, arXiv 2502.12110](https://arxiv.org/abs/2502.12110) (NeurIPS 2025) | Memory kiểu Zettelkasten: mỗi ghi chú có thuộc tính, tự liên kết với ghi chú cũ, và ghi chú mới có thể sửa ghi chú cũ ("memory evolution") |
| Kiến trúc | [Mem0, arXiv 2504.19413](https://arxiv.org/abs/2504.19413) (2025) | Trích, gộp, truy xuất sự thật nổi bật; có biến thể graph. Trên LoCoMo: hơn OpenAI 26% tương đối ở metric LLM-as-a-judge, p95 latency thấp hơn 91% và tiết kiệm hơn 90% token so với full-context |
| Kiến trúc | [Zep, arXiv 2501.13956](https://arxiv.org/abs/2501.13956) (2025) | Knowledge graph có thời gian (Graphiti). DMR 94.8% so với MemGPT 93.4%; LongMemEval tăng tới 18.5% |
| Học quản lý memory | [Memory-R1, arXiv 2508.19828](https://arxiv.org/abs/2508.19828) (2025) | Memory Manager học các thao tác ADD, UPDATE, DELETE, NOOP bằng RL (PPO, GRPO). Chỉ 152 cặp QA huấn luyện, thử ở cỡ 3B–14B trên LoCoMo, MSC, LongMemEval |
| Học quản lý memory | [Mem-α, arXiv 2509.25911](https://arxiv.org/abs/2509.25911) (2025) | RL dạy agent xây memory gồm core, episodic, semantic. Reward từ độ đúng QA. Huấn luyện tối đa 30k token, tổng quát tới hơn 400k |
| Benchmark | [LoCoMo, arXiv 2402.17753](https://arxiv.org/abs/2402.17753) (2024) | Hội thoại rất dài do máy sinh, người sửa. Abstract ghi trung bình 300 lượt và 9K token, tới 35 phiên. (Một kết quả tìm kiếm trích từ bài khác ghi khoảng 600 lượt và 16K token mỗi hội thoại; chưa kiểm tra, có thể là bản phát hành khác) |
| Benchmark | [LongMemEval, arXiv 2410.10813](https://arxiv.org/abs/2410.10813) (ICLR 2025) | 500 câu hỏi, 5 năng lực: trích thông tin, suy luận nhiều phiên, suy luận thời gian, cập nhật kiến thức, từ chối trả lời. Chat assistant thương mại và LLM context dài giảm 30% độ đúng |
| Benchmark | [MemoryAgentBench, arXiv 2507.05257](https://arxiv.org/abs/2507.05257) (2025; kết quả tìm kiếm ghi ICLR 2026, trang arXiv không ghi) | 4 năng lực: truy xuất chính xác, học lúc test, hiểu tầm xa, quên có chọn lọc. Chưa phương pháp nào làm tốt cả bốn |
| Benchmark | [MemoryArena, arXiv 2602.16313](https://arxiv.org/abs/2602.16313) (ICML 2026) | Memory gắn với hành động qua nhiều phiên (web, lập kế hoạch, tìm thông tin, suy luận hình thức). Agent gần bão hòa trên LoCoMo vẫn làm kém ở đây |
| Benchmark | [Memora, arXiv 2604.20006](https://arxiv.org/abs/2604.20006) (ACL 2026 Findings) | Hội thoại kéo dài nhiều tuần đến nhiều tháng. Metric FAMA phạt việc dựa vào memory đã lỗi thời. 4 LLM và 6 memory agent thường dùng lại memory không còn hợp lệ |
| Benchmark | [MERIT, arXiv 2609.05441](https://arxiv.org/abs/2609.05441) (2026) | Đo lợi ích memory cho agent dùng tool, có tính chi phí. Với sự thật đã cập nhật, retrieval bằng embedding dao động 0.30–0.95 giữa các mô hình; agent chỉ hành động theo giá trị đúng đã lấy được 55% số lần. Store kiểu update-on-write giữ 0.70–1.00 |
| Đa ngôn ngữ | [RUMBA, arXiv 2607.21447](https://arxiv.org/abs/2607.21447) (2026) | Benchmark memory hội thoại cho tiếng Nga, có tập tiếng Anh căn chỉnh, phân loại câu hỏi theo kiểu thời gian và phạm vi phiên |
| Đa ngôn ngữ | ["Same Conversation, Different Languages", NeurIPS 2026](https://neurips.cc/virtual/2026/169562) (theo kết quả tìm kiếm, chưa thấy bản arXiv, chưa mở trang) | Benchmark song song Anh, Tây Ban Nha, Hindi, Trung giản thể, 20 hồ sơ người dùng tổng hợp. Độ đúng ngoài tiếng Anh thấp hơn ở 11/12 cặp hệ thống–ngôn ngữ |
| Poisoning | [AgentPoison, arXiv 2407.12784](https://arxiv.org/abs/2407.12784) (2024) | Backdoor bằng trigger tối ưu trong memory hoặc knowledge base. ASR trung bình trên 80%, ảnh hưởng tác vụ lành dưới 1%, tỷ lệ đầu độc dưới 0.1% |
| Poisoning | [MINJA, arXiv 2503.03704](https://arxiv.org/abs/2503.03704) (2025) | Cài bản ghi độc chỉ qua truy vấn thường, không cần quyền sửa memory. Theo abstract 2601.05504: trên 95% injection, 70% ASR ở điều kiện lý tưởng |
| Poisoning | [Memory poisoning ở EHR agent, arXiv 2601.05504](https://arxiv.org/abs/2601.05504) (2026) | Khi memory đã có sẵn bản ghi hợp lệ, MINJA kém hiệu quả hẳn. Phòng thủ bằng trust score cần chỉnh ngưỡng cẩn thận |
| Poisoning | [GhostWriter, arXiv 2607.06595](https://arxiv.org/abs/2607.06595) (2026) | Đầu độc gián tiếp qua nội dung tool đọc (email, lịch). Injection khoảng 98%, activation khoảng 60%. Phòng thủ AM-Sentry: chính sách lưu và lọc khi truy xuất |
| Poisoning | [MPBench, arXiv 2606.04329](https://arxiv.org/abs/2606.04329) (2026) | 4 kênh ghi memory, 9 lỗ hổng cấu trúc, 6 lớp tấn công. Agent ghi và truy xuất memory "hăng" hơn thì dễ bị khai thác hơn |
| Poisoning | [MemSurgeon, arXiv 2612.13381](https://arxiv.org/abs/2612.13381) (2026) | Truy vết cả nhóm bản ghi độc (bản sao, mảnh, bản dẫn xuất) từ một cảnh báo. ASR về 0%, xóa nhầm không quá 0.3% bản ghi lành; cách sửa cũ còn tới 31.6% ASR hoặc xóa tới 75% bản ghi lành |
| Xóa theo yêu cầu | [BEMULA, arXiv 2610.18052](https://arxiv.org/abs/2610.18052) (2026) | 50 hội thoại nhiều phiên, 135 yêu cầu quên, 1.742 câu hỏi test. Không hệ thống nào qua quá 1.5% yêu cầu quên end-to-end |
| Xóa theo yêu cầu | [Agentic Unlearning, arXiv 2602.17692](https://arxiv.org/abs/2602.17692) (2026) | Xóa đồng thời ở tham số và memory (SBU), vì retrieval có thể kích hoạt lại phần còn sót. Thử trên QA y tế; abstract không ghi số |
| Tổng quan | [Memory for Autonomous LLM Agents, arXiv 2603.07670](https://arxiv.org/abs/2603.07670) (2026) | Survey 2022 đến đầu 2026, khung write–manage–read, 5 họ cơ chế. Thách thức mở gồm learned forgetting và xử lý mâu thuẫn |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Memory-R1, arXiv 2508.19828.** Rẻ (152 cặp QA, mô hình 3B–14B), có thao tác UPDATE và DELETE rõ ràng. Nền tự nhiên cho MEM2 (reward biết quên).
2. **Memora, arXiv 2604.20006 (ACL 2026 Findings).** Có code, có metric FAMA cho memory lỗi thời. Dùng làm thước đo cho MEM2 và MEM4.
3. **BEMULA, arXiv 2610.18052.** Kết quả âm rất rõ (không hệ thống nào qua quá 1.5%). Khung đánh giá cho MEM3. Cần đọc toàn văn để biết dữ liệu đã công bố và ngôn ngữ của hội thoại.

## Liên hệ với chủ đề khác
- [context-harness-engineering](../context-harness-engineering/README.md): compaction trong một phiên. Ranh giới: khi bản tóm tắt được lưu sang phiên sau thì thành memory và thuộc chủ đề này.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): MEXTRA (ACL 2025) và trích xuất memory nằm ở đó.
- [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md): poisoning gián tiếp (GhostWriter) là injection có tính bền vững; ở đây chỉ xét phần lưu và truy xuất memory.
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): BEMULA và Agentic Unlearning nối unlearning tham số với xóa memory.
- [long-context](../../llm-evaluation/long-context/README.md): LongMemEval so memory với LLM context dài.
- [gui-computer-agents](../gui-computer-agents/README.md): OSWorld 2.0 cho thấy agent mất trạng thái ẩn trong workflow dài.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): biểu thức thời gian và xưng hô tiếng Việt ảnh hưởng tới trích và cập nhật memory (MEM1).
