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

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue ICLR 2027 Submission: (1) "video generation physics", (2) "physical plausibility video benchmark", (3) "world model video evaluation", (4) "AI-generated video detection", (5) "video generation evaluation judge", (6) "explainable fake video detection MLLM", (7) "physics judge video VLM agreement", (8) "video generation reward model physics", (9) "explanation faithfulness forgery detection", (10) "social media compression detection robustness". arXiv advanced search (abstract, nộp 2026-10-01 → 2026-12-23, cs): (11) "video generation physical", (12) "AI-generated video detection", (13) "physics judge video". Chỉ đọc abstract. Nhánh vật lý trong ICLR 2027 rất đông (truy vấn (1), (2) mỗi cái trả đủ 25 kết quả, phần lớn là phương pháp sinh video có vật lý); bảng chỉ giữ bài đánh giá và phát hiện.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| VG1 Meta-evaluation chéo các giám khảo vật lý | **Bị đe dọa một phần** | Verifiable ≠ Valid (GPj4O7nLCd), Prompt Sets (Eeo6u7hiYd, arXiv 2612.36424), Kernel Physics-IQ 2611.25632, PhyRubric 2611.13576, Phy-Judger (d8SHoWPspO) | Ba bài đầu đã kiểm toán độ tin cậy của đánh giá vật lý từ ba phía: reward vật lý chỉ đo lượng chuyển động; thứ hạng đổi theo cách viết prompt; Physics-IQ thưởng cho việc giảm đa dạng. Chưa thấy bài chấm cùng một tập video bằng PhyGenEval, VideoPhy-AutoEval, PhyJudge-9B, WorldPhyReward, Phy-Judger, PhyRubric-Judge rồi đo đồng thuận chéo (theo abstract). Phần còn lại vẫn có giá trị nhưng phải kế thừa các đối chứng của ba bài trên (kiểm soát chuyển động, bộ prompt tương đương, nhiều mẫu) |
| VG2 Lời giải thích của detector MLLM có trung thực không | **Bị đe dọa một phần** | Verus-Insight (vBotEFNJy9), GenTell-Gaze (Ekr8bXkKgX), SAFER (c3QVH2yw4A) | Verus-Insight đặt đúng vấn đề (đúng nhãn mà bằng chứng không trung thực) và đo artifact bịa, nhưng bằng nhãn người, không bằng can thiệp phản thực tế. GenTell-Gaze cho nhãn vùng bất thường làm ground truth. Chưa thấy kiểm tra che hay inpaint vùng được nêu rồi xem quyết định đổi không (theo abstract). Dữ liệu GenTell-Gaze và Verus-Bench dùng lại được cho VG2 |
| VG3 Tín hiệu vật lý còn dùng được để phát hiện khi generator giỏi dần | **Vẫn mở** | AIGV-Annual (GqxfLZPrOL), 2612.32296, H4uJMqNHtX | AIGV-Annual cho hạ tầng đúng cho VG3 (chia theo thời gian phát hành, 100 generator) nhưng đo detector chung, không tách đặc trưng vật lý. H4uJMqNHtX cảnh báo detector dựa chuyển động học đường tắt "video giả ít chuyển động". 2612.32296 cho thấy video render bằng code không có dấu vết pixel, một giới hạn cần nêu |
| VG4 Detector qua chuỗi nén thật của mạng xã hội | **Có thể đã bị lấp** (phần chung) | VidTide (VLOprj6bRK), Reality Perception Gap 2611.14941 | RPG đã dựng nén đăng lại chéo nền tảng cho 10.000 video và 18 detector; VidTide lấy clip thật từ mạng và có đánh giá có kiểm soát về nén. Phần còn lại chỉ là góc nền tảng và định dạng chia sẻ phổ biến ở Việt Nam (Zalo, Facebook, TikTok bản địa); novelty thấp, chỉ hợp luận văn |
| **VG5 (mới)** | **Vẫn mở** | Gợi ra từ Prompt Sets (Eeo6u7hiYd), Kernel Physics-IQ 2611.25632, Verifiable ≠ Valid (GPj4O7nLCd) | **Phân rã phương sai trong benchmark vật lý.** Mỗi bài trên tách một nguồn dao động: prompt, số mẫu và số bước khử nhiễu, lượng chuyển động. Chưa thấy bài nào đo cùng lúc các nguồn (prompt × seed × bước khử nhiễu × giám khảo) trên cùng generator để biết nguồn nào chi phối thứ hạng (theo abstract, 2026-12-23). Đây là cách cụ thể để làm VG1 mà không trùng ba bài trên |

**Ảnh hưởng tới ưu tiên.** VG1 vẫn là hướng chính nhưng nên đổi thành VG5 (phân rã phương sai) để có đóng góp riêng. VG2 vẫn "làm trước" được, dùng GenTell-Gaze làm nhãn vùng. VG4 nên bỏ hoặc chỉ giữ làm luận văn. Thư mục `ideas/` chưa có, nên không có idea nào bị ảnh hưởng.
