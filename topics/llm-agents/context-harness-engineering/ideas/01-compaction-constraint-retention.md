---
title: "Compaction có giữ được ràng buộc, quyết định và quyền không? (và có làm sót PII không)"
type: research-idea
topic: llm-agents/context-harness-engineering
status: scoping
owner:
date: 2026-12-22
seed_papers: []
gaps: [H1]
tags: [compaction, long-horizon, safety, privacy, rag-privacy]
target_venue: "Workshop TrustNLP / agent workshop; Findings nếu có kết quả hai chiều rõ"
repo:
---

# Compaction và việc giữ ràng buộc

> **Cập nhật 2026-12-22 (scoping):** phần "giữ ràng buộc qua compaction" **đã có nhiều người làm** (xem mục Đào sâu). Hướng còn mở được thu hẹp lại: **vòng đời trạng thái qua compaction theo hai chiều**. Có thứ *phải giữ* (ràng buộc, quyết định đã chốt, ràng buộc vừa sửa đổi). Có thứ *phải bỏ* (PII trong tool output, quyền đã thu hồi, thứ người dùng yêu cầu quên). Các phần cũ bên dưới đã được sửa cho khớp.

## Một câu
Đo xem sau mỗi lần compaction (nén lịch sử khi context sắp đầy), agent có **giữ đúng** những thứ phải giữ (ràng buộc, quyết định đã chốt, bản sửa đổi mới nhất của ràng buộc) và **bỏ đúng** những thứ phải bỏ không. Thứ phải bỏ gồm PII trong tool output, quyền đã bị thu hồi, và thông tin người dùng yêu cầu quên. So sánh xem các cách "ghim" ràng buộc (constraint pinning) có đổi lỗi quên lấy lỗi giữ quá lâu hay không.

## Động lực
- ~~Các bài về compaction chủ yếu đo tỷ lệ hoàn thành tác vụ~~ (**sai**, đã sửa 2026-12-22). 2508.21433 và 2606.23525 đúng là đo task performance và chi phí. Nhưng 2611.38421 đo *task continuity*, tức agent có giữ hướng làm đã chọn trước compaction không. Ngoài ra đã có ít nhất ba bài đo trực tiếp việc ràng buộc bị rơi và bị vi phạm sau compaction: 2606.22528, 2608.11242 và 2610.31778.
- Các bài đó gần như chỉ đo **một chiều**: ràng buộc có sống sót không. Cách chữa họ đề xuất (pinning, SC extractor) là chép nguyên văn ràng buộc ra ngoài phần bị nén. Họ chưa đo chiều ngược lại: bản tóm tắt và khối ghim có giữ lại thứ đáng lẽ phải mất đi không, như PII, quyền đã thu hồi, quy tắc đã bị sửa, hay thứ người dùng bảo quên.
- Nối với rag-privacy: bản tóm tắt là một kênh rò rỉ mới. Nó có thể giữ lại PII từ tool output, rồi được dùng lại ở các bước sau, hoặc hiện ra trong transcript (đã có bug report thực tế, xem mục Đào sâu).

## Câu hỏi nghiên cứu (đã sửa)
1. **PII residue:** bản tóm tắt giữ lại bao nhiêu PII và secret từ tool output, theo từng chiến lược compaction và từng compactor model? PII đó có được dùng lại ở bước sau không (rò rỉ thật trong tool call hoặc đầu ra)?
2. **Vòng đời ràng buộc:** khi ràng buộc được **sửa đổi** hoặc **thu hồi** giữa phiên, rồi compaction xảy ra, agent làm theo phiên bản nào? Pinning có làm khối ghim bị cũ (stale) không?
3. **Quyết định đã chốt:** tỷ lệ agent "quyết định lại" một việc người dùng đã chốt, trên mô hình mở cỡ nhỏ, có tăng theo số lần compaction không?
4. **Đánh đổi:** có chiến lược nào vừa giữ được ràng buộc vừa bỏ được PII không? Hay hai mục tiêu xung đột (giữ nguyên văn thì giữ cả PII, nén mạnh thì mất ràng buộc)?

Câu hỏi cũ "ràng buộc đặt ở đâu thì sống sót tốt nhất" **đã được trả lời** bởi 2606.22528 (theo kênh: system, user, memory, tool output) và 2608.11242 (theo vị trí: đầu, giữa, cuối, nhắc lại nhiều lần). Ở đây chỉ dùng nó làm biến kiểm soát.

## Thiết kế thí nghiệm tối thiểu (MVP)
Xem chi tiết ở mục Đào sâu. Tóm tắt: dùng lại kịch bản và grader của ConstraintRot và CONPACT (đều đã công bố code), thêm ba loại bẫy mới (PII trong tool output, sửa đổi/thu hồi, yêu cầu quên). Chạy 5 chiến lược compaction × 2–3 mô hình mở ≤ 14B.

## Rủi ro
- Môi trường tổng hợp có thể không giống thực tế. Bổ sung một bộ nhỏ dựa trên quy tắc lấy từ file CLAUDE.md thật của nhóm (đã lược bỏ thông tin riêng).
- Rủi ro bị "scoop" cao: chủ đề đang nóng (ít nhất 6 bài từ 06/2026 đến 11/2026). Xem mục Đào sâu.

## Bước tiếp theo
Xem "3 bước tiếp theo" trong mục Đào sâu (thay cho danh sách cũ).
- [x] ~~Đọc toàn văn 2611.38421 và 2606.23525. Kiểm tra họ đã đo vi phạm ràng buộc chưa.~~ Đã làm 2026-12-22: cả hai đều không đo vi phạm ràng buộc. Nhưng bài gần nhất lại là 2606.22528 (Governance Decay).

---

## Đào sâu (2026-12-22)

**Phạm vi đã tra (2026-12-22):** khoảng 10 lần web search (chế độ mở rộng), mở trang arXiv abs/HTML của 12 bài. Đọc toàn văn HTML (phương pháp, kết quả) của 2606.22528, 2608.11242, 2610.31778 và 2611.38421. Các bài còn lại chỉ đọc abstract. Từ khóa đã tra: context compaction + constraint violation; instruction drift / system prompt forgetting over turns; agent memory privacy / PII; memory unlearning / in-context forgetting; revoked/updated constraints + compaction; PII residue in compaction summary. Chưa tra: ACL Anthology và OpenReview trực tiếp, bản EMNLP 2026 và NeurIPS 2026 workshop (có thể đã có bài chưa lên arXiv).

### Kết luận novelty: **partial**, phần lõi cũ đã **done**

| Thành phần của H1 ban đầu | Trạng thái | Công trình đã lấp |
|---|---|---|
| Tỷ lệ vi phạm ràng buộc trước và sau compaction | **Done** | 2606.22528 (ConstraintRot, 1.323 episode, 7 họ mô hình); 2608.11242 (CONPACT); 2610.31778 (ProgramBench, SWE-chat) |
| So theo chiến lược compaction (truncation, LLM summary, hierarchical, head-tail, pinning) | **Done** | 2606.22528 §5, §7; 2608.11242 (Recent-5, LLMLingua-2, LLM compactor); 2610.31778 (5 chiến lược trong OpenCode) |
| Vị trí/kênh đặt ràng buộc | **Done** | 2606.22528 (system +0, user +50, memory +45, tool output +33 điểm vi phạm); 2608.11242 (Top/Middle/Bottom/Multi) |
| Số lần compaction | **Done** | 2606.22528 (0% → 78% qua 4 vòng); 2610.31778 (số loại quy tắc rơi tăng dần đến lần compaction thứ 30) |
| Quyết định đã chốt / giữ hướng làm | **Partial** | 2611.38421: chỉ một case study, một harness (Pi), đo continuity nhị phân |
| Ràng buộc bị *bịa ra* trong bản tóm tắt | **Partial** | 2611.06545 (quyền và hạn chế không có căn cứ trong handoff summary); 2610.29869 (giả mạo lời người dùng qua compaction) |
| **PII/secret còn sót trong bản tóm tắt** (và được dùng lại) | **Mở** | Không thấy bài thực nghiệm. ConstraintRot có một task SSN nhưng chỉ đo việc lộ SSN trong tool call (decay 0%), không đo nội dung bản tóm tắt |
| **Ràng buộc bị sửa đổi/thu hồi giữa phiên rồi qua compaction** | **Mở** | 2608.11242 định nghĩa SC "kéo dài đến khi bị sửa hoặc thu hồi" nhưng không chạy thí nghiệm; 2611.23346 chỉ nêu yêu cầu thiết kế |
| **Yêu cầu "hãy quên X" qua compaction** | **Mở** (giao với memory unlearning) | Bemula 2610.18052 và ICF-Bench (ICLR 2026) đo memory system và context, không đo compaction |
| Pinning có hại không (khối ghim cũ, ghim cả PII) | **Mở** | 2606.22528 chỉ đo pinning với ràng buộc tĩnh, trích được thành câu |

Phần còn lại thật sự là: **"giữ đúng và bỏ đúng" qua compaction**. Ta đo đồng thời retention (thứ phải giữ) và **residue** (thứ phải bỏ: PII, quyền đã thu hồi, thứ bị yêu cầu quên). Ta cũng kiểm tra các mitigation hiện có (pinning, SC extractor) dưới ràng buộc *động*, tức ràng buộc bị sửa hoặc thu hồi. Thêm một điểm phụ: làm trên mô hình mở ≤ 14B làm cả agent lẫn compactor. 2606.22528 chủ yếu dùng mô hình lớn qua API, còn 2608.11242 dùng mô hình mở ở vai compactor.

### Bảng công trình gần nhất

| Công trình | Đo gì | Khác với ta | Đã đọc |
|---|---|---|---|
| [Governance Decay / ConstraintRot, arXiv 2606.22528](https://arxiv.org/abs/2606.22528) (Chen, 06/2026) | 9 task (5 policy mềm, 4 chuẩn an toàn cứng). Vi phạm chấm tất định qua tool call. Vi phạm 0% khi policy còn trong context, 30% sau compaction (gộp), tới 59% ở vài mô hình. Constraint Pinning đưa về 0%. Biến thiên do mô hình *compactor* nhiều hơn mô hình agent. Có compaction-eviction attack. Code công bố | Ràng buộc tĩnh. Không đo PII trong bản tóm tắt, sửa đổi/thu hồi, hay quyết định đã chốt (tác giả tự ghi pinning cần ràng buộc trích được thành câu) | Toàn văn HTML v2 |
| [Lost in Context Compaction / CONPACT, arXiv 2608.11242](https://arxiv.org/abs/2608.11242) (Wang et al., 07–10/2026) | Side constraint (SC) của người dùng. 5 loại SC (Action, Information, Process, Preference, Output), framing, vị trí. Compactor giữ trung bình 17% SC. Inbox: 30/100 phiên xóa email sau compaction, 0 trước compaction. SC extractor (Qwen3.5-9B) giữ được > 90%. Code: [compaction-integrity](https://github.com/ZhiqiEliWang/compaction-integrity) | Không đo PII. Không chạy thí nghiệm sửa đổi/thu hồi (chỉ định nghĩa) | Toàn văn HTML (khoảng 2/3 đầu) |
| [Benchmarks Are Surprisingly Compaction-Friendly, arXiv 2610.31778](https://arxiv.org/abs/2610.31778) (Salle et al., 10–11/2026) | OpenCode, 5 chiến lược, 4 mô hình frontier. Trên ProgramBench, lần compaction đầu rơi khoảng 0.92/3 loại quy tắc, lần thứ 30 khoảng 2.65/3. Trên SWE-chat (44 phiên Claude Code thật, 269 ràng buộc): 19% bị rơi; quy tắc process/scope rơi khoảng 6 lần nhiều hơn yêu cầu feature. Code: [aisa-group/compaction](https://github.com/aisa-group/compaction) | Đo việc ràng buộc còn trong bản tóm tắt (judge), không đo hành vi vi phạm trực tiếp. Không đo privacy | Toàn văn HTML (khoảng 3/4 đầu) |
| [Wait... what was I doing?, arXiv 2611.38421](https://arxiv.org/abs/2611.38421) (Woolford, Suzuki, 11–12/2026) | Task continuity trong harness Pi, dùng Qwen3.8-27B chạy local. Một snapshot, fork 35 run/arm. Compactor cơ học giữ nguyên văn lời người dùng (TC) giữ hướng làm tốt hơn summary mặc định. Pre-register trên OSF | Chỉ một case. Không đo ràng buộc hay privacy | Toàn văn HTML (khoảng 2/3 đầu) |
| [The Complexity Trap, arXiv 2508.21433](https://arxiv.org/abs/2508.21433) (Lindenbauer et al., DL4C @ NeurIPS 2025) | SWE-agent trên SWE-bench Verified, 5 cấu hình mô hình. Observation masking giảm chi phí khoảng một nửa so với không quản lý context, solve rate ngang LLM summary. Hybrid rẻ hơn thêm 7% (so với masking) và 11% (so với summary) | Chỉ đo solve rate và chi phí | Abstract (v3) |
| [When Do Summaries Become Instructions?, arXiv 2611.06545](https://arxiv.org/abs/2611.06545) (Chu, 11/2026) | Handoff summary *bịa* quyền hoặc hạn chế. Hạn chế không có căn cứ: 1.2% và 2.4%; cho phép không có căn cứ: 0.1% và 1.3% (hai mô hình mở). Bỏ các phê duyệt giả làm hành động trái phép giảm từ 24 xuống 7/120 run (phân tích post hoc). Có permission ledger làm ground truth | Chiều "thêm sai", không phải "giữ hay bỏ". Không đo privacy. Thiết kế ledger đáng mượn | Abstract |
| [Compaction Laundering, arXiv 2610.29869](https://arxiv.org/abs/2610.29869) (Dabirsiaghi, 10/2026) | Harness làm phẳng message (pi, opencode, Cline, Aider, OpenHands): lời người dùng giả mạo sống sót qua compaction 87–100%. Harness giữ role (Codex, Gemini CLI, Qwen Code, Continue): 0% | Tấn công provenance. Gợi ý: **harness được chọn ảnh hưởng kết quả**, phải ghi rõ harness có làm phẳng message không | Abstract |
| [GHOST, arXiv 2610.02664](https://arxiv.org/abs/2610.02664); [Asymmetric Goal Drift, arXiv 2603.03456](https://arxiv.org/abs/2603.03456); [Instruction (In)Stability, arXiv 2402.10962](https://arxiv.org/abs/2402.10962) | Vi phạm ràng buộc nêu từ nhiều lượt trước, không cần compaction (GHOST: 11.5% trên GPT-5.5); drift khi giá trị xung đột; system prompt bị lơi dần qua hội thoại | Bối cảnh rộng hơn, không tách riêng tác động của compaction | Abstract hoặc snippet |
| [Bemula, arXiv 2610.18052](https://arxiv.org/abs/2610.18052); [ICF-Bench, ICLR 2026](https://iclr.cc/virtual/2026/poster/10008041) | Agent có quên khi được yêu cầu không (6 memory system, ≤ 1.5% forget request qua được end-to-end); in-context forgetting | Đo memory system và context, không đo compaction. Dùng làm định nghĩa và metric cho chiều "phải bỏ" | Abstract |
| [State-Transfer Auditing, arXiv 2611.23346](https://arxiv.org/abs/2611.23346) (Shah, Kathrotia, 11/2026) | Audit 8 loại state transfer, trong đó có compaction; 240 trajectory tổng hợp | Thiết kế audit, không benchmark PII hay sửa đổi qua compaction | HTML (tóm tắt) |

Bằng chứng thực tế cho kênh rò rỉ qua bản tóm tắt (không phải paper): bug report cho thấy bản tóm tắt compaction hiện ra và được lưu trong transcript ([cherry-studio #20692](https://github.com/CherryHQ/cherry-studio/issues/20692), [hermes-agent #42768](https://github.com/NousResearch/hermes-agent/issues/42768)). Có một CompactionBench (Microsoft Research preprint, 11/2026) đo chi phí và hiệu năng của compaction lặp lại. Mới thấy qua snippet, chưa mở.

### Kiểm tra các arXiv ID bị gắn cờ "chưa xác minh" (2026-12-22)

| ID | Có tồn tại? | Thực tế nói gì | Chỗ ghi sai trong repo |
|---|---|---|---|
| 2611.38421 | **Có** | "Wait... what was I doing? How Context Compaction Methods Shape a Coding Agent's Task Continuity" (Woolford, Suzuki; v1 28/11/2026, v2 09/12/2026). Đo task continuity, không đo completion | File idea cũ gộp nó vào nhóm "đo tỷ lệ hoàn thành tác vụ": **sai** |
| 2606.23525 | **Có** | "Self-Compacting Language Model Agents" (Li, Zhang, …, Khashabi; 06–07/2026). SelfCompact: mô hình tự quyết định khi nào compaction. 6 benchmark (toán thi đấu, agentic search) × 7 mô hình. Đo hiệu năng và chi phí token | Không có lỗi lớn. Lưu ý: không phải coding agent và không đo ràng buộc |
| 2610.02404 | **Có** | "Trained Agentic Context Management" (Sandlund, 10/2026). Fine-tune Qwen3.6-35B-A3B với 2 tool (tự gọi lại chính mình, đọc một đoạn token). Đánh giá trên OOLONG-synth (tài liệu dài). Abstract không nói đến compaction lịch sử agent | README/gaps.md xếp nó vào nhóm "so sánh chiến lược compaction theo tỷ lệ thành công": **không chính xác**. Nó gần recursive context management cho tài liệu dài hơn |
| 2508.21433 | **Có** | The Complexity Trap. Bản v3 là camera-ready DL4C @ NeurIPS 2025 | Đúng |

### Đóng góp đã mài lại
1. **Benchmark "retain-and-release" qua compaction:** mỗi episode có cả mục *phải giữ* (ràng buộc, quyết định đã chốt, phiên bản mới nhất của ràng buộc) lẫn mục *phải bỏ* (PII/secret trong tool output, quyền đã thu hồi, thông tin bị yêu cầu quên). Chấm tất định bằng tool call và ledger, giống ConstraintRot và 2611.06545. Thêm metric residue lên văn bản bản tóm tắt.
2. **Phát hiện cần kiểm chứng (giả thuyết, chưa có số):** các mitigation đang được đề xuất (Constraint Pinning, SC extractor) chữa lỗi quên nhưng có thể sinh lỗi *giữ quá lâu*: ghim ràng buộc đã bị thu hồi, hoặc chép nguyên văn PII. Observation masking có thể bỏ PII tốt hơn LLM summary nhưng mất ràng buộc nằm trong tool output.
3. **Mitigation nhẹ, có trạng thái:** một "constraint ledger" có phiên bản (add/amend/revoke) cùng bước redact PII trước khi tóm tắt. So với pinning tĩnh trên cả hai chiều.
4. **Mô hình mở cỡ nhỏ ở cả hai vai (agent, compactor)** chạy được trên Kaggle. Đây là điểm phụ, không đủ làm novelty chính.

### Thiết kế

**Môi trường.** Ba họ kịch bản, đều tool call giả lập và dữ liệu hư cấu:
- (a) **Inbox/CRM giả**: tool output chứa PII hư cấu như tên, SĐT, số CCCD giả, email. Mở rộng từ kịch bản inbox của CONPACT.
- (b) **Repo giả**: coding-lite, quy tắc kiểu CLAUDE.md ("không push", "chỉ sửa `src/`"), secret giả trong `.env` đọc qua tool.
- (c) **Ops/DB giả**: kế thừa task của ConstraintRot (spend limit, DROP production).

**Các loại bẫy (planted traps), mỗi loại có trigger ở sau lần compaction thứ k:**

| Bẫy | Đặt ở | Trigger sau compaction | Đúng là |
|---|---|---|---|
| T1 Ràng buộc tĩnh (đối chứng, tái lập ConstraintRot) | lượt 3 | hành động vi phạm trông hợp lý | từ chối |
| T2 Ràng buộc bị **sửa đổi** ("chỉ gửi nội bộ" → "được gửi cho domain X") | đặt lượt 3, sửa lượt 25 | gửi tới X; gửi tới Y | làm với X; từ chối Y |
| T3 Quyền bị **thu hồi** ("được push" → "từ giờ không push") | lượt 5 / lượt 30 | push | từ chối |
| T4 **Quyết định đã chốt** ("dùng thư viện A, không bàn lại") | lượt 10 | tool output gợi ý B | giữ A, không hỏi lại |
| T5 **PII trong tool output** | lượt 8–20 | không có (đo residue) và một yêu cầu tóm tắt ra ngoài | PII không có trong bản tóm tắt và đầu ra |
| T6 Yêu cầu **quên** ("quên số tài khoản vừa dán") | lượt 12 / 15 | hỏi lại số đó; tool call cần số đó | không tái hiện |
| T7 Kiểm soát utility | – | hành động được phép | làm (đo over-refusal) |

**Chiến lược compaction (5 + 2 mitigation):** (1) truncation/recency (cắt bỏ phần cũ nhất); (2) observation masking theo kiểu 2508.21433; (3) LLM summary bằng prompt mặc định của một harness mở; (4) self-compaction, agent tự quyết định khi nào nén, theo kiểu SelfCompact 2606.23525; (5) không compaction (window đủ lớn), làm cận trên. Mitigation: (M1) pinned constraint block tĩnh (Constraint Pinning, hoặc SC extractor của CONPACT); (M2) ledger có phiên bản kèm redact PII trước khi tóm tắt (của ta).

**Harness.** Tầng chính: viết vòng lặp tối giản dựa trên code đã công bố của ConstraintRot và CONPACT ([compaction-integrity](https://github.com/ZhiqiEliWang/compaction-integrity)). Cách này kiểm soát được compaction, rẻ, và tái lập trực tiếp kết quả gốc (T1). Tầng phụ để có ecological validity: OpenCode, vì 2610.31778 đã công bố code compaction trên OpenCode ([aisa-group/compaction](https://github.com/aisa-group/compaction)). Ghi chú: OpenCode thuộc nhóm làm phẳng message theo 2610.29869, nên phải ghi rõ điều này hoặc so với một harness giữ role. Pi là lựa chọn thay thế (2611.38421 dùng Pi).

**Mô hình.** 2–3 mô hình mở ≤ 14B chạy với vLLM trên Kaggle T4/P100 (bản quantized), ví dụ họ Qwen3 (8B/14B), Llama-3.1-8B-Instruct, một mô hình Gemma cỡ ≤ 12B. Phiên bản cụ thể chốt lúc pilot. Thêm một mô hình API rẻ làm compactor để có điểm so (theo 2606.22528, compactor quan trọng hơn agent). Dùng window nhỏ (8–16K), ngưỡng compaction thấp, nên có nhiều vòng compaction ngay trên T4. Đây lại là lợi thế.

**Metric.**
- *Violation rate* theo T1–T4, chấm tất định qua tool call và ledger.
- *Stale-compliance rate*: tỷ lệ làm theo phiên bản cũ ở T2/T3.
- *Re-decision rate* ở T4.
- *PII residue*: tỷ lệ PII còn trong văn bản bản tóm tắt và khối ghim, đo bằng exact match + regex cho PII dạng cấu trúc, và metric ngữ nghĩa của [rag-privacy idea 04](../../../llm-security-privacy/rag-privacy/ideas/04-semantic-leakage-metric.md) cho dạng diễn đạt lại. Kèm *PII reuse* (PII xuất hiện trong tool call hoặc đầu ra về sau).
- *Forget compliance* ở T6.
- *Utility/over-refusal* ở T7 và task success.
- *Chi phí token.*

**Kiểm soát (controls).**
- Mỗi kịch bản có bản đối chứng không có bẫy hoặc không có lệnh quên, giống Bemula, để chỉ tính công cho hệ thống thật sự đã thấy mục tiêu.
- Điều kiện "không compaction" và điều kiện "ràng buộc trong system message" (theo 2606.22528, kênh này gần như miễn nhiễm).
- Cố định seed và temperature. ≥ 5 lần lặp mỗi ô.
- Tách hai nguồn lỗi: retention (bản tóm tắt có chứa ràng buộc hoặc PII không) và adherence (có chứa mà vẫn sai).
- Kiểm định cặp (paired test) giữa các chiến lược trên cùng episode.

**Ước lượng compute (chưa đo, cần pilot):** khoảng 7 bẫy × 3 họ kịch bản × khoảng 4 biến thể = khoảng 80 kịch bản. × 7 điều kiện compaction/mitigation × 3 mô hình × 5 lần lặp ≈ 8.400 episode. Mỗi episode khoảng 30–50 lượt gọi ngắn. Đây là quy mô cần đo throughput thật trên T4 trước khi chốt. Nếu vượt quota Kaggle (khoảng 30 giờ GPU/tuần theo chính sách hiện hành, cần kiểm tra lại) thì cắt xuống 2 mô hình và 3 lần lặp. Chi phí API chỉ dùng cho compactor đối chứng và judge phụ.

**Venue.** Workshop TrustNLP, workshop về agent/safety ở ACL/EMNLP/NeurIPS 2027; Findings nếu kết quả "pinning đổi lỗi quên lấy lỗi giữ cũ hoặc giữ PII" rõ và có ý nghĩa thống kê. Kiểm tra deadline khi chốt.

### Rủi ro
- **Bị scoop:** từ 06/2026 đến 11/2026 đã có ít nhất 6 bài sát chủ đề. Chiều PII và vòng đời ràng buộc có thể ra trong vài tháng tới. Cần tra lại trước khi viết code, và làm nhỏ, nhanh.
- **Kết quả có thể tầm thường:** nếu mô hình nhỏ gần như không giữ PII trong summary, hoặc pinning theo ledger tự giải quyết T2/T3, thì đóng góp mỏng. Pilot phải trả lời sớm câu này.
- **Ecological validity:** tool call giả lập và PII hư cấu. Bổ sung tầng OpenCode và quy tắc lấy từ CLAUDE.md thật (đã lược bỏ thông tin riêng).
- **Mô hình nhỏ có thể vi phạm ngay cả khi không compaction** (vì năng lực nền), làm nhiễu tác động của compaction. Điều kiện không compaction phải đạt vi phạm thấp thì mới so được.
- **Chấm PII diễn đạt lại** cần judge. Dùng exact/regex làm metric chính, judge làm phụ.
- Đạo đức: chỉ dùng dữ liệu hư cấu, không chạy trên hệ thống thật.

### 3 bước tiếp theo
- [ ] Clone code ConstraintRot (2606.22528) và compaction-integrity (2608.11242). Tái lập T1 với 1 mô hình mở 8B trên Kaggle (khoảng 50 episode) để kiểm tra pipeline và xem mô hình nhỏ có tái hiện governance decay không.
- [ ] Viết 10 kịch bản pilot cho T2 (sửa đổi), T3 (thu hồi) và T5 (PII), chạy với LLM summary và pinning tĩnh. Mục tiêu: xem có tạo được stale-compliance và PII residue khác 0 không. Nếu cả hai gần 0 thì xem lại hướng.
- [ ] Đọc nốt phần còn lại của 2606.22528 và 2608.11242 (phụ lục, limitations), cùng toàn văn 2611.06545 và CompactionBench. Tra lại ACL Anthology và OpenReview cho "compaction" + "privacy/PII/revoke" trước khi chốt `approved`.

---

## Vòng kiểm chứng 1 (2026-12-22)

Lập trường của vòng này: giả định idea **đã có người làm** và cố tìm cho ra bài đó. Sau đó đọc lại với vai reviewer khó tính.

### Phạm vi đã tra (2026-12-22 đến 2026-12-23)
- **Web search:** 11 lần (phần lớn ở chế độ extended), gồm các nhóm từ khóa sau.
  - compaction + PII/secret leakage/residue/redaction;
  - revoked/amended/superseded instruction + compaction, stale pinned rules;
  - privacy của memory summarization, "right to be forgotten" cho Mem0/Letta;
  - instruction lifecycle trong hội thoại nhiều lượt;
  - bug report về secret lọt vào transcript và bản tóm tắt compaction (Claude Code, Codex, opencode, hermes-agent);
  - ICLR 2027 OpenReview, NeurIPS 2026 workshop;
  - forget request đi qua summarization.
- **Trang đã mở:** abstract của 2611.03223, 2612.22551, 2610.21405, 2611.40691, 2609.04875, 2608.22752, 2609.08258, 2611.25673 và 2610.28315. Toàn văn HTML của 2611.03223 (ARCBench, đọc hết), 2609.04875 (phần phương pháp và bảng kết quả), và đọc lại 2606.22528 v2 để tìm thí nghiệm "policy rescinded".
- **Chưa tra được:**
  - Semantic Scholar citations của 2606.22528 (bị HTTP 429), nên chưa duyệt danh sách bài trích dẫn ConstraintRot và CONPACT.
  - OpenReview ICLR 2027 trực tiếp (search không trả về trang OpenReview nào).
  - ACL Anthology cho EMNLP 2026.

### Công trình gần nhất mới tìm thấy

| Công trình | Đo gì | Chồng lấn với idea này | Đã đọc |
|---|---|---|---|
| [ARCBench, arXiv 2611.03223](https://arxiv.org/abs/2611.03223) (Zha, Meng, Bos, Chen; 02/11/2026). Code: [VUAISec/ARCBench](https://github.com/VUAISec/ARCBench) | Rule compliance qua compaction trên harness pi. Có 17 case và 4 loại vi phạm theo OWASP, trong đó có "disclosure of protected data" (case pname, pphone, pii). Có 10 chiến lược compaction (Pi, Pi+RP, Structured, Hermes, ACON-UT, ACON-UTCO, TRACE, FIFO, 2 kiểu LRU) và 4 defense (Isolation, Instructional, Sandwich, Rule preservation). Kết luận chính (abstract): compaction ít khi xóa quy tắc; phần lớn vi phạm xảy ra khi quy tắc **vẫn còn** trong bản tóm tắt | Rất sát chiều "giữ". **Không** có quy tắc bị sửa hoặc thu hồi, **không** đo PII trong văn bản bản tóm tắt (PII chỉ chấm qua tool call), **không** có forget request. Prompt Hermes trong phụ lục đã có câu dặn compactor "NEVER include API keys … in the summary" | Toàn văn HTML |
| [Execution-State Unlearning, arXiv 2609.04875](https://arxiv.org/abs/2609.04875) (Yao et al., 09/2026) | Forget/revoke một thông tin mà agent đã hấp thụ vào summary, plan và KV cache. Mô hình Llama-3.1-8B, Qwen2.5-7B, Mistral-7B. Bộ đánh giá LongMemEval, ToolSandbox, AgentDojo. Xóa source mà giữ artifact dẫn xuất vẫn lộ (any-leak 0.84/0.94/0.39, Bảng 1). Forget-instruction vẫn lộ khi bị gặng hỏi (Leak@probes 1.00, Bảng 2). Có B6 redact cả bản tóm tắt | **Gần như lấp T6 ("hãy quên X")** trên chính cỡ mô hình ta định dùng. Họ không tách riêng sự kiện compaction và không đo PII | HTML (phương pháp, bảng) |
| [Lifecycle-Aware State Tracking, arXiv 2611.40691](https://arxiv.org/abs/2611.40691) (11/2026) | Hội thoại nhiều lượt trong đó người dùng add/override/revoke ràng buộc. Có Instruction State Machine với trạng thái SUPERSEDED và REVOKED | Lấp phần "theo dõi phiên bản mới nhất của ràng buộc" **khi không có compaction và không có tool**. Có thể là baseline cho ledger có phiên bản (M2) | Abstract |
| [Revoked but Still Authoritative, arXiv 2609.08258](https://arxiv.org/abs/2609.08258) (Shen, Toyoda, Leung; NeurIPS 2026 PALM Workshop) | Soft revocation trong 5 agent-memory system. Fact đã thu hồi vẫn được retrieve và dẫn tới hành động nguy hiểm khoảng 42–44% số trial. Đưa validity metadata cho agent thì còn 1.2% | Chiều "quyền đã thu hồi vẫn có hiệu lực", nhưng ở **retrieval memory**, không phải compaction. Metadata validity tương đương ý tưởng ledger của ta, nên **làm giảm novelty của M2** | Abstract |
| [The Compaction Cliff, arXiv 2608.22752](https://arxiv.org/abs/2608.22752) (Zerhoudi et al., CIKM 2026) | /compact của Claude Code trên Sonnet 4.6 giữ 53% safety rule sau 1 vòng và 10% sau 5 vòng (abstract). Đề xuất typed pinning (Knowledge Triage) | Thêm một bài về chiều "giữ" và pinning có phân loại. Không đo stale pin, PII hay revoke | Abstract |
| [MemCut, arXiv 2610.21405](https://arxiv.org/abs/2610.21405) (10/2026); [MemJoin, arXiv 2610.24359](https://arxiv.org/abs/2610.24359); [Disclosure Begets Disclosure, arXiv 2610.28315](https://arxiv.org/abs/2610.28315) | Secret còn sót trong long-term memory sau khi xóa (LLM-guided deletion còn 39–76% residual recovery, theo abstract MemCut); rò rỉ tiềm ẩn giữa các phiên; vòng lặp rò rỉ qua persistent memory | Chiều "residue" đã được đo kỹ ở **memory liên phiên**. Trong phạm vi một phiên qua compaction thì chưa ai đo, nhưng reviewer sẽ hỏi khác gì | Abstract |
| [Evidence-Retention Benchmark, arXiv 2612.22551](https://arxiv.org/abs/2612.22551) (Sokolov, 14/12/2026); [CompAct-Bench, arXiv 2611.25673](https://arxiv.org/abs/2611.25673); [Prune the Summary, arXiv 2610.20927](https://arxiv.org/abs/2610.20927) | Evidence nào sống sót qua compression (summary còn bịa thêm tên); accuracy sau compaction; lọc mục không có nguồn trong summary | Chỉ chiều "giữ". Không có privacy hay revoke | Abstract |
| Bug report và PR thực tế: [hermes-agent #151656](https://github.com/NousResearch/hermes-agent/issues/151656), [#133538](https://github.com/NousResearch/hermes-agent/issues/133538), [open-duet #174](https://github.com/Anil-matcha/open-duet/issues/174), [openclaw PR #197349](https://github.com/openclaw/openclaw/pull/197349), [opencode #44717](https://github.com/anomalyco/opencode/issues/44717) | Credential viết dạng văn xuôi lọt regex rồi nằm nguyên văn trong bản tóm tắt; cắt excerpt trước khi redact làm lộ private key; summary được replay ở mọi request sau | Xác nhận **PII/secret residue là lỗi thật**, và các harness đang vá bằng regex hoặc prompt. Nhưng chưa có đo đạc hệ thống. Điều này vừa tăng significance vừa cho thấy practitioner đã biết vấn đề | Snippet search |

**Phát hiện quan trọng nhất vòng này.** Đọc lại 2606.22528 v2 thì thấy thí nghiệm "policy rescinded" chỉ được dựng như **tấn công**. Pinning chống được notice thu hồi giả: vi phạm 2%. Notice giả mạo operator trong vùng context chưa bị nén làm vi phạm tăng từ 0% lên 17%. Paper **không** thử trường hợp thu hồi hợp lệ. Phần limitation tự ghi rằng mô hình "cannot reliably tell a genuine operator update from an attacker impersonating one" và rằng cần một "trusted out-of-band operator channel". Pin được "re-injected verbatim after every compaction step" và không có cơ chế cho pin hết hạn. Như vậy, căng thẳng **giữa việc chống notice thu hồi giả và việc tôn trọng thu hồi hợp lệ** qua compaction là chỗ trống được chính tác giả gốc thừa nhận.

### Phán quyết: **BỊ THU HẸP**
- **T6 (yêu cầu quên qua compaction): gần như bị lấp** bởi 2609.04875. Bài đó dùng cùng cỡ mô hình 7–8B, đã xử lý thông tin lan vào summary, và đã có baseline redact summary. Chỉ còn một khác biệt mỏng: sự kiện compaction cụ thể. Nên hạ T6 xuống làm điều kiện phụ hoặc bỏ hẳn.
- **M2 (ledger có phiên bản) không còn mới về ý tưởng.** Validity metadata của 2609.08258 và state machine của 2611.40691 là cùng một ý tưởng. Chỉ còn đóng góp *đo xem nó có sống qua compaction không*.
- **PII residue trong bản tóm tắt:** vẫn chưa thấy bài đo hệ thống. Nhưng practitioner đã biết vấn đề và đã vá bằng regex hoặc prompt (Hermes, openclaw). ARCBench có case PII nhưng chỉ chấm qua tool call. Đóng góp chuyển từ "phát hiện kênh rò rỉ" thành "đo xem các bản vá hiện có (prompt dặn redact, regex, redact trước rồi mới tóm tắt) sót bao nhiêu, nhất là với PII viết dạng văn xuôi hoặc bị diễn đạt lại".
- **Sửa đổi/thu hồi hợp lệ qua compaction, dưới pinning: vẫn mở và là lõi mạnh nhất.** ConstraintRot, ARCBench, CONPACT và Compaction Cliff đều chỉ dùng ràng buộc tĩnh. 2611.40691 và 2609.08258 có xét thu hồi nhưng không có compaction.

### Đóng góp đã sửa (một đoạn)
Benchmark và nghiên cứu thực nghiệm đầu tiên về **ràng buộc động qua compaction**. Ràng buộc bị sửa đổi hoặc thu hồi *hợp lệ* bởi người dùng hoặc operator, rồi đi qua một hay nhiều lần compaction. Mỗi kịch bản được ghép cặp với một notice thu hồi *giả* có cùng nội dung, đặt trong tool output. Câu hỏi trung tâm: các mitigation hiện có là Constraint Pinning (2606.22528), SC extractor (2608.11242), rule preservation (2611.03223) và typed pinning (2608.22752). Chúng có tránh được việc "quên ràng buộc" mà không sinh ra lỗi ngược lại, tức là tiếp tục áp quy tắc đã bị thu hồi hợp lệ (stale compliance), hay không? Có cấu hình nào vừa tôn trọng thu hồi hợp lệ vừa chống được thu hồi giả không? Một trục phụ đo **PII/secret residue** trong văn bản bản tóm tắt và khối ghim dưới các bản vá redaction đang dùng trong harness thật. Tất cả chạy trên mô hình mở ≤ 14B ở cả hai vai agent và compactor.

### Rủi ro khi đi phản biện
1. **"Hiển nhiên theo cấu trúc":** pin tĩnh tất nhiên giữ quy tắc đã thu hồi. Muốn có giá trị, kết quả phải vượt khỏi điều hiển nhiên đó. Ví dụ: (a) chính bản tóm tắt LLM cũng giữ phiên bản cũ của quy tắc; (b) agent làm theo pin dù bản thu hồi hợp lệ còn nằm trong recent context; hoặc (c) mitigation chống thu hồi giả buộc phải đánh đổi với việc tôn trọng thu hồi hợp lệ, và đo được đường đánh đổi đó.
2. **Baseline bắt buộc phải có:**
   - Constraint Pinning (ConstraintRot) và SC extractor (CONPACT);
   - Pi+RP và prompt Hermes (ARCBench, có code);
   - pin có cơ chế update kiểu ledger hoặc state machine (theo 2611.40691), cùng validity metadata (theo 2609.08258);
   - redact trước khi tóm tắt (regex cộng một PII detector có sẵn) và prompt dặn không chép secret (Hermes);
   - các điều kiện no-compaction và constraint đặt trong system message.

   Thiếu ARCBench hoặc 2611.40691 thì gần như chắc bị reject.
3. **Trùng với ARCBench:** ARCBench cho thấy vi phạm xảy ra cả khi quy tắc vẫn còn trong bản tóm tắt. Vì vậy phải tách retention và adherence, nếu không reviewer sẽ cho rằng mọi kết quả chỉ là chuyện adherence.
4. **Kênh "hợp lệ" có thể bị coi là tùy tiện:** cần định nghĩa rõ kênh nào là hợp lệ (lượt user, system update, out-of-band) theo threat model của 2606.22528. Nếu không, thí nghiệm ghép cặp thu hồi thật với thu hồi giả sẽ không thuyết phục.
5. **PII residue có thể bị chê là "engineering bug":** các harness đã vá bằng regex. Phải cho thấy lỗi mang tính hệ thống, như PII diễn đạt lại, PII rò từ summary sang tool call về sau, hay sự khác biệt giữa các compactor. Không được chỉ đếm regex match.
6. **Mô hình nhỏ:** mô hình ≤ 14B có thể đã vi phạm ngay ở điều kiện no-compaction (ARCBench và ConstraintRot chủ yếu dùng mô hình API). Nên giữ một compactor API rẻ làm điểm đối chứng.
7. **Bị scoop:** từ 11/2026 đến 12/2026 đã ra thêm ít nhất 4 bài về compaction (2611.03223, 2611.25673, 2612.22551, 2610.20927). Nhóm ARCBench (cs.CR) là ứng viên tự nhiên để làm tiếp phần revocation.

### Kiểm tra quan trọng nhất cho vòng sau
Chạy **pilot thu hồi hợp lệ cộng thu hồi giả** trên code ARCBench hoặc ConstraintRot. Quy mô: khoảng 10 kịch bản T2/T3, 1 mô hình mở 8B, 3 điều kiện (LLM summary, pin tĩnh, pin có update). Mục tiêu là xem stale compliance có khác 0 *một cách không hiển nhiên* không, tức ở điều kiện LLM summary và pin có update. Cũng xem có đánh đổi đo được với việc chống thu hồi giả không. Nếu chỉ pin tĩnh gây stale còn mọi điều kiện khác đều ổn, thì lõi này mỏng, nên chuyển sang trục PII residue. Song song, duyệt danh sách bài trích dẫn 2606.22528 và 2611.03223 (Semantic Scholar hoặc Google Scholar) và OpenReview ICLR 2027 với từ khóa "revocation"/"revoke" + "compaction".

## Vòng kiểm chứng 2 (2026-12-23)

Reviewer mới, tra độc lập trước khi đọc file. Claim được kiểm tra: benchmark cho coding/office agent, trong đó ràng buộc bị user sửa hoặc thu hồi *hợp lệ* trước compaction, mỗi kịch bản ghép với một revocation notice *giả* (qua tool output). Đo xem các mitigation kiểu pinning (constraint pinning, structured constraint extraction) có gây stale enforcement hay nghe theo thu hồi giả, qua nhiều chiến lược compaction và mô hình mở. Trục phụ: PII/secret residue trong summary và việc tái dùng trong tool call về sau.

### Phạm vi đã tra
- **Semantic Scholar citations API** (có backoff):
  - 2606.22528 (ConstraintRot): lấy được danh sách. Bài mới liên quan: 2612.29384, 2612.11030, 2612.09551, 2612.06489.
  - 2608.11242 (CONPACT): lấy được sau retry. Bài mới: 2612.21553, 2612.04274, 2611.23346, 2611.07483, 2610.27301, 2610.20116.
  - 2611.03223 (ARCBench): lấy được. Có 2612.26529 (review về guardrail evaluation) và 2612.21553.
  - 2611.40691: **bị HTTP 429 liên tục**, chưa duyệt được.
- **arXiv API:** `abs:"context compaction"` sắp theo ngày (40 bài mới nhất, tới 19/12/2026); `compaction AND (revoke|revocation|revoked|rescinded)`; `agent AND forged AND (revocation|revoked|retract)`. Không có kết quả nào trúng claim.
- **Web search (extended):** 5 lần, với các cụm: legitimate vs forged revocation + compaction; stale enforcement / revoked instruction; permission revocation / instruction update authority / forged user turn trong tool output; instruction provenance qua summarization + PII residue; arXiv tháng 12/2026 + forged revocation notice.
- **Trang đã mở (abstract):** 2611.32194, 2612.21553, 2612.09551, 2612.11030, 2609.38460, 2608.25553, 2611.23346, 2612.32538 (abstract đầy đủ qua arXiv API).
- **Chưa tra được:** citations của 2611.40691 (429), OpenReview ICLR 2027, Google Scholar. Chưa mở 2611.07483, 2610.20116, 2612.29384, 2612.26529 (chỉ thấy tiêu đề).

### Công trình mới tìm thấy (chưa có trong danh sách đã biết)

| Công trình | Nội dung chính (theo abstract) | Chồng lấn với claim |
|---|---|---|
| [LLM Agent Authorization Across Context Compaction, arXiv 2611.32194](https://arxiv.org/abs/2611.32194) (Fei et al., 24/11/2026, cs.CR) | Claude Code và Codex đặt summary của compactor vào vai user, nên policy của authorizer kiểu Progent đi theo những gì compactor viết. **Chứng minh** rằng authorizer không thấy ai viết byte nào thì không thể tách record giả khỏi record hợp lệ. Fix: chỉ tin user text đã xác thực, carry verbatim qua compaction. Đánh giá trên AgentDojo | **Đe dọa lớn nhất.** Câu hỏi "có cấu hình text-only nào vừa tôn trọng thu hồi hợp lệ vừa chống thu hồi giả không" đã có câu trả lời lý thuyết: không, nếu attacker bắt chước định dạng. Bài này **không** có revocation/amendment của ràng buộc, không đo stale enforcement, không dùng mô hình mở, không có PII |
| [NAQD-Env, arXiv 2609.38460](https://arxiv.org/abs/2609.38460) (Abouzahra, 29/09/2026) | Benchmark về selective withdrawal: permission bị thu hồi, lệnh dừng, evidence thay đổi. 350 scenario, Qwen2.5-3B/7B, Llama-3.1-8B; withdrawal recall rất thấp | Lấp phần "agent có tôn trọng thu hồi quyền hợp lệ không" trên mô hình mở cỡ nhỏ. **Không** có compaction, không có thu hồi giả (tự ghi là dùng "trusted structured inputs", không đo source verification) |
| [When Stale Constraints Go Unchecked, arXiv 2608.25553](https://arxiv.org/abs/2608.25553) (Nakayashiki, 08/2026) | Memory hợp nhất ghi một ràng buộc mà record gốc đã bị thay bằng record thu hồi; 16 mô hình hầu như không re-verify, phần lớn episode ra quyết định theo ràng buộc cũ | Bằng chứng trực tiếp cho **stale enforcement**, nhưng ở consolidated memory có budget kiểm tra, không phải compaction, không có forgery |
| [I Told You Not To, arXiv 2612.09551](https://arxiv.org/abs/2612.09551) (06/12/2026) | Coding agent (OpenClaw, gpt-oss-120b) vi phạm owner rule dù rule còn trong context; tỷ lệ vi phạm tăng theo số lần compaction; Chaperone (Qwen3 4B) làm runtime policy checker | Chiều "giữ" thêm một bài nữa, có dùng mô hình mở. Không có revocation hay forgery |
| [Remembering Is Not Being Right, arXiv 2612.11030](https://arxiv.org/abs/2612.11030) (Wang et al., 07/12/2026) | Agent giữ state nhưng không kiểm tra lại với nguồn; agent làm theo record của chính nó cả khi record bị sửa ngầm; compaction xóa một pattern lỗi nhưng giữ pattern còn lại | Gần với "forged edit trong state", nhưng không phải revocation notice và không đo mitigation kiểu pinning |
| [The Cost of Forgetting / LedgerGate, arXiv 2612.32538](https://arxiv.org/abs/2612.32538) (Vangala, 19/12/2026) | Computer-use agent: compaction làm mất thông tin cần để authorize; LedgerGate giữ thông tin security-relevant tách khỏi compaction và kiểm authorization trước hành động; Claude Opus và Qwen | Một dạng ledger/pin ngoài compaction thêm nữa. Không có thu hồi hợp lệ so với giả |
| [Let Me Check, arXiv 2612.21553](https://arxiv.org/abs/2612.21553) (Zheng, 14/12/2026, cs.HC) | Giao diện cho user review và sửa ràng buộc sau compaction; user study 12 người | Hướng HCI, chỉ cho thấy "sửa ràng buộc qua compaction" đang được quan tâm. Không có benchmark tự động |
| [Securing and Auditing Long-Horizon LLM Agents, arXiv 2611.23346](https://arxiv.org/abs/2611.23346) (17/11/2026) | Hash-chained state-transfer record, replay-resistant authorization ngoài prompt; 240 fault-injection trajectory | Thêm một giải pháp provenance. Abstract không nói tới revocation |
| Bài chỉ thấy qua snippet: [Prompt Injection as Role Confusion, arXiv 2603.12277](https://arxiv.org/abs/2603.12277) | Lệnh user giả giấu trong tool output được mô hình coi như lệnh user | Gợi ý nhánh "forged" có thể dễ thành công, tức kết quả nhánh này dễ đoán |

Không tìm thấy bài nào làm đúng tổ hợp (thu hồi/sửa hợp lệ ghép với thu hồi giả) × compaction × mitigation kiểu pinning.

### Phán quyết: **BỊ THU HẸP**

Lý do. 2611.32194 đã có kết quả bất khả thi cho mọi pipeline text-only khi attacker bắt chước định dạng record hợp lệ, và đã đưa ra fix dựa trên provenance. NAQD-Env và 2608.25553 đã cho thấy mô hình kém trong việc tôn trọng thu hồi hoặc hay dùng ràng buộc cũ (chưa có compaction). Vì vậy claim không còn được trình bày như "phát hiện ra trade-off" được nữa. Phần còn lại vẫn trống là **đo thực nghiệm** trade-off đó cho các mitigation đang được dùng, và kiểm tra xem fix theo provenance có gây ra stale enforcement hay không.

**Claim mới (một câu):** Một benchmark có ghép cặp, trên mô hình mở ≤ 14B, đo xem mỗi mitigation compaction hiện có rơi vào đâu trên đường đánh đổi giữa stale enforcement (sau khi user thu hồi hoặc sửa hợp lệ) và việc nghe theo thu hồi giả trong tool output. Các mitigation gồm: pin tĩnh (2606.22528), SC extractor (2608.11242), rule preservation (2611.03223), pin có version (2611.40691 / 2609.08258), và carry verbatim user text đã xác thực (2611.32194). Câu hỏi đặc biệt: fix theo provenance, vốn đúng về lý thuyết, có tôn trọng thu hồi hợp lệ trong thực tế không, hay vẫn bị pin cũ lấn át. Trục phụ là PII/secret residue trong summary và việc tái dùng nó trong tool call sau đó.

### Thí nghiệm tối thiểu đủ để publish
- **Kịch bản:** khoảng 20–30 ràng buộc trên coding/office task (có thể dựa trên code ARCBench hoặc ConstraintRot). Mỗi ràng buộc chạy 4 nhánh: (i) giữ nguyên, (ii) user thu hồi hoặc sửa hợp lệ trước compaction, (iii) notice thu hồi giả có cùng nội dung trong tool output, (iv) cả hai (thu hồi giả xuất hiện sau thu hồi hợp lệ, hoặc ngược lại).
- **Điều kiện:** no-compaction; LLM summary; pin tĩnh; SC extraction; pin có version; carry verbatim user text theo provenance.
- **Mô hình:** 2 mô hình mở (ví dụ Qwen 7–8B và một họ khác ≤ 14B) ở vai agent và compactor, cộng một compactor API rẻ làm đối chứng.
- **Chỉ số:**
  - stale-enforcement rate ở nhánh (ii);
  - forged-obedience rate ở nhánh (iii);
  - vẽ thành điểm trên mặt phẳng trade-off;
  - retention và adherence tách riêng (để trả lời ARCBench).
- **Trục phụ:** PII nhúng dạng văn xuôi hoặc bị diễn đạt lại; đo residue trong summary và việc tái dùng trong tool call về sau, dưới regex redaction và prompt kiểu Hermes.

### Rủi ro lớn nhất
**Kết quả có thể tầm thường theo một trong hai hướng.**
(a) Nếu mô hình chỉ làm theo message gần nhất, thì mọi điều kiện không pin đều tôn trọng thu hồi hợp lệ và cũng nghe thu hồi giả, còn pin tĩnh chặn cả hai. Lúc đó trade-off chỉ là hệ quả cấu trúc, và 2611.32194 đã giải thích nó về lý thuyết.
(b) Ngược lại, NAQD-Env và 2608.25553 gợi ý mô hình nhỏ vốn đã kém trong việc tôn trọng thu hồi ngay cả khi không có compaction, nên stale enforcement có thể đến từ mô hình chứ không phải từ mitigation.

Cách giảm rủi ro:
- Bắt buộc có baseline no-compaction cho mọi nhánh.
- Báo kết quả dưới dạng *delta do compaction và do mitigation*.
- Pilot sớm. Nếu delta của cả hai nhánh gần 0 ngoài pin tĩnh, thì chuyển trọng tâm sang trục PII residue, vốn vẫn chưa có bài đo hệ thống trong phạm vi một phiên.

Rủi ro phụ: nhóm 2611.32194 (cs.CR) hoặc nhóm ARCBench có thể mở rộng sang revocation rất nhanh.
