---
title: Gap của dữ liệu tổng hợp, chọn lọc dữ liệu và contamination
type: gap-analysis
topic: data-centric-ai/synthetic-data
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: dữ liệu tổng hợp, chọn lọc dữ liệu và contamination

**Phạm vi đã tra (2026-12-22):** 7 lần web search (model collapse replace/accumulate; FineWeb2 và classifier chất lượng tiếng Việt; rephrasing cho pretrain như BeyondWeb, Nemotron-CC; survey phát hiện contamination; synthetic data cho tiếng Việt và ngôn ngữ ít tài nguyên; model collapse 2026; bài Nature của Shumailov et al.) cộng đối chiếu khoảng 20 arXiv ID qua arXiv API (đọc abstract). Chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Huấn luyện đệ quy trên dữ liệu sinh có gây collapse không? | Đã lấp | Shumailov et al. (Nature 2024, 2305.17493) |
| Tích lũy dữ liệu thật và dữ liệu sinh có tránh được collapse không? | Đã lấp (chủ yếu tiếng Anh, mô hình nhỏ) | 2404.01413, 2410.16713, 2404.05090 |
| Lọc chất lượng bằng mô hình cho pretrain tiếng Anh | Đã lấp | FineWeb-Edu (2406.17557), DCLM (2406.11794), Nemotron-CC (2412.02595) |
| Lọc chất lượng đa ngôn ngữ, có tiếng Việt | Lấp một phần | FineWeb2 (2506.20920), FineWeb2-HQ (2502.10361), 2604.20549 |
| Rephrasing web nào tốt nhất cho pretrain | Lấp một phần (tiếng Anh) | BeyondWeb (2508.10975), FinePhrase (2604.13977) |
| Chiến lược sinh dữ liệu cho ngôn ngữ ít tài nguyên (fine-tune mô hình nhỏ) | Lấp một phần | 2506.12158 (11 ngôn ngữ; chưa xác minh có tiếng Việt) |
| Phát hiện contamination benchmark | Lấp một phần (nhiều phương pháp, độ tin cậy còn tranh cãi) | 2308.08493, 2310.17623, survey 2406.04244 và 2502.14425 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **SD1** | **Classifier "giá trị giáo dục" kiểu FineWeb-Edu cho tiếng Việt.** Nhãn do LLM chấm trực tiếp bằng tiếng Việt, so với classifier chuyển ngữ (cross-lingual) và với bộ lọc của FineWeb2-HQ; đo bằng pretrain mô hình nhỏ | FineWeb2-HQ nhắm vào văn bản "có cấu trúc, giàu tri thức", không riêng "giáo dục". 2604.20549 xét chuyển giao giữa ngôn ngữ nói chung. Dựa trên search ngày 2026-12-22 (FineWeb2, classifier tiếng Việt), chưa thấy classifier giáo dục riêng cho tiếng Việt được đánh giá bằng pretrain trong các nguồn đã tra | chưa viết |
| **SD2** | **Model collapse trong vòng lặp fine-tune dữ liệu tổng hợp cho ngôn ngữ ít tài nguyên.** Khi mô hình nhỏ sinh dữ liệu tiếng Việt rồi tự fine-tune qua nhiều vòng, đa dạng từ vựng, phương ngữ và độ đúng chính tả (dấu thanh) suy giảm ra sao, replace và accumulate khác nhau thế nào? | Các thí nghiệm collapse đã tra chủ yếu bằng tiếng Anh và ở pretrain. Search ngày 2026-12-22 về synthetic data tiếng Việt và model collapse không trả về bài nào kết hợp hai thứ | chưa viết |
| **SD3** | **Contamination đi qua dữ liệu tổng hợp.** LLM sinh dữ liệu có "nhả" lại câu hỏi benchmark nó đã thuộc không, và mô hình fine-tune trên dữ liệu đó có bị thổi điểm không? Đo bằng so khớp n-gram và phương pháp phát hiện ở mức mẫu | Các survey contamination đã tra xoay quanh dữ liệu web. Chưa thấy trong các nguồn đã tra một nghiên cứu có kiểm soát về contamination lan qua dữ liệu do LLM sinh. Lần tra chưa nhắm riêng vào câu hỏi này, nên rủi ro đã có người làm là đáng kể | chưa viết |
| SD4 | **Rephrasing cho pretrain tiếng Việt với generator nhỏ.** Kết luận "định dạng có cấu trúc tốt nhất" của FinePhrase có giữ khi generator là mô hình mở 7–8B viết tiếng Việt không? | FinePhrase và BeyondWeb làm ở tiếng Anh với quy mô tỷ token. Chưa thấy bản tiếng Việt trong các nguồn đã tra | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| SD2 Collapse fine-tune tiếng Việt | Cao | Thấp (LoRA trên mô hình 0,5–3B, vài GPU Kaggle) | **Làm trước**: kết quả nhanh, metric rõ (đa dạng, chính tả dấu, điểm tác vụ) |
| SD1 Classifier giáo dục tiếng Việt | Cao | Trung bình (gán nhãn bằng LLM rẻ; pretrain mô hình khoảng 100M tham số vài tỷ token là phần tốn nhất) | **Hướng chính**, có giá trị cộng đồng (phát hành classifier và tập lọc) |
| SD3 Contamination qua dữ liệu tổng hợp | Cao nếu chưa ai làm | Thấp | Tra kỹ trước ở `scoping`; nếu còn mở thì là bài ngắn tốt |
| SD4 Rephrasing tiếng Việt | Trung bình | Trung bình–cao | Có thể gộp vào SD1 làm một nhánh ablation |
