---
title: "Chủ đề: Vision-language-action model cho robot"
type: topic
topic: embodied-ai/vision-language-action
status: active
owner:
date: 2026-12-23
---

# Vision-language-action model cho robot

- **Vision-language-action model (VLA):** mô hình nhận ảnh camera và câu lệnh ngôn ngữ, xuất trực tiếp hành động điều khiển robot. Thường xây từ một vision-language model (VLM, mô hình hiểu ảnh và văn bản) đã tiền huấn luyện, rồi huấn luyện tiếp trên dữ liệu robot. RT-2 (2023) đặt tên cho nhóm này.
- **Action head và action tokenization:** cách biến hành động liên tục (vị trí, góc khớp, độ mở tay kẹp) thành đầu ra của mô hình. Hai hướng chính: rời rạc hóa thành token để mô hình tự hồi quy (autoregressive) sinh như văn bản (binning từng chiều, FAST dùng biến đổi cosin rời rạc DCT, OAT học tokenizer có thứ tự), hoặc dùng head liên tục (regression L1, diffusion, flow matching như π0). *Action chunking* là dự đoán một đoạn nhiều bước hành động một lần.
- **Dữ liệu và benchmark:** dữ liệu robot thật gom từ nhiều phòng lab (Open X-Embodiment, DROID). Benchmark mô phỏng phổ biến là LIBERO và SimplerEnv. Từ cuối 2025 có các bản nhiễu loạn (LIBERO-PRO, LIBERO-Plus) cho thấy điểm LIBERO cao phần lớn do học thuộc.
- **World model cho robot:** mô hình sinh video có điều kiện hành động, dùng để sinh dữ liệu tổng hợp, đánh giá policy thay cho chạy robot thật, hoặc lập kế hoạch.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, trang arXiv abs và arXiv API). Chỉ đọc abstract, trừ hai bài đa ngôn ngữ (2606.11906, 2606.15714) có mở bản HTML để xem danh sách ngôn ngữ và bảng kết quả. Chưa đọc toàn văn bài nào. Mọi arXiv ID trong bảng đã được đối chiếu tiêu đề và ngày nộp trên trang abs. Số liệu là số tác giả tự báo cáo, lấy từ abstract trừ khi ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Nền tảng | [RT-2, arXiv 2307.15818](https://arxiv.org/abs/2307.15818) (2023) | Co-fine-tune VLM trên dữ liệu robot và dữ liệu web, biểu diễn hành động thành token văn bản. 6k lượt thử đánh giá; tổng quát hóa tốt hơn với vật thể mới và lệnh không có trong dữ liệu robot |
| Dữ liệu | [Open X-Embodiment, arXiv 2310.08864](https://arxiv.org/abs/2310.08864) (2023); [DROID, arXiv 2403.12945](https://arxiv.org/abs/2403.12945) (2024) | OXE: 22 robot, 21 tổ chức, 527 kỹ năng (160266 tác vụ); RT-X có positive transfer giữa robot. DROID: 76k quỹ đạo (350 giờ), 564 cảnh, 84 tác vụ, 50 người thu ở Bắc Mỹ, châu Á, châu Âu |
| VLA mở | [Octo, arXiv 2405.12213](https://arxiv.org/abs/2405.12213) (2024); [OpenVLA, arXiv 2406.09246](https://arxiv.org/abs/2406.09246) (2024) | Octo: transformer policy học 800k quỹ đạo OXE, fine-tune trên GPU phổ thông trong vài giờ. OpenVLA: 7B (Llama 2 + DINOv2 + SigLIP), 970k demo; hơn RT-2-X (55B) 16.5% tuyệt đối trên 29 tác vụ; fine-tune được bằng LoRA trên GPU phổ thông |
| Flow matching | [π0, arXiv 2410.24164](https://arxiv.org/abs/2410.24164) (RSS 2025); [π0.5, arXiv 2504.16054](https://arxiv.org/abs/2504.16054) (2025) | π0: action head flow matching trên VLM, dữ liệu nhiều loại robot (một tay, hai tay, di động). π0.5: co-train dữ liệu nhiều robot, dự đoán subtask, dữ liệu web; dọn bếp, phòng ngủ trong nhà hoàn toàn mới |
| Mô hình công nghiệp | [GR00T N1, arXiv 2503.14734](https://arxiv.org/abs/2503.14734) (2025); [Gemini Robotics, arXiv 2503.20020](https://arxiv.org/abs/2503.20020) (2025) | GR00T N1: kiến trúc hai hệ (VLM "System 2" + diffusion transformer "System 1"), mở trọng số, học từ dữ liệu robot thật, video người và dữ liệu tổng hợp. Gemini Robotics: đóng, xây trên Gemini 2.0; học tác vụ ngắn mới từ 100 demo. Theo kết quả tìm kiếm (trang NVIDIA, Hugging Face, chưa có bài arXiv riêng): đã có GR00T N1.5, N1.6 (3B) và N1.7 |
| Action tokenization | [FAST, arXiv 2501.09747](https://arxiv.org/abs/2501.09747) (2025); [OAT, arXiv 2602.04215](https://arxiv.org/abs/2602.04215) (2026) | FAST: tokenizer dựa trên DCT; binning từng chiều thất bại với dữ liệu tần số cao; FAST+ học trên 1M quỹ đạo; ghép với π0 thì ngang VLA diffusion, giảm thời gian huấn luyện tới 5 lần. OAT: ba yêu cầu (nén cao, giải mã được hoàn toàn, thứ tự trái sang phải); hơn 20 tác vụ, hơn các tokenizer trước và baseline diffusion |
| Công thức fine-tune | [OpenVLA-OFT, arXiv 2502.19645](https://arxiv.org/abs/2502.19645) (RSS 2025) | Parallel decoding, action chunking, hành động liên tục, loss L1. LIBERO trung bình 4 suite từ 76.5% lên 97.1%, throughput tăng 26 lần |
| VLA nhỏ | [TinyVLA, arXiv 2409.12514](https://arxiv.org/abs/2409.12514) (2024); [SmolVLA, arXiv 2506.01844](https://arxiv.org/abs/2506.01844) (2025); [VLA-Adapter, arXiv 2509.09372](https://arxiv.org/abs/2509.09372) (2025) | TinyVLA: bỏ giai đoạn tiền huấn luyện robot, gắn diffusion policy decoder. SmolVLA: huấn luyện trên một GPU, chạy được trên GPU phổ thông hoặc CPU, dùng dữ liệu cộng đồng từ robot giá rẻ; ngang VLA lớn gấp 10 lần. VLA-Adapter: backbone 0.5B, không tiền huấn luyện robot, huấn luyện 8 giờ trên một GPU phổ thông |
| Nén, tăng tốc | [Survey Efficient VLA, arXiv 2510.24795](https://arxiv.org/abs/2510.24795) (TPAMI); [SQAP-VLA, arXiv 2509.09090](https://arxiv.org/abs/2509.09090) (2025) | Survey chia ba trụ: thiết kế mô hình (gồm nén), huấn luyện, thu dữ liệu. SQAP-VLA: quantization và token pruning không cộng dồn đơn giản; thiết kế chung, không cần huấn luyện; tăng tốc 1.93 lần, success rate trung bình tăng tới 4.5% |
| RL cho VLA | [SimpleVLA-RL, arXiv 2509.09674](https://arxiv.org/abs/2509.09674) (2025); [π\*0.6 / RECAP, arXiv 2511.14759](https://arxiv.org/abs/2511.14759) (2025) | SimpleVLA-RL: RL trên veRL cho OpenVLA-OFT; SoTA LIBERO, hơn π0 trên RoboTwin 1.0 và 2.0; hiện tượng "pushcut" (policy tìm ra kiểu hành động mới). RECAP: RL có điều kiện advantage, dùng demo, dữ liệu on-policy và can thiệp của người; tác vụ khó nhất tăng hơn gấp đôi throughput, giảm khoảng một nửa tỉ lệ lỗi |
| Benchmark | [LIBERO, arXiv 2306.03310](https://arxiv.org/abs/2306.03310) (2023); [SimplerEnv, arXiv 2405.05941](https://arxiv.org/abs/2405.05941) (2024); [RoboArena, arXiv 2506.18123](https://arxiv.org/abs/2506.18123) (2025) | LIBERO: 4 suite, 130 tác vụ, có demo người. SIMPLER: môi trường mô phỏng cho các setup robot thật phổ biến; tương quan mạnh giữa điểm mô phỏng và điểm thật. RoboArena: đánh giá thật phân tán, mù đôi theo cặp ở 7 cơ sở học thuật trên nền DROID; hơn 600 episode, 7 policy |
| Benchmark bị thổi phồng | [LIBERO-PRO, arXiv 2510.03827](https://arxiv.org/abs/2510.03827) (2025); [LIBERO-Plus, arXiv 2510.13626](https://arxiv.org/abs/2510.13626) (2025; kết quả tìm kiếm ghi CVPR 2026 với tên "A Progressive Robustness Benchmark...", trang arXiv không ghi venue) | LIBERO-PRO: trên 90% ở LIBERO chuẩn nhưng **0.0%** ở thiết lập tổng quát; mô hình vẫn gắp khi đổi vật thể, đầu ra không đổi khi lệnh bị hỏng hoặc là token rác. LIBERO-Plus: 7 chiều nhiễu; từ 95% xuống dưới 30%, nhạy nhất với góc camera và trạng thái đầu của robot; **mô hình gần như bỏ qua lệnh ngôn ngữ** |
| Đa ngôn ngữ | [When Does Language Matter?, arXiv 2606.11906](https://arxiv.org/abs/2606.11906) (ACL 2026); [Beyond English, arXiv 2606.15714](https://arxiv.org/abs/2606.15714) (2026) | 2606.11906: dịch LIBERO sang 10 ngôn ngữ, **có tiếng Việt** (bản HTML); success rate giảm 30–50% với lệnh không phải tiếng Anh; độ nhạy ngôn ngữ khác nhau theo từng bước; chỉ mô phỏng, dịch bằng Google Translate rồi người kiểm tra. 2606.15714: Trung, Pháp, Nga, Ả Rập (không có tiếng Việt), có thử code-switching; LIBERO và SimplerEnv; đề xuất MPCA (căn chỉnh theo thành phần chính) |
| World model | [DreamGen, arXiv 2505.12705](https://arxiv.org/abs/2505.12705) (2025); [V-JEPA 2, arXiv 2506.09985](https://arxiv.org/abs/2506.09985) (2025) | DreamGen: video world model sinh "neural trajectory", gán hành động giả bằng latent action model hoặc inverse dynamics; humanoid làm 22 hành vi mới chỉ từ dữ liệu teleop một tác vụ. V-JEPA 2: tiền huấn luyện trên hơn 1 triệu giờ video; V-JEPA 2-AC hậu huấn luyện trên dưới 62 giờ video DROID, gắp đặt zero-shot trên Franka ở hai lab |
| World model đánh giá policy | [Ctrl-World, arXiv 2510.10125](https://arxiv.org/abs/2510.10125) (2025; kết quả tìm kiếm ghi ICLR 2026); [WorldArena, arXiv 2602.08971](https://arxiv.org/abs/2602.08971) (2026); [dWorldEval, arXiv 2604.22152](https://arxiv.org/abs/2604.22152) (2026) | Ctrl-World: world model đa góc nhìn học trên DROID, xếp hạng policy không cần chạy thật, SFT bằng quỹ đạo tưởng tượng tăng success 44.7%. WorldArena: 14 mô hình; **chất lượng hình ảnh cao không kéo theo năng lực tác vụ**. dWorldEval: discrete diffusion, token tiến độ để tự xác định thành công; hơn WorldEval, Ctrl-World, WorldGym trên LIBERO, RoboTwin và robot thật |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **When Does Language Matter?, arXiv 2606.11906 (ACL 2026).** Đã có tiếng Việt trong 10 ngôn ngữ, có bảng success rate từng suite. Là điểm xuất phát trực tiếp cho VLA1 và VLA2. Cần đọc toàn văn để biết giao thức dịch và code có công khai không.
2. **LIBERO-Plus, arXiv 2510.13626.** Khung nhiễu 7 chiều, nêu phát hiện "bỏ qua ngôn ngữ" mâu thuẫn bề ngoài với 2606.11906. Dùng làm thước đo cho VLA2, VLA3.
3. **VLA-Adapter, arXiv 2509.09372** (hoặc SmolVLA 2506.01844). Huấn luyện được trên một GPU phổ thông. Là backbone thực tế cho mọi thí nghiệm của nhóm.

## Liên hệ với chủ đề khác
- [video-generation](../../generative-vision/video-generation/README.md): world model sinh video và đánh giá tính vật lý. WorldPhy (ở chủ đề đó) đo vật lý trên tác vụ robot.
- [gaussian-splatting](../../3d-vision/gaussian-splatting/README.md): RoboSplat, GenSplat dùng 3DGS để sinh góc nhìn mới cho dữ liệu robot, trực tiếp nhắm điểm yếu góc camera mà LIBERO-Plus chỉ ra.
- [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md): π0.5 co-train với object detection; SAM, Grounding DINO hay dùng để dựng nhiễu vật thể.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): SimpleVLA-RL dựa trên veRL, reward thành công/thất bại kiểu RLVR.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): VLA1 cần dữ liệu lệnh tiếng Việt tự nhiên, không dấu, trộn tiếng Anh.
- [llm-quantization](../../efficient-inference/llm-quantization/README.md) và [peft-model-merging](../../efficient-training/peft-model-merging/README.md): nén và fine-tune VLA trên GPU phổ thông.
- [gui-computer-agents](../../llm-agents/gui-computer-agents/README.md): cùng bài toán grounding lệnh ngôn ngữ thành hành động, khác không gian hành động.
