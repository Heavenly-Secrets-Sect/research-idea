---
title: Gap của đánh giá và mở rộng long context
type: gap-analysis
topic: llm-evaluation/long-context
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: đánh giá và mở rộng long context

**Phạm vi đã tra (2026-12-23):** 14 lần web search (context rot của Chroma, benchmark long-context 2026, benchmark đa ngôn ngữ có tiếng Việt, benchmark long-context tiếng Việt (2 lần), Context Length Alone Hurts, suy giảm long-context 2026, tokenizer fertility và effective context, venue của YaRN, LongRoPE, LongRoPE2, LaRA, ONERULER, LongBench v2, RoPE scaling ngoài tiếng Anh, cơ chế suy giảm ở reasoning model, RAG vs long context ngoài tiếng Anh). Đối chiếu ID, tiêu đề, ngày và comment của 26 bài qua arXiv API hoặc trang arXiv abs, cộng trang báo cáo của Chroma và bản HTML của ONERULER. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping` (Semantic Scholar, ACL Anthology, OpenReview).

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Mô hình dùng thông tin ở giữa context kém hơn không? | Đã lấp (tiếng Anh) | Lost in the Middle 2307.03172; Positional Failures 2605.23170 (GSM8K, ARC đặt giữa filler) |
| Mở rộng context bằng RoPE scaling với ít token huấn luyện | Đã lấp (tiếng Anh, mô hình 3.8–8B trở lên) | YaRN 2309.00071, LongRoPE 2402.13753, LongRoPE2 2502.20082 |
| NIAH có đo đúng long context không? | Đã lấp: không | RULER 2404.06654, NoLiMa 2502.05167, HELMET 2410.02694, Michelangelo 2409.12640 |
| Benchmark tác vụ thật, dài, khó | Đã có (Anh, Trung) | LongBench v2 2412.15204, LongBench Pro 2601.02872, BABILong 2406.10149 |
| Chỉ riêng độ dài có làm hại khi truy xuất hoàn hảo không? | Đã có | 2510.05381 (mask, thay khoảng trắng); Chroma Context Rot (18 mô hình) |
| Context dài làm ngắn suy luận của reasoning model | Đã có | Reasoning Shift 2604.01161 |
| LC hay RAG | Lấp một phần (chủ yếu tiếng Anh) | 2310.03025, 2410.05983, LaRA 2502.09977; NitiBench 2502.10868 (pháp luật tiếng Thái, abstract nói LC kém RAG, không nêu số) |
| Long context đa ngôn ngữ, có tiếng Việt | Lấp một phần (tổng hợp) | ONERULER 2503.01996 (26 ngôn ngữ), mLongRR 2409.18006 (5 ngôn ngữ) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **LC1** | **Benchmark long-context tiếng Việt, kiểm soát tokenizer.** Dựng bộ song song Việt–Anh cùng nội dung: kim kiểu NoLiMa (ít trùng từ với câu hỏi) và QA trên văn bản dài tự nhiên (văn bản pháp luật, tin tức). Đo theo cả số token của từng tokenizer và số âm tiết, để tách "mô hình kém tiếng Việt" khỏi "tiếng Việt tốn nhiều token hơn" | ONERULER có tiếng Việt nhưng chỉ dịch chỉ dẫn của các tác vụ tổng hợp kiểu RULER, và cố định số token theo từng mô hình (theo bản HTML), nên mỗi mô hình thấy lượng văn bản khác nhau. mLongRR có tiếng Việt nhưng abstract không báo số cho tiếng Việt. Hai lần search 2026-12-23 ("Vietnamese long-context LLM benchmark long document question answering", "Vietnamese long context evaluation needle haystack 128K") không ra benchmark long-context riêng cho tiếng Việt | chưa viết |
| **LC2** | **Tách cơ chế context rot ở reasoning model mở 7–32B.** Cùng một bài toán, thay đổi riêng từng yếu tố: độ dài thuần (thay filler bằng khoảng trắng hoặc mask như 2510.05381), vị trí (như 2605.23170), và ngân sách thinking (bật, tắt, ép độ dài). Đo xem phần sụt độ chính xác có được giải thích bởi trace bị ngắn đi (2604.01161) hay không. So các cách giảm rẻ: recite bằng chứng, chép lại bài toán ở cuối, ép tự kiểm tra | Mỗi bài trên chỉ xét một yếu tố. 2604.01161 nói ép tự kiểm tra giúp ít khi có context thừa. 2605.23170 nói chép lại bài ở cuối kéo độ chính xác về gần mức cuối (ở 8K). Chưa thấy thí nghiệm gộp ba yếu tố và đo vai trò trung gian của độ dài trace trong các nguồn đã tra (search 2026-12-23: "long context degradation reasoning models thinking budget mechanism position distance vs distraction open models 2026"; kết quả tìm kiếm cũng ghi cơ chế thinking budget chưa được kiểm trực tiếp) | chưa viết |
| **LC3** | **RoPE scaling cho mô hình nhỏ đã thích ứng tiếng Việt.** Mở rộng mô hình 1–8B (bản gốc và bản đã CPT tiếng Việt) từ 8K lên 32–64K bằng YaRN và mixed context window kiểu LongRoPE2, với dữ liệu dài tiếng Việt khan hiếm (ghép văn bản pháp luật, sách, hoặc dữ liệu tổng hợp). Đo cả tiếng Việt ngắn (VMLU), tiếng Việt dài (LC1) và tiếng Anh | YaRN đánh giá trên tiếng Anh (Proof-pile theo kết quả tìm kiếm). LongRoPE2 thử LLaMA3-8B và Phi3-mini-3.8B, abstract không nhắc ngôn ngữ khác. Search 2026-12-23 ("context window extension YaRN LongRoPE effect on non-English multilingual performance low-resource language") không ra bài đo RoPE scaling riêng trên ngôn ngữ ít tài nguyên | chưa viết |
| **LC4** | **LC hay RAG cho văn bản dài tiếng Việt.** Làm lại thiết kế LaRA trên văn bản pháp luật và tài liệu dài tiếng Việt, với mô hình mở 7–32B. Thêm biến số: số token mỗi từ của tokenizer, vì cùng một tài liệu tiếng Việt chiếm nhiều token hơn nên ngưỡng chuyển từ LC sang RAG có thể dịch | NitiBench (2502.10868) làm cho tiếng Thái pháp luật và kết luận LC kém RAG, abstract không có số. LaRA và 2410.05983 không nêu ngôn ngữ ngoài tiếng Anh trong abstract. Search 2026-12-23 ("RAG versus long-context LLM multilingual non-English comparison benchmark legal documents") không ra công trình cho tiếng Việt | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| LC1 Benchmark tiếng Việt kiểm soát tokenizer | Cao | Thấp–trung bình: dựng dữ liệu và gán nhãn vài trăm câu, inference là chính | **Hướng chính**. Là nền cho LC3, LC4 và KV1 của kv-cache-speculative-decoding |
| LC2 Tách cơ chế context rot | Trung bình | Thấp: chỉ inference trên 2–3 mô hình mở 7–32B, dữ liệu GSM8K, ARC có sẵn | **Làm trước**, ít phụ thuộc dữ liệu mới, ra kết quả nhanh |
| LC3 RoPE scaling cho mô hình tiếng Việt | Trung bình–cao | Trung bình–cao: fine-tune ở 32–64K cần vài GPU 80GB; nên giới hạn ở 1–3B trước | Làm sau LC1 vì cần bộ đo tiếng Việt dài |
| LC4 LC vs RAG tiếng Việt | Trung bình | Thấp–trung bình: inference và một retriever tiếng Việt | Gộp được với LC1 nếu dùng chung văn bản pháp luật |
