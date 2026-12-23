---
title: "Chủ đề: Knowledge editing cho LLM"
type: topic
topic: llm-factuality/knowledge-editing
status: active
owner:
date: 2026-12-23
---

# Knowledge editing cho LLM

- **Knowledge editing (model editing):** sửa một sự thật cụ thể trong LLM (ví dụ "Thủ tướng Anh là X" thành "là Y") mà không huấn luyện lại, và không làm hỏng kiến thức khác. Ba tiêu chí cổ điển: *reliability* (câu hỏi về fact đã sửa trả lời đúng), *generalization* (diễn đạt khác vẫn đúng), *locality* (fact không liên quan giữ nguyên). Về sau thêm *portability* (hệ quả suy ra từ fact đã sửa cũng phải đổi).
- **Các họ phương pháp:** *locate-then-edit* (tìm lớp MLP lưu fact rồi sửa trọng số: ROME, MEMIT, AlphaEdit), *hypernetwork* (mạng phụ sinh cập nhật trọng số: MEND, RLEdit), *memory-based* (lưu bản sửa ở bộ nhớ phụ, không đụng trọng số gốc: GRACE, WISE), *in-context editing* (đưa fact mới vào prompt: IKE) và editing dựa trên retrieval (MeLLo, CLEVER-CKE).
- **Benchmark:** CounterFact và zsRE (một fact, một câu hỏi), MQuAKE (câu hỏi nhiều bước suy ra từ fact đã sửa), RippleEdits (*ripple effect*: các fact liên đới phải đổi theo), WikiBigEdit (bản sửa thật từ Wikidata, quy mô lớn).
- **Lifelong/sequential editing:** sửa liên tục hàng nghìn fact. Các phương pháp locate-then-edit thường quên dần rồi sụp đột ngột (*collapse*), kèm giảm năng lực chung.

**Phạm vi:** chủ đề này xét việc **cập nhật hoặc sửa** kiến thức trong mô hình (và so với cách đưa kiến thức qua context hay RAG). Xóa kiến thức (unlearning) thuộc [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md). Phát hiện hallucination thuộc [hallucination-detection](../hallucination-detection/README.md). Cập nhật memory ngoài của agent qua nhiều phiên thuộc [agent-memory](../../llm-agents/agent-memory/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs/html, OpenAlex để kiểm venue). Chỉ đọc abstract, chưa đọc toàn văn bài nào (riêng BMIKE-53 và ViAdminShift có tìm từ khóa trong bản HTML). Venue lấy từ comment hoặc journal-ref trên trang arXiv; chỗ nào ghi "theo OpenAlex" là trang arXiv không ghi venue và venue lấy từ bản ghi OpenAlex.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Nền tảng | [ROME, arXiv 2202.05262](https://arxiv.org/abs/2202.05262) (NeurIPS 2022; trước phạm vi 2023 nhưng là nền) | Causal tracing cho thấy fact nằm ở MLP lớp giữa khi xử lý token chủ thể; sửa bằng cập nhật hạng một. Giới thiệu tập CounterFact |
| Nền tảng | [MEND, arXiv 2110.11309](https://arxiv.org/abs/2110.11309) (ICLR 2022; trước phạm vi, là nền) | Mạng phụ biến đổi gradient fine-tune qua phân rã hạng thấp; huấn luyện trên 1 GPU dưới một ngày cho mô hình trên 10B |
| Locate-then-edit | [MEMIT, arXiv 2210.07229](https://arxiv.org/abs/2210.07229) (ICLR 2023, theo OpenAlex) | Sửa hàng loạt, mở rộng tới hàng nghìn fact trên GPT-J 6B và GPT-NeoX 20B |
| Locate-then-edit | [AlphaEdit, arXiv 2410.02355](https://arxiv.org/abs/2410.02355) (ICLR 2025 Oral) | Chiếu cập nhật vào null space của kiến thức cần giữ; tăng trung bình 36.7% cho các phương pháp locate-then-edit chỉ bằng một dòng code |
| Locate-then-edit | [AnyEdit, arXiv 2502.05628](https://arxiv.org/abs/2502.05628) (ICML 2025, theo OpenAlex) | Sửa kiến thức dạng dài (thơ, code, chứng minh) bằng cách chia chunk và sửa tuần tự; hơn baseline 21.5% trên UnKEBench, AKEW, EditEverything |
| In-context | [IKE, arXiv 2305.12740](https://arxiv.org/abs/2305.12740) (EMNLP 2023, theo OpenAlex) | Sửa fact bằng demonstration trong prompt, không cập nhật trọng số. Trên GPT-J 6B cạnh tranh với phương pháp gradient và ít tác dụng phụ hơn |
| Memory-based, lifelong | [GRACE, arXiv 2211.11031](https://arxiv.org/abs/2211.11031) (NeurIPS 2023) | Codebook key-value rời rạc trong latent space, không đổi trọng số; hàng nghìn bản sửa tuần tự |
| Memory-based, lifelong | [WISE, arXiv 2405.14768](https://arxiv.org/abs/2405.14768) (NeurIPS 2024) | Chỉ ra "tam giác bất khả" reliability, generalization, locality khi sửa lifelong. Bộ nhớ phụ có router và knowledge sharding |
| Hypernetwork, lifelong | [RLEdit, arXiv 2502.05759](https://arxiv.org/abs/2502.05759) (ICML 2025) | Coi editing lifelong bằng hypernetwork là bài toán RL; tăng 59.24% và chỉ cần 2.11% thời gian so với đa số phương pháp |
| Benchmark, multi-hop | [MQuAKE, arXiv 2305.14795](https://arxiv.org/abs/2305.14795) (EMNLP 2023) | Câu hỏi nhiều bước suy ra từ fact đã sửa. Phương pháp hiện có nhớ fact đã sửa nhưng sụp ở câu nhiều bước; MeLLo (lưu fact ngoài, prompt lặp) vượt xa |
| Benchmark, ripple | [RippleEdits, arXiv 2307.12976](https://arxiv.org/abs/2307.12976) (TACL 2024) | 5K bản sửa với nhiều kiểu ripple effect. Phương pháp hiện có không thay đổi nhất quán; baseline in-context editing đạt điểm tốt nhất |
| Đánh giá, tác dụng phụ | [Editing LLMs: Problems, Methods, Opportunities, arXiv 2305.13172](https://arxiv.org/abs/2305.13172) (EMNLP 2023) | Tổng quan và so sánh thực nghiệm các phương pháp, kèm benchmark mới; nền của EasyEdit |
| Đánh giá, tác dụng phụ | [Pitfalls of Knowledge Editing, arXiv 2310.02129](https://arxiv.org/abs/2310.02129) (ICLR 2024) | Hai rủi ro: knowledge conflict (sửa các fact mâu thuẫn logic) và knowledge distortion (làm méo cấu trúc kiến thức) |
| Đánh giá, tác dụng phụ | [Model Editing Harms General Abilities, arXiv 2401.04700](https://arxiv.org/abs/2401.04700) (EMNLP 2024) | 4 phương pháp, 3 LLM, 8 tác vụ: sửa fact làm giảm năng lực chung. RECT điều chuẩn độ thay đổi trọng số, giữ trên 94% hiệu quả editing |
| Lifelong, collapse | [Gradual and Catastrophic Forgetting, arXiv 2401.07453](https://arxiv.org/abs/2401.07453) (Findings ACL 2024) | ROME và MEMIT sửa tuần tự: quên dần rồi quên đột ngột, giới hạn khả năng mở rộng |
| Lifelong, collapse | [Should We Really Edit LMs?, arXiv 2410.18785](https://arxiv.org/abs/2410.18785) (NeurIPS 2024) | Năng lực chung chỉ giữ được trong vài chục bản sửa; mô hình instruction-tuned và mô hình lớn bền hơn; an toàn của mô hình đã sửa giảm đáng kể |
| Lifelong, collapse | [StableEdit, arXiv 2605.11836](https://arxiv.org/abs/2605.11836) (ICML 2026) | Các editor bền lâu đều dùng Lifelong Normalization; bỏ đi là sụp ngay. Chứng minh lý thuyết về cập nhật gần trực giao, norm bị chặn; thêm warm-up và full whitening |
| Lifelong, collapse | [Norm Anchors (NAS), arXiv 2602.02543](https://arxiv.org/abs/2602.02543) (arXiv 2026, chưa thấy venue) | Sụp do vòng phản hồi norm dương, norm tăng gần hàm mũ. Đưa value vector về norm tham chiếu của mô hình gốc: kéo dài horizon hơn 4 lần, tăng 72.2% hiệu quả dài hạn. (Kết quả tìm kiếm trích bản cũ ghi 51.9 lên 89.3; abstract hiện tại không ghi) |
| Đánh giá thực tế | [The Mirage of Model Editing, arXiv 2502.11177](https://arxiv.org/abs/2502.11177) (ACL 2025) | Benchmark QAEdit và khung WILD. Sửa một lần chỉ đạt 38.5% so với 96.8% từng báo; nguyên nhân chính là teacher forcing lúc test làm lộ đáp án. Sửa tuần tự hỏng nặng chỉ sau 1000 bản sửa |
| Editing vs RAG | [WikiBigEdit, arXiv 2503.05683](https://arxiv.org/abs/2503.05683) (ICML 2025) | Hơn 500K cặp QA từ bản sửa Wikidata thật, tự mở rộng theo thời gian. So editing với retrieval augmentation và continual fine-tuning. (Kết quả tìm kiếm ghi RAG gần gấp ba độ đúng; abstract không ghi số) |
| Editing vs RAG | [Revisiting Parameter-Based KE, arXiv 2606.00570](https://arxiv.org/abs/2606.00570) (ICML 2026) | Phân tích lý thuyết "dimensional collapse": sửa cục bộ lan theo hướng mong manh, gây sụp suy luận. Baseline retrieval đơn giản thắng mọi phương pháp sửa tham số ở mọi điều kiện |
| Đa ngôn ngữ | [Cross-Lingual Knowledge Editing, arXiv 2309.08952](https://arxiv.org/abs/2309.08952) (ACL 2024) | Dịch zsRE Anh sang Trung (Bi-ZsRE); sửa bằng một ngôn ngữ, đo ở ngôn ngữ kia theo 4 tiêu chí |
| Đa ngôn ngữ | [CROLIN-MQUAKE, arXiv 2407.10275](https://arxiv.org/abs/2407.10275) (Findings EMNLP 2024, theo OpenAlex) | MQuAKE song song đa ngôn ngữ; khoảng cách lớn giữa cross-lingual và tiếng Anh. CLEVER-CKE (retrieve, verify, generate) tăng tới 30% trên 3 LLM, 8 ngôn ngữ |
| Đa ngôn ngữ | [MLaKE, arXiv 2404.04990](https://arxiv.org/abs/2404.04990) (COLING 2025) | 4.072 câu multi-hop, 5.360 câu single-hop, 5 ngôn ngữ (Anh, Trung, Nhật, Pháp, Đức). Tổng quát hóa tốt hơn giữa ngôn ngữ cùng họ |
| Đa ngôn ngữ | [BMIKE-53, arXiv 2406.17764](https://arxiv.org/abs/2406.17764) (ACL 2025) | In-context editing cross-lingual trên 53 ngôn ngữ, gộp zsRE, CounterFact, WikiFactDiff. Ngôn ngữ không dùng chữ Latin kém hơn. **Có tiếng Việt** (thấy "vi, Vietnamese, Austroasiatic" trong bảng phụ lục bản HTML); dữ liệu theo abstract là gộp từ dataset tiếng Anh, chưa đọc cách dịch |
| Đa ngôn ngữ | [CLM-Bench, arXiv 2601.17397](https://arxiv.org/abs/2601.17397) (EACL 2026, MME workshop) | 1.010 cặp CounterFact gốc văn hóa Trung Quốc, căn với tiếng Anh. Bản sửa ở một ngôn ngữ không lan sang ngôn ngữ kia; edit vector Trung và Anh gần trực giao |
| Đa ngôn ngữ | [Editing Across Languages (survey), arXiv 2505.14393](https://arxiv.org/abs/2505.14393) (EMNLP 2025) | Phân loại phương pháp multilingual KE, nêu vấn đề mở: language anisotropy, độ phủ đánh giá, mở rộng số bản sửa |
| Tiếng Việt | [ViAdminShift, arXiv 2611.03171](https://arxiv.org/abs/2611.03171) (arXiv 2026, chưa thấy venue) | Sự kiện thật: 1/7/2025 Việt Nam giảm 63 tỉnh còn 34. 7.995 item, 2.281 đoạn truy xuất trước và sau cải cách, 400 địa chỉ không dấu. Ít nhất 20/67 mô hình biết cải cách nhưng vẫn trả lời theo tỉnh cũ; phần kết luận ghi fine-tuning hoặc knowledge editing là việc tương lai |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **The Mirage of Model Editing, arXiv 2502.11177 (ACL 2025).** Khung đánh giá WILD bỏ teacher forcing; nên dùng làm giao thức đánh giá cho mọi gap dưới đây (KE1, KE3).
2. **ViAdminShift, arXiv 2611.03171.** Dữ liệu cập nhật kiến thức thật bằng tiếng Việt, có quan hệ nhiều bước (địa chỉ, xã, tỉnh) và biến thể không dấu; tác giả tự nêu editing là việc chưa làm. Nền cho KE1.
3. **CLM-Bench, arXiv 2601.17397.** Phương pháp dựng benchmark gốc văn hóa thay vì dịch; khuôn cho KE2 với cặp Việt–Anh.

## Liên hệ với chủ đề khác
- [machine-unlearning](../../llm-security-privacy/machine-unlearning/README.md): xóa kiến thức là anh em của sửa kiến thức; locality và relearning đo tương tự.
- [hallucination-detection](../hallucination-detection/README.md): editing thường được biện minh là sửa hallucination về fact.
- [agent-memory](../../llm-agents/agent-memory/README.md): memory-based editing (GRACE, WISE, MeLLo) gần với cập nhật memory ngoài; Memora cũng đo việc dùng fact lỗi thời.
- [text-embeddings-reranking](../../information-retrieval/text-embeddings-reranking/README.md): editing dựa trên retrieval cần retriever lấy đúng fact đã sửa, kể cả cross-lingual (CLEVER-CKE).
- [sparse-autoencoders](../../llm-interpretability/sparse-autoencoders/README.md): định vị fact trong mô hình (causal tracing, neuron, circuit) là nền của locate-then-edit.
- [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md): 2410.18785 báo editing làm giảm an toàn của mô hình đã căn chỉnh.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): ViAdminShift và độ cập nhật kiến thức của mô hình tiếng Việt (KE1, KE2).

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submission và ARR 2026 (tháng 8, tháng 10; chỉ bài OpenReview trả về công khai); arXiv API cho bài 2026-10 đến 2026-12. Truy vấn ghi ở mục C của [gaps.md](gaps.md). **Các bài dưới đây chưa qua bình duyệt, kết quả có thể đổi.** Bài ẩn danh nên không ghi tác giả. Chỉ đọc abstract; số liệu lấy từ abstract.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Đánh giá, tác dụng phụ | [Self-Improvement Silently Reverts Knowledge Edits](https://openreview.net/forum?id=WT5Lkttltq) | ARR Oct 2026 submission (công khai trên OpenReview) | Vài vòng self-improvement hướng factuality xóa nhiều bản sửa và làm mô hình nói lại giá trị cũ, kể cả với cập nhật thật 2024–2025, trong khi chất lượng chung vẫn tăng. Llama-3.1-8B: bốn vòng xóa 36% bản sửa đã giữ được. Nguyên nhân: editing đổi điều mô hình nói nhiều hơn điều mô hình chấp nhận là đúng, nên self-judge vẫn thích giá trị cũ. Đăng ký bản sửa với judge và đóng băng tới lớp đã sửa giữ ít nhất 98% |
| Đánh giá, tác dụng phụ | [How Can Knowledge Edits Better Withstand Fine-Tuning?](https://openreview.net/forum?id=S6KEz0HdWu) | ARR Oct 2026 submission (công khai trên OpenReview) | SFT sau khi sửa làm mất bản sửa kể cả khi dữ liệu SFT không nhắc chủ thể. Ràng buộc bảo toàn của AlphaEdit để update rò sang input thường. LANE hiệu chỉnh không gian sửa của AlphaEdit: độ chính xác sinh trên fact đã sửa sau SFT tăng từ 53.9% lên 80.0% (Llama-3-8B) |
| Mâu thuẫn với kiến thức cũ | [From Fact Overwriting to Causal Editing (CODE)](https://openreview.net/forum?id=aIkHSqxEGa) | ICLR 2027 submission, đang review | Ghi đè fact rời rạc gây "epistemic dissonance": niềm tin cũ khiến mô hình phủ nhận chính bản sửa. Stress test cho tỷ lệ tự bác bỏ 95.6%; đưa kèm câu chuyện nhân quả giảm còn 6.6%. CODE (causal bootstrapping và on-policy distillation) giảm còn 1.8%, multi-hop tới 83.5% trên LLaMA-3.1 và Qwen-2.5 |
| Đánh giá lại khả năng tổng quát | [Generalizable Model Editing Could Be More Than Direct Generalization](https://openreview.net/forum?id=oauW9dlXcI) | ICLR 2027 submission, đang review | Trong thiết lập chatbot–người dùng "in-the-wild" với mô hình mới, cả phương pháp sửa cổ điển cũng tổng quát hóa trôi chảy, trái với đồng thuận rằng tổng quát hóa rất khó. Lập luận "direct generalization" có vấn đề identifiability; đề xuất nhìn theo "compositional generalization" |
| Đánh giá khả năng tổng quát | [Assessing and Improving Factual Internalization in Knowledge Editing (GATE, FIRM)](https://openreview.net/forum?id=eKG6PCrkf6) | ARR Oct 2026 submission (công khai trên OpenReview) | Phương pháp locate-then-edit hay hỏng ở câu hỏi đảo chiều hoặc phán đoán mâu thuẫn, tức chỉ nhớ fact ở dạng đã sửa. GATE kiểm bằng nhiều dạng thăm dò ngữ nghĩa và logic; FIRM thêm ràng buộc từ nhiều dạng của cùng fact vào mục tiêu sửa |
| Lifelong, collapse | [HoReN: Normalized Hopfield Retrieval for Large-Scale Sequential Model Editing](https://openreview.net/forum?id=nissixw14X) | ICLR 2027 submission, đang review | Editor dạng codebook bọc một lớp MLP, truy hồi theo góc trên mặt cầu và làm mịn truy vấn bằng động lực Hopfield. 50K bản sửa tuần tự trên ZsRE vẫn trên 0.93, trong khi baseline sụp hoặc giảm mạnh trước 10K. Có thử WikiBigEdit và UnKE |
| Lifelong, collapse | [Editing Where It Matters Less (LessEdit)](https://openreview.net/forum?id=H3WMI1UjHC) | ICLR 2027 submission, đang review | Trong không gian còn ghi được của editor null-space, chọn hướng ít làm trôi activation chung. 3.000 bản sửa tuần tự trên LLaMA-3 8B (ZsRE, CounterFact, WikiBigEdit): hơn AlphaEdit 13.9 điểm (độ tin cậy và tổng quát hóa chấm bằng LLM judge), năng lực gốc 60.3 so với 46.7 |
| Lifelong, memory ngoài | [The Capacity Limits of Sequential Knowledge Editing (MoKE)](https://openreview.net/forum?id=7hft2Uhpmd) | ICLR 2027 submission, đang review | Giữ mô hình đóng băng, lưu hidden value tối ưu của mỗi bản sửa vào memory ngoài với nhiều key theo ngữ cảnh. Giao thức 3.000 bản sửa (GPT2-XL, Llama3-8B): tốt nhất ở 15/18 metric; specificity CounterFact tăng 35.0 và 49.8 điểm so với DeltaEdit. Ổn định ở 10.000 bản sửa; cái giá là memory tăng tuyến tính và kích hoạt nhầm tăng |
| Multi-hop | [StructKE: Mitigating Structural Degradation in Multi-Hop Knowledge Editing](https://openreview.net/forum?id=DtgrB4G2Zy) | ICLR 2027 submission, đang review | In-context editing bền ở câu một fact nhưng hỏng ở multi-hop do "structural degradation": mô hình đi tắt hoặc dừng sớm. Dự đoán số bước, lọc đường suy luận theo số bước, điền có xét mâu thuẫn rồi xếp hạng |
| Xung đột kiến thức giữa ngôn ngữ | [Where's Waldo? Query-language Preference under Cross-lingual Knowledge Disparities](https://openreview.net/forum?id=4bR5VUQ1G3) (ICLR 2027); [Which Knowledge Prevails? (CLEAR)](https://openreview.net/forum?id=k3lSZt7hNm) (ARR Oct 2026) | ICLR 2027 submission, đang review; ARR Oct 2026 submission (công khai trên OpenReview) | Waldo: 12K cặp QA từ Wikipedia, 5 ngôn ngữ. Khi các phiên bản ngôn ngữ mâu thuẫn, câu trả lời bám theo tài liệu cùng ngôn ngữ với câu hỏi. CLEAR: 10 ngôn ngữ, sáu LLM; cách giải quyết xung đột phụ thuộc loại kiến thức (suy luận hay thực thể) và cấu hình ngôn ngữ, không có thứ bậc "ngôn ngữ có thẩm quyền" chung |
