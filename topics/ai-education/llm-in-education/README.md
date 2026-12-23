---
title: "Chủ đề: LLM trong giáo dục tin học và dạy kèm"
type: topic
topic: ai-education/llm-in-education
status: active
owner:
date: 2026-12-23
---

# LLM trong giáo dục tin học và dạy kèm

- **LLM tutor (trợ giảng/dạy kèm bằng LLM):** chatbot trả lời câu hỏi, gợi ý (hint) và giải thích lỗi cho người học. Trong giáo dục tin học thường có *guardrail* (rào chắn: prompt hoặc bộ lọc để không đưa lời giải trực tiếp), ví dụ CodeHelp, CodeAid.
- **Feedback tự động cho bài lập trình:** LLM đọc đề và bài nộp của sinh viên rồi viết nhận xét, chỉ chỗ sai (*fault localization*), gợi ý sửa. Khác với *autograder* truyền thống chỉ chạy test.
- **Tác động lên việc học:** câu hỏi then chốt là học sinh có học được hơn hay chỉ làm bài nhanh hơn. Bằng chứng mạnh nhất đến từ *RCT* (randomized controlled trial, thử nghiệm ngẫu nhiên có đối chứng) và bài kiểm tra **không** có AI sau khi bỏ công cụ.
- **Chấm điểm tự động:** *short answer scoring* (chấm câu trả lời ngắn) và *automated essay scoring*, đo bằng độ đồng thuận với người chấm (ví dụ QWK, quadratic weighted kappa).
- **Knowledge tracing (KT, truy vết kiến thức):** mô hình ước lượng người học đã nắm kỹ năng nào từ lịch sử làm bài, để dự đoán câu trả lời tiếp theo và chọn bài tập. LLM cho phép dùng cả nội dung câu hỏi và hội thoại.
- **Phát hiện bài làm do AI sinh:** detector văn bản và code, kèm rủi ro báo nhầm (false positive) với người viết không phải bản ngữ.

**Phạm vi:** chủ đề này xét LLM dùng trong dạy và học, ưu tiên giáo dục tin học, cộng với dữ liệu và đề thi giáo dục tiếng Việt. Kỹ thuật chung về LLM-as-a-judge thuộc [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md); ở đây chỉ xét chấm bài học sinh. Kỹ thuật watermark và detector tổng quát thuộc [llm-watermarking-detection](../../llm-security-privacy/llm-watermarking-detection/README.md); ở đây chỉ xét detector áp lên bài làm của người học và hệ quả công bằng. Benchmark năng lực chung của LLM tiếng Việt (VMLU, ViLLM-Eval) thuộc [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md); ở đây giữ các bộ dữ liệu xuất phát từ đề thi và cách chấm điểm của hệ thống giáo dục.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23: web search, arXiv API và trang arXiv abs (kiểm tra ID, tiêu đề, năm, comment), OpenAlex API (xác minh venue và DOI), trang ACL Anthology. Chỉ đọc abstract, chưa đọc toàn văn bài nào; với bài PNAS và Scientific Reports, nội dung lấy từ abstract qua kết quả tìm kiếm. Nguồn xác minh venue ghi ở [gaps.md](gaps.md).

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Tổng quan | [Computing Education in the Era of Generative AI, arXiv 2306.02608](https://arxiv.org/abs/2306.02608) (CACM 2024) | Bài quan điểm về cơ hội và thách thức của generative AI với giáo dục tin học |
| Tổng quan | [The Robots Are Here, arXiv 2310.00658](https://arxiv.org/abs/2310.00658) (ITiCSE Working Group Reports 2023) | Báo cáo nhóm làm việc ITiCSE về tác động của generative AI lên giáo dục tin học |
| Tổng quan | [LLMs in CS Education: A Systematic Literature Review, arXiv 2410.16349](https://arxiv.org/abs/2410.16349) (SIGCSE TS 2025) | Tổng quan có hệ thống, 5 câu hỏi nghiên cứu về hiệu quả, cá nhân hóa, hỗ trợ giảng viên, thách thức |
| Trả lời yêu cầu trợ giúp | [Responses of LLMs to Beginner Programmers' Help Requests, arXiv 2306.05715](https://arxiv.org/abs/2306.05715) (ICER 2023) | GPT-3.5 tìm ra ít nhất một lỗi thật trong 90% trường hợp, tìm đủ mọi lỗi 57%, báo lỗi sai khoảng 40%. Hay đưa lời giải dù được dặn không. Prompt không phải tiếng Anh chỉ kém hơn một chút |
| Trả lời yêu cầu trợ giúp | [GenAI for Programming Education: ChatGPT, GPT-4, Human Tutors, arXiv 2306.17156](https://arxiv.org/abs/2306.17156) (ICER 2023, bản đầy đủ của poster) | So GPT-3.5, GPT-4 với tutor người trên 5 bài Python và bài lỗi thật. GPT-4 vượt xa GPT-3.5 và gần tutor người ở nhiều kịch bản |
| Tutor có guardrail | [CodeHelp, arXiv 2308.06921](https://arxiv.org/abs/2308.06921) (Koli Calling 2023) | Công cụ trợ giúp lập trình không đưa lời giải trực tiếp. Triển khai 12 tuần, 52 sinh viên năm nhất; sinh viên đánh giá cao, nhất là gỡ lỗi |
| Tutor có guardrail | [Patterns of Student Help-Seeking, arXiv 2310.16984](https://arxiv.org/abs/2310.16984) (ACE 2024, Australasian Computing Education) | Hơn 2.500 truy vấn của 52 sinh viên trong 12 tuần. Đa số xin giúp ngay cho bài tập, ít hỏi khái niệm; sinh viên thường đưa rất ít thông tin |
| Tutor có guardrail | [CodeAid, arXiv 2401.11314](https://arxiv.org/abs/2401.11314) (CHI 2024) | Triển khai cho lớp 700 sinh viên trong 12 tuần, phân tích 8.000 lượt dùng. Rút ra 4 nguyên tắc thiết kế trợ lý AI giáo dục |
| Tác động lên việc học | [AI Code Generators for Novice Learners, arXiv 2302.07427](https://arxiv.org/abs/2302.07427) (CHI 2023) | Thí nghiệm có đối chứng, 69 người mới học 10–17 tuổi. Codex tăng tỷ lệ hoàn thành 1.15× và điểm 1.8× khi viết code, không giảm điểm bài sửa code thủ công |
| Tác động lên việc học | [CodeTutor, arXiv 2404.13414](https://arxiv.org/abs/2404.13414) (L@S 2024) | Nghiên cứu một học kỳ, 50 sinh viên, chia nhóm. Nhóm dùng CodeTutor có điểm cuối kỳ cao hơn có ý nghĩa thống kê; theo thời gian sinh viên ít đồng ý với gợi ý của công cụ hơn |
| Tác động lên việc học | [The Widening Gap, arXiv 2405.17739](https://arxiv.org/abs/2405.17739) (ICER 2024) | 21 buổi quan sát có eye tracking. Sinh viên khá dùng GenAI để tăng tốc; sinh viên yếu bị khó khăn metacognition nặng thêm và có "ảo giác năng lực" |
| Tác động lên việc học (RCT) | [Generative AI Without Guardrails Can Harm Learning, DOI 10.1073/pnas.2422633122](https://doi.org/10.1073/pnas.2422633122) (PNAS 2025) | Thử nghiệm thực địa với gần 1.000 học sinh toán THPT. Theo abstract qua kết quả tìm kiếm: nhóm dùng GPT Base bị điểm thấp hơn 17% so với nhóm không dùng sau khi bỏ công cụ; GPT Tutor có guardrail giảm phần lớn tác hại |
| Tác động lên việc học (RCT) | [AI Tutoring Outperforms In-Class Active Learning, DOI 10.1038/s41598-025-97652-6](https://doi.org/10.1038/s41598-025-97652-6) (Scientific Reports 2025) | RCT trong lớp vật lý nhập môn. Theo kết quả tìm kiếm: AI tutor theo nguyên tắc sư phạm cho học sinh học được nhiều hơn trong ít thời gian hơn; trung vị post-test 4.5 (N = 142) so với 3.5 (N = 174). Chỉ ở một trường, một môn |
| Tác động lên việc học (RCT) | [ChatGPT vs Human Tutor Algebra Hints, arXiv 2302.06871](https://arxiv.org/abs/2302.06871) (PLOS ONE 2024, tên bản tạp chí: "ChatGPT-generated help produces learning gains equivalent to human tutor-authored help") | Bản arXiv: 77 người, 70% hint của ChatGPT qua kiểm tra chất lượng; chỉ hint của người cho learning gain có ý nghĩa. Tên bản PLOS ONE nói tương đương; chưa đọc bản tạp chí, có thể kết quả đã khác |
| Tác động lên việc học (RCT) | [Tutor CoPilot, arXiv 2410.03017](https://arxiv.org/abs/2410.03017) (arXiv 2024, working paper, chưa thấy venue bình duyệt) | RCT có đăng ký trước, 900 tutor và 1.800 học sinh K-12. Học sinh của tutor có Tutor CoPilot nắm chủ đề nhiều hơn 4 điểm phần trăm; với tutor yếu là 9 điểm. Theo kết quả tìm kiếm, bản working paper 2025 ghi hơn 700 tutor và 1.000 học sinh |
| Tác động lên việc học (RCT) | [Personalized AI Tutors via LLM-Guided RL, arXiv 2608.16907](https://arxiv.org/abs/2608.16907) (arXiv 2026, chưa thấy venue) | Khóa Python 5 tháng ở 10 trường THPT Đài Bắc. Chọn bài tập thích ứng từ tín hiệu hội thoại với chatbot tăng điểm thi cuối kỳ không có trợ giúp 0.15 SD |
| Feedback bài lập trình | [Feedback-Generation for Programming Exercises With GPT-4, arXiv 2403.04449](https://arxiv.org/abs/2403.04449) (ITiCSE 2024) | GPT-4 Turbo viết feedback cho 55 bài nộp thật. Có cấu trúc và nhất quán hơn GPT-3.5, nhưng vẫn có feedback mâu thuẫn (nói bài đúng nhưng cần sửa lỗi) |
| Đánh giá tutor | [MathDial, arXiv 2305.14536](https://arxiv.org/abs/2305.14536) (EMNLP 2023 Findings) | 3k hội thoại dạy kèm toán: giáo viên thật với LLM đóng vai học sinh mắc lỗi. LLM giải toán tốt nhưng dạy kém vì feedback sai hoặc lộ lời giải sớm |
| Đánh giá tutor | [MRBench, arXiv 2412.09416](https://arxiv.org/abs/2412.09416) (NAACL 2025) | Taxonomy 8 chiều sư phạm, 192 hội thoại và 1.596 câu trả lời của 7 tutor LLM và người, có nhãn vàng |
| Đánh giá tutor | [BEA 2025 Shared Task Findings, arXiv 2507.10579](https://arxiv.org/abs/2507.10579) (BEA 2025) | Đánh giá tự động khả năng sư phạm của tutor AI, hơn 50 đội. Macro F1 tốt nhất 58.34 (đưa hướng dẫn) đến 71.81 (nhận ra lỗi) trên bài 3 lớp |
| Chấm điểm | [LLMs in Short Answer Scoring, ACL Anthology 2024.bea-1.25](https://aclanthology.org/2024.bea-1.25) (BEA 2024) | Zero-shot và few-shot chấm câu trả lời ngắn kém, nhất là khi cần suy luận hoặc kiến thức chuyên ngành. Tác giả kết luận hiện chưa có cơ sở dùng LLM để chấm câu trả lời ngắn |
| Knowledge tracing | [Knowledge Tracing in Tutor-Student Dialogues, arXiv 2409.16490](https://arxiv.org/abs/2409.16490) (LAK 2025) | LLM gán kỹ năng và đúng sai cho từng lượt hội thoại, rồi áp KT. Phương pháp LLMKT dự đoán độ đúng của học sinh tốt hơn các KT hiện có trên hai bộ hội thoại dạy kèm |
| Knowledge tracing | [Next Token Knowledge Tracing, arXiv 2511.02599](https://arxiv.org/abs/2511.02599) (arXiv 2025, chưa thấy venue) | Coi KT là dự đoán token tiếp theo với LLM pretrained, dùng cả nội dung câu hỏi. Tốt hơn KT neural và tổng quát tốt hơn với câu hỏi, người học mới (cold-start) |
| Phát hiện AI | [GPT Detectors Are Biased Against Non-Native English Writers, arXiv 2304.02819](https://arxiv.org/abs/2304.02819) (Patterns 2023) | Detector thường gắn nhầm bài của người viết không phải bản ngữ là AI sinh; prompt đơn giản vừa giảm thiên lệch vừa qua mặt detector. Khuyên không dùng trong đánh giá giáo dục |
| Phát hiện AI | [Droid, arXiv 2507.10583](https://arxiv.org/abs/2507.10583) (EMNLP 2025) | Hơn một triệu mẫu code, 7 ngôn ngữ, 43 mô hình, có code người–AI cùng viết và mẫu đối kháng. Detector hiện có không tổng quát ra miền và ngôn ngữ khác; dễ bị qua mặt bằng "nhân hóa" output |
| Tiếng Việt | [VNHSGE, arXiv 2305.12199](https://arxiv.org/abs/2305.12199) (arXiv 2023, chưa thấy venue) | Dữ liệu từ đề thi tốt nghiệp THPT, 9 môn, hơn 19.000 câu trắc nghiệm và 300 bài văn. ChatGPT và BingChat ngang học sinh ở văn, Anh, sử, địa, GDCD; còn kém ở toán và khoa học tự nhiên |
| Tiếng Việt | [Symbol Binding for Vietnamese General Education MCQ, arXiv 2310.12059](https://arxiv.org/abs/2310.12059) (SoICT 2023) | Bộ ViGEText_17to23 từ đề thi phổ thông 2017–2023; theo kết quả tìm kiếm, LLM làm kém với đề 2017 và 2018 |
| Tiếng Việt | [THPT-Ladder, arXiv 2608.18336](https://arxiv.org/abs/2608.18336) (arXiv 2026, chưa thấy venue) | 632 câu từ 21 đề chính thức, 11 môn, chấm đúng thang điểm lồi của kỳ thi 2025 (phần II: 0/0.10/0.25/0.50/1.00 theo số ý đúng). Thang chính thức trả ít hơn 0.020–0.159 điểm mỗi câu so với chấm theo tỷ lệ; độ đúng không dự đoán được mức hụt này |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Generative AI Without Guardrails Can Harm Learning (PNAS 2025).** Thiết kế thí nghiệm rõ (có điều kiện bỏ công cụ để đo việc học thật), là khuôn mẫu cho EDU1. Cần đọc toàn văn và bản đính chính (DOI 10.1073/pnas.2518204122, thấy qua OpenAlex, chưa mở).
2. **CodeHelp (Koli Calling 2023).** Công cụ tutor lập trình có guardrail, mô tả pipeline prompt chi tiết; dễ dựng lại bằng mô hình mở cho lớp tiếng Việt (EDU1, EDU4).
3. **GPT Detectors Are Biased Against Non-Native English Writers (Patterns 2023).** Khung đo false positive theo nhóm người viết, dùng trực tiếp cho EDU3.

## Liên hệ với chủ đề khác
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): chấm bài bằng LLM là một dạng LLM-as-a-judge; độ lệch và độ ổn định của judge ảnh hưởng EDU2.
- [llm-watermarking-detection](../../llm-security-privacy/llm-watermarking-detection/README.md): detector và watermark tổng quát; EDU3 là phần áp dụng lên bài làm của người học.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): VMLU, ViLLM-Eval và mô hình tiếng Việt dùng làm tutor hoặc grader.
- [llm-test-generation](../../ai4se/llm-test-generation/README.md): sinh test tự động giúp autograder và feedback lập trình.
- [ai-code-review](../../ai4se/ai-code-review/README.md): nhận xét code bằng AI ở môi trường công nghiệp, gần với feedback bài lập trình.
