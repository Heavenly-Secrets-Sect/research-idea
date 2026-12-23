---
title: "Chủ đề: Federated learning thời foundation model"
type: topic
topic: trustworthy-ml/federated-learning
status: active
owner:
date: 2026-12-23
---

# Federated learning thời foundation model

- **Federated learning (FL, học liên kết):** nhiều bên (client: điện thoại, bệnh viện, công ty) cùng huấn luyện một mô hình chung mà không gửi dữ liệu thô lên server; chỉ gửi cập nhật (gradient hoặc trọng số), server gộp lại (*aggregation*, ví dụ FedAvg là lấy trung bình có trọng số).
- **Federated fine-tuning LLM (FedLLM):** thay vì huấn luyện từ đầu, các client fine-tune một LLM đã pre-train. Vì LLM quá lớn, gần như mọi công trình dùng PEFT (*parameter-efficient fine-tuning*, chỉ huấn luyện một phần nhỏ tham số), phổ biến nhất là LoRA (*low-rank adaptation*: thêm hai ma trận hạng thấp A, B vào trọng số đóng băng). Gồm *federated instruction tuning* (FedIT) và *federated preference alignment* (gộp dữ liệu preference giữa các client).
- **Heterogeneity (không đồng nhất):** *data heterogeneity* hay non-IID (dữ liệu mỗi client phân phối khác nhau: ngôn ngữ, chủ đề, chất lượng) và *system heterogeneity* (client có GPU, bộ nhớ khác nhau nên dùng LoRA rank khác nhau). Gộp LoRA ngây thơ (trung bình A và B riêng rẽ) không bằng trung bình của tích BA, gây *aggregation noise*.
- **Personalization:** mỗi client giữ một phần riêng (adapter cục bộ) bên cạnh phần chung.
- **Rủi ro:** *gradient inversion attack* (GIA, server tò mò hoặc độc hại khôi phục văn bản huấn luyện từ gradient/cập nhật gửi lên); *poisoning* và *Byzantine attack* (client độc hại gửi cập nhật phá mô hình, cài backdoor, hoặc phá safety alignment). Phòng thủ: differential privacy (DP, thêm nhiễu có bảo đảm hình thức), secure aggregation, robust aggregation.

**Phạm vi:** chủ đề này xét FL khi mô hình là foundation model (chủ yếu LLM), gồm hiệu quả, heterogeneity, personalization, và hai mặt tin cậy: privacy (GIA, DP) và robustness (poisoning, Byzantine). Ranh giới: kỹ thuật LoRA và merging nói chung (không phân tán) thuộc [peft-model-merging](../../efficient-training/peft-model-merging/README.md); rò rỉ dữ liệu khi *suy luận* qua RAG thuộc [rag-privacy](../../llm-security-privacy/rag-privacy/README.md); xóa dữ liệu khỏi mô hình đã huấn luyện (kể cả federated unlearning) để ở [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md). Split learning (chia mô hình giữa client và server) chỉ giữ một bài tấn công (BiSR) vì cùng mô hình đe dọa với FL.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API và trang arXiv abs, Semantic Scholar API để lấy venue). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi "theo Semantic Scholar" là lấy từ metadata Semantic Scholar, chưa mở trang hội nghị.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [FedIT, arXiv 2305.05644](https://arxiv.org/abs/2305.05644) (ICASSP 2024, theo Semantic Scholar) | Lần đầu đưa instruction tuning LLM vào FL. Dùng instruction đa dạng của client tốt hơn huấn luyện tập trung chỉ với ít instruction cục bộ (đánh giá bằng GPT-4). Repo Shepherd |
| Nền tảng | [FederatedScope-LLM, arXiv 2309.00363](https://arxiv.org/abs/2309.00363) (KDD 2024, theo Semantic Scholar) | Gói end-to-end: tiền xử lý, fine-tune federated, đánh giá; cài sẵn nhiều thuật toán PEFT federated, hỗ trợ fine-tune cả khi client không có toàn bộ mô hình |
| Nền tảng | [OpenFedLLM, arXiv 2402.06954](https://arxiv.org/abs/2402.06954) (KDD 2024, theo Semantic Scholar) | Codebase gồm FedIT, federated value alignment, 7 thuật toán FL, 8 tập huấn luyện, hơn 30 metric. Mọi thuật toán FL hơn huấn luyện cục bộ; trên một benchmark tài chính, Llama2-7B qua FL hơn GPT-4 |
| Nền tảng | [FedKSeed, arXiv 2312.06353](https://arxiv.org/abs/2312.06353) (ICML 2024) | Fine-tune toàn tham số bằng zeroth-order optimization với một tập seed ngẫu nhiên hữu hạn: chỉ truyền seed và gradient vô hướng, vài nghìn byte mỗi lượt |
| Nền tảng | [FedBiOT, arXiv 2406.17706](https://arxiv.org/abs/2406.17706) (KDD 2024) | Server nén LLM, client chỉ fine-tune adapter trên bản nén, không cần mô hình đầy đủ. Bài toán bi-level để giảm lệch phân phối giữa dữ liệu căn chỉnh ở server và dữ liệu client. Thử trên LLaMA-2 |
| Benchmark | [FedLLM-Bench, arXiv 2406.04845](https://arxiv.org/abs/2406.04845) (NeurIPS 2024, theo Semantic Scholar) | Benchmark FedLLM với dữ liệu chia theo người dùng thật thay vì chia nhân tạo: 3 tập FedIT (có tập đa ngôn ngữ) và 1 tập preference, 38 đến 747 client, 8 phương pháp, 6 metric |
| LoRA và heterogeneity | [FFA-LoRA, arXiv 2403.12313](https://arxiv.org/abs/2403.12313) (ICLR 2024) | LoRA trong FL có DP thiếu ổn định vì client tối ưu A và B cùng lúc nhưng server gộp riêng, và nhiễu DP bị khuếch đại. Đóng băng A (khởi tạo ngẫu nhiên), chỉ huấn luyện B, giảm một nửa chi phí truyền |
| LoRA và heterogeneity | [HetLoRA, arXiv 2401.06432](https://arxiv.org/abs/2401.06432) (EMNLP 2024) | Client dùng rank khác nhau; tự cắt rank cục bộ và gộp có trọng số theo độ thưa ở server. Rank đồng nhất gặp đánh đổi giữa overfit và hội tụ chậm |
| LoRA và heterogeneity | [FLoRA, arXiv 2409.05976](https://arxiv.org/abs/2409.05976) (NeurIPS 2024, theo Semantic Scholar và DBLP key) | Chỉ ra gộp LoRA kiểu FedAvg sai về toán học (aggregation noise). Gộp bằng cách xếp chồng (stacking) các module, không nhiễu và hỗ trợ rank khác nhau |
| LoRA và heterogeneity | [FedSA-LoRA, arXiv 2410.01463](https://arxiv.org/abs/2410.01463) (ICLR 2025) | Phân tích bất đối xứng: A học kiến thức chung, B học kiến thức riêng của client. Chỉ gửi A lên server để gộp; mở rộng sang rsLoRA và VeRA |
| LoRA và heterogeneity | [LoRA-A², arXiv 2410.22815](https://arxiv.org/abs/2410.22815) (ACL 2025) | Đóng băng luân phiên A/B và chọn rank thích ứng; giữ hiệu năng ở rank thấp và heterogeneity cao, giảm mạnh tham số tải lên |
| LoRA và heterogeneity | [Fed-PLoRA, arXiv 2602.16936](https://arxiv.org/abs/2602.16936) (ICLR 2026) | Thay module LoRA nhiều rank bằng nhiều module một rank song song, và "Select-N-Fold" gập module không huấn luyện vào trọng số trước khi train cục bộ. Phân tích chung cho nhiễu khởi tạo và nhiễu gộp |
| Personalization | [FedDPA, arXiv 2403.19211](https://arxiv.org/abs/2403.19211) (NeurIPS 2024, theo Semantic Scholar) | Thiết lập test-time personalization: adapter toàn cục và adapter cục bộ, trộn động theo từng mẫu test để vừa cá nhân hóa vừa chịu được distribution shift lúc test |
| Alignment | [FedBis/FedBiscuit, arXiv 2407.03038](https://arxiv.org/abs/2407.03038) (ICLR 2025) | Federated RLHF: mã hóa preference mỗi client thành binary selector rồi gộp; nhóm client có preference giống nhau để giảm heterogeneity và reward hacking. Tự nhận là benchmark federated RLHF đầu tiên |
| Dữ liệu | [FedDQC, arXiv 2410.11540](https://arxiv.org/abs/2410.11540) (ACL 2025 Findings) | Client không thấy toàn cục nên khó lọc dữ liệu kém. Metric IRA (instruction-response alignment) chỉ cần inference rẻ, huấn luyện theo thứ tự từ dữ liệu IRA cao đến thấp |
| Đa ngôn ngữ | [Client language composition, arXiv 2603.24242](https://arxiv.org/abs/2603.24242) (LREC 2026, theo Semantic Scholar) | Mở rộng FS-LLM cho instruction tuning đa ngôn ngữ. Fine-tune cục bộ đơn ngữ tốt nhất cho chuyên biệt một ngôn ngữ; FL hợp với mô hình đa ngôn ngữ cân bằng. Client càng đa ngữ thì mô hình chung càng mạnh và công bằng hơn, lợi nhiều nhất cho ngôn ngữ ít tài nguyên |
| DP | [Gboard LM với DP, arXiv 2305.18465](https://arxiv.org/abs/2305.18465) (ACL 2023 Industry) | Triển khai thật: DP-FTRL, ước lượng clip theo quantile, pre-train trên dữ liệu công khai. Hơn 20 LM Gboard với ρ-zCDP, ρ trong (0.2, 2); hai mô hình có thêm secure aggregation |
| DP | [WinFLoRA, arXiv 2602.01126](https://arxiv.org/abs/2602.01126) (WWW 2026, theo Semantic Scholar) | Privacy heterogeneity: client thêm mức nhiễu DP khác nhau. Ước lượng nhiễu từ adapter tải lên, tăng trọng số cho cập nhật ít nhiễu. Báo tới 52.58% độ chính xác toàn cục cao hơn và 2.56 lần utility client |
| Gradient inversion | [DAGER, arXiv 2405.15586](https://arxiv.org/abs/2405.15586) (NeurIPS 2024, theo Semantic Scholar và DBLP key) | Khôi phục chính xác cả batch văn bản từ gradient (honest-but-curious), dùng cấu trúc hạng thấp của gradient self-attention và tính rời rạc của token embedding. Batch tới 128, nhanh hơn 20 lần, ROUGE-1/2 > 0.99 |
| Gradient inversion | [SEER, arXiv 2306.03013](https://arxiv.org/abs/2306.03013) (ICLR 2024) | Server độc hại: mọi tấn công cũ đều bị client phát hiện bằng kiểm tra có nguyên tắc. SEER dùng secret decoder huấn luyện cùng mô hình chung, lấy được dữ liệu với batch tới 512 và dưới secure aggregation |
| Gradient inversion | [BiSR, arXiv 2409.00960](https://arxiv.org/abs/2409.00960) (CCS 2024) | Tấn công khôi phục dữ liệu trên split learning khi fine-tune LLM, khai thác cả lan truyền xuôi và ngược; vẫn khôi phục được dưới ba cơ chế phòng thủ |
| Gradient inversion | [UTR, arXiv 2601.17533](https://arxiv.org/abs/2601.17533) (WWW 2026) | Adapter hạng thấp tạo kênh rò rỉ mới: suy token có mặt từ attention của lớp đóng băng, nghịch đảo trong không gian con của gradient adapter. ROUGE-1/2 > 99 trên GPT2-Large, BERT, Qwen2.5-7B (CoLA, SST-2, Rotten Tomatoes) |
| Gradient inversion | [MineGrad, arXiv 2608.01521](https://arxiv.org/abs/2608.01521) (AISTATS 2026) | Server độc hại đầu độc mô hình pre-train để nhúng dữ liệu fine-tune vào gradient LoRA rồi khôi phục giải tích; áp dụng cho cả ngôn ngữ và ảnh, không cần số token nhỏ hơn rank |
| Gradient inversion | [FedSpy-LLM, arXiv 2604.06297](https://arxiv.org/abs/2604.06297) (SaTML 2026, theo Semantic Scholar) | Phân rã gradient theo hạng và không gian con để khôi phục batch lớn, chuỗi dài, cả encoder, decoder, encoder-decoder, kể cả khi dùng PEFT (null space lớn) |
| Robustness | [FreqFed, arXiv 2312.04432](https://arxiv.org/abs/2312.04432) (NDSS 2024) | Chuyển cập nhật sang miền tần số, giữ thành phần tần số cốt lõi để lọc cập nhật độc hại, không phụ thuộc kiểu tấn công hay phân phối dữ liệu |
| Robustness | [BackdoorIndicator, arXiv 2405.20862](https://arxiv.org/abs/2405.20862) (USENIX Security 2024) | Server chủ động cài "indicator task" bằng dữ liệu OOD vào mô hình chung; mẫu backdoor là OOD nên cập nhật có backdoor làm lộ indicator |
| Robustness | [Safety attack trong FedIT, arXiv 2406.10630](https://arxiv.org/abs/2406.10630) (ICLR 2025) | Client độc hại tự sinh dữ liệu tấn công, làm giảm safety rate khoảng 70%; phòng thủ FL hiện có chỉ cải thiện tối đa 4% tuyệt đối. Phòng thủ post-hoc (sinh dữ liệu phòng thủ rồi fine-tune) cải thiện tới 69% |
| Robustness | [Safe-FedLLM, arXiv 2601.07177](https://arxiv.org/abs/2601.07177) (ACL 2026, theo Semantic Scholar) | Cập nhật LoRA của client độc hại có mẫu hành vi riêng, phân biệt được bằng classifier nhẹ. Phòng thủ dạng probe ở ba mức: step, client, shadow; vẫn hiệu quả khi tỷ lệ client độc hại cao |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **UTR, arXiv 2601.17533 (WWW 2026).** Có code, tấn công thẳng vào adapter-based FedLLM, mô hình 7B vẫn chạy được trên GPU vừa. Nền cho FL1 (tiếng Việt) và FL3 (so các biến thể LoRA). Cần đọc toàn văn để biết giả định về batch và tokenizer.
2. **FLoRA, arXiv 2409.05976 (NeurIPS 2024).** Cách gộp stacking hỗ trợ rank khác nhau, nhiều bài 2026 lấy làm baseline. Nền cho FL2 (robustness của gộp heterogeneous-rank).
3. **Safety attack trong FedIT, arXiv 2406.10630 (ICLR 2025).** Có code (theo kết quả tìm kiếm, repo FedLLM-Attack), kết quả rõ (giảm 70% safety, phòng thủ cũ chỉ +4%). Mẫu tấn công để dùng lại trong FL2.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`, venueid `ICLR.cc/2027/Conference/Submission` và `aclweb.org/ACL/ARR/2026/October/Submission`) và arXiv API (bài nộp 2026-10-01 → 2026-12-23, đọc cả comment). Truy vấn ghi ở [gaps.md](gaps.md), mục C. **Mọi bài dưới đây chưa qua bình duyệt xong, kết quả có thể đổi.** Bài ẩn danh nên không ghi tác giả. Chỉ đọc abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Rò rỉ theo module LoRA | [Beyond Coordinate Sparsity: Controlling Module Exposure Against Gradient Reconstruction in Federated LoRA (MU-BEC)](https://openreview.net/forum?id=Ae8QfW9KiR) | ICLR 2027 submission, đang review | Số tọa độ được gửi không đủ mô tả rò rỉ; điều quan trọng là module LoRA nào bị lộ. Dưới đánh giá MineGrad với 3.072 slot, Top-k cho phép khôi phục 95% token nội dung, MU-BEC (chọn cố định tập module gửi đi) cho 0%. Giảm 36.0% lưu lượng tải lên so với Top-k, Random-k, có đánh đổi utility đo được |
| Kiểm toán rò rỉ | [FedDataLeak: Detecting Data Leakage from Federated LLM Updates](https://openreview.net/forum?id=ejA3ntGsL2) | ICLR 2027 submission, đang review | Kiểm toán rò rỉ từ trọng số trước và sau mỗi vòng. Tín hiệu chính Feature Reconstruction Fidelity, cộng hai tín hiệu rẻ (polysemanticity, độ thưa activation), chỉ phân tích sâu cập nhật đáng ngờ. Bắt tốt cập nhật chứa canary, rẻ hơn baseline dựa trên tái tạo |
| Tấn công từ client | [Stealing Exact Training Data from Other Clients during Federated Learning, arXiv 2611.24689](https://arxiv.org/abs/2611.24689) | arXiv 2026-11, comment "Preprint", chưa thấy venue | Client độc hại (không phải server) gỡ dần sự đan xen trong cập nhật FedAvg: trừ đóng góp của câu đã khôi phục rồi khôi phục tiếp. Lần đầu khôi phục chính xác câu với precision 100%; với tổng chứa tới 4 lần số token so với hidden dimension, khôi phục được tới 80.2% (phần còn lại của abstract bị cắt) |
| Phòng thủ split learning | [Gradient Mirage: Trainable yet Label-Unidentifiable Gradients in LLM Split Learning](https://openreview.net/forum?id=0LNRTVVqoF) | ICLR 2027 submission, đang review | Phá giả định "gradient ở điểm cắt là đạo hàm trung thực của loss với nhãn đầy đủ": loss thay thế có mask, đổi tỷ lệ ngẫu nhiên, gây nhiễu hướng, để server tò mò giải bài toán ngược sai |
| DP và LoRA | [AS-LoRA: Adaptive Selection of LoRA Components in Privacy-Preserving FL](https://openreview.net/forum?id=gDkZzcCvtl) | ICLR 2027 submission, đang review | Với DP, chọn thích nghi theo từng layer và từng vòng việc cập nhật A hay B, dựa trên điểm xấp xỉ bậc hai; theo lý thuyết bỏ được sàn lỗi tái tạo của cách đóng băng A như FFA-LoRA |
| Rank không đồng nhất | [Prefix-Nested LoRA for Federated Fine-Tuning under Rank Heterogeneity (PreLort)](https://openreview.net/forum?id=t9wMrt9beh) | ICLR 2027 submission, đang review | Tổ chức chiều adapter thành phân cấp prefix; gộp theo đoạn chỉ trung bình trên client có đóng góp cho đoạn đó, tránh bị pha loãng bởi client rank thấp được đệm 0 |
| Rank không đồng nhất | [Beyond Zero-Padding: Nested-SVD Aggregation for Heterogeneous-Rank Federated LoRA (NSVD-Agg)](https://openreview.net/forum?id=S66qKjQQYW) | ICLR 2027 submission, đang review | Chiếu cập nhật rank gốc của mỗi client lên không gian con chung. Llama-3.2-3B với rank {4, 8, 16, 32}: loss cuối thấp hơn zero-padding ở cả 7 seed, giảm 53.1% truyền lên (tính giải tích); lặp lại trên Qwen2.5-3B. Phần lợi chủ yếu đến từ gộp theo tích chính xác |
| An toàn khi mọi client lành | [FedCURE: Mitigating Safety Erosion in Fully Benign Federated LLM Fine-Tuning](https://openreview.net/forum?id=Xl8TZcKWBU) | ICLR 2027 submission, đang review | An toàn vẫn bị bào mòn khi mọi client lành và dữ liệu lành. Hướng gây bào mòn được nhiều client chia sẻ nên bị khuếch đại khi gộp. Lọc các hướng có đồng thuận cao giữa client trước khi gộp |
| Lọc client phá an toàn | [Guarding Federated LLM Finetuning: Filtering Unsafe Clients That Break Alignment](https://openreview.net/forum?id=ZlCTAZfhEO) | ICLR 2027 submission, đang review | So dịch chuyển trọng số của từng client với một hướng tham chiếu "làm hỏng an toàn" (giữa mô hình căn chỉnh và mô hình không an toàn dựng từ dữ liệu độc công khai). Không cần biết phân phối dữ liệu client |
| Backdoor bền | [FIAPBA: Federated Instruction-Assisted Persistent Backdoor Attacks against LLMs](https://openreview.net/forum?id=EfMMNGjuNo) | ICLR 2027 submission, đang review | Tách đầu độc thành hai kênh (backdoor mức mẫu, tấn công mức chỉ dẫn) đặt ở các client khác nhau, ghép qua gộp; nhúng vào layer ít thay đổi để không bị cập nhật sạch ghi đè. TinyLlama, Alpaca, LLaMA2 |

## Liên hệ với chủ đề khác
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): gộp LoRA trong FL là một dạng model merging có ràng buộc truyền thông; FedSA-LoRA và FLoRA dùng được làm baseline cho merging adapter.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): rò rỉ khi suy luận; ở đây là rò rỉ khi huấn luyện (gradient inversion).
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): federated unlearning (client rời khỏi liên kết và đòi xóa đóng góp) nằm ở ranh giới hai chủ đề.
- [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md): safety attack trong FedIT là một dạng "fine-tune làm trôi an toàn" có nhiều bên.
- [preference-optimization](../../llm-alignment/preference-optimization/README.md): FedBiscuit và federated DPO là alignment phân tán.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tokenizer và dữ liệu tiếng Việt ảnh hưởng tới gradient inversion (FL1) và FL đa ngôn ngữ (FL4).
- [llm-fairness-bias](../llm-fairness-bias/README.md): fairness giữa các client (ngôn ngữ ít tài nguyên bị lép vế khi gộp) là cầu nối hai chủ đề.
