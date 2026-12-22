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
