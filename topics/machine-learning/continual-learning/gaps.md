---
title: Gap của continual learning trong thời foundation model
type: gap-analysis
topic: machine-learning/continual-learning
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: continual learning trong thời foundation model

**Phạm vi đã tra (2026-12-23):** 8 lần web search: (1) "continual learning large language models forgetting 2026 arXiv benchmark continual instruction tuning", (2) "continual pretraining Vietnamese LLM catastrophic forgetting English capability", (3) "model merging continual learning LLM 2025 ICLR forgetting merge sequential tasks", (4) "Mapping Post-Training Forgetting OR RL's Razor forgetting online reinforcement learning fine-tuning arXiv", (5) "Loss of plasticity in deep continual learning Nature 2024 Dohare", (6) "Simple and Scalable Strategies ... TMLR; function vectors ... ICLR 2025; Mapping Post-Training Forgetting ICLR 2026" cùng hai lần tra riêng tên bài function vectors và Mapping Post-Training Forgetting, (7) "continual learning pre-trained models class-incremental 2025 ... MOS ... pre-trained model forgetting", (8) "Vietnamese continual learning benchmark LLM sequential tasks forgetting UIT datasets continual instruction tuning Vietnamese". Kiểm tra ID, tên, comment venue của mọi bài arXiv trong README qua arXiv API hoặc trang abs. Chỉ đọc abstract, chưa đọc toàn văn. Có trong kết quả tìm kiếm nhưng không đưa vào bảng chính: CoIN 2403.08350 (benchmark CIT cho MLLM, đã kiểm ID, chưa thấy venue), HiDe-Prompt 2310.07234 (NeurIPS 2023 Spotlight theo comment arXiv, bỏ vì đủ dòng), SDFT 2402.13669 (ACL 2024 theo comment arXiv, bỏ vì đủ dòng), survey 2404.16789 (comment "work in progress"), Vi-Mistral-X 2403.15470 (CPT tiếng Việt từ Mistral-7B, comment "under development"), Aurora-M 2404.00399, 2412.10244 (CPT cho ngôn ngữ Ấn Độ thấy tiếng Anh giảm, theo kết quả tìm kiếm), RECALL 2510.20479, Perturb-and-Merge 2505.22389, 2506.03189, 2509.23592 (merging cho CL), DUKAE 2504.06521, SGDS 2601.21345, HDSD 2605.07512; các bài này chưa mở trang abs. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| CL rehearsal-free với ViT/CLIP pretrained | Đã lấp | L2P 2112.08654, CODA-Prompt 2211.13218, SLCA 2303.05118, RanPAC 2307.02251, SimpleCIL/APER 2303.07338, EASE 2403.12030, InfLoRA 2404.00228, MOS 2412.09441, ZSCL 2303.06628 |
| LLM có quên khi fine-tune tuần tự không, theo quy mô | Đã lấp | 2308.08747, Scaling Laws for Forgetting 2401.05605, TRACE 2310.06762 |
| Quên là mất kiến thức hay mất alignment | Đã có | Spurious Forgetting 2501.13453 (ICLR 2025), Function Vectors 2502.11019 (ICLR 2025) |
| Đo quên chi tiết theo mẫu, sau post-training | Đã có (tiếng Anh) | Mapping Post-Training Forgetting 2510.17776 (gần 30 cặp mô hình, 100 sub-benchmark theo kết quả tìm kiếm) |
| SFT so với RL về mức quên | Đã có | RL's Razor 2509.04259, 2510.17776 |
| LoRA so với full fine-tuning về quên | Đã có | LoRA Learns Less and Forgets Less 2405.09673, 2401.05605 |
| Benchmark continual instruction tuning | Đã lấp (tiếng Anh, đa phương thức) | TRACE 2310.06762, CITB 2310.14510, MLLM-CTBench 2508.08275, CoIN 2403.08350 |
| Replay và replay tự sinh | Đã có | SSR 2403.01244, Simple and Scalable CPT 2403.08763 |
| Model merging cho CL | Đã có, nhiều bài 2025 | MagMax 2407.06322, AIMMerging 2509.17348, SLAO 2512.23017; 2510.17776 báo merging không giảm quên ổn định |
| Quên khi CPT sang tiếng Việt | Lấp một phần | VAI-1.3 2612.05507 (mô hình 120B, đo bằng loss Wikipedia tiếng Anh theo kết quả tìm kiếm); Vi-Mistral-X 2403.15470 (theo kết quả tìm kiếm, không báo giữ tiếng Anh) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **CL1** | **Kiểm toán quên theo mẫu cho mô hình đã chuyển sang tiếng Việt.** Lấy các cặp (base gốc, bản CPT/SFT tiếng Việt) công khai cỡ 1–8B, áp metric 1→0 và 0→1 của 2510.17776 trên benchmark tiếng Anh (kiến thức, toán, code) và tiếng Việt (VMLU), tách quên theo loại kiến thức (sự thật, kỹ năng, định dạng) | 2510.17776 làm trên post-training tiếng Anh, không có chuyển ngôn ngữ theo abstract. VAI-1.3 đo quên bằng loss trên Wikipedia tiếng Anh, là chỉ số trung bình; Vi-Mistral-X không báo giữ tiếng Anh (theo kết quả tìm kiếm). Chưa thấy kiểm toán quên theo mẫu cho chuyển ngữ tiếng Việt trong các nguồn đã tra (search 2026-12-23, truy vấn (2), (8)) | chưa viết |
| **CL2** | **Spurious forgetting trong chuyển ngôn ngữ.** Khi CPT sang tiếng Việt làm tụt năng lực làm theo chỉ dẫn tiếng Anh, phần nào là mất alignment (phục hồi bằng vài trăm mẫu SFT hoặc bằng function vector) và phần nào là mất kiến thức thật? Thử kỹ thuật đóng băng lớp dưới của 2501.13453 và FV-guided của 2502.11019 cho CPT tiếng Việt | Spurious Forgetting thử trên dữ liệu tổng hợp và 4 kịch bản CL; Function Vectors thử trên continual instruction tuning. Từ abstract không thấy kịch bản chuyển ngôn ngữ. Chưa thấy trong các nguồn đã tra (search 2026-12-23, truy vấn (1), (2), (6)); cần đọc toàn văn hai bài để chắc họ không có thí nghiệm đa ngôn ngữ | chưa viết |
| **CL3** | **Chuỗi continual instruction tuning tiếng Việt từ dataset có sẵn.** Ghép 6–8 task tiếng Việt đã công bố (NLI, ABSA, QA đọc hiểu, NER, tóm tắt) thành chuỗi kiểu TRACE, đo quên năng lực chung tiếng Việt và tiếng Anh, so replay, O-LoRA, merging | Abstract TRACE chỉ ghi có task "multilingual capabilities", không nêu ngôn ngữ nào (cần đọc toàn văn); CITB, MLLM-CTBench không có tiếng Việt. Chưa thấy benchmark CL tiếng Việt trong các nguồn đã tra (search 2026-12-23, truy vấn (8)); kết quả tìm kiếm chỉ thấy VMLU là benchmark tĩnh | chưa viết |
| **CL4** | **RL's Razor khi chuyển ngôn ngữ.** Với cùng mức tăng trên task tiếng Việt, RL on-policy (GRPO với reward kiểm chứng được) có làm quên năng lực tiếng Anh ít hơn SFT không, và KL trên dữ liệu tiếng Việt có dự đoán được mức quên tiếng Anh không | RL's Razor thử trên LLM và robotic foundation model, không thấy kịch bản đa ngôn ngữ theo abstract; 2510.17776 so RL/SFT nhưng tiếng Anh. Chưa thấy kiểm tra RL's Razor cho chuyển ngôn ngữ trong các nguồn đã tra (search 2026-12-23, truy vấn (4)) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| CL1 Kiểm toán quên theo mẫu cho mô hình tiếng Việt | Trung bình–cao | Thấp: chỉ inference trên các cặp mô hình mở 1–8B, chạy được trên 1 GPU 24GB; code của 2510.17776 có sẵn (theo kết quả tìm kiếm) | **Làm trước**: nhanh, ra bảng số rõ; dùng lại cho CL2 và CL4 |
| CL2 Spurious forgetting khi chuyển ngữ | Cao | Trung bình: CPT nhỏ (vài trăm triệu tới 1–2B token) trên mô hình 0.5–1.5B với LoRA hoặc full fine-tune; vài ngày trên 1–2 GPU | **Hướng chính** nếu CL1 cho thấy tụt nhiều ở định dạng hơn là kiến thức |
| CL3 Chuỗi CIT tiếng Việt | Trung bình | Thấp: dữ liệu đã có, cần chuẩn hóa định dạng và giấy phép; huấn luyện LoRA trên 1–3B | Đóng góp kiểu tài nguyên; hợp làm bài workshop hoặc VLSP; nối với vietnamese-llm |
| CL4 RL's Razor khi chuyển ngữ | Trung bình–cao | Trung bình–cao: GRPO cần sinh nhiều mẫu, mô hình 0.5–1.5B là giới hạn thực tế với GPU hạn chế; cần task tiếng Việt có reward kiểm chứng được (toán, trắc nghiệm) | Để sau CL1; nối với reasoning-rl-verifiable-rewards |
