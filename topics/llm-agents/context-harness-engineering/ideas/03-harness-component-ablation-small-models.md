---
title: "Thành phần harness nào quan trọng với mô hình mở cỡ nhỏ? Ablation giai thừa"
type: research-idea
topic: llm-agents/context-harness-engineering
status: seed
owner:
date: 2026-12-22
seed_papers: []
gaps: [H3]
tags: [harness, scaffold, open-models, ablation, swe-bench]
target_venue: "Findings, workshop DL4C"
repo:
---

# Ablation harness trên mô hình mở cỡ nhỏ

## Một câu
Bật và tắt từng thành phần harness (todo/planning, subagent, compaction, vòng kiểm tra test hoặc lint, bộ tool tối giản hay đầy đủ) theo thiết kế giai thừa, trên 2–3 mô hình mở cỡ 7–32B. Mục tiêu là định lượng đóng góp và tương tác của từng thành phần.

## Động lực
- SWE-Bench Pro V2 cho thấy chênh lệch giữa các harness lớn nhất ở mô hình yếu. Bài IRT 2611.41619 thấy có tương tác mô hình × harness, nhưng coi harness như hộp đen (lượt chạy công khai).
- Với các nhóm ít GPU, câu hỏi thực tế là: nên đầu tư vào thành phần harness nào cho mô hình nhỏ?

## Thiết kế
- **Harness gốc:** một agent loop mã nguồn mở tối giản (dạng mini-SWE-agent), để bật tắt từng thành phần dễ dàng.
- **Yếu tố:** 5 thành phần nhị phân. Dùng thiết kế fractional factorial (2^(5-1) = 16 cấu hình) để giảm chi phí.
- **Tác vụ:** một tập con nhỏ, đã cố định, của SWE-bench Verified hoặc Terminal-Bench (khoảng 100 tác vụ). Chạy nhiều seed.
- **Phân tích:** mô hình hồi quy với hiệu ứng chính và tương tác bậc hai, cộng chi phí token.

## Rủi ro
- Chi phí cao: 16 cấu hình × 3 mô hình × 100 tác vụ × số seed. Cần tính GPU-giờ trước. Kaggle có thể không đủ.

## Bước tiếp theo
- [ ] Ước tính chi phí cho 1 cấu hình, 1 mô hình, 20 tác vụ.
- [ ] Đọc 2609.00006 để lấy danh sách thành phần harness đã được hệ thống hóa.
