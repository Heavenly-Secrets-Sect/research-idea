---
title: "Chủ đề: Hệ thống phục vụ LLM (LLM serving systems)"
type: topic
topic: ml-systems/llm-serving-systems
status: active
owner:
date: 2026-12-23
---

# Hệ thống phục vụ LLM (LLM serving systems)

- **LLM serving:** phần hệ thống nhận request từ nhiều người dùng, xếp lịch chạy trên GPU và trả token về. Hai chỉ số latency chính là *TTFT* (time to first token, thời gian tới token đầu tiên) và *TPOT* (time per output token, thời gian mỗi token sinh ra sau đó). *Goodput* là số request mỗi giây phục vụ được mà vẫn đạt *SLO* (service level objective, ngưỡng latency đã cam kết).
- **Batching và quản lý bộ nhớ:** *continuous batching* (gộp request ở mức từng iteration, thêm request mới khi request cũ xong; xuất phát từ Orca, OSDI 2022, chỉ dùng làm nền) và *PagedAttention* (chia KV cache thành trang như bộ nhớ ảo, vLLM). *Chunked prefill* chia phần prefill (xử lý prompt) thành nhiều khúc để không chặn phần decode (sinh từng token).
- **Prefill–decode disaggregation:** chạy prefill và decode trên hai nhóm GPU khác nhau rồi chuyển KV cache sang (DistServe, Splitwise, Mooncake), vì hai pha có đặc tính tính toán khác hẳn nhau.
- **Tái sử dụng KV cache giữa request:** *prefix caching* (giữ KV cache của phần prompt chung, ví dụ RadixAttention trong SGLang), lưu KV cache nhiều tầng (GPU, DRAM, SSD) cho hội thoại nhiều lượt.
- **Workload mới:** phục vụ nhiều adapter LoRA trên một base model (multi-LoRA serving), và workload *agentic* (agent gọi LLM xen kẽ với tool, context dài dần, có khoảng chờ tool hoặc người dùng). Thêm vào đó là bài toán công bằng giữa client và năng lượng tiêu thụ.

**Phạm vi:** chủ đề này xét tầng hệ thống: lập lịch, batching, quản lý và di chuyển KV cache giữa request, phân bổ GPU, năng lượng. Các kỹ thuật ở mức thuật toán làm thay đổi phép tính, như nén hoặc eviction KV cache trong một request và speculative decoding, thuộc [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md). Lượng tử hóa trọng số thuộc [llm-quantization](../../efficient-inference/llm-quantization/README.md). Cách huấn luyện và gộp LoRA thuộc [peft-model-merging](../../efficient-training/peft-model-merging/README.md); ở đây chỉ xét việc phục vụ nhiều adapter. Ranh giới mờ: CacheBlend (ghép KV cache của nhiều đoạn RAG) được để ở đây vì đóng góp chính là hệ thống tái sử dụng cache giữa request.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23: web search, arXiv API (kiểm tra ID, tiêu đề, năm, comment venue), trang arXiv abs, Semantic Scholar API, và trang USENIX, MLSys, ICLR, NeurIPS proceedings qua kết quả tìm kiếm. DBLP chặn truy cập tự động nên không dùng được. Chỉ đọc abstract, chưa đọc toàn văn bài nào. Nguồn xác minh venue của từng bài ghi ở [gaps.md](gaps.md).

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [vLLM / PagedAttention, arXiv 2309.06180](https://arxiv.org/abs/2309.06180) (SOSP 2023) | Quản lý KV cache theo trang như bộ nhớ ảo, gần như không lãng phí bộ nhớ, chia sẻ cache trong và giữa request. Throughput tăng 2–4× ở cùng latency so với FasterTransformer và Orca |
| Nền tảng | [SGLang, arXiv 2312.07104](https://arxiv.org/abs/2312.07104) (NeurIPS 2024) | Ngôn ngữ frontend và runtime cho chương trình LLM nhiều lời gọi. RadixAttention tái sử dụng KV cache theo cây prefix; FSM nén để sinh output có cấu trúc nhanh hơn. Throughput tới 6.4× |
| Lập lịch, batching | [Sarathi-Serve, arXiv 2403.02310](https://arxiv.org/abs/2403.02310) (OSDI 2024) | Chunked prefill và lịch "stall-free" thêm request mới mà không dừng decode. So với vLLM: serving capacity 2.6× (Mistral-7B, 1 A100), tới 3.7× (Yi-34B, 2 A100) |
| Lập lịch, batching | [NanoFlow, arXiv 2408.12757](https://arxiv.org/abs/2408.12757) (OSDI 2025) | Chia batch thành nano-batch để chồng các thao tác dùng tài nguyên khác nhau trong một GPU. Theo kết quả tìm kiếm: throughput 1.91× so với hệ thống tốt nhất, đạt 50–72% throughput tối ưu |
| Disaggregation | [DistServe, arXiv 2401.09670](https://arxiv.org/abs/2401.09670) (OSDI 2024) | Tách prefill và decode sang GPU khác nhau, tối ưu riêng phân bổ và parallelism cho từng pha theo SLO TTFT và TPOT. Phục vụ 7.4× request hoặc SLO chặt hơn 12.6× |
| Disaggregation | [Splitwise, arXiv 2311.18677](https://arxiv.org/abs/2311.18677) (ISCA 2024) | Đặc tả hai pha: prompt nặng tính toán, sinh token nặng bộ nhớ. Đặt hai pha lên máy khác loại. Throughput 1.4× với chi phí thấp hơn 20%, hoặc 2.35× ở cùng chi phí và công suất |
| Disaggregation | [Mooncake, arXiv 2407.00079](https://arxiv.org/abs/2407.00079) (FAST 2025, Best Paper theo kết quả tìm kiếm; bản mở rộng ở ACM TOS) | Nền tảng phục vụ Kimi. Kiến trúc lấy KV cache làm trung tâm, gom CPU, DRAM, SSD thành kho KV cache phân tán, có chính sách từ chối sớm khi quá tải. Abstract arXiv: xử lý thêm 75% request với workload thật. Theo kết quả tìm kiếm, abstract bản FAST ghi 115% (A800) và 107% (H800); chưa đối chiếu |
| Lập lịch cụm | [Llumnix, arXiv 2406.03243](https://arxiv.org/abs/2406.03243) (OSDI 2024) | Di chuyển (live migration) request và KV cache giữa các instance để cân tải, giảm phân mảnh, ưu tiên theo SLO. Tail latency giảm một bậc, tiết kiệm tới 36% chi phí |
| Công bằng | [Fairness in Serving LLMs (VTC), arXiv 2401.00588](https://arxiv.org/abs/2401.00588) (OSDI 2024) | Định nghĩa công bằng theo hàm chi phí đếm token input và output. Virtual Token Counter chứng minh chặn trên 2× cho chênh lệch dịch vụ giữa hai client |
| Prefix caching phân tán | [Preble, arXiv 2407.00023](https://arxiv.org/abs/2407.00023) (ICLR 2025) | Lập lịch prompt trên nhiều GPU, cân bằng giữa tái sử dụng prefix và cân tải. Theo kết quả tìm kiếm: average latency tốt hơn 1.5–14.5×, p99 2–10× |
| Mô phỏng | [Vidur, arXiv 2405.05465](https://arxiv.org/abs/2405.05465) (MLSys 2024) | Mô phỏng hiệu năng LLM inference từ profiling và mô hình dự đoán, kèm Vidur-Bench và Vidur-Search tìm cấu hình. Theo kết quả tìm kiếm: sai số latency dưới 9% (arXiv) hoặc dưới 5% (trang poster MLSys), chưa đối chiếu |
| Nhiều lượt, KV nhiều tầng | [CachedAttention, arXiv 2403.19708](https://arxiv.org/abs/2403.19708) (USENIX ATC 2024) | Lưu KV cache của hội thoại nhiều lượt ở các tầng bộ nhớ rẻ, nạp trước theo layer. TTFT giảm tới 87%, prefill throughput tới 7.8×, chi phí end-to-end giảm tới 70% |
| Tái sử dụng KV cho RAG | [CacheBlend, arXiv 2405.16444](https://arxiv.org/abs/2405.16444) (EuroSys 2025, Best Paper theo blog LMCache và tin UChicago) | Dùng lại KV cache của đoạn văn không nằm ở prefix, chỉ tính lại một phần nhỏ token. TTFT giảm 2.2–3.3×, throughput tăng 2.8–5× so với tính lại toàn bộ |
| Multi-LoRA | [S-LoRA, arXiv 2311.03285](https://arxiv.org/abs/2311.03285) (MLSys 2024, theo bản ghi NSF PAR) | Adapter để ở RAM, nạp lên GPU khi cần. Unified Paging quản lý chung adapter và KV cache. Throughput tới 4× so với HuggingFace PEFT và vLLM (hỗ trợ LoRA đơn giản), phục vụ hàng nghìn adapter |
| Multi-LoRA | [Punica, arXiv 2310.18547](https://arxiv.org/abs/2310.18547) (MLSys 2024) | Kernel CUDA batch các LoRA khác nhau trên một bản base model. Throughput 12×, thêm 2ms mỗi token |
| Ứng dụng nhiều lời gọi | [Parrot, arXiv 2405.19888](https://arxiv.org/abs/2405.19888) (OSDI 2024) | Semantic Variable để lộ cấu trúc ứng dụng (luồng dữ liệu giữa các request) cho dịch vụ LLM. Cải thiện tới một bậc độ lớn ở ứng dụng thực tế |
| Agentic | [Agentix (bản arXiv tên Autellix), arXiv 2502.13965](https://arxiv.org/abs/2502.13965) (NSDI 2026, theo trang USENIX qua kết quả tìm kiếm) | Coi chương trình agent là đơn vị lập lịch, ưu tiên lời gọi LLM theo lịch sử của chương trình để tránh head-of-line blocking. Throughput chương trình 4–15× ở cùng latency so với vLLM |
| Agentic | [KVFlow, arXiv 2507.07400](https://arxiv.org/abs/2507.07400) (NeurIPS 2025) | Agent Step Graph ước lượng bao lâu nữa mỗi agent chạy lại, dùng để evict và prefetch KV cache. Theo kết quả tìm kiếm: tới 1.83× (một workflow) và 2.19× (nhiều workflow) so với SGLang có hierarchical radix cache |
| Agentic | [TokenCake, arXiv 2510.18586](https://arxiv.org/abs/2510.18586) (EuroSys 2027, theo comment arXiv) | Offload KV cache của agent đang chờ function call, chia bộ nhớ GPU ưu tiên agent trên critical path. End-to-end latency giảm tới 47.06% khi thiếu bộ nhớ so với vLLM |
| Agentic | [Continuum, arXiv 2511.02230](https://arxiv.org/abs/2511.02230) (arXiv 2025, chưa thấy venue) | Giữ KV cache trên GPU với time-to-live trong lúc agent gọi tool, TTL tính từ chi phí nạp lại và độ trễ hàng đợi. Job completion time trung bình tốt hơn 8× trên SWE-Bench, BFCL, OpenHands |
| Agentic, đặc tả workload | [KV Residency in Production-Scale Agentic Workloads, arXiv 2610.22863](https://arxiv.org/abs/2610.22863) (arXiv 2026, chưa thấy venue) | 4 trace thật của Microsoft M365, hơn 121 triệu lời gọi. Khoảng 80% token context lấy từ prefix cache. Ở ngân sách bằng 1/10 giờ cao điểm: LRU làm 63% lời gọi Deep Research phải tính lại, hạ KV cache xuống int4 (MRR) còn 13.6% |
| Agentic, đặc tả workload | [Human-Driven Agentic Workloads, arXiv 2612.11778](https://arxiv.org/abs/2612.11778) (arXiv 2026, chưa thấy venue) | 3.7 tháng trace FreeInference, 209B token input, 12K phiên, 13 harness. Phiên dài, xen kẽ vòng LLM–tool và khoảng người dùng nghỉ; giữ KV cache 15 phút đã thu được phần lớn lợi ích tái sử dụng. Trace công khai |
| Agentic, độ bền | [Metastability in Agent Serving, arXiv 2611.02543](https://arxiv.org/abs/2611.02543) (arXiv 2026, chưa thấy venue) | Một đợt tăng tải 10 phút trên SGLang có PD disaggregation làm goodput giảm khoảng 88% trong giờ sau đó, dù tải đã về mức cũ. Hệ Basin đạt goodput 1.20–1.70× Continuum |
| Năng lượng | [DynamoLLM, arXiv 2408.00741](https://arxiv.org/abs/2408.00741) (HPCA 2025) | Tự cấu hình lại cụm (số instance, parallelism, tần số GPU) để tối ưu năng lượng dưới SLO. Tiết kiệm 53% năng lượng, 38% carbon vận hành, 61% chi phí |
| Năng lượng | [VoltanaLLM, arXiv 2509.04827](https://arxiv.org/abs/2509.04827) (ISC High Performance 2026, theo comment arXiv) | Chọn tần số GPU theo từng iteration cho prefill và decode trong hệ disaggregated, có router theo trạng thái. Đường năng lượng theo tần số hình chữ U. Giảm tới 36.3% năng lượng so với tần số tối đa cố định |
| Năng lượng | [ML.ENERGY Benchmark, arXiv 2505.06371](https://arxiv.org/abs/2505.06371) (NeurIPS 2025 Datasets and Benchmarks) | Bộ đo năng lượng inference trong điều kiện phục vụ thật, 40 kiến trúc mô hình, 6 tác vụ. Gợi ý tối ưu tự động có lúc tiết kiệm hơn 40% mà không đổi phép tính |
| Tài nguyên thấp | [PowerInfer, arXiv 2312.12456](https://arxiv.org/abs/2312.12456) (SOSP 2024) | Inference trên một GPU tiêu dùng: neuron "nóng" đặt trên GPU, neuron "lạnh" tính trên CPU. Nhanh hơn llama.cpp tới 11.69× trên RTX 4090; OPT-30B đạt 82% tốc độ sinh token của A100 |
| Đa ngôn ngữ | [Tokenizers Introduce Unfairness Between Languages, arXiv 2305.15425](https://arxiv.org/abs/2305.15425) (NeurIPS 2023) | Cùng nội dung dịch sang ngôn ngữ khác có độ dài token chênh tới 15×, kéo theo chênh lệch chi phí, latency và lượng context dùng được |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Fairness in Serving LLMs (VTC), OSDI 2024.** Định nghĩa công bằng bằng đếm token, nên là điểm vào tự nhiên cho SERVE1 (công bằng khi tokenizer chênh giữa ngôn ngữ). Có artifact tái lập, chạy được trên một GPU.
2. **Continuum, arXiv 2511.02230,** đọc cùng **trace FreeInference (arXiv 2612.11778).** Continuum là baseline giữ KV cache theo TTL cho agent; trace FreeInference công khai, dùng được cho SERVE2 mà không cần cụm lớn.
3. **Vidur, MLSys 2024.** Mô phỏng thay cho GPU thật, giúp nhóm ít GPU thử chính sách lập lịch ở quy mô cụm (SERVE1, SERVE3).

## Liên hệ với chủ đề khác
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): nén và eviction KV cache trong một request, speculative decoding. Hạ KV cache xuống int4 (MRR trong 2610.22863) nằm giữa hai chủ đề.
- [llm-quantization](../../efficient-inference/llm-quantization/README.md): lượng tử hóa trọng số giảm bộ nhớ, làm tăng chỗ cho KV cache khi phục vụ.
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): huấn luyện LoRA; S-LoRA, Punica và các bài multi-LoRA cho agent (LRAgent, ForkKV) là phía phục vụ.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): compaction context trong harness làm vỡ prefix cache; CARTA (arXiv 2612.14381) phối hợp compaction với eviction.
- [agent-memory](../../llm-agents/agent-memory/README.md): memory qua nhiều phiên quyết định context của phiên agent, do đó quyết định lượng KV cache cần giữ.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): độ dài token tiếng Việt quyết định chi phí và latency khi phục vụ (SERVE1).
