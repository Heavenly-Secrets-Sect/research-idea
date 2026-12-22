---
title: Gap của bộ nhớ dài hạn cho LLM agent
type: gap-analysis
topic: llm-agents/agent-memory
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: bộ nhớ dài hạn cho LLM agent

**Phạm vi đã tra (2026-12-23):** 6 lần web search: (1) "agent memory benchmark 2026 arXiv long-term memory update forgetting LongMemEval LoCoMo", (2) "memory poisoning attack LLM agent long-term memory 2025 2026 arXiv defense", (3) "multilingual long-term conversational memory benchmark non-English Vietnamese agent memory", (4) tên bài "Same Conversation, Different Languages", (5) "MemoryArena ... Memora forgetting-aware memory accuracy", (6) "agent memory user deletion request verifiable forgetting right to be forgotten". Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API hoặc trang abs. Chỉ đọc abstract, chưa đọc toàn văn. Một số bài chỉ thấy trong kết quả tìm kiếm, chưa mở trang abs nên không đưa vào bảng chính: MemoryGraft 2512.16962, DellM 2609.36414, MemCut 2610.21405, TMA-NM 2606.24322, ForgetEval 2606.15903. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Kiến trúc memory nhiều tầng, có reflection, có liên kết | Đã lấp | Generative Agents 2304.03442, MemGPT 2310.08560, A-MEM 2502.12110, Mem0 2504.19413, Zep 2501.13956 |
| Học ghi, cập nhật, xóa memory bằng RL | Đã có | Memory-R1 2508.19828, Mem-α 2509.25911 (reward từ độ đúng QA) |
| Benchmark nhớ hội thoại nhiều phiên | Đã lấp (tiếng Anh) | LoCoMo 2402.17753, LongMemEval 2410.10813, MemoryAgentBench 2507.05257 |
| Memory có giúp hành động không, không chỉ trả lời | Đã có | MemoryArena 2602.16313, MERIT 2609.05441 |
| Memory lỗi thời và cập nhật | Lấp một phần | Memora/FAMA 2604.20006, phần knowledge update của LongMemEval, MERIT |
| Memory poisoning: tấn công và phòng thủ | Đã lấp (tiếng Anh) | AgentPoison 2407.12784, MINJA 2503.03704, 2601.05504, GhostWriter 2607.06595, MPBench 2606.04329, MemSurgeon 2612.13381 |
| Xóa memory theo yêu cầu | Lấp một phần, kết quả âm | BEMULA 2610.18052, Agentic Unlearning 2602.17692 |
| Memory ngoài tiếng Anh | Lấp một phần | RUMBA 2607.21447 (Nga), "Same Conversation, Different Languages" NeurIPS 2026 (Anh, Tây Ban Nha, Hindi, Trung) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **MEM1** | **Benchmark memory dài hạn tiếng Việt.** Hội thoại nhiều phiên có timestamp, câu hỏi theo kiểu của RUMBA và LongMemEval, nhấn vào hiện tượng riêng: biểu thức thời gian tương đối ("hôm kia", "tuần sau nữa"), lịch âm (Tết, rằm), xưng hô đổi theo quan hệ, tên riêng không dấu và có dấu. Có tập tiếng Anh căn chỉnh để tách ảnh hưởng ngôn ngữ | RUMBA làm cho tiếng Nga; bài NeurIPS 2026 làm 4 ngôn ngữ không có tiếng Việt và báo ngoài tiếng Anh thấp hơn ở 11/12 cặp. Kết quả tìm kiếm ghi LoCoMo, LongMemEval chỉ có tiếng Anh. Chưa thấy benchmark memory tiếng Việt trong các nguồn đã tra (search 2026-12-23, truy vấn (3)) | chưa viết |
| **MEM2** | **Reward biết quên cho memory manager.** Huấn luyện memory manager kiểu Memory-R1 (3–8B) với reward phạt việc giữ hoặc dùng sự thật đã lỗi thời (theo tinh thần FAMA), thay vì chỉ thưởng độ đúng QA. Đo trên Memora, phần knowledge update của LongMemEval, và bậc updated-fact của MERIT | Memory-R1 và Mem-α lấy reward từ độ đúng QA. Memora thấy agent hay dùng lại memory không còn hợp lệ; MERIT thấy embedding retrieval sụp không đoán trước được với sự thật đã cập nhật. Chưa thấy reward RL nhắm thẳng vào vô hiệu hóa memory cũ trong các nguồn đã tra (2026-12-23, truy vấn (1), (5)) | chưa viết |
| **MEM3** | **Xóa theo yêu cầu dựa trên provenance cho memory mở.** Thêm đồ thị nguồn gốc (bản ghi nào dẫn xuất từ lượt nào) vào Mem0 hoặc A-MEM, xóa theo đồ thị, đo trên BEMULA cả độ sạch (còn trích ra được không) lẫn xóa thừa | BEMULA báo không hệ thống nào qua quá 1.5% yêu cầu quên và các hệ thống hoặc sót hoặc xóa thừa. Ý tưởng truy vết nhóm đã có ở phía poisoning (MemSurgeon) và, theo kết quả tìm kiếm, ở DellM 2609.36414 (chưa mở trang abs). Cần đọc DellM trước khi kết luận còn mở. Dựa trên search 2026-12-23, truy vấn (6) | chưa viết |
| **MEM4** | **Phòng thủ poisoning có làm hỏng khả năng cập nhật không.** Phòng thủ kiểu lọc theo trust hoặc chặn bản ghi mâu thuẫn dễ chặn luôn cập nhật hợp lệ ("tôi đã đổi số điện thoại"). Đo đồng thời ASR (MINJA, GhostWriter) và điểm cập nhật kiến thức (LongMemEval knowledge update, Memora FAMA) cho cùng một phòng thủ | 2601.05504 nói ngưỡng trust quá chặt thì chặn hết, quá lỏng thì sót. GhostWriter và MemSurgeon báo giữ được utility chung, nhưng từ abstract không thấy đo riêng khả năng cập nhật. Chưa thấy đánh giá đánh đổi poisoning và cập nhật trong các nguồn đã tra (2026-12-23, truy vấn (2)) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| MEM1 Benchmark memory tiếng Việt | Cao | Trung bình: sinh hội thoại bằng LLM rồi người sửa (vài chục hội thoại), inference trên memory system mở | **Hướng chính**. Dữ liệu dùng lại cho MEM2 và MEM4 |
| MEM2 Reward biết quên | Cao | Trung bình: RL trên mô hình 3–8B; Memory-R1 cho thấy vài trăm mẫu là đủ khởi đầu | **Làm trước** nếu có GPU cho RL; bám code Memory-R1 và Memora |
| MEM3 Xóa dựa trên provenance | Trung bình | Thấp: không huấn luyện, chủ yếu sửa pipeline memory mở | Đọc DellM và Agentic Unlearning trước; gộp được với machine-unlearning |
| MEM4 Đánh đổi poisoning và cập nhật | Trung bình–cao | Thấp: chỉ inference và chạy lại tấn công có sẵn | Thí nghiệm nhanh, ra kết quả rõ; liên kết với prompt-injection-agents |
