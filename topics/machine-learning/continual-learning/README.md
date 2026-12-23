---
title: "Chủ đề: Continual learning trong thời foundation model"
type: topic
topic: machine-learning/continual-learning
status: active
owner:
date: 2026-12-23
---

# Continual learning trong thời foundation model

- **Continual learning (CL):** học tuần tự nhiều task hoặc nhiều phân phối dữ liệu mà không quay lại huấn luyện từ đầu. Vấn đề trung tâm là *catastrophic forgetting* (học cái mới làm mất cái cũ). Đối nghịch với nó là *loss of plasticity* (mô hình học lâu dần mất khả năng học cái mới). Kịch bản kinh điển: class-incremental (thêm lớp mới, không biết task id khi test), domain-incremental (cùng lớp, đổi miền).
- **CL với pretrained model:** từ 2022, thay vì học từ đầu, người ta giữ đông lạnh ViT hoặc CLIP đã pretrain và chỉ học phần nhỏ. *Prompt-based CL* (L2P, CODA-Prompt) học một kho prompt và chọn prompt theo input; nhóm *prototype/analytic* (RanPAC, SimpleCIL) gần như không huấn luyện backbone, chỉ cộng dồn prototype lớp; nhóm adapter/LoRA (EASE, InfLoRA, MOS) học module riêng cho mỗi task. SLCA cho thấy chỉ cần learning rate rất nhỏ cho backbone là bớt quên nhiều.
- **Forgetting ở LLM:** gồm (1) *continual pretraining* (CPT, pretrain tiếp trên miền hoặc ngôn ngữ mới), (2) *continual instruction tuning* (fine-tune tuần tự nhiều task có chỉ dẫn, benchmark TRACE, CITB), (3) forgetting sau post-training (SFT, RL). Các phát hiện 2025–2026 cho thấy không phải mọi sụt giảm đều là mất kiến thức: *spurious forgetting* là mất "task alignment" (khả năng gọi đúng kiến thức theo định dạng task) trong khi kiến thức vẫn còn; function vector cho thấy quên chủ yếu do kích hoạt sai hàm chứ không do ghi đè.
- **Cách giảm quên:** *replay* (trộn lại dữ liệu cũ, hoặc dữ liệu tự sinh khi không có dữ liệu cũ), *regularization* (giữ tham số hoặc đầu ra gần mô hình gốc, như distillation, KL), *kiến trúc/tham số tách biệt* (LoRA trực giao như O-LoRA), và *model merging* (gộp trọng số các bản fine-tune tuần tự, như MagMax).

**Phạm vi:** chủ đề này xét **động học quên và nhớ khi học tuần tự**, gồm cả phương pháp dùng LoRA hay merging **với mục đích CL**. Bản thân kỹ thuật PEFT và merging (LoRA, DoRA, TIES, task arithmetic) thuộc [peft-model-merging](../../efficient-training/peft-model-merging/README.md). Sửa một vài sự thật cụ thể trong mô hình (knowledge editing: ROME, MEMIT) là chủ đề riêng đang được tạo, không xét ở đây. Xóa có chủ đích kiến thức (unlearning) thuộc [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md). Fine-tune làm trôi an toàn thuộc [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue lấy từ comment hoặc journal-ref trên arXiv, trừ khi ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Prompt-based CL | [L2P, arXiv 2112.08654](https://arxiv.org/abs/2112.08654) (CVPR 2022; trước 2023, giữ làm mốc) | Prompt là tham số nhỏ trong một memory space, chọn động theo input; không cần rehearsal buffer hay task id khi test |
| Prompt-based CL | [CODA-Prompt, arXiv 2211.13218](https://arxiv.org/abs/2211.13218) (CVPR 2023) | Cơ chế key-query của L2P không huấn luyện end-to-end nên giảm plasticity. Ghép các thành phần prompt theo trọng số attention phụ thuộc input; hơn DualPrompt tới 4.5% average final accuracy |
| CL với pretrained model | [SLCA, arXiv 2303.05118](https://arxiv.org/abs/2303.05118) (ICCV 2023) | Thách thức chính là progressive overfitting; giảm learning rate cho lớp biểu diễn gần như giải quyết, thêm căn chỉnh classifier hậu kỳ. Cải thiện tới 49.76% (Split CIFAR-100), 50.05% (Split ImageNet-R) |
| CL với pretrained model | [RanPAC, arXiv 2307.02251](https://arxiv.org/abs/2307.02251) (NeurIPS 2023) | Random projection đông lạnh + cộng dồn prototype lớp, không cập nhật tham số nên tránh quên. Giảm final error 20%–62% trên 7 benchmark class-incremental với ViT-B/16, không dùng rehearsal |
| CL với pretrained model | [SimpleCIL/APER, arXiv 2303.07338](https://arxiv.org/abs/2303.07338) (IJCV; arXiv ghi "Accepted to IJCV", chưa kiểm tra năm xuất bản) | PTM đông lạnh + prototype (SimpleCIL) đã thắng SOTA không cần huấn luyện. APER gộp embedding PTM và mô hình đã adapt. Đề xuất benchmark mới vì ImageNet trùng dữ liệu pretrain |
| CL với pretrained model | [EASE, arXiv 2403.12030](https://arxiv.org/abs/2403.12030) (CVPR 2024) | Adapter nhẹ cho mỗi task tạo subspace riêng, quyết định trên nhiều subspace; bù prototype lớp cũ trong subspace mới theo ngữ nghĩa |
| CL với pretrained model | [InfLoRA, arXiv 2404.00228](https://arxiv.org/abs/2404.00228) (CVPR 2024) | LoRA được thiết kế để loại can thiệp của task mới lên task cũ, cân bằng stability và plasticity |
| CL với pretrained model | [MOS, arXiv 2412.09441](https://arxiv.org/abs/2412.09441) (AAAI 2025) | Quên do trôi tham số và chọn nhầm module khi inference. Gộp adapter ở mức tham số và truy xuất adapter tự tinh chỉnh không cần huấn luyện; SOTA trên 7 dataset (abstract không ghi số) |
| CL cho VLM | [ZSCL, arXiv 2303.06628](https://arxiv.org/abs/2303.06628) (ICCV 2023) | Fine-tune CLIP tuần tự làm mất zero-shot. Distill trên reference dataset không nhãn ở không gian feature, kết hợp ràng buộc ở không gian tham số; không cần dữ liệu pretrain |
| Phân tích forgetting LLM | [Empirical Study of CF in LLMs, arXiv 2308.08747](https://arxiv.org/abs/2308.08747) (arXiv 2023, chưa thấy venue) | Continual instruction tuning trên mô hình 1B–7B: quên xuất hiện phổ biến, nặng hơn khi mô hình lớn hơn trong khoảng này; BLOOMZ quên ít hơn mT0; instruction tuning tổng quát trước giúp bớt quên |
| Phân tích forgetting LLM | [Scaling Laws for Forgetting, arXiv 2401.05605](https://arxiv.org/abs/2401.05605) (arXiv 2024, chưa thấy venue) | LoRA vẫn quên; quan hệ tuyến tính nghịch giữa hiệu năng fine-tune và lượng quên; quên tăng theo shifted power law của số tham số tune và số bước. Early stopping không tránh được |
| Phân tích forgetting LLM | [LoRA Learns Less and Forgets Less, arXiv 2405.09673](https://arxiv.org/abs/2405.09673) (TMLR 2024, Featured Certification) | Trên code và toán, cả instruction tuning (khoảng 100K cặp) lẫn CPT (20B token): LoRA kém full fine-tuning nhưng giữ năng lực ngoài miền tốt hơn weight decay, dropout. Full fine-tuning học nhiễu rank cao gấp 10–100 lần |
| Phân tích forgetting LLM | [Spurious Forgetting, arXiv 2501.13453](https://arxiv.org/abs/2501.13453) (ICLR 2025) | Sụt hiệu năng thường là mất task alignment chứ không mất kiến thức; vài bước tối ưu đầu của task mới phá alignment cũ. Đóng băng các lớp dưới cải thiện ở 4 kịch bản CL |
| Phân tích forgetting LLM | [Function Vectors for CF, arXiv 2502.11019](https://arxiv.org/abs/2502.11019) (ICLR 2025, Oral; venue theo kết quả tìm kiếm: trang ICLR virtual và proceedings) | Quên chủ yếu do lệch kích hoạt hàm, không do ghi đè hàm xử lý task. Huấn luyện có function vector dẫn hướng (2 regularizer + KL) giữ được năng lực chung và in-context learning |
| Phân tích forgetting LLM | [Mapping Post-Training Forgetting, arXiv 2510.17776](https://arxiv.org/abs/2510.17776) (ICLR 2026, theo kết quả tìm kiếm: trang ICLR virtual và mlanthology; arXiv không ghi) | Đo quên theo từng mẫu (đúng→sai) và backward transfer (sai→đúng), có hiệu chỉnh đoán mò. Domain CPT quên vừa phải; RL/SFT trên base và instruction tuning có backward transfer đáng kể, ít quên; model merging không giảm quên ổn định |
| Phân tích forgetting LLM | [RL's Razor, arXiv 2509.04259](https://arxiv.org/abs/2509.04259) (ICLR 2026, theo kết quả tìm kiếm: trang proceedings ICLR 2026; arXiv không ghi) | Cùng hiệu năng task mới, RL on-policy quên ít hơn SFT. Mức quên được dự đoán bằng KL giữa policy fine-tune và base trên dữ liệu task mới; RL thiên về nghiệm có KL nhỏ nhất |
| Benchmark | [TRACE, arXiv 2310.06762](https://arxiv.org/abs/2310.06762) (arXiv 2023, chưa thấy venue) | 8 dataset (miền chuyên biệt, đa ngôn ngữ, code, toán) cho LLM đã align. Sau huấn luyện, llama2-chat 13B trên gsm8k giảm từ 28.8% còn 2%. Task có reasoning path giúp giữ năng lực; đề xuất RCL |
| Benchmark | [CITB, arXiv 2310.14510](https://arxiv.org/abs/2310.14510) (EMNLP 2023 Findings) | Benchmark continual instruction tuning với hai chuỗi task hội thoại InstrDialog, InstrDialog++. Phương pháp CL hiện có không tận dụng được chỉ dẫn; fine-tune tuần tự mô hình đã instruction-tune cho kết quả ngang hoặc tốt hơn |
| Benchmark | [MLLM-CTBench, arXiv 2508.08275](https://arxiv.org/abs/2508.08275) (IEEE TMM, theo comment arXiv "accepted by TMM") | Continual instruction tuning cho MLLM, chẩn đoán cả quá trình suy luận, 8 thuật toán CL. Theo kết quả tìm kiếm: mô hình nền mạnh hơn chống quên tốt hơn; replay giúp mô hình yếu nhiều, mô hình mạnh ít |
| Phương pháp LLM | [O-LoRA, arXiv 2310.14152](https://arxiv.org/abs/2310.14152) (EMNLP 2023 Findings) | Học mỗi task trong subspace low-rank trực giao với các task trước; không cần lưu dữ liệu để replay, giữ tổng quát trên task chưa thấy |
| Phương pháp LLM | [SSR, arXiv 2403.01244](https://arxiv.org/abs/2403.01244) (ACL 2024) | Self-Synthesized Rehearsal: khi không có dữ liệu cũ, dùng chính LLM sinh mẫu rehearsal bằng in-context learning rồi tinh chỉnh output; ngang hoặc hơn rehearsal thông thường, ít dữ liệu hơn |
| Continual pretraining | [Continual Pre-training of LMs, arXiv 2302.03241](https://arxiv.org/abs/2302.03241) (ICLR 2023) | Continual domain-adaptive pretraining qua chuỗi corpus miền: soft-masking điều khiển cập nhật, proxy giữ kiến thức chung, đối chiếu biểu diễn để tích hợp kiến thức |
| Continual pretraining | [Simple and Scalable CPT, arXiv 2403.08763](https://arxiv.org/abs/2403.08763) (TMLR 2024; venue theo kết quả tìm kiếm: mlanthology) | LR re-warming + re-decaying + replay đủ để ngang huấn luyện lại từ đầu, thử với dịch chuyển Anh→Anh và Anh→Đức; theo kết quả tìm kiếm mô hình tới 10B |
| Model merging cho CL | [MagMax, arXiv 2407.06322](https://arxiv.org/abs/2407.06322) (ECCV 2024) | Fine-tune tuần tự rồi chọn trọng số có độ lớn lớn nhất qua các task. Weight averaging và chọn ngẫu nhiên đơn giản đã khá tốt trong CL |
| Model merging cho CL | [AIMMerging, arXiv 2509.17348](https://arxiv.org/abs/2509.17348) (EMNLP 2025) | Dùng tín hiệu học và quên trên quỹ đạo huấn luyện để quyết định lúc nào và bao lâu gộp một lần. Thử 770M–13B, cải thiện tương đối trung bình 80% FWT và 59% BWT |
| Model merging cho CL | [Merge before Forget (SLAO), arXiv 2512.23017](https://arxiv.org/abs/2512.23017) (arXiv 2025, chưa thấy venue) | Gộp tuần tự các cập nhật LoRA vào một LoRA duy nhất, khởi tạo trực giao từ LoRA cũ, scale theo thời gian; bộ nhớ không đổi theo số task. Thử trên Llama |
| Plasticity | [Loss of Plasticity, arXiv 2306.13812](https://arxiv.org/abs/2306.13812) (Nature 2024, theo kết quả tìm kiếm: Nature 632, 768–774; bản arXiv tên "Maintaining Plasticity in Deep Continual Learning") | Học sâu chuẩn dần mất khả năng học trong CL tới mức không hơn mạng nông. Continual backpropagation khởi tạo lại ngẫu nhiên một phần nhỏ unit ít dùng |
| Tiếng Việt | [VAI-1.3, arXiv 2612.05507](https://arxiv.org/abs/2612.05507) (arXiv 2026, chưa thấy venue) | LLM tiếng Việt từ Nemotron 3 Super 120B-A12B Base: CPT, SFT, RLVR, distillation; hơn 80B lượt token tiếng Việt. VMLU từ 76.56 lên 85.47 so với bản instruct gốc. Theo kết quả tìm kiếm, bài đo quên bằng loss trên Wikipedia tiếng Anh và dùng replay |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Mapping Post-Training Forgetting, arXiv 2510.17776 (ICLR 2026).** Có code và dữ liệu, metric theo mẫu rẻ (chỉ inference trên cặp base/post-trained). Khung đo trực tiếp cho CL1.
2. **Spurious Forgetting, arXiv 2501.13453 (ICLR 2025).** Phân biệt mất alignment và mất kiến thức, có thí nghiệm kiểm soát bằng dữ liệu tổng hợp. Nền cho CL2.
3. **RL's Razor, arXiv 2509.04259 (ICLR 2026).** Đưa ra đại lượng dự đoán quên (KL trên dữ liệu task mới) dễ kiểm tra trên mô hình nhỏ; nền cho CL4.

## Liên hệ với chủ đề khác
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): kỹ thuật LoRA và merging. Ranh giới: O-LoRA, InfLoRA, MagMax, AIMMerging nằm ở đây vì mục tiêu là học tuần tự.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): CPT cho tiếng Việt là bài toán CL thực tế nhất với nhóm; CL1, CL2 dùng mô hình và benchmark ở đó (VMLU).
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): unlearning và forgetting là hai mặt; relearning sau unlearning là hiện tượng ngược của spurious forgetting.
- [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md): Scaling Laws for Forgetting đo cả guardrail an toàn của Llama 2 7B chat bị quên khi fine-tune.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): RL's Razor và Mapping Post-Training Forgetting cho thấy RL quên ít hơn SFT; liên quan khi chọn SFT hay RLVR.
- [preference-optimization](../../llm-alignment/preference-optimization/README.md): alignment tax (mất năng lực sau alignment) là một dạng forgetting.
- [vision-language-action](../../embodied-ai/vision-language-action/README.md): RL's Razor thử cả trên robotic foundation model.
