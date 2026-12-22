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
