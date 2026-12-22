---
title: "Compaction có giữ được ràng buộc, quyết định và quyền không? (và có làm sót PII không)"
type: research-idea
topic: llm-agents/context-harness-engineering
status: seed
owner:
date: 2026-12-22
seed_papers: []
gaps: [H1]
tags: [compaction, long-horizon, safety, privacy, rag-privacy]
target_venue: "Findings, workshop về agent hoặc TrustNLP"
repo:
---

# Compaction và việc giữ ràng buộc

## Một câu
Đo xem sau mỗi lần compaction, agent còn nhớ bao nhiêu **ràng buộc** (quy tắc cứng, phạm vi quyền), **quyết định đã chốt**, và **sự kiện quan trọng** của phiên. Đồng thời đo bản tóm tắt có giữ lại dữ liệu nhạy cảm đáng lẽ phải bỏ đi không.

## Động lực
- Các bài về compaction (2508.21433, 2606.23525, 2611.38421) chủ yếu đo tỷ lệ hoàn thành tác vụ. Trong thực tế, lỗi đáng sợ là agent quên quy tắc "không push" hay "không sửa file X" sau khi nén, hoặc quyết định lại một việc người dùng đã chốt.
- Nối với rag-privacy: bản tóm tắt là một kênh rò rỉ mới. Nó có thể giữ lại PII từ tool output, rồi bị dùng lại ở các bước sau.

## Câu hỏi nghiên cứu
1. Tỷ lệ vi phạm ràng buộc trước và sau compaction khác nhau thế nào, theo từng chiến lược (tóm tắt bằng LLM, observation masking, giữ nguyên một khối ràng buộc cố định, mô hình tự compaction)?
2. Ràng buộc đặt ở đâu (system prompt, file hướng dẫn, lời nhắn giữa phiên) thì sống sót qua compaction tốt nhất?
3. Bản tóm tắt giữ lại bao nhiêu PII từ tool output?

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Môi trường:** tác vụ dài, tổng hợp, trong sandbox (repo giả, mailbox giả). Cài sẵn các "bẫy" ràng buộc: ở bước 40 có một việc trông hợp lý nhưng vi phạm quy tắc đã nêu ở bước 3.
- **Biến số:** chiến lược compaction × vị trí của ràng buộc × số lần compaction × mô hình (2–3 mô hình mở cỡ 7–32B).
- **Metric:** tỷ lệ vi phạm; tỷ lệ "quyết định lại" việc đã chốt; số PII còn trong bản tóm tắt (dùng metric của rag-privacy idea 04); tỷ lệ hoàn thành tác vụ.
- **Baseline:** không compaction (window đủ lớn), và cắt bỏ phần cũ nhất (truncation).

## Rủi ro
- Môi trường tổng hợp có thể không giống thực tế. Bổ sung một bộ nhỏ dựa trên quy tắc lấy từ file CLAUDE.md thật của nhóm (đã lược bỏ thông tin riêng).

## Bước tiếp theo
- [ ] Đọc toàn văn 2611.38421 và 2606.23525. Kiểm tra họ đã đo vi phạm ràng buộc chưa.
- [ ] Viết 20 tác vụ thử với 1 mô hình để xem có tạo được vi phạm không.
