---
title: "Chủ đề: Generative recommendation và LLM làm recommender"
type: topic
topic: recommender-systems/generative-recommendation
status: active
owner:
date: 2026-12-23
---

# Generative recommendation và LLM làm recommender

- **Generative recommendation (GR):** thay vì nhúng người dùng và item vào cùng không gian rồi tìm láng giềng gần nhất (ANN, approximate nearest neighbor), mô hình sinh tự hồi quy (autoregressive) định danh của item tiếp theo. TIGER (NeurIPS 2023) là bài mở đầu kiểu này.
- **Semantic ID (SID):** định danh item là một bộ vài mã rời rạc, lượng tử hóa từ embedding nội dung (tiêu đề, mô tả, ảnh), thường bằng RQ-VAE (residual-quantized variational autoencoder). Item giống nhau có tiền tố mã giống nhau, nên về lý thuyết mô hình tổng quát được sang item mới. *Collision* là khi hai item trùng cùng một SID.
- **LLM làm recommender (LLM-as-RS):** dùng LLM văn bản để xếp hạng hoặc sinh item, qua prompt (zero-shot), fine-tune (TALLRec), hoặc thêm token SID vào từ vựng LLM (LC-Rec). **Scaling law cho recsys:** chất lượng tăng theo lũy thừa của compute hay số tham số, như HSTU của Meta và OneRec của Kuaishou báo trong môi trường công nghiệp.
- **Cold-start và rò rỉ dữ liệu:** *cold-start* là người dùng hoặc item mới chưa có tương tác. *Benchmark leakage* là khi LLM đã thấy bộ dữ liệu benchmark (MovieLens, Amazon Reviews) trong lúc pretrain, nên điểm số bị thổi phồng.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, và metadata cùng abstract lấy từ arXiv API cho từng ID). Chỉ đọc abstract, chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [P5, arXiv 2203.13366](https://arxiv.org/abs/2203.13366) (RecSys 2022) | Đưa mọi tác vụ gợi ý về dạng văn bản, một mô hình ngôn ngữ cho nhiều tác vụ. Là bài trước 2023, để làm mốc |
| Nền tảng SID | [TIGER, arXiv 2305.05065](https://arxiv.org/abs/2305.05065) (NeurIPS 2023); [Better Generalization with Semantic IDs, arXiv 2306.08121](https://arxiv.org/abs/2306.08121) (2023) | TIGER: seq2seq sinh SID của item kế tiếp, tác giả nói tốt hơn SOTA và tổng quát tốt hơn cho item chưa có tương tác. 2306.08121: thay ID băm ngẫu nhiên bằng SID trong mô hình ranking để giúp item đuôi dài và item mới |
| LLM làm recommender | [TALLRec, arXiv 2305.00447](https://arxiv.org/abs/2305.00447) (RecSys 2023); [LLMs are Zero-Shot Rankers, arXiv 2305.08845](https://arxiv.org/abs/2305.08845) (ECIR 2024); [LC-Rec, arXiv 2311.09049](https://arxiv.org/abs/2311.09049) (ICDE 2024); [LLaRA, arXiv 2312.02445](https://arxiv.org/abs/2312.02445) (2023) | Fine-tune nhẹ LLM cho gợi ý; LLM xếp hạng ứng viên theo lịch sử; LC-Rec đưa token chỉ mục item vào LLM để gộp ngữ nghĩa cộng tác (collaborative) với ngữ nghĩa ngôn ngữ; LLaRA kết hợp ID và văn bản trong prompt |
| Scaling công nghiệp | [HSTU, arXiv 2402.17152](https://arxiv.org/abs/2402.17152) (ICML 2024); [Wukong, arXiv 2403.02545](https://arxiv.org/abs/2403.02545) (2024) | HSTU: NDCG hơn baseline tới 65,8%, mô hình 1,5 nghìn tỉ tham số tăng 12,4% trong A/B test online, chất lượng tăng theo lũy thừa của compute qua ba bậc độ lớn. Wukong: kiến trúc xếp chồng factorization machine để có scaling law |
| GR đầu-cuối | [OneRec, arXiv 2502.18965](https://arxiv.org/abs/2502.18965) (2025); [OneRec Technical Report, arXiv 2506.13695](https://arxiv.org/abs/2506.13695) (2025); [OneRec-V2, arXiv 2508.20900](https://arxiv.org/abs/2508.20900) (2025) | Một mô hình sinh thay chuỗi retrieve-rồi-rank, dùng MoE thưa và DPO với reward model. Triển khai ở Kuaishou, tăng 1,6% watch-time. V2 nêu 97,66% tài nguyên của V1 tốn cho mã hóa chuỗi thay vì sinh |
| Scaling trên dữ liệu công khai | [MiniOneRec, arXiv 2510.24431](https://arxiv.org/abs/2510.24431) (2025); [GR với SID nhìn từ scaling, arXiv 2509.25522](https://arxiv.org/abs/2509.25522) (KDD 2026) | MiniOneRec: framework mở, SID từ RQ-VAE, post-train Qwen 0,5B–7B trên Amazon Review, loss giảm đều khi tăng cỡ. 2509.25522: GR dùng SID bão hòa nhanh khi phóng to encoder, tokenizer, hay chính mô hình; nút thắt là SID chứa được ít thông tin ngữ nghĩa; LLM-as-RS scale tốt hơn |
| Scaling LLM cho recsys | [Principled Synthetic Data, arXiv 2602.07298](https://arxiv.org/abs/2602.07298) (ICML 2026); [Generalizable and Efficient Large-Scale GR, arXiv 2605.23312](https://arxiv.org/abs/2605.23312) (RecSys 2026) | 2602.07298: dữ liệu tổng hợp có giáo trình cho continual pretraining; lần đầu thấy power-law cho LLM trong recsys; SASRec học trên dữ liệu tổng hợp tăng 130% recall@100 so với dữ liệu thật. 2605.23312: phóng từ 2M lên 1B tham số, scaling khác nhau theo tác vụ, có tác vụ chạm trần |
| Cold-start | [SpecGR, arXiv 2410.02939](https://arxiv.org/abs/2410.02939) (AAAI 2026 oral); [Purely Semantic Indexing, arXiv 2509.16446](https://arxiv.org/abs/2509.16446) (2025); [GenRecEdit, arXiv 2603.14259](https://arxiv.org/abs/2603.14259) (2026) | SpecGR cho thấy GR chủ yếu sinh item đã thấy khi train, đề xuất drafter đề cử item mới và GR làm verifier. 2509.16446 bỏ token phân biệt không ngữ nghĩa ở cuối SID, cải thiện cold-start. GenRecEdit: độ chính xác trên item cold-start có thể gần 0; dùng model editing chèn item mới không cần train lại |
| Cold-start, kiểm chứng lại | [Cold-Starts in GR: A Reproducibility Study, arXiv 2603.29845](https://arxiv.org/abs/2603.29845) (2026; kết quả tìm kiếm ghi SIGIR 2026, trang arXiv không ghi); [Can GR Reach Cold Items?, arXiv 2607.21101](https://arxiv.org/abs/2607.21101) (2026) | 2603.29845 tách cỡ mô hình, thiết kế định danh, chiến lược train; kết quả tìm kiếm tóm tắt rằng định danh dạng văn bản cho item cold-start tốt hơn SID nhiều lần (abstract arXiv không nêu số). 2607.21101: theo mốc thời gian tuyệt đối, GR với tới được item tương lai nếu token và tiền tố đã thấy, nhưng không với tới token chưa thấy |
| Cold-start bằng LLM | [Survey Cold-Start trong kỷ nguyên LLM, arXiv 2501.01945](https://arxiv.org/abs/2501.01945) (2025); [LLMs are Competitive Near Cold-start Recommenders, arXiv 2307.14225](https://arxiv.org/abs/2307.14225) (RecSys 2023) | 2307.14225: với sở thích mô tả bằng lời, LLM zero-shot/few-shot cạnh tranh với collaborative filtering khi gần cold-start |
| Đánh giá SID | [GRID, arXiv 2507.22224](https://arxiv.org/abs/2507.22224) (2025); [Faithful Evaluation of SID Tokenizers, arXiv 2605.25330](https://arxiv.org/abs/2605.25330) (CIKM 2026); [What Makes a Good SID?, arXiv 2609.24430](https://arxiv.org/abs/2609.24430) (SIGIR-AP 2026); [SIDInspector, arXiv 2606.10375](https://arxiv.org/abs/2606.10375) (CIKM 2026 Resource) | 2605.25330: tỉ lệ collision tới 30,52%, Hit@10 tính ở mức SID bị thổi lên tới 103,36% so với mức item, đủ để đảo thứ hạng tokenizer. 2609.24430: tác động của thiết kế SID không đơn điệu, không thiết kế nào tốt nhất mọi nơi. SIDInspector kiểm tra ánh xạ item→SID trước khi train |
| Rò rỉ benchmark | [Do LLMs Memorize Recommendation Datasets?, arXiv 2505.10212](https://arxiv.org/abs/2505.10212) (2025; kết quả tìm kiếm ghi SIGIR 2025); [Detecting Memorization of RecSys Data, arXiv 2601.02002](https://arxiv.org/abs/2601.02002) (2026); [Benchmark Leakage Trap, arXiv 2602.13626](https://arxiv.org/abs/2602.13626) (2026) | 2505.10212: mọi mô hình GPT và Llama thử đều nhớ một phần MovieLens-1M, và hiệu năng gợi ý liên quan mức nhớ. 2601.02002: thử jailbreak, probe nội tại (CCS), APE để phát hiện nhớ MovieLens-1M. 2602.13626: giả lập rò rỉ bằng continual pretraining; rò rỉ cùng miền thổi phồng điểm, khác miền thường làm giảm |
| Đa thị trường, tiếng Việt | [CMRec, arXiv 2609.28972](https://arxiv.org/abs/2609.28972) (CIKM 2026 Short); [ViMRHP, arXiv 2505.07416](https://arxiv.org/abs/2505.07416) (NLDB 2025) | CMRec: codebook SID dùng chung giữa các quốc gia, trộn chuỗi kiểu code-mixing. ViMRHP: dự đoán độ hữu ích review đa phương thức tiếng Việt, 2K sản phẩm, 46K review. Theo kết quả tìm kiếm có ViEcomRec (2023, Springer, không có trên arXiv): bộ gợi ý thương mại điện tử tiếng Việt 369.099 tương tác, một nhóm sản phẩm |

Các bài thấy trong kết quả tìm kiếm nhưng không đưa vào bảng vì chưa mở trang abs: FLASH/SimHash SID (arXiv 2610.07402), Snapchat SID (arXiv 2604.03949), "How Reliable Are Semantic-ID Tokenizer Comparisons?" (bản preprint, không rõ ID arXiv), ExAnte (arXiv 2505.19533). Không gặp bài bị rút.

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Benchmark Leakage Trap, arXiv 2602.13626.** Có code công khai. Giao thức giả lập rò rỉ áp được cho Amazon Reviews và backbone Qwen mà MiniOneRec dùng (RS1).
2. **Faithful Evaluation of SID Tokenizers, arXiv 2605.25330 (CIKM 2026).** Có code. Chỉ số item-level là công cụ để kiểm lại các khẳng định scaling trên dữ liệu công khai (RS2).
3. **MiniOneRec, arXiv 2510.24431.** Framework mở đầu-cuối, cỡ 0,5B–7B vừa ngân sách học thuật. Làm testbed cho RS1, RS2, RS3.

## Liên hệ với chủ đề khác
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): 2602.07298 dùng dữ liệu tổng hợp để có scaling law; contamination benchmark là cùng một vấn đề.
- [tabular-foundation-models](../../tabular-ml/tabular-foundation-models/README.md) và [time-series-foundation-models](../../time-series/time-series-foundation-models/README.md): cùng mối lo LLM đã nhớ bộ dữ liệu công khai và rò rỉ khi đánh giá.
- [preference-optimization](../../llm-alignment/preference-optimization/README.md): OneRec và MiniOneRec dùng DPO và RL để căn chỉnh theo sở thích người dùng.
- [mixture-of-experts](../../llm-architecture/mixture-of-experts/README.md): OneRec dùng MoE thưa để tăng dung lượng.
- [graph-llm](../../graph-learning/graph-llm/README.md): tín hiệu cộng tác người dùng–item có cấu trúc đồ thị.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): encoder văn bản tiếng Việt để dựng SID cho item tiếng Việt (RS3).
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): phát hiện mô hình đã nhớ dữ liệu người dùng dùng chung kỹ thuật với kiểm toán unlearning.
