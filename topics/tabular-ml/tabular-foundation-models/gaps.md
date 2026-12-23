---
title: Gap của foundation model cho dữ liệu bảng
type: gap-analysis
topic: tabular-ml/tabular-foundation-models
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: foundation model cho dữ liệu bảng và LLM trên bảng

**Phạm vi đã tra (2026-12-22):** 6 lần web search (TabPFN-2.5; TFM 2026 và giới hạn; memorization và contamination của LLM trên bảng; LimiX/Mitra; serialization và so sánh với GBDT; TabPFN v2 trên Nature) cộng đối chiếu ID qua arXiv API. Chỉ đọc abstract và snippet, chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| TFM dựa trên ICL có ngang hoặc vượt GBDT đã tune trên bảng nhỏ và vừa không? | Đã lấp (phần lớn do tác giả mô hình tự báo cáo) | TabPFN v2 (Nature 2025), TabPFN-2.5 (2511.08667), TALENT (2407.00956), TabArena (2506.16791) |
| TFM có còn thắng ngoài IID (dữ liệu độc lập cùng phân phối), trên dữ liệu theo thời gian, theo nhóm, hoặc rất lớn không? | Đã lấp | BeyondArena (2606.30410): GBDT và deep learning truyền thống vẫn thắng trên grouped hoặc dữ liệu lớn |
| Mở rộng TFM ra bảng lớn | Lấp một phần | TabICL (2502.05564), TabPFN-2.5 |
| LLM có thuộc lòng dataset bảng công khai không? | Đã lấp | Bordt et al. (2404.06209), 2510.20351 |
| Định dạng serialization và nội dung prompt ảnh hưởng LLM trên bảng | Lấp một phần (tiếng Anh) | TabLLM (2210.10723), 2508.17391, TabLens (2605.24417) |
| Ensemble nhiều TFM có lợi không? | Đã lấp | 2605.18696: lợi rất ít, compute tăng mạnh |
| Định lượng bất định của TFM | Lấp một phần | 2606.01427 (hồi quy, so với Gaussian process) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **TB1** | **Rò rỉ giữa dữ liệu pretrain thật của TFM và benchmark.** Các TFM pretrain một phần trên dữ liệu thật (TabDPT, có thể cả các bản sau) có trùng dataset với TabArena hay TALENT không, và trùng thì điểm bị thổi phồng bao nhiêu? | Các bài contamination đã tra (2404.06209, 2510.20351) nhắm vào **LLM**. Trong các nguồn đã tra ngày 2026-12-22 (web search về contamination tabular, TabArena, BeyondArena), chưa thấy bài kiểm toán (audit) chồng lấn giữa kho pretrain thật của TFM và các benchmark tabular | chưa viết |
| **TB2** | **LLM trên bảng khi tên cột, giá trị và mô tả tác vụ bằng tiếng Việt.** Serialization tiếng Việt so với tiếng Anh, tên cột viết tắt hay không dấu, và cột văn bản tự do tiếng Việt | TabLens cho thấy tên cột thật + mô tả tác vụ quyết định lợi ích của LLM, nhưng thí nghiệm bằng tiếng Anh. Chưa thấy bài nào về tiếng Việt hay ngôn ngữ Đông Nam Á trong các nguồn đã tra (2026-12-22, các search về serialization và LLM tabular) | chưa viết |
| **TB3** | **Bảng có cột văn bản tự do: kết hợp embedding của LLM nhỏ với TFM.** Đưa embedding văn bản (từ mô hình mở cỡ nhỏ) vào làm đặc trưng cho TFM, so với zero-shot LLM và với GBDT | TabLens: zero-shot LLM hơn TabPFN-3 Plus 16-shot trên cột văn bản tự do. BeyondArena có nhóm dataset "with text". Chưa thấy so sánh có kiểm soát giữa ba lối này ở ngân sách nhỏ, cần tra kỹ hơn ở bước `scoping` | chưa viết |
| TB4 | **Hiệu chuẩn (calibration) và bất định của TFM trên dữ liệu thật, nhỏ, nhiễu nhãn.** Ví dụ dữ liệu y tế hoặc giáo dục Việt Nam | 2606.01427 chỉ xét hồi quy và so với GP. 2605.18696 nêu "calibration trap" khi ensemble. Chưa thấy đánh giá calibration của TFM cho phân loại với nhiễu nhãn trong các nguồn đã tra | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| TB1 Rò rỉ pretrain TFM ↔ benchmark | Cao | Thấp (so khớp metadata và hash bảng, chạy inference TFM; không cần pretrain) | **Hướng chính**: chạy được trên CPU và một GPU Kaggle. Cần xác nhận kho pretrain của TFM nào được công bố |
| TB2 LLM trên bảng tiếng Việt | Trung bình–cao | Thấp (LLM mở 7–8B lượng tử hóa, dataset công khai Việt Nam ít bị thuộc lòng) | **Làm trước**: nhanh có kết quả, hợp workshop. Dataset Việt Nam ít phổ biến cũng giúp giảm contamination |
| TB3 Cột văn bản + TFM | Trung bình | Thấp–trung bình | Có thể gộp với TB2 (cột văn bản tiếng Việt) |
| TB4 Calibration | Trung bình | Thấp | Cần tra kỹ thêm vì nhánh UQ đang ra bài nhanh |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23)**, OpenReview API `/notes/search`, `venueid=ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn, đọc title rồi đọc abstract các bài liên quan:
(1) "tabular foundation model"; (2) "TabPFN in-context learning tabular"; (3) "tabular benchmark data leakage contamination"; (4) "LLM tabular prediction serialization"; (5) "tabular uncertainty calibration"; (6) "tabular data with text columns".
Thêm (7) "LLM tabular data serialization" với `venueid=aclweb.org/ACL/ARR/2026/October/Submission` (10 kết quả, chỉ bài API trả về công khai).
Lọc thêm trên toàn bộ kết quả đã tải: không note nào có chữ "Vietnam"/"Vietnamese". Truy vấn arXiv API (`abs:"tabular foundation model"`, `abs:Vietnamese AND abs:tabular`) bị lỗi HTTP 429 trong phiên tra nên **chưa có kết quả arXiv**. Bài đang review chưa qua bình duyệt, kết luận có thể đổi.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| TB1 Rò rỉ giữa dữ liệu pretrain thật của TFM và benchmark | **Bị đe dọa một phần** | [Dataset Inference for TFMs](https://openreview.net/forum?id=mZ3FfjH6Gm) | Bài này giải phần "dataset X có trong kho pretrain không" bằng tín hiệu hộp đen (tới 0.988 ROC-AUC), cho các TFM huấn luyện trên dữ liệu thật. Theo abstract, động cơ là riêng tư và nguồn gốc dữ liệu, **không** đo chồng lấn với TabArena/TALENT hay điểm benchmark bị thổi phồng bao nhiêu. Phần còn mở: dùng metadata (khi kho pretrain công bố) hoặc chính phương pháp dataset inference này để gắn cờ dataset benchmark bị nhiễm, rồi so điểm trên tập nhiễm và tập sạch. Phải trích bài này làm công cụ và đối thủ |
| TB2 LLM trên bảng với tiếng Việt | **Vẫn mở** | [TabLens](https://openreview.net/forum?id=QnMKpNikEu); [LATTE](https://openreview.net/forum?id=ee5VY7QruR); [When Does Training Beat Prompting?](https://openreview.net/forum?id=DtmtCHOOkz) | Không thấy bài nào về tên cột, giá trị hay mô tả tác vụ ngoài tiếng Anh. TabLens giờ là ICLR 2027 submission, kết luận "tên cột thật + mô tả tác vụ" vẫn là giả thuyết tiếng Anh cần kiểm cho tiếng Việt. Giao thức crossover của DtmtCHOOkz (báo vị trí crossover, độ ổn định, phụ thuộc mô hình tách riêng) nên dùng cho TB2 |
| TB3 Cột văn bản: embedding LLM nhỏ + TFM | **Có thể đã bị lấp** (bản tiếng Anh) | [LATTE](https://openreview.net/forum?id=ee5VY7QruR); [TACIT](https://openreview.net/forum?id=LpDCykEqha); [When Does Training Beat Prompting?](https://openreview.net/forum?id=DtmtCHOOkz); [TabLens](https://openreview.net/forum?id=QnMKpNikEu) | LATTE làm đúng hướng "embedding LLM làm đặc trưng cho TFM", và [TACIT](https://openreview.net/forum?id=LpDCykEqha) (ARR Oct 2026 submission, công khai trên OpenReview) làm thêm bản embedding có điều kiện theo tác vụ trên 250 bảng, với 7 LLM (từ Qwen3-0.6B), 10 learner, 100 bảng và STRABLE, có cả phát hiện LLM nhỏ hơn có thể tốt hơn nếu giao diện kém. DtmtCHOOkz so LLM prompt, TFM và GBDT theo ngân sách nhãn. Ba lối của TB3 vì vậy đã được so phần lớn. Phần còn lại chỉ là cột văn bản tiếng Việt, nên **gộp TB3 vào TB2**: dùng LATTE và TACIT làm baseline với encoder tiếng Việt |
| TB4 Calibration của TFM trên dữ liệu nhỏ, nhiễu nhãn | **Vẫn mở**, nhánh lân cận đông | [C-USIM](https://openreview.net/forum?id=cApNDMz8M6); [Source Calibration Under Shift](https://openreview.net/forum?id=k175N2ctV1); [When LLM Confidence Fails](https://openreview.net/forum?id=djpBhStyNj); [CART](https://openreview.net/forum?id=s8wCcEHNaf) | Conformal cho TFM đã có (C-USIM cho hồi quy; k175N2ctV1 cho dịch chuyển thật). djpBhStyNj đo calibration của LLM (không phải TFM) trên dữ liệu lâm sàng. CART xử lý nhiễu ở từng ô đặc trưng, không phải nhiễu nhãn. Chưa thấy đánh giá calibration của TFM cho **phân loại với nhiễu nhãn**; nhưng do nhánh bất định đang có nhiều bài, cần tra lại trước khi làm |

Không thêm gap mới cho chủ đề này ở vòng tra này. Chủ đề chưa có thư mục `ideas/`, nên không có file idea nào bị ảnh hưởng.
