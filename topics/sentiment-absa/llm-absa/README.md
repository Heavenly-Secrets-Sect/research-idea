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

## Liên hệ với chủ đề khác
- [information-extraction/llm-generative-ie](../../information-extraction/llm-generative-ie/README.md): ASQP là IE có cấu trúc; chung kỹ thuật sinh cấu trúc và LLM-as-annotator.
- [low-resource-nlp/vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): ABSA tiếng Việt với LLM mở.
- [data-centric-ai/synthetic-data](../../data-centric-ai/synthetic-data/README.md): augmentation và nhãn do LLM sinh.
- [llm-evaluation/llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): LLM làm người gán nhãn và chấm điểm, cùng các thiên kiến của nó.
- [efficient-training/peft-model-merging](../../efficient-training/peft-model-merging/README.md): LoRA cho instruction tuning ABSA trên GPU hạn chế.
