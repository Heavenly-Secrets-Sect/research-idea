---
title: "Chủ đề: Indirect prompt injection với LLM agent và tool use"
type: topic
topic: llm-security-privacy/prompt-injection-agents
status: active
owner:
date: 2026-12-22
---

# Indirect prompt injection với LLM agent

- **Prompt injection:** đầu vào chứa chỉ dẫn làm mô hình bỏ chỉ dẫn gốc để làm theo kẻ tấn công. **Indirect prompt injection (IPI)** là khi chỉ dẫn độc nằm trong dữ liệu bên thứ ba mà agent đọc vào (trang web, email, kết quả tool), không phải do người dùng gõ.
- Với agent có **tool use** (gọi hàm, API, gửi email, chuyển tiền), hậu quả không chỉ là câu trả lời sai mà là **hành động sai**: gọi tool ngoài ý người dùng, đổi tham số (người nhận, số tiền).
- **Phòng thủ** chia ba nhóm: (a) ở prompt, như *spotlighting* (đánh dấu rõ đâu là dữ liệu không tin cậy); (b) ở mô hình, như StruQ, SecAlign, *instruction hierarchy* (huấn luyện mô hình ưu tiên chỉ dẫn hệ thống hơn chỉ dẫn trong dữ liệu); (c) ở hệ thống, như CaMeL (tách luồng điều khiển khỏi dữ liệu không tin cậy, kiểm soát bằng *capability*, tức quyền gắn với từng giá trị).
- **Adaptive attack:** tấn công biết phòng thủ và tối ưu riêng để vượt qua nó. Đây là chuẩn đánh giá mà nhiều bài phòng thủ chưa đạt.

**Phạm vi so với [rag-privacy](../rag-privacy/README.md):** rag-privacy hỏi về **tính bí mật** (dữ liệu trong RAG, memory, MCP có bị trích ra không, kể cả rò rỉ chéo giữa MCP server và phòng thủ privacy dưới attacker thích nghi, gap G1, G2, G5). Chủ đề này hỏi về **tính toàn vẹn**: dữ liệu không tin cậy có chiếm được hành động của agent không. Khi một gap dính cả hai (ví dụ injection để exfiltrate dữ liệu qua MCP), ghi ở rag-privacy và chỉ link sang đây.

**Đạo đức:** chỉ chạy trên môi trường công khai (AgentDojo, InjecAgent, ASB) hoặc hệ thống tự dựng, không thử trên agent hay dịch vụ thật của người khác. Mục tiêu là đánh giá và cải thiện phòng thủ.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22, chủ yếu đọc abstract (qua arXiv API) và snippet. Mọi arXiv ID trong bảng đã được đối chiếu tiêu đề và năm trên arXiv.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Nền tảng | [Greshake et al., arXiv 2302.12173](https://arxiv.org/abs/2302.12173); [Formalizing and Benchmarking Prompt Injection, USENIX Security 2024, arXiv 2310.12815](https://arxiv.org/abs/2310.12815) | Định nghĩa IPI trên ứng dụng tích hợp LLM thật; hình thức hóa tấn công và phòng thủ |
| Benchmark | [InjecAgent, ACL 2024 Findings, arXiv 2403.02691](https://arxiv.org/abs/2403.02691); [AgentDojo, NeurIPS 2024, arXiv 2406.13352](https://arxiv.org/abs/2406.13352); [ASB, ICLR 2025, arXiv 2410.02644](https://arxiv.org/abs/2410.02644) | Benchmark IPI cho agent dùng tool; môi trường động có tác vụ người dùng và tác vụ injection; benchmark tấn công và phòng thủ nhiều kịch bản |
| Benchmark mới | [AgentDyn, arXiv 2602.03117](https://arxiv.org/abs/2602.03117); [LivePI, arXiv 2605.17986](https://arxiv.org/abs/2605.17986); [Task-Tampering, arXiv 2611.07640](https://arxiv.org/abs/2611.07640) | AgentDyn: 60 tác vụ mở, 560 test injection; trong 10 phòng thủ, gần như tất cả hoặc chưa đủ an toàn hoặc phòng thủ quá mức (over-defense). Task-tampering: tấn công sửa tác vụ thay vì ghi đè chỉ dẫn |
| Phòng thủ ở prompt | [Spotlighting, arXiv 2403.14720](https://arxiv.org/abs/2403.14720) | Đánh dấu, mã hóa dữ liệu không tin cậy để mô hình phân biệt |
| Phòng thủ ở mô hình | [StruQ, USENIX Security 2025, arXiv 2402.06363](https://arxiv.org/abs/2402.06363); [SecAlign, ACM CCS 2025, arXiv 2410.05451](https://arxiv.org/abs/2410.05451); [Instruction Hierarchy, arXiv 2404.13208](https://arxiv.org/abs/2404.13208); [Meta SecAlign, arXiv 2507.02735](https://arxiv.org/abs/2507.02735) | Tách kênh prompt và dữ liệu khi huấn luyện; preference optimization chống injection; thứ bậc chỉ dẫn; mô hình mở 8B và 70B có sẵn phòng thủ |
| Phòng thủ nhẹ | [DefensiveTokens, arXiv 2507.07974](https://arxiv.org/abs/2507.07974); [DataFilter, arXiv 2510.19207](https://arxiv.org/abs/2510.19207); [Firewalls or Stronger Benchmarks?, arXiv 2510.05244](https://arxiv.org/abs/2510.05244) | Thêm vài token phòng thủ lúc test; mô hình lọc dữ liệu nhỏ; firewall ở đầu vào/ra của tool. Bài 2510.05244 đặt câu hỏi chính benchmark có đủ mạnh không |
| Phòng thủ ở hệ thống | [CaMeL, arXiv 2503.18813](https://arxiv.org/abs/2503.18813); [Design Patterns for Securing LLM Agents, arXiv 2506.08837](https://arxiv.org/abs/2506.08837); [CapLite, arXiv 2611.17115](https://arxiv.org/abs/2611.17115) | CaMeL giải 77% tác vụ AgentDojo với bảo đảm an toàn, so với 84% khi không phòng thủ (theo abstract). CapLite: trên 15 mô hình mở (13 mô hình 1.7–12B), các artifact an toàn do chính mô hình nhỏ viết (policy, chương trình) đều bị tấn công được; chương trình của CaMeL không chạy được tới 68% episode. CapLite suy policy từ schema tool |
| Adaptive attack | [Adaptive Attacks Break Defenses, NAACL 2025 Findings, arXiv 2503.00061](https://arxiv.org/abs/2503.00061); [The Attacker Moves Second, arXiv 2510.09023](https://arxiv.org/abs/2510.09023) | Vượt 12 phòng thủ gần đây với tỷ lệ thành công trên 90% ở phần lớn, trong khi đa số báo cáo gốc gần 0% (theo abstract 2510.09023) |
| Đa ngôn ngữ | [MIPIAD, arXiv 2605.07269](https://arxiv.org/abs/2605.07269); [Multilingual injection on relevance judgment, arXiv 2607.10080](https://arxiv.org/abs/2607.10080); [Low-Resource Languages Jailbreak GPT-4, arXiv 2310.02446](https://arxiv.org/abs/2310.02446) | Bộ lọc IPI đa ngôn ngữ (có tiếng Bangla); injection bằng 8 ngôn ngữ làm lệch đánh giá relevance; dịch sang ngôn ngữ ít tài nguyên để vượt an toàn (jailbreak, không phải agent) |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **AgentDojo (arXiv 2406.13352):** môi trường công khai chuẩn, mở rộng được (dịch sang tiếng Việt, thêm phòng thủ). Gần như mọi bài sau đều dùng.
2. **CapLite (arXiv 2611.17115):** nhắm đúng mô hình nhỏ mà nhóm chạy được, và chỉ ra điểm yếu của CaMeL ở mô hình nhỏ.
3. **The Attacker Moves Second (arXiv 2510.09023):** chuẩn phương pháp luận cho đánh giá adaptive, cần đọc trước khi tuyên bố phòng thủ nào "an toàn".

## Liên hệ với chủ đề khác
- [rag-privacy](../rag-privacy/README.md): tính bí mật của dữ liệu trong RAG, memory và MCP. Gap G1, G2 (MCP) và G5 (adaptive vs phòng thủ privacy) nằm ở đó, không lặp lại ở đây.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): hook lọc tham số tool và gắn nhãn nguồn gốc context (gap H6) là phòng thủ ở mức harness.
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): nén KV làm rơi chỉ dẫn và rò system prompt (Pitfalls, ACL 2026), có thể làm yếu instruction hierarchy.
- [swe-agent-benchmarks](../../ai4se/swe-agent-benchmarks/README.md): coding agent đọc issue, README là bề mặt IPI.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): injection vào nội dung được chấm làm lệch LLM judge (ví dụ 2607.10080).
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): phòng thủ huấn luyện bằng tiếng Anh có chuyển sang tiếng Việt không.
