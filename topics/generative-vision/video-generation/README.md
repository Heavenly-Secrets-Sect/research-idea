---
title: "Chủ đề: Sinh video, world model, đánh giá tính vật lý và phát hiện video sinh"
type: topic
topic: generative-vision/video-generation
status: active
owner:
date: 2026-12-22
---

# Sinh video, world model và phát hiện video sinh

**Video diffusion** là mô hình sinh video bằng khử nhiễu dần trong không gian ẩn (latent), phần lớn từ 2024 dùng kiến trúc *diffusion transformer* (DiT). **World model** (mô hình thế giới) ở đây là mô hình sinh video được kỳ vọng mô phỏng đúng động lực của thế giới thật, để dùng cho robot hay xe tự lái. Chủ đề gồm ba nhánh: (1) mô hình sinh video mở; (2) đánh giá, đặc biệt là **physical plausibility** (video có tuân theo vật lý trực giác không: rơi, va chạm, chất lỏng, bảo toàn khối lượng); (3) **phát hiện video do AI sinh** (AI-generated video detection, AIGV detection), một nhánh của forensics (pháp chứng số).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22, chủ yếu đọc abstract. Mọi arXiv ID đã được đối chiếu tiêu đề và năm qua arXiv API cùng ngày. Số liệu lấy từ abstract của chính bài đó, là số tác giả tự báo cáo. Ở đây chỉ xét đánh giá và phát hiện; không đề xuất công cụ sinh nội dung giả mạo người thật hay né detector.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Mô hình mở | [Stable Video Diffusion, arXiv 2311.15127](https://arxiv.org/abs/2311.15127); [HunyuanVideo, arXiv 2412.03603](https://arxiv.org/abs/2412.03603); [Wan, arXiv 2503.20314](https://arxiv.org/abs/2503.20314) | Wan có hai cỡ 1.3B và 14B; bản 1.3B nhắm GPU phổ thông (consumer-grade). Đây là nhóm mô hình nhóm có thể tự chạy |
| World model | [Cosmos World Foundation Model Platform, arXiv 2501.03575](https://arxiv.org/abs/2501.03575) | Nền tảng world model mở trọng số cho "physical AI": pipeline lọc video, tokenizer, mô hình tiền huấn luyện để hậu huấn luyện cho robot, xe |
| Đánh giá tổng quát | [VBench, arXiv 2311.17982](https://arxiv.org/abs/2311.17982); [VBench-2.0, arXiv 2503.21755](https://arxiv.org/abs/2503.21755) | VBench: 16 chiều (nhất quán chủ thể, độ mượt chuyển động, nhấp nháy...) có nhãn ưa thích của người. VBench-2.0 chuyển sang *intrinsic faithfulness*: vật lý, commonsense, giải phẫu, bố cục |
| Vật lý, benchmark đầu | [PhyGenBench, arXiv 2410.05363](https://arxiv.org/abs/2410.05363); [VideoPhy, arXiv 2406.03520](https://arxiv.org/abs/2406.03520); [VideoPhy-2, arXiv 2503.06800](https://arxiv.org/abs/2503.06800) | PhyGenBench: 160 prompt, 27 định luật, chấm bằng VLM/LLM phân tầng (PhyGenEval). VideoPhy-2: 200 hành động; mô hình tốt nhất chỉ đạt 22% "joint" (vừa đúng prompt vừa đúng vật lý) trên tập khó; yếu nhất ở bảo toàn khối lượng và động lượng |
| Vật lý, câu hỏi gốc | [Physics-IQ, arXiv 2501.09038](https://arxiv.org/abs/2501.09038); [Physical Law Perspective, ICML 2025, arXiv 2411.02385](https://arxiv.org/abs/2411.02385) | Physics-IQ: hiểu biết vật lý của Sora, Runway, Pika, SVD... rất hạn chế và **không liên quan tới độ chân thực thị giác**. 2411.02385: trên mô phỏng 2D, khái quát hoàn hảo trong phân phối nhưng thất bại ngoài phân phối |
| Vật lý, 2026 | [WorldBench, arXiv 2601.21282](https://arxiv.org/abs/2601.21282); [PhyGround, arXiv 2605.10806](https://arxiv.org/abs/2605.10806); [World Models' Last Exam in Physics, arXiv 2610.08791](https://arxiv.org/abs/2610.08791) | WorldBench tách từng khái niệm (vật thể tồn tại liên tục, ma sát, độ nhớt). PhyGround: 250 prompt, 13 định luật, 459 người chấm; công bố giám khảo mở PhyJudge-9B (theo snippet). Last Exam: 40 tác vụ đo định lượng không cần video tham chiếu; 8 mô hình, 1.280 video; tốt nhất 57.76/100 |
| Vật lý cho robot | [WorldPhy, arXiv 2611.34130](https://arxiv.org/abs/2611.34130) | 300 tác vụ robot, hơn 12K nhãn người, huấn luyện WorldPhyReward; 13 world model đều khó giữ vật lý chi tiết |
| Giám khảo vật lý | [PhyDetEx, arXiv 2512.01843](https://arxiv.org/abs/2512.01843) | VLM đa dụng khó nhận ra nội dung vật lý bất khả. Bộ PID: 500 video test gán nhãn tay, 2.588 cặp video train; fine-tune VLM để phát hiện và giải thích vi phạm |
| Phát hiện, dataset | [DeCoF, arXiv 2402.02085](https://arxiv.org/abs/2402.02085); [DeMamba / GenVideo, arXiv 2405.19707](https://arxiv.org/abs/2405.19707) | GenVideo: hơn một triệu video thật và sinh; hai giao thức: chéo generator và video bị suy giảm chất lượng khi lan truyền |
| Phát hiện, benchmark lớn | [AIGVDBench, arXiv 2601.11035](https://arxiv.org/abs/2601.11035) | 31 generator, hơn 440.000 video, hơn 1.500 lượt đánh giá trên 33 detector |
| Phát hiện, dựa vật lý | [NSG-VD, NeurIPS 2025, arXiv 2510.08073](https://arxiv.org/abs/2510.08073) | "Physics-driven" đầu tiên (theo tác giả): thống kê Normalized Spatiotemporal Gradient dựa trên bảo toàn dòng xác suất, so phân phối bằng MMD |
| Phát hiện, khái quát | [FORGE, arXiv 2610.23906](https://arxiv.org/abs/2610.23906) | Biểu diễn detector mã hóa mạnh dấu vết riêng của từng generator, gây sụt khi gặp generator lạ; huấn luyện đối kháng có chọn token để bớt "đường tắt" |
| Phát hiện có giải thích | [BusterX, arXiv 2505.12620](https://arxiv.org/abs/2505.12620); [Skyra, arXiv 2512.15693](https://arxiv.org/abs/2512.15693) | MLLM huấn luyện bằng RL hoặc SFT để vừa phân loại vừa chỉ ra lỗi. BusterX: GenBuster-200K và benchmark ba track (in-domain, out-of-domain, in-the-wild). Skyra: ViF-CoT-4K có nhãn lỗi chi tiết và ViF-Bench 3K mẫu từ hơn 10 generator |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Physics-IQ (arXiv 2501.09038).** Câu hỏi gốc rõ ràng (chân thực thị giác có nghĩa là hiểu vật lý không), có code; là khung lý luận cho VG1 và VG2.
2. **PhyDetEx (arXiv 2512.01843).** Cho thấy VLM giám khảo yếu với vi phạm vật lý; đây là điểm xuất phát trực tiếp cho VG1.
3. **AIGVDBench (arXiv 2601.11035).** Benchmark phát hiện lớn nhất đã tra, có sẵn 33 detector để so; phù hợp làm khung cho VG3 và VG4.

## Liên hệ với chủ đề khác
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): hầu hết benchmark vật lý dùng VLM làm giám khảo; VG1 là bài toán meta-evaluation giám khảo.
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): MLLM giải thích video giả có thể bịa lỗi không có thật; cùng phương pháp đo.
- [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md): SAM 2/3 dùng để theo vết vật thể khi đo vật lý định lượng.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): video sinh làm dữ liệu huấn luyện; câu hỏi chất lượng và vật lý của dữ liệu tổng hợp.
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): gỡ khái niệm hay danh tính khỏi mô hình sinh là hướng phòng thủ bổ sung cho phát hiện.
