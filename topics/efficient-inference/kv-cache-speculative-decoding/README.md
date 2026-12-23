---
title: "Chủ đề: Nén KV cache, speculative decoding và phục vụ long-context"
type: topic
topic: efficient-inference/kv-cache-speculative-decoding
status: active
owner:
date: 2026-12-22
---

# Nén KV cache, speculative decoding và phục vụ long-context

- **KV cache:** bộ nhớ lưu key và value của các token đã xử lý, để khi sinh token mới không phải tính lại attention từ đầu. Bộ nhớ này tăng tuyến tính theo độ dài context và thường là nút cổ chai khi chạy long-context.
- **Nén KV cache:** gồm *eviction* (loại bớt token khỏi cache theo một điểm số, ví dụ H2O, SnapKV), giữ *attention sink* (vài token đầu luôn nhận nhiều attention, như StreamingLLM), và *quantization* (lượng tử hóa: lưu key/value bằng ít bit hơn, ví dụ KIVI, KVQuant).
- **Speculative decoding:** một mô hình nháp (draft model) hoặc các đầu dự đoán phụ đoán trước nhiều token, rồi mô hình chính (verifier) kiểm tra song song và giữ phần đúng. Tốc độ phụ thuộc *acceptance rate* (tỷ lệ token nháp được chấp nhận).
- **Phục vụ long-context (serving):** quản lý bộ nhớ khi phục vụ nhiều request, ví dụ PagedAttention trong vLLM chia KV cache thành các trang (page) như bộ nhớ ảo.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22, chủ yếu đọc abstract (qua arXiv API) và snippet. Mọi arXiv ID trong bảng đã được đối chiếu tiêu đề và năm trên arXiv, trừ chỗ ghi "(chưa xác minh)".

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Serving | [vLLM / PagedAttention, SOSP 2023, arXiv 2309.06180](https://arxiv.org/abs/2309.06180) | Quản lý KV cache theo trang, giảm phân mảnh bộ nhớ khi phục vụ nhiều request |
| Eviction | [H2O, arXiv 2306.14048](https://arxiv.org/abs/2306.14048); [SnapKV, arXiv 2404.14469](https://arxiv.org/abs/2404.14469); [PyramidKV, arXiv 2406.02069](https://arxiv.org/abs/2406.02069); [Ada-KV, NeurIPS 2025, arXiv 2407.11550](https://arxiv.org/abs/2407.11550) | Giữ token "heavy hitter" theo attention; chọn token theo cửa sổ quan sát cuối prompt; phân bổ ngân sách khác nhau theo layer hoặc theo head |
| Attention sink | [StreamingLLM, ICLR 2024, arXiv 2309.17453](https://arxiv.org/abs/2309.17453) | Giữ vài token đầu (sink) cộng cửa sổ trượt để sinh văn bản dài vô hạn |
| Quantized KV | [KIVI, ICML 2024, arXiv 2402.02750](https://arxiv.org/abs/2402.02750); [KVQuant, NeurIPS 2024, arXiv 2401.18079](https://arxiv.org/abs/2401.18079) | Lượng tử hóa key theo kênh và value theo token xuống khoảng 2 bit, không cần huấn luyện lại |
| Reasoning model | [R-KV, NeurIPS 2025, arXiv 2505.24133](https://arxiv.org/abs/2505.24133) | Nén KV cho output dài của reasoning model, chấm cả độ quan trọng và độ lặp. Lưu ý: tỷ lệ cache giữ lại khác nhau giữa các phiên bản abstract (theo snippet tra ngày 2026-12-22), cần đọc bản v4 |
| Đa lượt, agent | [EpiCache, ICML 2026, arXiv 2509.17396](https://arxiv.org/abs/2509.17396); [MEMENTO, arXiv 2612.10360](https://arxiv.org/abs/2612.10360) | Eviction theo query hiện tại làm hỏng các lượt sau. MEMENTO cho mô hình "đọc lại" context để chọn token mà query tương lai sẽ cần; theo abstract, gần bằng full cache trên BrowseComp-Plus và SWE-bench Verified với khoảng 12% KV cache (mô hình reasoning cỡ 30B) |
| Đánh giá, cạm bẫy | [KV cache compression benchmark, arXiv 2407.01527](https://arxiv.org/abs/2407.01527); [The Pitfalls of KV Cache Compression, ACL 2026](https://aclanthology.org/2026.acl-long.1926/); [Protection Is (Nearly) All You Need, arXiv 2605.18053](https://arxiv.org/abs/2605.18053) | Pitfalls: trên IFEval với Llama3.1 8B và Qwen2.5 14B, một số chỉ dẫn bị "quên" nhanh hơn khi nén, có cả rò rỉ system prompt. 2605.18053: bảy policy (gồm H2O, SnapKV, StreamingLLM) sụp gần về 0 (F1 ≤ 0.064) nếu không bảo vệ biên prompt; giữ 10% cache ở mỗi biên phục hồi 69–90% chất lượng tham chiếu trên bảy mô hình LongBench (số theo abstract) |
| Đa ngôn ngữ | [KV-CoRE, arXiv 2602.05929](https://arxiv.org/abs/2602.05929); A Multilingual Audit of Numeric Retrieval Failures Under KV-Cache Eviction, NeurIPS 2026 (chưa xác minh, chỉ thấy trang [neurips.cc](https://neurips.cc/virtual/2026/173796)) | KV-CoRE đo khả năng nén low-rank trên 16 ngôn ngữ, thấy phụ thuộc kiến trúc, dữ liệu huấn luyện và độ phủ ngôn ngữ |
| Speculative decoding | [Leviathan et al., ICML 2023, arXiv 2211.17192](https://arxiv.org/abs/2211.17192); [Medusa, arXiv 2401.10774](https://arxiv.org/abs/2401.10774); [Lookahead decoding, arXiv 2402.02057](https://arxiv.org/abs/2402.02057) | Draft model riêng; nhiều decoding head gắn vào mô hình chính; sinh n-gram song song bằng Jacobi iteration, không cần draft model |
| Speculative decoding | [EAGLE, arXiv 2401.15077](https://arxiv.org/abs/2401.15077); [EAGLE-2, arXiv 2406.16858](https://arxiv.org/abs/2406.16858); [EAGLE-3, arXiv 2503.01840](https://arxiv.org/abs/2503.01840) | Draft ở mức feature; cây nháp động (dynamic draft tree); EAGLE-3 bỏ dự đoán feature, dùng training-time test và trộn feature nhiều layer |
| Speculative, đa ngôn ngữ | [Specialized multilingual drafters, arXiv 2406.16758](https://arxiv.org/abs/2406.16758); [The Disparate Impacts of Speculative Decoding, arXiv 2510.02128](https://arxiv.org/abs/2510.02128); [Speculative Decoding and the Curse of Multilinguality, EACL 2027, arXiv 2605.30580](https://arxiv.org/abs/2605.30580) | Acceptance rate thấp hơn ở ngôn ngữ ít tài nguyên. 2605.30580 thử 9 ngôn ngữ ít tài nguyên và 4 ngôn ngữ nhiều tài nguyên, thấy "bằng chứng vừa phải"; distillation draft tổng quát kém giữa các tác vụ; draft n-gram cho tăng tốc vừa phải. Lưu ý: bản v1 có tiêu đề "Speculative Decoding Across Languages", bản v3 đổi tiêu đề |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Protection Is (Nearly) All You Need (arXiv 2605.18053):** có harness thống nhất, nhiều mô hình nhỏ (3–7B), mã công khai theo abstract. Hợp để tái lập trên GPU tiêu dùng và mở rộng sang tiếng Việt (gap KV1).
2. **The Pitfalls of KV Cache Compression (ACL 2026):** đo tác hại ngoài độ chính xác (bỏ sót chỉ dẫn, rò system prompt), là nền cho gap KV2 và nối sang chủ đề prompt injection.
3. **Speculative Decoding and the Curse of Multilinguality (arXiv 2605.30580):** khung thí nghiệm rẻ (mô hình nhỏ, n-gram draft), dễ thêm tiếng Việt (gap KV3).

## Liên hệ với chủ đề khác
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): compaction ở mức văn bản và eviction ở mức KV cache là hai cách "quên" context. Gap H1 (giữ ràng buộc sau compaction) có bản tương ứng ở mức KV (KV2).
- [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md): nén KV có thể làm yếu thứ bậc chỉ dẫn (instruction hierarchy).
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tokenizer và độ dài chuỗi tiếng Việt ảnh hưởng chi phí KV và acceptance rate.
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): huấn luyện draft head (EAGLE, Medusa) cho tiếng Việt dùng kỹ thuật PEFT.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): output dài của reasoning model là nơi nén KV khi decode (R-KV) có ý nghĩa nhất.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) với venue ICLR 2027 Submission và ACL ARR 2026 October Submission (chỉ bài API trả về công khai), cộng arXiv API (bài nộp 2026-10-01 → 2026-12-23, đọc cả comment). Các bài dưới đây **chưa qua bình duyệt, kết quả và trạng thái có thể đổi**. Bài ẩn danh nên không ghi tác giả. Mọi số liệu lấy từ abstract. Trạng thái ICLR ghi theo trường `venue` trên OpenReview ("ICLR 2027 Conference Submission") ngày tra. Các truy vấn speculative decoding đa ngôn ngữ (xem gaps.md mục C) không ra bài nào đang review về ngôn ngữ ít tài nguyên.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Đa ngôn ngữ | [Equal Tokens, Unequal Losses: Fixed KV-Cache Budgets Penalize High-Fertility Languages](https://openreview.net/forum?id=57mHZnnuEe) | ARR Oct 2026 submission (công khai trên OpenReview) | 8 ngôn ngữ, 5 mô hình từ 3 họ, 5 phương pháp eviction, nén tài liệu trước khi biết câu hỏi. Ở ngân sách bằng nửa độ dài tài liệu tiếng Anh, ngôn ngữ khác tiếng Anh mất trung bình thêm 27.2 điểm phần trăm giá trị của đoạn chứa đáp án. Giữ cùng tỷ lệ tài liệu đưa khoảng cách trung bình về −0.7 điểm, khoảng cách tuyệt đối trung bình từ 27.4 còn 10.6. Abstract không liệt kê 8 ngôn ngữ |
| Agent, eviction | [Rethinking KV Cache Eviction for LLM Agents: Metrics, Granularity, and Restoration](https://openreview.net/forum?id=auT3fAnPyw) | ARR Oct 2026 submission (công khai trên OpenReview) | Peak memory bỏ sót "turn tax" (lượt gọi thêm để lấy lại context bị evict), nên đo goodput theo deadline. Evict theo token thay vì theo đoạn (reasoning, action, observation) làm giảm tới 7.8 điểm trên AppWorld Test-Challenge. Khôi phục đoạn đã evict không cần tính lại cứu tới 93% tác vụ bị mất |
| Agent, trôi quỹ đạo | [Racer: Recoverable KV Cache Management for Multi-Turn LLM Agents](https://openreview.net/forum?id=E2RMQFGdnQ) | ICLR 2027 submission, đang review | Gọi tên "compression-induced trajectory drift": quyết định sai do nén làm đổi môi trường và các lượt sau. Giữ tool definition liên quan ở KV đầy đủ, dùng bộ phát hiện rủi ro để khôi phục bằng chứng trước khi thực thi. Tăng trung bình 43.7% task success trên sáu backend nén, throughput 1.67× so với full context |
| Đánh giá | [Correct Now, Broken Later: Evaluating KV Cache Compression Beyond the Current Answer](https://openreview.net/forum?id=qtrn2xTM1F) | ARR Oct 2026 submission (công khai trên OpenReview) | Nén theo câu hỏi hiện tại ở mức giữ 70% trả lời đúng 40/40 câu hiện tại nhưng sai 21 câu hỏi sau mà full cache trả lời đúng (dữ liệu tổng hợp). Đề nghị báo cáo độ tin cậy ở lần đọc sau cùng với độ chính xác hiện tại |
| Đa lượt | [MEMENTO for Query-Agnostic KV Cache Eviction in Multi-Turn Inference](https://openreview.net/forum?id=lzzM23NcIO) | ICLR 2027 submission, đang review | Cùng tên chính với arXiv 2612.10360 đã có trong bản đồ (bản arXiv ghi "Compression" thay cho "Eviction" trong tiêu đề). Abstract OpenReview chỉ mô tả phương pháp "đọc lại" và phân tích hình học, không nêu số liệu |
| Eviction × quantization | [RDKV: Rate-Distortion Bit Allocation for Joint Eviction and Quantization of the KV Cache](https://openreview.net/forum?id=Pzd6dgwKKE) | ICLR 2027 submission, đang review | Xem eviction và quantization là hai đầu của cùng một phép phân bổ bit (từ full precision tới 0 bit) theo rate-distortion. Hơn baseline tốt nhất 9.1% trung bình trên LongBench, RULER, InfiniteBench; trên LongBench giữ 97.81% độ chính xác full cache với 2.48% cache |
| Đa lượt, cache tạm dừng | [Don't Drop Tokens, Dim Them: Bit Allocation for Multi-Turn KV-Cache Compression](https://openreview.net/forum?id=FThYK1pTZc) | ICLR 2027 submission, đang review | Cache của agent khi chờ tool: chọn token sụp trên SCBench, quantization sụp ở 2 bit. SOFT-BIT KV cho mỗi token một độ rộng bit. Giữ 92% độ chính xác full cache trên SCBench nhiều lượt ở mức nén 5.2×, so với 85% (TurboQuant) và 72% (chọn token tốt nhất) |
| Agent coding, quantized KV | [Fewer Bits, More Tokens: Rethinking KV Cache Quantization in Agentic Coding](https://openreview.net/forum?id=Y0Ww5DnHS4) | ICLR 2027 submission, đang review | KV bit thấp khuếch đại lặp hành động, dùng tool sai, debug thiếu. Khoảng 5% head nhạy nhất, tập trung ở vài layer. Trên SWE-bench Verified với Qwen3-Coder-30B-A3B-Instruct, nâng trung bình từ 3.0 lên 3.35 bit đưa tỷ lệ giải gần BF16 và giảm 12% KV dùng mỗi case so với 3 bit đồng đều |

Ngoài bảng (không ở diện đang review hoặc chỉ liên quan gián tiếp): [AuthorityKV, arXiv 2612.14376](https://arxiv.org/abs/2612.14376), comment arXiv ghi đã được nhận ở EACL 2027 Main, cho thấy nén KV đảo thứ bậc chỉ dẫn (2.055/7.200 quyết định bị đảo với ba compressor, ba mô hình) và luật bảo vệ span theo vai trò gỡ 91–100% số lần đảo; [RAVEL-KV, arXiv 2611.39925](https://arxiv.org/abs/2611.39925), comment ghi "Submitted to ISCAS 2027 for Review", 16.26% cặp request–cấu hình vượt ngưỡng mất chất lượng 0.10 trên LongBench với Mistral-7B.
