---
title: Gap của hệ thống phục vụ LLM
type: gap-analysis
topic: ml-systems/llm-serving-systems
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: hệ thống phục vụ LLM

**Phạm vi đã tra (2026-12-23):** 14 lần web search: (1) "Mooncake FAST 2025 usenix KVCache-centric disaggregated architecture", (2) "NanoFlow OSDI 2025 usenix presentation", (3) "S-LoRA MLSys 2024 proceedings Serving Thousands of Concurrent LoRA Adapters", (4) "CacheBlend EuroSys 2025 best paper", (5) "Punica multi-tenant LoRA serving MLSys 2024 proceedings; Vidur MLSys 2024", (6) "LLM serving agentic workflows multi-turn tool calls KV cache scheduling 2025 2026 OSDI NSDI EuroSys" (chế độ extended), (7) "Preble ICLR 2025 openreview distributed prompt scheduling", (8) "KVFlow NeurIPS 2025 prefix caching multi-agent workflows", (9) "Agentix NSDI 2026 serving engine LLM agents general programs usenix", (10) "Vidur simulation framework LLM inference MLSys 2024 proceedings", (11) "LLM inference serving energy efficiency GPU frequency SLO 2025 2026 paper EuroSys OR ASPLOS OR ISCA OR HPCA", (12) "tokenizer multilingual inference cost latency non-English languages LLM serving tokens premium Vietnamese", (13) "multi-LoRA serving prefix caching KV cache reuse across adapters agent workflows arXiv 2025 2026", (14) "LLM serving fairness multilingual tokenization language-aware scheduling SLO non-English requests cost per request".

Kiểm tra ID, tiêu đề, năm và comment của mọi bài arXiv trong README qua arXiv API (khi API báo 429 thì đọc trang arXiv abs). **Nguồn xác minh venue:** comment arXiv cho vLLM (SOSP 2023), Llumnix, Parrot, DistServe (OSDI 2024), CachedAttention (ATC 2024), PowerInfer (SOSP 2024), ML.ENERGY (NeurIPS D&B 2025), Tokenizer unfairness (NeurIPS 2023), TokenCake (EuroSys 2027), VoltanaLLM (ISC 2026); Semantic Scholar API cho Sarathi-Serve (OSDI), Splitwise (ISCA 2024), SGLang (NeurIPS 2024), DynamoLLM (HPCA 2025), VTC (OSDI); trang USENIX qua kết quả tìm kiếm cho Mooncake (FAST 2025), NanoFlow (OSDI 2025), Agentix (NSDI 2026); trang MLSys proceedings cho Punica; bản ghi NSF PAR cho S-LoRA (PDF ghi "5th MLSys", NSF ghi Proceedings of MLSys 6, chưa giải được chênh lệch này); comment arXiv và trang MSR cho Vidur (MLSys 2024); ICLR proceedings cho Preble; NeurIPS proceedings cho KVFlow; blog LMCache và tin UChicago cho CacheBlend (EuroSys 2025; Semantic Scholar còn ghi bản ở ACM TOCS). DBLP chặn truy cập tự động. Chỉ đọc abstract, chưa đọc toàn văn.

**Đã kiểm tra ID nhưng chưa đọc abstract** (không đưa vào bảng chính): LRAgent 2602.01053, ForkKV 2604.06370, Activated LoRA KV reuse 2512.17910, ICaRus 2603.13281 (kết quả tìm kiếm ghi ICLR 2026, chưa xác minh), Equinox 2508.16646, FairBatching 2510.14392, DLPM "Locality-aware Fair Scheduling" 2501.14312. **Đã đọc abstract, không đưa vào bảng:** CARTA 2612.14381, DualScale 2602.18755 (giảm năng lượng tới 39% prefill và 48% decode so với DistServe trên 16 H100), InferCept 2402.01869, LoongServe 2404.09526, GreenLLM 2508.16449 và throttLL'eM 2408.05235 (chỉ kiểm tra ID). **Chỉ thấy trong kết quả tìm kiếm, chưa mở trang abs:** LADS 2611.00881, MORTIS 2611.08638, 2605.06472, 2608.14624, TOPAS 2608.25523, Scepsy 2604.15186, Token Latency Fairness 2609.18112, Resource-Fair Scheduling 2608.02244, Tokenization Premium 2608.09046, African Language Tax 2606.24460. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Quản lý bộ nhớ KV cache và continuous batching | Đã lấp | vLLM 2309.06180, SGLang 2312.07104, Orca (OSDI 2022, nền) |
| Đánh đổi throughput và latency khi gộp prefill với decode | Đã lấp | Sarathi-Serve 2403.02310, NanoFlow 2408.12757 |
| Tách prefill và decode | Đã lấp | DistServe 2401.09670, Splitwise 2311.18677, Mooncake 2407.00079 |
| Lập lịch cụm, di chuyển request, prefix caching phân tán | Đã có | Llumnix 2406.03243, Preble 2407.00023 |
| KV cache nhiều tầng cho hội thoại nhiều lượt, RAG | Đã có | CachedAttention 2403.19708, CacheBlend 2405.16444, Mooncake |
| Phục vụ nhiều LoRA trên một base model | Đã lấp | S-LoRA 2311.03285, Punica 2310.18547 |
| Multi-LoRA cho agent, chia sẻ KV cache giữa adapter | Đã có (chủ yếu arXiv 2026, chưa đọc abstract) | LRAgent 2602.01053, ForkKV 2604.06370, 2512.17910, ICaRus 2603.13281 |
| Lập lịch theo chương trình hoặc workflow agent | Đã có | Parrot 2405.19888, Agentix 2502.13965, KVFlow 2507.07400, TokenCake 2510.18586 |
| Giữ KV cache trong lúc agent gọi tool | Đã có | Continuum 2511.02230 (TTL), CARTA 2612.14381 (phối hợp compaction, admission, eviction) |
| Đặc tả workload agentic thật | Đã có (2026) | M365 2610.22863, FreeInference 2612.11778 (trace công khai) |
| Sập kiểu metastable khi tăng tải với agent | Đã có, một bài | 2611.02543 (chỉ xét engine PD disaggregated) |
| Công bằng giữa client | Đã có (theo token) | VTC 2401.00588; theo tiêu đề và kết quả tìm kiếm: Equinox 2508.16646, FairBatching 2510.14392, DLPM 2501.14312 |
| Năng lượng dưới SLO | Đã có | DynamoLLM 2408.00741, VoltanaLLM 2509.04827, DualScale 2602.18755, ML.ENERGY 2505.06371 |
| Chênh lệch token giữa ngôn ngữ | Đã có (đo ở mức tokenizer, API) | 2305.15425 (NeurIPS 2023), Token Tax 2509.05486 (AfricaNLP 2026) |
| Phục vụ trên GPU tiêu dùng | Đã có (một người dùng) | PowerInfer 2312.12456 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **SERVE1** | **Công bằng và SLO theo nội dung, không theo token, khi phục vụ nhiều ngôn ngữ.** Đo tỷ lệ token tiếng Việt so với tiếng Anh trên tokenizer của các mô hình mở thường dùng (Qwen, Llama, Gemma, mô hình tiếng Việt), rồi cho thấy rate limit, VTC và SLO TPOT tính theo token làm người dùng tiếng Việt nhận ít nội dung hơn trên mỗi đơn vị "công bằng". Đề xuất hàm chi phí chuẩn hóa theo nội dung (ký tự, byte, hoặc số token tương đương tiếng Anh) và chứng minh chặn kiểu VTC | VTC định nghĩa công bằng bằng đếm token input và output. 2305.15425 cho thấy độ dài token chênh tới 15× giữa ngôn ngữ, ảnh hưởng chi phí và latency, nhưng chỉ đo ở tokenizer, không xét scheduler. Truy vấn (14) không thấy scheduler nào tính tới ngôn ngữ; truy vấn (12) không thấy số đo riêng cho tiếng Việt. Chưa thấy trong các nguồn đã tra (2026-12-23, truy vấn (12), (14)). Cần đọc Token Latency Fairness 2609.18112 và Resource-Fair 2608.02244 trước khi kết luận | chưa viết |
| **SERVE2** | **Giữ KV cache cho agent bằng cách đổi biểu diễn, chạy trong engine thật.** Kết hợp TTL (Continuum) với hạ KV cache của phiên đang nghỉ xuống int4 hoặc offload sang CPU, cài trong vLLM hoặc SGLang, đo trên trace FreeInference công khai với một GPU 24–48 GB và mô hình 7–8B | 2610.22863 cho thấy hạ xuống int4 (MRR) giảm tỷ lệ tính lại từ 63% (LRU) còn 13.6%, nhưng theo abstract là kết quả trace replay, không phải engine thật, và chưa đo ảnh hưởng tới chất lượng câu trả lời của agent. Continuum và CARTA không đổi biểu diễn KV. Chưa thấy bài cài MRR vào engine trong các nguồn đã tra (2026-12-23, truy vấn (6)) | chưa viết |
| **SERVE3** | **Metastability ở triển khai nhỏ, không disaggregated, và tác động của chính sách giữ cache.** Kiểm tra xem pin KV cache theo TTL (Continuum) có làm hệ dễ sập kéo dài sau đợt tăng tải không, trên engine colocated một hoặc vài GPU. Dùng mô hình fluid của 2611.02543 và mô phỏng (Vidur hoặc simulator riêng), rồi kiểm chứng trên 1–2 GPU | 2611.02543 chỉ xét engine PD disaggregated (thí nghiệm thật trên H200 1P3D) và so với Continuum như baseline, không phân tích việc pin cache có làm vòng phản hồi cache–population nặng hơn không. Chưa thấy phân tích cho triển khai nhỏ trong các nguồn đã tra (2026-12-23, truy vấn (6)) | chưa viết |
| **SERVE4** | **Năng lượng của việc giữ KV cache so với tính lại, cho phiên agent.** Đo joule mỗi phiên agent theo chính sách: giữ trên HBM, offload DRAM hoặc SSD, hay prefill lại. Dùng công cụ ML.ENERGY trên một GPU, trace FreeInference | Công trình năng lượng (DynamoLLM, VoltanaLLM, DualScale, ML.ENERGY) tối ưu theo request dưới SLO latency. Công trình agent (Continuum, KVFlow, TokenCake, 2610.22863) tối ưu latency, job completion time hoặc bộ nhớ. Theo abstract, chưa bài nào tính năng lượng của chính sách giữ cache. Chưa thấy trong các nguồn đã tra (2026-12-23, truy vấn (6), (11)) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| SERVE1 Công bằng theo nội dung, đa ngôn ngữ | Cao | Thấp: đo tokenizer không cần GPU; scheduler thử trên 1 GPU với mô hình 7–8B, quy mô cụm bằng Vidur | **Hướng chính**. Có góc tiếng Việt tự nhiên, bám artifact VTC. Rủi ro: reviewer hệ thống có thể coi là thay đổi nhỏ ở hàm chi phí, nên cần thêm phần chứng minh hoặc workload trace đa ngôn ngữ |
| SERVE2 Giữ KV bằng đổi biểu diễn | Trung bình | Trung bình: sửa engine (vLLM hoặc SGLang), 1 GPU 24–48 GB, trace công khai | **Làm trước** nếu có người quen code engine. Liên kết với kv-cache-speculative-decoding (quantized KV) |
| SERVE3 Metastability ở triển khai nhỏ | Trung bình | Thấp: chủ yếu mô phỏng và mô hình giải tích, kiểm chứng ngắn trên 1–2 GPU | Hợp với người mạnh lý thuyết hàng đợi. Đọc toàn văn 2611.02543 trước |
| SERVE4 Năng lượng giữ cache và tính lại | Trung bình | Thấp: đo trên 1 GPU, không huấn luyện | Thí nghiệm đo lường nhanh, có thể gộp vào SERVE2 thành một mục đánh giá |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "LLM serving fairness"; (2) "agent serving KV cache"; (3) "LLM serving energy"; (4) "LLM inference scheduling"; (5) "prefix caching serving"; (6) "LLM serving overload"; (7) "multilingual tokenization cost serving"; (8) "agent KV cache retention offloading"; (9) "energy KV cache recomputation"; (10) "metastable failure LLM serving". Venue ARR October 2026: (11) "KV cache"; (12) "tokenization cost languages". arXiv: `id_list` cho 2611.00391 (thấy qua tìm kiếm `abs:"KV cache" AND (abs:eviction OR abs:compression)`, bài nộp 2026-10-01 → 2026-12-23). Các truy vấn arXiv riêng cho serving bị giới hạn tần suất (HTTP 429) trong phiên. Chỉ đọc abstract. Bài đang review chưa qua bình duyệt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| SERVE1 Công bằng và SLO theo nội dung khi phục vụ nhiều ngôn ngữ | **Vẫn mở** | Separating Script and Vocabulary Effects ([FPNRyuXJC0](https://openreview.net/forum?id=FPNRyuXJC0)); Equal Tokens, Unequal Losses ([57mHZnnuEe](https://openreview.net/forum?id=57mHZnnuEe), ARR Oct 2026) | FPNRyuXJC0 đo kỹ hơn phần tokenizer (15 ngôn ngữ, bảy tokenizer) và 57mHZnnuEe cho thấy ngân sách KV cố định theo token phạt ngôn ngữ nhiều token. Không bài nào trong truy vấn (1)–(12) đưa chênh lệch này vào scheduler, rate limit hay định nghĩa công bằng kiểu VTC. Hai bài này làm phần động cơ của SERVE1 mạnh hơn và nên được trích |
| SERVE2 Giữ KV cho agent bằng cách đổi biểu diễn, chạy trong engine thật | **Bị đe dọa một phần** | ElasticKV ([T5pU0erow3](https://openreview.net/forum?id=T5pU0erow3)); SOFT-BIT KV ([FThYK1pTZc](https://openreview.net/forum?id=FThYK1pTZc)); Penelope (arXiv 2611.00391) | ElasticKV làm đúng ý "đổi biểu diễn KV theo áp lực bộ nhớ" trong paged runtime và so với vLLM có offloading. SOFT-BIT KV nén riêng cache tạm dừng của agent và đo cả chất lượng qua các lượt. Chưa thấy bài ghép TTL (Continuum) với hạ biểu diễn theo thời gian nghỉ của phiên, đo trên trace FreeInference. Phần còn mở hẹp lại thành chính sách "khi nào hạ, hạ bao nhiêu" theo thời gian chờ tool |
| SERVE3 Metastability ở triển khai nhỏ, tác động của chính sách giữ cache | **Bị đe dọa một phần** | AgentKV ([zLtopd1ATE](https://openreview.net/forum?id=zLtopd1ATE)); Flow-Controlled Scheduling for LLM Inference with Provable Stability Guarantees ([Dqj6aHeBKu](https://openreview.net/forum?id=Dqj6aHeBKu)) | AgentKV mô tả đúng vòng phản hồi dương cache–số context trên bốn GPU, dự đoán điểm khởi phát, và có Continuum-TTL làm baseline. Dqj6aHeBKu cho điều kiện ổn định với kiểm soát tốc độ nhận request. Theo abstract, chưa bài nào phân tích riêng việc pin cache theo TTL có làm hệ sập lâu hơn sau đợt tăng tải. Phần còn mở: hiện tượng trễ (hysteresis) sau đợt tăng tải, không chỉ điểm khởi phát |
| SERVE4 Năng lượng của giữ KV so với tính lại cho phiên agent | **Vẫn mở** | Watt Does a Benchmark Point Cost? ([NDLxJ6yqt1](https://openreview.net/forum?id=NDLxJ6yqt1)); ECO ([nABfUhZWr9](https://openreview.net/forum?id=nABfUhZWr9)) | Bài năng lượng mới đo theo năng lực mô hình hoặc cấu hình hệ disaggregated. NDLxJ6yqt1 thấy số token là proxy năng lượng kém (sai 18–24% cặp), củng cố lý do phải đo joule thật thay vì suy từ token tính lại. Chưa thấy bài tính năng lượng của chính sách giữ cache |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn gợi ý |
|---|---|---|---|
| SERVE5 | **Simulator có xếp đúng thứ hạng các chính sách giữ cache dưới áp lực bộ nhớ không.** AgentSimArena thấy áp lực bộ nhớ biến sai số nhỏ thành lớn và không simulator nào trong 10% ở mọi cấu hình; AgentServeSim báo 4.74% sai số và chọn đúng chính sách thắng. Nhiều bài SERVE (TTL, hạ biểu diễn, admission) được thử bằng mô phỏng. Câu hỏi hẹp: với các chính sách giữ cache (LRU, TTL, AgentKV-kiểu admission, hạ int4), simulator có giữ đúng thứ tự xếp hạng ở vùng gần KV-cache collapse không, kiểm chứng trên 1–2 GPU | Hai bài đánh giá simulator nói chung; chưa thấy bài đánh giá riêng ở vùng gần sập cache trong truy vấn (1)–(12) | Tu1QWkBOX4, bl2A41q92N, zLtopd1ATE (ICLR 2027 submission) |
