---
title: Gap của vision-language-action model
type: gap-analysis
topic: embodied-ai/vision-language-action
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: vision-language-action model

**Phạm vi đã tra (2026-12-23):** 8 lần web search: (1) LIBERO-PRO, LIBERO-Plus và hiện tượng học thuộc; (2) VLA với lệnh đa ngôn ngữ, không phải tiếng Anh; (3) world model có điều kiện hành động để đánh giá policy; (4) quantization, pruning, triển khai VLA trên thiết bị biên; (5) π0.6 và RECAP; (6) GR00T N1.5/N1.6, LeRobot; (7) so sánh action tokenization (binning, FAST, flow matching); (8) độ bền của VLA nhỏ (SmolVLA, VLA-Adapter) dưới nhiễu LIBERO-Plus. Thêm một lần tra chéo với chủ đề gaussian-splatting (3DGS sinh góc nhìn mới cho dữ liệu robot). Mở trang arXiv abs của mọi bài trong README. Mở bản HTML của 2606.11906 và 2606.15714 để xem ngôn ngữ và bảng kết quả. Chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Dùng VLM tiền huấn luyện để điều khiển robot end-to-end | Đã lấp | RT-2 2307.15818, OpenVLA 2406.09246, π0 2410.24164 |
| Dữ liệu robot thật đa nền tảng, mở | Đã lấp | OXE 2310.08864, DROID 2403.12945 |
| Tokenizer hành động cho dữ liệu tần số cao | Đã có, đang cạnh tranh | FAST 2501.09747, OAT 2602.04215. Theo kết quả tìm kiếm còn có CATOK 2609.35469, NAT 2611.28873, ActionCodec 2602.15397 (chưa mở trang abs) |
| Fine-tune VLA nhanh và chính xác hơn | Đã lấp (LIBERO) | OpenVLA-OFT 2502.19645 |
| VLA nhỏ huấn luyện trên một GPU | Đã có | TinyVLA 2409.12514, SmolVLA 2506.01844, VLA-Adapter 2509.09372 |
| Nén, tăng tốc VLA | Đã có | Survey 2510.24795, SQAP-VLA 2509.09090 |
| RL hậu huấn luyện cho VLA | Đã có | SimpleVLA-RL 2509.09674 (mô phỏng), RECAP 2511.14759 (robot thật) |
| Điểm LIBERO bị thổi phồng do học thuộc | Đã lấp | LIBERO-PRO 2510.03827, LIBERO-Plus 2510.13626 |
| VLA với lệnh không phải tiếng Anh | Lấp một phần | 2606.11906 (10 ngôn ngữ, có tiếng Việt, chỉ mô phỏng, dịch máy có người kiểm), 2606.15714 (4 ngôn ngữ, có code-switching, không có tiếng Việt) |
| World model thay robot thật để đánh giá policy | Đã có | Ctrl-World 2510.10125, dWorldEval 2604.22152, WorldArena 2602.08971 |
| 3DGS sinh góc nhìn mới cho dữ liệu policy | Đã có (visuomotor policy, chưa thấy với VLA) | RoboSplat 2504.13175 (RSS 2025), GenSplat 2603.29192 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **VLA1** | **Lệnh tiếng Việt tự nhiên, không phải bản dịch.** Bộ lệnh do người Việt viết (diễn đạt tự do, không dấu, trộn từ tiếng Anh, từ địa phương) cho LIBERO và cho một cánh tay giá rẻ thật. Đo khoảng cách so với bản dịch máy, rồi thử fine-tune ít dữ liệu hoặc căn chỉnh biểu diễn | 2606.11906 có tiếng Việt nhưng là bản Google Translate có người kiểm, chỉ mô phỏng, không thử code-switching hay phương ngữ (theo bản HTML, tra 2026-12-23). Bảng của bài này: OpenVLA-OFT trung bình 59.6 và π0.5 trung bình 57.3 với tiếng Việt, so với 97.1 và 96.9 với tiếng Anh. 2606.15714 thử code-switching nhưng không có tiếng Việt. Chưa thấy bộ lệnh tiếng Việt do người viết hay thử trên robot thật (search 2026-12-23: "multilingual instructions vision-language-action", đọc HTML hai bài) | chưa viết |
| **VLA2** | **VLA "bỏ qua ngôn ngữ" hay "gãy vì ngôn ngữ"?** Tách hai giả thuyết bằng đối chứng: lệnh đúng bằng tiếng Việt, lệnh sai tác vụ bằng tiếng Việt, chuỗi vô nghĩa cùng bảng chữ và cùng độ dài, lệnh tiếng Anh bị hỏng. Nếu lệnh tiếng Việt đúng và chuỗi vô nghĩa cho cùng mức sụt thì đó là dịch chuyển phân phối biểu diễn, không phải hiểu ngôn ngữ | Hai nhóm kết quả trái chiều bề ngoài: LIBERO-Plus nói mô hình gần như bỏ qua lệnh; LIBERO-PRO nói đầu ra không đổi cả khi lệnh là token rác; nhưng 2606.11906 báo sụt 30–50% khi đổi sang ngôn ngữ khác. 2606.15714 có phân tích biểu diễn gợi ý "representation shift", nhưng từ abstract và HTML không thấy đối chứng chuỗi vô nghĩa cùng bảng chữ. Dựa trên search 2026-12-23 | chưa viết |
| **VLA3** | **Độ bền của VLA nhỏ theo loại action head.** Giữ backbone nhỏ (0.5B, kiểu VLA-Adapter hoặc SmolVLA), đổi action head (binning, FAST, OAT, regression L1, flow matching), đo trên LIBERO-Plus và LIBERO-PRO. Câu hỏi: cách biểu diễn hành động có ảnh hưởng tới việc học thuộc quỹ đạo không | Các bài tokenizer (FAST, OAT) so trên điểm thành công chuẩn, không trên nhiễu. LIBERO-Plus, LIBERO-PRO so các mô hình khác nhau toàn phần, không cô lập action head. Search 2026-12-23 ("small VLA robustness LIBERO-Plus SmolVLA VLA-Adapter", "action tokenization comparison") không ra số của SmolVLA hay VLA-Adapter trên LIBERO-Plus và không ra nghiên cứu có kiểm soát nào | chưa viết |
| **VLA4** | **World model đánh giá policy có giữ thứ hạng dưới nhiễu không.** Kiểm tra Ctrl-World hoặc dWorldEval: thứ hạng policy trong tưởng tượng có khớp thứ hạng thật khi có đổi góc camera, đổi vật thể (các chiều của LIBERO-Plus) không, và có xếp đúng các VLA nhỏ không | Ctrl-World và dWorldEval báo xếp hạng tốt trên tác vụ chuẩn. WorldArena cho thấy chất lượng hình ảnh không kéo theo năng lực tác vụ. Chưa thấy đánh giá độ tin cậy của world model đúng ở những chiều nhiễu mà policy hay gãy (search 2026-12-23: "world model action-conditioned policy evaluation benchmark") | chưa viết |
| **VLA5** | **Augment góc nhìn bằng feed-forward 3DGS cho VLA.** Dùng feed-forward 3DGS (AnySplat, GenSplat) render góc camera mới cho demo LIBERO, fine-tune VLA nhỏ, đo trên chiều góc camera của LIBERO-Plus | RoboSplat và GenSplat làm với visuomotor policy 2D, không phải VLA; LIBERO-Plus chỉ ra góc camera là điểm yếu lớn nhất của VLA. Chưa thấy kết hợp này trên benchmark LIBERO-Plus (search 2026-12-23: "Gaussian splatting novel view augmentation robot demonstrations VLA") | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| VLA2 "Bỏ qua" hay "gãy" vì ngôn ngữ | Trung bình–cao | Thấp: chỉ inference trên LIBERO với checkpoint công khai (OpenVLA-OFT, π0.5, SmolVLA) | **Làm trước**. Kết quả quyết định thiết kế VLA1 (căn chỉnh biểu diễn hay thêm dữ liệu) |
| VLA1 Lệnh tiếng Việt tự nhiên | Cao ở mảng tiếng Việt, trung bình ở mảng VLA | Thấp–trung bình: viết vài nghìn lệnh; robot thật là phần tùy chọn (cánh tay giá rẻ hỗ trợ trong LeRobot) | **Hướng chính** cho nhóm ở Việt Nam. Bộ lệnh dùng lại được cho vietnamese-llm |
| VLA3 Độ bền theo action head | Trung bình–cao | Trung bình: fine-tune 5 head trên backbone 0.5B, mỗi lần vài giờ trên một GPU phổ thông theo VLA-Adapter | Cần tra kỹ CATOK, NAT, ActionCodec trước khi chốt |
| VLA5 Augment góc nhìn bằng feed-forward 3DGS | Trung bình | Trung bình | Gộp được với GS1 hoặc GS3 của chủ đề gaussian-splatting |
| VLA4 World model dưới nhiễu | Trung bình | Trung bình–cao: inference world model nặng | Để sau, khi có checkpoint world model nhỏ |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23)**, OpenReview API `/notes/search`, `venueid=ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn, đọc title rồi đọc abstract các bài liên quan:
(1) "vision-language-action robustness"; (2) "VLA multilingual instruction"; (3) "VLA language grounding ignore instruction"; (4) "action tokenization"; (5) "world model policy evaluation"; (6) "Gaussian splatting robot augmentation"; (7) "LIBERO perturbation memorization"; (8) "multilingual vision-language-action"; (9) "cross-lingual robot instruction following"; (10) "language perturbation paraphrase VLA"; (11) "action head flow matching discrete comparison robot"; (12) "small efficient VLA"; (13) "camera viewpoint robustness manipulation policy"; (14) "novel view augmentation robot demonstrations".
Truy vấn arXiv API (`abs:"vision-language-action" AND abs:multilingual`, sắp theo ngày nộp) bị lỗi HTTP 429 trong phiên tra nên **chưa có kết quả arXiv**; phần đánh giá dưới đây chỉ dựa trên ICLR 2027 submissions. Bài đang review chưa qua bình duyệt, kết luận có thể đổi.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| VLA1 Lệnh tiếng Việt tự nhiên | **Vẫn mở** | [From Sparse to Dense](https://openreview.net/forum?id=PUShAYSKyx) (gần nhất) | Truy vấn (2), (8), (9) không ra bài VLA đa ngôn ngữ nào trong 25 kết quả đầu mỗi truy vấn. Sparse to Dense đo độ bền với lệnh cùng nghĩa nhưng "dày" hơn, theo abstract chỉ tiếng Anh. Khung "task-equivalent" và phương pháp STAR (neo biểu diễn vào VLM gốc) là baseline nên thử cho lệnh tiếng Việt |
| VLA2 "Bỏ qua" hay "gãy" vì ngôn ngữ | **Bị đe dọa một phần** | [Do Language and Visual Perturbations Compound?](https://openreview.net/forum?id=IZlpWH8uOQ); [VLA Models Inherit the Meaning of Words](https://openreview.net/forum?id=qB74mS1l55); [Success Rates Are Not Model Properties](https://openreview.net/forum?id=mMScle4y9i); [ManipScope](https://openreview.net/forum?id=JMwAql85jz) | Phần "mô hình có bỏ qua lệnh không" đã có người làm trực tiếp: MiniVLA không bỏ qua (lệnh sai → success 0, paraphrase ít ảnh hưởng); goal code cho thấy nghĩa từ vựng đi tới action ở OpenVLA, π0.5; SmolVLA nhạy với chuỗi chữ được nối thêm (tới 51.7 điểm); ManipScope cho thấy nhiều checkpoint làm theo thói quen thay vì lệnh. **Còn lại**: đối chứng chuỗi vô nghĩa cùng bảng chữ và cùng độ dài với lệnh tiếng Việt, tức tách "dịch chuyển phân phối token" khỏi "hiểu ngôn ngữ" khi đổi ngôn ngữ; không bài nào trong số trên có đổi ngôn ngữ theo abstract. Nên dùng goal code của qB74mS1l55 làm công cụ đo: lệnh tiếng Việt có ghi đúng vào goal code không |
| VLA3 Độ bền theo action head | **Bị đe dọa một phần** | [When do discrete actions make good continuous controllers?](https://openreview.net/forum?id=c62T490HwA); [ActionPiece](https://openreview.net/forum?id=m5GbbmbVzL); [ProAct](https://openreview.net/forum?id=SKcuIpfpIv); [Quantile Head](https://openreview.net/forum?id=dORf1tVq6C) | c62T490HwA làm đúng phép so sánh có kiểm soát rời rạc–liên tục nhưng theo abstract đo success rate, không nhắc LIBERO-Plus hay nhiễu. ActionPiece và Quantile Head báo số trên LIBERO-Plus (và LIBERO-Pro với Quantile Head) nhưng là phương pháp mới, không phải nghiên cứu cô lập head trên cùng backbone nhỏ. ProAct nhắm độ bền của tokenizer khi policy dự đoán token lạ. Phần còn mở hẹp lại: cùng backbone 0.5B, nhiều head, đo trên các chiều nhiễu; cần đọc toàn văn c62T490HwA để chắc họ không có bảng nhiễu |
| VLA4 World model dưới nhiễu | **Bị đe dọa một phần** | [Correlation Does Not Certify Reliable Evaluation](https://openreview.net/forum?id=I73mIZL5we); [Failure-Aware World Models](https://openreview.net/forum?id=POnyUknwIe); [ProWorld](https://openreview.net/forum?id=TGtZJ9calQ) | I73mIZL5we đã chỉ ra điều cốt lõi của VLA4: tương quan thứ hạng cao vẫn đi cùng việc không phản ứng với can thiệp gây thất bại, và điểm bám theo độ giống demo. Hai bài còn lại thêm dữ liệu thất bại để bớt thổi phồng success. Chưa thấy bài nào kiểm tra đúng các chiều nhiễu của LIBERO-Plus (góc camera, ánh sáng, vật thể) trong world model; phần đó còn mở nhưng giá trị novelty giảm |
| VLA5 Augment góc nhìn bằng feed-forward 3DGS | **Bị đe dọa một phần** | [SHARP](https://openreview.net/forum?id=jsfxc51cTz); [VLA-Retain](https://openreview.net/forum?id=3yBV4jBQ4z); [CamVLA](https://openreview.net/forum?id=B2qc3ImkB3) | SHARP so trực tiếp augment homography 2D với các phương pháp view synthesis trên LIBERO và thấy homography cạnh tranh với chi phí thấp hơn nhiều. Nếu làm VLA5 thì **bắt buộc** có SHARP làm baseline, và câu hỏi đổi thành "3DGS có hơn homography ở góc lệch lớn không". VLA-Retain cho thấy tune theo góc camera làm giảm độ bền ở chiều khác, nên VLA5 phải báo cả off-target |
| **VLA6 (mới)** Thích ứng lệnh tiếng Việt có làm mất độ bền ở chiều khác không | Mới, gợi ra từ bài đang review | [VLA-Retain](https://openreview.net/forum?id=3yBV4jBQ4z); [From Sparse to Dense](https://openreview.net/forum?id=PUShAYSKyx) | VLA-Retain đo hiệu ứng chéo khi tune phần thị giác (off-target âm ở 8/10 cấu hình). Sparse to Dense báo action fine-tuning làm mất năng lực thị giác–ngôn ngữ kế thừa. Câu hỏi tương tự cho phía ngôn ngữ: fine-tune ít dữ liệu lệnh tiếng Việt (bước sau của VLA1) có làm sụt độ bền ở 7 chiều LIBERO-Plus hay sụt lệnh tiếng Anh không. Dùng chung giao thức cặp của VLA-Retain. Chưa thấy trong 14 truy vấn trên (tra 2026-12-23) |

**Ghi chú về giao thức đánh giá** (rút từ [IZlpWH8uOQ](https://openreview.net/forum?id=IZlpWH8uOQ) và [Measure, Don't Average](https://openreview.net/forum?id=C9SoUtzOJ1), cả hai đang review): với VLA nhỏ, chỉ đổi seed đã đổi kết quả ở 26% cặp episode, nên mọi thí nghiệm VLA1–VLA6 cần lặp episode tại cùng trạng thái đầu, báo khoảng tin cậy, ghi seed và inference backend.

Chủ đề chưa có thư mục `ideas/`, nên không có file idea nào bị ảnh hưởng.
