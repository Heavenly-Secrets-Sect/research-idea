---
title: Gap của LLM trong giáo dục tin học và dạy kèm
type: gap-analysis
topic: ai-education/llm-in-education
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: LLM trong giáo dục tin học và dạy kèm

**Phạm vi đã tra (2026-12-23):** 11 lần web search: (1) "\"Generative AI without guardrails can harm learning\" Bastani PNAS 2025", (2) "Kestin \"AI tutoring outperforms in-class active learning\" Scientific Reports 2025 RCT physics", (3) "large language models knowledge tracing 2024 2025 EDM OR AIED OR KDD OR LAK paper arXiv", (4) "LLM automated short answer scoring BEA workshop 2024 2025 GPT-4 rubric grading evaluation", (5) "Vietnamese education dataset LLM benchmark exam tutoring automated essay scoring Vietnamese students 2024 2025 2026 arXiv" (chế độ extended), (6) "detecting AI-generated code student programming assignments detector evaluation SIGCSE ITiCSE 2024 2025", (7) "Tutor CoPilot randomized controlled trial published venue 2025 Wang Demszky", (8) "CodeHelp Liffiton Koli Calling 2023; \"The Robots are Here\" ITiCSE working group reports 2023 Prather" (không ra kết quả, xác minh lại bằng OpenAlex), (9) "LLM tutor programming course randomized controlled trial learning outcomes 2025 2026 SIGCSE ICER ITiCSE arXiv" (chế độ extended), (10) "\"Feedback-Generation for Programming Exercises With GPT-4\" ITiCSE 2024", (11) "Vietnamese students programming LLM feedback OR automated grading Vietnamese short answer essay scoring LLM 2025 2026". Thêm 11 truy vấn tiêu đề trên OpenAlex API và 5 truy vấn tiêu đề trên arXiv API; mở trang ACL Anthology 2024.bea-1.25.

Kiểm tra ID, tiêu đề, năm, comment của mọi bài arXiv trong README qua arXiv API hoặc trang abs. **Nguồn xác minh venue:** comment arXiv cho CHI 2023, CHI 2024, ICER 2023 (Hellas; Phung là bản đầy đủ của poster ICER'23), ICER 2024, L@S 2024, CACM, EMNLP 2023 Findings, NAACL 2025, BEA 2025, LAK 2025, SIGCSE TS 2025, SoICT 2023; OpenAlex (source và DOI) cho Koli Calling 2023 (CodeHelp), ITiCSE 2023 Working Group (Robots), ACE 2024 (help-seeking), PNAS 2025, PLOS ONE 2024, Patterns 2023, EMNLP 2025 (Droid), SIGCSE 2025, LAK 2025; trang ACL Anthology cho BEA 2024; kết quả tìm kiếm (PMC, trang Harvard) cho Scientific Reports 2025; kết quả tìm kiếm có DOI ACM cho ITiCSE 2024 (Azaiz). Chỉ đọc abstract, chưa đọc toàn văn.

**Chỉ thấy trong kết quả tìm kiếm hoặc OpenAlex, chưa mở, không đưa vào bảng chính:** working paper "The Effects of Course-Integrated AI Tutoring on Student Performance and Engagement: A Randomized University Trial" (EdWorkingPaper ai26-1598; snippet ghi 2.379 sinh viên, điểm cuối khóa thấp hơn 0.27–0.37 SD, không riêng tin học); bài GPT-4 virtual tutor trong lớp lập trình blended (DOI 10.1145/3785987.3786027, snippet ghi normalized gain 0.58 so với 0.45, chưa rõ venue); nghiên cứu CS1 có tutor guardrail ở Kazakhstan (2026, 84 sinh viên); bài tạp chí ĐH Thái Nguyên về chấm bài lập trình tự động bằng LLM (vjol.info.vn, ghi ngày 2026-06-30); "Different Time, Different Language: Revisiting the Bias Against Non-Native Speakers" (EACL 2026 SRW, theo OpenAlex); "Interpretable Difficulty-Aware Knowledge Tracing in Tutor-Student Dialogues" (BEA 2026, theo OpenAlex); SINKT (CIKM 2024, theo OpenAlex); LLM-KT arXiv 2502.02945 (tiêu đề arXiv khác tiêu đề bài Findings ACL 2026 cùng tên LLM-KT, chưa rõ có phải một bài); Pan et al. 2401.03676 và 2311.16292 (detector code AI); StepGrade 2503.20851; ViLLM-Eval 2404.11086; NEU-ESC 2506.23524. **Đã kiểm tra ID, không đưa vào bảng:** M3Exam 2306.05179 (NeurIPS 2023 D&B, có tiếng Việt), LearnLM 2412.16429, VNHSGE English 2307.02288. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| LLM có trả lời được yêu cầu trợ giúp lập trình không | Đã lấp (tiếng Anh, một phần tiếng Phần Lan) | Hellas 2306.05715, Phung 2306.17156 |
| Tutor lập trình có guardrail triển khai trong lớp | Đã lấp (Bắc Mỹ, châu Âu) | CodeHelp 2308.06921, 2310.16984, CodeAid 2401.11314 |
| Tác động lên việc học, đo sau khi bỏ công cụ | Đã có, kết quả trái chiều | PNAS 2025 (có hại nếu không guardrail), Scientific Reports 2025 (có lợi), Kazemitabaar 2302.07427, CodeTutor 2404.13414, Widening Gap 2405.17739, Taipei 2608.16907 |
| Hỗ trợ tutor người bằng LLM | Đã có | Tutor CoPilot 2410.03017 |
| Feedback tự động cho bài lập trình | Đã có | Azaiz 2403.04449 |
| Benchmark năng lực sư phạm của tutor | Đã lấp (toán, tiếng Anh) | MathDial 2305.14536, MRBench 2412.09416, BEA 2025 shared task 2507.10579 |
| LLM chấm câu trả lời ngắn | Đã có, kết quả âm | BEA 2024 (Chamieh và cộng sự) |
| Knowledge tracing với LLM | Đã có | LLMKT 2409.16490 (hội thoại toán), NTKT 2511.02599 |
| Thiên lệch của detector với người viết không phải bản ngữ | Đã có (văn bản tiếng Anh) | Liang 2304.02819 |
| Detector code AI tổng quát | Đã có | Droid 2507.10583 |
| Đề thi tiếng Việt làm benchmark cho LLM | Đã lấp (đánh giá mô hình) | VNHSGE 2305.12199, ViGEText 2310.12059, THPT-Ladder 2608.18336, M3Exam 2306.05179 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **EDU1** | **Thử nghiệm có đối chứng một tutor lập trình có guardrail trong lớp CS1 dạy bằng tiếng Việt, đo bằng bài kiểm tra không có AI.** Dựng lại kiểu CodeHelp bằng mô hình mở hoặc API, chia ngẫu nhiên theo lớp hoặc theo sinh viên: không AI, AI không guardrail, AI có guardrail; post-test không có công cụ như PNAS 2025 | Bằng chứng hiện có trái chiều (PNAS 2025 có hại khi không guardrail, Scientific Reports 2025 có lợi, working paper ai26-1598 theo snippet là âm) và đều ở bối cảnh khác. Hellas 2306.05715 chỉ đo chất lượng câu trả lời với prompt tiếng Phần Lan, không đo việc học. Chưa thấy nghiên cứu tác động học tập của tutor LLM trong lớp lập trình tiếng Việt trong các nguồn đã tra (2026-12-23, truy vấn (5), (9), (11)) | chưa viết |
| **EDU2** | **Bộ dữ liệu và đánh giá LLM chấm câu trả lời ngắn tiếng Việt theo rubric chính thức có điểm từng phần.** Thu câu trả lời ngắn (giải thích code, câu hỏi lý thuyết) của sinh viên có đồng ý, chấm đôi bởi giảng viên, so LLM mở 7–8B zero/few-shot với mô hình fine-tune nhỏ (PhoBERT hoặc tương đương). Đo cả QWK lẫn sai lệch ở mức điểm từng phần | BEA 2024 kết luận chưa có cơ sở dùng LLM chấm câu trả lời ngắn (dữ liệu tiếng Anh và Đức). THPT-Ladder cho thấy thang điểm không tỷ lệ làm lệch đánh giá, nhưng chấm câu trả lời của mô hình, không phải chấm bài học sinh. Chưa thấy bộ chấm câu trả lời ngắn tiếng Việt trong các nguồn đã tra (2026-12-23, truy vấn (5), (11)). Cần đọc bài tạp chí ĐH Thái Nguyên (chấm bài lập trình bằng LLM) trước khi kết luận | chưa viết |
| **EDU3** | **Tỷ lệ báo nhầm của detector AI trên bài làm của sinh viên Việt Nam.** Dùng bài nộp trước tháng 11/2022 (trước ChatGPT, nên gần như chắc là người viết): bài luận tiếng Anh và code. Đo false positive của các detector văn bản và code công khai (kể cả DroidDetect), so với bài của người bản ngữ cùng thể loại | Liang 2304.02819 cho thấy thiên lệch với người viết không phải bản ngữ nhưng chỉ ở văn bản tiếng Anh, không riêng người Việt và không xét code. Droid cho thấy detector code không tổng quát sang miền khác, nhưng không đo trên bài sinh viên. Bài EACL 2026 SRW xem lại thiên lệch này (chưa mở). Chưa thấy đo trên bài sinh viên Việt Nam trong các nguồn đã tra (2026-12-23, truy vấn (6), OpenAlex) | chưa viết |
| **EDU4** | **Phát hiện việc dựa dẫm (over-reliance) từ log hội thoại tutor lập trình để dự đoán điểm khi không có AI.** Gán nhãn lượt hội thoại (xin lời giải, xin gợi ý, hỏi khái niệm) bằng LLM kiểu LLMKT, rồi dùng làm đặc trưng KT để dự đoán post-test | PNAS 2025 nêu cơ chế "dùng AI như nạng" nhưng ở mức nhóm. LLMKT làm KT từ hội thoại toán; Taipei 2608.16907 dùng tín hiệu hội thoại để chọn bài tập, không dự đoán dựa dẫm. 2310.16984 phân loại truy vấn thủ công, không nối với kết quả học. Chưa thấy KT trên hội thoại tutor lập trình nhắm vào dựa dẫm trong các nguồn đã tra (2026-12-23, truy vấn (3), (9)). Cần đọc bài BEA 2026 về KT trong hội thoại | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| EDU1 RCT tutor CS1 tiếng Việt | Cao (về bối cảnh) | GPU thấp (API hoặc mô hình 7–8B). Chi phí tổ chức cao: cần phê duyệt đạo đức, đồng ý của sinh viên, phối hợp giảng viên, một học kỳ | **Hướng chính**, venue hợp: SIGCSE, ITiCSE, ICER, L@S. Thu log hội thoại cho EDU4 cùng lúc |
| EDU2 Chấm câu trả lời ngắn tiếng Việt | Trung bình–cao | Thấp: gán nhãn vài nghìn câu trả lời, inference và fine-tune mô hình nhỏ trên 1 GPU | **Làm trước**, ra kết quả trong vài tháng; venue BEA hoặc AIED |
| EDU3 Detector báo nhầm với sinh viên Việt | Trung bình | Thấp: chỉ inference trên bài cũ. Cần xử lý quyền dùng dữ liệu bài nộp | Thí nghiệm nhanh, kết quả có ích cho chính sách trường. Đọc bài EACL 2026 SRW trước |
| EDU4 Phát hiện dựa dẫm từ hội thoại | Trung bình | Thấp nếu đã có log từ EDU1 | Làm sau EDU1; phụ thuộc dữ liệu |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, ba venue `ICLR.cc/2027/Conference/Submission`, `aclweb.org/ACL/ARR/2026/October/Submission`, `aclweb.org/ACL/ARR/2026/August/Submission` (chỉ bài API trả về công khai), 25 kết quả đầu mỗi truy vấn mỗi venue; arXiv API với `submittedDate` 2026-09-01 → 2026-12-23, có đọc comment. Chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (OpenReview, cả ba venue):
1. `tutoring`
2. `education students`
3. `automated short answer grading`
4. `knowledge tracing`
5. `programming education`
6. `AI-generated text detection non-native`
7. `simulated student`
8. `code tutor`
9. `Vietnamese` (chạy cho vietnamese-llm; ra một bài sinh đề trắc nghiệm toán lớp 12 tiếng Việt, [jb3lOhEu3b](https://openreview.net/forum?id=jb3lOhEu3b), ARR Aug 2026, chưa đánh giá kỹ)

Truy vấn arXiv:
10. `abs:tutor AND abs:LLM AND abs:students`
11. `abs:"short answer" AND abs:grading`
12. `abs:"AI-generated" AND abs:detector AND abs:students`
13. `abs:"knowledge tracing" AND abs:LLM` (lỗi 429 sau nhiều lần thử lại, chưa có kết quả)

Ngoài diện đang review: [2612.17477](https://arxiv.org/abs/2612.17477) ("When High Accuracy Misleads", comment ghi "Accepted in NeurIPS") đo false positive của detector trên 44,861 bài học sinh, tỷ lệ báo nhầm tăng từ 0.92% (lớp 1) lên 5.18% (lớp 6); liên quan trực tiếp EDU3 nhưng đã có venue nên không đưa vào bảng README.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **EDU1** Thử nghiệm có đối chứng tutor lập trình có guardrail trong CS1 tiếng Việt, đo bằng bài kiểm tra không AI | **Vẫn mở** | [StudentBench](https://openreview.net/forum?id=K0vjGy1BoS); [Assistance Dilemma](https://openreview.net/forum?id=hm7W3n4jGZ); [MUSE 2610.36367](https://arxiv.org/abs/2610.36367) | StudentBench thêm một bằng chứng dương quy mô lớn nhưng ở GRE, người tham gia trực tuyến, không phải lớp lập trình và không có điều kiện guardrail. Assistance Dilemma đưa ý "post-test che lời tutor" vào reward RL, cùng tinh thần với thiết kế post-test không AI của EDU1. MUSE (mô phỏng, lập trình) cho thấy tutor hay áp lời giải của mình, là một chỉ số quy trình nên ghi trong log EDU1. Chưa thấy RCT nào trong lớp lập trình tiếng Việt |
| **EDU2** Dataset và đánh giá LLM chấm câu trả lời ngắn tiếng Việt theo rubric có điểm từng phần | **Vẫn mở** (có công cụ mới) | [RITE](https://openreview.net/forum?id=zLrqJ7xbMS); [ReMarkBench](https://openreview.net/forum?id=sXAswPbHc9); [Judged in Company 2610.40241](https://arxiv.org/abs/2610.40241) | Không thấy dataset chấm câu trả lời ngắn tiếng Việt. RITE cho chỉ số rubric drift (CFR) không cần nhãn, nên đo trong EDU2 cùng QWK. Judged in Company cảnh báo: chấm theo lô làm đổi 11–22% quyết định ở mô hình 4–9B, đúng cỡ mô hình EDU2 định dùng, nên phải chấm từng mục hoặc báo độ lệch theo lô. ReMarkBench là tiền lệ cho chấm có lý do trích bài làm |
| **EDU3** Tỷ lệ báo nhầm của detector AI trên bài sinh viên Việt Nam (luận tiếng Anh và code, bài trước 11/2022) | **Bị đe dọa một phần** (phần văn bản) | [PISA 2025 detection](https://openreview.net/forum?id=7iB4txRw3r); [2612.17477](https://arxiv.org/abs/2612.17477) (đã accepted) | Bài PISA đo detector trên bài luận tiếng Anh của học sinh không bản ngữ (Đức) với nhãn nguồn gốc thật, và thấy detector không phụ thuộc lỗi chính tả, tức phần nào trái với giả thuyết thiên lệch người viết không bản ngữ; nhưng bài này đo nhận diện, không tập trung vào false positive trên bài chắc chắn do người viết, và không có người Việt. 2612.17477 đo false positive theo trình độ, không theo nhóm ngôn ngữ. Phần **code của sinh viên** và **sinh viên Việt Nam** vẫn mở |
| **EDU4** Phát hiện dựa dẫm từ log hội thoại tutor lập trình để dự đoán điểm khi không có AI | **Bị đe dọa một phần** | [Next-Intention Prediction corpus](https://openreview.net/forum?id=OJmuQPVpCo); [LLMs Represent Latent Student Mastery](https://openreview.net/forum?id=BEtdofWXDq) | Corpus 8,166 tương tác thật đã gán nhãn ý định học của học sinh, gần với bước gán nhãn lượt hội thoại của EDU4; nhưng bài toán là dự đoán ý định kế tiếp, không nối với kết quả kiểm tra không có AI, và abstract không nói có phải hội thoại lập trình. Bài mastery cho thấy LLM fine-tune trên câu trả lời học sinh mã hóa được mức thành thạo, một cách khác để làm phần KT. Phần nối nhãn dựa dẫm với post-test vẫn chưa thấy |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **EDU5** | **Học sinh mô phỏng có xếp hạng tutor giống học sinh thật không.** Trong thử nghiệm EDU1, chạy song song các cấu hình tutor trên học sinh mô phỏng (LLM nhập vai, KT fitted, StudentSim nếu có code) và so thứ hạng với kết quả post-test của sinh viên thật | [yNT768JVku](https://openreview.net/forum?id=yNT768JVku) (scorer tự thiên vị, truy vấn 1, 7); [stiCNDXE9C](https://openreview.net/forum?id=stiCNDXE9C) (kết quả ước lượng khác kết quả đo độc lập, truy vấn 1, 8); [4xD7zNm38e](https://openreview.net/forum?id=4xD7zNm38e) (truy vấn 7), tra 2026-12-23 | Gần như miễn phí nếu EDU1 chạy: chỉ thêm inference. Các bài trên chỉ so học sinh mô phỏng với nhau hoặc với nhãn đo độc lập, chưa thấy bài so với kết quả học của sinh viên thật trong lớp |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
