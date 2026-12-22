---
title: "Chủ đề: Đánh giá và mở rộng long context"
type: topic
topic: llm-evaluation/long-context
status: active
owner:
date: 2026-12-23
---

# Đánh giá và mở rộng long context

- **Long context:** khả năng của LLM nhận và dùng được đầu vào rất dài (128K đến hàng triệu token). Cần phân biệt *context window được quảng cáo* (độ dài mô hình nhận được) với *effective context length* (độ dài mà mô hình còn làm tác vụ tốt).
- **Mở rộng context bằng RoPE scaling:** RoPE (Rotary Position Embedding, mã hóa vị trí bằng phép quay) không tổng quát được ra ngoài độ dài lúc huấn luyện. Các phương pháp như *positional interpolation*, YaRN, LongRoPE co giãn tần số RoPE rồi fine-tune ngắn để mô hình chạy được ở độ dài mới.
- **Benchmark long context:** từ *needle-in-a-haystack* (NIAH: giấu một câu "kim" trong văn bản dài "đống rơm" rồi hỏi lại) sang các benchmark tổng hợp khó hơn (RULER, NoLiMa, Michelangelo, BABILong) và benchmark tác vụ thật (HELMET, LongBench v2, LongBench Pro).
- **Các hiện tượng suy giảm:** *lost-in-the-middle* (thông tin ở giữa context bị dùng kém hơn ở đầu hoặc cuối) và *context rot* (chất lượng giảm dần khi đầu vào dài ra, kể cả với tác vụ đơn giản). Câu hỏi thực tế liên quan: khi nào nhét cả tài liệu vào context (LC) và khi nào dùng RAG (retrieval-augmented generation, truy xuất đoạn liên quan rồi mới sinh).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API và trang arXiv abs), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào. Riêng ONERULER có mở bản HTML để kiểm tra danh sách ngôn ngữ. Venue lấy từ trường comment của arXiv, trừ chỗ ghi "theo kết quả tìm kiếm". Phạm vi tách khỏi [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md) (nén KV cache khi phục vụ long context) và [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md) (compaction trong agent).

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng, vị trí | [Lost in the Middle, arXiv 2307.03172](https://arxiv.org/abs/2307.03172) (TACL) | Multi-document QA và key-value retrieval. Kết quả thường tốt nhất khi thông tin ở đầu hoặc cuối, giảm rõ khi ở giữa, kể cả với mô hình long-context |
| RoPE scaling | [YaRN, arXiv 2309.00071](https://arxiv.org/abs/2309.00071) (ICLR 2024 theo trang iclr.cc trong kết quả tìm kiếm; trang arXiv không ghi venue) | Mở rộng context cho LLaMA, cần ít hơn 10 lần token và 2.5 lần bước huấn luyện so với phương pháp trước. Ngoại suy được quá độ dài của dữ liệu fine-tune |
| RoPE scaling | [LongRoPE, arXiv 2402.13753](https://arxiv.org/abs/2402.13753) (2024; trang arXiv không ghi venue) | Tìm kiếm hệ số nội suy không đồng đều theo chiều RoPE, mở rộng tiến dần lên 2048K token với tối đa 1K bước fine-tune ở độ dài 256K, thử trên LLaMA2 và Mistral |
| RoPE scaling | [LongRoPE2, arXiv 2502.20082](https://arxiv.org/abs/2502.20082) (ICML 2025 theo trang Microsoft Research và icml.cc, kết quả tìm kiếm) | Giả thuyết: các chiều RoPE cao huấn luyện chưa đủ. Rescale bằng evolutionary search theo "needle-driven" perplexity, cộng mixed context window training. LLaMA3-8B đạt effective context 128K, giữ trên 98.5% hiệu năng context ngắn với 10B token |
| Benchmark tổng hợp | [RULER, arXiv 2404.06654](https://arxiv.org/abs/2404.06654) (COLM 2024) | 13 tác vụ (NIAH nhiều biến thể, multi-hop tracing, aggregation), 17 mô hình. Mô hình gần như hoàn hảo ở NIAH thường nhưng giảm mạnh khi dài ra. Chỉ khoảng một nửa giữ được kết quả tốt ở 32K dù đều quảng cáo từ 32K trở lên |
| Benchmark tổng hợp | [NoLiMa, arXiv 2502.05167](https://arxiv.org/abs/2502.05167) (ICML 2025) | Kim và câu hỏi gần như không trùng từ, phải suy ra liên kết ngầm. 13 mô hình quảng cáo từ 128K. Ở 32K, 11 mô hình xuống dưới 50% mức của chính nó ở context ngắn. GPT-4o từ 99.3% xuống 69.7% |
| Benchmark tổng hợp | [Michelangelo, arXiv 2409.12640](https://arxiv.org/abs/2409.12640) (2024; trang arXiv không ghi venue) | Khung Latent Structure Queries: mô hình phải "đẽo bỏ" thông tin thừa để lộ ra cấu trúc ẩn. Ba bài đánh giá chẩn đoán trên code và ngôn ngữ tự nhiên, khó bị rò rỉ dữ liệu |
| Benchmark tổng hợp | [BABILong, arXiv 2406.10149](https://arxiv.org/abs/2406.10149) (NeurIPS 2024 Datasets and Benchmarks) | 20 tác vụ suy luận rải trong văn bản dài, có split tới 10M token. Mô hình phổ biến chỉ dùng hiệu quả 10–20% context. RAG đạt khoảng 60% ở QA một sự kiện, không phụ thuộc độ dài |
| Benchmark tác vụ thật | [HELMET, arXiv 2410.02694](https://arxiv.org/abs/2410.02694) (ICLR 2025) | 7 nhóm tác vụ hướng ứng dụng, độ dài kiểm soát tới 128K, 59 mô hình. NIAH không dự đoán tốt hiệu năng tác vụ thật. Các nhóm tác vụ tương quan thấp với nhau |
| Benchmark tác vụ thật | [LongBench v2, arXiv 2412.15204](https://arxiv.org/abs/2412.15204) (ACL 2025, theo ACL Anthology 2025.acl-long.183) | 503 câu trắc nghiệm, context 8K đến 2M từ, 6 nhóm tác vụ. Chuyên gia đạt 53.7% trong 15 phút. Mô hình tốt nhất trả lời trực tiếp đạt 50.1%, o1-preview đạt 57.7% |
| Benchmark tác vụ thật | [LongBench Pro, arXiv 2601.02872](https://arxiv.org/abs/2601.02872) (2026) | 1.500 mẫu tự nhiên tiếng Anh và tiếng Trung, 8K–256K token, 11 tác vụ chính. 46 mô hình. Tối ưu long-context đóng góp nhiều hơn tăng số tham số; effective context thường ngắn hơn mức quảng cáo |
| Context rot | [Context Rot, Chroma Technical Report](https://www.trychroma.com/research/context-rot) (14/7/2025, không có bản arXiv) | 18 mô hình. Câu hỏi càng ít giống kim thì càng giảm nhanh theo độ dài. Distractor (đoạn gây nhiễu) làm giảm không đồng đều. Haystack bị xáo trộn câu lại cho kết quả tốt hơn haystack mạch lạc. LongMemEval: prompt tập trung khoảng 300 token tốt hơn rõ so với toàn bộ khoảng 113K token |
| Context rot | [Context Length Alone Hurts LLM Performance Despite Perfect Retrieval, arXiv 2510.05381](https://arxiv.org/abs/2510.05381) (Findings EMNLP 2025) | 5 mô hình, toán, QA, code. Dù truy xuất đúng hết bằng chứng, hiệu năng vẫn giảm 13.9%–85% khi đầu vào dài ra, kể cả khi thay token thừa bằng khoảng trắng hoặc mask hẳn. Cách giảm: cho mô hình đọc lại (recite) bằng chứng trước khi giải, GPT-4o tăng tới 4% trên RULER |
| Context rot, reasoning | [Reasoning Shift, arXiv 2604.01161](https://arxiv.org/abs/2604.01161) (COLM 2026 Workshop on Efficient Reasoning) | Khi bài toán nằm trong context dài không liên quan, trong hội thoại nhiều lượt, hoặc là subtask của bài lớn, reasoning model sinh trace ngắn hơn tới 74%, kèm ít tự kiểm tra hơn |
| Huấn luyện reasoning dài | [QwenLong-L1, arXiv 2505.17667](https://arxiv.org/abs/2505.17667) (2025, technical report) | RL cho long-context reasoning. Bảy benchmark QA tài liệu dài. Bản 32B được báo vượt o3-mini và Qwen3-235B-A22B, ngang Claude-3.7-Sonnet-Thinking |
| LC vs RAG | [Retrieval meets Long Context LLMs, arXiv 2310.03025](https://arxiv.org/abs/2310.03025) (ICLR 2024) | Mô hình 4K có retrieval ngang mô hình 16K mở rộng bằng positional interpolation, tốn ít tính toán hơn. Retrieval vẫn giúp ở mọi kích thước context |
| LC vs RAG | [Long-Context LLMs Meet RAG, arXiv 2410.05983](https://arxiv.org/abs/2410.05983) (2024; trang arXiv không ghi venue) | Tăng số passage truy xuất thì chất lượng tăng rồi giảm, do "hard negative" (đoạn trông liên quan nhưng sai). Đề xuất sắp xếp lại passage và fine-tune cho RAG |
| LC vs RAG | [LaRA, arXiv 2502.09977](https://arxiv.org/abs/2502.09977) (ICML 2025, theo PMLR v267 và icml.cc) | 2.326 mẫu, 4 loại QA, 3 loại văn bản dài tự nhiên, 11 mô hình. Không có lựa chọn thắng tuyệt đối. Tùy cỡ mô hình, độ dài, loại tác vụ, đặc điểm chunk |
| Đa ngôn ngữ | [ONERULER, arXiv 2503.01996](https://arxiv.org/abs/2503.01996) (COLM 2025 theo kết quả tìm kiếm) | Chuyển RULER sang 26 ngôn ngữ, có tiếng Việt (theo bản HTML). Khoảng cách giữa ngôn ngữ nhiều và ít tài nguyên tăng khi đi từ 8K lên 128K. Tiếng Anh chỉ xếp thứ 6. Đổi ngôn ngữ chỉ dẫn làm kết quả dao động tới 20% |
| Đa ngôn ngữ | [mLongRR, arXiv 2409.18006](https://arxiv.org/abs/2409.18006) (MRL 2024) | Anh, Việt, Indonesia, Swahili, Somali. Với một câu đích, mô hình tốt nhất đạt khoảng 96% tiếng Anh, khoảng 36% tiếng Somali. Với ba câu đích còn khoảng 40% tiếng Anh, 0% Somali. Abstract không nêu số tiếng Việt |

Ghi chú về tiếng Việt: hai lần search 2026-12-23 ("Vietnamese long-context LLM benchmark long document question answering", "Vietnamese long context evaluation needle haystack 128K") không ra benchmark long-context riêng cho tiếng Việt. Gần nhất là ONERULER và mLongRR (đa ngôn ngữ, có tiếng Việt), và VAI-1.3 ([arXiv 2612.05507](https://arxiv.org/abs/2612.05507), 2026) có giai đoạn SFT-128K cho mô hình tiếng Việt nhưng abstract chỉ báo VMLU và Vi-Safety, không báo điểm long-context.

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **ONERULER, arXiv 2503.01996 (COLM 2025).** Có code và dữ liệu, đã có tiếng Việt. Điểm xuất phát cho benchmark tiếng Việt (LC1). Cần đọc toàn văn để lấy số tiếng Việt ở Figure 3 và cách đo theo token của từng tokenizer.
2. **Context Length Alone Hurts, arXiv 2510.05381 (Findings EMNLP 2025).** Thiết kế thí nghiệm gọn (thay bằng khoảng trắng, mask), chạy được trên mô hình mở. Nền cho LC2.
3. **NoLiMa, arXiv 2502.05167 (ICML 2025).** Cách dựng kim không trùng từ có thể làm lại cho tiếng Việt, nơi trùng từ bề mặt dễ xảy ra hơn do âm tiết ngắn và lặp nhiều.

## Liên hệ với chủ đề khác
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): nén KV cache là chi phí phục vụ của long context. Gap KV1 ở đó đo suy giảm khi nén trên tiếng Việt; benchmark của LC1 dùng lại được cho KV1.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): compaction là cách agent tránh context rot. Kết quả LC2 cho biết nên nén ở độ dài nào.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): nhánh LC vs RAG. Nhét cả tài liệu vào context đổi rủi ro rò rỉ so với RAG.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): tokenizer tiếng Việt (VN2) quyết định số từ vừa vào một context window. VAI-1.3 có giai đoạn SFT-128K.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): QwenLong-L1 dùng RL cho long-context reasoning; Reasoning Shift cho thấy context dài làm ngắn suy luận.
- [document-understanding](../../multimodal-lvlm/document-understanding/README.md): tài liệu dài nhiều trang là đầu vào long-context đa phương thức.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): HELMET và LongBench Pro dùng chấm bằng mô hình cho tác vụ sinh dài.
- [deep-research-agents](../../information-retrieval/deep-research-agents/README.md) (đang viết song song): agent tìm kiếm nhiều bước tích lũy context rất dài.
- [ssm-linear-attention](../../llm-architecture/ssm-linear-attention/README.md) (đang viết song song): kiến trúc thay attention để xử lý chuỗi dài.
