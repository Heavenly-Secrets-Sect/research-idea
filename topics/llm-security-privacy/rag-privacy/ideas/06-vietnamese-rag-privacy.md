---
title: "RAG privacy cho tiếng Việt: kho nguồn tiếng Việt, PII đặc thù và query chéo ngôn ngữ"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: seed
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
Làm lại các tấn công RQ1 của Zeng et al. 2024 trên **kho nguồn tiếng Việt** (hội thoại y tế, văn bản hành chính và pháp lý). Ta dùng PII đặc thù của Việt Nam (số CCCD, số điện thoại, địa chỉ phường, xã) và query bằng tiếng Việt, tiếng Anh, và trộn mã (code-switching), với nhiều embedding đa ngôn ngữ.

## Động lực và gap
- Li, Fan, Zhuang (MeLLM 2026) audit RAG đa ngôn ngữ nhưng **kho nguồn là tiếng Anh**. Kết quả cho thấy query chéo ngôn ngữ có thể *khó* tấn công hơn khi chỉ có lọc ở đầu ra.
- Chưa thấy công trình riêng cho kho nguồn tiếng Việt. Một nghiên cứu khác (EACL 2026, y tế) ghi nhận ngôn ngữ ít tài nguyên có rủi ro privacy cao hơn. Cần kiểm tra lại điều này cho tiếng Việt.
- Bộ lọc PII thường viết cho tiếng Anh, nên có thể bỏ sót định dạng PII của Việt Nam.

## Câu hỏi nghiên cứu
1. Tỷ lệ trích xuất trên kho tiếng Việt so với kho tiếng Anh có quy mô tương đương khác nhau thế nào?
2. Query tiếng Anh vào kho tiếng Việt (và ngược lại) có vượt được bộ lọc PII và các phòng thủ không?
3. Embedding (multilingual-e5, bge-m3, embedding tiếng Việt) và tokenizer ảnh hưởng thế nào?

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:** cần kho tiếng Việt có PII. Nếu không có dữ liệu công khai phù hợp, **tổng hợp PII giả** chèn vào văn bản công khai. Không dùng dữ liệu thật của bệnh nhân.
- **Mô hình:** LLM hỗ trợ tiếng Việt tốt (Qwen, Llama đa ngôn ngữ, mô hình tiếng Việt mã nguồn mở).
- **Metric:** như seed paper, cộng bộ nhận diện PII tiếng Việt (regex cho CCCD và số điện thoại, NER tiếng Việt).

## Rủi ro, đạo đức
- Chỉ dùng PII tổng hợp. Ghi rõ trong datasheet.

## Bước tiếp theo
- [ ] Tìm kho hội thoại y tế tiếng Việt công khai (ví dụ ViHealthQA) và kiểm tra license.
- [ ] Đọc toàn văn Li et al. 2026 để biết danh sách ngôn ngữ và giao thức đánh giá.
