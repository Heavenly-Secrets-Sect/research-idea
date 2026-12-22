---
title: Gap của speech LLM và spoken dialogue
type: gap-analysis
topic: speech-audio/speech-llm
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: speech LLM và spoken dialogue

**Phạm vi đã tra (2026-12-23):** 10 lần web search: speech LLM tiếng Việt và benchmark; hallucination của LALM; benchmark và survey full-duplex 2026; TTS zero-shot tiếng Việt; hallucination ASR ở ngôn ngữ ít tài nguyên; codec và thanh điệu; token rời rạc và thanh điệu tiếng Việt; VoiceBench đa ngôn ngữ; hallucination của Whisper/PhoWhisper tiếng Việt; benchmark hội thoại giọng nói tiếng Việt có phương ngữ. Kiểm tra metadata và abstract của mọi ID trong README qua arXiv API. Mở bản HTML của DOWIS (2603.09881) và LoASR-Bench (2603.20042) để xem danh sách ngôn ngữ. Chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Ghép encoder âm thanh vào LLM để hiểu tiếng nói, âm thanh, nhạc | Đã lấp | SALMONN 2310.13289, Qwen2-Audio 2407.10759, Qwen2.5-Omni 2503.20215 |
| Hội thoại full-duplex end-to-end có độ trễ thấp | Đã có mô hình mở | Moshi 2410.00037 |
| Đo turn-taking, chen ngang, gọi tool khi full-duplex | Đã có (tiếng Anh) | Full-Duplex-Bench 2503.04721, v3 2604.04847 |
| Whisper bịa câu khi có khoảng lặng hoặc âm thanh không phải tiếng nói | Đã lấp (tiếng Anh) | 2402.08021, 2501.11378, 2502.12414 |
| Benchmark hallucination cho LALM | Đã có | HalluAudio 2604.19300, MISHAP-Bench 2609.33893 |
| Speech LLM trên ASR ngôn ngữ ít tài nguyên | Lấp một phần, không có tiếng Việt | LoASR-Bench 2603.20042 (25 ngôn ngữ) |
| Prompt nói so với prompt viết, đa ngôn ngữ | Lấp một phần, không có tiếng Việt | DOWIS 2603.09881 (11 ngôn ngữ châu Âu) |
| Frame rate của tokenizer ảnh hưởng ngôn ngữ thanh điệu | Lấp một phần (Quan Thoại, chỉ đo qua ASR) | 2505.17076 |
| Dữ liệu ASR và TTS tiếng Việt | Đã có nhiều bộ | PhoWhisper 2406.02555, 2603.14779 (500 giờ), VietPrism 2609.30005 (993,4 giờ), PhoAudiobook 2506.01322 (941 giờ), ViMedCSS 2602.12911 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **SP1** | **Codec và tokenizer có giữ được thanh điệu tiếng Việt không.** Mã hóa rồi tái tạo tiếng Việt qua các codec mở (EnCodec, DAC, WavTokenizer, Mimi của Moshi, token của CosyVoice 2) ở nhiều frame rate. Đo tỉ lệ lỗi thanh điệu bằng bộ phân loại thanh hoặc ASR, kèm F0-RMSE, tách lỗi thanh khỏi lỗi âm vị | 2505.17076 chỉ làm Quan Thoại và chỉ đo qua ASR. 2610.00154 dùng F0-RMSE cho tiếng châu Phi, không đo thanh điệu riêng. Review 2502.06490 không nhắc ngôn ngữ thanh điệu trong abstract. Chưa thấy đo thanh điệu tiếng Việt sau codec trong các nguồn đã tra (search 2026-12-23: "tonal languages speech codec tokenizer tone preservation", "Vietnamese tone discrete speech tokens codec") | chưa viết |
| **SP2** | **Hallucination ASR và speech LLM trên tiếng Việt.** Đo Whisper, PhoWhisper, Qwen2-Audio, Qwen2.5-Omni trên khoảng lặng, tiếng ồn, nhạc không lời, giọng phương ngữ (VietPrism có 5 nhóm), và code-switching. Dựng "bag of hallucinations" tiếng Việt và chỉ số hallucination tách khỏi WER | 2402.08021, 2501.11378, 2502.12414 làm chủ yếu trên tiếng Anh. LoASR-Bench không có tiếng Việt. Theo kết quả tìm kiếm, VietLyrics (2510.22295, chưa mở trang abs) báo hallucination dài ở đoạn nhạc không lời, nhưng đó là phiên âm lời bài hát. Chưa thấy benchmark hallucination ASR tiếng Việt trên khoảng lặng và tiếng ồn (search 2026-12-23: "Vietnamese Whisper hallucination silence noise PhoWhisper", "speech LLM hallucination ASR Whisper low-resource language benchmark 2026") | chưa viết |
| **SP3** | **Benchmark trợ lý giọng nói tiếng Việt có phương ngữ.** Dựng bản tiếng Việt theo khuôn VoiceBench: chỉ dẫn nói bằng giọng thật Bắc, Trung, Nam và giọng TTS, đo khoảng cách giữa nhập văn bản và nhập giọng nói của các mô hình omni mở 7–32B | VoiceBench không đa ngôn ngữ (theo bảng so sánh trong VocalBench, kết quả tìm kiếm). DOWIS có 11 ngôn ngữ, không có tiếng Việt. ViSQA (PLoS ONE 2026, theo kết quả tìm kiếm) là hỏi đáp nói, không phải trợ lý giọng nói, và không thấy phủ phương ngữ. Chưa thấy benchmark này trong các nguồn đã tra (search 2026-12-23: "Vietnamese spoken dialogue voice assistant benchmark speech-to-speech dialect", "multilingual VoiceBench spoken instruction following") | chưa viết |
| **SP4** | **Lỗi thanh điệu của TTS dựa trên LLM cho tiếng Việt, và sửa bằng preference optimization.** Đo tỉ lệ sai thanh khi fine-tune CosyVoice 2 hoặc F5-TTS trên PhoAudiobook. Dùng bộ phân loại thanh làm reward cho DPO, so với chỉ số chung (WER, speaker similarity, MOS dự đoán) | 2506.01322 so VALL-E, VoiceCraft, XTTS-v2 bằng "nhiều chỉ số" chung theo abstract, không nhắc thanh điệu. Chưa thấy chỉ số lỗi thanh điệu riêng hay reward theo thanh cho TTS tiếng Việt trong các nguồn đã tra (search 2026-12-23: "Vietnamese text-to-speech LLM-based tonal zero-shot") | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| SP1 Thanh điệu sau codec | Cao | Thấp: chỉ encode/decode bằng codec mở và chạy bộ phân loại thanh, một GPU là đủ | **Làm trước**. Bộ đo thanh điệu dùng lại cho SP4 |
| SP2 Hallucination ASR tiếng Việt | Trung bình–cao | Thấp: inference là chính, cần gán nhãn tay vài trăm mẫu để kiểm | **Hướng chính** cùng SP1. Có giá trị thực tế cho y tế (ViMedCSS) và tổng đài |
| SP3 Benchmark trợ lý giọng nói có phương ngữ | Cao | Trung bình: chi phí ở thu âm giọng thật ba miền | Làm sau khi có SP2, dùng lại dữ liệu phương ngữ của VietPrism nếu giấy phép cho phép |
| SP4 Lỗi thanh của TTS và DPO | Trung bình | Trung bình: fine-tune TTS 0,5–1B và DPO, vài GPU | Phụ thuộc SP1 có bộ đo thanh tin cậy |
