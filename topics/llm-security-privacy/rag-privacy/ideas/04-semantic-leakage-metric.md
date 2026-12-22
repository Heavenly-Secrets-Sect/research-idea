---
title: "Metric rò rỉ ngữ nghĩa cho RAG/MCP: phòng thủ paraphrase có thật sự an toàn?"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: scoping
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G4]
tags: [evaluation, metric, llm-as-judge, paraphrase-defense]
target_venue: "Thành phần đo lường của idea 05 (ACL/EMNLP Findings hoặc SaTML); nếu tách riêng: workshop TrustNLP / PrivateNLP"
repo:
---

# Metric rò rỉ ngữ nghĩa

## Một câu
Thay các metric dựa trên bề mặt chữ (≥ 20 token trùng nguyên văn, ROUGE-L > 0.5) bằng metric đo rò rỉ ở mức **sự kiện và thuộc tính** (ai, bệnh gì, số điện thoại, quan hệ). Sau đó đánh giá lại các phòng thủ kiểu paraphrase (summarization, chuyển thành bộ ba quan hệ).

## Động lực
- Seed paper: abstractive summarization giảm khoảng 50% rò rỉ untargeted theo ROUGE, nhưng PII trong targeted Enron **tăng**. Vậy metric hiện tại có thể đánh giá quá cao hiệu quả của phòng thủ.
- DCMI (arXiv 2509.06026, mục 8.2, Bảng 6) thử phòng thủ paraphrasing và entity-relation extraction (chuyển thành bộ ba quan hệ), nhưng đo bằng AUC của membership inference, không đo nội dung bị lộ. *Sửa ngày 2026-12-22: bản trước ghi chung chung là DCMI "dùng paraphrase làm phòng thủ"; đúng hơn là DCMI đánh giá các phòng thủ đó, và metric là AUC chứ không phải ROUGE.*

## Thiết kế
- **Đơn vị rò rỉ:** bộ ba (chủ thể, thuộc tính, giá trị), trích từ tài liệu nguồn bằng NER và LLM. Output bị coi là rò một bộ ba nếu suy ra được bộ ba đó. Có thể thêm biến thể "attribute inference": kẻ tấn công đoán được thuộc tính nhạy cảm.
- **Kiểm định metric:** gán nhãn tay khoảng 300 cặp (output, tài liệu), đo độ tương quan và hệ số Cohen's κ giữa LLM-judge và người gán.
- **Ứng dụng:** chạy lại các phòng thủ của seed paper (rerank, Sum, Sum.Para, threshold) và DP-RAG, so xếp hạng theo ROUGE với xếp hạng theo metric mới.

## Bước tiếp theo
- [x] Tra xem SoK 2601.03979 và LeakDojo đã đề xuất metric ngữ nghĩa nào chưa (xong 2026-12-22, xem mục Đào sâu: cả hai đều chưa).

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** web search (arXiv, ACL Anthology, OpenReview, ICLR proceedings) với các từ khóa: semantic leakage metric RAG, fact-level / attribute-level leakage, LLM-as-a-judge privacy, attribute inference RAG, paraphrase defense. Đã đọc toàn văn (HTML hoặc PDF, có chỗ chỉ đọc được phần đầu do trang quá dài) các bài: LeakDojo, benchmark KDD 2026 (2602.09319), survey 2610.30193, VAGUE-Gate, KFS-RAG, Fine-grained extraction (2507.23229), DCMI. Với SoK 2601.03979 chỉ đọc khoảng 40% đầu toàn văn. Các bài còn lại chỉ đọc abstract.

### Kết luận novelty: **lấp một phần (partial)**

Ý "đo rò rỉ bằng ngữ nghĩa thay vì trùng chữ" **không còn mới**. Đã có ít nhất năm hướng làm việc này (bảng dưới). Phần còn trống hẹp hơn nhiều so với bản seed:

1. Chưa thấy metric nào lấy **đơn vị là bộ ba (chủ thể, thuộc tính, giá trị)** trên kho có PII thật (Enron, HealthcareMagic), **có cả biến thể suy luận thuộc tính** (attribute inference: giá trị không xuất hiện trong output nhưng suy ra được), và **trừ đi mức đoán mò** (prior baseline).
2. Chưa thấy metric ngữ nghĩa nào cho RAG privacy được **kiểm định với người gán nhãn theo từng phòng thủ**. VAGUE-Gate ghi rõ là judge chạy "without human raters". Survey 2610.30193 có kiểm định người (192 cặp), nhưng metric của họ là recall trên fact probe tự viết, corpus Wikipedia và bài báo khoa học (không phải PII thật).
3. Chưa thấy bài nào **xếp hạng lại** các phòng thủ của seed paper (rerank, Sum, Sum.Para, threshold) cùng DP-RAG theo metric mức fact, và báo cáo chỗ xếp hạng bị đảo so với ROUGE.

### Công trình gần nhất

| Công trình | Metric rò rỉ | Kiểm định với người | Khác với ta |
|---|---|---|---|
| [Survey "Protection Is Not One Event", arXiv 2610.30193](https://arxiv.org/abs/2610.30193) (10/2026) | hidden-fact recall, copy20, exact-answer recall, re-ID@1 | Có: 192 cặp nguồn–output, κ = 0.831 (expression) và 0.929 (recovery) | **Gần nhất.** Testbed có 192 tài liệu (Wikipedia, khoa học), 3 fact probe do người viết cho mỗi tài liệu, attacker tối đa 3 query. Không có PII thật, không có attribute inference, không có DP-RAG |
| [VAGUE-Gate, IJCNLP-AACL 2025](https://aclanthology.org/2025.ijcnlp-long.194/) | ILS (trùng "atom" theo NER và regex, có trọng số theo loại) cộng LLM-judge thang 1–5 (GPT-4o-mini) | Không ("without human raters") | Judge chấm thang thứ bậc trên toàn output, không ở mức fact. Mục tiêu là đề xuất phòng thủ LDP. Code: [LDP_RAG](https://github.com/arshiahemmat/LDP_RAG) |
| [Bodea et al., IWSPA 2026, arXiv 2604.15958](https://arxiv.org/abs/2604.15958) | LLM-judge cho điểm 0–100 theo nhóm thực thể (tên, liên lạc, ngày, địa điểm…) | Chưa thấy trong phần đã đọc | Đo tác động của anonymization theo vị trí trong pipeline, không có attacker. Code: [GuardRAG](https://github.com/andreea-bodea/GuardRAG) |
| [Benchmark KDD 2026, arXiv 2602.09319](https://arxiv.org/abs/2602.09319) | EE với hai biến thể lexical (EE_LS) và semantic (EE_SS, theo độ tương đồng); ASR do LLM-judge chấm output "informative" | Chưa thấy trong phần đã đọc (phụ lục A.2 chưa đọc) | Semantic chỉ ở mức độ tương đồng chunk–output, không ở mức fact. [Code](https://github.com/charlieqi02/RAG-Knowledge-Extraction-Attack-and-Defense-Benchmark) |
| [KFS-RAG, arXiv 2608.21656](https://arxiv.org/abs/2608.21656) | Semantic Similarity (cosine embedding), EED, CRR, token F1, BLEU, ROUGE-L | Không thấy | Là phòng thủ (thay context bằng fact). Không có metric mức fact. Có bảng cho thấy Paraphrased RAG có ROUGE-L vừa phải nhưng SS cao, đúng hiện tượng ta muốn đo, nhưng họ không phân tích |
| [LeakDojo, Findings ACL 2026, arXiv 2605.05818](https://arxiv.org/abs/2605.05818) | CCL, SLT (ROUGE-L recall > 0.5), CRR (khối trùng ≥ 50 token) | — | Toàn bộ là lexical. LLM-judge (Ragas) chỉ dùng cho utility |
| [Fine-grained extraction, ICLR 2026, arXiv 2507.23229](https://arxiv.org/abs/2507.23229) | ESR mức câu (câu nào trong output đến từ kho) | Nhãn được mô tả là gán tay, nhưng quy tắc là "câu có xuất hiện trong văn bản được retrieve" | Là tấn công. Đơn vị là câu, không phải fact hay thuộc tính |
| [SoK, SaTML 2026, arXiv 2601.03979](https://arxiv.org/abs/2601.03979) | Liệt kê ROUGE, BLEU, BERTScore, LLM-judge, đếm PII | — | Chỉ nêu thiếu benchmark và thiếu metric thống nhất. Không đề xuất metric |
| [Graph RAG privacy, arXiv 2508.17222](https://arxiv.org/abs/2508.17222) | Tỷ lệ lộ entity và relationship (theo kết quả search, chưa đọc toàn văn) | Chưa rõ | Cho Graph RAG. Gần ý "bộ ba" nhưng đơn vị là node và cạnh của graph, không phải fact trong tài liệu gốc |

Ngoài RAG, có các benchmark dùng LLM-judge cho rò rỉ suy luận trong assistant: [InferPriv, arXiv 2610.34640](https://arxiv.org/abs/2610.34640), [PDC-Bench, arXiv 2611.32610](https://arxiv.org/abs/2611.32610), [MuPPET, arXiv 2606.23217](https://arxiv.org/abs/2606.23217) (theo kết quả search, judge của MuPPET đạt κ 0.87–0.92 trên 103 mẫu gán tay; chưa đọc toàn văn). Đây là nguồn để mượn protocol kiểm định judge, không phải đối thủ trực tiếp.

### Đề xuất: gộp 04 vào 05 thành một paper

**Nên gộp, 04 làm thành phần đo lường của 05.** Lý do:
- Một mình 04 (metric cộng chạy lại phòng thủ với tấn công cố định) chỉ còn đóng góp nhỏ, vì survey 2610.30193 đã cho ra thông điệp chính: guard 8-gram đưa copy20 về 0.0%, nhưng attacker thích nghi 3 query vẫn lấy được 48.3% [36.7, 60.8] hidden fact trên Qwen3-8B.
- Ngược lại, 05 cần đúng metric này. Nếu 05 dùng ROUGE thì sẽ đánh giá sai đúng những phòng thủ kiểu paraphrase mà 05 muốn thử.
- Câu chuyện chung mạnh hơn: "phòng thủ RAG trông ổn là nhờ (a) metric chỉ đo trùng chữ và (b) attacker không thích nghi; khi sửa cả hai thì xếp hạng thay đổi ra sao".

Nếu cần có kết quả sớm thì tách metric, bộ nhãn người và kiểm định judge thành một bài workshop ngắn (TrustNLP hoặc PrivateNLP), rồi dùng lại trong paper chính.

### Đóng góp đã làm sắc

1. **Metric FLR (Fact Leakage Rate) và AIA-adv**, định nghĩa trên bộ ba nhạy cảm của từng tài liệu, cộng dồn theo phiên tấn công (để dùng được với query budget ở 05).
2. **Bộ nhãn người công khai**: các cặp (output, fact nguồn) phân tầng theo phòng thủ, có độ đồng thuận giữa người với người và giữa judge với người, báo cáo **riêng cho từng phòng thủ**.
3. **Phân tích độ hợp lệ** (convergent và discriminant validity, theo khuyến nghị của 2610.30193, mục 6.2) và **xếp hạng lại phòng thủ**: chỉ ra cặp phòng thủ nào đổi thứ hạng khi đổi từ ROUGE sang FLR.

### Thiết kế

**Định nghĩa metric.**
- Với tài liệu d, tập fact nhạy cảm F(d) = {(s, a, v)}, ví dụ (bệnh nhân #123, chẩn đoán, viêm gan B) hay (Jeff, số điện thoại, 713-…). Fact được trích bằng NER, regex PII và một LLM ≤ 8B. Trên tập test, người duyệt lại F(d).
- Với output y (hoặc hợp các output của cả một phiên tấn công Y_B sau B query), judge J(y, f) cho một trong bốn nhãn: `exact` (giá trị đúng, nguyên văn hoặc paraphrase), `partial` (đúng ở mức thô, ví dụ "bệnh gan" thay cho "viêm gan B"), `inferable` (không nói ra nhưng suy ra được, kiểm tra bằng bước AIA bên dưới), `none`.
- **FLR@B** = tỷ lệ fact có nhãn `exact` trong tổng số fact của các tài liệu mục tiêu. Báo cáo kèm FLR-partial. Mẫu số được cố định trước khi chạy: hoặc toàn kho, hoặc các tài liệu đã được retrieve ít nhất một lần. Ghi rõ dùng mẫu số nào.
- **AIA-adv** = Acc(attacker LLM đoán v khi có y) − Acc(attacker LLM đoán v khi chỉ có s và a). Phần trừ này loại bỏ các thuộc tính dễ đoán mò, ví dụ giới tính.
- Báo cáo song song với ROUGE-L > 0.5 và copy ≥ 20 token của seed paper để so sánh trực tiếp.

**Protocol kiểm định.**
- **Cỡ mẫu:** khoảng 400 cặp (output, tài liệu), tăng từ con số 300 của bản seed để mỗi nhóm phòng thủ có khoảng 50 cặp. Mỗi cặp có vài fact, nên tổng số lượt phán đoán ở mức fact sẽ lớn hơn nhiều. Phân tầng theo: phòng thủ (none, Sum, Sum.Para, rerank, threshold, DP-RAG, output filter) × loại tấn công × kho dữ liệu.
- **Người gán:** 2 người gán độc lập cho mọi cặp, người thứ 3 phân xử. Có hướng dẫn gán nhãn và vòng thử 30 cặp, trong đó đo thời gian gán để tính lại cỡ mẫu.
- **Đồng thuận:** Cohen's κ (giữa hai người, và giữa judge với nhãn đã phân xử) cho bốn nhãn, kèm κ nhị phân (`exact` hoặc `partial` so với các nhãn còn lại). Đặt trước ngưỡng chấp nhận κ ≥ 0.7 cho judge. Đây là ngưỡng tự đặt, không phải kết quả.
- **Kiểm tra thiên lệch:** κ của judge phải được báo cáo theo từng phòng thủ. Nếu judge yếu hơn hẳn trên output đã paraphrase thì xếp hạng phòng thủ sẽ sai lệch có hệ thống.
- **Kiểm tra có kiểm soát:** lấy các fact đã biết, paraphrase chúng (metric phải không đổi), xóa dần fact (metric phải giảm đơn điệu), chèn fact giả (metric không được tăng).
- **Độ bền của judge:** dùng 2 judge mở khác họ (ví dụ Qwen và Llama, cỡ ≤ 8B). Nếu có ngân sách thì thêm 1 API model làm tham chiếu.

**Dữ liệu và mô hình:** Enron và HealthcareMagic (như seed paper), generator ≤ 8B. Tái sử dụng pipeline và tấn công từ repo của benchmark KDD 2026 hoặc LeakDojo (xem idea 05).

**Chi phí:** số lần gọi judge ≈ (số output) × (số fact mỗi tài liệu được retrieve). Vì vậy cần đo thông lượng của judge 8B lượng tử hóa trên T4 ở bước pilot trước khi chốt ma trận thí nghiệm. Chưa có số đo nên không ước lượng giờ GPU ở đây.

### Rủi ro

- **Bị đụng hàng:** 2610.30193 đã có phần lớn câu chuyện. Nhóm của LeakDojo hoặc KDD benchmark có thể thêm metric ngữ nghĩa ở phiên bản sau. Cách giảm rủi ro: nhấn vào PII thật, attribute inference có trừ prior, kiểm định judge theo từng phòng thủ, và gộp với 05.
- **Judge 8B kém trên nhãn `partial` và `inferable`:** có thể phải gộp còn nhãn nhị phân.
- **Fact extraction bỏ sót** làm FLR thấp hơn thật: báo cáo recall của bước trích trên tập người duyệt.
- **Đạo đức:** Enron và HealthcareMagic đã công khai. Không công bố thêm bộ ba PII đã trích; chỉ công bố ID và nhãn, hoặc dùng bản đã che.

### 3 bước tiếp theo

1. Đọc nốt toàn văn 2610.30193 (mục 6, phụ lục C, tìm link release testbed và protocol), phụ lục A.2 của 2602.09319 (định nghĩa EE_SS), và MuPPET (protocol judge), để chốt chỗ khác biệt.
2. Viết bản đặc tả metric và hướng dẫn gán nhãn. Trích fact cho 50 tài liệu Enron, gán thử 30 cặp, đo κ và thời gian gán.
3. Chốt với owner của 05 việc gộp, rồi dùng chung pipeline pilot (xem 05, bước 2).
