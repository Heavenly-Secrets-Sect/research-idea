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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn, chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (ICLR 2027 submissions):
1. `agent memory`
2. `long-term memory LLM agent`
3. `memory update outdated knowledge agent`
4. `memory poisoning agent`
5. `LongMemEval`
6. `multilingual memory benchmark`
7. `memory deletion forgetting agent`
8. `memory manager reinforcement learning`
9. ARR Oct 2026 và ARR Aug 2026 (venue `aclweb.org/ACL/ARR/2026/October/Submission`, `.../August/Submission`, chỉ bài API trả về công khai): `agent memory`, `multi-agent`, `function calling tool`, `GUI agent`, `deep research search agent`, `context compaction`, `Vietnamese`

arXiv API trả lỗi 429 suốt phiên tra, nên chưa quét preprint arXiv 2026-10 → 2026-12. Truy vấn `Vietnamese` trên ARR không ra bài memory nào.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **MEM1** Benchmark memory dài hạn tiếng Việt | **Vẫn mở** | — | Truy vấn 6 chỉ ra benchmark đa ngôn ngữ cho agent nói chung (BabelArena, OmnilingualGAIA2) hoặc cho tác vụ khác; không thấy benchmark memory nhiều phiên đa ngôn ngữ hay tiếng Việt. Xem thêm MEM5 về cách chấm |
| **MEM2** Reward biết quên cho memory manager | **Bị đe dọa một phần** | [JanusMem](https://openreview.net/forum?id=StyFh5LLqV); [Sorted by Date](https://openreview.net/forum?id=OYQBr0EB84) | JanusMem đổi reward từ "độ đúng QA sau khi sửa" sang "thay đổi utility do bản sửa", phạt bản sửa làm hỏng truy vấn quá khứ, cũng dùng 152 cặp QA như Memory-R1. Abstract không nhắm riêng vào sự thật lỗi thời (FAMA) nhưng là baseline bắt buộc và gần về cơ chế. Sorted by Date cho thấy điểm knowledge update của LongMemEval lẫn thứ tự với ngày, nên MEM2 phải báo cáo cả thứ tự gốc và thứ tự ngẫu nhiên. [StaleBench](https://openreview.net/forum?id=1zCrxCUNtW) (ARR Aug 2026) cô lập lỗi retrieval bản cũ trên 892 fact cập nhật thật (TempLAMA) và cho thấy metric retrieval có thể xếp hạng ngược các policy giữ memory; nên dùng metric contamination@k của bài này làm một phần reward hoặc thước đo |
| **MEM3** Xóa theo yêu cầu dựa trên provenance | **Có thể đã bị lấp** | [Memory Receipts](https://openreview.net/forum?id=LeWrK9dkR6); [Deletion Path](https://openreview.net/forum?id=SojB69xNn4); [AfterDeleteBench](https://openreview.net/forum?id=n836u2pjGl); [MEMFORGET](https://openreview.net/forum?id=wkMzfEABmr) | Memory Receipts làm gần đúng ý tưởng MEM3: gắn lineage nguồn cho memory dẫn xuất, dựng lại phần bị ảnh hưởng, so với thế giới "chưa từng thấy". Bài Deletion Path đo lỗi "viết lại thay vì xóa" và sửa bằng vị trí bước xóa. Phần còn có thể làm: chạy Memory Receipts trên BEMULA và AfterDeleteBench (abstract không nói đã chạy), hoặc so hai cách sửa trên cùng bộ |
| **MEM4** Phòng thủ poisoning có làm hỏng khả năng cập nhật | **Bị đe dọa một phần** | [CAPTURE](https://openreview.net/forum?id=BdkTCk70gP); [Preserving the Task](https://openreview.net/forum?id=VUChBeQ6QT) | CAPTURE đặt đúng bài toán (cập nhật thật so với poisoning là đánh đổi) và báo cả hai trục trên 480 episode, kèm cận dưới lý thuyết cho luật chỉ dùng recency và provenance. Preserving the Task đo utility giữ lại khi phòng thủ. [Stability and Adaptation in Continually Updated Agent Memory](https://openreview.net/forum?id=MAZKRgcdKc) (ARR Oct 2026) đo giữ luật gốc khi có ngoại lệ tạm thời và thay luật khi có cập nhật lâu dài: consolidation làm giảm 19.6 điểm so với lịch sử nguyên văn. **Còn lại:** đánh giá các phòng thủ đã có (lọc theo trust, MemSurgeon, GhostWriter defense) trên điểm knowledge update chuẩn (LongMemEval KU có đổi thứ tự, Memora FAMA), vì CAPTURE dùng episode riêng |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **MEM5** | **Điểm cập nhật kiến thức khi mốc thời gian là biểu thức tương đối hoặc âm lịch.** Sorted by Date cho thấy mô hình có thể ăn điểm bằng vị trí thay vì so ngày. Với tiếng Việt, mốc thời gian thường là "hôm kia", "rằm tháng Giêng", "sau Tết", nên so ngày khó hơn và dựa vào vị trí càng hấp dẫn. Lặp lại hai phép hoán đổi (đổi nhãn thời gian, đổi vị trí) với nhãn thời gian dạng tuyệt đối, tương đối và âm lịch | [OYQBr0EB84](https://openreview.net/forum?id=OYQBr0EB84) (abstract, truy vấn 5, tra 2026-12-23) | Là một trục đo của MEM1, rẻ: chỉ inference |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng. Nếu viết idea cho MEM3, cần đọc toàn văn Memory Receipts trước.
