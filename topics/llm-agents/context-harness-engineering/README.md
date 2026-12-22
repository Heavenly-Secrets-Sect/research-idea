---
title: "Chủ đề: Context engineering và harness engineering cho LLM agent"
type: topic
topic: llm-agents/context-harness-engineering
status: active
owner:
date: 2026-12-22
---

# Context engineering và harness engineering

- **Context engineering:** chọn, sắp xếp và nén những gì nằm trong context window của mô hình ở mỗi bước. Gồm system prompt, file hướng dẫn (AGENTS.md, CLAUDE.md), mô tả tool, tài liệu retrieval, lịch sử hội thoại, và bản tóm tắt khi compaction (nén lịch sử khi context sắp đầy).
- **Harness engineering:** thiết kế lớp phần mềm bao quanh mô hình. Gồm vòng lặp agent, tool, quyền, hook, subagent, cơ chế compaction, và các "sensor" kiểm tra đầu ra như test, linter, CI. Theo cách chia của Böckeler, harness có hai lớp: *builder layer* nằm sẵn trong sản phẩm agent, và *user layer* do từng đội tự dựng cho codebase của mình.

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ một lần tra nhanh ngày 2026-12-22, chủ yếu đọc abstract và snippet. Một số arXiv ID có số lớn bất thường (ví dụ 2611.38421, 2611.41619), cần mở trang arXiv để xác minh trước khi trích dẫn.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Tổng quan | [A Survey of Context Engineering for LLMs, arXiv 2507.13334](https://arxiv.org/abs/2507.13334) | Survey đầu tiên định hình thuật ngữ |
| Tổng quan | [Agent System and Harness Design survey, arXiv 2606.20683](https://arxiv.org/abs/2606.20683) | Tổng hợp số liệu các nguồn tự báo cáo: cùng một mô hình, harness khác cho kết quả khác xa (con số GPT-4o 23.2%→38.8% lấy từ snippet tìm kiếm, không có trong abstract, cần đối chiếu toàn văn) |
| Harness và mô hình | [Model or Scaffold? (IRT), arXiv 2611.41619](https://arxiv.org/abs/2611.41619) | Tách năng lực mô hình và harness trên 166 lượt chạy SWE-bench Verified. Mô hình chiếm khoảng 81–91% phương sai, scaffold 5–14%, cặp tương tác 4–5% ("slightly non-additive") |
| Harness và mô hình | [Don't Blame the LLM, arXiv 2607.03691](https://huggingface.co/papers/2607.03691) | 35 phiên bản Qwen Code, giữ nguyên LLM: điểm không tăng có ý nghĩa thống kê |
| Harness và mô hình | [SWE-Bench Pro V2, arXiv 2610.24206](https://arxiv.org/abs/2610.24206) | Chênh lệch giữa các harness lớn nhất ở mô hình điểm thấp nhất trong ba (7.5 điểm, nhưng mô hình đó vẫn đạt 89.9), dưới 2 điểm ở hai mô hình còn lại. Không phải bằng chứng cho mô hình 7–32B |
| Harness và mô hình | [NanoHarness, arXiv 2609.32459](https://arxiv.org/abs/2609.32459); [arXiv 2609.20804](https://arxiv.org/abs/2609.20804) | Ablation từng thành phần harness (planning, tool, context management, subagent), mỗi lần một thành phần, một lần chạy |
| Harness và mô hình | [Harness Engineering: source-code study of 11 systems, arXiv 2609.00006](https://arxiv.org/abs/2609.00006); [Terminal coding agents, arXiv 2603.05344](https://arxiv.org/abs/2603.05344) | Mổ xẻ kiến trúc các coding agent |
| Thực hành | [Böckeler (martinfowler.com)](https://martinfowler.com/articles/harness-engineering.html); [LangChain Deep Agents](https://langchain.com/blog/improving-deep-agents-with-harness-engineering) | LangChain báo cáo leo từ top 30 lên top 5 Terminal Bench 2.0 chỉ bằng cách đổi harness |
| File hướng dẫn | [Evaluating AGENTS.md, workshop ICLR 2026 (MemAgents), arXiv 2602.11988](https://arxiv.org/abs/2602.11988) | File do dev viết chỉ giúp khoảng +4% (số của v1; v3 khác, khoảng +2.4%). Benchmark AGENTbench (v3: CTXbench) công khai. File do LLM sinh hơi làm hại. Chi phí tăng hơn 20%. Agent làm theo file và khám phá rộng hơn |
| File hướng dẫn | [AGENTS.md và hiệu năng, arXiv 2601.20404](https://arxiv.org/abs/2601.20404) | 10 repo, 124 PR, Codex: đo thời gian và token |
| Compaction | [Self-Compacting LM Agents, arXiv 2606.23525](https://arxiv.org/abs/2606.23525); [Compaction và task continuity, arXiv 2611.38421](https://arxiv.org/abs/2611.38421); [The Complexity Trap, arXiv 2508.21433](https://arxiv.org/abs/2508.21433) | Chỉ che bớt observation (observation masking) có thể ngang ngửa tóm tắt bằng LLM. Compaction ảnh hưởng tới việc agent tiếp tục đúng tác vụ. (2610.02404 là quản lý context cho văn bản dài, không phải compaction của agent) |
| Compaction và ràng buộc | [Governance Decay / ConstraintRot, arXiv 2606.22528](https://arxiv.org/abs/2606.22528); [CONPACT, arXiv 2608.11242](https://arxiv.org/abs/2608.11242); [arXiv 2610.31778](https://arxiv.org/abs/2610.31778) | Vi phạm tăng từ 0% lên 30% sau compaction; compactor chỉ giữ trung bình 17% ràng buộc; pinning đưa vi phạm về 0% với ràng buộc tĩnh |
| Số lượng tool | [LongFuncEval, arXiv 2505.10570](https://arxiv.org/abs/2505.10570); [RAG-MCP, arXiv 2505.03275](https://arxiv.org/abs/2505.03275); [LiveMCPBench, arXiv 2508.01780](https://arxiv.org/abs/2508.01780) | Độ chính xác giảm khi tăng số tool (nạp toàn bộ); retrieval tool giúp ích. Số tool và tổng token chưa được tách riêng |
| Context rot | Hong et al. 2025 (Chroma report); Liu et al. (lost in the middle) | Hiệu năng giảm khi input dài ra, ngay cả khi còn xa giới hạn window |
| Mô tả tool | [Tool description quality, arXiv 2602.14878](https://arxiv.org/abs/2602.14878); [MCP description smells, arXiv 2602.18914](https://arxiv.org/abs/2602.18914) | Bổ sung mô tả: tỷ lệ thành công tăng trung vị +5.85 điểm, nhưng số bước tăng 67% và 16.7% trường hợp bị kém đi. Lỗi trong mô tả (smell) làm lệch việc chọn tool |

## Gap và idea
- [gaps.md](gaps.md)
- Idea:
  1. [Compaction: giữ đúng và bỏ đúng](ideas/01-compaction-constraint-retention.md): `scoping`, đã thu hẹp
  2. [Nội dung nào trong file hướng dẫn thật sự có ích?](ideas/02-instruction-file-content-ablation.md): `scoping`, cần Docker
  3. [Ablation từng thành phần harness trên mô hình mở cỡ nhỏ](ideas/03-harness-component-ablation-small-models.md): `scoping`, đề xuất hoãn
  4. [Ngân sách context cho tool: số lượng, độ dài mô tả, nạp động](ideas/04-tool-context-budget.md): `scoping`, **làm trước**
  5. [Context engineering khi người dùng viết tiếng Việt](ideas/05-vietnamese-context-engineering.md): `scoping`, gộp vào 02 làm yếu tố ngôn ngữ

## Liên hệ với chủ đề khác
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): bản tóm tắt khi compaction và context từ MCP là những bề mặt có thể rò rỉ dữ liệu (xem idea 01 ở đây và idea 02 của rag-privacy).
- Nhóm đang dùng harness thật mỗi ngày (Claude Code, Orca, CLAUDE.md trong các repo, CI Kaggle). Đây là nguồn quan sát và dữ liệu để ghi chép lại, nhưng không đưa log có thông tin riêng vào repo.
