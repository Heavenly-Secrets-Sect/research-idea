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

## Liên hệ với chủ đề khác
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): presence head của SAM 3 là một dạng "kiểm tra có tồn tại không", cùng câu hỏi với POPE; detector mở hay được dùng làm trọng tài cho hallucination.
- [document-understanding](../../multimodal-lvlm/document-understanding/README.md): layout detection trong tài liệu là một bài toán detection miền hẹp.
- [video-generation](../../generative-vision/video-generation/README.md): SAM 2/3 thường được dùng để theo vết đối tượng khi đo tính nhất quán hay vật lý trong video sinh.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): góc prompt tiếng Việt của OV1.
- [peft-model-merging](../../efficient-training/peft-model-merging/README.md): fine-tune SAM 3 hay Grounding DINO bằng LoRA trên GPU nhỏ.
