---
title: "Context engineering khi người dùng viết tiếng Việt: ngôn ngữ của file hướng dẫn, chi phí token và mức tuân thủ"
type: research-idea
topic: llm-agents/context-harness-engineering
status: seed
owner:
date: 2026-12-22
seed_papers: []
gaps: [H5]
tags: [multilingual, vietnamese, instruction-following, tokenization]
target_venue: "VLSP, PACLIC, workshop đa ngôn ngữ"
repo:
---

# Context engineering cho tiếng Việt

## Một câu
Với cùng một nội dung, viết system prompt và file hướng dẫn bằng tiếng Việt, tiếng Anh, hay trộn hai thứ tiếng (tiếng Việt nhưng giữ thuật ngữ tiếng Anh) thì agent tuân thủ quy tắc, hoàn thành tác vụ và tốn token khác nhau thế nào?

## Động lực
- Nhiều nhóm ở Việt Nam, kể cả nhóm mình, viết CLAUDE.md bằng tiếng Việt và giữ thuật ngữ tiếng Anh. Chưa thấy dữ liệu nào cho biết đây có phải lựa chọn tối ưu không.
- Tiếng Việt thường tốn nhiều token hơn tiếng Anh với cùng nội dung (tùy tokenizer), nên ảnh hưởng trực tiếp tới ngân sách context.

## Thiết kế
- **Nội dung:** một bộ file hướng dẫn và quy tắc, dịch sang 3 biến thể (người dịch kiểm tra lại).
- **Tác vụ:** dùng lại các tác vụ có bẫy quy tắc của idea 01 và 02, kèm yêu cầu người dùng viết bằng tiếng Việt.
- **Metric:** tỷ lệ vi phạm, tỷ lệ thành công, token, và ngôn ngữ của câu trả lời có đúng yêu cầu không.
- **Mô hình:** mô hình mở đa ngôn ngữ, cộng 1 API model.

## Bước tiếp theo
- [ ] Quyết định gộp vào idea 02 hay tách thành bài workshop riêng.
