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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, ba venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission` (chỉ bài API trả về công khai), 25 kết quả đầu mỗi truy vấn mỗi venue; arXiv API với `submittedDate` 2026-09-01 → 2026-12-23, có đọc comment. Chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (OpenReview, cả ba venue):
1. `synthetic data`
2. `model collapse`
3. `pretraining data filtering`
4. `rephrasing web data`
5. `synthetic data contamination`
6. `data selection quality classifier`
7. `benchmark contamination`, `multilingual contamination` (chạy cho vietnamese-llm)
8. `machine-translated benchmark` (ra FineWeb2-HQ-QA)
9. `Vietnamese LLM`, `Southeast Asian` (chạy cho vietnamese-llm; ra EDU-Scoring và bài chọn dữ liệu Đông Nam Á)

Truy vấn arXiv:
10. `abs:"synthetic data" AND abs:"model collapse"`
11. `abs:"pretraining data" AND abs:filtering AND abs:multilingual` (1 kết quả, không liên quan)
12. `abs:contamination AND abs:"synthetic data"` (không có bài liên quan)

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **SD1** Classifier "giá trị giáo dục" kiểu FineWeb-Edu cho tiếng Việt, đánh giá bằng pretrain | **Bị đe dọa một phần** (rủi ro cao) | [Multi-Dimensional Data Selection](https://openreview.net/forum?id=9TZ0lY5lLg); [EDU-Scoring](https://openreview.net/forum?id=FD9SUFHhmX); [Quality Is Not One Thing](https://openreview.net/forum?id=yMFKqSlAEI) | Bài chọn dữ liệu Đông Nam Á gần như đúng SD1: nhãn người bản ngữ có chiều educational value, rater chấm 2.1 triệu tài liệu, đánh giá bằng CPT 1B. Nếu tiếng Việt nằm trong 7 ngôn ngữ thì SD1 **có thể đã bị lấp** ở quy mô CPT 1B; abstract không nêu tên ngôn ngữ, phải mở PDF trước khi làm tiếp. EDU-Scoring áp classifier giáo dục cho 38 ngôn ngữ HPLT 4.0 nhưng chỉ kiểm judge trên 3 ngôn ngữ Iberia và pretrain trên 3 ngôn ngữ Rôman. Phần còn có thể mở: pretrain từ đầu (không phải CPT LoRA) và so nhãn LLM chấm trực tiếp tiếng Việt với classifier chuyển ngữ |
| **SD2** Model collapse khi fine-tune lặp dữ liệu tổng hợp tiếng Việt (đa dạng từ vựng, phương ngữ, dấu thanh) | **Vẫn mở** | [ACP](https://openreview.net/forum?id=7HbSMLj58b); [What LMs Forget 2612.31826](https://arxiv.org/abs/2612.31826); [One Generation](https://openreview.net/forum?id=syDKY4t8SW) | Các bài mới đều không xét ngôn ngữ ít tài nguyên hay chính tả. ACP và residual verifier weights là baseline chống collapse nên đưa vào SD2; bài "một thế hệ" (MNIST, không gian rời rạc) gợi ý đo ngay từ vòng 1. "Mất phản hồi hiếm" (2612.31826) khớp với giả thuyết từ địa phương và dấu thanh hiếm mất trước |
| **SD3** Contamination đi qua dữ liệu tổng hợp | **Bị đe dọa một phần** | [Policy Distillation Evades Detection](https://openreview.net/forum?id=0OvaPZe7o8); [Ancestral Membership Auditing](https://openreview.net/forum?id=BAGMWyIj3J) | Bài distillation cho thấy học trò có thể "nhiễm" dữ liệu đánh giá qua thầy mà detector thông thường không thấy, và đề xuất detector mới; bài ancestral cho thấy dấu vết nguồn còn lại sau khi biến đổi thành dữ liệu tổng hợp. Phần chưa thấy: generator **nhả lại** câu hỏi benchmark trong dữ liệu sinh ra (SFT trên dữ liệu tổng hợp, không phải distill logit), và mức thổi điểm đo trên benchmark thật. SD3 nên dùng Distillation-MIA và PD-Div làm baseline |
| **SD4** Rephrasing cho pretrain tiếng Việt với generator 7–8B | **Bị đe dọa một phần** | [FineWeb2-HQ-QA](https://openreview.net/forum?id=cAxKoTWgdW); [IRASER](https://openreview.net/forum?id=uP3SsyVhJC); [Know Your Sources](https://openreview.net/forum?id=QsfP1phPim) | FineWeb2-HQ-QA sinh QA trực tiếp ở 20 ngôn ngữ từ tài liệu gốc và pretrain 3B/8B (abstract không nêu tiếng Việt có trong 20 không). Hai bài viết lại chọn lọc làm ở tiếng Anh, cho thấy viết lại mặc định không tối ưu và chọn nguồn quan trọng. Phần còn mở: định dạng nào (QA, bài giảng, tóm tắt) tốt nhất khi generator mở 7–8B viết tiếng Việt, và tỷ lệ bản viết lại làm hỏng dấu hay đổi nội dung |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **SD5** | **LLM judge có đồng thuận với người Việt về chất lượng văn bản web không.** Thu nhãn người bản ngữ cho vài trăm tài liệu FineWeb2 tiếng Việt trên các chiều của bài Đông Nam Á và EDU-Scoring, đo đồng thuận của 5–10 LLM judge mở theo từng chiều | [9TZ0lY5lLg](https://openreview.net/forum?id=9TZ0lY5lLg) (judge lệch nhất ở chiều văn hóa); [FD9SUFHhmX](https://openreview.net/forum?id=FD9SUFHhmX) (21 judge, chỉ 3 ngôn ngữ), truy vấn 3, 9, tra 2026-12-23 | Rẻ và là bước tiền đề cho SD1. Nếu bài Đông Nam Á đã có tiếng Việt và công bố nhãn, SD5 chỉ còn phần so judge |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
