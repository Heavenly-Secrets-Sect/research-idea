---
title: Gap của foundation model cho chuỗi thời gian
type: gap-analysis
topic: time-series/time-series-foundation-models
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: foundation model cho chuỗi thời gian

**Phạm vi đã tra (2026-12-22):** 3 lần web search (rò rỉ dữ liệu khi đánh giá TSFM; TSFM 2026 và GIFT-Eval, Chronos-2, TiRex; fev-bench) cộng đối chiếu 20 arXiv ID qua arXiv API (đọc abstract). Chưa đọc toàn văn bài nào. Phạm vi tra hẹp hơn các chủ đề khác, nên mọi gap "mở" cần tra lại kỹ ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| TSFM zero-shot có cạnh tranh với mô hình supervised và thống kê không? | Đã lấp (tác giả tự báo cáo) | TimesFM (2310.10688), Chronos (2403.07815), Moirai (2402.02592), TiRex (2505.23719), Chronos-2 (2510.15821) |
| LLM văn bản tái dùng có thật sự giúp dự báo không? | Đã lấp (kết luận: phần lớn không, với các phương pháp được xét) | Tan et al. (2406.16964) |
| Benchmark zero-shot rộng, có kho pretrain không rò rỉ | Đã lấp | GIFT-Eval (2410.10393), fev-bench (2509.26468) |
| Rò rỉ trong đánh giá TSFM: phân loại và ví dụ | Lấp một phần (bài lập luận, chưa đo độ lớn có kiểm soát) | 2510.13654 |
| Đánh giá trên dữ liệu sau ngày phát hành mô hình, hoặc đánh giá sống | Lấp một phần | LiveHouse-TS (2608.17299), UseCast (2612.07139), CaFE (2610.26251) |
| Dự báo có covariate và đa biến | Lấp một phần | fev-bench, Chronos-2 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **TS1** | **Benchmark zero-shot trên dữ liệu Việt Nam và Đông Nam Á, cửa sổ đánh giá sau ngày phát hành mô hình.** Ví dụ mưa và mực nước mùa lũ (Mekong, miền Trung), chất lượng không khí Hà Nội và TP.HCM, phụ tải điện, giá nông sản. Kèm bảng kiểm toán chồng lấn với kho pretrain | UseCast và LiveHouse-TS dùng dữ liệu tương lai nhưng chưa thấy nhắm vào miền Đông Nam Á, nơi có mùa vụ, Tết âm lịch và gió mùa. Dựa trên các search ngày 2026-12-22 (leakage TSFM, GIFT-Eval, fev-bench), chưa thấy benchmark như vậy trong các nguồn đã tra | chưa viết |
| **TS2** | **Đo độ lớn của rò rỉ gián tiếp.** Rò rỉ do chuỗi tương quan cùng khoảng thời gian (không trùng mẫu) thổi phồng điểm bao nhiêu? Thí nghiệm có kiểm soát: pretrain hoặc fine-tune TSFM cỡ nhỏ có và không có chuỗi tương quan với test | 2510.13654 mô tả loại rò rỉ này nhưng (theo abstract) không đo bằng thí nghiệm can thiệp. GIFT-Eval chỉ minh họa với một bản Moirai bị rò rỉ (theo snippet search). Chưa thấy nghiên cứu can thiệp trong các nguồn đã tra | chưa viết |
| **TS3** | **Ngày lễ âm lịch và sự kiện lệch lịch dương.** TSFM có nắm được Tết, Trung thu (dời ngày mỗi năm theo lịch dương) qua context không, hay cần covariate tường minh? | Các benchmark đã tra dùng lịch dương và dữ liệu phần lớn từ Âu–Mỹ. fev-bench có covariate nhưng chưa thấy task nào về lễ âm lịch trong mô tả đã đọc | chưa viết |
| TS4 | **Hoài nghi LLM, phiên bản 2025–2026.** Lặp lại ablation của Tan et al. cho thế hệ mới: LLM có văn bản ngữ cảnh (tin tức, mô tả sự kiện) có thêm gì so với TSFM có covariate? | Tan et al. xét ba phương pháp LLM-based đời 2023–2024 và không dùng ngữ cảnh văn bản. Lần tra này chưa tra các benchmark dự báo có ngữ cảnh văn bản, cần tra ở bước `scoping` trước khi kết luận | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| TS1 Benchmark Việt Nam/ĐNÁ sau ngày phát hành | Cao | Thấp (chỉ inference zero-shot, mô hình nhỏ chạy được trên GPU Kaggle hoặc CPU) | **Hướng chính**: dữ liệu công khai Việt Nam, có giá trị cộng đồng. Cần kiểm tra giấy phép dữ liệu |
| TS3 Lễ âm lịch | Trung bình–cao | Thấp | **Làm trước**: có thể là một phần của TS1, kết quả nhanh |
| TS2 Đo rò rỉ gián tiếp | Cao | Trung bình (pretrain hoặc fine-tune mô hình cỡ Chronos-small trên vài GPU) | Thiết kế kỹ trước, hợp hội nghị chính hơn workshop |
| TS4 Hoài nghi LLM 2.0 | Trung bình | Trung bình | Phải tra kỹ các bài 2025–2026 trước |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23)**, OpenReview API `/notes/search`, `venueid=ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn, đọc title rồi đọc abstract các bài liên quan:
(1) "time series foundation model"; (2) "zero-shot forecasting benchmark"; (3) "time series foundation model evaluation leakage"; (4) "forecasting covariates calendar holiday"; (5) "context-aided forecasting text LLM".
Lọc thêm trên toàn bộ kết quả đã tải: không note nào có chữ "Vietnam"/"Vietnamese", "lunar" hay "Lunar New Year" trong title hoặc abstract. Truy vấn arXiv API (`abs:Vietnamese AND abs:forecasting`, `abs:"time series foundation model" AND abs:leakage`) bị lỗi HTTP 429 trong phiên tra nên **chưa có kết quả arXiv**. Bài đang review chưa qua bình duyệt, kết luận có thể đổi.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| TS1 Benchmark zero-shot Việt Nam/ĐNÁ, cửa sổ sau ngày phát hành | **Vẫn mở** | [AirQualityBench](https://openreview.net/forum?id=RijFSHYLw9); [CaFE](https://openreview.net/forum?id=OysPk6d3FI); [TSFMAudit](https://openreview.net/forum?id=XXW67VWVM2) | AirQualityBench là dữ liệu toàn cầu 2021–2025 (abstract không nêu có trạm Việt Nam không, cần mở dữ liệu), không đặt cửa sổ đánh giá sau ngày phát hành mô hình. CaFE làm mới benchmark bằng lấy mẫu lại dữ liệu cũ, không dùng dữ liệu mới theo thời gian. TSFMAudit cho công cụ thay thế "bảng kiểm toán chồng lấn" khi kho pretrain không có tài liệu: nên chạy nó trên dữ liệu Việt Nam để chứng minh độ sạch |
| TS2 Đo độ lớn rò rỉ gián tiếp bằng thí nghiệm can thiệp | **Bị đe dọa một phần** | [TSFMAudit](https://openreview.net/forum?id=XXW67VWVM2) | TSFMAudit đã pretrain lại Chronos-T5-mini và Moirai-small từ đầu trên manifest có kiểm soát, tức đúng loại hạ tầng TS2 cần. Nhưng theo abstract họ đo khả năng **phát hiện** dataset đã thấy, không đo điểm bị thổi phồng bao nhiêu, và xét rò rỉ trực tiếp (dataset trong manifest), không xét chuỗi tương quan cùng khoảng thời gian. Phần còn mở hẹp lại nhưng vẫn rõ; nên tái dùng thiết lập pretrain nhỏ của họ nếu có code |
| TS3 Ngày lễ âm lịch | **Bị đe dọa một phần** | [Calendar Features in Covariate-Informed TSFMs](https://openreview.net/forum?id=vKDtqDGsCa); [The Calendar Shortcut](https://openreview.net/forum?id=XKFGWcNoFF) | vKDtqDGsCa so có hệ thống 7 cách mã hóa lịch trên 6 TSFM mới, có tách ngày lễ (MASE chênh tới 101.7% ngày lễ). Đây là nửa "cần covariate tường minh không, mã hóa thế nào" của TS3. Theo abstract không nói tới lịch âm hay lễ dời ngày; 9 dataset không rõ quốc gia. Phần còn mở: lễ dời theo lịch dương (Tết, Trung thu) và so mã hóa theo lịch âm với lịch dương |
| TS4 Hoài nghi LLM 2.0: văn bản ngữ cảnh có thêm gì | **Có thể đã bị lấp** (câu hỏi chung) | [The Calendar Shortcut](https://openreview.net/forum?id=XKFGWcNoFF); [LEAF](https://openreview.net/forum?id=16kWGHuWpr); [Dr-CiK](https://openreview.net/forum?id=kaov8fd1BB) | XKFGWcNoFF trả lời gần đúng câu hỏi của TS4 bằng can thiệp có kiểm soát: phần lớn lợi ích của văn bản đến từ ngày tháng chứ không phải nội dung sự kiện. LEAF và Dr-CiK cho thấy văn bản sự kiện có giúp khi được kiểm chứng hoặc tìm đúng. Phần còn có thể làm là phiên bản tiếng Việt (tin tức tiếng Việt làm ngữ cảnh), nhưng novelty ở mức phương pháp đã giảm mạnh |
| **TS5 (mới)** Calendar shortcut gặp lễ âm lịch | Mới, gợi ra từ bài đang review | [The Calendar Shortcut](https://openreview.net/forum?id=XKFGWcNoFF); [Calendar Features in Covariate-Informed TSFMs](https://openreview.net/forum?id=vKDtqDGsCa) | Nếu mô hình dự báo có văn bản học pha chu kỳ từ ngày dương lịch, thì với chuỗi Việt Nam (phụ tải điện, bán lẻ, giao thông quanh Tết) shortcut này có thể **sai có hệ thống** vì Tết dời từ cuối tháng 1 tới giữa tháng 2. Thí nghiệm: che ngày dương, thay bằng ngày âm, hoặc chỉ giữ tên lễ, đo sai số quanh Tết. Gộp được với TS3 và TS1. Chưa thấy trong 5 truy vấn trên (tra 2026-12-23) |

Chủ đề chưa có thư mục `ideas/`, nên không có file idea nào bị ảnh hưởng.
