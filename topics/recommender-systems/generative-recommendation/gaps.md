---
title: Gap của generative recommendation và LLM làm recommender
type: gap-analysis
topic: recommender-systems/generative-recommendation
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: generative recommendation và LLM làm recommender

**Phạm vi đã tra (2026-12-23):** 7 lần web search: rò rỉ và memorization benchmark LLM recsys (MovieLens); reproducibility và đánh giá SID 2026; SID và cold-start 2025–2026; LLM recsys cho tiếng Việt và thương mại điện tử; scaling law GR trên dữ liệu học thuật; knowledge cutoff và rò rỉ thời gian với Amazon Reviews; SID đa ngôn ngữ. Kiểm tra metadata và abstract của mọi ID trong README qua arXiv API. Chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Sinh SID của item kế tiếp thay cho ANN | Đã lấp | TIGER 2305.05065, LC-Rec 2311.09049 |
| Scaling law trong recsys công nghiệp | Đã có (dữ liệu đóng) | HSTU 2402.17152, Wukong 2403.02545, OneRec 2502.18965, 2605.23312 |
| Scaling trên dữ liệu công khai | Lấp một phần, kết luận trái chiều | MiniOneRec 2510.24431 (loss giảm theo cỡ), 2509.25522 (GR dùng SID bão hòa nhanh) |
| GR có gợi ý được item mới không | Đã lấp phần chẩn đoán, có vài cách sửa | SpecGR 2410.02939, 2603.29845, 2607.21101, GenRecEdit 2603.14259, 2509.16446 |
| Collision SID làm thổi phồng metric | Đã lấp | 2605.25330 (CIKM 2026), SIDInspector 2606.10375 |
| Thiết kế SID nào tốt nhất | Đã có, kết luận: không có thiết kế thắng mọi nơi | 2609.24430, GRID 2507.22224 |
| LLM có nhớ MovieLens-1M không | Đã lấp | 2505.10212, 2601.02002 |
| Rò rỉ benchmark thổi phồng điểm LLM recsys | Đã có, bằng giả lập continual pretraining | 2602.13626 |
| GR đa thị trường | Đã có một bài | CMRec 2609.28972 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **RS1** | **Rò rỉ tự nhiên của Amazon Reviews trong backbone mở dùng cho GR.** Đo mức Qwen và Llama 0,5–8B nhớ tiêu đề item, chuỗi mua của các bộ Amazon Reviews hay dùng. Rồi so điểm của LLM-as-RS và GR dùng backbone LLM (kiểu MiniOneRec) giữa phần dữ liệu trước và sau knowledge cutoff của backbone, theo mốc thời gian tuyệt đối | 2505.10212 và 2601.02002 chỉ làm MovieLens-1M. 2602.13626 *giả lập* rò rỉ bằng cách tự cho mô hình học dữ liệu, không đo rò rỉ có sẵn trong mô hình công khai. MiniOneRec post-train Qwen trên Amazon Review mà không kiểm memorization (theo abstract). Chưa thấy đo rò rỉ Amazon Reviews theo cutoff trong các nguồn đã tra (search 2026-12-23: "LLM recommender knowledge cutoff temporal leakage Amazon Reviews memorization", "LLM recommendation benchmark data leakage memorization MovieLens") | chưa viết |
| **RS2** | **Khẳng định scaling trên dữ liệu công khai còn đứng không khi đánh giá đúng.** Chạy lại đường cong theo cỡ mô hình (0,5B–7B) với metric mức item có sửa collision (2605.25330), split theo thời gian tuyệt đối, và tách item ấm và lạnh. Xem MiniOneRec và 2509.25522 có còn trái chiều không | MiniOneRec báo loss giảm đều; 2509.25522 báo bão hòa. 2605.25330 cho thấy metric mức SID có thể đảo thứ hạng tokenizer, nhưng không xét trục cỡ mô hình. 2609.24430 tự nhận chỉ dùng TIGER và chỉ đánh giá item ấm (theo kết quả tìm kiếm). Chưa thấy bài đo lại scaling dưới metric item-level và split thời gian trong các nguồn đã tra (search 2026-12-23: "scaling law generative recommendation academic datasets small scale", "generative recommendation semantic ID reproducibility evaluation 2026") | chưa viết |
| **RS3** | **SID cho item mô tả bằng tiếng Việt.** Encoder văn bản (đa ngôn ngữ so với chuyên tiếng Việt) ảnh hưởng chất lượng SID, tỉ lệ collision, và cold-start thế nào khi tiêu đề sản phẩm tiếng Việt, có trộn tiếng Anh và viết không dấu | CMRec làm đa quốc gia nhưng dữ liệu là thị trường, không phải ngôn ngữ. Bài gần nhất về đa ngôn ngữ là generative retrieval tài liệu (arXiv 2510.07812, theo kết quả tìm kiếm, chưa mở trang abs), không phải recsys. Dữ liệu tiếng Việt có sẵn còn nhỏ (ViEcomRec một nhóm sản phẩm, theo kết quả tìm kiếm; ViMRHP là bài toán review). Chưa thấy GR với SID cho tiếng Việt trong các nguồn đã tra (search 2026-12-23: "LLM-based recommendation Vietnamese e-commerce dataset", "multilingual semantic ID generative recommendation cross-lingual") | chưa viết |
| **RS4** | **SID cũ đi khi catalog thay đổi.** Khi item mới vào liên tục, tokenizer huấn luyện một lần sẽ lệch. Đo độ suy giảm theo thời gian và so ba cách: giữ codebook cố định, tái huấn luyện định kỳ, editing kiểu GenRecEdit | 2605.23312 nêu độ tươi của item là ràng buộc trong sản xuất. SIDInspector có "hooks" cho temporal churn nhưng là công cụ chẩn đoán. 2607.21101 chẩn đoán item lạnh nhưng không so chiến lược cập nhật tokenizer. Mức tin thấp hơn: chỉ dựa trên abstract và các search về cold-start ở trên (2026-12-23), chưa tra riêng từ khóa "codebook refresh" | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| RS1 Rò rỉ Amazon Reviews theo cutoff | Cao | Thấp–trung bình: probe memorization là inference; chạy lại MiniOneRec 0,5–1,5B trên vài GPU | **Làm trước**. Kết quả quyết định cách dựng split cho RS2 |
| RS2 Kiểm lại scaling | Trung bình–cao | Trung bình: nhiều lần train 0,5B–7B; có thể dừng ở 3B | **Hướng chính** cùng RS1, dùng code của 2605.25330 và MiniOneRec |
| RS3 SID tiếng Việt | Cao | Thấp về compute; nút thắt là dữ liệu tương tác tiếng Việt công khai | Cần tìm hoặc thu thập dữ liệu trước. Có thể bắt đầu bằng dịch tiêu đề Amazon sang tiếng Việt, ghi rõ là dữ liệu dịch |
| RS4 SID cũ đi theo thời gian | Trung bình | Thấp–trung bình | Cần tra novelty kỹ hơn trước khi làm |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "generative recommendation semantic ID"; (2) "LLM recommendation memorization leakage"; (3) "semantic ID tokenizer"; (4) "generative recommendation scaling"; (5) "cold-start generative recommendation"; (6) "recommendation benchmark data leakage LLM"; (7) "scaling law generative recommender"; (8) "semantic ID collision evaluation"; (9) "semantic ID multilingual"; (10) "semantic ID item churn new items codebook update". Venue ARR October 2026: (11) "generative recommendation". Truy vấn arXiv bị giới hạn tần suất trong phiên. Chỉ đọc abstract. Bài đang review chưa qua bình duyệt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| RS1 Rò rỉ Amazon Reviews trong backbone mở | **Vẫn mở** | Không có | Truy vấn (2), (6) chỉ ra bài memorization tổng quát (đồ thị, code, diffusion) và benchmark agent gợi ý, không bài nào đo rò rỉ dữ liệu recsys theo cutoff của backbone. Generalize or Remember? ([v3XsDN0NWx](https://openreview.net/forum?id=v3XsDN0NWx)) bàn "ghi nhớ" theo nghĩa chuyển tiếp lặp giữa người dùng, không phải rò rỉ vào backbone |
| RS2 Khẳng định scaling trên dữ liệu công khai khi đánh giá đúng | **Vẫn mở** | The Update Bottleneck ([0PtLe10fb1](https://openreview.net/forum?id=0PtLe10fb1)); Same Rankings, Different Semantic IDs ([0lsa7teWtR](https://openreview.net/forum?id=0lsa7teWtR)); Codes for Representation ([Jeo0c7YwbA](https://openreview.net/forum?id=Jeo0c7YwbA)); Maglev ([ae4GatERdz](https://openreview.net/forum?id=ae4GatERdz)) | Không bài nào đo lại đường scaling theo cỡ mô hình dưới metric mức item. Nhưng ba bài đầu thêm biến gây nhiễu phải kiểm soát trong RS2: lợi ích báo cáo biến mất khi so khớp điều kiện (0PtLe10fb1), tỷ lệ số của embedding quyết định tokenizer có sụp không (0lsa7teWtR), và dự đoán item trực tiếp có thể hơn sinh SID (Jeo0c7YwbA). Maglev là scaling công nghiệp, không trên dữ liệu công khai nhỏ |
| RS3 SID cho item mô tả bằng tiếng Việt | **Vẫn mở** | Evolving Semantic Indexes for Generative Retrieval ([d0doYFhGcu](https://openreview.net/forum?id=d0doYFhGcu)) | d0doYFhGcu có thí nghiệm trên một bộ thương mại điện tử đa ngôn ngữ nhưng là generative retrieval và tối ưu thiết kế SID bằng tìm kiếm tiến hóa, không xét encoder theo ngôn ngữ. Truy vấn (9), (11) không ra bài SID tiếng Việt |
| RS4 SID cũ đi khi catalog thay đổi | **Bị đe dọa một phần** | Poisoning the Fit Set ([hdASJjZsan](https://openreview.net/forum?id=hdASJjZsan)); The Update Bottleneck ([0PtLe10fb1](https://openreview.net/forum?id=0PtLe10fb1)) | hdASJjZsan đo đúng một mặt của RS4: refit toàn bộ chỉ giữ 0.404 mức trùng gán trên item cũ, refit với rotation đóng băng và codebook khởi tạo ấm giữ 0.993. 0PtLe10fb1 lập luận đổi ID thường xuyên làm rối recommender. Chưa thấy bài đo suy giảm gợi ý theo thời gian khi catalog trôi và so ba chiến lược (giữ cố định, refit định kỳ, editing). Phần còn mở hẹp lại; refit ấm của hdASJjZsan là chiến lược thứ tư cần so |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn gợi ý |
|---|---|---|---|
| RS5 | **Độ bền SID trước sửa đổi mô tả kiểu tiếng Việt.** SIDAttack cho thấy thêm hậu tố ngắn vào mô tả đã đổi được SID, và biên residual quantization dự đoán item nào dễ đổi. Trên sàn tiếng Việt, người bán thường viết không dấu, trộn tiếng Anh, nhồi từ khóa. Câu hỏi: các biến đổi tự nhiên này (không cố ý tấn công) đổi SID với tỷ lệ bao nhiêu theo encoder đa ngôn ngữ và encoder tiếng Việt, và codebook có điều chuẩn biên (đề xuất của g64G7Iv44I) có giảm được không. Ghép được với RS3 | Bài tấn công làm trên catalog tiếng Anh với hậu tố tối ưu bằng gradient; chưa thấy đo sửa đổi tự nhiên theo ngôn ngữ trong truy vấn (1)–(11) | g64G7Iv44I (ICLR 2027 submission) |
