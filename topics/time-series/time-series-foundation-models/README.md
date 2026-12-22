---
title: "Chủ đề: Foundation model cho chuỗi thời gian"
type: topic
topic: time-series/time-series-foundation-models
status: active
owner:
date: 2026-12-22
---

# Foundation model cho chuỗi thời gian (time series foundation model)

- **Time series foundation model (TSFM):** mô hình được pretrain trên kho chuỗi thời gian lớn, nhiều miền, rồi dự báo **zero-shot** (dự báo cho chuỗi mới mà không huấn luyện thêm). Ví dụ: Chronos, TimesFM, Moirai, Lag-Llama, TimeGPT, Time-MoE, TiRex. Nhiều mô hình cho **dự báo xác suất (probabilistic forecasting)**: trả về phân vị (quantile) hoặc mẫu đường đi (sample path) thay vì một giá trị.
- **LLM cho chuỗi thời gian:** tái dùng LLM văn bản đã pretrain (ví dụ Time-LLM) để dự báo. Hướng này bị chất vấn mạnh từ 2024: bỏ phần LLM đi thì kết quả không kém hơn.
- **Rò rỉ dữ liệu (data leakage) khi đánh giá:** dataset công khai vừa nằm trong kho pretrain vừa nằm trong benchmark, hoặc chuỗi train và chuỗi test trùng khoảng thời gian và tương quan với nhau (cùng chịu một cú sốc như COVID-19). Khi đó điểm zero-shot bị thổi phồng.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22 (web search và arXiv API), chủ yếu đọc abstract. Các arXiv ID đã được đối chiếu tiêu đề và ngày đăng qua arXiv API ngày 2026-12-22, trừ chỗ ghi "(chưa xác minh)". Số liệu là số tác giả tự báo cáo trong abstract.

Thuật ngữ metric: **MASE** (mean absolute scaled error, sai số tuyệt đối chia cho sai số của dự báo naive); **WQL** (weighted quantile loss, đo chất lượng dự báo phân vị); **seasonal naive** (lấy giá trị cùng kỳ chu kỳ trước làm dự báo).

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| TSFM thế hệ đầu (2023–2024) | [TimeGPT-1, arXiv 2310.03589](https://arxiv.org/abs/2310.03589); [Lag-Llama, arXiv 2310.08278](https://arxiv.org/abs/2310.08278); [TimesFM, arXiv 2310.10688](https://arxiv.org/abs/2310.10688) | TimeGPT tự nhận là foundation model đầu tiên cho chuỗi thời gian (mô hình đóng). Lag-Llama: decoder-only, dùng lag làm covariate, dự báo xác suất đơn biến, mã mở. TimesFM: patched-decoder, zero-shot gần bằng mô hình supervised trên từng dataset |
| TSFM thế hệ đầu | [Chronos, arXiv 2403.07815](https://arxiv.org/abs/2403.07815); [Moirai, arXiv 2402.02592](https://arxiv.org/abs/2402.02592) | Chronos: lượng tử hóa giá trị thành token, huấn luyện kiến trúc T5 (20M–710M tham số) bằng cross-entropy, thêm dữ liệu tổng hợp từ Gaussian process. Moirai: một mô hình cho nhiều tần suất và số biến tùy ý |
| Mở rộng quy mô | [Time-MoE, ICLR 2025, arXiv 2409.16040](https://arxiv.org/abs/2409.16040) | Mixture-of-experts (chỉ kích hoạt một phần "chuyên gia" mỗi bước) để lên tỷ tham số mà giảm chi phí suy luận |
| Thế hệ mới (2025) | [TiRex, NeurIPS 2025, arXiv 2505.23719](https://arxiv.org/abs/2505.23719); [Chronos-2, arXiv 2510.15821](https://arxiv.org/abs/2510.15821); [Moirai 2.0, arXiv 2511.11698](https://arxiv.org/abs/2511.11698) | TiRex dùng xLSTM thay Transformer. Chronos-2: group attention cho đa biến và covariate, tự báo cáo SOTA trên fev-bench, GIFT-Eval, Chronos Benchmark II. Moirai 2.0: decoder-only, quantile loss, corpus 36M chuỗi, "ít hơn là tốt hơn" |
| Hoài nghi LLM | [Time-LLM, ICLR 2024, arXiv 2310.01728](https://arxiv.org/abs/2310.01728); [Are Language Models Actually Useful for Time Series Forecasting?, NeurIPS 2024 spotlight, arXiv 2406.16964](https://arxiv.org/abs/2406.16964) | Time-LLM "reprogram" LLM cho dự báo. Tan et al. ablation ba phương pháp LLM-based: bỏ LLM hoặc thay bằng một lớp attention không làm kém đi, thường còn tốt hơn; LLM pretrained không hơn mô hình train từ đầu |
| Benchmark | [GIFT-Eval, arXiv 2410.10393](https://arxiv.org/abs/2410.10393); [fev-bench, NeurIPS 2026, arXiv 2509.26468](https://arxiv.org/abs/2509.26468) | GIFT-Eval: 23 dataset, hơn 144.000 chuỗi, 177 triệu điểm, 7 miền, 10 tần suất; kèm kho pretrain "không rò rỉ" khoảng 230 tỷ điểm. fev-bench: 100 task (46 task có covariate), win rate và skill score có khoảng tin cậy bootstrap |
| Rò rỉ khi đánh giá | [Rethinking Evaluation... (Un)known Information Leakage, arXiv 2510.13654](https://arxiv.org/abs/2510.13654) (tiêu đề bản đầu: "Challenges and Requirements for Benchmarking Time Series Foundation Models") | Hai loại rò rỉ: trùng mẫu train-test do tái dùng dataset công khai, và chồng lấn thời gian giữa chuỗi tương quan. Kêu gọi giao thức đánh giá mới |
| Benchmark sống và sau ngày phát hành | [LiveHouse-TS, arXiv 2608.17299](https://arxiv.org/abs/2608.17299); [CaFE, arXiv 2610.26251](https://arxiv.org/abs/2610.26251); [UseCast, arXiv 2612.07139](https://arxiv.org/abs/2612.07139) | LiveHouse-TS đánh giá prequential (dự báo rồi chấm trên dữ liệu tương lai thật), 11 miền, 17 dataset: thứ hạng tĩnh bị xáo trộn mạnh. CaFE làm mới tập đánh giá theo 8 đặc trưng cấu trúc. UseCast: 55 task có cửa sổ đánh giá nằm hoàn toàn trong 2026; TSFM có WQL khoảng một nửa seasonal naive nhưng chỉ thành công 15–21% cửa sổ, so với 21% của seasonal naive |

Ghi chú về rò rỉ trong chính các bài mô hình: một snippet search nói báo cáo Chronos-2 thừa nhận kho huấn luyện chồng lấn một phần với phần train của vài dataset GIFT-Eval (chưa xác minh, cần mở toàn văn 2510.15821).

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Rethinking Evaluation... Information Leakage (2510.13654)**: nêu rõ hai loại rò rỉ nhưng là bài lập luận. Là điểm tựa để thiết kế thí nghiệm đo độ lớn rò rỉ (TS2).
2. **Are Language Models Actually Useful for Time Series Forecasting? (2406.16964)**: bài phản biện chuẩn mực, thiết kế ablation đơn giản, dễ tái lập trên GPU nhỏ.
3. **UseCast (2612.07139)**: mới nhất (12/2026), dùng cửa sổ đánh giá sau ngày phát hành mô hình. Khuôn mẫu cho benchmark dữ liệu Việt Nam (TS1).

## Liên hệ với chủ đề khác
- [tabular-foundation-models](../../tabular-ml/tabular-foundation-models/README.md): cùng tư duy ICL và pretrain trên dữ liệu tổng hợp; cùng vấn đề rò rỉ pretrain ↔ benchmark.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): Chronos và Chronos-2 dựa vào dữ liệu tổng hợp; data contamination ở LLM là bài toán anh em của leakage ở TSFM.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): cùng mối lo về benchmark tĩnh bị tối ưu quá mức.
