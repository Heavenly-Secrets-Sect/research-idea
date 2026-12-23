---
title: "Chủ đề: Lái xe tự động end-to-end"
type: topic
topic: autonomous-driving/end-to-end-driving
status: active
owner:
date: 2026-12-23
---

# Lái xe tự động end-to-end

- **End-to-end autonomous driving (E2E-AD):** một mạng duy nhất đi từ dữ liệu cảm biến (camera, LiDAR) tới quỹ đạo hoặc lệnh điều khiển. Các module perception (nhận biết), prediction (dự đoán chuyển động xe khác) và planning (lập quỹ đạo cho xe mình, gọi là *ego*) được huấn luyện chung, thay vì ghép các module rời bằng luật. Đại diện: UniAD (planning-oriented, các task nối qua query chung), VAD (biểu diễn cảnh dạng vector), rồi các planner dùng diffusion (DiffusionDrive).
- **Đánh giá open-loop và closed-loop:** *open-loop* so quỹ đạo dự đoán với quỹ đạo người lái thật trong log (L2 error, collision rate trên nuScenes); xe không thực sự đi theo quỹ đạo của mô hình nên lỗi không cộng dồn. *Closed-loop* cho mô hình lái trong simulator (CARLA), lỗi nhỏ có thể dẫn tới tai nạn. Năm 2023–2024 nhiều bài chỉ ra open-loop trên nuScenes đánh giá sai: một MLP chỉ dùng *ego status* (vận tốc, gia tốc, lệnh điều hướng), không nhìn ảnh, vẫn ngang các mô hình lớn. Từ đó có NAVSIM (simulation không phản ứng, *non-reactive*), pseudo-simulation (NAVSIM v2) và Bench2Drive (closed-loop theo từng kỹ năng trong CARLA v2).
- **VLM/VLA cho lái xe:** dùng vision-language model (VLM) để mô tả cảnh, suy luận, rồi xuất quỹ đạo; khi mô hình xuất trực tiếp hành động thì gọi là vision-language-action (VLA). Ví dụ DriveLM (Graph VQA), DriveVLM (hệ kép VLM + pipeline cổ điển), EMMA (Gemini xuất quỹ đạo dạng text), AutoVLA, Alpamayo-R1 (chuỗi suy luận nhân quả + RL).
- **Driving world model:** mô hình sinh video hoặc occupancy tương lai theo hành động, dùng làm simulator học được, sinh dữ liệu hiếm hoặc làm reward (GAIA-1, GenAD, Vista, OccWorld, Copilot4D).
- **Long-tail và an toàn:** tình huống hiếm (dưới 0.03% thời gian lái theo WOD-E2E) mà dữ liệu imitation learning gần như không có; các benchmark 2025–2026 (WOD-E2E, HiDrive) tập trung vào đây.

**Phạm vi:** chủ đề này xét hệ lái **end-to-end cho ô tô**: kiến trúc planner, giao thức đánh giá, VLM/VLA và world model **dùng cho lái xe**. VLA tổng quát cho robot thao tác (OpenVLA, π0, LIBERO) thuộc [vision-language-action](../../embodied-ai/vision-language-action/README.md). Mô hình sinh video tổng quát và benchmark vật lý thuộc [video-generation](../../generative-vision/video-generation/README.md); ở đây chỉ giữ world model có điều kiện hành động lái. Tái dựng cảnh bằng 3D Gaussian Splatting chỉ nhắc khi dùng làm công cụ đánh giá (pseudo-simulation).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, OpenAlex). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue lấy từ comment trên trang arXiv, trừ khi ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Kiến trúc | [UniAD, arXiv 2212.10156](https://arxiv.org/abs/2212.10156) (CVPR 2023, Best Paper; comment arXiv ghi "award candidate", giải thưởng theo kết quả tìm kiếm: thông báo SenseTime và README dự án) | Gộp toàn bộ task lái (tracking, mapping, motion forecasting, occupancy, planning) vào một mạng, các task nối với nhau qua query chung và đều phục vụ planning. Thử trên nuScenes |
| Kiến trúc | [VAD, arXiv 2303.12077](https://arxiv.org/abs/2303.12077) (ICCV 2023) | Biểu diễn cảnh hoàn toàn dạng vector (agent motion, map element) làm ràng buộc cho planning. VAD-Base giảm collision rate trung bình 29.0% và nhanh hơn 2.5 lần; VAD-Tiny nhanh tới 9.3 lần |
| Kiến trúc | [VADv2, arXiv 2402.13243](https://arxiv.org/abs/2402.13243) (ICLR 2026) | Planning xác suất: rời rạc hóa không gian hành động thành planning vocabulary, xuất phân phối trên các token. Dẫn đầu CARLA Town05 và Bench2Drive (theo abstract), có đánh giá trên NAVSIM |
| Kiến trúc | [DriveTransformer, arXiv 2503.07656](https://arxiv.org/abs/2503.07656) (ICLR 2025) | Bỏ thứ tự tuần tự perception→prediction→planning: các query chạy song song, tương tác trực tiếp với feature cảm biến thưa, xử lý streaming. SOTA trên Bench2Drive và nuScenes theo abstract |
| Kiến trúc | [DiffusionDrive, arXiv 2411.15139](https://arxiv.org/abs/2411.15139) (CVPR 2025, Highlight) | Truncated diffusion bắt đầu từ các anchor đa mode, chỉ cần 2 bước denoise (giảm 10 lần). 88.1 PDMS trên NAVSIM với ResNet-34, 45 FPS trên RTX 4090 |
| Kiến trúc (CARLA) | [Hidden Biases of E2E Driving Models (TF++), arXiv 2306.07957](https://arxiv.org/abs/2306.07957) (ICCV 2023) | Chỉ ra hai bias lặp lại ở hầu hết phương pháp SOTA trên CARLA: bám target point để hồi phục ngang, và lấy trung bình waypoint đa mode để giảm tốc. TF++ đứng đầu Longest6 và LAV, hơn 11 driving score |
| Phê bình open-loop | [AD-MLP, arXiv 2305.10430](https://arxiv.org/abs/2305.10430) (arXiv 2023, technical report, chưa thấy venue) | MLP chỉ nhận trạng thái ego (quỹ đạo quá khứ, vận tốc), không dùng camera hay LiDAR, đạt planning ngang phương pháp dựa trên perception trên nuScenes, L2 thấp hơn khoảng 20%. Phương pháp có perception vẫn hơn ở collision rate |
| Phê bình open-loop | [Is Ego Status All You Need?, arXiv 2312.03031](https://arxiv.org/abs/2312.03031) (CVPR 2024) | nuScenes quá đơn giản nên mô hình có ego status gần như bỏ qua perception. Metric hiện có không đánh giá đủ; đề xuất metric bám đường và baseline không cần nhãn perception vẫn cạnh tranh |
| Benchmark | [NAVSIM, arXiv 2406.15349](https://arxiv.org/abs/2406.15349) (NeurIPS 2024 Datasets and Benchmarks) | Simulation non-reactive trên BEV trong thời gian ngắn, tính metric như progress, time-to-collision. Tương quan với closed-loop tốt hơn displacement error. Cuộc thi CVPR 2024: 143 đội, 463 bài nộp; TransFuser đơn giản ngang UniAD |
| Benchmark | [Pseudo-Simulation (NAVSIM v2), arXiv 2506.04218](https://arxiv.org/abs/2506.04218) (CoRL 2025) | Thêm quan sát tổng hợp bằng 3D Gaussian Splatting quanh trạng thái tương lai có thể xảy ra, đánh trọng số theo độ gần với hành vi của xe. Tương quan với closed-loop R²=0.8, so với 0.7 của cách open-loop tốt nhất |
| Benchmark | [Bench2Drive, arXiv 2406.03877](https://arxiv.org/abs/2406.03877) (NeurIPS 2024 Datasets and Benchmarks) | Closed-loop theo từng kỹ năng trong CARLA v2: dữ liệu huấn luyện chuẩn 2 triệu frame từ 13.638 clip, 44 kịch bản tương tác, 23 thời tiết, 12 town; đánh giá trên 220 route. Giải quyết việc mỗi bài tự thu dữ liệu riêng |
| Benchmark | [Think2Drive, arXiv 2402.16720](https://arxiv.org/abs/2402.16720) (ECCV 2024) | Model-based RL với world model latent để huấn luyện planner trong CARLA v2; đạt mức chuyên gia sau 3 ngày trên 1 GPU A6000. Đề xuất CornerCase-Repository và metric cân bằng hơn |
| Benchmark long-tail | [WOD-E2E, arXiv 2510.26125](https://arxiv.org/abs/2510.26125) (arXiv 2025, chưa thấy venue) | 4.021 đoạn (khoảng 12 giờ) chọn lọc cho tình huống long-tail tần suất dưới 0.03%, 8 camera. Metric open-loop mới Rater Feedback Score (RFS) so quỹ đạo với nhãn ưa thích do người chấm |
| Benchmark long-tail | [HiDrive, arXiv 2605.09972](https://arxiv.org/abs/2605.09972) (arXiv 2026, chưa thấy venue) | Cho rằng benchmark open-loop và closed-loop hiện có đã bão hòa. Closed-loop mới với vật thể hiếm, đánh giá tuân thủ luật, suy luận đạo đức, xử lý khẩn cấp |
| Khoảng cách OL-CL | [BridgeSim, arXiv 2604.10856](https://arxiv.org/abs/2604.10856) (arXiv 2026, chưa thấy venue) | Policy điểm cao open-loop thất bại khi closed-loop vì Observational Domain Shift (phục hồi được bằng adaptation) và Objective Mismatch (nguyên nhân chính). Đề xuất test-time adaptation |
| VLM/VLA | [DriveLM, arXiv 2312.14150](https://arxiv.org/abs/2312.14150) (ECCV 2024, Oral) | Graph VQA: chuỗi câu hỏi perception→prediction→planning có cấu trúc đồ thị. Dữ liệu trên nuScenes và CARLA; DriveLM-Agent lợi rõ khi zero-shot với vật thể hoặc cấu hình cảm biến chưa thấy |
| VLM/VLA | [DriveVLM, arXiv 2402.12289](https://arxiv.org/abs/2402.12289) (CoRL 2024; venue theo OpenAlex: PMLR v270) | VLM mô tả, phân tích cảnh, lập kế hoạch phân cấp. DriveVLM-Dual ghép với pipeline cổ điển để bù yếu kém về không gian và chi phí tính toán; đã thử trên xe sản xuất |
| VLM/VLA | [LMDrive, arXiv 2312.07488](https://arxiv.org/abs/2312.07488) (CVPR 2024; venue theo OpenAlex) | Lái closed-loop theo lệnh ngôn ngữ tự nhiên. Công bố khoảng 64K clip instruction-following và benchmark LangAuto |
| VLM/VLA | [EMMA, arXiv 2410.23262](https://arxiv.org/abs/2410.23262) (TMLR) | Dựa trên MLLM kiểu Gemini, biểu diễn mọi input không phải cảm biến và output (quỹ đạo, vị trí 3D) bằng text. SOTA motion planning trên nuScenes, cạnh tranh trên WOMD; co-training nhiều task cùng có lợi |
| VLM/VLA | [AutoVLA, arXiv 2506.13757](https://arxiv.org/abs/2506.13757) (NeurIPS 2025) | Token hóa quỹ đạo thành hành động rời rạc khả thi; SFT với hai chế độ nghĩ nhanh (chỉ quỹ đạo) và chậm (CoT); GRPO để bớt suy luận thừa. Thử trên nuPlan, nuScenes, Waymo, CARLA |
| VLM/VLA | [Alpamayo-R1, arXiv 2511.00088](https://arxiv.org/abs/2511.00088) (arXiv 2025, chưa thấy venue) | Dữ liệu Chain of Causation, Cosmos-Reason + decoder quỹ đạo diffusion, SFT rồi RL. Planning tốt hơn tới 12% ở ca khó, giảm 35% close encounter khi closed-loop; RL tăng chất lượng suy luận 45% và độ nhất quán suy luận–hành động 37%. Trọng số mở |
| VLM/VLA | [Bench2Drive-VL, arXiv 2604.01259](https://arxiv.org/abs/2604.01259) (arXiv 2026, chưa thấy venue) | Đưa đánh giá VLM lái xe sang closed-loop: DriveCommenter sinh QA bám hành vi cho mọi tình huống CARLA, kể cả lệch làn, ra khỏi đường; giao diện cắm VLM trực tiếp vào Bench2Drive |
| World model | [GAIA-1, arXiv 2309.17080](https://arxiv.org/abs/2309.17080) (arXiv 2023, technical report, chưa thấy venue) | World model sinh video lái từ video, text, hành động; mô hình hóa như dự đoán token tiếp theo, điều khiển được hành vi ego và đặc điểm cảnh |
| World model | [GenAD, arXiv 2403.09630](https://arxiv.org/abs/2403.09630) (CVPR 2024, Highlight) | Video prediction quy mô lớn, dữ liệu web hơn 2000 giờ (OpenDV) kèm mô tả text; zero-shot sang dataset lái chưa thấy, chuyển được thành mô hình có điều kiện hành động hoặc planner |
| World model | [Vista, arXiv 2405.17398](https://arxiv.org/abs/2405.17398) (NeurIPS 2024) | World model độ phân giải cao, điều khiển từ lệnh cấp cao tới quỹ đạo, góc lái, tốc độ. Hơn mô hình lái tốt nhất 55% FID và 27% FVD; dùng chính Vista làm reward đánh giá hành động không cần ground truth |
| World model | [Copilot4D, arXiv 2311.01017](https://arxiv.org/abs/2311.01017) (ICLR 2024) | Token hóa point cloud bằng VQVAE rồi dự đoán tương lai bằng discrete diffusion. Giảm Chamfer distance hơn 65% (1s) và hơn 50% (3s) trên nuScenes, KITTI Odometry, Argoverse2 |
| World model | [OccWorld, arXiv 2311.16038](https://arxiv.org/abs/2311.16038) (ECCV 2024, theo kết quả tìm kiếm: PDF trên trang ECVA; arXiv không ghi) | World model trong không gian 3D occupancy, transformer kiểu GPT sinh token cảnh và ego; planning cạnh tranh trên nuScenes mà không cần nhãn instance và map |
| Giao thông hỗn hợp | [HetroD, arXiv 2602.03447](https://arxiv.org/abs/2602.03447) (ICRA 2026) | Dataset drone cho giao thông hỗn hợp, hơn 65.4k quỹ đạo, 70% là người đi bộ, xe đạp, xe máy (VRU). Mô hình prediction và planning SOTA không dự đoán được di chuyển ngang của VRU, kém ở cảnh dày đặc. Abstract không nêu quốc gia thu dữ liệu |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Is Ego Status All You Need?, arXiv 2312.03031 (CVPR 2024).** Bài phê bình đánh giá rõ ràng, code mở, rẻ để tái lập. Khung phương pháp cho E2E2 (kiểm tra shortcut ego status trên benchmark mới).
2. **NAVSIM, arXiv 2406.15349 (NeurIPS 2024 D&B) cùng pseudo-simulation 2506.04218 (CoRL 2025).** Benchmark chuẩn hiện tại, chạy được không cần simulator closed-loop nặng; nền đo cho E2E1 và E2E2.
3. **Alpamayo-R1, arXiv 2511.00088.** VLA lái xe có trọng số mở và chuỗi suy luận tường minh; đối tượng tự nhiên cho E2E3 (suy luận có thật sự quyết định hành động không). Chưa có venue, cần đọc toàn văn để biết yêu cầu phần cứng.

## Liên hệ với chủ đề khác
- [vision-language-action](../../embodied-ai/vision-language-action/README.md): VLA tổng quát cho robot. Ranh giới: VLA xuất quỹ đạo xe thuộc chủ đề này. Action tokenization của AutoVLA gần với các bài ở đó.
- [video-generation](../../generative-vision/video-generation/README.md): driving world model (GAIA-1, Vista) là trường hợp riêng của video generation có điều kiện hành động; benchmark vật lý ở đó dùng được để kiểm tra world model lái.
- [gaussian-splatting](../../3d-vision/gaussian-splatting/README.md): pseudo-simulation dùng 3DGS để sinh quan sát tổng hợp.
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): VLM lái xe mô tả sai vật thể là một dạng hallucination có hậu quả an toàn.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): GRPO trong AutoVLA, RL trong Alpamayo-R1; câu hỏi CoT faithfulness dùng lại cho E2E3.
- [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md): nhận biết vật thể hiếm (long-tail) cần perception open-vocabulary.
