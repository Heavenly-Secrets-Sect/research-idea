---
title: Gap của SSM, linear attention và mô hình lai
type: gap-analysis
topic: llm-architecture/ssm-linear-attention
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: SSM, linear attention và mô hình lai attention+SSM

**Phạm vi đã tra (2026-12-23):** 9 lần web search: hybrid linear attention và recall 2026; distill Transformer sang linear attention hoặc hybrid 2026; SSM đa ngôn ngữ và ngôn ngữ ít tài nguyên; Mamba-3; recall hybrid đa ngôn ngữ và needle xuyên ngôn ngữ; Mamba, RWKV, linear attention cho tiếng Việt; distill hoặc linearize và suy giảm ở ngôn ngữ ngoài tiếng Anh; hybrid cho reasoning với chuỗi suy nghĩ dài; survey "Preserving Memory Function in Hybrid Language Models". Đối chiếu metadata của khoảng 35 bài qua arXiv API và trang arXiv abs, cộng trang ACL Anthology của bài Bangla (MRL 2026). Chỉ đọc abstract, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| SSM thuần có kém Transformer ở recall và copy không, vì sao | Đã lấp (lý thuyết và thực nghiệm, tiếng Anh) | Zoology 2312.04927, Repeat After Me 2402.01032, Based 2402.18668 |
| Gating cộng delta rule có cải thiện recall của linear attention không | Đã lấp | DeltaNet 2406.06484, Gated DeltaNet 2412.06464, RWKV-7 2503.14456, Kimi Linear 2510.26692 |
| State tracking với state cố định | Đã có | RWKV-7 2503.14456 (nhận dạng mọi ngôn ngữ chính quy), Mamba-3 2603.15569 (state phức) |
| Tỷ lệ và vị trí attention trong hybrid | Lấp phần lớn (tiếng Anh, tới 3B) | 2507.06457 (72 mô hình, tỷ lệ 3:1 đến 6:1), 2510.04800, 2510.26912 (tuần tự hay song song) |
| Trong hybrid, retrieval nằm ở attention hay ở SSM | Đã có | 2510.19861 (bỏ attention thì retrieval về 0%), 2610.06750, 2612.01267 |
| Distill Transformer sang SSM/hybrid với ít token | Đã lấp (tiếng Anh) | 2408.15237, MOHAWK 2408.10189, LoLCATs 2410.10254, Llamba 2502.14458, HALO 2601.22156, HyLo 2604.24715 |
| Chỉ giữ head attention quan trọng cho retrieval khi distill | Đã có (chọn head bằng tác vụ tiếng Anh) | Retrieval-Aware Distillation 2602.11374, HydraHead 2606.20097 |
| Đánh giá log-likelihood che mất khoảng cách khi sinh | Đã có | GenDistill 2603.26556 (0.2 điểm so với 20.8 điểm, theo abstract) |
| Huấn luyện thêm để kéo recall của linear attention lên | Đã có | 2611.32969 (lặp câu, đánh lại trọng số loss), 2510.26912 (dữ liệu paraphrase) |
| So sánh kiến trúc có kiểm soát ở ngôn ngữ ít tài nguyên | Lấp một phần (chỉ tiếng Bangla, mô hình 24.5M) | MRL 2026, aclanthology 2026.mrl-1.22 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **SSM1** | **Recall đa ngôn ngữ và xuyên ngôn ngữ của hybrid.** Đo needle-in-a-haystack và MQAR trên văn bản tiếng Việt, và needle tiếng Việt trong haystack tiếng Anh (và ngược lại), cho các hybrid mở (Qwen3.5, Falcon-H1, Nemotron-H, 72 checkpoint của 2507.06457) so với Transformer cùng họ. Đo theo số token và theo số ký tự, vì tiếng Việt thường tốn nhiều token hơn cho cùng nội dung nên state có thể bão hòa sớm hơn | ONERULER (2503.01996) và MLNeedle (NAACL 2025, theo kết quả tìm kiếm, chưa mở trang) chỉ đo Transformer. Các phân tích hybrid (2507.06457, 2510.19861, 2610.06750) chỉ dùng tiếng Anh. Chưa thấy công trình đo recall đa ngôn ngữ trên hybrid hay SSM trong các nguồn đã tra (search 2026-12-23: "linear attention hybrid multilingual cross-lingual retrieval needle non-English evaluation SSM", "state space model multilingual low-resource") | chưa viết |
| **SSM2** | **Distill sang hybrid có làm mất ngôn ngữ ít tài nguyên nhanh hơn không.** Chưng cất Qwen3 cỡ nhỏ (0.6–4B) sang hybrid theo công thức của 2408.15237 hoặc HALO 2601.22156, rồi đo độ giữ lại theo từng ngôn ngữ (Anh, Việt, vài ngôn ngữ Đông Nam Á) bằng cả log-likelihood và đánh giá sinh như GenDistill. Thử trộn dữ liệu tiếng Việt vào tập distill | Các bài distill báo kết quả trên benchmark tiếng Anh, dữ liệu distill vài tỷ token nghiêng về tiếng Anh. GenDistill cho thấy log-likelihood che khoảng cách khi sinh, nhưng không tách theo ngôn ngữ. Chưa thấy đo suy giảm theo ngôn ngữ sau linearize trong các nguồn đã tra (search 2026-12-23: "linearized LLM distillation Mamba multilingual non-English performance degradation languages") | chưa viết |
| **SSM3** | **Head retrieval theo ngôn ngữ trong retrieval-aware distillation.** Retrieval-Aware Distillation chọn khoảng 2% head attention bằng ablation trên tác vụ retrieval tổng hợp. 2602.22453 (Findings EMNLP 2026) thấy chỉ gần một nửa retrieval head dùng chung giữa các ngôn ngữ, có head riêng từng ngôn ngữ, và có "retrieval-transition head" ánh xạ thông tin sang ngôn ngữ đích. Câu hỏi: chọn head bằng tác vụ tiếng Anh có bỏ mất head cần cho tiếng Việt không, và chọn head theo needle xuyên ngôn ngữ có giúp không | Hai bài này chưa được nối với nhau trong các nguồn đã tra. 2602.11374 và HydraHead 2606.20097 không nhắc đa ngôn ngữ trong abstract. 2602.22453 chỉ làm trên Transformer (Qwen2.5-7B, Llama3.1-8B). Dựa trên search 2026-12-23 | chưa viết |
| **SSM4** | **So sánh kiến trúc có kiểm soát cho tiếng Việt, nhiều seed.** Lặp lại thiết kế của bài Bangla (MRL 2026) cho tiếng Việt: Transformer, Mamba-3, Gated DeltaNet, hybrid cỡ nhỏ, cùng số tham số và token, ít nhất 5 seed. Dùng minimal pair tiếng Việt (loại từ, phụ thuộc xa qua mệnh đề chen giữa) và một phép thử recall | Bài Bangla cho thấy nhiều khác biệt kiến trúc biến mất khi tính phương sai seed, Mamba-3 nhạy seed hơn. Chưa thấy mô hình hay nghiên cứu SSM nào cho tiếng Việt (search 2026-12-23: "Vietnamese Mamba language model OR Vietnamese RWKV OR Vietnamese linear attention", chỉ ra mô hình Transformer như Vi-Mistral-X, GreenMind) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| SSM1 Recall đa ngôn ngữ của hybrid | Cao | Thấp: chỉ inference trên checkpoint công khai (cỡ 0.3–9B). Cần dựng needle tiếng Việt, có thể dịch từ ONERULER | **Làm trước**. Kết quả là nền để đặt câu hỏi cho SSM2 và SSM3 |
| SSM3 Head retrieval theo ngôn ngữ | Cao | Thấp–trung bình: ablation head trên teacher cỡ 1–4B, distill nhỏ như 2602.11374 | **Hướng chính**. Ghép hai bài có sẵn, câu hỏi hẹp và kiểm chứng được |
| SSM2 Distill làm mất tiếng Việt | Trung bình–cao | Trung bình: distill vài tỷ token trên 1–4 GPU, theo HALO hoặc 2408.15237 | Dùng giao thức đánh giá sinh của GenDistill để tránh kết luận sai từ log-likelihood |
| SSM4 So sánh kiến trúc tiếng Việt | Trung bình | Thấp–trung bình: mô hình khoảng 25M, 1B token, 5 seed mỗi kiến trúc. Phần tốn công là dựng minimal pair có người kiểm | Hợp luận văn thạc sĩ. Đóng góp chính là tính tái lập, không phải SoTA |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "linear attention hybrid"; (2) "state space model multilingual"; (3) "distillation linear attention"; (4) "retrieval heads hybrid"; (5) "Mamba recall"; (6) "hybrid model multilingual"; (7) "linearization distillation Transformer to RNN"; (8) "retrieval heads multilingual"; (9) "recurrent model seed variance small scale". Venue ARR October 2026: (10) "linear attention hybrid". arXiv API, bài nộp 2026-10-01 → 2026-12-23: (11) `abs:"linear attention" AND (abs:hybrid OR abs:recall)`; (12) `(abs:Mamba OR abs:"state space") AND abs:language AND abs:multilingual`. Chỉ đọc abstract. Bài đang review chưa qua bình duyệt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| SSM1 Recall đa ngôn ngữ và xuyên ngôn ngữ của hybrid | **Bị đe dọa một phần** | Multilinguality in Hybrid Attention LLMs ([xT5agIyCVG](https://openreview.net/forum?id=xT5agIyCVG)) | Bài này mở đúng câu hỏi "hybrid ảnh hưởng đa ngôn ngữ ra sao", nêu cả động cơ chuỗi dài ở ngôn ngữ tokenize kém. Theo abstract, phân tích là interpretability về căn chỉnh biểu diễn xuyên ngôn ngữ, không phải phép đo needle hay MQAR theo ngôn ngữ. Phần còn mở: recall đo theo token và theo ký tự, needle xuyên ngôn ngữ, tiếng Việt. Phải trích bài này như công trình gần nhất |
| SSM2 Distill sang hybrid có làm mất ngôn ngữ ít tài nguyên nhanh hơn | **Bị đe dọa một phần** | xT5agIyCVG; On-Policy Attention Linearization ([YMhs6LEDZH](https://openreview.net/forum?id=YMhs6LEDZH)); ReCompose ([mWDFFC44IO](https://openreview.net/forum?id=mWDFFC44IO)) | xT5agIyCVG đã chạy distill trên dữ liệu đa ngôn ngữ và so cách xếp lớp. YMhs6LEDZH và ReCompose cho thấy năng lực mất không đều theo tác vụ (retrieval, thinking). Chưa abstract nào báo độ giữ lại tách theo ngôn ngữ ít tài nguyên. Phần còn mở: so từng ngôn ngữ, đánh giá sinh, và trộn dữ liệu tiếng Việt vào tập distill |
| SSM3 Head retrieval theo ngôn ngữ trong retrieval-aware distillation | **Vẫn mở** | IGAL ([KSvQCjYfyJ](https://openreview.net/forum?id=KSvQCjYfyJ)) | IGAL là một cách chọn head khác (theo điểm quan trọng dùng cho ngân sách KV), không xét ngôn ngữ. Truy vấn (4), (8) không ra bài nào về head retrieval theo ngôn ngữ trên hybrid. IGAL nên là baseline thứ hai bên cạnh 2602.11374 |
| SSM4 So sánh kiến trúc có kiểm soát cho tiếng Việt, nhiều seed | **Vẫn mở** | Không có | Truy vấn (9) và (12) không ra bài so kiến trúc nhiều seed cho ngôn ngữ ít tài nguyên. Competing Learning ([aNcHQ9zdZM](https://openreview.net/forum?id=aNcHQ9zdZM)) gợi ý thêm một biến cần kiểm soát: lịch huấn luyện theo giai đoạn của hybrid |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn gợi ý |
|---|---|---|---|
| SSM5 | **Lớp full attention đầu tiên có quyết định recall xuyên ngôn ngữ Anh–Việt không.** xT5agIyCVG đề xuất mô hình đa ngôn ngữ nên bắt đầu bằng lớp full attention; The Key Handoff cho thấy lớp attention là chỗ "khóa" thành đáp án. Kiểm tra bằng patching hoặc đổi thứ tự lớp ở hybrid nhỏ huấn luyện Anh–Việt: needle tiếng Việt trong haystack tiếng Anh có phụ thuộc vào vị trí lớp attention đầu tiên không | Hai bài trên chỉ xét căn chỉnh biểu diễn hoặc retrieval tiếng Anh. Chưa thấy bài nối thứ tự lớp với recall xuyên ngôn ngữ trong truy vấn (1)–(12) | xT5agIyCVG, TkiAbEpo95 (ICLR 2027 submission) |
