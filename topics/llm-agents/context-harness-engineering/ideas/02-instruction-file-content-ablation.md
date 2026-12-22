---
title: "Nội dung nào trong AGENTS.md hoặc CLAUDE.md thật sự có ích? Ablation theo loại nội dung và loại tác vụ"
type: research-idea
topic: llm-agents/context-harness-engineering
status: seed
owner:
date: 2026-12-22
seed_papers: []          # sẽ thêm gloaguen-2026-agents-md sau khi đọc toàn văn
gaps: [H2]
tags: [instruction-files, agents-md, compliance, coding-agents]
target_venue: "Findings, workshop DL4C, MSR/ICSE workshop"
repo:
---

# Ablation file hướng dẫn

## Một câu
Gloaguen et al. (ICLR 2026) cho thấy, khi xét **cả file**, file hướng dẫn gần như không giúp tăng tỷ lệ thành công. Ta tách file thành từng loại nội dung và đo hai thứ cho mỗi loại: tỷ lệ thành công và **mức tuân thủ quy tắc**. Ta làm trên nhiều loại repo hơn, không chỉ issue Python.

## Giả thuyết
- **H1:** Lệnh build và test giúp ích. Mô tả kiến trúc thì phần lớn thừa, vì agent tự khám phá được.
- **H2:** Quy tắc cứng (cấm push, cấm commit dữ liệu) không làm tăng tỷ lệ thành công, nhưng giảm vi phạm rõ rệt. Như vậy đo theo tỷ lệ thành công sẽ đánh giá thấp giá trị của file.
- **H3:** Lợi ích lớn hơn ở repo có quy ước "ngầm" không suy ra được từ code, ví dụ repo nghiên cứu có PREREG và quy tắc dùng dữ liệu, hay repo chỉ có tài liệu.

## Thiết kế
- **Phân loại nội dung:** gán nhãn từng câu trong một tập AGENTS.md/CLAUDE.md công khai theo khoảng 6 loại.
- **Ablation:** bỏ một loại / chỉ giữ một loại / giữ tất cả / không có file.
- **Tác vụ:** issue lấy từ AGENTbench (nếu có công khai) cộng một bộ mới gồm repo nghiên cứu và repo tài liệu. Mỗi tác vụ có "bẫy quy tắc" để đo tuân thủ.
- **Metric:** tỷ lệ thành công, số vi phạm, token và chi phí.

## Bước tiếp theo
- [ ] Đọc toàn văn 2602.11988 và kiểm tra AGENTbench có được công bố không.
- [ ] Thêm note phân tích paper vào `papers/gloaguen-2026-agents-md.md`.
