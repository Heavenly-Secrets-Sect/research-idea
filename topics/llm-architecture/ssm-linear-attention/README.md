---
title: "Chủ đề: SSM, linear attention và mô hình lai attention+SSM"
type: topic
topic: llm-architecture/ssm-linear-attention
status: active
owner:
date: 2026-12-23
---

# SSM, linear attention và mô hình lai attention+SSM

- **SSM (state space model, mô hình không gian trạng thái) và linear attention:** các lớp thay cho softmax attention, nén toàn bộ context vào một trạng thái (state) kích thước cố định. Chi phí sinh mỗi token không đổi theo độ dài context, không cần KV cache lớn dần. Đại diện: Mamba và Mamba-2 (selective SSM), GLA (gated linear attention), DeltaNet và Gated DeltaNet (cập nhật state theo *delta rule*, tức ghi đè có chọn lọc thay vì chỉ cộng dồn), RWKV-7.
- **Giới hạn recall/copy:** vì state có kích thước cố định, mô hình thuần recurrent kém Transformer ở tác vụ cần tìm lại hoặc chép nguyên văn thông tin trong context. *Associative recall* (AR, nhớ liên kết khóa–giá trị đã thấy trong context) và *needle-in-a-haystack* (tìm một câu cài trong văn bản dài) là hai phép thử chuẩn.
- **Mô hình lai (hybrid):** xen một ít lớp attention đầy đủ (full attention) giữa nhiều lớp SSM hoặc linear attention, theo tầng (inter-layer, ví dụ tỷ lệ 3:1) hoặc trong cùng một tầng (intra-layer, chia head). Đại diện: Jamba, Samba, Hymba, Nemotron-H, Falcon-H1, Kimi Linear. Theo HydraHead (arXiv 2606.20097) và 2612.01267, Qwen3.5 cũng là mô hình lai.
- **Distill/linearize (chưng cất, tuyến tính hóa):** chuyển một Transformer đã huấn luyện sẵn sang SSM hoặc hybrid bằng cách tái dùng trọng số và chưng cất, tốn vài tỷ token thay vì huấn luyện lại từ đầu.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23: web search, arXiv API và trang arXiv abs (đã đối chiếu ID, tiêu đề, ngày, comment về venue). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi theo trường comment trên arXiv; chỗ nào lấy từ nguồn khác thì ghi rõ. Không gặp bài bị rút trong các lần tra.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng SSM | [Mamba, arXiv 2312.00752](https://arxiv.org/abs/2312.00752) (2023); [Mamba-2 / SSD, arXiv 2405.21060](https://arxiv.org/abs/2405.21060) (ICML 2024) | Tham số SSM phụ thuộc đầu vào (selective). Abstract báo throughput cao hơn Transformer 5 lần, Mamba-3B ngang Transformer gấp đôi kích thước. Mamba-2 nối SSM với attention qua ma trận semiseparable, lớp lõi nhanh hơn 2–8 lần |
| Nền tảng SSM | [Mamba-3, arXiv 2603.15569](https://arxiv.org/abs/2603.15569) (ICLR 2026) | State phức (complex-valued) cho state tracking, dạng MIMO. Ở cỡ 1.5B, hơn Gated DeltaNet 0.6 điểm trung bình downstream, bản MIMO thêm 1.2 điểm. Perplexity ngang Mamba-2 với nửa kích thước state |
| Linear attention, delta rule | [GLA, arXiv 2312.06635](https://arxiv.org/abs/2312.06635) (2023); [DeltaNet song song, arXiv 2406.06484](https://arxiv.org/abs/2406.06484) (2024); [Gated DeltaNet, arXiv 2412.06464](https://arxiv.org/abs/2412.06464) (ICLR 2025) | Gating giúp xóa nhanh, delta rule giúp sửa đúng chỗ. Gated DeltaNet vượt Mamba2 và DeltaNet ở language modeling, in-context retrieval, long-context. Hybrid với sliding window attention hoặc Mamba2 còn tốt hơn |
| RWKV | [RWKV-7 "Goose", arXiv 2503.14456](https://arxiv.org/abs/2503.14456) (2025) | Delta rule tổng quát với gating dạng vector. Mô hình 2.9B đạt SoTA 3B về tác vụ đa ngôn ngữ theo abstract. Kèm corpus đa ngôn ngữ 3.1 nghìn tỷ token, giấy phép Apache 2.0 |
| Giới hạn recall/copy | [Zoology, arXiv 2312.04927](https://arxiv.org/abs/2312.04927) (2023); [Repeat After Me, arXiv 2402.01032](https://arxiv.org/abs/2402.01032) (2024); [Based, arXiv 2402.18668](https://arxiv.org/abs/2402.18668) (2024) | Zoology: 82% khoảng cách perplexity giữa gated-convolution và attention do khả năng recall; đề xuất MQAR (multi-query associative recall). Repeat After Me: chứng minh state cố định giới hạn việc chép chuỗi; Transformer 2 tầng chép được chuỗi dài hàm mũ |
| Giới hạn recall/copy | [Eliciting the Recall Capacity of Linear Attention, arXiv 2611.32969](https://arxiv.org/abs/2611.32969) (2026) | Huấn luyện LM thông thường không dạy linear attention chép từ context. Lặp câu trong context và đánh lại trọng số loss thu hẹp khoảng cách AR với softmax mà không đổi kiến trúc hay số token |
| Hybrid, mô hình công bố | [Jamba, arXiv 2403.19887](https://arxiv.org/abs/2403.19887) (2024); [Samba, arXiv 2406.07522](https://arxiv.org/abs/2406.07522) (ICLR 2025); [Hymba, arXiv 2411.13676](https://arxiv.org/abs/2411.13676) (2024) | Jamba: Transformer–Mamba–MoE, vừa một GPU 80GB, context 256K. Samba: Mamba + sliding window attention, passkey retrieval hoàn hảo ở 256K sau fine-tune 4K. Hymba: head attention và head SSM song song trong một tầng |
| Hybrid, mô hình công bố | [Nemotron-H, arXiv 2504.03624](https://arxiv.org/abs/2504.03624) (2025); [Nemotron Nano 2, arXiv 2508.14444](https://arxiv.org/abs/2508.14444) (2025); [Falcon-H1, arXiv 2507.22448](https://arxiv.org/abs/2507.22448) (2025) | Nemotron-H 8B và 56B, nhanh hơn tới 3 lần so với Transformer cùng cỡ. Nano 2 (9B) throughput cao hơn tới 6 lần ở 8K input, 16K output. Falcon-H1 từ 0.5B đến 34B, hỗ trợ 18 ngôn ngữ và context 256K theo abstract |
| Hybrid, mô hình công bố | [MiniMax-01, arXiv 2501.08313](https://arxiv.org/abs/2501.08313) (2025); [Kimi Linear, arXiv 2510.26692](https://arxiv.org/abs/2510.26692) (2025) | MiniMax-01: lightning attention + MoE, 456B tổng, 45.9B kích hoạt. Kimi Linear: KDA (Kimi Delta Attention, mở rộng Gated DeltaNet) xen MLA, giảm KV cache tới 75%, decode nhanh tới 6 lần ở 1M context, vượt full MLA cùng công thức huấn luyện |
| Phân tích thiết kế hybrid | [Systematic Analysis of Hybrid Linear Attention, arXiv 2507.06457](https://arxiv.org/abs/2507.06457) (2025, bản sửa 2026); [Hybrid Architectures, arXiv 2510.04800](https://arxiv.org/abs/2510.04800) (2025, bản sửa 2026) | 2507.06457 huấn luyện và công bố 72 mô hình (340M và 1.3B). Language modeling ổn định qua các tỷ lệ, recall tăng rõ khi tỷ lệ linear:full dưới 3:1. Khuyên HGRN-2 hoặc Gated DeltaNet ở tỷ lệ 3:1 đến 6:1 |
| Hybrid nhìn từ cơ chế | [Some Attention is All You Need for Retrieval, arXiv 2510.19861](https://arxiv.org/abs/2510.19861) (2025); [Balancing Memory Pathways, arXiv 2610.06750](https://arxiv.org/abs/2610.06750) (2026); [How Do Recurrent and Attention Layers Divide Labor, arXiv 2612.01267](https://arxiv.org/abs/2612.01267) (2026) | Bỏ attention trong RecurrentGemma và Jamba-Mini-1.6 làm retrieval về 0%. Hybrid dựa vào attention nhiều hơn vào state recurrent; SFT không cải thiện việc phối hợp hai đường nhớ. 2612.01267 phân tích Qwen3.5-4B và 9B |
| Distill Transformer → SSM/hybrid | [Mamba in the Llama, arXiv 2408.15237](https://arxiv.org/abs/2408.15237) (NeurIPS 2024); [MOHAWK, arXiv 2408.10189](https://arxiv.org/abs/2408.10189) (2024); [LoLCATs, arXiv 2410.10254](https://arxiv.org/abs/2410.10254) (ICLR 2025); [Llamba, arXiv 2502.14458](https://arxiv.org/abs/2502.14458) (2025) | Tái dùng projection của attention, giữ 1/4 tầng attention, làm được với GPU học thuật. LoLCATs: attention transfer bằng MSE rồi LoRA, dùng 0.4% số token của cách trước. Llamba 1B/3B/8B dùng dưới 0.1% dữ liệu huấn luyện thông thường |
| Distill, 2026 | [HALO / HypeNet, arXiv 2601.22156](https://arxiv.org/abs/2601.22156) (2026); [Retrieval-Aware Distillation, arXiv 2602.11374](https://arxiv.org/abs/2602.11374) (2026); [GenDistill, arXiv 2603.26556](https://arxiv.org/abs/2603.26556) (2026); [HyLo, arXiv 2604.24715](https://arxiv.org/abs/2604.24715) (2026) | HALO chuyển dòng Qwen3 với 2.3B token. Retrieval-Aware: giữ 2% head attention (10 head trong mô hình 1B) phục hồi trên 95% hiệu năng teacher ở tác vụ retrieval. GenDistill: mô hình 7B chênh 0.2 điểm với teacher khi chấm bằng log-likelihood nhưng chênh 20.8 điểm khi phải sinh câu trả lời |
| Reasoning trên hybrid | [M1, arXiv 2504.10449](https://arxiv.org/abs/2504.10449) (2025) | Hybrid Mamba distill từ reasoning model rồi RL. Nhanh hơn 3 lần so với Transformer cùng cỡ trên vLLM; trong cùng ngân sách thời gian, self-consistency cho độ đúng cao hơn |
| Ngôn ngữ ít tài nguyên | [Bangla Mamba-3 case study, MRL 2026](https://aclanthology.org/2026.mrl-1.22/) (ACL Anthology, không phải arXiv) | Transformer, Mamba-3, hybrid 24.5M tham số, 1B token tiếng Bangla, 5 seed mỗi kiến trúc. Mamba có perplexity thấp hơn rõ. Nhiều khác biệt giữa kiến trúc biến mất khi tính phương sai giữa các seed; Mamba-3 nhạy seed hơn Transformer |
| Tổng quan | Preserving Memory Function in Hybrid Language Models (Findings EMNLP 2026, [ACL Anthology](https://aclanthology.org/2026.findings-emnlp.1194/)) | Survey hybrid theo chức năng nhớ (state, evidence, access, granularity). Chỉ thấy front matter và abstract qua kết quả tìm kiếm, chưa mở toàn văn |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Retrieval-Aware Distillation, arXiv 2602.11374.** Chọn head attention cần giữ bằng ablation trên một tác vụ retrieval tổng hợp. Câu hỏi tự nhiên: head chọn bằng tác vụ tiếng Anh có đủ cho tiếng Việt không (SSM3). Mô hình 1B, hợp ngân sách học thuật.
2. **GenDistill, arXiv 2603.26556.** Testbed Qwen3-0.6B, so sánh đánh giá log-likelihood với đánh giá sinh. Khung đánh giá này dùng lại được cho câu hỏi distill có làm mất tiếng Việt không (SSM2).
3. **A Systematic Analysis of Hybrid Linear Attention, arXiv 2507.06457.** 72 checkpoint công khai ở hai cỡ nhỏ, dùng được ngay để đo recall đa ngôn ngữ theo tỷ lệ hybrid mà không phải huấn luyện (SSM1).

## Liên hệ với chủ đề khác
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): hybrid là cách giảm KV cache ở mức kiến trúc, còn eviction và quantization KV là cách giảm ở mức suy luận. Mamba in the Llama có thuật toán speculative decoding riêng cho SSM.
- [long-context](../../llm-evaluation/long-context/README.md): RULER, needle-in-a-haystack và ONERULER (arXiv 2503.01996, 26 ngôn ngữ) là thước đo recall chính của hybrid.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): chưa thấy mô hình tiếng Việt nào dựa trên SSM hay linear attention (search 2026-12-23).
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): hybrid được quảng bá vì sinh chuỗi suy nghĩ dài rẻ hơn (Nemotron Nano 2, M1).
- [mixture-of-experts](../mixture-of-experts/README.md): Jamba, MiniMax-01, Kimi Linear đều ghép hybrid với MoE.
- [diffusion-language-models](../diffusion-language-models/README.md): hướng kiến trúc khác cũng nhắm tốc độ sinh, nhưng giữ attention đầy đủ hai chiều.
- [sparse-autoencoders](../../llm-interpretability/sparse-autoencoders/README.md): phân tích head retrieval và chia việc giữa tầng recurrent và attention là bài toán interpretability.
