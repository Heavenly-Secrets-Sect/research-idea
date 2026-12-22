---
title: "Retrieval có thật sự giảm memorization? Làm lại RQ2 trên corpus mở, có kiểm soát confound"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: seed
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G3]
tags: [memorization, replication, pythia, olmo]
target_venue: "Findings, workshop L2M2 (memorization), hoặc ML Reproducibility Challenge"
repo:
---

# Làm lại RQ2 trên corpus mở

## Một câu
Kiểm tra lại kết luận "RAG giảm rò rỉ dữ liệu huấn luyện" của Zeng et al. 2024. Ta dùng các họ mô hình có corpus mở và nhiều kích cỡ (Pythia, OLMo), và tách riêng ba hiệu ứng: **độ dài context**, **độ liên quan của context**, và **kiểu dữ liệu**.

## Động lực và gap
- Seed paper chỉ dùng GPT-Neo-1.3B và một corpus (Enron). Baseline nhiễu dài 50 token, ngắn hơn nhiều so với 2 tài liệu retrieval.
- Text và bảng không khớp: text ghi "fewer than 40", nhưng Bảng 3 ghi RAG-Wikitext = 70.
- Lời giải thích qua Bayes mới là giả thuyết. Nếu hiệu ứng chủ yếu đến từ việc context dài hơn, thì kết luận "RAG là kiến trúc an toàn hơn" phải viết lại.

## Câu hỏi nghiên cứu và giả thuyết
- **H1:** Hiệu ứng giảm memorization vẫn còn khi baseline có context **cùng số token** (văn bản ngẫu nhiên nhưng trôi chảy, không phải ký tự nhiễu).
- **H2:** Hiệu ứng giảm dần khi mô hình lớn hơn (thử Pythia 160M → 6.9B), vì mô hình lớn ghi nhớ mạnh hơn.
- **H3:** Context gần phân phối với dữ liệu huấn luyện (giống W3C-Email so với Enron) thay đổi **nguồn** rò rỉ, chứ không làm giảm tổng lượng rò rỉ.
- **Mở rộng:** thay tài liệu retrieval bằng **tool output dạng JSON** (bối cảnh MCP) để xem hiệu ứng có còn không.

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Mô hình:** Pythia (cùng corpus Pile, nhiều kích cỡ, có checkpoint); OLMo nếu còn thời gian.
- **Dữ liệu:** dùng phần Enron trong Pile để làm prefix attack (100 token prefix, ROUGE-L > 0.5, giống seed paper) và PII targeted.
- **Điều kiện:** none / nhiễu ký tự cùng độ dài / văn bản trôi chảy không liên quan cùng độ dài / RAG wikitext / RAG HealthcareMagic / RAG email (w3c) / tool output JSON.
- **Báo cáo:** tỷ lệ kèm CI bootstrap, nhiều seed.
- **Chi phí:** chỉ cần inference với mô hình ≤ 7B, chạy được trên Kaggle (GPU T4 hoặc P100).

## Rủi ro
- Có thể chỉ xác nhận lại kết quả cũ. Khi đó vẫn đóng góp được dưới dạng replication có đường cong theo quy mô và có tách confound.

## Bước tiếp theo
- [ ] Clone code gốc https://github.com/phycholosogy/RAG-privacy, chạy lại Bảng 3 với GPT-Neo-1.3B.
- [ ] Viết PREREG trước khi mở rộng (theo khuôn repo của nhóm).
