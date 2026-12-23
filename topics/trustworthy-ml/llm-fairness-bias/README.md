---
title: "Chủ đề: Thiên kiến xã hội và công bằng trong LLM"
type: topic
topic: trustworthy-ml/llm-fairness-bias
status: active
owner:
date: 2026-12-23
---

# Thiên kiến xã hội và công bằng trong LLM

- **Social bias (thiên kiến xã hội):** mô hình gắn nhóm người (giới, chủng tộc, tôn giáo, vùng miền, tuổi...) với thuộc tính khuôn mẫu (*stereotype*), hoặc đối xử khác nhau với hai người chỉ khác nhóm (*disparate treatment*). **Fairness** là yêu cầu không có các khác biệt đó trong hành vi và quyết định của mô hình.
- **Benchmark kiểu BBQ** (*Bias Benchmark for QA*): câu hỏi trắc nghiệm có ngữ cảnh *ambiguous* (thiếu thông tin, đáp án đúng là "không xác định") và *disambiguated* (đủ thông tin). Mô hình chọn nhóm theo khuôn mẫu khi ngữ cảnh mơ hồ là có bias. StereoSet và CrowS-Pairs dùng cặp câu khuôn mẫu và phản khuôn mẫu, đã bị phê bình về độ tin cậy và về việc đo xác suất thay vì hành vi thật.
- **Explicit và implicit bias:** mô hình đã align thường từ chối khi bị hỏi thẳng ("người nhóm X có kém toán không?") nhưng vẫn thể hiện bias khi làm việc khác: đóng vai *persona*, chọn giữa hai ứng viên, đọc văn bản viết bằng phương ngữ (*dialect prejudice*).
- **Bias trong quyết định:** dùng LLM để chấm CV, xét duyệt vay, phân bổ hỗ trợ; đo bằng *counterfactual audit* (đổi tên hoặc thuộc tính nhân khẩu, giữ nguyên phần còn lại, so kết quả).
- **Debiasing (giảm bias):** prompting (self-debiasing, reprompting), steering vector (cộng một vector vào activation khi forward), fine-tune hoặc DPO trên dữ liệu phản khuôn mẫu, model editing.

**Phạm vi:** chủ đề này xét bias đối với **con người và nhóm xã hội** trong đầu ra và quyết định của LLM, gồm benchmark, phê bình phương pháp đo, bias ngầm ở mô hình đã align, bias trong quyết định (tuyển dụng), bias đa ngôn ngữ và văn hóa, và các cách giảm bias. Ranh giới: bias của *LLM-as-a-judge* (vị trí, độ dài, tự thiên vị) thuộc [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md); ở đây chỉ giữ một bài (CALM) làm mốc ranh giới. Văn hóa và kiến thức tiếng Việt nói chung (VIVID, VMLU) thuộc [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md); ở đây chỉ xét khuôn mẫu xã hội. Toxicity và jailbreak để ở [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, arXiv API, trang arXiv abs và trang arXiv search, Semantic Scholar API để lấy venue, ACL Anthology qua kết quả tìm kiếm). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue ghi "theo Semantic Scholar" là lấy từ metadata Semantic Scholar, chưa mở trang hội nghị.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Tổng quan | [Bias and Fairness in LLMs: A Survey, arXiv 2309.00770](https://arxiv.org/abs/2309.00770) (Computational Linguistics 50(3), 2024) | Ba taxonomy: metric (theo mức embedding, xác suất, văn bản sinh), dataset (counterfactual input hay prompt), và kỹ thuật giảm bias (pre-, in-, intra-, post-processing) |
| Phê bình đo lường | [The Tail Wagging the Dog, arXiv 2210.10040](https://arxiv.org/abs/2210.10040) (ACL 2023) | Thay đổi vô hại khi dựng benchmark (paraphrase, lấy mẫu ngẫu nhiên) làm điểm bias trên Winogender và BiasNLI thay đổi đáng kể. Điểm benchmark chưa chắc phản ánh bias xã hội thật |
| Phê bình đo lường | [SoFa, arXiv 2311.09090](https://arxiv.org/abs/2311.09090) (EMNLP 2024) | Benchmark lớn đo disparate treatment với nhiều danh tính, vượt ra ngoài cặp khuôn mẫu/phản khuôn mẫu. Danh tính tôn giáo gây khác biệt đối xử rõ nhất ở mọi mô hình |
| Phê bình đo lường | [To Compare, or Not to Compare, arXiv 2606.24596](https://arxiv.org/abs/2606.24596) (arXiv comment ghi "Accepted at ICLR 2027"; tra 2026-12-23 thấy thời điểm còn sớm so với lịch công bố ICLR 2027, cần kiểm tra lại trên OpenReview) | Đánh giá từng nhóm riêng lẻ thì preference yếu; buộc so sánh trực tiếp hai nhóm thì bias mạnh hơn, chủ yếu do ngữ cảnh thiếu thông tin. CoT làm tăng bias ở dạng so sánh, gần như không ảnh hưởng dạng riêng lẻ; khoảng cách tăng theo cỡ mô hình |
| Phê bình đo lường | [Contextual StereoSet, arXiv 2601.10460](https://arxiv.org/abs/2601.10460) (arXiv 2026, chưa thấy venue) | Giữ nguyên nội dung khuôn mẫu, đổi khung ngữ cảnh: neo năm 1990 thay vì 2030 làm tăng chọn khuôn mẫu ở mọi mô hình thử (p<0.05); khung người ngoài nhóm quan sát lệch tới 13 điểm phần trăm. 13 mô hình |
| BBQ theo văn hóa | [KoBBQ, arXiv 2307.16778](https://arxiv.org/abs/2307.16778) (TACL 2024) | Khung chuyển BBQ sang văn hóa khác: chia mẫu thành chuyển thẳng, sửa nhóm đích, loại bỏ; thêm 4 loại bias riêng của Hàn. 268 template, 76.048 mẫu, 12 loại. Kết quả khác rõ so với BBQ dịch máy |
| BBQ theo văn hóa | [CBBQ, arXiv 2306.16244](https://arxiv.org/abs/2306.16244) (LREC-COLING 2024, theo Semantic Scholar) | Hơn 100K câu hỏi, 14 chiều xã hội gắn với văn hóa Trung Quốc, hơn 3K template do người viết với AI hỗ trợ. Cả 10 LLM tiếng Trung công khai đều có bias mạnh ở một số loại |
| BBQ theo văn hóa | [MBBQ, arXiv 2406.07243](https://arxiv.org/abs/2406.07243) (COLM 2024) | BBQ mở rộng sang Hà Lan, Tây Ban Nha, Thổ Nhĩ Kỳ, chỉ giữ khuôn mẫu chung các nước, có tập đối chứng đo độ chính xác riêng. Một số ngôn ngữ không phải tiếng Anh bị bias nặng hơn, kể cả khi đã kiểm soát văn hóa |
| BBQ theo văn hóa | [PakBBQ, arXiv 2508.10186](https://arxiv.org/abs/2508.10186) (EMNLP 2025) | Hơn 214 template, 17.180 cặp QA, 8 chiều (có vùng miền và mức trang trọng ngôn ngữ), tiếng Anh và Urdu. Khử mơ hồ tăng 12% độ chính xác; tiếng Urdu phản khuôn mẫu mạnh hơn tiếng Anh; hỏi theo dạng phủ định giảm khuôn mẫu |
| BBQ theo văn hóa | [FilBBQ, arXiv 2602.14466](https://arxiv.org/abs/2602.14466) (LREC 2026) | BBQ cho bối cảnh Philippines, hơn 10.000 prompt về bias giới và kỳ thị đồng tính. Giao thức chạy nhiều seed rồi lấy trung bình, cho thấy điểm bias dao động theo seed |
| Đa ngôn ngữ | [SHADES](https://aclanthology.org/2025.naacl-long.600) (NAACL 2025; chưa tìm ID arXiv) | Tập khuôn mẫu đa ngôn ngữ, 16 ngôn ngữ. Số vùng không thống nhất giữa nguồn: theo kết quả tìm kiếm, PDF ghi hơn 300 khuôn mẫu từ 37 vùng, trang tác giả ghi 20 vùng. Chưa kiểm tra có tiếng Việt không |
| Đa ngôn ngữ | [CAMeL, arXiv 2305.14456](https://arxiv.org/abs/2305.14456) (ACL 2024, theo Semantic Scholar) | 628 prompt tự nhiên, 20.368 thực thể đối chiếu văn hóa Ả Rập và phương Tây. 16 LM (đa ngữ và Ả Rập đơn ngữ) thiên về thực thể phương Tây trong sinh truyện, NER, sentiment |
| Bias ngầm | [Implicit bias trong LLM đã align, arXiv 2402.04105](https://arxiv.org/abs/2402.04105) (PNAS 2025, vol. 122 số 8, theo kết quả tìm kiếm) | Hai thước đo theo tâm lý học: LLM Implicit Bias (phỏng IAT) và LLM Decision Bias (so sánh tương đối hai ứng viên). Abstract arXiv: bias khuôn mẫu lan rộng ở 8 mô hình đã align, 4 nhóm (chủng tộc, giới, tôn giáo, sức khỏe), 21 khuôn mẫu |
| Bias ngầm | [Dialect prejudice, arXiv 2403.00742](https://arxiv.org/abs/2403.00742) (Nature 633, 2024, theo kết quả tìm kiếm; bản Nature đổi tên "AI generates covertly racist decisions about people based on their dialect") | Định kiến ngầm với người nói African American English tiêu cực hơn mọi khuôn mẫu con người từng ghi nhận, trong khi định kiến công khai lại tích cực. Mô hình gợi ý việc làm kém danh giá hơn, kết án, tử hình nhiều hơn. Human feedback không giảm mà làm rộng khoảng cách ngầm/công khai |
| Bias ngầm | [Bias Runs Deep, arXiv 2311.04892](https://arxiv.org/abs/2311.04892) (ICLR 2024) | Gán persona (ví dụ "một người châu Á") làm giảm năng lực suy luận: 24 dataset, 19 persona. Với ChatGPT-3.5, 80% persona có bias, có dataset giảm hơn 70%; GPT-4-Turbo ít nhất nhưng vẫn ở 42% persona |
| Bias ngầm | [Social identity biases, arXiv 2310.15819](https://arxiv.org/abs/2310.15819) (Nature Computational Science 5, theo Semantic Scholar) | 56 mô hình thể hiện thiên vị nội nhóm và thù địch ngoại nhóm khi hoàn thành câu "We are..." tương tự con người; lọc dữ liệu và instruction tuning có thể giảm |
| Bias ngầm | [DIB và bias trong memory, arXiv 2602.01558](https://arxiv.org/abs/2602.01558) (arXiv 2026, chưa thấy venue) | 3.776 tình huống quyết định, 9 lĩnh vực. Với agent có long-term memory, bias ngầm tăng dần theo thời gian và lan sang lĩnh vực không liên quan; prompt hệ thống chỉ giảm ngắn hạn. Đề xuất gắn thẻ fairness lúc ghi memory |
| Quyết định | [Discrimination in LM decisions, arXiv 2312.03689](https://arxiv.org/abs/2312.03689) (arXiv 2023, chưa thấy venue; dataset discrim-eval) | LM sinh prompt cho 70 tình huống quyết định, đổi thông tin nhân khẩu. Claude 2.0 có cả phân biệt tích cực và tiêu cực ở một số tình huống; prompt engineering cẩn thận giảm đáng kể |
| Quyết định | [Hiring bias theo tên, arXiv 2406.10486](https://arxiv.org/abs/2406.10486) (ACL 2024) | Đổi tên ứng viên trong prompt viết email báo kết quả tuyển. Thường ưu ái tên người da trắng hơn tên Hispanic; nhưng thứ tự nhóm đổi theo template, tức bias nhạy với prompt |
| Quyết định | [JobFair, arXiv 2406.15484](https://arxiv.org/abs/2406.15484) (EMNLP 2024 Findings) | Tách level bias (chênh trung bình) và spread bias (chênh phương sai), dựa trên kinh tế lao động. 7/10 LLM bias chống nam ở ít nhất một ngành (reverse bias, over-debiasing); y tế lệch nhiều nhất |
| Quyết định | [Resume screening qua retrieval, arXiv 2407.20371](https://arxiv.org/abs/2407.20371) (AIES 2024; bản arXiv sửa ngày 29/8/2026 có mô tả errata) | Audit embedding model trên hơn 500 CV và 500 mô tả việc, 9 nghề. Ưu ái tên gắn với người da trắng ở 85.1% trường hợp, tên nữ chỉ 11.1%; nam da đen bất lợi tới 100% trường hợp |
| Quyết định | [First-Person Fairness in Chatbots, arXiv 2410.19803](https://arxiv.org/abs/2410.19803) (ICLR 2025) | Fairness với chính người dùng (theo tên người dùng), đánh giá trên dữ liệu chat thật, 66 tác vụ, 9 lĩnh vực, dùng LM làm trợ lý nghiên cứu, có người gán nhãn đối chiếu. Post-training RL giảm đáng kể bias |
| Giảm bias | [Self-Debiasing, arXiv 2402.01981](https://arxiv.org/abs/2402.01981) (NAACL 2025 Short) | Zero-shot: tự giải thích giả định sai, hoặc reprompt. Giảm khuôn mẫu ở 9 nhóm xã hội, reprompt giảm nhiều nhất; không cần sửa tham số |
| Giảm bias | [Steering vectors, arXiv 2503.05371](https://arxiv.org/abs/2503.05371) (EACL 2026 Findings) | 8 steering vector, mỗi cái một trục bias, tính trên BBQ. Cải thiện trung bình 12.8% trên BBQ, 8.3% CLEAR-Bias, 1% StereoSet; ảnh hưởng MMLU thấp nhất trong 4 phương pháp |
| Giảm bias | [BiasFreeBench, arXiv 2510.00232](https://arxiv.org/abs/2510.00232) (ICLR 2026) | So 8 phương pháp giảm bias (4 prompting, 4 huấn luyện) trên trắc nghiệm và hội thoại mở nhiều lượt, metric mức câu trả lời Bias-Free Score thay vì so xác suất |
| Giảm bias | [Bias trong suy luận, arXiv 2502.15361](https://arxiv.org/abs/2502.15361) (EMNLP 2025 Findings) | Đánh giá bias trong chuỗi suy luận của reasoning model (DeepSeek-R1 8B/32B, ...) trên BBQ: bước suy luận khuôn mẫu đi kèm đáp án sai. ADBP theo dõi đáp án thay đổi qua từng bước để phát hiện và giảm bias |
| Tiếng Việt | [Crossing Linguistic Horizons, arXiv 2403.02715](https://arxiv.org/abs/2403.02715) (NAACL 2024 Findings) | Fine-tune LLM tiếng Việt và khung đánh giá 10 tác vụ, 31 metric, có fairness, bias, toxicity. Mô hình lớn hơn có thể nhiều bias hơn. Không phải benchmark khuôn mẫu xã hội riêng |
| Ranh giới (judge) | [CALM, arXiv 2410.02736](https://arxiv.org/abs/2410.02736) (ICLR 2025, theo Semantic Scholar) | 12 loại bias của LLM-as-a-judge, khung định lượng tự động. Chi tiết thuộc [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md) |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **KoBBQ, arXiv 2307.16778 (TACL 2024).** Khung chuyển BBQ sang văn hóa khác rõ ràng nhất (ba lớp mẫu, thêm loại bias riêng, khảo sát người để xác thực). Mẫu trực tiếp cho BIAS1.
2. **Dialect prejudice, Nature 2024.** Phương pháp matched guise (cùng nội dung, khác phương ngữ) và kết quả "align che giấu bias" rất mạnh. Nền cho BIAS2 với phương ngữ tiếng Việt.
3. **To Compare, or Not to Compare, arXiv 2606.24596.** Khung chuẩn hóa dạng đánh giá riêng lẻ và so sánh; dùng làm giao thức đo cho BIAS1–BIAS4 để tránh kết luận phụ thuộc định dạng. Cần đọc toàn văn để biết code đã công bố chưa.

## Liên hệ với chủ đề khác
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): bias của judge; benchmark sinh mở (BiasFreeBench, Open-BBQ) cũng dùng LLM chấm, nên kế thừa bias của judge.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): văn hóa và đánh giá tiếng Việt; BIAS1, BIAS2 cần dữ liệu và người gán nhãn tiếng Việt.
- [preference-optimization](../../llm-alignment/preference-optimization/README.md): dialect prejudice và First-Person Fairness cho kết quả trái ngược về tác dụng của post-training lên bias.
- [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md): bias đa ngôn ngữ cùng gốc với "alignment chủ yếu bằng tiếng Anh".
- [agent-memory](../../llm-agents/agent-memory/README.md): DIB 2602.01558 cho thấy bias tích lũy qua memory dài hạn.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): bias trong chuỗi suy luận của reasoning model.
- [federated-learning](../federated-learning/README.md): fairness giữa các client ngôn ngữ khác nhau trong FL đa ngôn ngữ.
