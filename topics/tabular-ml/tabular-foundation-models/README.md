---
title: "Chủ đề: Foundation model cho dữ liệu bảng và LLM trên bảng"
type: topic
topic: tabular-ml/tabular-foundation-models
status: active
owner:
date: 2026-12-22
---

# Foundation model cho dữ liệu bảng (tabular foundation model)

- **Tabular foundation model (TFM):** mô hình được huấn luyện trước một lần rồi dùng cho nhiều bảng dữ liệu mới (hàng là mẫu, cột là đặc trưng) mà không cần huấn luyện lại. Dòng chính hiện nay dùng **in-context learning (ICL)**: đưa toàn bộ tập train vào làm ngữ cảnh, mô hình dự đoán nhãn cho tập test trong một lần forward pass, không cập nhật trọng số. TabPFN mở đầu hướng này với **prior-data fitted network (PFN)**: huấn luyện trên hàng triệu bảng tổng hợp sinh từ một phân phối tiên nghiệm (prior), để xấp xỉ suy luận Bayes.
- **LLM trên bảng:** dùng mô hình ngôn ngữ lớn (LLM) để dự đoán trên bảng bằng cách **serialization** (chuyển mỗi hàng thành chuỗi văn bản, ví dụ "Tuổi là 42. Nghề là kỹ sư."), rồi prompt hoặc fine-tune. LLM tận dụng được tên cột và kiến thức có sẵn, nhưng dễ dính **memorization** (thuộc lòng dataset công khai lúc pretrain).
- **Đối thủ chuẩn:** **GBDT** (gradient-boosted decision trees, như XGBoost, CatBoost, LightGBM), vốn là lựa chọn mạnh nhất cho dữ liệu bảng trong nhiều năm.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22 (web search và arXiv API), chủ yếu đọc abstract. Các arXiv ID trong bảng đã được đối chiếu tiêu đề và ngày đăng qua arXiv API ngày 2026-12-22, trừ chỗ ghi "(chưa xác minh)". Số liệu trong bảng là số tác giả tự báo cáo trong abstract.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| TFM nền tảng | [TabPFN, arXiv 2207.01848](https://arxiv.org/abs/2207.01848) (đăng 2022, ICLR 2023 theo hiểu biết chung, chưa xác minh venue) | Transformer học ICL trên bảng tổng hợp, phân loại bảng nhỏ trong chưa tới một giây, không cần tinh chỉnh siêu tham số |
| TFM nền tảng | [TabPFN v2: Hollmann et al., Nature 637 (2025)](https://www.nature.com/articles/s41586-024-08328-6) | Theo abstract Nature: vượt các phương pháp trước trên dataset tới 10.000 mẫu; trong một thiết lập phân loại, chạy 2,8 giây vẫn hơn ensemble baseline mạnh nhất được tune 4 giờ |
| TFM thế hệ mới | [TabPFN-2.5, arXiv 2511.08667](https://arxiv.org/abs/2511.08667) (báo cáo kỹ thuật của Prior Labs) | Tới 50.000 mẫu và 2.000 đặc trưng (gấp 20 lần số ô so với v2). Tự báo cáo dẫn đầu TabArena, ngang AutoGluon 1.4 tune 4 giờ. Có distillation sang MLP hoặc tree ensemble. Chưa thấy đánh giá độc lập trong nguồn đã tra |
| TFM thế hệ mới | [TabICL, ICML 2025, arXiv 2502.05564](https://arxiv.org/abs/2502.05564) | Giải bài toán bảng lớn: pretrain trên bảng tổng hợp tới 60K mẫu, xử lý được tới 500K mẫu, trong khi TabPFN v2 mạnh tới khoảng 10K |
| TFM thế hệ mới | [TabDPT, NeurIPS 2025, arXiv 2410.18164](https://arxiv.org/abs/2410.18164); [Mitra, NeurIPS 2025, arXiv 2510.21204](https://arxiv.org/abs/2510.21204); [LimiX, arXiv 2509.03505](https://arxiv.org/abs/2509.03505) | TabDPT pretrain trên **dữ liệu thật** kết hợp retrieval. Mitra cho rằng thiết kế prior tổng hợp quan trọng hơn kiến trúc. LimiX mô hình hóa phân phối đồng thời của biến và missingness (dữ liệu thiếu) |
| LLM trên bảng | [TabLLM, AISTATS 2023, arXiv 2210.10723](https://arxiv.org/abs/2210.10723) (venue chưa xác minh) | Serialization hàng thành văn bản, zero-shot và few-shot. Cạnh tranh với GBDT ở chế độ rất ít mẫu |
| LLM trên bảng | [TabuLa-8B, NeurIPS 2024, arXiv 2406.12031](https://arxiv.org/abs/2406.12031) | Fine-tune Llama trên kho bảng lớn trích từ TabLib, có lọc chất lượng bảng |
| LLM trên bảng | [TabLens, arXiv 2605.24417](https://arxiv.org/abs/2605.24417); [LLMs as Universal Predictors?, arXiv 2508.17391](https://arxiv.org/abs/2508.17391) | TabLens (91 dataset + 8 dataset công nghiệp): dưới một ngưỡng độ phức tạp, zero-shot tương đương khoảng 16 mẫu có nhãn; tên cột thật và mô tả tác vụ phải đi cùng nhau mới có ích; cột văn bản tự do thì zero-shot LLM hơn TabPFN-3 Plus 16-shot. 2508.17391: LLM tốt ở phân loại ít dữ liệu, kém ở hồi quy và phân cụm |
| Memorization | [Elephants Never Forget, COLM 2024, arXiv 2404.06209](https://arxiv.org/abs/2404.06209); [arXiv 2510.20351](https://arxiv.org/abs/2510.20351) | GPT-3.5/GPT-4 thuộc lòng nguyên văn nhiều dataset bảng phổ biến, và làm tốt hơn trên dataset đã thấy. 2510.20351 đề xuất khung đo contamination bằng truy vấn có biến đổi dữ liệu (tiêu đề v1: "Evaluating Latent Knowledge of Public Tabular Datasets in LLMs"; v4: "When Large Language Models Know the Table") |
| Benchmark | [McElfresh et al., NeurIPS 2023 D&B, arXiv 2305.02997](https://arxiv.org/abs/2305.02997); [TALENT, arXiv 2407.00956](https://arxiv.org/abs/2407.00956) | 19 thuật toán × 176 dataset: tranh luận "NN vs GBDT" bị thổi phồng, nhiều dataset chênh lệch nhỏ. TALENT (300+ dataset): GBDT vẫn là baseline rất mạnh, nhưng mô hình pretrained nay ngang hoặc vượt |
| Benchmark | [TabArena, NeurIPS 2025 D&B spotlight, arXiv 2506.16791](https://arxiv.org/abs/2506.16791); [BeyondArena, NeurIPS 2026 D&B, arXiv 2606.30410](https://arxiv.org/abs/2606.30410) | TabArena là benchmark "sống" (living, cập nhật liên tục). BeyondArena (11 mô hình, 142 dataset): TFM mã nguồn mở cạnh tranh hoặc vượt trội tới 100k hàng, nhưng tree-based và deep learning truyền thống vẫn thắng trên dữ liệu grouped (theo nhóm) hoặc lớn |
| Giới hạn | [Ensembling TFMs, arXiv 2605.18696](https://arxiv.org/abs/2605.18696); [Test-time compute cho TFM, arXiv 2610.12005](https://arxiv.org/abs/2610.12005); [UQ của TFM, arXiv 2606.01427](https://arxiv.org/abs/2606.01427) | 6 TFM gần như dư thừa nhau (Q-statistic trung bình 0,961); ensemble tốt nhất chỉ +0,18% accuracy với 253 lần compute (153 task OpenML). Test-time compute: adaptation chỉ train 0,003–0,03% tham số mà ngang full fine-tune. 2606.01427 so khả năng định lượng bất định (uncertainty quantification) của TabPFN v2.5 với Gaussian process |
| Bảo mật | Tab-MIA, ICLR 2026 (OpenReview, chưa xác minh) | Benchmark membership inference (đoán một bản ghi có trong dữ liệu huấn luyện không) cho dữ liệu bảng trong LLM |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **TabArena (2506.16791)**: benchmark chuẩn hiện nay, có code và leaderboard. Phân tích kỹ giúp nắm giao thức đánh giá (validation, tuning, ensembling) trước khi đo bất cứ thứ gì.
2. **TabLens (2605.24417)**: gần nhất với hướng LLM trên bảng có ngân sách nhỏ. Các điều kiện "tên cột + mô tả tác vụ" là chỗ dễ mở rộng sang tiếng Việt (TB2).
3. **Elephants Never Forget (2404.06209)**: nền cho mọi gap về contamination (TB1). Có package `tabmemcheck` để tái dùng.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API `/notes/search` với `venueid=ICLR.cc/2027/Conference/Submission` và `venueid=aclweb.org/ACL/ARR/2026/October/Submission` (truy vấn ở [gaps.md](gaps.md), mục C). Có thử arXiv API nhưng bị lỗi HTTP 429 suốt phiên tra, nên bảng chưa có preprint arXiv. Forum id lấy từ kết quả API; venue ghi theo trường `venue` của note. Bài ẩn danh, không ghi tác giả. Chỉ đọc title và abstract. **Chưa qua bình duyệt: nội dung, số liệu và kết quả review đều có thể đổi.** Số liệu là số tác giả tự báo cáo trong abstract. Ghi chú: TFM là nhánh rất đông ở ICLR 2027 (trong 6 truy vấn, 87 bài khác nhau có "tabular" hoặc "table" trong title, 46 bài trong đó nhắc thẳng tabular foundation model, tabular in-context learning hoặc PFN), bảng chỉ chọn bài gần gap nhất.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Kiểm toán dữ liệu pretrain | [Dataset Inference for TFMs](https://openreview.net/forum?id=mZ3FfjH6Gm) | ICLR 2027 submission, đang review | Phương pháp dataset inference đầu tiên cho TFM (theo tác giả): từ API hộp đen, đoán một dataset có nằm trong kho pretrain không. Từng tín hiệu riêng yếu, gộp nhiều tín hiệu đạt tới 0.988 ROC-AUC tùy TFM; phân tích ảnh hưởng của thành phần dữ liệu pretrain, cỡ mô hình, dữ liệu thật hay tổng hợp |
| LLM trên bảng | [TabLens](https://openreview.net/forum?id=QnMKpNikEu) | ICLR 2027 submission, đang review | Cùng tên và mô tả (91 dataset + 8 dataset công nghiệp có cột văn bản tự do) với TabLens arXiv 2605.24417 trong bảng trên; phát hiện chính như đã ghi ở đó |
| LLM vs TFM vs GBDT | [When Does Training Beat Prompting on Tabular Data?](https://openreview.net/forum?id=DtmtCHOOkz) | ICLR 2027 submission, đang review | Điểm giao đường học (crossover) giữa LLM được prompt, TFM và mô hình cổ điển, 18 dataset, 8–2.048 nhãn. CatBoost so với GPT-4.1-mini 32-shot: vị trí crossover giữ được 57.8% qua bootstrap, nhưng việc "có crossover" giữ được 99.45%; kết luận đổi theo mô hình LLM |
| Cột văn bản | [LATTE](https://openreview.net/forum?id=ee5VY7QruR) | ICLR 2027 submission, đang review | Giao diện LLM–bảng quan trọng ngang chính LLM: đọc từng ô thì Qwen3-0.6B còn hơn Qwen3-8B. Serialization theo hàng, lấy lớp giữa, pooling theo cột, cộng đặc trưng bỏ qua LLM cho số. Ghép với TFM: hơn baseline mạnh nhất ở 89% split trên 100 bảng, hạng nhất trên STRABLE (108 dataset) |
| Cột văn bản | [TACIT (Ask Before You Embed)](https://openreview.net/forum?id=LpDCykEqha) | ARR Oct 2026 submission (công khai trên OpenReview) | Phần lớn mất mát của TFM trên bảng có cột văn bản nằm ở bước embedding "mù" (không biết cột đích, phần còn lại của hàng). Embedder làm theo chỉ dẫn mã hóa từng ô cùng tên cột đích và cả hàng, dùng cùng không gian để chọn hàng context: trên 250 bảng, TabICLv2 tăng 4.3 AUC (phân loại) và 13.5 điểm R² (hồi quy), TabPFN-2.5 tăng 10.1, không huấn luyện tham số nào |
| Bất định | [Conformal Prediction for TFMs (C-USIM)](https://openreview.net/forum?id=cApNDMz8M6) | ICLR 2027 submission, đang review | Conformal theo vùng mật độ cao cho hồi quy với TabPFN, TabICL; cải thiện coverage biên và coverage có điều kiện; với ngân sách cố định, dành thêm mẫu cho calibration có thể tốt hơn |
| Bất định | [What Source Calibration Buys Under Real Tabular Shift](https://openreview.net/forum?id=k175N2ctV1) | ICLR 2027 submission, đang review | Dịch chuyển thật (US Census, wine, UCI) phá bảo đảm coverage conformal của TFM; báo cáo theo mức danh nghĩa là lạc quan; đề xuất đối chứng "width-matched" |
| LLM và bất định | [When LLM Confidence Fails](https://openreview.net/forum?id=djpBhStyNj) | ICLR 2027 submission, đang review | 3 họ LLM, 9 tác vụ lâm sàng nhị phân, hơn 16.000 hồ sơ: confidence tự nói của LLM là tín hiệu yếu về đúng/sai; AUROC classifier 0.806 vẫn có thể đi cùng confidence không mang thông tin; đề xuất calibrator bên ngoài |
| Quy mô và dịch chuyển | [A Controlled Study of Scaling Training Data in Tabular ML](https://openreview.net/forum?id=7HPFlaMcTZ) | ICLR 2027 submission, đang review | 8 dataset tới 10 triệu mẫu, có dịch chuyển phân phối: TFM khác nhau nhiều giữa các phiên bản; với dịch chuyển mạnh, thêm mẫu validation vào context không ngăn OOD suy giảm |
| Benchmark | [ProxyBench](https://openreview.net/forum?id=KfpQmoI5FM) | ICLR 2027 submission, đang review | 134 tác vụ trên 90 bảng công khai, chọn bằng data fingerprint bảo toàn riêng tư để giống benchmark doanh nghiệp nội bộ; thứ hạng 11 mô hình tương quan Spearman với benchmark nội bộ cao hơn các benchmark mở |

## Liên hệ với chủ đề khác
- [time-series-foundation-models](../../time-series/time-series-foundation-models/README.md): cùng mô hình ICL trên dữ liệu số, cùng vấn đề rò rỉ giữa dữ liệu pretrain và benchmark.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): TFM học hoàn toàn từ prior tổng hợp; contamination của LLM trên bảng là một trường hợp của data contamination.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): serialization và tên cột tiếng Việt (TB2).
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md), [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): membership inference trên dữ liệu bảng.
