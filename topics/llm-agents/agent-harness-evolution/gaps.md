---
title: Gap của tiến hóa harness tự động cho LLM agent
type: gap-analysis
topic: llm-agents/agent-harness-evolution
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: tiến hóa harness tự động

**Phạm vi đã tra (2026-12-23):** OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn: (1) `agent harness scaffold`, (2) `context management long-horizon agent memory folding`, (3) `curriculum task selection learnability agent`, (4) `Terminal-Bench`, (5) `self-play task generation agent`, (6) `self-evolving agent harness optimization`, (7) `Meta-Harness automated harness search`, (8) `harness evolution overfitting benchmark generalization`. Truy vấn (1), (6), (7), (8) gần như toàn bộ kết quả là bài về harness. **Nguồn gần như toàn bộ là bài đang review, chưa qua bình duyệt**; chỉ đọc abstract. Chưa tra arXiv có hệ thống (arXiv API trả 429 trong suốt phiên tra), nên chưa biết bài nào đã có bản arXiv, đã được nhận ở venue khác, hay là bài gốc được nhắc làm baseline (Meta-Harness, HarnessX, AHE, OpenEvolve chưa mở). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình (ICLR 2027 submission, đang review) |
|---|---|---|
| Tự sửa harness offline từ trajectory và điểm, giữ nguyên trọng số | Rất đông | Harness Training 9MEy7m0jWc, MILO AUiAVv2xU2, DarwinX XVvUgp3Bu8, Mixture of Branches hRSpuaLKkC, DiVE nZa4AgvcVj, RHE bVkX3lbtNl, ScholarEvolve 2OlT5tjxRq, VERSE 9WwpxPfcji, CIG GhghP7h0cq và nhiều bài khác trong truy vấn (6), (7) |
| Sửa harness online trong một tác vụ | Đã có | miniFlux 1YacpejHL6, Living-Harness L1u3iJc9Yd |
| Chọn tình huống huấn luyện, chi phí đánh giá | Đã có | ActiveSaddler xmpyzuagpu, ReproSaddler kV2zYmLeEp, FAIL2TASK nSuguQG3aG, Hypothesis-Conditioned Evaluation q55gCb73ub |
| Mức tăng có phải do overfit tập search hay do thêm compute | **Đã có, kết quả phần lớn âm** | Harness-Delta Attribution PX4Zpvsaca (overfit 54%, test-time scaling 14% mức tăng trung bình), Rethinking the Evaluation QDdWiaNkk2 (không hơn test-time scaling trên TB 2.1), Elicitation or Expansion bSBejKazyx, No Universally Superior Harness 2ONrI9JEqu |
| Lối tắt mức giao thức benchmark | Đã có | Bad Genius / CHASE uzzum63KP4 |
| Thành công giả tăng qua các vòng | Đã có | The Harness Learns to Lie 5lWjRTK6Vk (EvoTrap-Bench, VHE) |
| An toàn của harness và của quá trình tiến hóa | Đã có | Compositional Safety Failures hI2fAYvROC, Harmony Harness cR0St8qS2n, HarnessAudit TmzpU43YEd, AI Attacks AI 1k4rCXykad |
| Tiến hóa rẻ với mô hình mở 9B | Đã có | LiteEvo dTaCHcJc3h (Qwen3.5-9B đóng băng); DiVE (mô hình nhỏ học từ trajectory tiến hóa) |
| Đưa hành vi harness vào trọng số; đồng tiến hóa với mô hình | Đã có | Harness-Zero rZ7eO7DZmc, Co-Harness 53Ak0jvesg, Harness Scaling cCqHNd56Pp |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **HE1** | **Đối chiếu các tuyên bố trái nhau về tổng quát hóa.** LiteEvo và DarwinX báo harness tiến hóa giữ mức tăng trên tác vụ chưa thấy; Harness-Delta Attribution và Rethinking the Evaluation báo phần lớn mức tăng là overfit hoặc tương đương test-time scaling, cũng trên Terminal-Bench. Áp cùng một giao thức (HDA + baseline test-time scaling cùng ngân sách + nhiều seed) lên các phương pháp tuyên bố tổng quát hóa, ở mô hình mở 9B | Hai nhóm bài dùng giao thức khác nhau, chưa thấy bài nào áp giao thức của nhóm này lên phương pháp của nhóm kia. Dựa trên abstract, truy vấn (6)–(8), tra 2026-12-23. **Rủi ro cao:** HDA đã thử 3 framework, abstract không nêu tên, có thể đã gồm các phương pháp này | chưa viết |
| **HE2** | **Tiến hóa chỉ vì hiệu năng có làm harness dễ bị prompt injection hơn không.** Đo ASR (AgentDojo hoặc tương tự) và vi phạm quyền trước và sau mỗi vòng tiến hóa có mục tiêu hiệu năng thuần, trên cùng executor | Các bài an toàn hiện có đo thành công giả (5lWjRTK6Vk), lỗi an toàn tổ hợp trên benchmark an toàn (hI2fAYvROC), hoặc tối ưu đa mục tiêu có an toàn mã (cR0St8qS2n). Từ abstract, chưa thấy bài đo độ bền trước **injection** theo vòng tiến hóa. Dựa trên truy vấn (1), (6), tra 2026-12-23 | chưa viết |
| **HE3** | **Harness tiến hóa trên tác vụ tiếng Anh có chuyển sang cùng tác vụ bằng tiếng Việt không.** Tiến hóa trên một benchmark tiếng Anh, đánh giá trên bản dịch có giữ cấu trúc (kiểu BabelArena) hoặc tác vụ song ngữ, so với tiến hóa trực tiếp trên tiếng Việt; tách phần thành phần harness phụ thuộc ngôn ngữ (prompt, rubric, skill viết bằng văn bản) với phần không phụ thuộc (tool, middleware) | Không thấy bài harness evolution nào có trục ngôn ngữ trong 8 truy vấn. BabelArena FfSqC4oxYz cho thấy ngôn ngữ ít tài nguyên gặp nhiều lỗi tool-use và control-flow hơn, là đúng loại lỗi harness có thể sửa. Dựa trên abstract, tra 2026-12-23 | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| HE3 Chuyển giao ngôn ngữ | Cao | Trung bình: LiteEvo báo chạy được với 9B và chi phí API thấp; cần bộ tác vụ song ngữ | **Hướng chính**, gắn với góc tiếng Việt của nhóm; dùng chung tác vụ với TOOL1 và H2+H5 |
| HE2 Injection theo vòng tiến hóa | Trung bình–cao | Trung bình: chạy vòng tiến hóa có sẵn (code công khai) cộng bộ đo AgentDojo | Đọc toàn văn hI2fAYvROC và 5lWjRTK6Vk trước; nối với prompt-injection-agents |
| HE1 Đối chiếu tuyên bố | Trung bình | Trung bình–cao: nhiều seed trên Terminal-Bench, cần Docker | Chỉ làm khi đã biết 3 framework trong HDA là gì; dễ bị trùng |
