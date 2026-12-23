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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue ICLR 2027 Submission: (1) "open-vocabulary detection", (2) "SAM 3 concept segmentation", (3) "video object segmentation memory SAM 2", (4) "referring expression grounding multilingual", (5) "open-vocabulary segmentation", (6) "promptable segmentation", (7) "absent category false positive open-vocabulary", (8) "multilingual open-vocabulary detection", (9) "prompt sensitivity grounding detection", (10) "SAM 3 tracker". OpenReview, venue ARR 2026 October: (11) "medical vision-language" (bài HSLEbebKzD xuất hiện trong kết quả của truy vấn này). arXiv advanced search (abstract, nộp 2026-10-01 → 2026-12-23, cs): (12) "SAM 3", (13) "open-vocabulary detection", (14) "video object segmentation memory". Chỉ đọc abstract. Truy vấn (4), (8) không ra bài grounding hay detection mở bằng tiếng Việt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| OV1 Concept prompt bằng tiếng Việt | **Vẫn mở** | Không có | Không thấy bài nào dùng prompt tiếng Việt cho SAM 3, Grounding DINO, YOLO-World. VocabAudit và BTR cho thấy chỉ đổi tên lớp hay cách viết đã làm điểm dao động mạnh, nên khi so prompt tiếng Việt với prompt dịch phải cố định từ vựng và báo phương sai theo nhiều cách diễn đạt |
| OV2 Mẹo memory của SAM 2 có chuyển sang tracker SAM 3 không | **Có thể đã bị lấp** | SAM3RL (cImYuw3mTU, arXiv 2610.19931), MEMOIR (9kGzeI4Wgn) | SAM3RL trả lời thẳng câu hỏi của OV2: luật memory làm tay cho SAM 2 chỉ chuyển một phần sang SAM 3, và đề xuất bộ điều khiển học bằng RL. MEMOIR là memory không huấn luyện trên SAM 3, lợi nhất trên MOSEv2 và LVOSv2. Không nên làm OV2 như đã viết |
| OV3 "Hallucination" của detector mở khi khái niệm vắng mặt | **Bị đe dọa một phần** | BlockCalibration (vzpuR2jLOo), TAG (C7hVClbaoS), 2611.25747, 2612.33540, UCD (O8zW3p423B), HSLEbebKzD (ARR) | Nhiều bài đã chạm vào khái niệm vắng mặt: kiểm soát tỉ lệ báo sai theo truy vấn (BlockCalibration), presence là nút thắt của SAM 3 (TAG, 2611.25747), khái niệm dễ nhầm (2612.33540), VLM khoanh vùng vật nó biết là vắng (HSLEbebKzD). Chưa thấy phép đo kiểu POPE xuyên nhiều detector với ba loại âm (hay đi kèm, hiếm, gần nghĩa) (theo abstract). Phần còn lại hẹp: một benchmark đo chéo; phải lấy BlockCalibration làm baseline hiệu chỉnh |
| OV4 Độ nhạy với cách diễn đạt prompt | **Bị đe dọa một phần** | VocabAudit (AeAa1zScXQ), BTR (DRCDoanOvH) | VocabAudit đo có kiểm soát độ nhạy từ vựng cho OV segmentation không huấn luyện (đồng nghĩa mất tới 6 điểm). BTR đo và sửa độ nhạy prompt văn bản của SAM 3. Phần chưa thấy: detector mở (Grounding DINO, YOLO-World, DINO-X) với biến đổi số ít/số nhiều, thêm thuộc tính, đổi thứ tự cụm từ. Novelty thấp, nên gộp vào OV1 như đã đề xuất |
| **OV5 (mới)** | **Vẫn mở** | Gợi ra từ BlockCalibration (vzpuR2jLOo), 2612.33540 | **Kiểm soát tỉ lệ báo sai khi prompt bằng tiếng Việt.** BlockCalibration kiểm soát tỉ lệ báo sai theo truy vấn trên COCO, LVIS, Open Images bằng prompt tiếng Anh; 2612.33540 dùng khái niệm dễ nhầm để xếp hạng lỗi ngữ nghĩa. Chưa thấy ai xét liệu hiệu chỉnh trên prompt tiếng Anh có giữ được đảm bảo khi đổi sang prompt tiếng Việt hoặc khái niệm đặc thù Việt Nam (theo abstract, 2026-12-23). Gộp tự nhiên với OV1 và OV3 |

**Ảnh hưởng tới ưu tiên.** Bỏ OV2 khỏi danh sách (SAM3RL, MEMOIR). OV3 vẫn làm nhanh được nhưng không còn là "đo đầu tiên"; nên đóng khung là đo chéo detector cộng góc tiếng Việt (OV5). OV1 vẫn là hướng chính. Thư mục `ideas/` chưa có, nên không có idea nào bị ảnh hưởng.
