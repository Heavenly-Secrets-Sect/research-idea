---
title: "Chủ đề: Nhận thức open-vocabulary: detection, segmentation, grounding và SAM"
type: topic
topic: vision-foundation-models/open-vocabulary-perception
status: active
owner:
date: 2026-12-22
---

# Nhận thức open-vocabulary (open-vocabulary perception)

**Open-vocabulary detection / segmentation** là phát hiện hoặc tách vùng đối tượng theo một mô tả văn bản bất kỳ, không bị giới hạn trong danh sách lớp cố định lúc huấn luyện. **Grounding** (định vị theo ngôn ngữ) là tìm vùng ảnh ứng với một cụm từ hay câu mô tả, gồm cả *referring expression comprehension* (REC, khoanh hộp cho "người áo đỏ bên trái"). **Promptable segmentation** là tách vùng theo "prompt": điểm, hộp, mask (SAM, SAM 2), hoặc từ SAM 3 là *concept prompt* (cụm danh từ ngắn hay ảnh mẫu) và trả về mọi thực thể khớp. Với video, bài toán thành *video object segmentation* (VOS, theo vết một đối tượng qua các khung hình) và theo vết mọi thực thể của một khái niệm.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22, chủ yếu đọc abstract. Mọi arXiv ID đã được đối chiếu tiêu đề và năm qua arXiv API cùng ngày; trang blog SAM 3.1 được mở trực tiếp. Số liệu lấy từ abstract hoặc trang của chính công trình đó, và là số tác giả tự báo cáo.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| OV detection, mở rộng dữ liệu | [OWLv2 / OWL-ST, arXiv 2306.09683](https://arxiv.org/abs/2306.09683) | Self-training bằng pseudo-box trên cặp ảnh-văn bản web, lên tới hơn 1 tỷ mẫu; AP trên lớp hiếm LVIS tăng từ 31.2% lên 44.6% (L/14) |
| OV detection, grounding | [Grounding DINO, arXiv 2303.05499](https://arxiv.org/abs/2303.05499) | Ghép detector DINO với grounded pre-training; 52.5 AP zero-shot trên COCO, 26.1 AP trung bình trên ODinW |
| OV detection thời gian thực | [YOLO-World, arXiv 2401.17270](https://arxiv.org/abs/2401.17270) | YOLO thêm nhánh vision-language; 35.4 AP trên LVIS ở 52.0 FPS trên V100 |
| OV detection, quy mô lớn | [DINO-X, arXiv 2411.14347](https://arxiv.org/abs/2411.14347) | Bộ dữ liệu Grounding-100M; DINO-X Pro 59.8 AP zero-shot trên LVIS-minival, 63.3 AP trên lớp hiếm. Có prompt chung để phát hiện không cần prompt |
| OV detection, giám sát bằng LLM | [LLMDet, arXiv 2501.18954](https://arxiv.org/abs/2501.18954); [VL-SAM-V3, arXiv 2605.03456](https://arxiv.org/abs/2605.03456) | LLMDet đồng huấn luyện detector với caption chi tiết do LLM sinh (GroundingCap-1M). VL-SAM-V3 xây trên LLMDet; theo snippet tìm kiếm (chưa mở bài): 57.5 mAP zero-shot ODinW13 so với 52.1 của LLMDet |
| Promptable segmentation ảnh | [Segment Anything (SAM), arXiv 2304.02643](https://arxiv.org/abs/2304.02643) | Bộ SA-1B: hơn 1 tỷ mask trên 11 triệu ảnh; zero-shot thường ngang hoặc hơn mô hình giám sát |
| Promptable segmentation video | [SAM 2, arXiv 2408.00714](https://arxiv.org/abs/2408.00714) | Streaming memory cho video; ít hơn 3 lần số tương tác so với cách trước; trên ảnh nhanh hơn SAM 6 lần |
| SAM 2 cho video dài | [SAM2Long, ICCV 2025, arXiv 2410.16268](https://arxiv.org/abs/2410.16268); [SAMURAI, arXiv 2411.11922](https://arxiv.org/abs/2411.11922); [SAM2Dual, arXiv 2608.18640](https://arxiv.org/abs/2608.18640) | Đều không cần huấn luyện lại. SAM2Long: tìm kiếm cây trên nhiều nhánh mask để chống tích lũy lỗi. SAMURAI: chọn memory theo chuyển động cho tracking. SAM2Dual: tách memory ngắn và dài hạn, J&F trên MOSEv2 từ 49.33 lên 50.65 |
| Benchmark VOS khó | [MOSEv2, arXiv 2508.05630](https://arxiv.org/abs/2508.05630) | 5.024 video, 200 lớp; có thời tiết xấu, thiếu sáng, đối tượng ngụy trang, bóng và phản chiếu. SAM2 giảm từ 76.4% (MOSEv1) xuống 50.9% (MOSEv2) |
| Concept segmentation | [SAM 3, arXiv 2511.16719](https://arxiv.org/abs/2511.16719); [SAM 3.1, blog Meta 2026-03-27](https://ai.meta.com/blog/segment-anything-model-3/) | SAM 3: Promptable Concept Segmentation (PCS) trên ảnh và video; 4 triệu nhãn khái niệm có hard negative; *presence head* tách "có khái niệm này không" khỏi "nó ở đâu"; benchmark SA-Co. SAM 3.1: object multiplexing, theo vết tới 16 đối tượng trong một lượt forward, 16 lên 32 FPS trên một H100 (theo trang blog) |
| SAM 3: phân tích, hiệu năng | [SAM2-to-SAM3 Gap, arXiv 2512.06032](https://arxiv.org/abs/2512.06032); [DART, arXiv 2603.11441](https://arxiv.org/abs/2603.11441) | Kinh nghiệm prompt hình học của SAM 2 không chuyển sang SAM 3. DART: SAM 3 chạy một prompt mỗi lượt; chia sẻ backbone (439M tham số) giữa các lớp để detect nhiều lớp với chi phí backbone O(1) |
| SAM 3: thích nghi miền | [ConceptBank, arXiv 2602.06333](https://arxiv.org/abs/2602.06333); [SAM 3 trên ảnh viễn thám, arXiv 2607.09583](https://arxiv.org/abs/2607.09583) | Prompt văn bản tĩnh vỡ khi dữ liệu trôi (data drift) hoặc khái niệm trôi (concept drift); ConceptBank hiệu chỉnh không cần tham số. Trên ảnh viễn thám, prompt văn bản đơn thuần kém, thêm visual prompt tăng mạnh |
| Reasoning segmentation | [LISA, arXiv 2308.00692](https://arxiv.org/abs/2308.00692) | MLLM sinh token <SEG> để xuất mask cho truy vấn ngầm cần suy luận và kiến thức thế giới |
| Grounding đa ngôn ngữ | [Multilingual REC, arXiv 2511.11427](https://arxiv.org/abs/2511.11427) | Dịch máy 12 benchmark REC tiếng Anh sang 10 ngôn ngữ; encoder SigLIP2 đa ngôn ngữ. Bản HTML không có tiếng Việt (tìm 2026-12-22) |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **SAM 3 (arXiv 2511.16719).** Mô hình mới nhất, có mã và benchmark SA-Co mở; mọi gap OV1–OV3 xoay quanh concept prompt và presence head của nó.
2. **MOSEv2 (arXiv 2508.05630).** Benchmark chỉ ra chỗ SAM 2 gãy trong cảnh thực; phù hợp làm khung đánh giá cho OV2.
3. **Grounding DINO (arXiv 2303.05499).** Nền của dòng grounded detection, vẫn là baseline chuẩn và chạy được trên GPU nhỏ.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions và ARR tháng 10/2026, cùng trang tìm kiếm nâng cao của arXiv (abstract, ngày nộp 2026-10-01 → 2026-12-23); mọi arXiv ID dưới đây đã mở trang abs để đọc abstract và mục Comments. Truy vấn cụ thể ghi ở mục C của [gaps.md](gaps.md). **Các bài này chưa qua bình duyệt, kết quả và trạng thái có thể đổi.** Bài trên OpenReview đang ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Memory video cho SAM 3 | [SAM3RL, OpenReview cImYuw3mTU](https://openreview.net/forum?id=cImYuw3mTU); bản [arXiv 2610.19931](https://arxiv.org/abs/2610.19931) | ICLR 2027 submission, đang review; arXiv 2026-10 không ghi venue | Tracker SAM 3 kế thừa memory bank FIFO của SAM 2. Các luật memory làm tay cho SAM 2 "chỉ chuyển một phần" sang SAM 3. Học bộ điều khiển memory bằng RL; đứng đầu 10/12 benchmark tracking và VOS, không thêm chi phí lúc chạy |
| Memory video cho SAM 3 | [MEMOIR, OpenReview 9kGzeI4Wgn](https://openreview.net/forum?id=9kGzeI4Wgn) | ICLR 2027 submission, đang review | Memory dạng đồ thị theo vùng cho mô hình kiểu SAM đóng băng, không huấn luyện. Cải thiện so với SAM 3 trên bảy benchmark VOS, lợi nhất trên LVOSv2 và MOSEv2 |
| Khái niệm vắng mặt, hiệu chỉnh | [BlockCalibration, OpenReview vzpuR2jLOo](https://openreview.net/forum?id=vzpuR2jLOo) | ICLR 2027 submission, đang review | Detector mở báo tự tin cho lớp vắng mặt. Hiệu chỉnh theo khối (giữ ảnh và các truy vấn của nó cùng nhau) với luật e-value Benjamini–Hochberg để kiểm soát tỉ lệ báo sai trung bình theo truy vấn; thử Grounding DINO, YOLO-World trên COCO, LVIS, Open Images |
| Khái niệm vắng mặt, SAM 3 | [TAG, OpenReview C7hVClbaoS](https://openreview.net/forum?id=C7hVClbaoS) | ICLR 2027 submission, đang review | Nút thắt của SAM 3 ở miền đích là nhận ra khái niệm nào có mặt, không phải chất lượng mask. Hiệu chỉnh presence confidence chỉ bằng nhãn mức ảnh, 3,1M tham số huấn luyện |
| Khái niệm vắng mặt, SAM 3 | [SAM 3 Sees More Than It Detects, arXiv 2611.25747](https://arxiv.org/abs/2611.25747) | arXiv 2026-11, chưa thấy venue | Nhánh ngữ nghĩa của SAM 3 phản ứng với nhiều khái niệm dạng vùng (vật trong suốt, bóng, vật ngụy trang) nhưng presence score thấp chặn mọi phát hiện ở nhánh instance |
| Presence gate, độ bền | [Breaking the Presence Gate (UCD), OpenReview O8zW3p423B](https://openreview.net/forum?id=O8zW3p423B) | ICLR 2027 submission, đang review | Một nhiễu đối kháng phổ quát (ℓ∞ 8/255) đánh vào presence gate dùng chung: mask AP trung bình từ 59,43 xuống 18,73; chuyển sang SAM 3.1 và video không cần tối ưu lại |
| Khái niệm dễ nhầm | [Beyond the Mask, arXiv 2612.33540](https://arxiv.org/abs/2612.33540) | arXiv 2026-12, chưa thấy venue | SAM 3 cho mask chính xác cho khái niệm sai (người trên poster, tượng, bóng phản chiếu). Hỏi lại mô hình với các khái niệm dễ nhầm, lấy hiệu điểm làm "margin"; với người so với {poster, tượng, phản chiếu, ma-nơ-canh}, margin AUC 0,933 trong khi điểm của mô hình 0,417 |
| Grounding khi vật vắng mặt | [When VLMs Localize What They Know Is Absent, OpenReview HSLEbebKzD](https://openreview.net/forum?id=HSLEbebKzD) | ARR Oct 2026 submission (công khai trên OpenReview) | "Existence-Localization Contradiction": VLM nói đúng là vật không có trong ảnh nhưng vẫn khoanh vùng cho nó khi được yêu cầu grounding |
| Độ nhạy từ vựng | [VocabAudit, OpenReview AeAa1zScXQ](https://openreview.net/forum?id=AeAa1zScXQ) | ICLR 2027 submission, đang review | Chỉ đổi danh sách tên lớp lúc suy luận cho OV segmentation không huấn luyện: dùng tên lớp thô giảm mIoU 11,8–20,6 điểm; thay từ đồng nghĩa mất tới 6 điểm; thêm lớp vắng mặt làm đảo thứ tự SCLIP–NACLIP |
| Độ nhạy prompt | [Prompt Variation Alignment (BTR), OpenReview DRCDoanOvH](https://openreview.net/forum?id=DRCDoanOvH) | ICLR 2027 submission, đang review | SAM nhạy với vị trí click và cách viết prompt văn bản. Post-train SAM 3 để các prompt cùng chỉ một vật cho mask giống nhau; cải thiện cả chất lượng mask và độ nhất quán, chuyển zero-shot sang sáu tập instance segmentation |

## Liên hệ với chủ đề khác
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): presence head của SAM 3 là một dạng "kiểm tra có tồn tại không", cùng câu hỏi với POPE; detector mở hay được dùng làm trọng tài cho hallucination.
- [document-understanding](../../multimodal-lvlm/document-understanding/README.md): layout detection trong tài liệu là một bài toán detection miền hẹp.
- [video-generation](../../generative-vision/video-generation/README.md): SAM 2/3 thường được dùng để theo vết đối tượng khi đo tính nhất quán hay vật lý trong video sinh.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): góc prompt tiếng Việt của OV1.
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): fine-tune SAM 3 hay Grounding DINO bằng LoRA trên GPU nhỏ.
