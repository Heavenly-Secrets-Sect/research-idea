---
title: "Chủ đề: Diffusion language model (dLLM)"
type: topic
topic: llm-architecture/diffusion-language-models
status: active
owner:
date: 2026-12-23
---

# Diffusion language model (dLLM)

- **Diffusion language model (DLM, dLLM):** mô hình sinh văn bản bằng cách khử nhiễu dần cả chuỗi, thay vì sinh từng token từ trái sang phải như mô hình *autoregressive* (AR). Dạng phổ biến nhất là **masked diffusion**: chuỗi bị che (mask) ngẫu nhiên một tỷ lệ token, mô hình Transformer hai chiều học đoán lại token bị che (MDLM, LLaDA, Dream). SEDD là một dạng khác, học tỷ lệ giữa các xác suất (score entropy).
- **Parallel decoding:** mỗi bước khử nhiễu mở (unmask) nhiều token cùng lúc, nên số bước có thể ít hơn số token. Cái giá: các token mở cùng bước được đoán độc lập với nhau (giả định *conditional independence*), nên chất lượng giảm khi chúng phụ thuộc mạnh.
- **KV cache cho dLLM:** attention hai chiều làm key/value thay đổi qua mỗi bước, nên không dùng KV cache kiểu AR được. Các cách gần đúng: cache theo block (Fast-dLLM), cache trễ (dKV-Cache), hoặc *block diffusion* (AR giữa các block, diffusion trong block) để dùng KV cache đúng nghĩa.
- **RL cho dLLM:** log-likelihood của dLLM không tính chính xác được, chỉ có cận dưới ELBO, nên các thuật toán kiểu GRPO cần ước lượng policy ratio. Đây là chỗ các phương pháp khác nhau (diffu-GRPO, VRPO, wd1, DMPO, DiPO).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23: web search, trang arXiv abs (đã đối chiếu ID, tiêu đề, ngày, comment về venue), trang mô hình Gemini Diffusion và blog DiffusionGemma của Google. Chỉ đọc abstract và trang giới thiệu, chưa đọc toàn văn bài nào. Venue ghi theo trường comment trên arXiv; chỗ nào lấy từ nguồn khác thì ghi rõ. Không gặp bài bị rút trong các lần tra.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract hoặc trang công bố |
|---|---|---|
| Nền tảng | [SEDD, arXiv 2310.16834](https://arxiv.org/abs/2310.16834) (ICML 2024 Oral) | Loss score entropy cho diffusion rời rạc. Giảm perplexity 25–75% so với các DLM trước, cạnh tranh với AR cùng cỡ, vượt GPT-2 |
| Nền tảng | [MDLM, arXiv 2406.07524](https://arxiv.org/abs/2406.07524) (NeurIPS 2024) | Objective Rao-Blackwell hóa, là hỗn hợp các loss masked LM cổ điển. Tiệm cận perplexity của AR |
| Mô hình lớn | [LLaDA, arXiv 2502.09992](https://arxiv.org/abs/2502.09992) (2025) | Masked diffusion 8B huấn luyện từ đầu. Cạnh tranh LLaMA3 8B về in-context learning. Vượt GPT-4o ở tác vụ hoàn thành bài thơ đảo ngược (reversal curse) |
| Chuyển từ AR | [DiffuLLaMA, arXiv 2410.17891](https://arxiv.org/abs/2410.17891) (ICLR 2025); [Dream 7B, arXiv 2508.15487](https://arxiv.org/abs/2508.15487) (2025); [LLaDA2.0, arXiv 2512.15745](https://arxiv.org/abs/2512.15745) (2025) | Chuyển GPT2 và LLaMA (127M–7B) với dưới 200B token. Dream khởi tạo từ AR (theo kết quả tìm kiếm là Qwen2.5 7B, abstract chỉ ghi "AR-based LLM initialization"). LLaDA2.0 chuyển AR thành dLLM MoE 16B và 100B, công khai cả hai |
| Thương mại (theo báo cáo) | [Mercury, arXiv 2506.17298](https://arxiv.org/abs/2506.17298) (2025); [Gemini Diffusion](https://deepmind.google/models/gemini-diffusion/) (trang DeepMind); [DiffusionGemma](https://blog.google/innovation-and-ai/technology/developers-tools/diffusion-gemma-faster-text-generation/) (blog Google, 2026-06-10) | Mercury Coder Mini và Small: 1109 và 737 token/giây trên H100 theo đánh giá của Artificial Analysis (số từ abstract). Gemini Diffusion: bản demo thử nghiệm, 1,479 token/giây không tính overhead 0.84 giây; Global MMLU (Lite) 69.1% so với 79.0% của Gemini 2.0 Flash-Lite (bảng trên trang). DiffusionGemma: MoE 26B, kích hoạt 3.8B, trọng số Apache 2.0, "1000+" token/giây trên một H100; blog nói lợi thế giảm khi phục vụ nhiều request |
| Block diffusion, lai AR | [BD3-LM, arXiv 2503.09573](https://arxiv.org/abs/2503.09573) (ICLR 2025 Oral); [D2F, arXiv 2508.09192](https://arxiv.org/abs/2508.09192) (2025) | AR giữa các block, diffusion trong block: sinh độ dài tùy ý, dùng được KV cache. D2F nhanh hơn LLaMA3 và Qwen2.5 trên 2.5 lần ở GSM8K, nhanh hơn LLaDA và Dream gốc trên 50 lần |
| KV cache, tăng tốc | [Fast-dLLM, arXiv 2505.22618](https://arxiv.org/abs/2505.22618) (ICLR 2026 theo [proceedings.iclr.cc](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5d8d4e6061c3ba96c240b7fa1ae3471d-Abstract-Conference.html)); [dKV-Cache, arXiv 2505.15781](https://arxiv.org/abs/2505.15781) (2025) | Fast-dLLM: KV cache gần đúng theo block cộng parallel decoding theo ngưỡng confidence, throughput tăng tới 27.6 lần trên LLaDA và Dream. dKV-Cache: cache trễ, tăng tốc 2–10 lần |
| Giới hạn parallel decoding | [ParallelBench, arXiv 2510.04767](https://arxiv.org/abs/2510.04767) (ICLR 2026); [Parallelism and Generation Order in MDLMs, arXiv 2601.15593](https://arxiv.org/abs/2601.15593) (2026) | ParallelBench: tác vụ dễ với người và với AR nhưng dLLM sụp khi giải mã song song; chiến lược hiện tại không tự điều chỉnh độ song song. 2601.15593: 8 MDLM (tới 100B), 58 benchmark; MDLM vẫn kém AR cùng cỡ, chủ yếu vì mất phụ thuộc giữa token |
| Parallel decoding có xét phụ thuộc | [DEMASK, arXiv 2604.02560](https://arxiv.org/abs/2604.02560) (2026); [AXON, arXiv 2606.04236](https://arxiv.org/abs/2606.04236) (2026) | DEMASK: đầu dự đoán phụ thuộc cặp giữa vị trí bị che, nhanh 1.7–2.2 lần trên Dream-7B mà giữ hoặc tăng độ đúng. AXON: training-free, chọn token "neo" để hỗ trợ các vị trí còn chưa chắc |
| RL cho dLLM | [d1 / diffu-GRPO, arXiv 2504.12216](https://arxiv.org/abs/2504.12216) (2025); [LLaDA 1.5 / VRPO, arXiv 2505.19223](https://arxiv.org/abs/2505.19223) (2025); [wd1, arXiv 2507.08838](https://arxiv.org/abs/2507.08838) (ICLR 2026) | d1: masked SFT rồi diffu-GRPO. VRPO giảm phương sai ước lượng ELBO; LLaDA 1.5 tăng GSM8K +4.7, HumanEval +3.0, IFEval +4.0. wd1 bỏ policy ratio, tới 84.5% GSM8K và 44.2% MATH500 sau 20 bước RL |
| RL cho dLLM | [DMPO, arXiv 2510.08233](https://arxiv.org/abs/2510.08233) (2025; ICML 2026 theo kết quả tìm kiếm); [DiRL / DiPO, arXiv 2512.22234](https://arxiv.org/abs/2512.22234) (2025) | DMPO khớp phân phối với phân phối nghiêng theo reward, tăng tới 39.63 điểm so với baseline RL khác. DiPO được tác giả gọi là bản GRPO không thiên lệch đầu tiên cho dLLM theo block |
| So sánh với AR | [Diffusion Beats AR in Data-Constrained Settings, arXiv 2507.15857](https://arxiv.org/abs/2507.15857) (2025); [DLMs are Super Data Learners, arXiv 2511.03276](https://arxiv.org/abs/2511.03276) (2025); [What Makes DLMs Super Data Learners?, arXiv 2510.04071](https://arxiv.org/abs/2510.04071) (2025) | Khi dữ liệu duy nhất ít và lặp nhiều epoch, diffusion vượt AR. 2511.03276: DLM 1.7B trên 10B token Python duy nhất vượt AR cùng thiết lập. 2510.04071 phản biện: phần lớn lợi thế do che ngẫu nhiên đầu vào, dropout và weight decay cho AR lợi tương tự. Hai bài này mâu thuẫn một phần: 2511.03276 nói nhiễu đầu vào hay nhiễu tham số không lấp được khoảng cách |
| Agent, đầu ra có cấu trúc | [Bitter Lesson of DLMs for Agentic Workflows, arXiv 2601.12979](https://arxiv.org/abs/2601.12979) (ACL 2026); [Constrained Decoding of Diffusion LLMs with CFGs, arXiv 2508.10111](https://arxiv.org/abs/2508.10111) (2025) | LLaDA, Dream thất bại có hệ thống trên AgentBoard và BFCL: lặp lại hành động, không giữ được JSON schema chặt. 2508.10111 đưa ra constrained decoding theo văn phạm phi ngữ cảnh đầu tiên cho dLLM |
| Ngôn ngữ ngoài tiếng Anh | [Diffutron, arXiv 2603.20466](https://arxiv.org/abs/2603.20466) (2026); [TRAC, arXiv 2611.25643](https://arxiv.org/abs/2611.25643) (CCMT 2026) | Diffutron: MDLM tiếng Thổ Nhĩ Kỳ 307M (theo kết quả tìm kiếm), continual pre-training bằng LoRA trên encoder đa ngôn ngữ; tác giả nói cạnh tranh với baseline nhiều tỷ tham số. TRAC: dịch máy bằng dLLM, điều chỉnh độ dài đích theo câu nguồn |
| Tổng quan | [A Survey on Diffusion Language Models, arXiv 2508.10875](https://arxiv.org/abs/2508.10875) (2025, có bản sửa sau) | Phân loại tiền huấn luyện, hậu huấn luyện, chiến lược suy luận (song song, cache), mở rộng đa phương thức |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **ParallelBench, arXiv 2510.04767 (ICLR 2026).** Có phân tích lý thuyết, tác vụ tổng hợp và benchmark công khai. Khung này dựng lại được cho tiếng Việt, nơi một từ thường gồm nhiều âm tiết và dấu thanh phụ thuộc chặt vào nhau (DLM1).
2. **Diffusion Beats AR in Data-Constrained Settings, arXiv 2507.15857, đọc cùng 2510.04071.** Thí nghiệm cỡ nhỏ, câu hỏi rõ, và có tranh luận mở về cơ chế. Hợp để thử với dữ liệu tiếng Việt hữu hạn (DLM2).
3. **wd1, arXiv 2507.08838 (ICLR 2026).** RL rẻ (20 bước) trên LLaDA-8B, có code. Dễ làm baseline cho RL dLLM trên đề toán tiếng Việt (DLM4).

## Liên hệ với chủ đề khác
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): KV cache gần đúng của dLLM và speculative decoding đều nhắm giảm độ trễ sinh. Chủ đề đó lo KV cache của mô hình AR.
- [ssm-linear-attention](../ssm-linear-attention/README.md): một hướng kiến trúc khác nhắm tốc độ sinh, bằng cách bỏ KV cache thay vì sinh song song.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): d1, wd1, DMPO, DiPO là RLVR chuyển sang dLLM.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): chưa thấy dLLM tổng quát nào cho tiếng Việt (search 2026-12-23). Benchmark tiếng Việt có sẵn dùng được để đo các dLLM mở.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md) và [gui-computer-agents](../../llm-agents/gui-computer-agents/README.md): 2601.12979 cho thấy dLLM hiện chưa dùng được làm lõi agent.
- [mixture-of-experts](../mixture-of-experts/README.md): LLaDA2.0 và DiffusionGemma đều là dLLM MoE.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): lợi thế khi dữ liệu hữu hạn của dLLM là một cách khác để đối phó thiếu dữ liệu, so với sinh dữ liệu tổng hợp.
