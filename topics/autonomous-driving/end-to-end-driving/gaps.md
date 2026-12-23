---
title: Gap của lái xe tự động end-to-end
type: gap-analysis
topic: autonomous-driving/end-to-end-driving
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: lái xe tự động end-to-end

**Phạm vi đã tra (2026-12-23):** 8 lần web search: (1) "end-to-end autonomous driving benchmark 2026 arXiv closed-loop long-tail VLA NAVSIM Bench2Drive", (2) "Vietnam motorbike dense traffic driving dataset trajectory prediction autonomous driving Southeast Asia", (3) "Vietnamese driving vision-language dataset traffic VQA arXiv 2025 2026 Vietnam roads", (4) "CVPR 2023 best paper award Planning-oriented Autonomous Driving UniAD", (5) "OccWorld ECCV 2024 DriveDreamer ECCV 2024 SparseDrive ICRA 2025 accepted", (6) "ego status MLP blind baseline NAVSIM PDMS OR WOD-E2E Rater Feedback Score shortcut perception-free baseline", (7) "driving VLA chain-of-thought reasoning faithfulness counterfactual intervention trajectory 2025 2026", (8) "multilingual language instructions autonomous driving VLA non-English instruction robustness LangAuto benchmark". Kiểm tra ID, tên, comment venue của mọi bài arXiv trong README và bảng dưới qua arXiv API; venue của DriveVLM, LMDrive, OmniDrive kiểm tra qua OpenAlex (DBLP chặn truy cập tự động hôm đó). Chỉ đọc abstract, chưa đọc toàn văn. Chưa xác minh được venue nên không đưa vào bảng chính: DriveDreamer 2309.09777, SparseDrive 2405.19620, Hydra-MDP 2406.06978 (giải nhất NAVSIM challenge CVPR 2024 theo comment arXiv), CarLLaVA 2406.10165 (giải CARLA Challenge 2024 theo comment arXiv). OmniDrive 2405.01533 có venue CVPR 2025 theo OpenAlex nhưng không đưa vào bảng vì đủ dòng. Chỉ thấy trong kết quả tìm kiếm, chưa mở trang: Fail2Drive và Longest6 v2 (trích trong BLUE 2606.08684, EMNLP 2026), một bộ dữ liệu quỹ đạo xe ở Việt Nam do UIT công bố tại VNICT 2023 (trang tin UIT không ghi tên, kích thước, cách truy cập), bộ ảnh CCTV ở Đà Nẵng (23.364 ảnh, cho detection, tạp chí CMC), task VLSP 2025 MLQA-TSR (hỏi đáp luật giao thông trên ảnh biển báo). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Kiến trúc E2E thống nhất perception–prediction–planning | Đã lấp | UniAD 2212.10156, VAD 2303.12077, VADv2 2402.13243, DriveTransformer 2503.07656, DiffusionDrive 2411.15139 |
| Open-loop nuScenes có đánh giá đúng không | Đã lấp, kết quả âm | AD-MLP 2305.10430, Ego Status 2312.03031 (CVPR 2024); NAVSIM 2406.15349 ghi policy "blind" chỉ nhìn quỹ đạo quá khứ đạt SOTA ở frame dễ nhưng thua ở cảnh khó (theo kết quả tìm kiếm (6), trích từ bản html NAVSIM) |
| Benchmark tương quan tốt hơn với closed-loop | Đã có | NAVSIM 2406.15349, pseudo-simulation 2506.04218 (R²=0.8), Bench2Drive 2406.03877, BridgeSim 2604.10856 (giải thích OL-CL gap) |
| Benchmark long-tail và an toàn | Đã có, mới | WOD-E2E 2510.26125 (RFS), HiDrive 2605.09972, Think2Drive/CornerCase-Repository 2402.16720 |
| VLM/VLA xuất quỹ đạo | Đã lấp | DriveLM 2312.14150, DriveVLM 2402.12289, LMDrive 2312.07488, EMMA 2410.23262, AutoVLA 2506.13757, Alpamayo-R1 2511.00088 |
| Suy luận của VLA lái xe có trung thực, có quyết định hành động không | Đã có, rất sôi động 2026 | [Is VLA Reasoning Faithful?, 2605.17268](https://arxiv.org/abs/2605.17268) (CVPR 2026 Workshop DriveX, non-archival): trên 300 lần suy luận của Alpamayo-R1-10B, độ trung thực suy luận 42.5%, nhất quán suy luận–hành động 48.3%. [Clutch, 2612.06901](https://arxiv.org/abs/2612.06901): trên 6 VLA, CoT giúp khi xe phải hành động, hại khi nên đi thẳng. [Reasoning-Action Coupling, 2610.30953](https://arxiv.org/abs/2610.30953): đổi nghĩa suy luận làm quỹ đạo đổi ít so với che camera. [VLADriveBench, 2606.12706](https://arxiv.org/abs/2606.12706). [CF-VLA, 2512.24426](https://arxiv.org/abs/2512.24426). Ba bài cuối chưa thấy venue |
| Độ bền với lệnh ngôn ngữ trong lái xe | Lấp một phần (tiếng Anh) | [ICR-Drive, 2604.05378](https://arxiv.org/abs/2604.05378) (CVPR 2026 Workshops, theo journal-ref arXiv): lệnh tương đương nghĩa nhưng diễn đạt khác trên LangAuto. Với VLA thao tác robot (không phải lái xe): [2606.11906](https://arxiv.org/abs/2606.11906) (ACL 2026) dịch LIBERO sang 10 ngôn ngữ, theo kết quả tìm kiếm success rate giảm 30–50% so với tiếng Anh; [2606.15714](https://arxiv.org/abs/2606.15714) (chưa thấy venue) |
| Driving world model | Đã lấp | GAIA-1 2309.17080, GenAD 2403.09630, Vista 2405.17398, Copilot4D 2311.01017, OccWorld 2311.16038 |
| Giao thông hỗn hợp nhiều xe máy, người đi bộ | Lấp một phần | HetroD 2602.03447 (ICRA 2026, drone, 70% quỹ đạo là VRU); planner SOTA kém ở di chuyển ngang của VRU |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **E2E1** | **Bộ đánh giá open-loop cho giao thông xe máy dày đặc ở Việt Nam.** Vài trăm clip dashcam (camera trước, có tốc độ và hướng từ GPS điện thoại) ở nút giao, đường hẹp, xe máy lách, đi ngược chiều. Nhãn kiểu RFS của WOD-E2E: người chấm cho điểm vài quỹ đạo ứng viên thay vì lấy một quỹ đạo log làm chuẩn. Dùng để đo planner E2E và VLA đã công bố (zero-shot) | HetroD cho thấy planner SOTA kém với VRU dày đặc, nhưng là dữ liệu drone và abstract không ghi quốc gia. Abstract của WOD-E2E và NAVSIM không nêu nơi thu dữ liệu; cần đọc toàn văn để biết có cảnh Đông Nam Á không. Chưa thấy dataset E2E hoặc VQA lái xe từ đường phố Việt Nam được công bố trong các nguồn đã tra; chỉ thấy dữ liệu detection CCTV và một dataset quỹ đạo UIT chưa rõ (search 2026-12-23, truy vấn (2), (3)) | chưa viết |
| **E2E2** | **Shortcut ego status trên benchmark long-tail và trong VLA.** Chạy baseline "blind" (chỉ ego status, lệnh điều hướng) trên WOD-E2E (RFS) và NAVSIM v2 phần khó; với VLA kiểu EMMA đưa ego status vào prompt dạng text, so điểm khi che ảnh, khi xóa ego status | Ego Status (CVPR 2024) và AD-MLP chỉ làm trên nuScenes; NAVSIM ghi policy blind thua ở cảnh khó. Chưa thấy số RFS của baseline chỉ dùng ego status trên WOD-E2E trong các nguồn đã tra (search 2026-12-23, truy vấn (6)); cần đọc bảng baseline toàn văn WOD-E2E và leaderboard trước khi kết luận. Phần "che camera" trùng một phần với 2610.30953 (họ so che camera với đổi suy luận, không xét ego status theo abstract) | chưa viết |
| **E2E3** | **Lệnh và suy luận tiếng Việt cho VLA lái xe.** Dịch lệnh LangAuto (LMDrive) hoặc câu hỏi của Bench2Drive-VL sang tiếng Việt (có biến thể không dấu, cách nói địa phương "quẹo", "rẽ", "tấp vào lề"), đo thay đổi route completion và tần suất vi phạm; kết hợp phép thử counterfactual kiểu 2610.30953 để xem quỹ đạo có "nghe" lệnh tiếng Việt không | ICR-Drive làm độ bền diễn đạt chỉ trong tiếng Anh; nghiên cứu đa ngôn ngữ (2606.11906, ACL 2026) làm trên VLA thao tác robot, không phải lái xe. Chưa thấy đánh giá lệnh ngoài tiếng Anh cho VLA lái xe trong các nguồn đã tra (search 2026-12-23, truy vấn (8)) | chưa viết |
| **E2E4** | **World model lái xe có sinh đúng động học xe máy dày đặc không.** Cho Vista hoặc GenAD (trọng số mở) sinh tiếp clip dashcam Việt Nam, đo số lượng và quỹ đạo xe máy (dùng detector + tracker) so với video thật; xem world model có làm "biến mất" hoặc làm "đông cứng" xe máy không | Vista và GenAD báo FID, FVD và zero-shot sang dataset chưa thấy, nhưng từ abstract không thấy đo theo loại tác tử hay theo mật độ VRU. Chưa thấy đánh giá world model lái xe cho giao thông hỗn hợp nhiều xe máy trong các nguồn đã tra (search 2026-12-23, truy vấn (1), (2)); chưa tra riêng nhánh này nên mức chắc chắn thấp | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| E2E1 Bộ đánh giá xe máy Việt Nam | Cao | Trung bình: quay dashcam và gán nhãn ưa thích quỹ đạo tốn người hơn GPU; inference planner mở cần 1 GPU 24GB. Khó nhất là căn chỉnh camera với giả định của từng planner (nhiều planner cần 6–8 camera và LiDAR, nên giới hạn ở planner chỉ dùng camera trước và VLA) | **Hướng chính** nếu có người thu dữ liệu; dùng lại cho E2E3 và E2E4. Hỏi nhóm UIT về dataset quỹ đạo VNICT 2023 trước |
| E2E2 Shortcut ego status | Trung bình | Thấp: huấn luyện MLP nhỏ, chạy CPU hoặc 1 GPU; cần quyền tải WOD-E2E (giấy phép Waymo) | **Làm trước**: nhanh, kết quả rõ dù dương hay âm. Đọc toàn văn WOD-E2E và NAVSIM v2 để chắc chưa ai làm |
| E2E3 Lệnh tiếng Việt cho VLA lái xe | Trung bình–cao | Trung bình: CARLA closed-loop cần GPU có hiển thị và nhiều giờ chạy mỗi route set; LMDrive cần GPU khoảng 24GB trở lên (chưa kiểm tra) | Bắt đầu bằng Bench2Drive-VL phần QA (rẻ hơn closed-loop đầy đủ); nối với vision-language-action |
| E2E4 World model với xe máy | Trung bình | Trung bình–cao: Vista sinh video độ phân giải cao, inference chậm; cần dữ liệu từ E2E1 | Để sau E2E1; đọc kỹ benchmark vật lý trong video-generation trước |
