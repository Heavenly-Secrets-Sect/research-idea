---
title: "Chủ đề: Phát hiện và giảm hallucination ở LLM văn bản"
type: topic
topic: llm-factuality/hallucination-detection
status: active
owner:
date: 2026-12-22
---

# Phát hiện và giảm hallucination ở LLM văn bản

- **Hallucination:** LLM sinh nội dung nghe hợp lý nhưng sai sự thật, hoặc không được nguồn cho trước ủng hộ. Thường chia thành *intrinsic* (mâu thuẫn với ngữ cảnh cho trước) và *extrinsic* (thêm thông tin không kiểm chứng được từ ngữ cảnh).
- Các họ phương pháp phát hiện chính:
  - **Dựa vào độ bất định (uncertainty):** lấy nhiều mẫu và đo mức không nhất quán. Ví dụ **semantic entropy** (entropy tính trên các cụm câu trả lời cùng nghĩa, không trên chuỗi ký tự).
  - **Dựa vào trạng thái bên trong (internal-state probe):** huấn luyện bộ phân loại nhỏ, thường là linear probe (bộ phân loại tuyến tính), trên hidden state của mô hình. Cần truy cập white-box (đọc được trọng số và activation).
  - **Dựa vào trích dẫn (citation, attribution):** buộc mô hình dẫn nguồn và kiểm tra nguồn có ủng hộ câu trả lời không. Phân biệt *citation correctness* (nguồn có ủng hộ) với *citation faithfulness* (mô hình có thật sự dựa vào nguồn đó).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-22 (web search và trang arXiv abs), chủ yếu đọc abstract. Chưa đọc toàn văn bài nào. Chủ đề chỉ xét LLM văn bản. Hallucination ở mô hình thị giác–ngôn ngữ xem lvlm-hallucination.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Black-box, lấy mẫu | [SelfCheckGPT, arXiv 2303.08896](https://arxiv.org/abs/2303.08896) (EMNLP 2023) | Lấy nhiều mẫu và kiểm tra chúng có khớp nhau không, không cần cơ sở dữ liệu ngoài hay xác suất token |
| Đánh giá dạng dài | [FActScore, arXiv 2305.14251](https://arxiv.org/abs/2305.14251) (EMNLP 2023, chưa xác minh) | Tách văn bản dài thành các mệnh đề nguyên tử rồi kiểm từng mệnh đề với nguồn tri thức |
| Uncertainty | [Farquhar et al., Detecting hallucinations using semantic entropy](https://doi.org/10.1038/s41586-024-07421-0) (Nature 630, 2024) | Gom các câu trả lời cùng nghĩa trước khi tính entropy, nhắm vào confabulation (câu sai tùy tiện). Tốn chi phí vì phải sinh nhiều câu trả lời |
| Uncertainty rẻ | [Semantic Entropy Probes, arXiv 2406.15927](https://arxiv.org/abs/2406.15927) (2024) | Linear probe trên hidden state học nhãn semantic entropy, chỉ cần một lần sinh. Theo kết quả tìm kiếm, tổng quát hóa ra ngoài phân phối tốt hơn probe đoán độ đúng trực tiếp |
| Internal-state, dạng dài | [Real-Time Detection of Hallucinated Entities, arXiv 2509.03531](https://arxiv.org/abs/2509.03531) (2025, bản sửa 2026) | Probe tuyến tính ở mức token, gán nhãn bằng web search, phát hiện thực thể bịa ngay khi sinh. Với Llama-3.3-70B: AUC 0.90 so với 0.71 của semantic entropy (abstract bản hiện tại trên arXiv). Snippet trong kết quả tìm kiếm ghi 0.87 thay cho 0.90, có thể từ bản v1. Probe huấn luyện trên thực thể vẫn bắt được đáp án sai trong bài toán suy luận |
| Phản biện probe | [Representation-based Broad Hallucination Detectors Fail to Generalize OOD, arXiv 2509.19372](https://arxiv.org/abs/2509.19372) (Findings EMNLP 2025) | Hiệu năng cao trên RAGTruth phần lớn do tương quan giả trong dữ liệu. Kiểm soát xong thì phương pháp tốt nhất không hơn linear probe, và ngoài phân phối thì gần ngẫu nhiên |
| Lý thuyết | [Why Language Models Hallucinate, arXiv 2509.04664](https://arxiv.org/abs/2509.04664) (2025) | Coi hallucination như lỗi phân loại nhị phân. Hallucination tồn tại vì cách chấm benchmark chỉ tính độ chính xác, nên đoán khi không chắc có lợi hơn nói "không biết" |
| Reasoning model | [Reasoning Models Hallucinate More (FSPO), arXiv 2505.24630](https://arxiv.org/abs/2505.24630) (NeurIPS 2025) | RL fine-tuning cho suy luận làm tăng đáng kể hallucination. FSPO kiểm tra tính đúng sự thật của từng bước suy luận và điều chỉnh advantage ở mức token |
| Reasoning model | [Are Reasoning Models More Prone to Hallucination?, arXiv 2505.23646](https://arxiv.org/abs/2505.23646) (2025, thông tin từ kết quả tìm kiếm) | Trên SimpleQA và TriviaQA, một số reasoning model kém mô hình nền. Truy nguyên do lặp lỗi và chuỗi suy nghĩ không khớp đáp án |
| Trích dẫn | [ALCE, arXiv 2305.14627](https://arxiv.org/abs/2305.14627) (EMNLP 2023) | Benchmark đánh giá tự động câu trả lời kèm trích dẫn. Hệ tốt nhất khi đó vẫn thường thiếu nguồn ủng hộ đầy đủ |
| Trích dẫn | [Correctness is not Faithfulness in RAG Attributions, arXiv 2412.18004](https://arxiv.org/abs/2412.18004) (2024; kết quả tìm kiếm ghi ICTIR 2025) | Post-rationalization: mô hình trả lời từ trí nhớ rồi mới tìm tài liệu khớp để dẫn. Đến 57% trích dẫn thiếu faithfulness |
| Trích dẫn | [Attributable Post-Rationalization in RAG Citations, arXiv 2609.23053](https://arxiv.org/abs/2609.23053) (2026) | Trên câu hỏi dựa trên Wikipedia, khoảng 1/7 (khoảng 14%) trích dẫn không faithful. Agent huấn luyện bằng RLVR post-rationalize ngang mô hình nền. Chạy hoàn toàn trên GPU Kaggle miễn phí. Lưu ý: con số 57% của 2412.18004 và 14% ở đây đến từ thiết lập khác nhau, không so trực tiếp được |
| Đa ngôn ngữ | [Do LLM hallucination detectors suffer from low-resource effect?, arXiv 2601.16766](https://arxiv.org/abs/2601.16766) (EACL 2026) | Độ chính xác tác vụ giảm mạnh ở ngôn ngữ ít tài nguyên, còn detector giảm ít hơn nhiều. Detector tốt trong cùng ngôn ngữ nhưng hỏng khi chuyển ngôn ngữ mà không có giám sát trong ngôn ngữ đích. Abstract chỉ nêu tên tiếng Anh và tiếng Bengal |
| Tiếng Việt | [DSC2025 ViHallu Challenge, arXiv 2601.04711](https://arxiv.org/abs/2601.04711) (2026) | 10,000 bộ ba (ngữ cảnh, prompt, câu trả lời), ba nhãn: không hallucination, intrinsic, extrinsic. 111 đội. Hệ tốt nhất đạt macro-F1 84.80% so với 32.83% của baseline encoder. Hallucination intrinsic vẫn khó nhất |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **ViHallu, arXiv 2601.04711.** Dữ liệu tiếng Việt có nhãn, giấy phép mở, là nền cho HD1 và HD2. Cần đọc toàn văn để biết câu trả lời do mô hình nào sinh, vì probe cần hidden state của đúng mô hình đã sinh.
2. **Obeso et al., arXiv 2509.03531.** Phương pháp probe rẻ, dữ liệu công khai, đã chạy tới 70B. Nên đọc cùng phản biện 2509.19372 để thiết kế đánh giá ngoài phân phối cho chặt.
3. **Farquhar et al., Nature 2024.** Nền tảng của semantic entropy. Cần hiểu kỹ bước gom cụm theo nghĩa (dùng NLI) trước khi làm HD2.

## Liên hệ với chủ đề khác
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): RL cho suy luận làm tăng hallucination; RLVR không làm trích dẫn faithful hơn.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): LLM judge hay được dùng để gán nhãn hallucination và chấm factuality.
- [llm-nli](../../nli-semantics/llm-nli/README.md): semantic entropy và kiểm tra trích dẫn đều dựa vào mô hình NLI (Natural Language Inference: suy diễn quan hệ kéo theo giữa hai câu).
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): ViHallu và chất lượng mô hình tiếng Việt.
- [lvlm-hallucination](../../multimodal-lvlm/lvlm-hallucination/README.md): hallucination ở mô hình thị giác–ngôn ngữ.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): cùng hạ tầng RAG; trích dẫn và retrieval là bề mặt chung.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submission và ARR 2026 (tháng 8, tháng 10; chỉ bài OpenReview trả về công khai); arXiv API cho bài 2026-10 đến 2026-12. Truy vấn ghi ở mục C của [gaps.md](gaps.md). **Các bài dưới đây chưa qua bình duyệt, kết quả có thể đổi.** Bài ẩn danh nên không ghi tác giả. Chỉ đọc abstract; số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Uncertainty đa ngôn ngữ | [What English-Only, Non-Frontier Evaluation Misses About Consistency-Based Confidence Estimation](https://openreview.net/forum?id=AwPclR0QPz) | ICLR 2027 submission, đang review | Kết quả về phương pháp dựa trên self-consistency phần lớn đến từ đánh giá tiếng Anh trên mô hình nhỏ. Thử 9 ngôn ngữ, 17 mô hình: self-consistency kém hơn ngoài tiếng Anh ở cả 17. Verbalized confidence của các mô hình Claude mới hơn self-consistency dù chỉ một lần gọi. Rosetta dùng bản dịch làm nhiễu đa ngôn ngữ, thu hẹp khoảng cách ngôn ngữ cùng ngân sách gọi. Abstract không liệt kê 9 ngôn ngữ |
| Semantic entropy | [Minimax Semantic Entropy for Four Meanings from Weak Pairwise Judgments](https://openreview.net/forum?id=KJwkXJ9y93) | ICLR 2027 submission, đang review | Bài lý thuyết: khi judge so cặp (ví dụ NLI) yếu, không xếp được câu trả lời theo nghĩa, entropy vẫn có thể ước lượng được từ thống kê đồ thị phán quyết. Đưa ra tốc độ minimax và ngưỡng độ mạnh của judge cần cho ba và bốn nghĩa |
| Probe chuyển giữa mô hình | [Semantic Uncertainty Probes Across Language Models](https://openreview.net/forum?id=NLLlXXFWJB) | ICLR 2027 submission, đang review | Học ánh xạ tuyến tính giữa hidden state của mô hình nguồn và đích, không cần nhãn semantic entropy phía đích, rồi dùng lại probe nguồn. Trên 21 cặp khác họ và cỡ, probe chuyển giao lấy lại phần lớn hiệu năng của probe huấn luyện trực tiếp, có khi bằng hoặc hơn |
| Probe chuyển giữa mô hình | [SHaDe: Transferable Hallucination Detection across Heterogeneous Language Models](https://openreview.net/forum?id=KdG2bULd3R) | ARR Oct 2026 submission (công khai trên OpenReview) | Một probe huấn luyện trên nhiều mô hình nguồn, áp cho mô hình đích chưa thấy, qua không gian "khoảng cách tới anchor" chung và căn độ sâu tương đối. Sáu mô hình, bốn bộ QA: 82.5 macro AUROC, hơn token entropy 3.1 điểm. Khi đổi cả mô hình lẫn dữ liệu thì thua token entropy, nhưng kết hợp với token entropy thì tốt hơn ở cả sáu trường hợp |
| Phản biện probe | [Entropy Shortcut in LLM Correctness Probes](https://openreview.net/forum?id=kgDnO2WYhp) | ICLR 2027 submission, đang review | Nhiều câu sai có entropy lấy mẫu thấp. Linear probe đoán độ đúng không phân biệt được câu sai entropy thấp với câu đúng entropy cao, vì probe học lối tắt "entropy thấp thì đúng". Đề xuất detector giảm lối tắt này; bốn LLM và năm MLLM, tám bộ dữ liệu |
| Phản biện probe | [Do Context-Reliance Directions Transfer to Hallucination Detection in RAG?](https://openreview.net/forum?id=nwcjxt1UEP) | ICLR 2027 submission, đang review | 15 bộ dữ liệu đối chiếu để lấy một hướng "dựa vào context" trên Llama 1B và 8B, chấm trên RAGTruth. AUROC tốt nhất 0.56–0.68 (1B) và 0.59–0.70 (8B), so với hướng ngẫu nhiên trung bình 0.57 và 0.58, và hướng fit trong miền 0.77 và 0.84. Các hướng gần trực giao cho kết quả như nhau |
| Probe theo giai đoạn | [From Prefill to Decoding: Rethinking Hallucination Detection Throughout LLM Inference](https://openreview.net/forum?id=9xe4sVWLN7) | ICLR 2027 submission, đang review | Tín hiệu ở giai đoạn prefill và decoding bổ sung cho nhau. Cascade: probe lớp giữa lúc prefill lọc ca dễ, phần còn lại kiểm ở các đơn vị ngữ nghĩa khi decode. Hơn probe một giai đoạn, nhanh hơn chỉ kiểm lúc decode. Hai LLM mở, ba bộ QA |
| Trích dẫn | [Right Document, Wrong Sentence: Diagnosing Citation Failures in RAG](https://openreview.net/forum?id=ZsnW1BmWPu) | ARR Oct 2026 submission (công khai trên OpenReview) | Đo cả độ đúng, độ ủng hộ của trích dẫn và mức "dựa vào" bằng chứng (likelihood đổi thế nào khi bỏ hoặc thay bằng chứng). 38.349 câu có trích dẫn, tám mô hình mở. Hallucination hoàn toàn hiếm (1.6%); 56% lỗi là dẫn sai câu trong đúng tài liệu. Huấn luyện riêng cho trích dẫn giúp dẫn đúng hơn nhưng không làm mô hình dựa vào bằng chứng nhiều hơn |
| Trích dẫn ngoài tiếng Anh | [Unreliable Citations in Answers to Dutch Legal Questions](https://openreview.net/forum?id=t1p6X0ml8y); [PoliRAG-Bench (tiếng Ba Lan)](https://openreview.net/forum?id=emn5ErkMT8) | ARR Oct 2026 submission (công khai trên OpenReview) | Bài pháp luật Hà Lan: 40 câu hỏi, bốn mô hình; đưa văn bản pháp luật truy xuất vào tăng tỷ lệ mã trích dẫn giải được từ 46.2% lên 98.0%, kiểm và sửa sau khi sinh không tăng số mã đúng. PoliRAG-Bench: RAG có trích dẫn tiếng Ba Lan, bốn miền gồm hành chính, 14 mô hình |
| Trích dẫn tiếng Việt | [ViOMuRe, arXiv 2612.27085](https://arxiv.org/abs/2612.27085) | arXiv 2026-12, chưa thấy venue | Benchmark QA có trích dẫn nhiều tài liệu cho tiếng Việt: 5.452 mục LLM sinh, tập vàng 188 mục người kiểm, bằng chứng mức câu, có câu không có đáp án. 13 mô hình: câu đúng thường không dẫn đủ câu ủng hộ; với mô hình tốt chủ yếu là đặt trích dẫn sai chỗ, yêu cầu dẫn từng câu sửa được phần lớn. LLM verifier thử nghiệm bỏ sót đa số lỗi cần suy luận qua nhiều đoạn |
| Đa ngôn ngữ, phương ngữ | [WAHM: Measuring Hallucination Drift Across Arabic Varieties](https://openreview.net/forum?id=b24N6LuFtw) | ARR Oct 2026 submission (công khai trên OpenReview) | 300 câu hỏi sự thật song song ở MSA và bốn phương ngữ Ả Rập. Đo Hallucination Drift Score (chênh lệch tỷ lệ hallucination giữa phương ngữ và MSA). Drift dương nhất quán nhất ở tiếng Ả Rập Sudan: HDS ước lượng +10.1 (ALLaM), +10.5 (Fanar base), +7.7 (GPT-5.5) phần trăm, chấm bằng judge AraBERT tự động |
| Hallucination trong suy luận | [PHRBench: A Behavioral Evaluation of Post-Hallucination Reasoning](https://openreview.net/forum?id=2uikfKJq3r) | ICLR 2027 submission, đang review | Khi tiền đề sai đã nằm trong context, 18 mô hình hiếm khi tự sửa thành công; sửa thành công đi kèm cập nhật niềm tin thường xuyên hơn dọc trace. Một bộ dự đoán nhẹ từ đặc điểm prompt đạt AUROC 0.847 |
