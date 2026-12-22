---
title: "Chủ đề: Dữ liệu tổng hợp, chọn lọc dữ liệu và contamination cho LLM"
type: topic
topic: data-centric-ai/synthetic-data
status: active
owner:
date: 2026-12-22
---

# Dữ liệu tổng hợp, chọn lọc dữ liệu và contamination

- **Synthetic data (dữ liệu tổng hợp):** dữ liệu huấn luyện do LLM sinh ra, ví dụ instruction tự sinh để fine-tune, "sách giáo khoa" tổng hợp, hay **rephrasing** (viết lại văn bản web thành dạng khác như hỏi-đáp, tóm tắt) để pretrain.
- **Model collapse:** hiện tượng mô hình suy thoái khi huấn luyện lặp đi lặp lại trên dữ liệu do thế hệ mô hình trước sinh ra. Phần đuôi (tail, các mẫu hiếm) của phân phối gốc biến mất dần.
- **Data quality filtering và data selection:** chọn tài liệu tốt từ kho web khổng lồ, thường bằng một **classifier chất lượng** (mô hình phân loại chấm điểm "giá trị giáo dục" hay "giống dữ liệu tốt"), như FineWeb-Edu hay DCLM-Baseline.
- **Data contamination (nhiễm dữ liệu):** dữ liệu test của benchmark lọt vào dữ liệu huấn luyện, làm điểm bị thổi phồng.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22 (web search và arXiv API), chủ yếu đọc abstract. Các arXiv ID đã được đối chiếu tiêu đề và ngày đăng qua arXiv API ngày 2026-12-22, trừ chỗ ghi "(chưa xác minh)". Số liệu là số tác giả tự báo cáo trong abstract.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Sinh dữ liệu cho fine-tune | [Self-Instruct, ACL 2023, arXiv 2212.10560](https://arxiv.org/abs/2212.10560); [Magpie, arXiv 2406.08464](https://arxiv.org/abs/2406.08464) | Self-Instruct: mô hình tự sinh instruction để tự fine-tune. Magpie: tổng hợp dữ liệu alignment bằng cách prompt LLM đã align "không có gì" (chỉ template đầu lượt người dùng) |
| Sinh dữ liệu cho pretrain | [Textbooks Are All You Need (phi-1), arXiv 2306.11644](https://arxiv.org/abs/2306.11644) | Mô hình code 1,3B tham số, 6B token web "chất lượng sách giáo khoa" + 1B token sách và bài tập do GPT-3.5 sinh, đạt pass@1 50,6% HumanEval và 55,5% MBPP |
| Sinh dữ liệu cho pretrain | [Nemotron-CC, ACL 2025, arXiv 2412.02595](https://arxiv.org/abs/2412.02595); [BeyondWeb, arXiv 2508.10975](https://arxiv.org/abs/2508.10975); [FinePhrase / How Can We Synthesize High-Quality Pretraining Data?, COLM 2026, arXiv 2604.13977](https://arxiv.org/abs/2604.13977) | Nemotron-CC: lọc mạnh kiểu FineWeb-Edu/DCLM bỏ tới 90% dữ liệu, nên kết hợp ensemble classifier với rephrasing để giữ lượng token. BeyondWeb (8B, 180B token): hơn RedPajama và Nemotron-Synth +7,1 điểm, huấn luyện nhanh tới 7,7 lần so với web mở (theo snippet search). FinePhrase: sinh hơn 1.000 tỷ token để so sánh có kiểm soát; định dạng có cấu trúc (bảng, bài toán, FAQ, tutorial) tốt nhất |
| Model collapse | [The Curse of Recursion, arXiv 2305.17493](https://arxiv.org/abs/2305.17493); [Shumailov et al., Nature 631 (2024)](https://www.nature.com/articles/s41586-024-07566-y) | Huấn luyện đệ quy trên dữ liệu sinh ra làm mất phần đuôi phân phối, xảy ra ở GMM, VAE và LLM. Bản Nature có đính chính năm 2025 (một phương trình), theo kết quả search không đổi kết luận |
| Model collapse | [Is Model Collapse Inevitable?, ICML 2024, arXiv 2404.01413](https://arxiv.org/abs/2404.01413) (venue theo trang ICML trong kết quả search); [Collapse or Thrive?, arXiv 2410.16713](https://arxiv.org/abs/2410.16713); [Strong Model Collapse, arXiv 2410.04840](https://arxiv.org/abs/2410.04840) | **Thay thế** dữ liệu thật bằng dữ liệu sinh thì collapse; **tích lũy** (giữ dữ liệu thật, cộng dồn dữ liệu sinh) thì tránh được. 2410.16713 xét kịch bản trung gian. Strong Model Collapse: trong thiết lập hồi quy, chỉ 1% dữ liệu tổng hợp vẫn có thể gây collapse |
| Model collapse: giảm thiểu | [How Bad is Training on Synthetic Data?, arXiv 2404.05090](https://arxiv.org/abs/2404.05090); [MGT detection prevents model collapse, arXiv 2502.15654](https://arxiv.org/abs/2502.15654) | 2404.05090: chỉ dùng dữ liệu tổng hợp thì không tránh được collapse; trộn với dữ liệu thật thì có ngưỡng tối đa dữ liệu tổng hợp. 2502.15654: dùng detector văn bản do máy sinh (machine-generated text) để resample, ưu tiên nội dung người viết; thử trên GPT-2 và SmolLM2 (124M–1,7B) |
| Lọc và chọn dữ liệu | [FineWeb / FineWeb-Edu, arXiv 2406.17557](https://arxiv.org/abs/2406.17557); [DataComp-LM, arXiv 2406.11794](https://arxiv.org/abs/2406.11794) | FineWeb 15T token từ 96 snapshot Common Crawl; FineWeb-Edu 1,3T token văn bản giáo dục, tăng mạnh MMLU và ARC. DCLM: kho chuẩn 240T token, thí nghiệm ở quy mô 412M–7B; lọc bằng mô hình là then chốt; DCLM-Baseline 7B đạt 64% MMLU 5-shot với 2,6T token |
| Lọc đa ngôn ngữ | [FineWeb2, arXiv 2506.20920](https://arxiv.org/abs/2506.20920); [FineWeb2-HQ, NeurIPS 2025 D&B, arXiv 2502.10361](https://arxiv.org/abs/2502.10361); [Cross-lingual quality classifiers, DATA-FM @ ICLR 2026, arXiv 2604.20549](https://arxiv.org/abs/2604.20549) | FineWeb2: một pipeline thích nghi cho mọi ngôn ngữ. FineWeb2-HQ: lọc bằng mô hình cho 20 ngôn ngữ, có tiếng Việt (theo snippet: tập tiếng Việt khoảng 4,0M tài liệu, 59GB, chưa xác minh trên trang dataset). 2604.20549: tín hiệu chất lượng trong không gian embedding có nhất quán giữa ngôn ngữ không, để ngôn ngữ giàu tài nguyên "bao cấp" bộ lọc cho ngôn ngữ ít tài nguyên |
| Sinh dữ liệu cho ngôn ngữ ít tài nguyên | [A Rigorous Evaluation of LLM Data Generation Strategies for Low-Resource Languages, EMNLP 2025, arXiv 2506.12158](https://arxiv.org/abs/2506.12158) | 11 ngôn ngữ, 3 tác vụ, 4 LLM mở: demo bằng ngôn ngữ đích + LLM tự sửa thu hẹp khoảng cách với dữ liệu thật xuống còn 5% ở một số thiết lập; prompt khéo giảm ưu thế của LLM lớn |
| Contamination | [Time Travel in LLMs, ICLR 2024 spotlight, arXiv 2308.08493](https://arxiv.org/abs/2308.08493); [Proving Test Set Contamination, arXiv 2310.17623](https://arxiv.org/abs/2310.17623) | Phát hiện contamination ở mức từng mẫu rồi suy ra mức cả tập. Oren et al.: chứng minh contamination có bảo đảm thống kê mà không cần dữ liệu pretrain hay trọng số |
| Contamination: tổng quan | [Benchmark Data Contamination survey, arXiv 2406.04244](https://arxiv.org/abs/2406.04244); [A Survey on Data Contamination for LLMs, arXiv 2502.14425](https://arxiv.org/abs/2502.14425) | Hệ thống hóa vấn đề contamination và phương pháp phát hiện; 2502.14425 chia phương pháp theo mức truy cập mô hình (ví dụ white-box cần truy cập kiến trúc hoặc dữ liệu train, theo snippet search) |
| Tổng quan synthetic data | [Best Practices and Lessons Learned on Synthetic Data, COLM 2024, arXiv 2404.07503](https://arxiv.org/abs/2404.07503) | Tổng quan ứng dụng, thách thức và hướng nghiên cứu của dữ liệu tổng hợp |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **FineWeb (2406.17557)**: tài liệu hóa đầy đủ từng lựa chọn lọc và có code, là khuôn để dựng bộ lọc tiếng Việt (SD1).
2. **Is Model Collapse Inevitable? (2404.01413)**: thiết lập replace và accumulate rõ ràng, dễ tái lập ở quy mô nhỏ cho vòng lặp fine-tune tiếng Việt (SD2).
3. **A Rigorous Evaluation of LLM Data Generation Strategies for Low-Resource Languages (2506.12158)**: gần nhất với bối cảnh nhóm (LLM mở, ngôn ngữ ít tài nguyên, chi phí thấp).

## Liên hệ với chủ đề khác
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): dữ liệu pretrain và fine-tune tiếng Việt (SD1, SD2, SD4).
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): LLM làm giám khảo thường được dùng để lọc dữ liệu tổng hợp.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): dữ liệu suy luận tổng hợp có đáp án kiểm chứng được.
- [tabular-foundation-models](../../tabular-ml/tabular-foundation-models/README.md), [time-series-foundation-models](../../time-series/time-series-foundation-models/README.md): pretrain trên prior tổng hợp; contamination và rò rỉ benchmark ở dữ liệu bảng và chuỗi thời gian.
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): membership inference và phát hiện contamination dùng chung kỹ thuật.
