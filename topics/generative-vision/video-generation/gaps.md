---
title: Gap của sinh video, đánh giá vật lý và phát hiện video sinh
type: gap-analysis
topic: generative-vision/video-generation
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: sinh video, đánh giá vật lý và phát hiện video sinh

**Phạm vi đã tra (2026-12-22):** 4 lần web search (benchmark phát hiện AIGV 2025–2026 với Sora, Veo; benchmark vật lý cho world model 2026; phát hiện có giải thích bằng MLLM; phát hiện dựa trên vi phạm vật lý), đối chiếu toàn bộ arXiv ID qua arXiv API. Chủ yếu đọc abstract, chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Đánh giá đa chiều chất lượng video sinh | Đã lấp | VBench (2311.17982), VBench-2.0 (2503.21755) |
| Video sinh có tuân theo vật lý trực giác không | Đã lấp (rất đông, 2024–2026) | PhyGenBench (2410.05363), VideoPhy/VideoPhy-2, Physics-IQ (2501.09038), WorldBench (2601.21282), PhyGround (2605.10806), Last Exam (2610.08791), WorldPhy (2611.34130) |
| Chân thực thị giác có kéo theo hiểu vật lý không | Đã lấp (câu trả lời: không) | Physics-IQ (2501.09038), 2411.02385 |
| VLM làm giám khảo vật lý có đáng tin không | Lấp một phần | PhyDetEx (2512.01843), PhyGround (2605.10806); mỗi bài huấn luyện giám khảo riêng |
| Dataset và benchmark phát hiện video sinh quy mô lớn | Đã lấp | GenVideo (2405.19707), AIGVDBench (2601.11035), GenBuster-200K (2505.12620) |
| Detector khái quát sang generator lạ | Lấp một phần | FORGE (2610.23906), G2VD (2607.04607), NSG-VD (2510.08073) |
| Phát hiện kèm giải thích | Lấp một phần | BusterX (2505.12620), Skyra (2512.15693) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **VG1** | **Meta-evaluation chéo các giám khảo vật lý.** Chấm cùng một tập video bằng PhyGenEval, VideoPhy-AutoEval, PhyJudge-9B, WorldPhyReward, VLM đa dụng; đo độ đồng thuận với nhau và với nhãn người đã công bố, và xem thứ hạng generator có giữ nguyên giữa các benchmark không | Mỗi benchmark tự xác nhận giám khảo của mình trên dữ liệu của mình. PhyGround tự nêu giám khảo tự động "chưa đủ nhạy vật lý hoặc khó kiểm toán". Chưa thấy trong các nguồn đã tra (2026-12-22) phép so chéo giữa các giám khảo | chưa viết |
| **VG2** | **Lời giải thích của detector MLLM có trung thực (faithful) không.** Với lỗi mà BusterX hay Skyra chỉ ra, che hoặc inpaint đúng vùng đó (và vùng ngẫu nhiên để đối chứng) rồi xem quyết định có đổi không; đo tỷ lệ lỗi được nêu mà không có thật | Các bài đo "chất lượng lời giải thích" và độ chính xác phân loại (theo abstract), chưa thấy kiểm tra nhân quả kiểu counterfactual trong các nguồn đã tra. Cùng phương pháp với hallucination của LVLM | chưa viết |
| **VG3** | **Tín hiệu vi phạm vật lý có còn dùng được để phát hiện khi generator ngày càng giỏi vật lý.** Dùng điểm của giám khảo vật lý làm đặc trưng phát hiện, so với detector dựa trên dấu vết thấp tầng, qua nhiều thế hệ generator (ví dụ các phiên bản Wan, HunyuanVideo) | NSG-VD dùng thống kê lấy cảm hứng vật lý; CMTA (2605.00630) đánh giá trên các tập con VideoPhy (theo snippet). Chưa thấy bài theo dõi tín hiệu vật lý suy giảm ra sao qua các thế hệ generator | chưa viết |
| VG4 | **Độ bền của detector qua chuỗi nén thật của nền tảng mạng xã hội.** Tải lên rồi tải về (trên tài khoản thử nghiệm của nhóm, nội dung không có người thật) qua vài nền tảng phổ biến ở Việt Nam, đo sụt giảm của các detector trong AIGVDBench | GenVideo có giao thức "video suy giảm chất lượng" nhưng (theo abstract) không nêu là chuỗi nén thật của nền tảng. Góc Việt Nam: nền tảng và định dạng chia sẻ thực tế ở Việt Nam | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| VG1 Meta-eval giám khảo | Cao | Thấp–trung bình (dùng video và nhãn người đã công bố; chạy giám khảo mở 7–9B trên GPU Kaggle) | **Hướng chính**; nối với llm-as-judge |
| VG2 Giải thích trung thực | Cao | Trung bình (MLLM 7B, inpaint vùng; cần ít video) | **Làm trước** phần nhỏ: 200 video, một detector mở; nối với lvlm-hallucination |
| VG3 Tín hiệu vật lý | Trung bình–cao | Trung bình–cao (cần sinh video bằng Wan 1.3B; chậm trên GPU phổ thông) | Thu nhỏ: dùng video đã có trong AIGVDBench thay vì tự sinh |
| VG4 Nén mạng xã hội | Trung bình | Thấp | Đơn giản, hợp luận văn. Tuân thủ điều khoản nền tảng; chỉ dùng nội dung không có người thật |
