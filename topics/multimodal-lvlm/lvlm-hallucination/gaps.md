---
title: Gap của hallucination trong LVLM
type: gap-analysis
topic: multimodal-lvlm/lvlm-hallucination
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: hallucination trong LVLM

**Phạm vi đã tra (2026-12-22):** 5 lần web search (reasoning model và hallucination; relation hallucination; decoding không cần huấn luyện; POPE tiếng Việt và đa ngôn ngữ; benchmark đa phương thức tiếng Việt), đối chiếu toàn bộ arXiv ID qua arXiv API, và tìm từ "Vietnam" trong bản HTML của hai bài đa ngôn ngữ (2408.00550, 2506.11073). Chủ yếu đọc abstract, chưa đọc toàn văn bài nào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Đo object hallucination ổn định hơn CHAIR | Đã lấp | POPE (2305.10355), AMBER (2311.07397) |
| Benchmark relation hallucination | Đã lấp | R-Bench (2406.16449), Reefknot (2408.09429), Tri-HE (2410.23114) |
| Giảm hallucination không cần huấn luyện bằng decoding | Đã lấp (rất đông) | VCD (2311.16922), OPERA (2311.17911), ONLY (2507.00898), và nhiều bài 2025 khác |
| Giảm hallucination bằng preference learning | Đã lấp | RLHF-V (2312.00849), RLAIF-V (2405.17220) |
| Reasoning model có hallucinate nhiều hơn backbone không | Lấp một phần | 2505.21523 (RH-Bench), MM-THEBench (2601.22735), 2510.10285, V-STAR (2604.10219) |
| RL post-training có thật sự dạy mô hình dùng ảnh không | Lấp một phần | Hallucination-as-Cue (2604.03179) |
| Lỗi nhãn trong benchmark làm đổi thứ hạng | Lấp một phần (chỉ POPE) | RePOPE (2504.15707) |
| Hallucination khi hỏi bằng ngôn ngữ không phải tiếng Anh | Lấp một phần | MHR (2408.00550), CLAIM (2506.11073); không thấy tiếng Việt trong bản HTML hai bài này |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **LH1** | **Relation và attribute hallucination ở reasoning model, theo độ dài suy luận.** So reasoning model với backbone của nó trên Reefknot, Tri-HE, AMBER-relation, và vẽ đường cong theo ngân sách suy luận (thinking budget) | Các bài về reasoning model (2505.21523, MM-THEBench) tập trung vào tri giác chung và CoT; các benchmark quan hệ đánh giá mô hình không suy luận. Chưa thấy trong các nguồn đã tra (2026-12-22) bài ghép hai nhánh này | chưa viết |
| **LH2** | **Decoding không cần huấn luyện có còn tác dụng trên chuỗi suy luận dài không.** Chạy VCD, OPERA, ONLY trên reasoning model mở, đo cả hallucination trong CoT lẫn độ chính xác đáp án và chi phí | Các phương pháp decoding được kiểm trên câu trả lời ngắn. Một số bài 2025 (theo snippet tìm kiếm của CAAC, 2505.21472, chưa mở bài) tự nhận các phương pháp này yếu ở văn bản dài. 2510.10285 làm plugin riêng cho reasoning model nhưng không so có hệ thống với họ VCD (theo abstract) | chưa viết |
| **LH3** | **Object và relation hallucination khi hỏi bằng tiếng Việt, trên ảnh bối cảnh Việt Nam.** Dựng POPE-style và Reefknot-style bằng tiếng Việt, so ảnh COCO dịch câu hỏi với ảnh bối cảnh Việt; thử CLAIM như baseline | Các bài đa ngôn ngữ đã tra không có tiếng Việt (tìm trong HTML). Search "Vietnamese POPE / Vietnamese VLM hallucination" ngày 2026-12-22 không ra benchmark nào; ViHallu (2601.04711) chỉ là văn bản thuần, VMMU (2508.13680) đo suy luận chứ không đo hallucination | chưa viết |
| **LH4** | **Độ tin cậy của chính các benchmark hallucination.** Đo tương quan thứ hạng giữa POPE, RePOPE, AMBER, CHAIR, Reefknot dưới các thiết lập decoding khác nhau (nhiệt độ, greedy, beam) và prompt khác nhau | RePOPE mới xét lỗi nhãn của POPE. Theo snippet tìm kiếm (chưa mở bài), 2403.05262 báo F1 POPE-MSCOCO đổi từ khoảng 76 lên khoảng 84 theo nhiệt độ sinh. Chưa thấy trong các nguồn đã tra một meta-evaluation chéo nhiều benchmark | chưa viết |
| LH5 | **Phát hiện hallucination ngay trong CoT của reasoning model bằng tín hiệu nội tại** (attention trôi, entropy, che vùng ảnh), thay vì chấm sau bằng LLM | CADMP (2609.02028) làm cho LVLM thường; MM-THEBench chấm CoT bằng khung tự động. Chưa thấy detector nội tại cho CoT đa phương thức trong các nguồn đã tra | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| LH3 Tiếng Việt | Cao (theo phạm vi đã tra) | Thấp–trung bình (gán nhãn vài nghìn câu hỏi có/không; chỉ chạy inference mô hình mở 2–8B) | **Hướng chính**: hợp thế mạnh nhóm, có thể nộp workshop hoặc VLSP; nối với vietnamese-llm |
| LH4 Độ tin cậy benchmark | Trung bình–cao | Thấp (inference trên benchmark có sẵn, GPU Kaggle đủ) | **Làm trước**: nhanh có kết quả, kết quả dùng lại cho mọi gap khác |
| LH1 Quan hệ ở reasoning model | Trung bình–cao | Thấp–trung bình (inference 7B, CoT dài tốn token) | Cần kiểm tra kỹ RH-Bench có phần quan hệ không trước khi chốt |
| LH2 Decoding trên CoT | Trung bình | Trung bình (VCD nhân đôi lượt forward trên chuỗi dài) | Thu nhỏ: 2 mô hình, 2 phương pháp |
| LH5 Detector nội tại | Trung bình | Trung bình | Để sau, cần đọc kỹ MM-THEBench |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue ICLR 2027 Submission: (1) "object hallucination LVLM", (2) "relation hallucination", (3) "multimodal reasoning hallucination", (4) "hallucination benchmark multimodal", (5) "multilingual hallucination vision-language", (6) "hallucination chain-of-thought multimodal reasoning model", (7) "visual forgetting long reasoning", (8) "POPE evaluation reliability", (9) "Vietnamese vision-language", (10) "low-resource language multimodal benchmark", (11) "thinking budget perception multimodal reasoning", (12) "relation hallucination reasoning model", (13) "attribute hallucination". OpenReview, venue ARR 2026 October: (14) "multimodal hallucination", (15) "Vietnamese". arXiv advanced search (abstract, nộp 2026-10-01 → 2026-12-23, cs): (16) "hallucination vision-language", (17) "hallucination reasoning multimodal", (18) "relation hallucination", (19) "hallucination Vietnamese", (20) "hallucination benchmark POPE CHAIR". Mỗi truy vấn OpenReview lấy tối đa 25 kết quả, arXiv tối đa 50; chỉ đọc abstract. Truy vấn (9), (15), (19) không ra bài nào về hallucination của VLM khi hỏi bằng tiếng Việt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| LH1 Quan hệ, thuộc tính ở reasoning model theo độ dài suy luận | **Vẫn mở** | CoAMA (9DPh1i7KzA), 2612.05017, HalluMirror (ePhUAgGReu) | CoAMA và 2612.05017 làm thuộc tính, quan hệ nhưng trên LVLM thường, không xét chuỗi suy luận hay thinking budget (theo abstract). HalluMirror sinh dữ liệu existence, attribute, relation để huấn luyện, không đo theo độ dài suy luận. CoAMA dùng lại được làm tập đo cho LH1 |
| LH2 Decoding không cần huấn luyện trên CoT dài | **Bị đe dọa một phần** | VALR (bkgtGTOmAI), FVPE 2612.06761, Entropogram 2611.06415, EvidenceFlow (IrnmNGDuiH) | Đã có ít nhất bốn phương pháp không huấn luyện nhắm thẳng vào suy luận dài. Chưa thấy bài nào so có hệ thống họ VCD, OPERA, ONLY trên reasoning model (theo abstract). Phần còn lại hẹp thành một nghiên cứu so sánh, và phải có đối chứng placebo (xem LH6) |
| LH3 Tiếng Việt, ảnh bối cảnh Việt Nam | **Vẫn mở** | Không có | Truy vấn (9), (15), (19) không ra benchmark hallucination VLM tiếng Việt. Bài tiếng Việt duy nhất có ảnh là ViMed-Rad (L4KwMHm1np, ảnh y khoa), thuộc [medical-foundation-models](../../medical-ai/medical-foundation-models/README.md) |
| LH4 Độ tin cậy của chính benchmark hallucination | **Bị đe dọa một phần** | SCAR (1yC9ZMBWCz), Cmus9gt4ze (ARR), 2612.20803, XmIXQ83u84, Jehk8zMDeh | Đây là gap bị ép mạnh nhất. SCAR dùng chính các núm decoding mà LH4 định thử (độ dài, beam, nhiệt độ) làm placebo cho CHAIR. Cmus9gt4ze cho thấy prompt nhắc thận trọng ngang các phương pháp. 2612.20803 và XmIXQ83u84 chỉ ra kết quả trên câu hỏi có/không không chuyển sang caption. Phần chưa thấy: tương quan thứ hạng chéo POPE, RePOPE, AMBER, Reefknot kết hợp lỗi nhãn. Nếu làm, phải định vị là mở rộng SCAR sang nhiều benchmark, không còn là câu hỏi mới |
| LH5 Detector nội tại cho hallucination trong CoT | **Bị đe dọa một phần** | Entropogram 2611.06415, RiskTrace (CsiSWr5xeC), VISPO (exIVgFrWlu), CrossExam 2612.20789 | 2611.06415 đã dùng tín hiệu entropy nội tại để phát hiện trạng thái hallucination trong chuỗi suy luận dài, nhưng dùng để can thiệp chứ không đánh giá như detector (theo abstract). RiskTrace dự báo sớm nhưng thử trên InstructBLIP, LLaVA-NeXT, Qwen3-VL, không phải reasoning model. VISPO dùng verifier ngoài. CrossExam cho nhãn mức tiền đề, dùng được làm ground truth |
| **LH6 (mới)** | **Vẫn mở** | Gợi ra từ SCAR (1yC9ZMBWCz), Cmus9gt4ze (ARR), 2612.20803 | **Đối chứng placebo cho phương pháp giảm hallucination trên reasoning model.** Các bài trên dựng baseline placebo (độ dài, prompt thận trọng) cho LVLM thường. Với reasoning model còn thêm núm thinking budget: rút ngắn suy luận có thể giảm hallucination mà không thêm thông tin thị giác. Chưa thấy bài nào kiểm VALR, FVPE, 2611.06415 dưới đối chứng như vậy (theo abstract, 2026-12-23). Gộp được với LH1 và LH2 |

**Ảnh hưởng tới ưu tiên.** LH4 không còn nên "làm trước" như bảng ưu tiên cũ: SCAR và Cmus9gt4ze đã chiếm phần lõi. Nên chuyển công cụ đo của LH4 thành LH6, rồi dùng lại cho LH1 và LH2. LH3 (tiếng Việt) vẫn là hướng có novelty cao nhất trong phạm vi đã tra. Thư mục `ideas/` chưa có, nên không có idea nào bị ảnh hưởng.
