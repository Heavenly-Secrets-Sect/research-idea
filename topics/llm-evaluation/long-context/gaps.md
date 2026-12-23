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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Nguồn và truy vấn (2026-12-23).** OpenReview API `/notes/search`, 25 kết quả đầu mỗi truy vấn, đọc tiêu đề rồi abstract của bài liên quan:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "long-context benchmark"; (2) "context rot"; (3) "long context degradation reasoning"; (4) "lost in the middle"; (5) "multilingual long context"; (6) "RoPE context extension"; (7) "long context vs RAG"; (8) "effective context length"; (9) "needle in a haystack"; (10) "tokenizer long context multilingual"; (11) "Vietnamese".
- ARR 2026 tháng 10 và tháng 8 (chỉ bài công khai): (12) "long context"; (13) "Vietnamese".
- arXiv API (2026-10-01 đến 2026-12-23): (14) `abs:"long-context" AND abs:multilingual AND abs:benchmark`; (15) `abs:"long context" AND abs:degradation AND abs:reasoning`.

Chỉ đọc abstract, chưa đọc toàn văn. Truy vấn (5) và (10) không ra benchmark long-context đa ngôn ngữ nào trong ICLR 2027; kết quả chủ yếu là bài long-context tiếng Anh và bài tokenizer không về long context.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| LC1 Benchmark long-context tiếng Việt, kiểm soát tokenizer | **Vẫn mở** | [FPNRyuXJC0](https://openreview.net/forum?id=FPNRyuXJC0); [o6bYKnJkMp](https://openreview.net/forum?id=o6bYKnJkMp) (ARR Oct); WildTrace ([c5LeDcgzxP](https://openreview.net/forum?id=c5LeDcgzxP)) | Không thấy benchmark long-context đa ngôn ngữ hay tiếng Việt mới. FPNRyuXJC0 cho công cụ tách chi phí token do chữ viết và do tokenizer, dùng được trực tiếp cho phần "kiểm soát tokenizer" của LC1. WildTrace cho cách dựng câu hỏi từ bằng chứng tự nhiên của văn bản, có thể mượn cho phần QA văn bản pháp luật |
| LC2 Tách cơ chế context rot ở reasoning model mở | **Bị đe dọa một phần** | Context Trade-Off ([31TRCWkvTu](https://openreview.net/forum?id=31TRCWkvTu)); LURCH ([GRVjmvpTSi](https://openreview.net/forum?id=GRVjmvpTSi)); Distractor-Aware Truncation ([v4QQQezqC4](https://openreview.net/forum?id=v4QQQezqC4), ARR Aug); Reasoning Shift ([wbpqNWBcjs](https://openreview.net/forum?id=wbpqNWBcjs)) | 31TRCWkvTu tách "thiếu bằng chứng" khỏi "bằng chứng khó dùng" bằng ideal solver; LURCH tách độ dài khỏi độ rải của bằng chứng; v4QQQezqC4 tách độ dài khỏi mất tín hiệu. Ba bài phủ một phần ý "thay đổi riêng từng yếu tố". Phần còn trống: yếu tố ngân sách thinking và vai trò trung gian của độ dài trace (2604.01161), chưa thấy bài nào gộp |
| LC3 RoPE scaling cho mô hình nhỏ đã thích ứng tiếng Việt | **Vẫn mở** | [fJsMVerp1f](https://openreview.net/forum?id=fJsMVerp1f) (ARR Oct); [SwGtiMX805](https://openreview.net/forum?id=SwGtiMX805); [aNe0zxFALu](https://openreview.net/forum?id=aNe0zxFALu) | Không bài nào đo trên ngôn ngữ ít tài nguyên. fJsMVerp1f củng cố lý do LC3 phải đo cả tiếng Việt ngắn (VMLU): rescaling hại input ngắn tới 85.0 điểm. SwGtiMX805 gợi cách chọn văn bản dài tiếng Việt (mật độ token LongPPL) thay cho ghép văn bản ngắn. aNe0zxFALu gợi một phép đo rẻ: effective context từ frequency band, so trước và sau CPT tiếng Việt |
| LC4 LC hay RAG cho văn bản dài tiếng Việt | **Vẫn mở** | [wVrlxpMQPl](https://openreview.net/forum?id=wVrlxpMQPl) | Bài so memory có cấu trúc với RAG cùng ngân sách và với full context trên LongMemEval tiếng Anh (78.8% so với 72.4% và 61.6%). Không thấy bài so LC với RAG ngoài tiếng Anh trong truy vấn (7), (12) |

**Kết quả arXiv (2026-12-23).** Tìm kiếm arXiv có lọc `submittedDate` bị lỗi 429 liên tục, nên chạy lại cùng truy vấn không lọc ngày, sắp theo ngày nộp giảm dần (40 kết quả), rồi tự lọc bài nộp từ 2026-10-01. (14) ra VAI-1.3 (2612.05507, đã có trong README) và báo cáo kỹ thuật mô hình, không ra benchmark long-context đa ngôn ngữ mới. (15) ra bản arXiv của LURCH ([arXiv 2610.22067](https://arxiv.org/abs/2610.22067), cùng nội dung GRVjmvpTSi) và các bài KV cache, serving. Đánh giá ở bảng trên không đổi.

### Gap mới gợi ra từ bài đang review

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **LC5** | **Độ đa dạng từ vựng và truy xuất long-context ở tiếng Việt, đo theo âm tiết hay theo từ.** o6bYKnJkMp cho thấy độ đa dạng từ vựng là yếu tố thứ ba sau độ dài và vị trí. Tiếng Việt viết theo âm tiết, nên "số từ khác nhau" đổi hẳn tùy tách theo âm tiết, theo từ (sau word segmentation) hay theo token. Đo xem đơn vị nào dự báo tốt nhất mức giảm truy xuất, trên văn bản tiếng Việt và bản dịch tiếng Anh cùng nội dung. Gộp được vào LC1 như một trục kiểm soát | o6bYKnJkMp chỉ báo trên ba benchmark tìm kim (abstract không nêu ngôn ngữ). Chưa thấy bài đo yếu tố này ngoài tiếng Anh trong các truy vấn (5), (9), (12), (13) ngày 2026-12-23 | [o6bYKnJkMp](https://openreview.net/forum?id=o6bYKnJkMp) (ARR Oct 2026 submission, chưa qua bình duyệt) |

Chưa có idea trong `ideas/` nên không có idea nào bị ảnh hưởng.
