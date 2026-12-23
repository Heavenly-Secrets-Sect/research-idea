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

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions, cùng trang tìm kiếm nâng cao của arXiv (abstract, ngày nộp 2026-10-01 → 2026-12-23); mọi arXiv ID dưới đây đã mở trang abs để đọc abstract và mục Comments. Truy vấn cụ thể ghi ở mục C của [gaps.md](gaps.md). **Các bài này chưa qua bình duyệt, kết quả và trạng thái có thể đổi.** Bài trên OpenReview đang ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract. Vẫn chỉ xét đánh giá và phát hiện.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Kiểm toán giám khảo vật lý | [Verifiable ≠ Valid, OpenReview GPj4O7nLCd](https://openreview.net/forum?id=GPj4O7nLCd) | ICLR 2027 submission, đang review | 5 nguồn clip, 13 generator. Reward vật lý "kiểm chứng được" (kinematic residual) tương quan với optical flow đỉnh ρ = 0,85–0,92; trên VideoPhy-2, sau khi kiểm soát lượng chuyển động, reward giữ được −1,7% độ đồng thuận với người, còn một giám khảo VLM giữ được 88,0% |
| Kiểm toán benchmark vật lý | [Physics Evaluation through Prompt Sets, OpenReview Eeo6u7hiYd](https://openreview.net/forum?id=Eeo6u7hiYd); bản [arXiv 2612.36424](https://arxiv.org/abs/2612.36424) | ICLR 2027 submission, đang review; arXiv 2026-12 không ghi venue | Viết lại prompt giữ nguyên ngữ nghĩa và vật lý trên VideoPhy-2 và PhyGenBench: điểm vật lý đổi ở 35,5% và 35,7% trường hợp, quyết định đạt/không đạt đổi ở 13,3%, thứ hạng 4/5 mô hình đổi. Trong khảo sát mù, người chấm ít khi đồng ý với giám khảo |
| Kiểm toán benchmark vật lý | [What One Sample Cannot See (Kernel Physics-IQ), arXiv 2611.25632](https://arxiv.org/abs/2611.25632) | arXiv 2026-11, chưa thấy venue | Physics-IQ so mỗi video với một bản ghi thật nên có thể thưởng cho việc giảm đa dạng; ít bước khử nhiễu hơn có thể tăng điểm dù video mờ, đứng hình. Với CogVideoX, điểm chính thức tăng 0,055 trong khi metric mới giảm 0,131 |
| Giám khảo vật lý mới | [Phy-Judger, OpenReview d8SHoWPspO](https://openreview.net/forum?id=d8SHoWPspO); bản [arXiv 2612.28916](https://arxiv.org/abs/2612.28916) | ICLR 2027 submission, đang review; comment arXiv ghi "ICLR2027" | Khoảng 10k cặp ưa thích (abstract OpenReview ghi "10k", abstract arXiv ghi 10.114), 25 tiểu cảnh; giám khảo VLM khoanh vi phạm theo thời gian và hộp trước khi chấm, dùng làm reward cho RL |
| Giám khảo vật lý mới | [PhyRubric, arXiv 2611.13576](https://arxiv.org/abs/2611.13576) | arXiv 2026-11, chưa thấy venue | Dựng rubric riêng cho từng caption trước khi xem video; PhyRubric-Judge (fine-tune trên 3.788 video) tương quan với người tốt hơn các giám khảo hiện có |
| Benchmark vật lý | [PVBench, OpenReview WHvKO06iw4](https://openreview.net/forum?id=WHvKO06iw4) | ICLR 2027 submission, đang review | 46 chiều trong 7 miền, 600 prompt (30% có agent như tay robot, humanoid), đo vật lý định lượng ở mức đối tượng thay vì chỉ dùng VLM chấm |
| Phát hiện, theo thời gian | [AIGV-Annual (Can AI-Generated Video Detectors Keep Up?), OpenReview GqxfLZPrOL](https://openreview.net/forum?id=GqxfLZPrOL) | ICLR 2027 submission, đang review | Benchmark cỡ triệu video, 100 generator giả và 13 nguồn thật, chia theo mốc thời gian phát hành: huấn luyện trên generator trước mốc, kiểm trên generator sau mốc; 18 detector có giám sát và 16 cấu hình zero-shot đều suy giảm theo thời gian |
| Phát hiện, in-the-wild | [VidTide, OpenReview VLOprj6bRK](https://openreview.net/forum?id=VLOprj6bRK) | ICLR 2027 submission, đang review | 21.504 clip lấy từ mạng, nhãn theo nguồn gốc; 5 họ detector đạt 52–71% AUROC so với 93–96% các bài tự báo trên GenVideo. Có đánh giá có kiểm soát về nén, đường tắt metadata |
| Phát hiện, nén mạng xã hội | [Reality Perception Gap, arXiv 2611.14941](https://arxiv.org/abs/2611.14941) | arXiv 2026-11, chưa thấy venue | 10.000 video qua nén đăng lại chéo nền tảng, video thật có artifact quang học từ camera; 18 detector, không cái nào bắt được hơn 15% video giả ở FPR 1% |
| Phát hiện có giải thích | [Verus-Insight, OpenReview vBotEFNJy9](https://openreview.net/forum?id=vBotEFNJy9) | ICLR 2027 submission, đang review | Detector dựa artifact có thể ra đúng nhãn mà không xác định trung thực bằng chứng. Tách thành lập kế hoạch kiểm tra, xác minh bằng chứng, tổng hợp; giảm số artifact được nêu mà không có thật |
| Phát hiện có giải thích | [GenTell-Gaze, OpenReview Ekr8bXkKgX](https://openreview.net/forum?id=Ekr8bXkKgX) | ICLR 2027 submission, đang review | 380 video sinh từ 6 generator, 1.070 "ống" bất thường vật lý gán tay, dữ liệu theo dõi mắt của 129 người. Mọi VLM tụt mạnh khi đi từ phân loại sang định vị bất thường theo thời gian và không gian |
| Phát hiện, giới hạn | [The Evidence Is Not in the Pixels, arXiv 2612.32296](https://arxiv.org/abs/2612.32296) | arXiv 2026-11, chưa thấy venue | Video do LLM viết code rồi engine tất định render (Manim, Blender) không để lại dấu vết generator trong pixel; mọi bộ phân loại chỉ nhìn pixel bị chặn ở mức ngẫu nhiên với loại video này |

## Liên hệ với chủ đề khác
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): hầu hết benchmark vật lý dùng VLM làm giám khảo; VG1 là bài toán meta-evaluation giám khảo.
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): MLLM giải thích video giả có thể bịa lỗi không có thật; cùng phương pháp đo.
- [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md): SAM 2/3 dùng để theo vết vật thể khi đo vật lý định lượng.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): video sinh làm dữ liệu huấn luyện; câu hỏi chất lượng và vật lý của dữ liệu tổng hợp.
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): gỡ khái niệm hay danh tính khỏi mô hình sinh là hướng phòng thủ bổ sung cho phát hiện.
