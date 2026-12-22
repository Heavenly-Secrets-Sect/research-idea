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
