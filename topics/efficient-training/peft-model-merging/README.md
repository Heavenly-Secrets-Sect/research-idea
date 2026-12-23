---
title: "Chủ đề: Parameter-efficient fine-tuning và model merging"
type: topic
topic: efficient-training/peft-model-merging
status: active
owner:
date: 2026-12-22
---

# Parameter-efficient fine-tuning và model merging

- **PEFT (parameter-efficient fine-tuning):** fine-tune mô hình lớn bằng cách chỉ huấn luyện một phần nhỏ tham số. Đại diện là **LoRA** (Low-Rank Adaptation: thêm hai ma trận hạng thấp vào mỗi lớp tuyến tính, giữ nguyên trọng số gốc) và các biến thể: QLoRA (LoRA trên mô hình gốc đã lượng tử hóa 4 bit), DoRA (tách trọng số thành độ lớn và hướng), PiSSA (khởi tạo adapter từ các thành phần singular chính của trọng số).
- **Model merging:** gộp nhiều mô hình cùng kiến trúc (hoặc nhiều adapter) thành một mô hình, không cần huấn luyện lại. Gồm *task arithmetic* (cộng trừ "task vector" = trọng số sau fine-tune trừ trọng số gốc), TIES (cắt bớt và giải xung đột dấu), DARE (bỏ ngẫu nhiên phần lớn delta rồi phóng lại), và *evolutionary merging* (dùng thuật toán tiến hóa tìm công thức gộp).
- **Giao nhau:** gộp các LoRA adapter (LoraHub, KnOTS), và gộp một mô hình "giỏi ngôn ngữ" với một mô hình "giỏi tác vụ" để chuyển năng lực sang ngôn ngữ ít tài nguyên.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22, chủ yếu đọc abstract (qua arXiv API) và snippet. Mọi arXiv ID trong bảng đã được đối chiếu tiêu đề và năm trên arXiv, trừ chỗ ghi "(chưa xác minh)".

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| PEFT nền tảng | [LoRA, arXiv 2106.09685](https://arxiv.org/abs/2106.09685) (2021, nền tảng); [QLoRA, NeurIPS 2023, arXiv 2305.14314](https://arxiv.org/abs/2305.14314) | Adapter hạng thấp; fine-tune trên mô hình lượng tử hóa 4 bit, vừa một GPU |
| Biến thể LoRA | [DoRA, ICML 2024, arXiv 2402.09353](https://arxiv.org/abs/2402.09353); [PiSSA, NeurIPS 2024, arXiv 2404.02948](https://arxiv.org/abs/2404.02948) | Tách độ lớn và hướng; khởi tạo theo principal singular vectors |
| Đánh giá lại PEFT | [LoRA Learns Less and Forgets Less, TMLR, arXiv 2405.09673](https://arxiv.org/abs/2405.09673); [Learning Rate Matters, arXiv 2602.04998](https://arxiv.org/abs/2602.04998) | LoRA học ít hơn full fine-tune nhưng quên ít hơn. 2602.04998: đánh giá lại 9 biến thể LoRA với tìm kiếm siêu tham số; khi chỉnh đúng learning rate, các phương pháp đạt đỉnh gần nhau (trong khoảng 1–2%, theo abstract) |
| Merging nền tảng | [Task Arithmetic, ICLR 2023, arXiv 2212.04089](https://arxiv.org/abs/2212.04089); [TIES-Merging, NeurIPS 2023, arXiv 2306.01708](https://arxiv.org/abs/2306.01708); [DARE, ICML 2024, arXiv 2311.03099](https://arxiv.org/abs/2311.03099) | Cộng task vector; cắt delta nhỏ và giải xung đột dấu; drop-and-rescale delta |
| Merging tự động | [Evolutionary Model Merge, Nature Machine Intelligence 2025, arXiv 2403.13187](https://arxiv.org/abs/2403.13187) | Tìm công thức gộp bằng tiến hóa, trong không gian tham số và không gian layer; ví dụ gộp mô hình tiếng Nhật với mô hình toán |
| Gộp LoRA | [LoraHub, COLM 2024, arXiv 2307.13269](https://arxiv.org/abs/2307.13269); [KnOTS, arXiv 2410.19735](https://arxiv.org/abs/2410.19735) | Tổ hợp LoRA không cần gradient; căn chỉnh các LoRA bằng SVD trước khi gộp |
| Survey | [Model Merging in LLMs, MLLMs, and Beyond, arXiv 2408.07666](https://arxiv.org/abs/2408.07666) | Tổng quan phương pháp, lý thuyết, ứng dụng |
| Đa ngôn ngữ | [Layer Swapping, ICLR 2025, arXiv 2410.01335](https://arxiv.org/abs/2410.01335); [Merge and Conquer, LREC, arXiv 2603.28263](https://arxiv.org/abs/2603.28263); [Family Matters (Faroese), EACL 2027, arXiv 2510.00810](https://arxiv.org/abs/2510.00810); [MLM: Multi-linguistic LoRA Merging, NeurIPS 2025](https://neurips.cc/virtual/2025/126638) (chưa xác minh) | Thay layer của mô hình toán bằng layer của mô hình ngôn ngữ để chuyển zero-shot; cộng trọng số ngôn ngữ đích vào mô hình instruct. Theo snippet, bài Faroese thấy merging giúp khi full fine-tune nhưng không giúp khi dùng LoRA. MLM thử trên tiếng Tây Ban Nha và Hindi (theo snippet) |
| Merging và an toàn | [Pre- and Post-Tuning Merging, EMNLP 2025 Findings, arXiv 2412.19512](https://arxiv.org/abs/2412.19512); [SafeMERGE, arXiv 2503.17239](https://arxiv.org/abs/2503.17239); [Colluding LoRA, arXiv 2603.12681](https://arxiv.org/abs/2603.12681) | Gộp lại với mô hình đã align để giảm mất an toàn sau fine-tune; chỉ gộp các layer bị lệch an toàn. CoLoRA: các adapter riêng lẻ trông vô hại, nhưng khi gộp tuyến tính thì làm mô hình hết từ chối yêu cầu có hại |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Learning Rate Matters (arXiv 2602.04998):** đặt chuẩn phương pháp luận (chỉnh siêu tham số công bằng). Đọc kỹ để áp cùng chuẩn cho merging (gap PM2).
2. **Layer Swapping (ICLR 2025, arXiv 2410.01335) hoặc Merge and Conquer (arXiv 2603.28263):** công thức chuyển năng lực sang ngôn ngữ đích không cần dữ liệu tác vụ trong ngôn ngữ đó, thử được trực tiếp với tiếng Việt (gap PM1).
3. **Colluding LoRA (arXiv 2603.12681):** nền cho câu hỏi an toàn khi gộp adapter ngôn ngữ (gap PM3).

## Liên hệ với chủ đề khác
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): merging là cách rẻ để có mô hình tiếng Việt giỏi tác vụ.
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): task arithmetic có thể dùng để "trừ" kiến thức (task negation); fine-tune LoRA sau unlearning là một dạng relearning attack.
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): huấn luyện draft head bằng PEFT.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): dữ liệu tổng hợp để huấn luyện adapter tác vụ cho ngôn ngữ ít tài nguyên.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): gộp mô hình reasoning với mô hình ngôn ngữ đích.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) với venue ICLR 2027 Submission, ACL ARR 2026 October và August Submission (chỉ bài API trả về công khai), cộng arXiv API (bài nộp 2026-10-01 → 2026-12-23, đọc cả comment). Các bài dưới đây **chưa qua bình duyệt, kết quả và trạng thái có thể đổi**. Bài ẩn danh không ghi tác giả. Số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Chuyển ngôn ngữ | [Alignment-Guided Merging of Language- and Task-Specialized Models](https://openreview.net/forum?id=qgqauoDVuO) | ARR Oct 2026 submission (công khai trên OpenReview) | Có mô hình giỏi tác vụ cho ngôn ngữ mới bằng cách gộp trọng số giữa mô hình chuyên ngôn ngữ và mô hình chuyên tác vụ, thiết kế riêng cho bối cảnh đa ngôn ngữ, lấy cảm hứng từ interpretability đa ngôn ngữ. Tác giả nói hơn các kỹ thuật merging có sẵn. Abstract không nêu ngôn ngữ hay số liệu |
| Giữ kiến thức sau merging | [Merging Destroys What You Paid to Teach](https://openreview.net/forum?id=EVDlM8XYoM) | ICLR 2027 submission, đang review | Với specialist đa ngôn ngữ và code, các bản gộp có điểm benchmark giống nhau có thể giữ lượng kiến thức học thêm rất khác nhau. Bộ 10 tập dữ liệu sự kiện đo kiến thức thu được khi fine-tune. LUMEN (dùng 1–5% dữ liệu specialist) tăng 21.2 điểm phần trăm độ giữ kiến thức chuẩn hóa; với 6 specialist giữ 71.1% so với 43.3% của baseline tốt nhất |
| Phương pháp đánh giá merging | [Predicting When Model Merging Beats Reverting to the Initialization](https://openreview.net/forum?id=A5IiTiMwPj) | ICLR 2027 submission, đang review | Khi cả hai mô hình fine-tune đều kém điểm khởi tạo chung, kéo một mô hình về phía khởi tạo một khoảng bằng khoảng merge dịch đi thường thắng merge: thắng 30/33 ô ở lưới 6 mô hình ngôn ngữ thuộc trường hợp này, so với 12/39 ô còn lại. Đề nghị báo cáo đối chứng này |
| Phương pháp đánh giá merging | [A Broader Look at Model Merging: Rethinking Implicit Regularization Induced by Task Arithmetic](https://openreview.net/forum?id=xcs1pgDcMN) | ICLR 2027 submission, đang review (bản arXiv 2610.07990, comment ghi "Preprint") | Tìm hệ số gộp ngầm giới hạn mô hình trong không gian con của các task vector. Bỏ ràng buộc này và tối ưu trực tiếp trọng số gộp làm các phương pháp merging phổ biến tốt hơn rõ, kể cả khi chỉ có một mẫu mỗi lớp |
| Merging trong hậu huấn luyện đa ngôn ngữ | [Outside the Purview of the Reward](https://openreview.net/forum?id=ofa4B8yD31) | ARR Oct 2026 submission (công khai trên OpenReview) | Theo dõi một policy đa ngôn ngữ 30B-A3B qua SFT, RL nhắm tiếng Ấn, RL theo judge và on-policy distillation, chấm 35 benchmark. Distillation không reward đảo ngược trung bình 81% phần mất do RL theo judge. Weight-space merging kém hơn: mọi hàng tác vụ trích xuất được chấm đều giảm đơn điệu khi trộn thêm cập nhật RLHF |
| An toàn trong LoRA | [Coordinate Concentration of Safety Alignment in Low-Rank Adapters](https://openreview.net/forum?id=O8dieLuYNC) | ICLR 2027 submission, đang review | Fine-tune trên dữ liệu vô hại đủ làm giảm refusal. Một phần mười tọa độ của adapter mang 89.7–96.4% "năng lượng" nhạy an toàn; giữ cố định phần này khi fine-tune giữ được refusal trên bốn base model, ngang ba phòng thủ đã công bố |
| An toàn đa ngôn ngữ | [Directing Safety Signals to the Appropriate Neurons: Multilingual Safety Alignment through Selective Neuron Masking](https://openreview.net/forum?id=HFQ3CIULrB) | ICLR 2027 submission, đang review | Định vị safety neuron theo từng ngôn ngữ, chia ngôn ngữ theo lượng dữ liệu, rồi luân phiên che neuron của một nhóm khi tối ưu preference. Đánh giá trên bảy mô hình, tám ngôn ngữ (abstract bị cắt trước phần kết quả) |
| Đánh giá PEFT công bằng | [When Does Frequency-Domain Fine-Tuning Actually Work? A Parameter- and Protocol-Fair Audit](https://openreview.net/forum?id=kEdTlt5VCh) | ARR Oct 2026 submission (công khai trên OpenReview) | Năm biến thể PEFT miền tần số so với LoRA và DoRA, cùng số tham số và giao thức decode. Chỉ đổi decode đã làm WaveFT lệch 8.19 BLEU; trộn giao thức làm đảo thứ hạng. Lợi thế chỉ còn ở sinh văn bản nhiều dữ liệu cỡ GPT-2-Medium; ở phân loại ít tài nguyên vài biến thể sụp |
