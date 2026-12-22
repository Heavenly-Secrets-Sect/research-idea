---
title: Gap của nhận thức open-vocabulary
type: gap-analysis
topic: vision-foundation-models/open-vocabulary-perception
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: nhận thức open-vocabulary

**Phạm vi đã tra (2026-12-22):** 5 lần web search (SAM 3 và các bài tiếp theo; LLMDet và OV detection 2025–2026; SAM 2 trên VOS khó và video dài; prompt không phải tiếng Anh cho Grounding DINO và SAM 3; REC và segmentation đa ngôn ngữ), đối chiếu toàn bộ arXiv ID qua arXiv API, mở trang blog SAM 3.1, và tìm từ "Vietnam" trong bản HTML của 2511.11427. Chủ yếu đọc abstract, chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Phát hiện đối tượng theo văn bản tùy ý, zero-shot | Đã lấp | OWLv2 (2306.09683), Grounding DINO (2303.05499), DINO-X (2411.14347), LLMDet (2501.18954) |
| OV detection đủ nhanh cho thời gian thực | Đã lấp | YOLO-World (2401.17270), DART cho SAM 3 (2603.11441) |
| Segmentation theo prompt trên ảnh và video | Đã lấp | SAM (2304.02643), SAM 2 (2408.00714) |
| SAM 2 bị tích lũy lỗi ở video dài và cảnh khó | Lấp một phần | SAM2Long (2410.16268), SAMURAI (2411.11922), SAM2Dual (2608.18640), MOSEv2 (2508.05630) |
| Segment mọi thực thể theo khái niệm | Đã lấp | SAM 3 (2511.16719), SAM 3.1 |
| SAM 3 khi miền dữ liệu lệch | Lấp một phần | ConceptBank (2602.06333), viễn thám (2607.09583) |
| Grounding với biểu thức đa ngôn ngữ | Lấp một phần | 2511.11427 (10 ngôn ngữ, không có tiếng Việt) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **OV1** | **Concept prompt bằng tiếng Việt.** So prompt tiếng Việt trực tiếp, prompt dịch sang tiếng Anh, và prompt song ngữ trên SAM 3, Grounding DINO, YOLO-World; tách riêng khái niệm đặc thù Việt Nam (đồ ăn, trang phục, phương tiện, biển hiệu) mà bản dịch tiếng Anh mất nghĩa | Search ngày 2026-12-22 về prompt không phải tiếng Anh cho Grounding DINO và SAM 3 không ra nghiên cứu nào. Bài REC đa ngôn ngữ gần nhất (2511.11427) không có tiếng Việt và chỉ làm hộp, không làm mask hay concept segmentation | chưa viết |
| **OV2** | **Mẹo memory không cần huấn luyện của SAM 2 có chuyển sang tracker của SAM 3 / 3.1 không.** Thử SAM2Long, SAM2Dual kiểu memory trên tracker của SAM 3, đánh giá trên MOSEv2 và LVOS | Các phương pháp video dài đã tra đều nhắm SAM 2. Bài 2512.06032 cho rằng kinh nghiệm SAM 2 không chuyển sang SAM 3, nhưng xét phần prompt và ảnh, không xét memory video (theo abstract) | chưa viết |
| **OV3** | **"Hallucination" của detector mở khi khái niệm không có trong ảnh.** Đo tỷ lệ báo sai khi prompt một khái niệm vắng mặt, theo kiểu POPE cho detector (khái niệm hay đi kèm, khái niệm hiếm, khái niệm gần nghĩa), và xem presence head của SAM 3 giảm được bao nhiêu so với Grounding DINO, YOLO-World | Các benchmark OV đo AP trên lớp có mặt. SAM 3 có hard negative trong dữ liệu, nhưng chưa thấy trong các nguồn đã tra một phép đo có hệ thống về khái niệm vắng mặt xuyên nhiều detector | chưa viết |
| OV4 | **Độ nhạy với cách diễn đạt prompt.** Đổi từ đồng nghĩa, số ít/số nhiều, thêm thuộc tính, đổi thứ tự cụm từ, đo dao động AP và mask IoU | Bài viễn thám (2607.09583) thấy prompt văn bản đơn thuần kém ở miền lệch; chưa thấy đo có kiểm soát độ nhạy diễn đạt trên ảnh tự nhiên trong các nguồn đã tra | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| OV1 Prompt tiếng Việt | Cao (theo phạm vi đã tra) | Thấp–trung bình (chỉ inference; cần vài trăm ảnh có mask cho khái niệm đặc thù, có thể lấy từ ảnh công khai và gán nhãn bằng SAM rồi sửa tay) | **Hướng chính**; nối với vietnamese-llm. Cần tra dataset ảnh Việt Nam có sẵn ở bước scoping |
| OV3 Khái niệm vắng mặt | Cao | Thấp (dựng câu hỏi âm từ nhãn COCO/LVIS sẵn có) | **Làm trước**: nhanh, nối thẳng với lvlm-hallucination; nhớ bài học RePOPE về lỗi nhãn |
| OV4 Độ nhạy diễn đạt | Trung bình | Thấp | Gộp được vào OV1 hoặc OV3 như một trục phân tích |
| OV2 Memory cho SAM 3 | Trung bình | Trung bình (video dài tốn VRAM; SAM 3 lớn hơn SAM 2) | Thử trên bản nhỏ trước, kiểm tra SAM 3.1 đã sửa phần memory chưa |
