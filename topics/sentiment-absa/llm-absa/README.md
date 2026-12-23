---
title: "Chủ đề: Phân tích cảm xúc theo khía cạnh (ABSA) với LLM"
type: topic
topic: sentiment-absa/llm-absa
status: active
owner:
date: 2026-12-22
---

# Phân tích cảm xúc theo khía cạnh với LLM

**Aspect-based sentiment analysis (ABSA)** là phân tích cảm xúc ở mức từng khía cạnh: trong câu "pin tốt nhưng camera mờ", khía cạnh *pin* tích cực, *camera* tiêu cực. Các tác vụ con đi từ đơn giản đến có cấu trúc: phát hiện aspect term (**ATE**), phân loại cảm xúc cho aspect (**ATSC**), bộ ba aspect–category–polarity (**TASD**, target aspect sentiment detection), và bộ bốn aspect–category–opinion–polarity (**ASQP**, aspect sentiment quad prediction; biến thể có aspect hay opinion ẩn gọi là **ACOS**). **Structured sentiment** nói chung là các bài toán đầu ra có cấu trúc như vậy. Trong kỷ nguyên LLM, các hướng chính là đánh giá LLM với prompting và **in-context learning (ICL**, cho ví dụ ngay trong prompt), **instruction tuning** (tinh chỉnh trên tập lệnh), **data augmentation** và dùng LLM làm người gán nhãn, cùng ABSA đa ngôn ngữ.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22 (web search và mở trang arXiv hoặc ACL Anthology), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Đánh giá LLM | [Zhang et al., "Sentiment Analysis in the Era of Large Language Models: A Reality Check", Findings NAACL 2024, arXiv 2305.15005](https://arxiv.org/abs/2305.15005) | 13 tác vụ, 26 dataset. LLM ổn ở tác vụ đơn giản, thua mô hình nhỏ đã tinh chỉnh ở tác vụ cần thông tin cảm xúc có cấu trúc |
| Đánh giá LLM | [Zhou et al., "A Comprehensive Evaluation of Large Language Models on Aspect-Based Sentiment Analysis", arXiv 2412.02279](https://arxiv.org/abs/2412.02279) | 13 dataset, 8 tác vụ con ABSA, 6 LLM. LLM tinh chỉnh multi-task đạt SOTA mới; ICL với chiến lược chọn ví dụ cạnh tranh được ở một số tác vụ con |
| Đánh giá LLM | [Hellwig et al., "Do we still need Human Annotators?", XLLM workshop @ ACL 2025](https://aclanthology.org/2025.xllm-1.15/) | ASQP zero/few-shot trên 5 dataset. Rest16 20-shot: LLM 51.54 F1, MVP (mô hình tinh chỉnh tốt nhất) 60.39. TASD Rest16 30-shot: 68.93 so với 72.76 |
| Instruction tuning | [Scaria et al., InstructABSA, arXiv 2302.08624](https://arxiv.org/abs/2302.08624) | Tinh chỉnh Tk-Instruct với định nghĩa tác vụ và ví dụ. **Số khác nhau giữa các phiên bản:** bản mới ghi hơn SOTA 5.69 điểm (Rest14 ATE), 9.59 (Rest15 ATSC), 3.37 (Lapt14 Joint); bản v1 ghi 7.31 (restaurant ATE) và 8.63 (laptop Joint) |
| Instruction tuning | [Zhang et al., ITSCL, Findings EMNLP 2024](https://aclanthology.org/2024.findings-emnlp.453) | Instruction tuning kết hợp supervised contrastive learning cho ASQP có aspect và opinion ẩn. Chỉ đọc snippet |
| Instruction tuning | [Chen et al., S²IT, Findings NAACL 2025](https://aclanthology.org/2025.findings-naacl.379/) | Đưa cây phụ thuộc cú pháp (dependency tree) vào instruction tuning theo từng bước cho ASQP. Trang Anthology không hiện abstract; ý chính lấy từ snippet. Có bản arXiv 2604.23296 |
| Độ bền | [Liu et al., Adaptive Bi-SADA, Findings EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.684/) | LLM làm ASQP tốt một phần nhờ mẹo vị trí bề mặt; giảm mạnh dưới yếu tố gây nhiễu logic và biến đổi cú pháp ("Fragile Giants"). Đề xuất augmentation theo độ dài câu, báo SOTA trên ASQP và ACOS |
| Augmentation, LLM gán nhãn | [Hellwig et al., LLM-as-an-Annotator (LA-ABSA), LREC 2026, arXiv 2603.01778](https://arxiv.org/abs/2603.01778) | Gemma-3-27B gán nhãn dữ liệu chưa nhãn, rồi huấn luyện mô hình dưới 1B tham số cho TASD và ASQP trên 5 dataset |
| Đa ngôn ngữ | [Wu et al., "Evaluating Zero-Shot Multilingual ABSA with LLMs", arXiv 2412.12564](https://arxiv.org/abs/2412.12564) | 9 LLM, 5 chiến lược prompt (zero-shot, CoT, self-improvement, self-debate, self-consistency). LLM thua mô hình tinh chỉnh; prompt đơn giản thường thắng, nhất là ở ngôn ngữ nhiều tài nguyên. Theo trang arXiv, được nhận ở International Journal of Machine Learning and Cybernetics |
| Đa ngôn ngữ | [Survey cross-lingual ABSA, arXiv 2508.09516](https://arxiv.org/abs/2508.09516) (chưa xác minh) | Theo snippet: ứng dụng LLM cho cross-lingual ABSA mới dừng ở vài nghiên cứu thăm dò. Nơi đăng (Information Fusion) chỉ thấy trong snippet |
| Dataset tiếng Việt | [Phan et al., UIT-ViSFD (bài SA2SL), arXiv 2105.15079](https://arxiv.org/abs/2105.15079) | 11,122 bình luận điện thoại từ một sàn TMĐT Việt Nam, hai tác vụ: aspect detection và sentiment. Bi-LSTM: 84.48% F1 (aspect), 63.06% F1 (sentiment) |
| Dataset tiếng Việt | [UIT-ViSD4SA, arXiv 2110.07833](https://arxiv.org/abs/2110.07833) | Cùng 11,122 bình luận, thêm 35,396 span được gán nhãn cho bài toán span detection |
| Dataset tiếng Việt | [VLSP 2018 ABSA, Journal of Computer Science and Cybernetics 34(4)](https://github.com/ds4v/absa-vlsp-2018) (chưa xác minh, link là repo mô tả, chưa mở trang bài gốc) | Hai miền nhà hàng và khách sạn, aspect là cặp entity#attribute (khách sạn 34 cặp, nhà hàng 12), polarity ba lớp. Theo snippet một bài sau của nhóm UIT, dữ liệu không có nhãn opinion target |
| LLM và tiếng Việt | [Luu & Thin, benchmark implicit sentiment tiếng Việt (ViISA), INLG 2025](https://aclanthology.org/2025.inlg-main.14) (chưa xác minh); [EduPulse, EACL 2026 Industry](https://aclanthology.org/2026.eacl-industry.25.pdf) (chưa xác minh) | Theo snippet: benchmark đầu tiên cho cảm xúc ẩn tiếng Việt để đánh giá LLM; hệ thống opinion mining bằng LLM cho phản hồi sinh viên, có sentiment theo category |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **LA-ABSA (arXiv 2603.01778, LREC 2026).** Quy trình LLM mở 27B gán nhãn rồi chưng cất xuống mô hình dưới 1B: vừa sức nhóm, có code, chuyển thẳng sang tiếng Việt được (AB1, AB3).
2. **Adaptive Bi-SADA (Findings EMNLP 2026).** Có giao thức tấn công chẩn đoán cho ASQP; đọc kỹ để dựng phiên bản tiếng Việt (AB2).
3. **Zhou et al. (arXiv 2412.02279).** Thiết lập đánh giá thống nhất nhiều tác vụ con, dùng làm khung baseline.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra: OpenReview API (`/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission`, 25 kết quả đầu mỗi truy vấn) và arXiv API (bài nộp 2026-09-01 → 2026-12-23, có đọc trường comment). Truy vấn đánh số ở mục C của [gaps.md](gaps.md). Chỉ đọc abstract. Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract. Truy vấn ICLR 2027 về ABSA chủ yếu ra multimodal sentiment analysis; không thấy submission ICLR 2027 nào về ASQP văn bản.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Bất đồng nhãn người trong ABSA | [Human Disagreement in Aspect-Based Sentiment Analysis](https://openreview.net/forum?id=d5k23e5Swp) | ARR Oct 2026 submission (công khai trên OpenReview) | DisABSA: 1,800 cặp review nhà hàng tiếng Trung–aspect, mỗi cặp 10 người gán (có nhắc aspect không, polarity, bằng chứng, lý do). Người bất đồng về aspect mention ở 54.78% cặp và về polarity ở 67.01% cặp được ít nhất hai người coi là có nhắc. Bất đồng càng cao thì LLM càng kém so với nhãn vàng đơn; phân phối do LLM tự nói ra (verbalised) gần phân phối người hơn phân phối lấy mẫu |
| Teencode tiếng Việt | [ViTeenNorm: A Vietnamese Teencode Normalization Corpus with Sentence and Lexical-Span Annotations](https://openreview.net/forum?id=1BSXku8G6n) | ARR Oct 2026 submission (công khai trên OpenReview) | 11,130 cặp bình luận Threads song song (teencode và chuẩn), 32,657 mục span từ vựng; pipeline hai LLM chuẩn hóa, lọc edit distance, người kiểm lại. Sailor2-1B LoRA tốt nhất về ERR; BARTpho tốt nhất F1 mức từ. Chuẩn hóa input tăng macro-F1 ở 14/15 cấu hình mô hình–dataset trên ba tác vụ phân loại tiếng Việt (bình luận mạng, review TMĐT), nhưng 10/45 lần chạy thấp hơn văn bản gốc |
| LLM gán nhãn có giải thích | [xLiMe-MELT: Auditable Sentiment Analysis with Systemic Functional Linguistics and Appraisal-Guided LLM Annotation for Italian Social Media](https://openreview.net/forum?id=FF8V6NfxQ3) | ARR Oct 2026 submission (công khai trên OpenReview) | 8,601 bài X/Twitter tiếng Ý, 4 lớp nhãn (người, XLM-T, hai lớp gpt-oss-120b). Lớp có prompt theo lý thuyết Appraisal trích cue nguyên văn ở 96.3% bài, lặp lại ổn định (κ = 0.84–0.90), và gán polarity cho 77.2% bài người gán neutral (so với 63.7% prompt thường, 60.3% XLM-T) |
| Nhãn từ nhiều LLM nhiễu | [Chorus: Learning Reliable Supervision from Noisy LLM Annotators](https://openreview.net/forum?id=1iqj05FMjO) | ICLR 2027 submission, đang review | Vòng lặp kín: ước lượng nhãn ẩn và độ tin của từng LLM annotator theo kiểu Bayes, dùng dự đoán của mô hình tác vụ làm prior, rồi chuyển chênh lệch thành phản hồi cho lượt gán nhãn tiếp |
| Nhãn bạc cùng họ mô hình | [The Same-Family Halo](https://openreview.net/forum?id=7a5Il6NjMv) | ICLR 2027 submission, đang review | Đồng thuận với nhãn của mô hình cùng họ cao hơn với nguồn khác họ 3.7–3.9 điểm phần trăm (76,000 mẫu nhãn bạc, 924 mẫu nhãn người); đề xuất gán ngẫu nhiên cặp mô hình–prompt cho mỗi mẫu |
| Reward cho sentiment | [Intensity-R1: What Reward Do the Metrics Imply in Multimodal Sentiment Analysis?](https://openreview.net/forum?id=IQGEQhKtSq) | ARR Oct 2026 submission (công khai trên OpenReview) | Reward khoảng cách làm mô hình né về 0 khi không chắc; suy ra reward DPI (khoảng cách, sai dấu, sai mức) từ chính các metric MAE, Acc-2, Acc-7. Bỏ bất kỳ thành phần nào cũng hại mọi metric. Intensity-R1 3B đạt SOTA mọi metric trên CMU-MOSI. Multimodal, không phải ASQP |
| Encoder tiếng Việt gọn | [GoiBERT, arXiv 2610.30067](https://arxiv.org/abs/2610.30067) | arXiv 2026-10 (bản v3), chưa thấy venue | Hai encoder tiếng Việt 26M và 49M chạy trên văn bản thô; distill theo tác vụ bằng soft label lấy out-of-fold (thầy không gán nhãn cho mẫu nó đã học). 8 benchmark gồm phân loại, ABSA, NLI, NER. GoiBERT-base giữ 99% hiệu năng BamiBERT với 1/4 kích thước; nén gần như không mất ở sentiment, tốn kém ở NLI và NER |
| Biểu diễn ngôn ngữ và sentiment | [Factored or Entangled? Language and Sentiment in Multilingual LLMs](https://openreview.net/forum?id=CSIEywVc0k) | ARR Oct 2026 submission (công khai trên OpenReview) | Không gian con ngôn ngữ và sentiment tách biệt nhưng thường không trực giao, thay đổi theo cặp ngôn ngữ và tầng; can thiệp sentiment phản ứng khác nhau trên review tiếng Swahili |

## Liên hệ với chủ đề khác
- [information-extraction/llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): ASQP là IE có cấu trúc; chung kỹ thuật sinh cấu trúc và LLM-as-annotator.
- [low-resource-nlp/vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): ABSA tiếng Việt với LLM mở.
- [data-centric-ai/synthetic-data](../../data-centric-ai/synthetic-data/README.md): augmentation và nhãn do LLM sinh.
- [llm-evaluation/llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): LLM làm người gán nhãn và chấm điểm, cùng các thiên kiến của nó.
- [efficient-training/peft-model-merging](../../efficient-training/peft-model-merging/README.md): LoRA cho instruction tuning ABSA trên GPU hạn chế.
