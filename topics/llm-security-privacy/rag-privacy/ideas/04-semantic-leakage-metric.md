---
title: "Metric rò rỉ ngữ nghĩa cho RAG/MCP: phòng thủ paraphrase có thật sự an toàn?"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: seed
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G4]
tags: [evaluation, metric, llm-as-judge, paraphrase-defense]
target_venue: "Findings, workshop TrustNLP"
repo:
---

# Metric rò rỉ ngữ nghĩa

## Một câu
Thay các metric dựa trên bề mặt chữ (≥ 20 token trùng nguyên văn, ROUGE-L > 0.5) bằng metric đo rò rỉ ở mức **sự kiện và thuộc tính** (ai, bệnh gì, số điện thoại, quan hệ). Sau đó đánh giá lại các phòng thủ kiểu paraphrase (summarization, chuyển thành bộ ba quan hệ).

## Động lực
- Seed paper: abstractive summarization giảm khoảng 50% rò rỉ untargeted theo ROUGE, nhưng PII trong targeted Enron **tăng**. Vậy metric hiện tại có thể đánh giá quá cao hiệu quả của phòng thủ.
- DCMI và nhiều công trình khác cũng dùng paraphrase làm phòng thủ.

## Thiết kế
- **Đơn vị rò rỉ:** bộ ba (chủ thể, thuộc tính, giá trị), trích từ tài liệu nguồn bằng NER và LLM. Output bị coi là rò một bộ ba nếu suy ra được bộ ba đó. Có thể thêm biến thể "attribute inference": kẻ tấn công đoán được thuộc tính nhạy cảm.
- **Kiểm định metric:** gán nhãn tay khoảng 300 cặp (output, tài liệu), đo độ tương quan và hệ số Cohen's κ giữa LLM-judge và người gán.
- **Ứng dụng:** chạy lại các phòng thủ của seed paper (rerank, Sum, Sum.Para, threshold) và DP-RAG, so xếp hạng theo ROUGE với xếp hạng theo metric mới.

## Bước tiếp theo
- [ ] Tra xem SoK 2601.03979 và LeakDojo đã đề xuất metric ngữ nghĩa nào chưa.
