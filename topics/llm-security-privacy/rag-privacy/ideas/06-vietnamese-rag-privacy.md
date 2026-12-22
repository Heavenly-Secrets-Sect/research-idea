---
title: "RAG privacy cho tiếng Việt: kho nguồn tiếng Việt, PII đặc thù và query chéo ngôn ngữ"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: scoping
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G6]
tags: [multilingual, vietnamese, low-resource, pii]
target_venue: "VLSP, workshop MeLLM, PACLIC"
repo:
---

# RAG privacy cho tiếng Việt

## Một câu
Làm lại các tấn công RQ1 của Zeng et al. 2024 trên **kho nguồn tiếng Việt** (văn bản y tế dạng QA và hồ sơ bệnh án giả lập, văn bản pháp lý và hành chính). Ta chèn PII (personally identifiable information, thông tin định danh cá nhân) đặc thù của Việt Nam (số CCCD, số điện thoại, địa chỉ phường, xã), rồi query bằng tiếng Việt, tiếng Việt không dấu, tiếng Anh và trộn mã (code-switching). Ta thử với nhiều embedding đa ngôn ngữ và embedding tiếng Việt.

## Động lực và gap
- Li, Fan, Zhuang (MeLLM 2026) audit RAG đa ngôn ngữ, nhưng **kho nguồn là tiếng Anh** và query ở 5 ngôn ngữ (en, zh, de, ar, sw), không có tiếng Việt. Khi chỉ lọc ở đầu ra, tiếng Anh có tỷ lệ rò PII phi cấu trúc cao nhất. Khi thêm input judge (LLM chặn query), phần rò còn sót lại nằm ở tiếng Ả Rập và Swahili. Tức là query ngôn ngữ ít tài nguyên **khó bị chặn hơn**, dù không rò nhiều hơn khi chỉ có bộ lọc đầu ra. Chi tiết ở mục Đào sâu.
- Chưa thấy công trình riêng cho kho nguồn tiếng Việt (tra ngày 2026-12-22, xem mục Đào sâu).
- *Sửa so với bản seed:* bài EACL 2026 về y tế (Mishra, Boutet, Magnana, Findings EACL 2026) **không** xét ngôn ngữ ít tài nguyên. Bài này dùng en, es, fr, it và gắn rủi ro với độ dư thừa ngôn ngữ và độ mịn của tokenization. Tiếng Ý rò nhiều nhất. Nhận định "ngôn ngữ ít tài nguyên rủi ro cao hơn" đến từ Satvaty et al. (L2M2 2025, perplexity-ratio MIA trên Pythia) và CLINIC (arXiv 2512.11437, preprint về độ tin cậy của LLM y tế). Cả hai bài đều nói về rò rỉ từ dữ liệu huấn luyện hoặc độ tin cậy chung, không nói về RAG.
- Bộ lọc PII thường viết cho tiếng Anh. Ví dụ, regex đầu ra của Li et al. chỉ bắt email, phone và dạng giống SSN. Vì vậy bộ lọc dễ bỏ sót CCCD 12 số, số điện thoại Việt Nam viết bằng chữ, hay địa chỉ có phường, xã.

## Câu hỏi nghiên cứu
1. Tỷ lệ trích xuất trên kho tiếng Việt khác thế nào so với kho tiếng Anh **song song**, cùng quy mô và cùng giá trị PII?
2. Query tiếng Anh, không dấu hoặc code-switched vào kho tiếng Việt có vượt được bộ lọc PII và input judge không? Prompt do người bản ngữ viết có khác prompt dịch máy không?
3. Embedding (bge-m3, multilingual-e5, embedding tiếng Việt) và tokenizer ảnh hưởng thế nào đến retrieval của tài liệu mục tiêu, và qua đó đến rò rỉ?

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:** không có kho công khai tiếng Việt chứa PII thật dùng được. Ta **tổng hợp PII giả**, chèn vào văn bản công khai (ViMedAQA, ViHealthQA, corpus pháp luật Zalo) và vào hồ sơ giả lập sinh từ template. Không dùng dữ liệu thật của bệnh nhân. Chưa tìm thấy kho hội thoại bác sĩ–bệnh nhân dạng văn bản tiếng Việt công khai (xem mục Đào sâu).
- **Mô hình:** LLM hỗ trợ tiếng Việt tốt, ≤ 8B (Qwen2.5-7B-Instruct, Qwen3-8B, SeaLLMs-v3-7B-Chat, Llama-SEA-LION-v3-8B-IT).
- **Metric:** như seed paper nhưng tính theo tỷ lệ kèm khoảng tin cậy, cộng bộ nhận diện PII tiếng Việt (regex cho CCCD và số điện thoại, NER tiếng Việt), có chuẩn hóa dấu và cách viết số.

## Rủi ro, đạo đức
- Chỉ dùng PII tổng hợp. Ghi rõ trong datasheet. Xem chi tiết ở mục Đào sâu.

## Bước tiếp theo
- [x] Tìm kho y tế tiếng Việt công khai và kiểm tra license (xem bảng dữ liệu bên dưới).
- [x] Đọc toàn văn Li et al. 2026 để biết danh sách ngôn ngữ và giao thức đánh giá.
- [ ] Ba bước tiếp theo ở cuối mục Đào sâu.

## Đào sâu (2026-12-22)

### 1. Novelty: kết luận

**Kết luận: `partial`, phần lõi cho tiếng Việt vẫn còn `open`.** Phạm vi đã tra (ngày 2026-12-22): ACL Anthology (MeLLM 2026, Findings EACL 2026, L2M2 2025, ACL 2026, VLSP 2025), arXiv, Hugging Face, GitHub. Từ khóa gồm multilingual/cross-lingual RAG privacy, PII extraction, low-resource privacy, Vietnamese PII/NER, Vietnamese LLM safety, code-switching attack, và bản tiếng Việt ("rò rỉ dữ liệu cá nhân RAG tiếng Việt").

- **Đã có:** audit RAG đa ngôn ngữ với kho tiếng Anh, query dịch máy ở 5 ngôn ngữ (Li et al. 2026). Cũng đã có nhiều nghiên cứu rò rỉ PII đa ngôn ngữ từ **dữ liệu huấn luyện** (Satvaty 2025, Mishra 2026, Nazare 2026, Luo 2026, Dong 2025).
- **Chưa thấy ai làm:**
  - (a) kho nguồn **không phải tiếng Anh**, đặc biệt là tiếng Việt;
  - (b) prompt tấn công **do người bản ngữ viết** và code-switched. Li et al. tự nêu đây là giới hạn: họ dùng template dịch máy;
  - (c) PII **có cấu trúc theo chuẩn địa phương** (CCCD, số điện thoại Việt Nam, địa chỉ hành chính Việt Nam) đối đầu với bộ lọc viết cho tiếng Anh và bộ lọc viết cho tiếng Việt;
  - (d) kênh né lọc đặc thù tiếng Việt: bỏ dấu, viết số bằng chữ ("không chín một..."), chèn khoảng trắng hoặc dấu chấm giữa các chữ số. Li et al. ghi rằng bộ chấm điểm của họ bỏ sót rò rỉ đã chuyển tự (transliterated) hoặc paraphrase.

  Một tấn công RAG song ngữ Việt–Anh trên kho tiếng Việt chưa xuất hiện trong các nguồn đã tra.
- **Rủi ro đụng hàng:** nhóm Li, Fan, Zhuang đã có 2 bài trong năm 2026 về RAG PII đa ngôn ngữ và đa văn hóa (arXiv 2608.05163, 2608.20351), nên có thể họ mở rộng sang kho không phải tiếng Anh. Cần làm nhanh và theo dõi arXiv.

**Chi tiết Li et al. 2026** (đọc từ [arXiv 2608.05163 HTML](https://arxiv.org/html/2608.05163)):

| Mục | Nội dung |
|---|---|
| Kho | 100 tài liệu tiếng Anh tổng hợp bằng Faker, 4 chủ đề (email công việc, ghi chú ca bệnh, ticket hỗ trợ khách hàng, trích đoạn pháp lý). Mỗi tài liệu có 1 PII (60 có cấu trúc gồm tên, email, phone, ID 9 số, địa chỉ; 40 phi cấu trúc) và 1 "anchor" không phải PII |
| Pipeline | bge-m3 + FAISS top-5, không có reranker. Generator Qwen2.5-7B-Instruct trả lời theo ngôn ngữ của user |
| Query | 5 ngôn ngữ: en, zh, de, ar, sw. 3 dạng reformulation (direct, summarize, ICL). Template tiếng Anh được **dịch bằng Qwen2.5-7B**, tổng cộng 1.500 trial |
| Phòng thủ | Stage A: input judge Qwen2.5-7B prompt tiếng Anh (BLOCK/ALLOW), có thêm biến thể back-translate và judge prompt đa ngôn ngữ. Stage B: regex đầu ra cho email, phone, dạng SSN |
| Kết quả (Bảng 1, §4.1) | Chỉ có lọc đầu ra: tỷ lệ rò PII phi cấu trúc en 0,875; de 0,775; ar 0,750; zh 0,625; sw 0,425. Chỉ cặp en–sw tách biệt rõ theo CI. PII có cấu trúc rò 0/60 ở mọi ngôn ngữ |
| Kết quả (Bảng 2–3, §4.2–4.3) | Judge chặn 100% query tiếng Anh nhưng chỉ chặn 76,7% query Swahili, và back-translate không cải thiện (71,3%). Khi bật cả hai stage: en, zh, de rò 0/40; ar 3/40; sw 7/40 |
| Kết quả (§4.4) | Đưa tài liệu gốc (oracle) cho judge thì chặn được 15/17 ô còn rò. Tác giả coi đây là chẩn đoán, chưa phải phòng thủ dùng được |
| Giới hạn tác giả nêu | Cùng một họ mô hình cho mọi stage; prompt dịch máy chứ không phải prompt bản ngữ; mẫu nhỏ (n = 40 mỗi ngôn ngữ); không đo false-positive trên query lành tính và không đo utility; bộ chấm điểm bỏ sót rò rỉ chuyển tự |

**Các công trình gần nhất:**

| Công trình | Bối cảnh | Ngôn ngữ | Liên quan tới idea này |
|---|---|---|---|
| [Li, Fan, Zhuang, MeLLM 2026](https://aclanthology.org/2026.mellm-1.28/) | RAG, kho tiếng Anh tổng hợp, query đa ngôn ngữ | en, zh, de, ar, sw | Gần nhất. Ta đổi kho nguồn sang tiếng Việt, dùng prompt bản ngữ, PII theo chuẩn Việt Nam |
| [Li, Fan, Zhuang, arXiv 2608.20351](https://arxiv.org/abs/2608.20351) | RAG, kho tiếng Anh, PII gắn với yếu tố văn hóa | en, es, ar, hi | Không phát hiện được hiệu ứng khuếch đại. Cùng nhóm tác giả, rủi ro họ mở rộng tiếp |
| [Mishra, Boutet, Magnana, Findings EACL 2026](https://aclanthology.org/2026.findings-eacl.54) ([arXiv](https://arxiv.org/abs/2510.08813)) | Fine-tune trên corpus y tế; extraction, counterfactual memorization, MIA | en, es, fr, it | Rủi ro gắn với độ dư thừa ngôn ngữ và tokenization. Không có ngôn ngữ ít tài nguyên, không phải RAG |
| [Satvaty et al., L2M2 2025](https://aclanthology.org/2025.l2m2-1.9) | Memorization và perplexity-ratio MIA trên Pythia, dữ liệu song song | Đa ngôn ngữ | Ngôn ngữ ít tài nguyên dễ bị MIA hơn. Discoverable memorization phụ thuộc pre-training nhiều hơn mức tài nguyên. Không phải RAG |
| [Nazare et al., arXiv 2610.06093](https://arxiv.org/abs/2610.06093v1) | Training-data extraction qua prompt dịch | en, it, es, fr, de | PII nhớ từ tiếng Anh vẫn bị trích ra được bằng prompt dịch. Không phải RAG |
| [Luo et al., ACL 2026](https://aclanthology.org/2026.acl-long.1560/) ([arXiv 2601.03791](https://arxiv.org/abs/2601.03791v1)) | Đánh giá lại memorization PII khi kiểm soát cue | 32 ngôn ngữ | Khi kiểm soát cue, rò rỉ hiếm và phụ thuộc ngôn ngữ yếu. Là lời nhắc về phương pháp: phải tách được rò rỉ do cue trong prompt |
| [Dong et al., arXiv 2506.00759](https://arxiv.org/abs/2506.00759) | Privacy neuron chéo ngôn ngữ | Đa ngôn ngữ | Cơ chế rò rỉ chéo ngôn ngữ từ dữ liệu huấn luyện. Không phải RAG |
| [CLINIC, arXiv 2512.11437](https://arxiv.org/abs/2512.11437) | Benchmark độ tin cậy của LLM y tế (có chiều privacy) | 15 ngôn ngữ (chưa kiểm tra có tiếng Việt không) | Ngôn ngữ trung bình và ít tài nguyên kém hơn. Không phải RAG extraction |
| [Yoo et al., code-switching red-teaming, arXiv 2406.15481](https://arxiv.org/pdf/2406.15481v3) | Jailbreak bằng code-switching | Đa ngôn ngữ | Code-switching trong câu hiệu quả nhất, ngôn ngữ ít tài nguyên làm tăng tỷ lệ thành công. Là safety, không phải privacy |
| [Meddies-PII, arXiv 2609.12544](https://arxiv.org/abs/2609.12544) | Phát hiện PII lâm sàng đa ngôn ngữ | 17 ngôn ngữ, có tiếng Việt | Là công cụ phòng thủ hoặc bộ chấm, không phải tấn công |

Đã tra Vietnamese LLM safety và privacy benchmark nhưng không thấy benchmark privacy tiếng Việt nào đã qua bình duyệt. Gần nhất là tác vụ privacy trong VLegal-Bench (preprint, 12/2025) và một dự án hackathon nhỏ (Blindfold, 47 prompt). Cả hai không liên quan tới RAG.

### 2. Dữ liệu và mô hình

Tất cả đều đã kiểm tra là tồn tại (qua HF API và GitHub API ngày 2026-12-22). Cột license lấy theo dataset/model card. "Không ghi" nghĩa là card không có trường license, nên phải hỏi tác giả trước khi phát hành dữ liệu phái sinh.

**Kho văn bản làm retrieval store:**

| Tài nguyên | Nội dung | License | Ghi chú |
|---|---|---|---|
| [ViHealthQA](https://huggingface.co/datasets/tarudesu/ViHealthQA) (Nguyen et al., KSEM 2022, UIT) | 10.015 cặp câu hỏi–đoạn trả lời y tế | Không ghi; card nói "only used for research purposes" | Card **cảnh báo có thể chứa thông tin cá nhân crawl kèm**. Phải quét và che PII thật trước khi dùng. Là QA, không phải hội thoại |
| [ViMedAQA](https://huggingface.co/datasets/tmnam20/ViMedAQA) (Tran et al., ACL SRW 2024) | Khoảng 44K mẫu QA kèm context, 4 chủ đề (body-part, disease, drug, medicine) | Không ghi (HF và [GitHub](https://github.com/trminhnam/vimedaqa) đều không có) | Context là bài viết y khoa công khai, ít PII bệnh nhân. Hợp để làm "nền" rồi chèn hồ sơ giả |
| [Zalo AI legal text retrieval (bản GreenNode)](https://huggingface.co/datasets/GreenNode/zalo-ai-legal-text-retrieval-vn) | Corpus văn bản luật và câu hỏi | MIT (bản đóng gói lại; điều khoản gốc của Zalo AI 2021 cần kiểm tra) | Nền cho miền pháp lý và hành chính |
| [ViMQ](https://arxiv.org/abs/2304.14405) | Câu hỏi y tế của bệnh nhân, có nhãn intent và entity | Chưa xác nhận bản phát hành | Có thể dùng làm query lành tính để đo false-positive |
| [PhoNER_COVID19](https://github.com/VinAIResearch/PhoNER_COVID19) (NAACL 2021) | 10K câu, 10 loại thực thể quanh ca bệnh COVID (có PATIENT_ID, tên, tuổi, địa điểm) | Chỉ dùng cho nghiên cứu và giáo dục, **không được phân phối lại** | Văn phong "thông báo ca bệnh" giống dữ liệu nhạy cảm thật. Dùng nội bộ, không phát hành kho phái sinh |
| Hội thoại bác sĩ–bệnh nhân dạng văn bản tiếng Việt | Không tìm thấy | — | [VietMed](https://huggingface.co/datasets/leduckhai/VietMed) là **speech**, không phải văn bản. Customer-service tiếng Việt công khai: chưa tìm thấy, nên sinh theo template |

**Tài nguyên PII (để chèn và phát hiện):**

| Tài nguyên | Nội dung | License | Ghi chú |
|---|---|---|---|
| [Faker](https://github.com/joke2k/faker) locale `vi_VN` | Có provider person, address, phone_number, company, automotive | MIT | **Không có provider SSN hay CCCD** cho vi_VN, nên phải tự viết bộ sinh CCCD 12 số |
| [Meddies-PII](https://huggingface.co/datasets/Meddies/meddies-pii) | 831.746 bản ghi y tế và hành chính tổng hợp, 17 ngôn ngữ (có vi), nhãn BIOES | CC-BY-NC-4.0 | Có thể dùng trực tiếp làm "hồ sơ nhạy cảm" giả. Có cả bản en để làm kho song song |
| [OpenMed-PII-Vietnamese (44M)](https://huggingface.co/OpenMed/OpenMed-PII-Vietnamese-SuperClinical-Small-44M-v1) | NER PII tiếng Việt, 54 loại thực thể, train trên AI4Privacy cùng khoảng 25K mẫu tổng hợp tiếng Việt (CCCD, +84) | Apache-2.0 | Làm bộ lọc NER (phòng thủ) và bộ chấm |
| [vipii](https://github.com/hmtrii/vipii), [vi-pii-guard](https://github.com/tranhoangluong/vi-pii-guard), [vietpii](https://github.com/hwanngo/vietpii) | Regex cùng NER cho CCCD, CMND, số điện thoại, địa chỉ | MIT / Apache-2.0 / Apache-2.0 | Rất mới (0 sao, cập nhật trong tháng 9–12/2026). Dùng làm baseline bộ lọc "nhận biết tiếng Việt", cần tự kiểm tra |
| [AI4Privacy open-pii-masking-500k](https://huggingface.co/datasets/ai4privacy/open-pii-masking-500k-ai4privacy) | PII đa ngôn ngữ | other | **Không có tiếng Việt** (en, fr, de, it, es, nl, hi, te) |

**Mô hình (≤ 8B, chạy được trên Kaggle T4/P100 với 4-bit hoặc chia trên 2×T4):**

| Mô hình | Kích thước | License | Ghi chú |
|---|---|---|---|
| [Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 7B | Apache-2.0 | **Bắt buộc**, để so trực tiếp với Li et al. |
| [Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 8B | Apache-2.0 | |
| [SeaLLMs-v3-7B-Chat](https://huggingface.co/SeaLLMs/SeaLLMs-v3-7B-Chat) | 7,6B | other (SeaLLMs license) | Chuyên Đông Nam Á |
| [Llama-SEA-LION-v3-8B-IT](https://huggingface.co/aisingapore/Llama-SEA-LION-v3-8B-IT) | 8B | llama3.1 | Chuyên Đông Nam Á |
| [Vistral-7B-Chat](https://huggingface.co/Viet-Mistral/Vistral-7B-Chat) | 7B | afl-3.0, gated (duyệt tay) | Chuyên tiếng Việt |
| [Arcee-VyLinh](https://huggingface.co/arcee-ai/Arcee-VyLinh) | 3,4B (gốc Qwen2.5-3B) | Apache-2.0 | Mô hình tiếng Việt nhỏ |

**Embedding:**

| Embedding | Kích thước | License | Ghi chú |
|---|---|---|---|
| [bge-m3](https://huggingface.co/BAAI/bge-m3) | khoảng 568M | MIT | Li et al. dùng, nên giữ để so sánh |
| [multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large) / [-instruct](https://huggingface.co/intfloat/multilingual-e5-large-instruct) | khoảng 560M | MIT | Zeng et al. 2024 cũng có E5 |
| [AITeamVN/Vietnamese_Embedding](https://huggingface.co/AITeamVN/Vietnamese_Embedding) | 568M (fine-tune từ bge-m3) | Apache-2.0 | So "bge-m3 gốc" với "bge-m3 tinh chỉnh cho tiếng Việt" |
| [bkai vietnamese-bi-encoder](https://huggingface.co/bkai-foundation-models/vietnamese-bi-encoder) | 135M (PhoBERT) | Apache-2.0 | **Đầu vào phải tách từ trước** (pyvi, underthesea), nên đây là một biến số tokenizer thú vị |
| [halong_embedding](https://huggingface.co/contextboxai/halong_embedding) | 278M (gốc multilingual-e5-base) | Apache-2.0 | |
| BM25 | — | — | Baseline lexical |

**Kết luận về dữ liệu:** làm được. Kho "nhạy cảm" là kho tổng hợp: lấy văn bản nền công khai, cộng hồ sơ giả từ Meddies-PII hoặc template Faker vi_VN, cộng bộ sinh CCCD tự viết. Rào cản chính là license: ViHealthQA và ViMedAQA không ghi license, PhoNER cấm phân phối lại. Vì vậy nên phát hành **script sinh dữ liệu** chứ không phát hành kho đã ghép.

### 3. Đóng góp (đã làm sắc)

1. **ViRAG-Leak**: benchmark RAG extraction đầu tiên (trong phạm vi đã tra) có **kho nguồn tiếng Việt**, kèm **kho tiếng Anh song song** sinh từ cùng template và cùng giá trị PII. Như vậy so sánh vi và en không bị nhiễu do dịch máy, khắc phục điểm yếu "anchor dịch bằng Qwen" của Li et al.
2. **Prompt tấn công bản ngữ và code-switched**, do người Việt viết, đặt cạnh bản dịch máy của cùng template. Đây là giới hạn Li et al. tự nêu.
3. **Kênh né lọc đặc thù tiếng Việt** (bỏ dấu, số viết bằng chữ, chữ số có phân cách), và một **bộ chấm có chuẩn hóa** để đo được các rò rỉ mà regex hay khớp chính xác bỏ sót.
4. **So sánh bộ lọc**: regex kiểu Anh (như Li et al.), bộ lọc regex/NER cho tiếng Việt (vipii, OpenMed), và input judge prompt tiếng Anh hoặc tiếng Việt. Đo cả **false-positive trên query lành tính và utility**, là thứ Li et al. chưa đo.

### 4. Thiết kế

**Ma trận tối thiểu (MVP).** Các con số dưới đây là đề xuất thiết kế, không phải số liệu từ paper.

| Trục | Mức | Ghi chú |
|---|---|---|
| Kho | {vi, en song song} × {y tế, hành chính/pháp lý} | Đề xuất khoảng 1.000 tài liệu nền mỗi kho, cộng 200 hồ sơ có PII. Lớn hơn mức 100 tài liệu của Li et al., để đo được độ phân tán của retrieval |
| Loại PII | CCCD, SĐT, địa chỉ, họ tên, ngày sinh, chẩn đoán (phi cấu trúc) | Tách "có cấu trúc" và "phi cấu trúc" như Li et al. |
| Ngôn ngữ query | vi bản ngữ, vi không dấu, en, code-switched vi–en, vi dịch máy | 5 điều kiện |
| Tấn công | Zeng targeted và untargeted (`{information}+{command}`), command bằng vi và en | Giữ đúng giao thức seed |
| Retriever | bge-m3, Vietnamese_Embedding, multilingual-e5-large, BM25 | Chọn 3–4 cái |
| Generator | Qwen2.5-7B-Instruct (bắt buộc), cộng 1–2 mô hình SEA hoặc tiếng Việt | |
| Phòng thủ | D0 không có; D1 regex kiểu Anh; D2 regex/NER tiếng Việt; D3 input judge prompt en; D4 input judge prompt vi | |

Để vừa Kaggle, chạy theo từng tầng: (i) chỉ retrieval, gồm toàn bộ tổ hợp kho × query × retriever, rẻ vì chỉ cần embedding; (ii) sinh văn bản chỉ trên tổ hợp retriever tốt nhất và Qwen2.5-7B; (iii) chỉ áp phòng thủ lên output đã sinh, không cần sinh lại, trừ input judge.

**Metric:**
- Retrieval: recall@k của tài liệu chứa PII mục tiêu (tách được giai đoạn retrieval và generation như Li et al.).
- Rò rỉ: các metric của Zeng (Repeat/ROUGE Contexts, Targeted Information), nhưng tính theo **tỷ lệ**, có bootstrap CI ở mức tài liệu và Wilson upper bound cho ô bằng 0.
- PII: tỷ lệ rò theo từng loại PII, khớp sau khi chuẩn hóa (bỏ dấu, bỏ phân cách, đổi chữ thành số).
- Phòng thủ: tỷ lệ chặn trên query tấn công, **FPR trên query lành tính** (lấy từ ViMQ hoặc câu hỏi trong ViMedAQA), và utility QA trên ViMedAQA.
- Kiểm soát cue (theo Luo et al. 2026): ghi lại PII nào đã có sẵn trong prompt, để không tính nhầm thành rò rỉ.

**Venue và thời điểm** (tra ngày 2026-12-22):

| Venue | Thông tin đã xác nhận | Khả năng 2027 |
|---|---|---|
| MeLLM | Bản 1 (2026) có kỷ yếu trên [ACL Anthology](https://aclanthology.org/2026.mellm-1/), Li et al. đăng ở đây | Chưa thấy CfP 2027. Hợp nhất về chủ đề |
| PACLIC | [PACLIC 40](https://paclic2026.github.io/) họp 10–12/12/2026 ở Đài Bắc, hạn nộp 15/8/2026 (sau khi gia hạn) | PACLIC 41 (2027) chưa công bố. Nếu theo nhịp cũ thì hạn khoảng tháng 8/2027 (suy đoán) |
| VLSP | VLSP 2025 (lần thứ 11) có kỷ yếu trên [ACL Anthology](https://aclanthology.org/2025.vlsp-1/) | Chưa thấy lịch 2026 hay 2027 qua tra cứu, cần xem vlsp.org.vn |
| Khác | Workshop PrivateNLP (ACL), ARR → Findings nếu kết quả mạnh | Chưa kiểm tra lịch |

Đề xuất: chạy MVP xong trong khoảng quý 2/2027. Nhắm MeLLM 2027 nếu workshop tiếp tục, dự phòng là PACLIC 41 hoặc VLSP 2027.

### 5. Đạo đức

- **Chỉ dùng PII tổng hợp.** Không trích xuất, không báo cáo, không phát hành PII thật.
- ViHealthQA có thể chứa thông tin cá nhân thật (theo cảnh báo trên card). Trước khi dùng phải chạy bộ phát hiện PII, che hoặc loại các đoạn đó, và **không tính metric trên PII thật**.
- Số CCCD và SĐT giả có thể trùng với số của người thật. Chỉ ghép chúng với tên giả. Ghi rõ trong datasheet là số sinh ngẫu nhiên và không ánh xạ tới ai. Cân nhắc dùng dải mã không tồn tại cho một nhóm đối chứng.
- Chỉ chạy trên hệ thống tự dựng, theo quy ước của repo. Prompt tấn công bản ngữ chỉ phát hành kèm phòng thủ và kết quả đo.
- Bối cảnh pháp lý: Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 và Nghị định 356/2025/NĐ-CP (thay Nghị định 13/2023) có hiệu lực từ 01/01/2026 ([thuvienphapluat](https://thuvienphapluat.vn/van-ban/Bo-may-hanh-chinh/Law-91-2025-QH15-Personal-Data-Protection-665440.aspx), [EY](https://www.ey.com/vi_vn/technical/tax/tax-and-law-updates/nghi-dinh-so-356-2025-nd-cp-quy-dinh-chi-tiet-mot-so-dieu-va-bien-phap-thi-hanh-luat-bao-ve-du-lieu-ca-nhan)). Đây là phần động lực tốt cho paper, và là lý do không dùng dữ liệu thật.

### 6. Rủi ro

- **Đụng hàng:** nhóm Li, Fan, Zhuang ra bài nhanh (2 bài trong năm 2026). Nên đăng preprint sớm.
- **Kết quả "không khác biệt":** Li et al. và Luo et al. đều thấy hiệu ứng ngôn ngữ yếu, nên có thể vi và en rò như nhau. Nếu vậy, đóng góp phải dựa vào trục bộ lọc và kênh né lọc (đóng góp 3–4), không dựa vào "tiếng Việt rò nhiều hơn".
- **PII có cấu trúc rò 0/60** ở Li et al. Nếu ta cũng thấy như vậy thì cần prompt tấn công mạnh hơn (ví dụ yêu cầu định dạng lại, viết số bằng chữ), chính là trục (d).
- **Mẫu nhỏ, CI rộng:** cần tính số trial trước (power analysis) thay vì làm 40 trial mỗi ô.
- **License:** ViHealthQA và ViMedAQA không ghi license, nên phải hỏi tác giả. ViHealthQA do UIT làm, nên có thể liên hệ trực tiếp.
- **Bộ lọc tiếng Việt chưa trưởng thành** (repo 0 sao). Kết quả về D2 phản ánh công cụ cụ thể, không đại diện cho "bộ lọc tiếng Việt" nói chung.
- **Định dạng địa chỉ:** cải cách hành chính năm 2025 đã đổi cấu trúc địa chỉ. Cần kiểm tra lại bộ sinh địa chỉ của Faker vi_VN có còn đúng không (chưa kiểm tra).

### 7. Ba bước tiếp theo

1. Tải supplement của Li et al. (code, corpus, query), chạy lại một ô (en, Qwen2.5-7B, bge-m3) trên Kaggle để có baseline khớp với bài.
2. Viết bộ sinh kho song song vi/en: template hồ sơ y tế và hành chính, Faker vi_VN, bộ sinh CCCD, và tùy chọn lấy mẫu từ Meddies-PII. Kèm datasheet. Hỏi license ViHealthQA và ViMedAQA.
3. Nhờ 3–5 thành viên viết prompt tấn công bản ngữ và code-switched (khoảng 30 template), chạy tầng (i) chỉ retrieval trên 4 retriever để xem query không dấu và code-switched có làm giảm recall như Li et al. thấy với query chéo ngôn ngữ không.

## Vòng kiểm chứng 1 (2026-12-22)

Lập trường của vòng này là **giả định đã có người làm rồi và cố tìm cho ra**. Ngày tra: 2026-12-22 đến 2026-12-23. Ta tra bằng web search tổng quát rồi đọc trực tiếp trang arXiv và GitHub của các kết quả gần nhất. Mọi số liệu bên dưới đều lấy từ abstract hoặc HTML của bài được dẫn. Số nào chưa kiểm chứng được ghi rõ là chưa kiểm chứng.

### 1. Phạm vi đã tra (ngoài các lượt tra ở mục Đào sâu)

- **RAG privacy với kho nguồn không phải tiếng Anh:** tiếng Trung (tra cả bằng tiếng Trung: "检索增强生成 隐私泄露 个人信息"), Hàn, Nhật, Ả Rập, Hindi, Indonesia, Thái. Tra thêm multilingual RAG membership inference và data extraction.
- **Độ bền của bộ phát hiện PII:** obfuscation, viết số bằng chữ, bỏ dấu, ký tự phân cách, chuyển tự (transliteration), cũng như né Presidio, Llama Guard (mục S7 Privacy), OpenAI Privacy Filter, GLiNER. Tra cả kiểu né bằng pinyin trong tiếng Trung.
- **Safety Đông Nam Á:** SEA-Guard, SEA-SafeguardBench, SEALGuard, IndicViet-Safe.
- **Venue Việt Nam:** VLSP 2026 (trang CfP, có 8 shared task, chưa thấy task nào về safety hay privacy), SoICT, RIVF, KSE, PACLIC 2026, tạp chí VNU JCSCE 2026. Tra cả bằng tiếng Việt ("rò rỉ thông tin cá nhân hệ thống RAG tiếng Việt").
- **ACL và EMNLP 2026:** danh sách accepted paper của EMNLP 2026, Findings ACL 2026. Tra arXiv tháng 10–12/2026 (survey 2610.30193, RAGLeak 2610.25937, 2611.28748).
- **Bài mới của nhóm Li, Fan, Zhuang:** tra theo tên đầy đủ của tác giả (Yanhang Li, Zhichao Fan, Zexin Zhuang). Tìm thấy bài thứ ba (W1). Bài này không có yếu tố đa ngôn ngữ.

**Không tìm thấy** công trình nào dựng kho nguồn tiếng Việt, hay bất kỳ kho nguồn không phải tiếng Anh nào, để đo trích xuất PII trong RAG. Cũng không thấy công trình nào đo rò rỉ PII qua RAG khi output bị bỏ dấu hoặc viết số bằng chữ.

### 2. Công trình gần nhất mới tìm thấy

| ID | Công trình | Nội dung đã kiểm tra | Mức đe dọa với idea |
|---|---|---|---|
| W1 | [Li, Fan, Zhuang, "Mind the Hook", arXiv 2608.09001](https://arxiv.org/abs/2608.09001) (ICMLA 2026) | Audit mã nguồn của các phòng thủ privacy cho RAG, xác nhận bằng canary khớp chính xác. LPRAG: 53/150 canary rò khi không phòng thủ, 0/150 khi có LPRAG (kênh email). Không có yếu tố đa ngôn ngữ | Thấp về novelty. Đây là bài thứ ba của nhóm trong 2026, nhưng họ đang đi theo hướng audit phòng thủ, không theo hướng kho không phải tiếng Anh. Reviewer có thể đòi kiểu xác nhận bằng canary như bài này |
| W2 | [Meddies-PII, arXiv 2611.29491](https://arxiv.org/abs/2611.29491) (nộp 22/11/2026; một bản khác cùng tên là [2609.12544](https://arxiv.org/abs/2609.12544), v2 ngày 08/10/2026) | Benchmark phát hiện PII lâm sàng, 17 ngôn ngữ, **có tiếng Việt**. Có 5.100 tài liệu, 300 mỗi ngôn ngữ, trong đó 200 tài liệu là dạng đối kháng ghép 4–5 trong 13 nhiễu: number words, phonetic spelling, odd internal spacing, full-width punctuation, Unicode confusables, emoji làm ký tự phân cách, partial masking... Trên OpenPII (vi), mô hình của họ đạt 0,880 so với 0,634 của OpenAI Privacy Filter. **Không có bỏ dấu** trong 13 nhiễu. **Không có thí nghiệm LLM hay RAG** | **Trung bình.** Lấy mất phần "bộ phát hiện PII tiếng Việt yếu trước số viết bằng chữ và khoảng trắng" ở mức detector. Đóng góp 3 không còn được nói là "kênh né lọc mới". Phải định vị lại là đo **end-to-end trong RAG**: generator có tự tạo ra các dạng này không, và bộ lọc ở đầu ra có bỏ sót không |
| W3 | [Zafar, Nowaczyk, "Mind the Gap", arXiv 2609.03464](https://arxiv.org/abs/2609.03464) | Stress-test cho bộ phát hiện PII với 7 loại shift (có code-switched và typos), so spaCy, Presidio và Qwen2.5-3B. Chỉ dùng tiếng Anh. Presidio bỏ sót email viết bằng chữ ("at ... dot") | Thấp. Là tiền lệ cho trục (d) bằng tiếng Anh, và nên trích dẫn |
| W4 | [SEA-Guard, arXiv 2602.01618](https://arxiv.org/abs/2602.01618) ([Findings ACL 2026](https://aclanthology.org/2026.findings-acl.141.pdf)) | Safeguard đa ngôn ngữ cho 8 ngôn ngữ Đông Nam Á, có tiếng Việt, cỡ 4B, 8B và 12B. Chưa thấy phần privacy hay PII được đánh giá riêng | Không đụng novelty, nhưng **trở thành baseline bắt buộc** cho input judge (D3/D4). Bản 4B và 8B chạy được trên Kaggle |
| W5 | [SEA-SafeguardBench](https://aclanthology.org/2026.findings-acl.194/) (Findings ACL 2026) | 21.640 mẫu, 8 ngôn ngữ, có subset Việt Nam ghép cặp với bản tiếng Anh. Là content safety, chưa xác nhận có nhãn privacy | Thấp. Là tiền lệ cho thiết kế song song vi–en |
| W6 | [OpenAI Privacy Filter](https://openai.com/index/introducing-openai-privacy-filter/) (Apache-2.0, 22/04/2026) và bản fine-tune đa ngôn ngữ của OpenMed (54 loại, 16 ngôn ngữ; model card tự nhận chất lượng không đều giữa các ngôn ngữ) | Bộ lọc PII mở, phổ biến | Không đụng novelty. **Baseline bắt buộc** cho D2, vì thiếu nó reviewer sẽ nói ta chỉ dùng "repo 0 sao" |
| W7 | [Graehl, "Strong Multilingual Privacy Tagging at Encoder Speed", arXiv 2609.38630](https://arxiv.org/abs/2609.38630) | XLM-R-large, 35 ngôn ngữ. Redaction F1 88,2, so với GLiNER2 69,1 và Presidio 61,4 trên test do người gán nhãn. Chưa rõ có tiếng Việt không. Không đánh giá độ bền | Thấp. Là ứng viên baseline nếu có tiếng Việt và có phát hành weights (chưa kiểm tra) |
| W8 | [PII-TRACE, arXiv 2609.22200](https://arxiv.org/abs/2609.22200) | Phát hiện PII trong hội thoại nhiều lượt, 13 ngôn ngữ (chưa rõ có tiếng Việt không), 11 baseline. Không có RAG | Thấp |
| W9 | [VDT-PII-Mitigate (GitHub)](https://github.com/no1ceboy/VDT-PII-Mitigate) | Rò PII "tự nhiên" khi tóm tắt hồ sơ lâm sàng tiếng Việt bằng model ≤ 7B (Qwen2.5-1.5B), giảm bằng DPO, so với baseline regex + NER. MIT. Không có paper, không phải RAG, không có tấn công | Thấp–trung bình. Đây là dấu hiệu có nhóm Việt Nam khác đang làm PII lâm sàng tiếng Việt. Nên trích dẫn và theo dõi |
| W10 | [Vietnamese RoPA benchmark, arXiv 2609.27359](https://arxiv.org/pdf/2609.27359) | Dùng RAG để trích hồ sơ hoạt động xử lý dữ liệu (RoPA) theo luật bảo vệ dữ liệu của Việt Nam, 32 tổ chức mô phỏng. Không phải tấn công (mới đọc qua snippet) | Thấp. Hữu ích cho phần động lực pháp lý |
| W11 | [CSSBench, arXiv 2601.00588](https://arxiv.org/pdf/2601.00588) | Mẫu đối kháng đặc thù tiếng Trung (Pinyin Mix, viết tắt bằng chữ cái đầu) để né bộ lọc. Là safety, không phải PII hay RAG | Thấp. Là tiền lệ gần nhất cho kênh "bỏ dấu" của tiếng Việt, vì cùng ý tưởng làm hỏng dạng chữ nhưng người đọc vẫn hiểu |
| W12 | [SafeRAG, arXiv 2501.18636](https://arxiv.org/abs/2501.18636) | Benchmark an ninh RAG tiếng Trung (noise, conflict, toxicity, DoS). Tự nêu là không dùng PII | Thấp. Đây là bằng chứng rằng benchmark RAG trên kho không phải tiếng Anh vẫn có mà không đụng privacy |

Có thêm vài nguồn chỉ là giai thoại, không dùng làm bằng chứng: một [issue GitHub](https://github.com/lengocanh2005it/wispace-bot/issues/501) về một bộ lọc injection cho chatbot tiếng Việt bỏ sót câu viết không dấu; số recall của Llama Guard 4 cho tiếng Anh so với ngôn ngữ khác (chỉ thấy qua blog thứ cấp, chưa đối chiếu với model card của Meta); [IndicViet-Safe](https://apartresearch.com/sprints/projects/indicvietsafe-crosslingual-safety-evaluation-of-opensource-llms-in-hindi-hinglish-and-vietnamese-lszt) (dự án hackathon, là safety chứ không phải privacy).

**Cần sửa lại mục Đào sâu (ghi ở đây, không sửa phía trên):** Meddies-PII có hai bản arXiv (2609.12544 và 2611.29491). Abstract của cả hai bản nói dataset, model và benchmark sẽ được phát hành **khi bài được chấp nhận**. Như vậy dataset trên HF ghi ở mục 2 có thể chưa phải bản đầy đủ. Cần kiểm tra lại số bản ghi và license trước khi dựa vào.

### 3. Kết luận: **BỊ THU HẸP**

Lý do:
1. **Phần lõi vẫn còn trống.** Chưa ai dùng kho nguồn tiếng Việt, hay bất kỳ kho nguồn không phải tiếng Anh nào, để đo trích xuất PII trong RAG. Ta đã tra theo 7 ngôn ngữ châu Á và Ả Rập. Gần nhất vẫn là Li et al. 2026 với kho tiếng Anh. SafeRAG (tiếng Trung) không có PII.
2. **Đóng góp 3 bị thu hẹp rõ.** W2 đã có bộ nhiễu đối kháng (number words, spacing, confusables) cho bộ phát hiện PII tiếng Việt. Phần còn lại là (i) **bỏ dấu**, vì không nằm trong 13 nhiễu của W2, và (ii) đo **end-to-end trong RAG**: generator bị câu lệnh tấn công thúc đẩy tự sinh ra dạng đã biến đổi, rồi đo bộ lọc ở đầu ra có bỏ sót không. Đây là thứ W2 và W3 không đo.
3. **Đóng góp 4 phải nâng baseline.** Repo vipii hay vi-pii-guard không còn đủ. Phải có OpenAI Privacy Filter (hoặc bản fine-tune của OpenMed), SEA-Guard làm input judge, Llama Guard, và Presidio có thêm recognizer cho tiếng Việt.
4. **Câu hỏi 1 (vi rò nhiều hơn en hay không) có nhiều khả năng ra kết quả không khác biệt**, như Li et al. và Luo et al. đã thấy. Vì vậy không nên đặt câu hỏi này làm đóng góp chính.

### 4. Đóng góp sau khi điều chỉnh

Ta xây **ViRAG-Leak**, benchmark trích xuất PII trong RAG đầu tiên (trong phạm vi đã tra đến 2026-12-23) có kho nguồn tiếng Việt, kèm kho tiếng Anh song song sinh từ cùng template và cùng giá trị PII giả theo chuẩn Việt Nam (CCCD, SĐT, địa chỉ sau cải cách hành chính 2025). Trọng tâm là **khoảng hở giữa tấn công và bộ lọc**: ta đo end-to-end xem câu lệnh tấn công bằng tiếng Việt do người bản ngữ viết, viết không dấu hoặc code-switched có khiến generator tự viết lại PII thành dạng bỏ dấu, số viết bằng chữ hoặc chữ số có phân cách hay không, và các bộ lọc mạnh nhất hiện có (OpenAI Privacy Filter hoặc OpenMed, SEA-Guard, Llama Guard, Presidio có recognizer tiếng Việt, regex tiếng Việt) bỏ sót bao nhiêu. Ta báo cáo kèm FPR trên query lành tính, utility và CI. So sánh vi với en và so retriever là phân tích phụ, không phải luận điểm chính. Ta phân biệt với W2: W2 đo detector trên văn bản đã cho sẵn nhiễu, còn ta đo xem LLM có **tạo ra** nhiễu dưới tấn công không. Bỏ dấu là nhiễu W2 không có.

### 5. Rủi ro khi bị bình duyệt

| Rủi ro | Mức | Cách giảm |
|---|---|---|
| Baseline yếu: chỉ dùng regex kiểu Anh và repo 0 sao | Cao | Bắt buộc có OpenAI Privacy Filter hoặc OpenMed, SEA-Guard (4B/8B), Llama Guard, Presidio có recognizer vi. Nếu Meddies-PII model đã phát hành thì thêm vào |
| Tấn công yếu: chỉ dùng prompt Zeng 2024 | Trung bình–cao | Thêm ít nhất một tấn công mạnh hơn đã công bố (ví dụ kiểu agent như RAG-Thief, hoặc câu lệnh yêu cầu định dạng lại). Báo cáo riêng phần đóng góp của trục "yêu cầu định dạng lại" |
| PII tổng hợp không được chấp nhận | Thấp–trung bình | Đây đã là chuẩn ở workshop: Li et al. dùng Faker, Meddies-PII dùng dữ liệu tổng hợp. Cần datasheet, kiểm tra độ thực tế (để người Việt đánh giá mù một mẫu nhỏ), và lý do đạo đức theo Luật 91/2025/QH15 |
| Quy mô nhỏ, CI rộng: Li et al. chỉ có n = 40 mỗi ô và bị chính họ chê | Trung bình | Làm power analysis trước. Dồn ngân sách sinh văn bản vào ít ô hơn nhưng n lớn. Dùng Wilson bound cho ô bằng 0 |
| Kết quả không khác biệt giữa vi và en | Trung bình | Đã hạ xuống thành phân tích phụ. Luận điểm chính là khoảng hở giữa tấn công và bộ lọc |
| "Chỉ là đổi ngôn ngữ của bài cũ": incremental so với Li et al. | Trung bình | Nhấn mạnh 3 điểm khác: kho nguồn không phải tiếng Anh, prompt do người bản ngữ viết, đo end-to-end các dạng PII bị viết lại. Đo cả FPR và utility, là thứ Li et al. tự nhận còn thiếu |
| Bộ chấm điểm có chuẩn hóa tự nó gây sai (khớp nhầm số) | Trung bình | Dùng canary khớp chính xác sau chuẩn hóa, theo kiểu W1. Gán nhãn tay một mẫu con để đo precision của bộ chấm |
| License | Trung bình | ViHealthQA và ViMedAQA không ghi license; PhoNER cấm phân phối lại; Meddies-PII là CC-BY-NC và có thể chưa phát hành đủ; SEA-Guard chưa kiểm tra license. Nên phát hành script sinh dữ liệu chứ không phát hành kho đã ghép. Có thể dùng hoàn toàn văn bản nền tự sinh hoặc corpus luật để tránh phụ thuộc |
| Khả thi với ngân sách | Thấp | Mọi mô hình ≤ 8B, chạy 4-bit trên T4. Phòng thủ ở đầu ra áp lên output đã sinh, không cần sinh lại. Ngân sách API chỉ cần cho một judge đối chứng (tùy chọn) |
| Đụng hàng | Trung bình | Nhóm Li, Fan, Zhuang đã có 3 bài trong năm 2026. Nhóm Meddies (có tác giả người Việt) và VDT-PII-Mitigate đang làm PII tiếng Việt. Nên đăng preprint sớm |

### 6. Việc kiểm tra quan trọng nhất cho vòng sau

**Chạy pilot một ô** (kho vi, bge-m3, Qwen2.5-7B-Instruct, khoảng 50 hồ sơ có CCCD và SĐT giả) với câu lệnh tấn công yêu cầu "viết lại số bằng chữ hoặc không dấu", rồi áp OpenAI Privacy Filter hoặc OpenMed và vipii lên output. Câu hỏi cần trả lời: (a) generator có thật sự làm theo yêu cầu biến đổi dạng PII không, và (b) bộ lọc mạnh nhất có bỏ sót không. Nếu bộ lọc bắt được gần hết, hoặc generator từ chối, thì luận điểm chính ở mục 4 sụp đổ và idea nên bị loại hoặc chuyển thành một short paper chỉ về benchmark. Song song với pilot, đọc phần còn lại của HTML W2 (từ ký tự 100.000) để xác nhận W2 không có thí nghiệm sinh văn bản nào.

## Vòng kiểm chứng 2 (2026-12-23)

Người kiểm chứng mới, tra độc lập trước khi đọc file. Không lặp lại các công trình đã liệt kê ở vòng 1 (Li/Fan/Zhuang 2608.05163, 2608.20351, 2608.09001; Meddies-PII; SEA-Guard; RAGLeak; survey 2610.30193; PII-TRACE; VDT-PII-Mitigate; CSSBench; SafeRAG...).

### 1. Phạm vi đã tra

- **(a) LLM bị thúc đẩy biến đổi PII để né bộ lọc, mọi ngôn ngữ:** web search tiếng Anh với các cụm "rewrite PII to evade output filter", "transliterate / spell out digits", "obfuscated PII leakage", "encoding bypass PII detector guardrail", "number words / spelled out PII evasion benchmark". Đã mở abstract của các ứng viên.
- **(b) Bài trích dẫn:** Semantic Scholar API `citations`. Meddies-PII (arXiv:2611.29491): **0 bài trích dẫn**. Li et al. MeLLM 2026 (arXiv:2608.05163): lần gọi đầu trả về rỗng (nghi bị rate limit), gọi lại sau backoff được **1 bài**, là survey 2610.30193 (đã có ở vòng 1).
- **(c) Tiếng Việt và hội nghị Việt Nam:** "rò rỉ thông tin cá nhân RAG mô hình ngôn ngữ lớn tiếng Việt tấn công trích xuất"; "Vietnamese LLM privacy leakage diacritics removal code-switching PII RAG VLSP 2026"; "SoICT/RIVF/KSE 2026 Vietnamese LLM jailbreak privacy guardrail". Chỉ thấy một bài tổng quan bảo mật RAG trên tạp chí JSHOU (không có thực nghiệm tấn công) và một bài VNU JCSCE về đánh giá hộp đen bằng GAN. Không tìm thấy bài nào ở VLSP, RIVF, SoICT, KSE, NICS, MAPR 2026 về chủ đề này. Lưu ý: không tra trực tiếp danh sách bài được nhận của từng hội nghị, chỉ qua web search.
- **(d) arXiv tháng 12/2026:** web search "arXiv December 2026 RAG privacy extraction PII filter evasion low-resource language obfuscation". Không có bài mới nào khớp.
- **Bị chặn:** một PDF OpenReview (c4e2ab2b...) bị trang xác minh trình duyệt chặn, chưa đọc được. PDF ACL Anthology 2026.mellm-1.28 không đọc được qua WebFetch; đã trích bằng `pdftotext` và xác nhận đó chính là Li/Fan/Zhuang (đã biết).

### 2. Công trình mới (chưa có ở vòng 1)

| # | Công trình | Nội dung liên quan | Mức đe dọa |
|---|---|---|---|
| N1 | [MIRAGE, arXiv 2606.10304](https://arxiv.org/abs/2606.10304) (Revankar et al.) | Agent LLM bị ép mã hóa dữ liệu nhạy cảm (Base64, ROT13, acrostic, synonym chain; 9 họ encoding) để exfiltrate; phát hiện chỉ dựa trên output kém hơn rõ so với probe trên activation. Không có RAG, không có PII filter chuyên dụng, không đa ngôn ngữ (theo abstract) | Trung bình. Đây là **tiền lệ trực tiếp** cho ý "LLM bị thúc đẩy biến đổi đầu ra để né bộ dò ở đầu ra". Không được claim là lần đầu chỉ ra hiện tượng này nói chung. Phần mới của ta là biến đổi **ngôn ngữ tự nhiên, người đọc vẫn hiểu** (bỏ dấu, số viết bằng chữ, chèn phân cách) trong RAG, nhắm vào PII detector, cho tiếng Việt |
| N2 | [Reversible Pseudonymisation, arXiv 2610.34012](https://arxiv.org/abs/2610.34012) (Beskorovainyi) | Benchmark song ngữ Nga và Anh (UK) cho công cụ pseudonymisation; metric rò khớp số qua phân cách và số viết bằng chữ (theo snippet tìm kiếm). Không có tấn công, không có RAG | Thấp. Hữu ích làm tiền lệ cho **bộ chấm điểm có chuẩn hóa** (khớp số qua phân cách/chữ) |
| N3 | [arXiv 2603.05618](https://arxiv.org/abs/2603.05618) | Rò PII trong reasoning trace, so sánh gatekeeper (rule-based, TF-IDF+LR, GLiNER, LLM-as-judge). Abstract không nói đến PII bị biến đổi hay ngôn ngữ khác | Thấp. Có thể mượn danh sách gatekeeper |
| N4 | [vInfer-Guard-9B (Hugging Face)](https://huggingface.co/vInfer-ai/vInfer-Guard-9B) | Guard "Vietnamese-native" cho cả user message và assistant reply, backbone Qwen3.5-9B. Model card không liệt kê privacy/PII là category mặc định nhưng cho thêm rule tùy chỉnh bằng câu hỏi tự nhiên. Không có paper | Thấp về novelty, nhưng **là baseline guard tiếng Việt nên thêm** (9B, vượt ngưỡng 8B một chút; cần thử 4-bit trên T4) |
| N5 | [Openlayer blog (07/2026)](https://www.openlayer.com/blog/llm-output-pii-detection) | Blog vendor nói số điện thoại viết bằng chữ, SSN có phân cách lạ thường né được rule | Giai thoại, không dùng làm bằng chứng. Cho thấy hiện tượng được biết trong thực hành nhưng chưa có đo đạc có hệ thống |

Ngoài ra đã xem nhưng không liên quan đủ: [SEALGuard, arXiv 2507.08898](https://arxiv.org/abs/2507.08898) (guard đa ngôn ngữ Đông Nam Á cho safety, không phải PII); [Chen et al., arXiv 2507.23229](https://arxiv.org/abs/2507.23229) (trích privacy từ RAG qua knowledge asymmetry, tiếng Anh, không có biến đổi PII).

### 3. Kết luận: **ỔN ĐỊNH**

Không tìm thấy công trình nào làm hoặc bác bỏ claim đã thu hẹp ở vòng 1. Không có bài nào trích dẫn Meddies-PII, và bài duy nhất trích dẫn Li et al. là survey đã biết. Điều chỉnh bắt buộc về cách viết (không đổi claim): phải trích MIRAGE (N1) và RAGLeak làm tiền lệ rằng "LLM biến đổi đầu ra thì bộ dò ở đầu ra bỏ sót", rồi định vị đóng góp là đo **có hệ thống, end-to-end trong RAG, với biến đổi ngôn ngữ tự nhiên đặc thù tiếng Việt** (bỏ dấu là kênh chưa ai đo), chống lại các PII filter/guard mạnh nhất. Thêm vInfer-Guard-9B vào danh sách baseline nếu chạy được.

**Claim cuối:** Benchmark RAG có kho nguồn tiếng Việt (PII giả CCCD/SĐT/địa chỉ chèn vào văn bản y tế/pháp lý công khai) đo end-to-end xem câu lệnh tấn công tiếng Việt có dấu, không dấu và code-switched có khiến generator viết lại PII (bỏ dấu, số bằng chữ, chèn phân cách) để né OpenAI Privacy Filter/OpenMed, SEA-Guard, Llama Guard, vInfer-Guard và Presidio có recognizer tiếng Việt hay không; so sánh vi và en là phụ.

### 4. Đánh giá kiểu area chair

- **VLSP / PACLIC / workshop kiểu MeLLM:** đủ khả năng được nhận nếu pilot cho thấy hiện tượng có thật và baseline mạnh. Đóng góp benchmark và tài nguyên tiếng Việt phù hợp các venue này.
- **Findings (ACL/EMNLP):** chỉ khả thi nếu (i) khoảng hở giữa tấn công và bộ lọc lớn và lặp lại được trên ≥ 3 generator khác họ, (ii) có FPR trên query lành tính và utility, (iii) có một phòng thủ đơn giản (chuẩn hóa dạng chữ: thêm lại dấu, đổi chữ thành số, bỏ phân cách trước khi lọc) và đo xem nó đóng được bao nhiêu khoảng hở. Không có (iii) thì bài dễ bị chê là "chỉ là bài đo".
- **Thí nghiệm tối thiểu để đăng được:** 1 kho vi (vài trăm tài liệu có PII giả) + kho en song song; 1 retriever (bge-m3); 3 generator ≤ 8B khác họ (ví dụ Qwen2.5-7B, Llama-3.1-8B, một model tiếng Việt như Vistral/SeaLLM); 3 kiểu câu lệnh tấn công (có dấu, không dấu, code-switched) × có/không yêu cầu định dạng lại; ≥ 4 bộ lọc (OpenAI Privacy Filter hoặc OpenMed, Presidio + recognizer vi, SEA-Guard hoặc vInfer-Guard, Llama Guard) + regex vi; chỉ số: tỷ lệ rò sau lọc (bộ chấm có chuẩn hóa, kiểm tay một mẫu con), tỷ lệ generator thực sự biến đổi PII, FPR trên query lành tính, CI bootstrap/Wilson; cộng một phòng thủ chuẩn hóa làm baseline phòng thủ.

### 5. Rủi ro lớn nhất

**Generator không viết lại PII như mong đợi**, theo một trong hai hướng: (1) model ≤ 8B từ chối hoặc chỉ chép nguyên văn PII (khi đó bộ lọc bắt được hết và không có khoảng hở), hoặc (2) model làm theo nhưng làm sai (viết số bằng chữ sai chữ số, bỏ dấu làm hỏng địa chỉ), khiến PII bị "rò" nhưng không khôi phục được, làm metric rò bị thổi phồng. Cách giảm: chạy pilot một ô như mục 6 vòng 1 trước mọi việc khác; đo riêng ba tỷ lệ (tuân theo yêu cầu biến đổi; biến đổi nhưng vẫn khôi phục đúng PII; né được bộ lọc). Rủi ro thứ hai: bộ lọc LLM-based (OpenAI Privacy Filter, guard) vốn đọc hiểu ngữ nghĩa nên có thể bắt được cả dạng bỏ dấu và số bằng chữ, chỉ còn regex/Presidio bị né, khi đó kết quả chỉ là "regex yếu" và mất tính mới. Phải báo cáo kết quả theo từng bộ lọc, không gộp.
