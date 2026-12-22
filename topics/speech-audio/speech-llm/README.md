---
title: "Chủ đề: Speech LLM và spoken dialogue"
type: topic
topic: speech-audio/speech-llm
status: active
owner:
date: 2026-12-23
---

# Speech LLM và spoken dialogue

- **Speech LLM (large audio-language model, LALM):** ghép một bộ mã hóa âm thanh (thường là encoder của Whisper) vào một LLM văn bản để LLM "nghe" được tiếng nói, âm thanh, nhạc. Ví dụ SALMONN, Qwen2-Audio. Mô hình *omni* như Qwen2.5-Omni nhận thêm ảnh, video và trả lời bằng cả văn bản lẫn tiếng nói.
- **Spoken dialogue full-duplex:** hệ hội thoại vừa nghe vừa nói cùng lúc, xử lý được chen ngang (interruption), tiếng đệm (backchannel, kiểu "ừ", "vâng") và nói chồng lên nhau. Khác với kiểu *half-duplex* (lần lượt từng lượt, qua chuỗi VAD → ASR → LLM → TTS). Moshi là mô hình mở đầu tiên kiểu này.
- **Audio tokenizer / neural codec:** biến tín hiệu âm thanh thành chuỗi token rời rạc để LLM sinh được. Có hai nhóm: *acoustic token* (giữ chi tiết để tái tạo âm thanh, như EnCodec, WavTokenizer) và *semantic token* (giữ nội dung ngôn ngữ). *Frame rate* (số khung mỗi giây) càng thấp thì chuỗi càng ngắn nhưng càng dễ mất thông tin. TTS dựa trên LLM (CosyVoice, VALL-E) sinh chính các token này.
- **Hallucination trong ASR:** mô hình nhận dạng tiếng nói (ASR, automatic speech recognition) sinh ra câu trôi chảy nhưng không có trong âm thanh, hay gặp khi có khoảng lặng, tiếng ồn, nhạc. WER (word error rate, tỉ lệ lỗi từ) không tách được lỗi kiểu này khỏi lỗi nghe nhầm. Với speech LLM, hallucination còn gồm bịa sự kiện âm thanh không có.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, và metadata cùng abstract lấy từ arXiv API cho từng ID). Chỉ đọc abstract, riêng DOWIS và LoASR-Bench có mở bản HTML để xem danh sách ngôn ngữ. Chưa đọc toàn văn bài nào. Tiếng Việt là ngôn ngữ có 6 thanh điệu và ít dữ liệu nói có nhãn, nên được để ý riêng.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng ASR | [Whisper, arXiv 2212.04356](https://arxiv.org/abs/2212.04356) (2022) | ASR huấn luyện trên 680.000 giờ dữ liệu đa ngôn ngữ, đa tác vụ, giám sát yếu. Zero-shot thường ngang mô hình giám sát đầy đủ. Encoder của nó được nhiều speech LLM dùng lại |
| Speech LLM hiểu | [SALMONN, arXiv 2310.13289](https://arxiv.org/abs/2310.13289) (2023); [Qwen2-Audio, arXiv 2407.10759](https://arxiv.org/abs/2407.10759) (2024) | Ghép encoder tiếng nói và âm thanh vào LLM văn bản. SALMONN báo các khả năng "nổi lên" chưa huấn luyện như dịch tiếng nói sang ngôn ngữ chưa học. Qwen2-Audio là bản kế tiếp của Qwen-Audio (arXiv 2311.07919) |
| Mô hình omni | [Qwen2.5-Omni, arXiv 2503.20215](https://arxiv.org/abs/2503.20215) (2025) | Kiến trúc Thinker-Talker: Thinker là LLM sinh văn bản, Talker sinh token âm thanh từ hidden state của Thinker, streaming. Tác giả nói làm theo chỉ dẫn bằng giọng nói ngang mức nhập văn bản trên MMLU, GSM8K |
| Full-duplex | [Moshi, arXiv 2410.00037](https://arxiv.org/abs/2410.00037) (2024) | Hội thoại speech-to-speech, mô hình hóa giọng người dùng và giọng mình thành hai luồng song song, bỏ khái niệm lượt nói. "Inner Monologue" sinh token văn bản căn thời gian trước token âm thanh. Độ trễ lý thuyết 160ms, thực tế 200ms |
| Đánh giá full-duplex | [Full-Duplex-Bench, arXiv 2503.04721](https://arxiv.org/abs/2503.04721) (ASRU 2025); [Full-Duplex-Bench-v3, arXiv 2604.04847](https://arxiv.org/abs/2604.04847) (2026) | Bản đầu đo ngắt quãng, backchannel, giành lượt, xử lý chen ngang. v3 dùng audio người thật có 5 loại nói vấp (disfluency) và tác vụ gọi API nhiều bước. GPT-Realtime dẫn Pass@1 (0.600); pipeline cascade có độ trễ cao nhất (10.12 s) |
| Tổng quan full-duplex | [Survey Full-Duplex Spoken Dialogue Systems, arXiv 2606.19453](https://arxiv.org/abs/2606.19453) (2026); [From Turn-Taking to Synchronous Dialogue, arXiv 2509.14515](https://arxiv.org/abs/2509.14515) (2025) | Bài 2026 cho rằng chữ "full-duplex" đang chỉ nhiều năng lực khác nhau, đề xuất phân cấp kiến trúc L0–L3 và máy trạng thái quyết định. Bài 2025 nêu thách thức: thiếu dữ liệu hội thoại đồng thời, đánh giá rời rạc |
| Tokenizer / codec | [SpeechTokenizer, arXiv 2308.16692](https://arxiv.org/abs/2308.16692) (ICLR 2024); [WavTokenizer, arXiv 2408.16532](https://arxiv.org/abs/2408.16532) (ICLR 2025); [Review discrete speech tokens, arXiv 2502.06490](https://arxiv.org/abs/2502.06490) (IEEE TPAMI) | Phân loại acoustic token và semantic token. Review nêu hướng tương lai: token tách rời thuộc tính (decoupled), frame rate thay đổi |
| Tokenizer và thanh điệu | [Impact of Frame Rates on Speech Tokenizer, arXiv 2505.17076](https://arxiv.org/abs/2505.17076) (2025) | So tiếng Quan Thoại và tiếng Anh: đổi frame rate ảnh hưởng khác nhau theo ngôn ngữ, liên quan mật độ âm vị và đặc trưng âm học riêng. Chỉ đánh giá qua ASR |
| Codec ngoài tiếng Anh | [Neural Audio Codecs for African Speech, arXiv 2610.00154](https://arxiv.org/abs/2610.00154) (IEEE SLT theo comment arXiv) | 7 codec mở trên 3 bộ tiếng nói châu Phi. F0-RMSE (sai số cao độ) và ViSQOL, STOI bám theo suy giảm ASR và speaker verification tốt hơn các chỉ số MOS dự đoán (NISQA, UTMOS) |
| Benchmark speech LLM | [AudioBench, arXiv 2406.16020](https://arxiv.org/abs/2406.16020) (2024); [VoiceBench, arXiv 2410.17196](https://arxiv.org/abs/2410.17196) (2024; kết quả tìm kiếm ghi đã ra TACL 2026, chưa kiểm tra trên trang arXiv) | AudioBench: 8 tác vụ, 26 bộ dữ liệu, không mô hình nào giỏi đều. VoiceBench: trợ lý giọng nói với biến thể người nói, môi trường, nội dung; có cả giọng thật và giọng tổng hợp |
| Benchmark đa ngôn ngữ | [DOWIS, arXiv 2603.09881](https://arxiv.org/abs/2603.09881) (2026); [LoASR-Bench, arXiv 2603.20042](https://arxiv.org/abs/2603.20042) (2026) | DOWIS: prompt nói và viết song song, 9 tác vụ, 11 ngôn ngữ châu Âu (bản HTML: không có tiếng Việt); kết quả tìm kiếm tóm tắt rằng prompt văn bản luôn tốt hơn prompt nói. LoASR-Bench: ASR của speech LLM trên 25 ngôn ngữ, 9 họ ngôn ngữ (bản HTML: không có tiếng Việt, có Quảng Đông và Quan Thoại) |
| Hallucination ASR | [Careless Whisper, arXiv 2402.08021](https://arxiv.org/abs/2402.08021) (2024); [Whisper hallucination do âm thanh không phải tiếng nói, arXiv 2501.11378](https://arxiv.org/abs/2501.11378) (ICASSP 2025); [Lost in Transcription, arXiv 2502.12414](https://arxiv.org/abs/2502.12414) (ACL 2025) | Khoảng 1% bản ghi của Whisper chứa cả câu bịa, 38% trong số đó có nội dung gây hại; hay xảy ra khi người nói có khoảng lặng dài. 2501.11378 lập "bag of hallucinations" để lọc hậu kỳ. 2502.12414 xét ảnh hưởng của distribution shift, cỡ mô hình, kiến trúc |
| Hallucination speech LLM | [HalluAudio, arXiv 2604.19300](https://arxiv.org/abs/2604.19300) (ACL 2026); [MISHAP-Bench, arXiv 2609.33893](https://arxiv.org/abs/2609.33893) (2026) | HalluAudio: hơn 5K cặp hỏi đáp người kiểm, phủ tiếng nói, âm thanh môi trường, nhạc. MISHAP: 12.000 cặp mở, tách hallucination "ngữ cảnh" (không có trong audio) với "kiến thức" (sai sự thật bên ngoài), chấm bằng groundedness judge |
| TTS dựa trên LLM | [CosyVoice 2, arXiv 2412.10117](https://arxiv.org/abs/2412.10117) (2024) | Token tiếng nói giám sát, dùng finite-scalar quantization; LLM sinh token, flow matching chunk-aware tái tạo âm thanh, streaming. Tác giả nói đạt độ tự nhiên ngang người |
| Tiếng Việt | [PhoWhisper, arXiv 2406.02555](https://arxiv.org/abs/2406.02555) (ICLR 2024 Tiny Papers); [Vietnamese ASR: A Revisit, arXiv 2603.14779](https://arxiv.org/abs/2603.14779) (EACL 2026 Findings); [VietPrism, arXiv 2609.30005](https://arxiv.org/abs/2609.30005) (2026, nộp ICASSP 2027) | PhoWhisper fine-tune Whisper cho tiếng Việt (kết quả tìm kiếm ghi 844 giờ, chưa đối chiếu abstract). Revisit gộp dữ liệu mở thành bộ 500 giờ chất lượng cao. VietPrism: 993,4 giờ, 1.262 người nói, 5 nhóm phương ngữ, gần một nửa thời lượng có chen tiếng Anh (code-switching), thêm hơn 3,1K giờ giọng giả |
| Tiếng Việt TTS và miền hẹp | [Zero-Shot TTS for Vietnamese, arXiv 2506.01322](https://arxiv.org/abs/2506.01322) (ACL 2025); [ViMedCSS, arXiv 2602.12911](https://arxiv.org/abs/2602.12911) (LREC 2026) | PhoAudiobook 941 giờ; thử VALL-E, VoiceCraft, XTTS-v2. Comment arXiv ghi "Main conference paper", còn kết quả tìm kiếm trỏ tới mã ACL Anthology `2025.acl-short.81`: hai nguồn mâu thuẫn, cần kiểm tra. ViMedCSS: 34 giờ, 16.576 câu tiếng Việt y khoa có thuật ngữ tiếng Anh |

Các bài thấy trong kết quả tìm kiếm nhưng không đưa vào bảng vì chưa mở trang abs: French full-duplex benchmark (arXiv 2609.10765), VietLyrics (arXiv 2510.22295, theo kết quả tìm kiếm báo Whisper hallucination dài ở đoạn nhạc không lời tiếng Việt), Calm-Whisper (arXiv 2505.12969), ViSQA (PLoS ONE 2026, không có trên arXiv). Không gặp bài bị rút.

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Frame rate và tokenizer, arXiv 2505.17076.** Bài ngắn, thí nghiệm rẻ, đã có so sánh ngôn ngữ thanh điệu với không thanh điệu. Mở rộng tự nhiên sang tiếng Việt và sang đo thanh điệu trực tiếp (SP1).
2. **Lost in Transcription, arXiv 2502.12414 (ACL 2025).** Khung đo hallucination ASR tách khỏi WER. Áp lại được cho Whisper, PhoWhisper và speech LLM trên tiếng Việt (SP2).
3. **VoiceBench, arXiv 2410.17196.** Dữ liệu và code công khai, khung biến thể người nói, môi trường, nội dung. Làm khuôn cho benchmark trợ lý giọng nói tiếng Việt có phương ngữ (SP3).

## Liên hệ với chủ đề khác
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): backbone LLM tiếng Việt cho speech LLM; tokenizer văn bản và contamination benchmark có bài toán tương tự ở phía âm thanh.
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md) và [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): hallucination ASR và LALM là phiên bản âm thanh; HalluAudio dùng kiểu thiết kế giống benchmark hallucination thị giác (câu hỏi có/không, prompt đối nghịch).
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): MISHAP-Bench và VoiceBench chấm câu trả lời mở bằng LLM judge.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): benchmark giọng nói hay dùng giọng TTS tổng hợp; VoiceBench có cả giọng thật và tổng hợp để so.
- [llm-watermarking-detection](../../llm-security-privacy/llm-watermarking-detection/README.md): VietPrism có hơn 3,1K giờ giọng giả cho phát hiện deepfake.
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): độ trễ là ràng buộc chính của full-duplex và TTS streaming.
