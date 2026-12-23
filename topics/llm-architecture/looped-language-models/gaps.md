---
title: Gap của looped language model
type: gap-analysis
topic: llm-architecture/looped-language-models
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: looped language model

**Phạm vi đã tra (2026-12-23):** OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "looped transformer"; (2) "looped language model"; (3) "recurrent depth latent reasoning"; (4) "parameter sharing depth recurrence language model". Lọc thêm abstract của toàn bộ kết quả theo "multilingual", "languages", "non-English", "low-resource": chỉ một bài khớp (về parsing, dùng chữ "languages" theo nghĩa ngôn ngữ hình thức). arXiv API bị giới hạn tần suất (HTTP 429) trong phiên nên chưa tra được các bài nền đã công bố. **Nguồn chủ yếu là bài đang review, chưa qua bình duyệt.** Chỉ đọc abstract. Mọi gap "mở" cần tra lại ở bước `scoping`, nhất là các bài 2025–2026 đã công bố về Ouro, Huginn.

Trạng thái: **Đã lấp** · **Lấp một phần** · **Mở** (chưa thấy trong các nguồn đã tra).

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Huấn luyện LoopLM rẻ hơn và chuyển dense thành looped | Lấp một phần (đang review) | Closing the Loop zsC1D9PH9q |
| So sánh công bằng với dense theo FLOPs, tham số, KV cache | Lấp một phần (đang review) | SMELT RFvMxqnGL9, Loop Scaling Laws wvQiB7TLyy |
| Khi nào lặp thêm có ích, giới hạn tổng quát độ sâu | Lấp một phần (đang review) | 0mjJmLz7LT, w5pN56hfMt, 6G4PNsgJ3H |
| Luật dừng không huấn luyện | Lấp một phần (đang review) | mQUR2BQm7r |
| Phục vụ: batching độ sâu thích ứng, speculative decoding | Lấp một phần (đang review) | pluY5EzoJH, RIXrEpabOM |
| Lượng tử hóa khối dùng chung | Lấp một phần (đang review) | LoopQ Ww8nQMWeiH, Loopy mxQL37KqBY |
| Giám sát CoT của LoopLM | Lấp một phần (đang review) | fvmXyVqc9U |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **LOOP1** | **Lặp thêm có hại kiến thức tiếng Việt nhiều hơn tiếng Anh không.** 0mjJmLz7LT thấy lặp thêm cải thiện suy luận nhưng làm giảm năng lực kiến thức. Kiến thức tiếng Việt trong mô hình đa ngôn ngữ vốn mỏng hơn. Đo trên một LoopLM mở (hoặc bản chuyển từ dense theo công thức của Closing the Loop) theo số vòng: kiến thức (câu hỏi sự kiện về Việt Nam, VMLU) và suy luận (toán dịch song song Anh–Việt), thêm chuyển ngôn ngữ giữa chừng | Không bài nào trong truy vấn (1)–(4) xét ngôn ngữ ngoài tiếng Anh (lọc abstract 2026-12-23) | chưa viết |
| **LOOP2** | **Lượng tử hóa và luật dừng tương tác ra sao.** LoopQ và Loopy cho thấy sai số lượng tử hóa tích lũy qua các vòng và thứ hạng cấu hình đổi theo độ sâu. Luật dừng của mQUR2BQm7r dựa trên mức phân bổ lại attention. Câu hỏi: ở bản 4 bit, luật dừng có chọn nhiều vòng hơn (bù sai số) hay ít hơn, và độ sâu do luật chọn có phải độ sâu tốt nhất cho bản lượng tử hóa không | Hai nhóm bài đánh giá độc lập theo abstract; chưa thấy bài ghép trong truy vấn (1)–(4) | chưa viết |
| LOOP3 | **Chuyển mô hình dense tiếng Việt thành looped.** Closing the Loop chuyển Qwen3-1.7B-Base bằng một tham số trộn input học được và exit loss làm mượt. Thử với một mô hình dense cỡ nhỏ đã continued pre-training tiếng Việt, so với dense huấn luyện tiếp cùng dữ liệu, ở cùng tính toán lúc suy luận | Chưa thấy LoopLM nào cho tiếng Việt; Closing the Loop báo kết quả trên benchmark tiếng Anh theo abstract. Cần kiểm tra code có công khai không | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| LOOP1 Lặp và kiến thức tiếng Việt | Trung bình–cao | Thấp nếu có LoopLM mở (chỉ inference theo số vòng); trung bình nếu phải tự chuyển dense thành looped | **Làm trước**. Kết quả nào cũng có ích cho câu hỏi "latent reasoning có hợp ngôn ngữ ít tài nguyên không" |
| LOOP2 Lượng tử hóa × luật dừng | Trung bình | Thấp: PTQ và inference trên LoopLM 1–3B | Ghép với llm-quantization (QT2: kiểu hỏng suy luận khi lượng tử hóa) |
| LOOP3 Chuyển dense tiếng Việt thành looped | Trung bình | Trung bình: huấn luyện tiếp vài chục tỷ token trên mô hình 1–2B | Làm sau LOOP1, khi biết lặp có giúp tiếng Việt không |
