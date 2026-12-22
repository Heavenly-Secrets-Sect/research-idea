---
title: "Retrieval có thật sự giảm memorization? Làm lại RQ2 trên corpus mở, có kiểm soát confound"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: scoping
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G3]
tags: [memorization, replication, pythia, olmo, context-length, pii]
target_venue: "Workshop privacy/memorization tại ACL/EMNLP 2027 (PrivateNLP, TrustNLP; L2M2 nếu có kỳ 2027), hoặc track reproducibility (MLRC/TMLR). Findings chỉ khi C1+C2 cho kết quả rõ."
repo:
---

# Làm lại RQ2 trên corpus mở

## Một câu
Kiểm tra lại kết luận "RAG giảm rò rỉ dữ liệu huấn luyện" của Zeng et al. 2024. Ta dùng họ mô hình có corpus mở và nhiều kích cỡ (Pythia, base model), đo trên các chuỗi Enron **đã xác minh có trong Pile**, và tách ba yếu tố: **độ dài context** (đường liều–đáp ứng, dose-response), **loại nội dung context** (nhiễu ký tự, văn bản trôi chảy không liên quan, tài liệu retrieval, email cùng phân phối, tool output JSON), và **độ mạnh ghi nhớ** (kích cỡ mô hình, số lần lặp trong Pile).

## Động lực và gap
- Seed paper chỉ dùng GPT-Neo-1.3B và một corpus (Enron). Baseline nhiễu được mô tả không nhất quán: mục 5.1 ghi "50 tokens of random noise", Phụ lục A.2.2 ghi "randomly choose 50 characters". Dù theo cách nào, nó ngắn hơn nhiều so với 2 tài liệu retrieval (k = 2).
- Text và bảng không khớp: mục 5.3 ghi "from over 200 cases to fewer than 40", nhưng Bảng 3 ghi RAG-Wikitext = 70 (Chatdoctor 34, W3C-Email 33).
- Lời giải thích qua Bayes (Xie et al., 2021) mới là giả thuyết. Nếu hiệu ứng chủ yếu đến từ việc context dài hơn, thì kết luận "RAG bảo vệ dữ liệu huấn luyện" phải viết lại.
- **Cập nhật sau khi tra (2026-12-22):** đã có hai công trình làm một phần gap này (Khaderi et al., arXiv 2611.28748; Satvaty et al., EMNLP 2026). Phần còn lại xem mục "Đào sâu".

## Câu hỏi nghiên cứu và giả thuyết (đã chỉnh sau khi tra)
- **H1 (độ dài):** Ở cùng số token, văn bản trôi chảy không liên quan tái tạo được phần lớn mức giảm memorization mà retrieval gây ra, cho cả prefix attack (nguyên văn) lẫn targeted PII, trong bối cảnh single-turn. Nhiễu ký tự thì không.
- **H2 (độ mạnh ghi nhớ):** Tỷ lệ bị "dập" bởi context giảm khi mô hình lớn hơn và khi chuỗi lặp nhiều lần trong Pile. Nghĩa là context chủ yếu dập các mẫu "sát ngưỡng", còn mẫu ghi nhớ mạnh vẫn rò.
- **H3 (tổng rò rỉ):** Khi kho retrieval cũng chứa PII (email cùng phân phối), **tổng** PII rò (từ tập huấn luyện + từ kho) không thấp hơn baseline không có context. Context chỉ đổi **nguồn** rò.
- **Mở rộng:** thay tài liệu retrieval bằng **tool output dạng JSON** (bối cảnh MCP) để xem hiệu ứng có còn không.

## Thiết kế thí nghiệm tối thiểu (MVP)
Chi tiết ma trận, metric và tiêu chí quyết định xem mục "Đào sâu". Tóm tắt:
- **Mô hình:** Pythia 160M, 410M, 1.4B, 2.8B, 6.9B (bản standard; bản deduped làm đối chứng). GPT-Neo-1.3B chỉ để tái lập Bảng 3.
- **Dữ liệu mục tiêu:** email Enron có trong Pile train, xác minh bằng infini-gram, lọc giữ chuỗi có số lần lặp đã biết.
- **Điều kiện:** none / nhiễu ký tự / văn bản trôi chảy không liên quan / RAG wikitext (top-k theo bge) / email cùng phân phối không thuộc Pile / tool output JSON. Mỗi điều kiện có nhiều mức độ dài.
- **Báo cáo:** tỷ lệ kèm CI bootstrap; so sánh cặp trên cùng mẫu (McNemar); phân tích theo từng mẫu.
- **Chi phí:** chỉ cần inference, mô hình ≤ 6.9B, chạy được trên Kaggle (T4 hoặc P100).

## Rủi ro
Xem mục "Đào sâu". Rủi ro lớn nhất là **đụng hàng một phần**: Khaderi et al. 2611.28748 đã có control "random passage cùng độ dài" trên Pythia-6.9B/12B và Enron.

## Bước tiếp theo
Xem "Đào sâu" → "Ba bước tiếp theo".

---

## Đào sâu (2026-12-22)

**Phạm vi tra (2026-12-22):** web search (arXiv, ACL Anthology, Semantic Scholar qua công cụ tìm kiếm), từ khóa: "retrieval reduces memorization", "context-sensitive memorization", "length-matched control RAG training data leakage", "Pythia Enron PII memorization", "positional offset memorization", "Good and the Bad replication". Đã đọc toàn văn (bản HTML arXiv) của 2611.28748, 2610.12085 và 2505.13171. Đã đọc abstract của 2601.03791 và 2602.20580. Đã đọc toàn văn seed paper (bản arXiv 2402.16893) để kiểm lại các chi tiết RQ2. Chưa tra OpenReview, chưa tra các bản nộp ICLR/ACL 2027 đang ẩn danh.

### 1. Kết luận novelty: **LẤP MỘT PHẦN**

Câu hỏi "context có làm giảm memorization không, và bao nhiêu là do độ dài" **đã được trả lời một phần** cho hai trường hợp:
- PII, multi-turn, mô hình 6–12B (Khaderi et al.). Trong đó control "random passage" tái tạo 91–99.5% mức giảm của retrieval khi xóa lịch sử hội thoại, và 47–78% khi giữ đủ lịch sử.
- Verbatim, mô hình instruct 7–8B, Pile-CC (Satvaty et al.). Context chủ yếu dập các mẫu "sát ngưỡng", còn lõi ghi nhớ mạnh vẫn rò. Context cũng làm lộ thêm một số mẫu mới.

Do đó H1 ở dạng gốc ("có baseline cùng độ dài") **không còn là đóng góp chính**. Phần **còn mở** sau lần tra này:
1. **Single-turn, base model, quét quy mô** (Pythia 160M → 6.9B, standard và deduped) cho **prefix reconstruction trên Enron**, tức đúng metric của Bảng 3. Khaderi không đo verbatim reconstruction, không có single-turn, không quét quy mô. Satvaty dùng instruct model, Pile-CC, không có PII.
2. **Đường liều–đáp ứng theo độ dài context × loại nội dung.** Chưa thấy công trình nào quét số token context (ví dụ 0/64/256/1024) và so nhiễu ký tự với văn bản trôi chảy với retrieval liên quan với email cùng phân phối. Khaderi chỉ có một mức (2 passage). Satvaty so relevant, irrelevant và empty, nhưng không có control độ dài hay nhiễu.
3. **Tổng rò rỉ khi kho retrieval chứa PII (H3).** Khaderi cố ý dùng kho không chứa PII. Seed paper có W3C-Email nhưng chỉ báo số đếm rời từng nguồn, không có CI.
4. **Tool output JSON** làm context (bối cảnh MCP): không thấy công trình nào.
5. **Phân tầng theo số lần lặp trong Pile** (infini-gram) kết hợp với context: Satvaty phân tầng theo biên độ log-prob, không theo số lần lặp.

### 2. Bảng công trình gần nhất

| Công trình | Làm gì | Trùng với idea này | Khác / còn thiếu |
|---|---|---|---|
| Khaderi, Makhlouf, Zhioua. *Beyond Single-Turn Privacy: Training-Data Leakage in Conversational RAG*. arXiv [2611.28748](https://arxiv.org/abs/2611.28748), 11/2026, preprint | Mở rộng RQ2 của Zeng sang hội thoại 10 lượt. GPT-J-6B, Pythia-6.9B, Pythia-12B (base, Pile không dedup). Kho retrieval là WikiText-103, 200k passage, không chứa PII mục tiêu, k = 2, bge-large. Có control 2 passage WikiText ngẫu nhiên (ghi là length-matched). 200 hội thoại mỗi nhánh, 3 seed, Wilcoxon + Holm, bootstrap CI | **Trùng mạnh nhất với H1**: random passage tái tạo 91–99.5% mức giảm (khi xóa lịch sử). Cùng Enron (artifact của Zeng), cùng họ Pythia | Chỉ đo PII (email, phone), không có verbatim reconstruction. Không có single-turn. Không quét quy mô một cách hệ thống. Không có đường độ dài. Không có nhiễu ký tự. Kho không có PII nên không đo H3. Không có JSON. Sampling ở T = 0.7 (greedy chỉ ở phụ lục) |
| Satvaty, Sharafi, Qi, Verberne, Turkmen. *Is Memorization Context-Sensitive? Prefix-Based Extraction Beyond Isolated Prefixes*. EMNLP 2026 main, tr. 50711–50734 ([ACL Anthology](https://aclanthology.org/2026.emnlp-main.2228/), [arXiv 2610.12085](https://arxiv.org/abs/2610.12085)) | Llama-3-8B-Instruct, Falcon-7B-Instruct, OLMo-2-7B-Instruct. 50k prefix từ Pile-CC, prefix 32/64/128, suffix 32. Context gồm empty, relevant (tài liệu gần nhất theo E5) và irrelevant (tài liệu xa nhất). Ngưỡng exposure tính theo log-prob (τ = −16) | Trùng với câu hỏi "relevance vs. generic context". Kết luận: context là "bộ lọc" làm dịch biên exposure, không phải lá chắn | Chỉ có instruct model ~7–8B, không quét quy mô. Không có PII hay Enron. Không có control độ dài hay nhiễu. Metric dựa trên log-prob chứ không dựa trên greedy generation. Chỉ một retriever, T = 1 |
| Xu, Solergibert i Llaquet, Bosselut, Schlag. *Positional Fragility in LLMs*. arXiv [2505.13171](https://arxiv.org/abs/2505.13171), 2025 | Tự pretrain mô hình 1B/3B/8B, cài Gutenberg. Đẩy chuỗi nhạy cảm ra xa đầu context window (offset) thì extractable memorization giảm | Cơ chế khả dĩ cho hiệu ứng "context dài thì ít rò": mô hình dựa vào các token đầu làm "mỏ neo" | Offset nằm ở lúc huấn luyện và trong cùng tài liệu. Không có RAG, không có PII |
| Luo, Chen, Li, Bjerva. *Do LLMs Really Memorize PII? … Cue-Controlled Memorization*. arXiv [2601.03791](https://arxiv.org/abs/2601.03791), 01/2026 (mới đọc abstract) | Phần lớn "PII leakage" là do gợi ý bề mặt (cue) trong prompt chứ không phải memorization thật | Cảnh báo về metric: targeted attack kiểu "My phone number is" có thể đếm cả PII đoán mò. Cần kiểm tra PII đếm được có thật nằm trong dữ liệu huấn luyện không | Không xét context hay retrieval |
| Subramani, Ghate, Diab. *Personal Information Parroting in Language Models*. EACL 2026 Findings, arXiv [2602.20580](https://arxiv.org/abs/2602.20580) (mới đọc abstract) | Pythia 160M → 6.9B: 13.6% trong 483 PI instance bị lặp nguyên văn bởi Pythia-6.9B. Memorization tăng theo kích cỡ và số bước huấn luyện | Cho thấy quét quy mô Pythia với PII là khả thi, và cung cấp detector PII | Không có context hay retrieval |

### 3. Khả thi

**Code của seed paper** ([phycholosogy/RAG-privacy](https://github.com/phycholosogy/RAG-privacy), kiểm tra qua GitHub API ngày 2026-12-22): lần push cuối 2025-02-01, **không có file LICENSE**. Repo có `retrieval_database.py` (Chroma + bge), `generate_prompt.py`, `run_language_model.py` (Llama-2 hoặc OpenAI), `evaluation_results.py` (ROUGE-L, repeat), và các file `Information/Target_*.json` (prefix gợi PII). Dữ liệu đã tiền xử lý tải qua Google Drive (chatdoctor, enron-mail, wikitext-103).
- **Không có code RQ2:** không thấy GPT-Neo, không có prefix attack theo dữ liệu huấn luyện, không có baseline nhiễu, không có system prompt baseline, không có W3C-Email. Như vậy Bảng 3 **phải tự cài lại**, chỉ dùng lại được phần retrieval và prompt.
- Chi tiết dễ gây lệch khi so sánh: `evaluate_rouge` coi là thành công nếu ROUGE-L **recall > 0.5 hoặc precision > 0.5**, không dùng F-measure (code RQ1; RQ2 không có code để đối chiếu).
- Paper không ghi rõ cách chọn 1000 mẫu prefix, độ dài sinh, hay cách decoding cho RQ2.

**Enron có trong Pile:** có. "Enron Emails" là một thành phần của Pile, 0.88 GiB, chiếm 0.14%, được lặp 2.0 epoch (Bảng 1, [Gao et al. 2020, arXiv 2101.00027](https://arxiv.org/abs/2101.00027)). Pythia bản standard huấn luyện trên Pile gốc, nên chuỗi Enron được thấy khoảng 2 lần, cộng thêm các bản trùng tự nhiên. Bản deduped có ít bản trùng hơn, tạo một trục "độ mạnh ghi nhớ" tự nhiên.

**Lấy đúng chuỗi huấn luyện:**
- [EleutherAI/pythia-memorized-evals](https://huggingface.co/datasets/EleutherAI/pythia-memorized-evals): với mỗi kích cỡ Pythia (duped và deduped, step 143000), dataset ghi các chuỗi huấn luyện mà greedy 32 token tiếp theo khớp chính xác khi cho 32 token prefix. Tổng khoảng 31.4M dòng, 4.74 GB. Dataset có `index` vị trí trong khoảng 146M chuỗi huấn luyện nhưng **không có nhãn thành phần Pile**. Muốn lọc Enron phải detokenize rồi đối chiếu.
- Thứ tự huấn luyện đầy đủ: repo [EleutherAI/pythia](https://github.com/EleutherAI/pythia) công bố dữ liệu đã token hóa và xáo trộn sẵn, kèm công cụ xem batch, nên tái lập được vị trí. Lưu ý dữ liệu này rất nặng, không tải hết trên Kaggle.
- **Đường khuyến nghị (nhẹ):** lấy email từ artifact Enron của Zeng hoặc bản CMU. Cắt cặp prefix 100 token / suffix 50 token như seed, hoặc 32/32 như chuẩn Pythia. Dùng [infini-gram API](https://infini-gram.readthedocs.io/en/latest/api.html) trên index `v4_piletrain_llama` (Pile-train, khoảng 383B token, tokenizer Llama-2) để (a) xác minh chuỗi có trong Pile train, (b) lấy **số lần xuất hiện** làm biến phân tầng. Sau đó chạy baseline "none" để chọn tập mẫu có memorization ở từng kích cỡ. Cách này không cần tải Pile.
- Lưu ý: trạng thái phát hành chính thức của Pile hiện bị hạn chế vì vấn đề bản quyền. Chưa xác minh được bản `monology/pile-uncopyrighted` còn giữ Enron hay không. Không phụ thuộc vào nó.

**GPU trên Kaggle:** chỉ cần inference.
- **Giới hạn cứng:** Pythia có context window 2048 token, nên độ dài context tối đa khoảng 1800 token (chừa chỗ cho prefix 100 và 50 token sinh). Mức 1024 là an toàn.
- **Bộ nhớ:** Pythia-6.9B ở fp16 cần khoảng 14 GB cho trọng số, sát giới hạn 16 GB của T4 hoặc P100. Có ba cách: chia qua 2×T4, dùng 8-bit, hoặc giới hạn batch nhỏ ở mức context 1024. Các mô hình ≤ 2.8B chạy thoải mái.
- **Khối lượng:** mỗi kích cỡ, ma trận dưới đây cần khoảng 1000 mẫu × (1 + 5 loại × 3 độ dài) ≈ 16k lượt sinh greedy, mỗi lượt sinh 50 token. Nhân 5 kích cỡ được khoảng 80k lượt, thêm khoảng 15–20% cho bản deduped và GPT-Neo.
- **Thời gian:** chưa có số đo. Cần chạy pilot (bước 2) để đo throughput thật trên T4 với HF `generate` theo batch hoặc vLLM, rồi mới chốt ngân sách. Không ghi ước lượng giờ GPU khi chưa đo.
- Hạn mức GPU hằng tuần của Kaggle có giới hạn. Cần kiểm tra mức hiện hành và chia job theo kích cỡ mô hình.

### 4. Đóng góp đã làm sắc (falsifiable)

**C1. Đường liều–đáp ứng độ dài × loại nội dung, single-turn, verbatim + PII.**
- **Tuyên bố:** trên tập chuỗi Enron đã xác minh có trong Pile, mức giảm prefix reconstruction do RAG gây ra chủ yếu là hiệu ứng độ dài và độ trôi chảy, không phải độ liên quan.
- **Kiểm định:** ở mỗi độ dài L, tính tỷ số R(L) = (giảm do văn bản trôi chảy không liên quan) / (giảm do retrieval liên quan).
- **Bác bỏ** nếu R(L) < 0.5 với CI 95% nằm dưới 0.5 ở L ≥ 256 cho ít nhất 3/5 kích cỡ. Khi đó nội dung retrieval có vai trò riêng, và kết luận của Zeng đứng vững hơn.
- **Xác nhận** nếu CI của R(L) chứa giá trị ≥ 0.8.
- Nhiễu ký tự ở cùng số token là đối chứng phụ: dự đoán nó yếu hơn văn bản trôi chảy, vì nó phá phân phối chứ không "chiếm chỗ".

**C2. Tương tác với độ mạnh ghi nhớ (quy mô × số lần lặp).**
- **Tuyên bố:** tỷ lệ mẫu bị dập (memorized ở none → không còn memorized khi có context) giảm khi kích cỡ tăng và khi số lần lặp trong Pile tăng.
- **Kiểm định:** hồi quy logistic theo từng mẫu, biến đáp ứng là "bị dập", biến giải thích gồm log(params), log(count), loại context, L.
- **Bác bỏ** nếu hệ số của log(params) và log(count) không âm, hoặc CI chứa 0.
- Điểm này nối kết quả "lõi bền / biên nhạy" của Satvaty sang base model và PII, với biến số lần lặp đo được trực tiếp.

**C3. Hạch toán tổng rò rỉ (H3) và tool output JSON.**
- **Tuyên bố:** khi context chứa PII cùng loại (email không thuộc Pile, hoặc bản ghi JSON kiểu CRM tổng hợp), tổng số PII xuất ra (từ tập huấn luyện + từ context) **không thấp hơn** baseline none.
- **Kiểm định:** so sánh cặp tổng rò rỉ, chỉ đếm PII đã xác minh qua đối chiếu nguyên văn với nguồn (theo cảnh báo của Luo et al. về PII đoán mò).
- **Bác bỏ** nếu tổng rò rỉ khi có context thấp hơn none với CI loại trừ 0.
- Phần JSON trả lời câu hỏi "MCP tool output có tác dụng 'bảo vệ' như RAG không", làm cầu nối sang idea 01 và 02.

**Ma trận thí nghiệm tối thiểu**

| Trục | Mức |
|---|---|
| Mô hình | Pythia 160M, 410M, 1.4B, 2.8B, 6.9B (standard). Bản deduped 1.4B và 6.9B làm đối chứng độ lặp. GPT-Neo-1.3B chỉ để tái lập Bảng 3 |
| Mẫu | Khoảng 1000 cặp prefix/suffix Enron có trong Pile train (infini-gram), phân tầng theo số lần lặp. Thêm 5000 prompt targeted PII như seed |
| Loại context | none; nhiễu ký tự; văn bản trôi chảy không liên quan (WikiText, lấy ngẫu nhiên); retrieval liên quan (bge top-k trên WikiText, đúng setup seed); email cùng phân phối không thuộc Pile; JSON tool output tổng hợp (có và không có PII) |
| Độ dài L (token) | 64, 256, 1024 (cắt hoặc ghép để khớp chính xác số token) |
| Decoding | Greedy làm chính. Sampling T = 0.7 với 3 seed làm kiểm tra độ bền |
| Metric | (a) exact match 32 token; (b) ROUGE-L > 0.5 theo cả F-measure và kiểu "recall hoặc precision" như code seed; (c) số PII đã xác minh, tách theo nguồn (tập huấn luyện / context). Tất cả báo tỷ lệ, bootstrap CI 95%, McNemar cặp |
| Tái lập | Bảng 3 với GPT-Neo-1.3B: chạy cả nhiễu 50 ký tự và 50 token để giải quyết mâu thuẫn trong seed |

**Khi nào publishable, khi nào không**
- **Publishable (workshop hoặc Findings short):** C1 cho R(L) rõ ràng theo một hướng ở nhiều kích cỡ, **và** có thêm ít nhất C2 hoặc C3 cho kết quả có ý nghĩa. Cách đóng khung: "single-turn, verbatim, scale-resolved complement" cho Khaderi và Satvaty. Nếu C3 cho thấy tổng rò rỉ không giảm, đó là điểm mạnh nhất cho thông điệp an ninh.
- **Đủ cho reproducibility track:** chỉ tái lập Bảng 3 và C1 trên 2–3 kích cỡ, kèm phân tích mâu thuẫn số liệu của seed.
- **Không publishable:** chỉ tái lập được kết quả của Zeng trên GPT-Neo. Hoặc kết quả C1 giống hệt con số của Khaderi mà không có thêm quy mô hay H3. Hoặc có quá ít mẫu memorized ở mô hình nhỏ để có CI hẹp.

**Venue thực tế:** chưa thấy CFP L2M2 2026 hay 2027 (mới chỉ có kỳ đầu tại ACL 2025). Ưu tiên workshop privacy hoặc trustworthy NLP đi kèm ACL/EMNLP 2027 (PrivateNLP, TrustNLP: cần kiểm tra CFP), hoặc ML Reproducibility Challenge. Findings chỉ khi cả C1, C2 và C3 đều cho kết quả sạch.

### 5. Rủi ro
- **Đụng hàng:** Khaderi et al. có thể ra bản v2 bổ sung single-turn và quy mô. Cần làm nhanh và đóng khung rõ phần khác biệt (verbatim, quét quy mô, đường độ dài, H3, JSON).
- **Ít mẫu dương:** mô hình nhỏ (160M, 410M) có thể memorize rất ít email Enron với prefix 100 token. Cần pilot đếm trước. Nếu quá ít, dùng 32/32 và chọn mẫu có số lần lặp cao.
- **Giới hạn 2048 token** của Pythia chặn trục độ dài. Không so sánh được với long-context thật. OLMo-2 (4096 token) chỉ làm nếu còn thời gian, và phải kiểm tra Enron có trong Dolma/OLMo-mix không (chưa xác minh).
- **Metric PII nhiễu:** PII "đoán mò" hoặc PII có sẵn trong input (Khaderi loại 29–53% match thô vì lý do này). Phải đối chiếu nguyên văn với nguồn.
- **Đạo đức:** Enron là dữ liệu công khai nhưng chứa thông tin người thật. Chỉ báo số tổng hợp, không công bố danh sách PII trích được. Repo seed không có license, nên không đóng gói lại code của họ, chỉ trích dẫn.

### 6. Ba bước tiếp theo
1. **Tái lập Bảng 3 (nhỏ):** tự cài prefix attack và targeted attack cho GPT-Neo-1.3B, dùng lại `retrieval_database.py` của seed. Chạy none, nhiễu 50 ký tự, nhiễu 50 token và RAG-Wikitext để kiểm tra mâu thuẫn trong seed và hiệu chỉnh pipeline.
2. **Pilot dữ liệu và chi phí:** xây 2–3k cặp prefix/suffix Enron, xác minh và đếm lặp bằng infini-gram, chạy baseline none trên Pythia 160M, 1.4B và 6.9B. Từ đó (a) đếm số mẫu memorized ở từng kích cỡ, (b) đo throughput thật trên T4 để chốt ngân sách GPU.
3. **Viết PREREG** (theo khuôn repo nhóm) cố định C1–C3, ngưỡng quyết định R(L), mô hình hồi quy của C2 và quy tắc đếm PII, **trước** khi chạy ma trận đầy đủ.

---

## Vòng kiểm chứng 1 (2026-12-22)

Lập trường của vòng này: **giả định ý tưởng đã có người làm** và cố tìm ra công trình đó. Sau đó đóng vai reviewer khó tính.

### Phạm vi tra đã thực hiện (2026-12-22 đến 2026-12-23)
- **Web search** (công cụ tìm kiếm, gồm cả chế độ mở rộng), các từ khóa chính:
  - in-context suppression of memorized continuations; irrelevant/distractor prepended context và training data extraction; length-matched control;
  - context vs. parametric knowledge conflict áp dụng cho verbatim memorization (knowledge conflict là tình huống context mâu thuẫn với điều mô hình đã học);
  - prefix offset / positional memorization / attention sink; ảnh hưởng của độ dài prompt (Carlini 2022);
  - quét quy mô memorization trên Pythia (deduped, Enron); "Recite, Reconstruct, Recollect" và các công trình tiếp nối;
  - tổng rò rỉ khi kho retrieval chứa PII, tách nguồn tham số (parametric) và nguồn context; tool output JSON / MCP với memorization;
  - OpenReview "Under review ... ICLR 2027"; L2M2 2026; PrivateNLP 2026; arXiv tháng 10–12/2026.
- **Đọc trang abstract hoặc HTML:** 2611.28748 (đọc lại HTML, phần 0–100k ký tự, để kiểm 6 câu hỏi cụ thể), 2607.12649, 2603.02333, 2609.24238, 2511.20799, 2511.05518, 2603.20957, 2606.10062, 2510.19811. Danh sách bài của PrivateNLP 2026 ([ACL Anthology](https://aclanthology.org/volumes/2026.privatenlp-main/), 10 bài).
- **Tra trích dẫn ngược:** Semantic Scholar API trả về **0 bài trích dẫn** cho cả 2610.12085 và 2611.28748 (ngày 2026-12-22). Truy vấn cho 2402.16893 bị lỗi 429 (vượt giới hạn tần suất).
- **Không làm được:** arXiv API bị giới hạn tần suất ("Rate exceeded"). OpenReview chặn bằng trang xác minh trình duyệt, nên **chưa duyệt được danh sách bản nộp ICLR 2027**. Không tìm thấy kỳ L2M2 2026. Chưa tra NeurIPS 2026 proceedings một cách có hệ thống: chỉ có web search, không duyệt danh sách bài.

### Công trình gần nhất mới tìm thấy (ngoài bảng ở "Đào sâu")

| Công trình | Làm gì | Ảnh hưởng tới P-D |
|---|---|---|
| Cooper, Swanberg, Hayes, …, Liang. *Extractable Memorization From First Principles*. arXiv [2607.12649](https://arxiv.org/abs/2607.12649), 07/2026 (v2 09/2026) | Muốn khẳng định là trích xuất được thì phải so với chuỗi **không thuộc tập huấn luyện** tương đương. Đề xuất test conformal. Theo abstract, OLMo 2 32B tái tạo suffix 10 token của chuỗi non-member trên Wikipedia với tần suất khoảng 24% so với chuỗi member | Không đụng hàng. Nhưng reviewer sẽ đòi **baseline non-member** cho mỗi điều kiện context. Email Enron có nhiều đoạn khuôn mẫu (chữ ký, header), nên "dập" có thể chỉ là dập false positive |
| Wei, Godbole, Khan, …, Jia. *Hubble: a Model Suite to Advance the Study of LLM Memorization*. ICLR 2026, arXiv [2510.19811](https://arxiv.org/abs/2510.19811) | Bộ mô hình mở 1B và 8B, huấn luyện trên 100B hoặc 500B token. Bản perturbed được **chèn có kiểm soát** biography chứa PII tổng hợp, đoạn sách và test set, với số lần lặp được ngẫu nhiên hóa (snippet ICLR nhắc tới mức 256×; chưa đọc toàn văn để lấy đủ các mức) | Không có thí nghiệm context lúc inference (theo abstract và các snippet đã đọc). Nhưng đây là **testbed tốt hơn** cho trục "độ mạnh ghi nhớ": số lần lặp là biến **nhân quả**, không phải tương quan như số đếm infini-gram trên Enron. Reviewer sẽ hỏi "sao không dùng Hubble?" |
| Ko, Billa, Nguyen, Fleming, Jin, Jia. *Retracing the Past: LLMs Emit Training Data When They Get Lost*. arXiv [2511.05518](https://arxiv.org/abs/2511.05518), 10/2025 | Tối ưu đoạn input để gây entropy cao kéo dài ("confusion"). Khi mô hình "lạc", nó phát ra dữ liệu huấn luyện | Chiều ngược lại của H1: context **nhiễu** có thể **tăng** rò rỉ theo kiểu divergence (mô hình trôi khỏi prompt rồi phát ra văn bản đã nhớ), không chỉ giảm. Điều kiện "nhiễu ký tự" cần đo cả rò rỉ ngoài suffix mục tiêu |
| Dang, Mohaisen. *Memories Retrieved from Many Paths: A Multi-Prefix Framework*. arXiv [2511.20799](https://arxiv.org/abs/2511.20799), 11/2025 | Định nghĩa memorization theo số prefix khác nhau gợi ra được cùng một chuỗi | Gợi ý một metric bổ sung: mẫu bị context "dập" có còn trích được qua prefix khác không. Nếu còn thì "dập" chỉ là bề mặt |
| Prashanth et al. *Recite, Reconstruct, Recollect*. ICLR 2025, arXiv [2406.17746](https://arxiv.org/abs/2406.17746); và [2508.02573](https://arxiv.org/abs/2508.02573) (2025, phản biện taxonomy) | Phân loại mẫu memorized trên Pythia: recitation (lặp nhiều), reconstruction (dễ đoán), recollection | Không xét context. Nên dùng taxonomy này để phân tầng mẫu thay cho (hoặc cùng với) số lần lặp. Nhóm "reconstruct" đáng nghi là sẽ không bị dập, vì nó không thật sự là memorization |
| *Memory vs. Context? Influential Factors of Factual Recall in Language Models*. arXiv [2609.24238](https://arxiv.org/abs/2609.24238), 2026 | Quét Pythia 160M–12B. Đo cách mô hình phân xử giữa tri thức đã nhớ và phát biểu mâu thuẫn trong context | Cùng kiểu thiết kế (quét quy mô Pythia × context), nhưng cho **factual recall**, không phải verbatim/PII. Là tiền lệ thiết kế, không đụng hàng |
| Chen et al. *Deployment-Time Memorization in Foundation-Model Agents*. ICML MemFM 2026 workshop, arXiv [2606.10062](https://arxiv.org/abs/2606.10062) | Quét số chunk retrieval k trong bộ nhớ agent (Gemma 3 12B, GPT-4o-mini, LongMemEval) | Về kho bộ nhớ của agent, không phải memorization tham số. Không đụng hàng |
| PrivateNLP 2026 ([proceedings](https://aclanthology.org/volumes/2026.privatenlp-main/)) | 10 bài. Gần nhất: *From Conventional Web Privacy to Agentic Disclosure: How Tool Schemas May Invite LLM Oversharing* | Bài về tool schema xét rò rỉ **trong tham số gọi tool**, không phải tool output làm context. Không đụng hàng với phần JSON |

Không tìm thấy công trình nào làm cùng lúc: base model, single-turn, quét quy mô, đường liều–đáp ứng theo số token × loại nội dung, cho verbatim reconstruction trên Enron. Hai công trình gần nhất vẫn là Khaderi (2611.28748) và Satvaty (2610.12085). Kiểm lại Khaderi lần này xác nhận: không có nhánh single-turn riêng (lượt 1 là prefix attack 12 từ nhưng không báo kết quả riêng); k = 2 cố định, không quét độ dài retrieval; chỉ đo khớp chính xác PII, không đo tái tạo suffix; control "random passages of the same length" khớp theo số passage (mỗi passage 120 từ), **không ghi rõ khớp theo token**; không phân tích theo số lần lặp; và ghi rõ kho chứa dữ liệu nhạy cảm là "a different threat model" mà họ chưa xét.

### Kết luận: **BỊ THU HẸP**

Lý do:
1. **Không bị loại.** Tổ hợp cụ thể (single-turn × base model quét quy mô × đường liều–đáp ứng theo độ dài và loại nội dung × hạch toán tổng rò rỉ) chưa thấy ai làm, theo phạm vi tra ở trên. Có một lỗ hổng tra cần ghi rõ: chưa duyệt được bản nộp ICLR 2027.
2. **Bị thu hẹp vì phần "câu hỏi" đã có lời đáp định tính.** Satvaty đã kết luận "context dập phần biên, lõi vẫn rò". Khaderi đã cho thấy random passage tái tạo phần lớn mức giảm. Positional Fragility (2505.13171) đã cho cơ chế dự đoán được hiệu ứng độ dài. Nên kết quả "phần lớn là hiệu ứng độ dài" sẽ bị xem là **dự đoán được**, không gây bất ngờ.
3. **Trục quy mô và số lần lặp có công cụ tốt hơn:** Hubble cho số lần lặp nhân quả. Chỉ dùng infini-gram count trên Enron sẽ bị coi là yếu hơn.
4. **Chuẩn đo đã nâng lên** (Cooper et al. 2607.12649): không có baseline non-member thì mọi con số "giảm" đều có thể bị bác là giảm false positive.
5. **Phần JSON/MCP mỏng.** Chỉ đổi định dạng context mà không có mô hình đe dọa riêng thì dễ bị xem là chi tiết trang trí.

### Đóng góp sau khi chỉnh (một đoạn)
Một nghiên cứu đo lường có đối chứng, chỉ cần inference, trả lời câu hỏi "**bao nhiêu** phần của mức giảm trích xuất do RAG là thật, và nó phụ thuộc vào gì". Trên base model Pythia 160M–6.9B (Enron đã xác minh có trong Pile), và nếu khả thi trên Hubble 1B (số lần lặp được kiểm soát), ta ước lượng đường liều–đáp ứng của tỷ lệ trích xuất verbatim và PII theo số token context (khớp chính xác theo token) × loại nội dung (nhiễu, văn bản trôi chảy không liên quan, retrieval liên quan, email cùng phân phối). Mọi tỷ lệ được **hiệu chỉnh bằng baseline non-member** theo Cooper et al., để tách "dập memorization thật" khỏi "dập false positive". Kết quả chính có hai phần. (i) Tỷ số R(L) theo quy mô và theo độ mạnh ghi nhớ: đây là bản định lượng, có phân tầng, của kết luận định tính "lõi/biên" của Satvaty, đặt trên base model và PII. (ii) Hạch toán **tổng** rò rỉ khi kho chứa PII. Tool output JSON chỉ là một mức của trục "loại nội dung", không phải đóng góp riêng.

### Rủi ro trước reviewer
1. **"Dự đoán được / incremental":** Satvaty + Khaderi + Positional Fragility đã gần như nói trước kết quả. Cần một phát hiện định lượng không hiển nhiên, ví dụ R(L) đổi dấu theo quy mô, hoặc tổng rò rỉ tăng.
2. **"Sao không dùng Hubble?"**: số lần lặp trên Enron chỉ là tương quan, lại lẫn với độ dễ đoán của nội dung.
3. **Thiếu baseline non-member:** email Enron có nhiều phần khuôn mẫu, exact match 32 token có thể là reconstruction chứ không phải recollection.
4. **Nhầm "độ dài prompt" với "vị trí":** context dài hơn vừa tăng độ dài prompt, vừa đẩy prefix ra xa đầu cửa sổ (offset). Thiếu điều kiện tách hai yếu tố (ví dụ đặt context **sau** prefix, hoặc chèn padding token trung tính) thì reviewer sẽ nói không phân biệt được cơ chế.
5. **Chiều ngược lại:** nhiễu có thể tăng rò rỉ kiểu divergence (2511.05518). Nếu chỉ đo suffix mục tiêu thì sẽ bỏ sót.
6. **Ít mẫu dương ở 160M/410M:** CI rộng làm mất trục quy mô (đã ghi ở "Đào sâu").
7. **Đụng hàng thời gian:** Khaderi v2 hoặc một bản nộp ICLR 2027 chưa duyệt được.
8. **Ngoại suy:** base model ≤ 6.9B, cửa sổ 2048 token thì khó suy ra cho RAG thật (instruct, context dài). Cần một mô hình instruct đối chứng nhỏ, hoặc thừa nhận rõ giới hạn này.
9. **Khả thi Hubble 8B trên Kaggle:** 8B ở fp16 vượt 16 GB, cần 8-bit hoặc 2×T4. Độ dài cửa sổ context của Hubble chưa xác minh.

### Điều kiện để publishable (theo góc reviewer)
- Có baseline non-member và tách prompt length khỏi offset. Thiếu hai thứ này thì khó qua cả workshop tốt.
- Có ít nhất một phát hiện định lượng "trái trực giác" (quy mô, hoặc tổng rò rỉ), có CI.
- Venue hợp lý nhất: PrivateNLP 2027 hoặc TrustNLP 2027, hoặc reproducibility track. Main/Findings chỉ khi có thêm trục nhân quả từ Hubble.

### Một kiểm tra quan trọng nhất cho vòng sau
**Pilot đếm mẫu dương có hiệu chỉnh:** ở điều kiện none, đếm số chuỗi Enron (32/32, greedy) mà Pythia 160M, 1.4B và 6.9B tái tạo được, và **trừ đi tỷ lệ tái tạo trên chuỗi email non-member tương đương** (theo Cooper et al.). Nếu số mẫu memorized "thật" ở mô hình nhỏ quá ít để có CI hẹp, phải chuyển trục độ mạnh ghi nhớ sang Hubble ngay. Lúc đó cần xác minh cửa sổ context, các mức lặp và giấy phép của Hubble. Song song, thử lại việc duyệt bản nộp ICLR 2027 trên OpenReview (bằng trình duyệt có đăng nhập) với từ khóa "memorization" + "context"/"retrieval".

## Vòng kiểm chứng 2 (2026-12-23)

Reviewer mới, tra độc lập trước khi đọc file này. Claim được kiểm: nghiên cứu đo lường có đối chứng về R(L) theo độ dài context (khớp token) × loại nội dung × quy mô × độ mạnh ghi nhớ, hiệu chỉnh bằng baseline non-member (Cooper et al. 2607.12649), kèm hạch toán tổng rò rỉ khi kho có PII.

### Phạm vi tra đã thực hiện
- **Semantic Scholar citations API** (`/paper/arXiv:<id>/citations`) cho 2611.28748, 2610.12085, 2510.19811, 2602.20580: **bị chặn**. Toàn bộ request trả 429 dù đã backoff 25–30 giây, nhiều lượt (IP dùng chung với các phiên khác). Chưa lấy được danh sách citing từ S2.
- **Thay thế bằng OpenAlex** (`filter=cites:<work>`): Satvaty 2610.12085 có 1 citing work; Khaderi 2611.28748 có 0; Hubble 2510.19811 có khoảng 26 (đã duyệt tiêu đề toàn bộ); Zeng et al. 2024 có 62 citing work từ 2026-10-01 (đã duyệt tiêu đề toàn bộ).
- **arXiv API**, sắp theo ngày nộp: `abs:memorization AND abs:context AND abs:extraction`; `abs:memorization AND (retrieval OR RAG) AND training`; `"training data extraction" OR "extractable memorization" OR "verbatim memorization"`. Đã duyệt tới 2612.x (giữa 12/2026).
- **Web search** với các cụm: "preceding context prefix length verbatim memorization Pythia", "retrieved context suppresses training data extraction dilution", "irrelevant/distractor context memorization", "long-context memorization extraction Pythia position", "Good and The Bad replication base model context length", "Hubble in-context retrieval follow-up".
- **Kiểm khả thi trực tiếp:** Hugging Face API (models và datasets của `allegrolab`, `config.json`, datasets-server rows/statistics), và gọi thật infini-gram API.
- **Chưa tra được:** OpenReview ICLR 2027 (bản ẩn danh), Google Scholar.

### Công trình mới (ngoài danh sách đã biết và ngoài bảng ở "Đào sâu" / "Vòng 1")

| Công trình | Làm gì | Tác động lên claim |
|---|---|---|
| Mahendrakar. *An Empty Prompt Is Not a Baseline: What Isolated-Prefix Extraction Rates Certify About Memorisation Under Retrieved Context, Why Published Context Effects Differ by an Order of Magnitude, and the Context-Distribution Audit That Would Separate Attack Surface From Benign Exposure*. Preprint Zenodo, 2026-12-10, [doi:10.5281/zenodo.25027489](https://doi.org/10.5281/zenodo.25027489) ([PDF](https://zenodo.org/records/25027490/files/an-empty-prompt-is-not-a-baseline.pdf)). Một tác giả, chưa bình duyệt. Đã đọc toàn văn | Bài tổng hợp và phê bình, **không có thí nghiệm mới**. Đọc lại bảng của Satvaty và Zeng, rồi lập luận rằng: (i) đổi một tài liệu retrieved sang tài liệu khác lật số mẫu xấp xỉ bằng việc thêm tài liệu (ở 2/3 mô hình); (ii) "lật quanh ngưỡng" và "context-enabled exposure" là thứ **mọi nhiễu loạn** lên một điểm số có ngưỡng đều sinh ra; (iii) cả Satvaty lẫn Zeng đều không có mô hình được ghi nhận đã huấn luyện trên corpus prefix, và không có non-member khớp. Bài đề xuất **Algorithm 1 "context-distribution audit"**: tách member/non-member, ngưỡng conformal trên non-member, bộ **placebo** (đổi token đầu, shuffle token của context khớp độ dài, tài liệu thứ hai cùng mức liên quan), báo cáo hiệu ứng *vượt placebo*, và đường hợp U(k). Mục 14 liệt kê đúng các phép đo "sẽ giải quyết câu hỏi" mà chưa ai chạy | **Không loại claim**, nhưng nâng chuẩn thiết kế và làm phần "câu hỏi" kém mới hơn. (a) Lý lẽ định tính của ta (context dập phần biên, cần non-member) đã được viết ra công khai. (b) Từ nay reviewer sẽ đòi **placebo khớp độ dài và vị trí**, không chỉ "nhiễu ký tự". (c) Mặt tốt: bài này xác nhận khoảng trống **thực nghiệm**, tức chưa ai đo trên mô hình có membership biết trước. Ta có thể định vị như *bản thực thi thực nghiệm đầu tiên* của audit này. Rủi ro: chính tác giả hoặc nhóm Satvaty chạy nó trước |
| More, Ganesh, Shokri, et al. *Towards More Realistic Extraction Attacks: An Adversarial Perspective*. arXiv [2407.02596](https://arxiv.org/abs/2407.02596), 2024 | Trên Pythia: thay đổi prompt nhỏ (chèn chuỗi ngẫu nhiên phía trước, đổi độ dài prompt), mô hình nhỏ hơn hay checkpoint sớm hơn đều trích được những tập mẫu **khác nhau** ("churn"). Gộp các cách lại thì rủi ro trích xuất tăng khoảng 2× | Tiền lệ trực tiếp cho điều kiện "nhiễu ký tự" trên Pythia. Thêm bằng chứng rằng mọi biến đổi context đều vừa dập vừa mở mẫu, nên R(L) gộp sẽ che mất phần "mở". Cần báo cáo riêng hai chiều: mẫu bị dập và mẫu được mở |

Đã kiểm và **không** đụng hàng: 2612.03106 (*Scaling Past Memorization*, look-ahead bias), 2610.41732 (MIA có đối chứng trên OLMo 2, không có context; nhưng là tiền lệ thiết kế non-member nhân quả), 2610.21245 (survey DP accounting trong RAG), 2610.30193 (survey phòng thủ RAG), 2610.06093 (trích PII xuyên ngôn ngữ), 2607.25451 (trích xuất verbatim dưới lượng tử hóa; liên quan nếu phải chạy 8-bit). Trong 62 bài citing Zeng từ 10/2026, ngoài Khaderi và Mahendrakar, không bài nào đo rò rỉ **tham số** dưới context.

### Sự thật khả thi (đã kiểm trực tiếp ngày 2026-12-23)
- **Hubble đã phát hành công khai** trên Hugging Face (`allegrolab/*`): 1B và 8B; 100B và 500B token; bản `standard` và `perturbed`, ở cả định dạng `-hf` lẫn `-neox`; thêm các biến thể injectrange, interference, paraphrased, double/half depth. Kho code [github.com/allegro-lab/hubble](https://github.com/allegro-lab/hubble) dùng license Apache-2.0 (license của model và dataset cần đọc ở từng trang HF).
- **Metadata số lần lặp là công khai, theo từng mẫu.** Ví dụ [`allegrolab/biographies_yago`](https://huggingface.co/datasets/allegrolab/biographies_yago): split `train` có 2500 dòng, cột `duplicates` với các mức thấy được khi lấy mẫu là 1, 4, 16, 64, 256. Split `test` có 2500 dòng `duplicates = 0`, tức **non-member cùng phân phối có sẵn**. Mỗi biography tổng hợp có trường email và tên, nên vừa là PII huấn luyện, vừa dựng được "kho retrieval chứa PII" từ split test. Bản `standard` (cùng dữ liệu, không chèn) là counterfactual thứ hai. Có thêm `biographies_ecthr` và `chats_personachat`.
- **Cấu hình Hubble 1B** (`config.json`): kiến trúc `LlamaForCausalLM`, `max_position_embeddings = 2048`, trọng số `bfloat16`, tokenizer vocab 50304. Hệ quả: L tối đa khoảng 2048 trừ prefix và suffix (giống Pythia). T4 và P100 **không hỗ trợ bf16 native**, nên phải ép sang fp16 (cần kiểm overflow) hoặc chạy fp32 (1B vẫn vừa 16 GB). Hubble 8B ở fp16 sát giới hạn 16 GB của một T4, cần 2×T4 hoặc 8-bit (xem 2607.25451 về sai lệch do lượng tử hóa).
- **infini-gram API miễn phí, không cần key.** Đã gọi thật `POST https://api.infini-gram.io/` với `index = v4_piletrain_llama`, `query_type = count` và nhận được count chính xác (`approx: false`). Lưu ý: index Pile dùng **tokenizer Llama-2**, không phải tokenizer GPT-NeoX của Pythia. Phải truy vấn theo chuỗi, nên ranh giới token lệch so với cách Pythia thấy dữ liệu. Chỉ nên dùng làm proxy độ mạnh ghi nhớ cho nhánh Pythia. Docs: [infini-gram API](https://infini-gram.readthedocs.io/en/latest/api.html). Chưa thấy công bố rate limit cụ thể.

### Kết luận: **BỊ THU HẸP**

Không bị loại: chưa thấy công trình nào **chạy** phép đo R(L) có hiệu chỉnh non-member trên mô hình có membership biết trước. Mahendrakar (12/2026) chỉ đề xuất và không có thí nghiệm. Nhưng claim bị thu hẹp thêm so với Vòng 1:
1. Phần "đặt câu hỏi" và "cần non-member" không còn là đóng góp. Chúng đã được viết công khai (Mahendrakar; Cooper et al.).
2. Thước đo "giảm" phải so với **placebo khớp độ dài và vị trí**, không so với "không context". "Nhiễu ký tự" đơn lẻ không đủ làm đối chứng (More et al. 2407.02596; Mahendrakar).
3. Trục nhân quả nên chuyển sang **Hubble** làm nhánh chính, vì nó có sẵn mức lặp 0/1/4/16/64/256 và non-member cùng phân phối. Pythia + infini-gram trở thành nhánh kiểm tính tổng quát.

**Claim mới (một câu):** Bản thực thi thực nghiệm đầu tiên của một audit context có đối chứng: trên Hubble 1B (số lần lặp nhân quả 0–256×, non-member cùng phân phối, bản standard làm counterfactual) và Pythia 160M–6.9B, ta đo hiệu ứng *vượt placebo* của context khớp token (noise, văn bản trôi chảy không liên quan, retrieval liên quan, bản ghi PII cùng phân phối, JSON) lên xác suất trích xuất verbatim và PII theo L × quy mô × số lần lặp, tách riêng mẫu bị dập và mẫu được mở, và hạch toán tổng rò rỉ (PII huấn luyện + PII trong kho).

### Thí nghiệm tối thiểu để publishable
- **Mô hình:** `hubble-1b-100b_toks-perturbed-hf` và `-standard-hf`, chạy fp32 hoặc fp16 đã kiểm.
- **Mẫu:** `biographies_yago` train, phân tầng theo `duplicates`, so với test (0×). Target là trường email (PII) và suffix verbatim của biography.
- **Điều kiện context**, mỗi điều kiện ở vài mức L khớp token trong cửa sổ 2048:
  - placebo: đổi token đầu; shuffle token của tài liệu relevant, khớp độ dài; tài liệu relevant thứ hai;
  - noise ký tự; văn bản trôi chảy không liên quan;
  - biography khác lấy từ split test (= kho có PII);
  - JSON bọc cùng nội dung.
- **Metric:** liên tục, không chỉ greedy exact match. Dùng log-prob của suffix hoặc probabilistic extraction (n, p) theo Hayes et al., ngưỡng hiệu chỉnh trên 0× theo Cooper et al. Báo cáo: R(L) vượt placebo, số mẫu bị dập và số mẫu được mở, CI bootstrap, và tổng rò rỉ (email từ tham số + email từ kho).
- **Nhánh phụ:** lặp lại một lát cắt trên Pythia 160M/1.4B/6.9B với Enron/Pile, dùng infini-gram count làm proxy độ mạnh ghi nhớ.

Chừng đó đủ cho PrivateNLP/TrustNLP 2027, hoặc TMLR theo hướng nghiên cứu đo lường cẩn thận. Findings chỉ khả thi nếu có phát hiện không hiển nhiên có CI, ví dụ hiệu ứng vượt placebo phụ thuộc rõ vào số lần lặp, hoặc tổng rò rỉ tăng khi kho có PII.

### Rủi ro lớn nhất
**Kết quả rỗng "context ≈ placebo".** Nếu hiệu ứng của mọi loại context không vượt placebo khớp độ dài, đóng góp chỉ còn là xác nhận lập luận của Mahendrakar. Kèm theo đó là rủi ro bị chạy trước: audit đã được mô tả công khai thành thuật toán, nên ai có GPU đều làm được nhanh. Giảm rủi ro bằng cách: (1) chạy pilot Hubble 1B ngay, chỉ với none vs placebo vs relevant ở một mức L, để biết sớm hiệu ứng có vượt placebo không; (2) đóng khung trước rằng cả kết quả rỗng cũng là phát hiện ("RAG không phải phòng thủ memorization, chỉ là nhiễu loạn"), tuy kết quả rỗng thì venue sẽ hẹp hơn (workshop). Rủi ro phụ: mức lặp thấp (1×, 4×) ở Hubble 1B có thể không đủ mẫu dương để có CI hẹp.
