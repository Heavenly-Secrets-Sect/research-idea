---
title: Gap của federated learning thời foundation model
type: gap-analysis
topic: trustworthy-ml/federated-learning
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: federated learning thời foundation model

**Phạm vi đã tra (2026-12-23):** 11 lần web search: (1) "federated fine-tuning LLM LoRA heterogeneous 2025 2026 arXiv ICLR NeurIPS aggregation noise", (2) "gradient inversion attack federated LoRA fine-tuning LLM text reconstruction 2025", (3) "Byzantine robust federated learning LLM poisoning attack defense 2025 USENIX Security S&P NDSS", (4) "BackdoorIndicator USENIX Security 2024", (5) tên bài SEER "Hiding in Plain Sight ... ICLR 2024", (6) "federated learning Vietnamese language model fine-tuning dataset non-IID Vietnamese clients", (7) "federated preference alignment RLHF DPO federated learning LLM benchmark 2025 2026", (8) "differential privacy federated LoRA LLM fine-tuning privacy utility 2025", (9) "gradient inversion attack multilingual non-English text tokenizer federated learning", (10) "poisoning attack heterogeneous rank federated LoRA stacking aggregation FLoRA malicious client", (11) "gradient inversion leakage FFA-LoRA frozen A matrix FedSA-LoRA privacy leakage comparison". Thêm 2 lần search xác minh venue (FedDQC, bài safety attack ICLR 2025). Tìm trên trang arXiv search (title/abstract/tác giả) với "federated learning Vietnamese": 0 kết quả. Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API hoặc trang abs; venue không ghi trên arXiv thì lấy từ Semantic Scholar API (ghi rõ trong README). DBLP chặn truy cập tự động nên không tra được trực tiếp. Chỉ đọc abstract, chưa đọc toàn văn. Một số bài chỉ thấy trong kết quả tìm kiếm hoặc đã mở abs nhưng không đưa vào bảng chính: FedASK 2507.09990 (comment "NeurIPS 2025 under review", Semantic Scholar ghi NeurIPS 2025, chưa xác minh), SDFLoRA 2601.11219 (Semantic Scholar ghi IJCAI 2026), TIGER 2606.18312 (chưa thấy venue), FedPDPO 2603.19741, raFLoRA 2602.13486, LA-LoRA 2602.19926 (journal_ref ICLR 2026), bài LREC-COLING 2024 "Revisiting Data Reconstruction Attacks on Real-world Dataset for Federated Natural Language Understanding" (chỉ thấy trong kết quả tìm kiếm, chưa mở trang, chưa biết ID arXiv). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Framework và codebase cho FedLLM | Đã lấp | FedIT 2305.05644, FS-LLM 2309.00363, OpenFedLLM 2402.06954 |
| Giảm chi phí truyền và tính toán ở client | Đã lấp | FedKSeed 2312.06353 (zeroth-order), FedBiOT 2406.17706 (mô hình nén) |
| Benchmark FedLLM với dữ liệu chia theo người dùng thật | Lấp một phần | FedLLM-Bench 2406.04845 (38–747 client, có tập đa ngôn ngữ), FedBiscuit 2407.03038 (preference) |
| Gộp LoRA đúng toán học, rank khác nhau | Đã lấp | FFA-LoRA 2403.12313, HetLoRA 2401.06432, FLoRA 2409.05976, FedSA-LoRA 2410.01463, LoRA-A² 2410.22815, Fed-PLoRA 2602.16936 |
| Personalization và test-time shift | Đã có | FedDPA 2403.19211 |
| Chất lượng dữ liệu client | Đã có | FedDQC 2410.11540 |
| FL đa ngôn ngữ, thành phần ngôn ngữ của client | Lấp một phần | 2603.24242 (abstract không nêu danh sách ngôn ngữ), tập đa ngôn ngữ trong FedLLM-Bench |
| DP trong FL cho LM, triển khai thật | Đã lấp | Gboard 2305.18465, FFA-LoRA (DP), WinFLoRA 2602.01126 (DP không đồng nhất) |
| Gradient inversion văn bản, kể cả trên LoRA | Đã lấp (tiếng Anh) | DAGER 2405.15586, SEER 2306.03013, UTR 2601.17533, MineGrad 2608.01521, FedSpy-LLM 2604.06297; BiSR 2409.00960 cho split learning |
| Poisoning và backdoor tổng quát | Đã lấp | FreqFed 2312.04432, BackdoorIndicator 2405.20862 |
| Phá safety alignment qua FedIT và phòng thủ trên cập nhật LoRA | Đã có | 2406.10630 (ICLR 2025), Safe-FedLLM 2601.07177, Horus 2508.03579 (lọc theo LoRA-A), GAP 2601.00566 (A, B riêng lẻ lành nhưng tích BA độc) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **FL1** | **Gradient inversion trên văn bản tiếng Việt trong FedLLM dùng LoRA.** Chạy lại UTR, DAGER, FedSpy-LLM trên dữ liệu tiếng Việt (ví dụ UIT-VSFC, ViNLI, câu instruction tiếng Việt) với mô hình đa ngữ (Qwen2.5) và mô hình tiếng Việt. Câu hỏi: tiếng Việt bị tách thành nhiều token hơn mỗi âm tiết, có dấu thanh, thì việc suy "token nào có mặt" và sắp thứ tự có khó hơn hay dễ hơn tiếng Anh; tokenizer mở rộng cho tiếng Việt có làm rò rỉ nhiều hơn không | Abstract của UTR chỉ báo trên CoLA, SST-2, Rotten Tomatoes (tiếng Anh); DAGER, MineGrad, FedSpy-LLM không nêu ngôn ngữ ngoài tiếng Anh. Truy vấn (9) chỉ ra embedding inversion đa ngôn ngữ (không phải gradient) và một bài LREC-COLING 2024 nêu câu hỏi cho dữ liệu không phải tiếng Anh (chưa mở trang). Trang arXiv search "federated learning Vietnamese": 0 kết quả. Chưa thấy GIA trên tiếng Việt trong các nguồn đã tra (2026-12-23, truy vấn (2), (6), (9)) | chưa viết |
| **FL2** | **Robustness của các cách gộp heterogeneous-rank.** FLoRA (stacking), HetLoRA, Fed-PLoRA cho phép client chọn rank. Câu hỏi: client độc hại có lợi dụng được rank (khai rank cao để chiếm phần lớn khối xếp chồng, hoặc dùng kiểu GAP lên các module một rank) không; các phòng thủ dựa trên đặc trưng LoRA (Safe-FedLLM, Horus) có còn chạy khi các client có hình dạng adapter khác nhau không | Truy vấn (10) không tìm thấy bài nào nghiên cứu poisoning nhắm vào stacking của FLoRA; GAP nhắm vào cách gộp của FedIT, Horus là phòng thủ chung trên LoRA-A. Abstract của bài safety attack ICLR 2025 và Safe-FedLLM không nói tới rank không đồng nhất (2026-12-23, truy vấn (3), (10)) | chưa viết |
| **FL3** | **So sánh rò rỉ giữa các biến thể LoRA federated.** Cùng một bộ tấn công (UTR, DAGER, MineGrad nếu có code) đo trên LoRA thường, FFA-LoRA (đóng băng A), FedSA-LoRA (chỉ gửi A), FLoRA (stacking), có và không có DP. Mục tiêu: một bảng "biến thể nào rò rỉ ít hơn ở cùng utility" | Các bài biến thể LoRA đánh giá độ chính xác và truyền thông; FFA-LoRA nêu lợi ích cho DP nhưng không đo tấn công theo abstract. Các bài tấn công thử trên LoRA thường. Truy vấn (11) không thấy so sánh trực tiếp FFA-LoRA với FedSA-LoRA dưới GIA (2026-12-23) | chưa viết |
| **FL4** | **Tiếng Việt như client ít tài nguyên trong FL đa ngôn ngữ.** Mô phỏng liên kết gồm client tiếng Anh, Trung, Việt (và vài ngôn ngữ Đông Nam Á), đo độ chênh hiệu năng giữa ngôn ngữ sau khi gộp, thử chính sách trọng số theo ngôn ngữ hoặc client đa ngữ như 2603.24242 gợi ý, kết hợp lọc chất lượng kiểu FedDQC | 2603.24242 thấy client đa ngữ giúp ngôn ngữ ít tài nguyên, nhưng abstract không nêu tiếng Việt. FedLLM-Bench có tập đa ngôn ngữ nhưng abstract không nêu phân bố ngôn ngữ. Truy vấn (6) không ra kết quả FL nào có tiếng Việt (2026-12-23). Cần đọc toàn văn hai bài trên để chắc | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| FL1 GIA trên tiếng Việt | Cao | Thấp–trung bình: chỉ cần tính gradient một bước và chạy tấn công; mô hình 1–7B trên 1 GPU 24–48GB. Dùng dữ liệu công khai, mô phỏng FL tự dựng | **Hướng chính**. Kết quả rõ (rò rỉ nhiều hơn hay ít hơn tiếng Anh), gắn với thế mạnh dữ liệu tiếng Việt của nhóm |
| FL3 So sánh rò rỉ giữa biến thể LoRA | Trung bình–cao | Thấp: tái dùng code tấn công và code FedSA-LoRA, FLoRA, FFA-LoRA có sẵn | Làm cùng FL1 (cùng hạ tầng); FL1 + FL3 gộp thành một bài |
| FL2 Robustness gộp heterogeneous-rank | Cao | Trung bình: cần mô phỏng FedIT vài chục client với LLM 1–3B, nhiều vòng | Đọc toàn văn GAP và Safe-FedLLM trước; chọn mô hình nhỏ để vừa GPU |
| FL4 Tiếng Việt trong FL đa ngôn ngữ | Trung bình | Trung bình: fine-tune LoRA nhiều client, nhiều vòng, mô hình 1–3B | Làm sau, khi đã có hạ tầng FL; nối với vietnamese-llm và llm-fairness-bias |
