---
title: Gap của độ tin cậy LLM-as-a-judge
type: gap-analysis
topic: llm-evaluation/llm-as-judge
status: draft
owner:
date: 2026-12-22
seed_papers: []
---

# Gap: độ tin cậy của LLM-as-a-judge

**Phạm vi đã tra (2026-12-22):** 5 lần web search (survey và bias, độ tin cậy và inconsistency 2026, preference leakage, judge đa ngôn ngữ và ngôn ngữ ít tài nguyên, benchmark contamination), cộng 2 lần tra liên quan ở chủ đề vietnamese-llm (VMLU, benchmark văn hóa). Mở trang arXiv abs của phần lớn bài trong README. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Judge có position, verbosity, self-preference bias không? | Đã lấp (tiếng Anh) | 2306.05685, 2410.21819, 2410.02736 |
| Hiệu chỉnh bias độ dài sau khi chấm | Đã lấp | Length-Controlled AlpacaEval 2404.04475 |
| Judge có chấm đúng theo độ đúng khách quan không? | Đã lấp | JudgeBench 2410.12784 |
| Judge thiên vị mô hình học từ dữ liệu của nó (preference leakage) | Đã lấp (tiếng Anh) | 2502.01534 |
| Huấn luyện judge có suy luận bằng RL | Đã có | J1 2505.10320 |
| Judge làm reward bị lừa bằng token bề mặt | Đã có, kèm cách phòng | 2507.08794 |
| Độ nhất quán của judge qua nhiều ngôn ngữ | Lấp một phần | 2505.12201 (25 ngôn ngữ), 2605.28710 (Anh, Tây Ban Nha, Basque), 2607.02235 (khảo sát) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **JG1** | **Meta-evaluation judge tiếng Việt có nhãn người.** Đo độ đồng thuận với người và position, verbosity, self-preference bias của judge mở (7–32B) và judge đóng khi chấm câu trả lời tiếng Việt, theo từng loại tác vụ | VMLU (ACL 2025) chỉ gợi ý LLM mở làm judge rẻ cho tiếng Việt. VIVID (LREC 2026) báo Cohen's kappa 0.792 giữa judge và người, nhưng chỉ trên một tác vụ thành ngữ. 2607.02235 cho thấy rất ít bài về judge đa ngôn ngữ. Chưa thấy meta-evaluation bias riêng cho tiếng Việt trong các nguồn đã tra (search 2026-12-22: "multilingual LLM-as-a-judge low-resource", "VMLU", "Vietnamese cultural benchmark") | chưa viết |
| **JG2** | **Suy nghĩ dài hơn có làm judge ít bias hơn không.** Đo position và verbosity bias theo ngân sách thinking (tắt, ngắn, dài) trên cùng một reasoning model mở | J1 nói huấn luyện suy luận giảm position bias. MCJudgeBench nói suy luận tăng độ đúng nhưng không tăng đều độ ổn định. Chưa thấy đường cong bias theo độ dài suy nghĩ trong các nguồn đã tra (2026-12-22) | chưa viết |
| **JG3** | **Preference leakage trong hệ mô hình tiếng Việt.** Nhiều mô hình tiếng Việt học từ dữ liệu tổng hợp do mô hình lớn sinh (ví dụ VinaLLaMA-7B-chat dùng 1 triệu mẫu tổng hợp theo abstract arXiv 2312.11011), rồi được chấm bằng judge cùng họ. Kiểm tra bảng xếp hạng có bị lệch không | 2502.01534 làm trên benchmark tiếng Anh. Chưa thấy kiểm tra cho benchmark tiếng Việt trong các nguồn đã tra (2026-12-22) | chưa viết |
| **JG4** | **Master key ở judge nhỏ và ngoài tiếng Anh.** Verifier mở 7–8B dùng trong RLVR có dễ bị token bề mặt lừa hơn khi đáp án và câu trả lời bằng tiếng Việt không | 2507.08794 thử trên nhiều mô hình nhưng từ abstract không thấy khía cạnh ngôn ngữ. Dựa trên search 2026-12-22 | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| JG1 Judge tiếng Việt có nhãn người | Cao | Thấp–trung bình: inference là chính, chi phí nằm ở gán nhãn người (vài trăm cặp) | **Hướng chính**. Dữ liệu nhãn dùng lại được cho vietnamese-llm và hallucination-detection |
| JG2 Bias theo ngân sách thinking | Trung bình–cao | Thấp: chỉ inference trên một mô hình mở 7–32B | **Làm trước**, dùng lại JudgeBench và MT-Bench |
| JG3 Preference leakage tiếng Việt | Trung bình–cao | Trung bình: cần fine-tune vài học trò nhỏ, hoặc dùng mô hình công khai có nguồn dữ liệu rõ | Phụ thuộc việc biết được nguồn dữ liệu của mô hình |
| JG4 Master key ngoài tiếng Anh | Trung bình | Thấp | Gộp được vào RL1 của reasoning-rl-verifiable-rewards |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Nguồn và truy vấn (2026-12-23).** OpenReview API `/notes/search`, 25 kết quả đầu mỗi truy vấn, đọc tiêu đề rồi abstract của bài liên quan:
- ICLR 2027 (venueid `ICLR.cc/2027/Conference/Submission`): (1) "LLM-as-a-judge bias"; (2) "multilingual LLM judge"; (3) "position bias judge"; (4) "self-preference bias"; (5) "preference leakage"; (6) "judge reasoning thinking budget"; (7) "reward model hacking master key"; (8) "generative verifier robustness"; (9) "judge consistency reliability"; (10) "low-resource language evaluation judge"; (11) "Vietnamese".
- ARR 2026 tháng 10 và tháng 8 (chỉ bài công khai): (12) "LLM-as-a-judge"; (13) "multilingual judge"; (14) "Vietnamese".
- arXiv API (2026-10-01 đến 2026-12-23): (15) `abs:"LLM-as-a-judge" AND abs:multilingual`; (16) `abs:"LLM-as-a-judge" AND abs:bias AND abs:reasoning`.

Chỉ đọc abstract, chưa đọc toàn văn. Truy vấn (5) trả về chủ yếu bài về rò rỉ dữ liệu riêng tư, không có bài nào về preference leakage giữa mô hình sinh dữ liệu và judge. Truy vấn (6) không ra bài đo bias theo ngân sách thinking.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| JG1 Meta-evaluation judge tiếng Việt có nhãn người | **Bị đe dọa một phần** | Primeape ([Lasw9hSmih](https://openreview.net/forum?id=Lasw9hSmih)), Portuguese judges ([gruZyrUoaX](https://openreview.net/forum?id=gruZyrUoaX)), Arabic judges ([CiBWHEuWce](https://openreview.net/forum?id=CiBWHEuWce)), đều ARR Oct; [83K2F8yI0U](https://openreview.net/forum?id=83K2F8yI0U) (ARR Aug, tiếng Ả Rập) | Khung "meta-evaluation đa ngôn ngữ có nhãn người theo tiêu chí" đã có người làm (Primeape, 7 ngôn ngữ, không có tiếng Việt theo danh sách trong abstract). Đóng góp của JG1 thu hẹp thành: dữ liệu tiếng Việt, cộng phần đo bias (vị trí, độ dài, self-preference) mà Primeape không nêu trong abstract. Nên dùng thiết kế nhãn kèm lý do của Primeape để so sánh được |
| JG2 Bias theo ngân sách thinking | **Vẫn mở** | Judge Lottery ([ao9wOFygwn](https://openreview.net/forum?id=ao9wOFygwn)); [3B9PCaEre3](https://openreview.net/forum?id=3B9PCaEre3) | Không thấy bài đo position hay verbosity bias theo độ dài suy nghĩ. ao9wOFygwn tách nhiễu decoding khỏi position bias và cho thấy thống kê gộp dễ đọc sai; JG2 cần tách hai nguồn này ở từng mức ngân sách thinking. Lưu ý: ao9wOFygwn chỉ dùng judge 1.5–7B và 30 ví dụ mỗi bộ |
| JG3 Preference leakage trong hệ mô hình tiếng Việt | **Vẫn mở** | Không thấy bài liên quan | Truy vấn (5) không ra bài về preference leakage. XhOtVNihIJ (self-preference có kiểm soát) cho một giao thức kiểm soát chặt hơn có thể mượn: cố định cặp câu giống nhau để tách quen thuộc khỏi chất lượng |
| JG4 Master key ở judge nhỏ và ngoài tiếng Anh | **Vẫn mở** | [zEYuYszpie](https://openreview.net/forum?id=zEYuYszpie); [7thCbscUfa](https://openreview.net/forum?id=7thCbscUfa) | Hai bài về verifier bị khai thác (token đánh dấu, verifier chỉ kiểm tính đúng ngoại diên), đều trên tác vụ tiếng Anh theo abstract. Không có khía cạnh ngôn ngữ. zEYuYszpie gợi một chỉ số đáng thêm vào JG4: "độ nhạy bị hack" còn lại sau khi sửa |

**Kết quả arXiv (2026-12-23).** Tìm kiếm arXiv có lọc `submittedDate` bị lỗi 429 liên tục, nên chạy lại cùng truy vấn không lọc ngày, sắp theo ngày nộp giảm dần (40 kết quả), rồi tự lọc bài nộp từ 2026-10-01. Liên quan nhất: [arXiv 2610.31172](https://arxiv.org/abs/2610.31172) "Prompting Strategy Effects Depend on the Judge: A Multilingual Study of LLM-as-a-Judge Robustness" (arXiv 2026-10, chưa thấy venue): 9 chiến lược prompt, 4 judge mở, 27 ngôn ngữ, 4 tác vụ, hơn 1 triệu điểm, có đối chiếu nhãn người; hiệu ứng chiến lược prompt không chuyển giữa judge, đảo chiều giữa judge, và kém ổn định hơn ở ngôn ngữ ít tài nguyên. Bài này **phủ một phần JG5** bên dưới (xem ghi chú ở đó) và thêm vào nhóm đe dọa JG1. Abstract không liệt kê 27 ngôn ngữ. Cũng liên quan: [arXiv 2610.05094](https://arxiv.org/abs/2610.05094) (so sánh thiết kế prompt và thang điểm của judge, chưa đọc kỹ).

### Gap mới gợi ra từ bài đang review

| Mã | Gap | Vì sao còn mở | Nguồn |
|---|---|---|---|
| **JG5** | **Độ nhạy prompt và định dạng của judge khi rubric viết bằng tiếng Việt.** Cùng câu trả lời tiếng Việt, chấm bằng prompt judge tiếng Anh và tiếng Việt, mỗi loại vài bản viết lại giữ nghĩa, hai định dạng đầu ra (thang điểm và nhị phân). Đo tỷ lệ điểm hợp lệ, độ đảo thứ hạng và độ lệch điểm. Với judge mở có thể dùng edge attribution patching như 3E4qWaN7Te để xem sai lệch nằm ở phần "phán quyết" hay phần "định dạng" | Prompt Lottery và Judge Circuits chỉ xét tiếng Anh theo abstract. Bài tiếng Bồ Đào Nha (gruZyrUoaX) cho thấy tỷ lệ điểm hợp lệ và mức điểm đổi mạnh khi đổi ngôn ngữ, nhưng tự nhận không tách được hiệu ứng ngôn ngữ của judge khỏi pipeline. Chưa thấy bài cho tiếng Việt trong các truy vấn (2), (9), (11), (13), (14) ngày 2026-12-23. **Lưu ý sau truy vấn (15):** arXiv 2610.31172 đã đo độ nhạy chiến lược prompt trên 27 ngôn ngữ, nên phần "prompt" của JG5 đã bị đe dọa một phần; phần còn lại là ngôn ngữ của chính prompt judge (Anh hay Việt), định dạng đầu ra, và phân tích cơ chế kiểu 3E4qWaN7Te | [uw71cfC1LU](https://openreview.net/forum?id=uw71cfC1LU), [3E4qWaN7Te](https://openreview.net/forum?id=3E4qWaN7Te) (ICLR 2027 submission); [gruZyrUoaX](https://openreview.net/forum?id=gruZyrUoaX) (ARR Oct 2026 submission); tất cả chưa qua bình duyệt |

Chưa có idea trong `ideas/` nên không có idea nào bị ảnh hưởng.
