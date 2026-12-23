---
title: "Chủ đề: Hallucination về đối tượng và quan hệ trong large vision-language model"
type: topic
topic: multimodal-lvlm/lvlm-hallucination
status: active
owner:
date: 2026-12-22
---

# Hallucination trong large vision-language model (LVLM)

**LVLM** (large vision-language model, mô hình ngôn ngữ lớn có đầu vào ảnh, ví dụ LLaVA, Qwen2.5-VL) hay sinh nội dung không khớp với ảnh. Hiện tượng này gọi là **hallucination** (ảo giác). Có ba dạng chính: *object hallucination* (nói có đối tượng mà ảnh không có), *attribute hallucination* (sai màu, số lượng, trạng thái), và *relation hallucination* (sai quan hệ giữa hai đối tượng, ví dụ "người đang cưỡi ngựa" trong khi người đứng cạnh ngựa). Từ 2025, hướng này mở rộng sang **multimodal reasoning model** (mô hình suy luận đa phương thức, kiểu R1, sinh chuỗi suy luận dài trước khi trả lời). Ở các mô hình này, chuỗi suy luận càng dài thì mô hình càng dễ "trôi" khỏi ảnh.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22, chủ yếu đọc abstract. Mọi arXiv ID trong bảng đã được đối chiếu tiêu đề và năm qua arXiv API cùng ngày. Số liệu trong cột "Ý chính" lấy từ abstract của chính bài đó, trừ khi ghi khác.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Metric nền | [CHAIR: Object Hallucination in Image Captioning, EMNLP 2018, arXiv 1809.02156](https://arxiv.org/abs/1809.02156) | Metric gốc cho caption: tỷ lệ đối tượng được nhắc mà không có trong nhãn ảnh. Vẫn là metric chuẩn cho sinh văn bản dài (generative) |
| Benchmark | [POPE, EMNLP 2023, arXiv 2305.10355](https://arxiv.org/abs/2305.10355) | Hỏi dạng có/không ("Có <đối tượng> trong ảnh không?"). Đối tượng hay xuất hiện hoặc hay đi cùng nhau trong dữ liệu instruction dễ bị ảo giác hơn |
| Benchmark | [AMBER, arXiv 2311.07397](https://arxiv.org/abs/2311.07397) | Không cần LLM để chấm (LLM-free). Gộp cả tác vụ generative và discriminative, ba loại: existence, attribute, relation |
| Benchmark | [HallusionBench, CVPR 2024, arXiv 2310.14566](https://arxiv.org/abs/2310.14566) | Tách hallucination do ngôn ngữ và ảo ảnh thị giác (visual illusion) |
| Độ tin cậy benchmark | [RePOPE, arXiv 2504.15707](https://arxiv.org/abs/2504.15707) | Nhãn MSCOCO mà POPE dùng có lỗi. Gán nhãn lại làm thứ hạng mô hình thay đổi đáng kể |
| Relation hallucination | [R-Bench, ICML 2024, arXiv 2406.16449](https://arxiv.org/abs/2406.16449); [Reefknot, Findings ACL 2025, arXiv 2408.09429](https://arxiv.org/abs/2408.09429); [Tri-HE, TMLR 2025, arXiv 2410.23114](https://arxiv.org/abs/2410.23114) | Reefknot: hơn 20.000 mẫu từ scene graph Visual Genome; chiến lược dựa trên confidence giảm hallucination trung bình 9.75% trên ba tập. Tri-HE: chấm theo bộ ba (đối tượng, quan hệ, đối tượng) và thấy relation hallucination nặng hơn object hallucination |
| Decoding không cần huấn luyện | [VCD, CVPR 2024, arXiv 2311.16922](https://arxiv.org/abs/2311.16922); [OPERA, CVPR 2024, arXiv 2311.17911](https://arxiv.org/abs/2311.17911); [ONLY, ICCV 2025, arXiv 2507.00898](https://arxiv.org/abs/2507.00898) | VCD (visual contrastive decoding): so phân phối đầu ra giữa ảnh gốc và ảnh bị làm nhiễu để trừ bớt thiên kiến ngôn ngữ. OPERA: phạt hiện tượng "tin quá mức" vào vài summary token trong beam search. ONLY: can thiệp ở một layer, chỉ một lượt truy vấn |
| Căn chỉnh bằng feedback | [RLHF-V, CVPR 2024, arXiv 2312.00849](https://arxiv.org/abs/2312.00849); [RLAIF-V, arXiv 2405.17220](https://arxiv.org/abs/2405.17220) | RLHF-V: sửa lỗi ở mức đoạn (segment-level) và dense DPO (direct preference optimization, học từ cặp đáp án tốt/xấu); 1.4k mẫu giảm tỷ lệ hallucination 34.8%. RLAIF-V: feedback hoàn toàn từ mô hình mở; bản 7B giảm object hallucination 80.7% |
| Phát hiện (detection) | [CADMP, arXiv 2609.02028](https://arxiv.org/abs/2609.02028) | Phát hiện object hallucination khi decoding bằng độ trôi attention giữa các layer kề nhau cộng với thử che vùng ảnh liên quan |
| Đa ngôn ngữ | [MHR, arXiv 2408.00550](https://arxiv.org/abs/2408.00550); [CLAIM, ACL 2025, arXiv 2506.11073](https://arxiv.org/abs/2506.11073) | Hallucination nặng hơn khi hỏi bằng ngôn ngữ khác tiếng Anh. CLAIM can thiệp attention theo vector dịch chuyển ngôn ngữ, tăng trung bình 13.56% trên POPE đa ngôn ngữ. Bản HTML arXiv của cả hai bài không có từ "Vietnam" (kiểm tra 2026-12-22) |
| Reasoning model | [More Thinking, Less Seeing?, arXiv 2505.21523](https://arxiv.org/abs/2505.21523) | Chuỗi suy luận dài làm giảm attention vào token ảnh. Đề xuất metric RH-AUC và benchmark RH-Bench. Cân bằng suy luận và tri giác phụ thuộc loại dữ liệu huấn luyện hơn là lượng dữ liệu |
| Reasoning model | [MM-THEBench, arXiv 2601.22735](https://arxiv.org/abs/2601.22735); [VFaith, arXiv 2506.11571](https://arxiv.org/abs/2506.11571) | MM-THEBench chấm hallucination trong **các bước CoT trung gian** (chain-of-thought, chuỗi suy luận), không chỉ đáp án cuối. VFaith kiểm tra mô hình có thật sự nhìn ảnh hay dựa vào trí nhớ |
| Reasoning model, giảm thiểu | [Reallocating Attention Across Layers, CVPR 2026, arXiv 2510.10285](https://arxiv.org/abs/2510.10285); [V-STAR / Cognitive Pivot Points, arXiv 2604.10219](https://arxiv.org/abs/2604.10219) | Plugin không cần huấn luyện cân lại head tri giác và head suy luận: tăng trung bình 4.2 điểm trên năm benchmark. V-STAR: hallucination tập trung ở các điểm rẽ có entropy cao; thêm reward attention thị giác vào GRPO (thuật toán RL của DeepSeek) |
| RL và hallucination | [Hallucination-as-Cue, CVPR 2026, arXiv 2604.03179](https://arxiv.org/abs/2604.03179) | RL post-training trên dữ liệu đã bị xóa thông tin thị giác cần thiết vẫn tăng điểm suy luận, có khi hơn huấn luyện chuẩn. Đặt câu hỏi RL có thật sự dạy mô hình dùng ảnh |
| Survey | [Hallucination of Multimodal LLMs: A Survey, arXiv 2404.18930](https://arxiv.org/abs/2404.18930) | Tổng quan nguyên nhân, metric, cách giảm thiểu (228 tài liệu tham khảo theo ghi chú arXiv) |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **More Thinking, Less Seeing? (arXiv 2505.21523).** Bài nền cho nhánh reasoning model, có metric RH-AUC và benchmark công khai. Hợp làm điểm xuất phát cho gap LH1 và LH2.
2. **Reefknot (Findings ACL 2025).** Benchmark relation hallucination có quy trình dựng dữ liệu từ scene graph, có thể tái dùng để dựng bản tiếng Việt (LH3).
3. **RePOPE (arXiv 2504.15707).** Ngắn, cho thấy lỗi nhãn làm đổi thứ hạng. Cần đọc trước khi tin bất kỳ con số POPE nào, kể cả của nhóm.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions và ARR tháng 10/2026, cùng trang tìm kiếm nâng cao của arXiv (abstract, ngày nộp 2026-10-01 → 2026-12-23); mọi arXiv ID dưới đây đã mở trang abs để đọc abstract và mục Comments. Truy vấn cụ thể ghi ở mục C của [gaps.md](gaps.md). **Các bài này chưa qua bình duyệt, kết quả và trạng thái có thể đổi.** Bài trên OpenReview đang ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Độ tin cậy đánh giá | [Erasure or Silence? (SCAR), OpenReview 1yC9ZMBWCz](https://openreview.net/forum?id=1yC9ZMBWCz) | ICLR 2027 submission, đang review | CHAIR, POPE có thể giảm chỉ vì mô hình nói ít đi. Dựng "placebo frontier" bằng các thay đổi không thêm thông tin thị giác (độ dài sinh, beam width, nhiệt độ, logit bias lên từ chỉ đối tượng) để làm baseline cho phương pháp giảm hallucination |
| Độ tin cậy đánh giá | [Hallucination Mitigation or Conservative Decoding?, OpenReview Cmus9gt4ze](https://openreview.net/forum?id=Cmus9gt4ze) | ARR Oct 2026 submission (công khai trên OpenReview) | 6 phương pháp giảm hallucination lúc inference, 3 LVLM, 3 benchmark. Một prompt nhắc thận trọng (prompt-only control) bằng hoặc hơn các phương pháp decoding; giảm hallucination thường đi kèm giảm lượng thông tin và không chuyển sang MMStar |
| Độ tin cậy đánh giá | [One Model, Two Failure Modes, arXiv 2612.20803](https://arxiv.org/abs/2612.20803) | arXiv 2026-12, chưa thấy venue | Không gian hallucination của caption tự do và của câu hỏi có/không gần trực giao (góc 79–86.5 độ). Kết luận: thiết lập đánh giá là biến số bậc nhất trong giảm object hallucination |
| Độ tin cậy đánh giá | [Pre-Generation Hallucination Probing Works Only Under Output-Space Constraint, OpenReview XmIXQ83u84](https://openreview.net/forum?id=XmIXQ83u84) | ICLR 2027 submission, đang review | Probe đọc trạng thái ẩn trước khi sinh (từng báo AUROC tới 0.93) chủ yếu kiểm trên câu hỏi có/không; giữ cố định mô hình, ảnh, đối tượng và chỉ đổi lệnh để so với caption tự do |
| Thuộc tính, quan hệ | [CoAMA, OpenReview 9DPh1i7KzA](https://openreview.net/forum?id=9DPh1i7KzA) | ICLR 2027 submission, đang review | Benchmark gán nhầm thuộc tính giữa các đối tượng (attribute misbinding): 787 ảnh nhiều đối tượng, 3.935 instance, 19.460 thuộc tính; probe âm hoán đổi thuộc tính giữa hai đối tượng trong cùng ảnh |
| Thuộc tính, quan hệ | [Seeing Objects Is Not Enough, arXiv 2612.05017](https://arxiv.org/abs/2612.05017) | arXiv 2026-12, chưa thấy venue | Relation hallucination: hai tín hiệu attention (từ token quan hệ tới token ảnh, và từ vị trí trả lời tới token quan hệ) đôi khi đúng khi đáp án sai; hiệu chỉnh trên ít mẫu có nhãn, không huấn luyện, không thêm lượt forward |
| Reasoning model, giảm thiểu | [Seeing Before Believing (VALR), OpenReview bkgtGTOmAI](https://openreview.net/forum?id=bkgtGTOmAI) | ICLR 2027 submission, đang review | Chuỗi suy luận dài trôi khỏi ảnh; tối ưu theo confidence có thể khuếch đại lỗi tự tin. VALR không cần huấn luyện, dùng bằng chứng ảnh để dẫn bước tinh chỉnh latent; hơn các phương pháp inference-time được so trên ba mô hình |
| Reasoning model, giảm thiểu | [Keeping the Image in Focus (FVPE), arXiv 2612.06761](https://arxiv.org/abs/2612.06761) | arXiv 2026-12, chưa thấy venue | Token ảnh nằm ở đầu chuỗi nên càng sinh dài càng xa; FVPE dời vị trí token ảnh mỗi bước decoding để giữ khoảng cách cố định; không cần huấn luyện |
| Phát hiện trong lúc sinh | [Entropogram-guided Visual Realignment Decoding, arXiv 2611.06415](https://arxiv.org/abs/2611.06415) | arXiv 2026-11, chưa thấy venue | Theo dõi động học entropy trong suy luận dài: vùng tự tin cao kéo dài và các bước nhảy entropy đột ngột đi kèm hallucination; khi phát hiện trạng thái nghi ngờ thì căn lại theo ảnh |
| Phát hiện trong lúc sinh | [Pre-Onset Hallucination Forecasting (RiskTrace), OpenReview CsiSWr5xeC](https://openreview.net/forum?id=CsiSWr5xeC) | ICLR 2027 submission, đang review | Dự báo hallucination trước khi lỗi đầu tiên xuất hiện; bộ PreHallu khoảng 85K quỹ đạo sinh; trên InstructBLIP, AUROC mức câu trả lời từ 75.43% lên 83.58% khi theo dõi động |
| RL và tri giác | [Seeing is Not Necessary (Blind RL), arXiv 2612.06700](https://arxiv.org/abs/2612.06700) | arXiv 2026-12, chưa thấy venue | Bỏ ảnh khi huấn luyện RLVR nhưng trả ảnh lúc đánh giá vẫn tăng điểm, kể cả tác vụ cần ảnh; phần lớn lợi ích đến từ phía ngôn ngữ. Cùng hướng với Hallucination-as-Cue |
| Benchmark CoT | [CrossExam, arXiv 2612.20789](https://arxiv.org/abs/2612.20789) | arXiv 2026-12, chưa thấy venue | Chấm ở mức tiền đề thị giác nguyên tử (atomic visual premise): 2.709 bài, 13.979 tiền đề có vùng bằng chứng; mô hình có thể ra đáp án đúng dù đọc sai một tiền đề |

## Liên hệ với chủ đề khác
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): phần văn bản thuần; các phương pháp dựa trên trạng thái ẩn và uncertainty có thể chuyển sang LVLM.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): RL với reward kiểm chứng được là nguồn gốc của multimodal reasoning model; LH2 hỏi reward đó có làm mô hình bớt nhìn ảnh không.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): nhiều benchmark hallucination dùng GPT-4 làm giám khảo; AMBER chọn hướng LLM-free.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): góc tiếng Việt của LH3.
- [document-understanding](../document-understanding/README.md): hallucination khi đọc văn bản trong ảnh (OCR hallucination) nằm giữa hai chủ đề.
- [open-vocabulary-perception](../../vision-foundation-models/open-vocabulary-perception/README.md): detector mở (Grounding DINO) thường được dùng làm "trọng tài" kiểm tra đối tượng có trong ảnh.
