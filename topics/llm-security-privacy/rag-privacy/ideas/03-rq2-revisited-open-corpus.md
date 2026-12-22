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
