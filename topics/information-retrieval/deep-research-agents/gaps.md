---
title: Gap của agentic search và deep research agent
type: gap-analysis
topic: information-retrieval/deep-research-agents
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: agentic search và deep research agent

**Phạm vi đã tra (2026-12-23):** 8 lần web search: benchmark deep research và đánh giá trích dẫn 2026; agentic search tiếng Việt; BrowseComp đa ngôn ngữ có tiếng Việt; RL cho search agent mô hình nhỏ; RL search agent đa ngôn ngữ; contamination của BrowseComp; search agent RL tiếng Việt; QA và truy xuất tiếng Việt. Mở trang arXiv abs của mọi bài trong bảng README, kiểm thêm metadata qua arXiv API, mở trang ACL Anthology của ViRE. Đọc bản HTML của XBCP và HyperBrowseComp để lấy danh sách ngôn ngữ. Chỉ đọc abstract và snippet, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Huấn luyện LLM gọi tìm kiếm nhiều bước bằng RL với reward theo kết quả | Đã lấp (tiếng Anh, corpus Wikipedia hoặc web thật) | Search-R1 2503.09516, ReSearch 2503.19470, DeepResearcher 2504.03160 |
| Agent viết báo cáo dài có trích dẫn | Đã có | WebThinker 2504.21776 |
| RL tìm kiếm cho mô hình nhỏ với ngân sách GPU thấp | Đã có (tiếng Anh) | DAVID-GRPO 2601.21699 (Qwen2.5-1.5B, 4 RTX 3090), 2604.04651 |
| Benchmark đáp án ngắn khó tìm | Đã lấp | BrowseComp 2504.12516, GAIA 2311.12983, HLE 2501.14249 |
| Benchmark có corpus cố định, tái lập được | Đã lấp (tiếng Anh) | BrowseComp-Plus 2508.06600 |
| Agent tìm thấy đáp án benchmark, hoặc trả lời bằng kiến thức có sẵn | Đã có, kèm benchmark thay thế | 2508.13180, LiveBrowseComp 2605.28721 |
| Chấm báo cáo dài và citation accuracy | Đã có | DeepResearch Bench 2506.11763, LiveResearchBench 2510.14240, 2605.06635 |
| Tìm kiếm khi bằng chứng ở ngôn ngữ khác câu hỏi | Lấp một phần | XBCP 2606.15345 (12 ngôn ngữ, không có tiếng Việt), HyperBrowseComp 2610.03574 (13 ngôn ngữ, có tiếng Việt nhưng ít câu), LcRL 2601.14896 |
| Truy xuất và multi-hop QA tiếng Việt trên corpus cố định | Lấp một phần | ViRE (Findings EACL 2026), ViHERMES 2602.07361 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **DR1** | **Benchmark tìm kiếm nhiều bước tiếng Việt có corpus cố định.** Câu hỏi kiểu BrowseComp viết từ nguồn tiếng Việt (báo, văn bản pháp luật, Wikipedia tiếng Việt), corpus đóng băng kiểu BrowseComp-Plus, có bằng chứng vàng do người kiểm. Thêm hai chế độ chéo ngôn ngữ: câu hỏi Việt với bằng chứng Anh, và ngược lại | XBCP dùng 12 ngôn ngữ, không có tiếng Việt (bản HTML 2606.15345). HyperBrowseComp có tiếng Việt nhưng chỉ là một phần nhỏ của 423 câu, không có corpus cố định. ViRE và ViHERMES là truy xuất hoặc QA trên corpus nhỏ, không phải tìm kiếm nhiều bước. Chưa thấy benchmark loại này cho tiếng Việt (search 2026-12-23: "Vietnamese agentic search deep research benchmark multi-hop web search LLM", "multilingual BrowseComp benchmark languages Vietnamese", "Vietnamese web search question answering retrieval-augmented LLM benchmark") | chưa viết |
| **DR2** | **RL tìm kiếm ngân sách thấp cho mô hình nhỏ trên corpus tiếng Việt.** Chạy lại Search-R1 và DAVID-GRPO với Qwen 1.5–7B trên Wikipedia tiếng Việt. Đo retrieval collapse có nặng hơn không khi retriever tiếng Việt yếu hơn, và so retriever BM25 với dense đa ngôn ngữ | DAVID-GRPO 2601.21699 cho thấy agent nhỏ ít rollout học bỏ tìm kiếm, nhưng làm trên tiếng Anh. LcRL 2601.14896 làm RL đa ngôn ngữ nhưng abstract không ghi tiếng Việt. Chưa thấy search agent RL cho tiếng Việt (search 2026-12-23: "Vietnamese search agent reinforcement learning tool-augmented LLM web search tiếng Việt", "multilingual search agent reinforcement learning non-English queries Search-R1 cross-lingual") | chưa viết |
| **DR3** | **Vì sao trích dẫn sai nhiều hơn khi agent tìm lâu hơn.** Với agent mở 7–32B, đo độ đúng trích dẫn theo số lần gọi công cụ. Tách ba nguyên nhân: context dài ra (context rot), nhiều nguồn nhiễu hơn, và gán nhầm nguồn khi tổng hợp. Thí nghiệm có kiểm soát: giữ cố định tập tài liệu, chỉ đổi độ dài trajectory | 2605.06635 báo độ đúng fact-check giảm khoảng 42% khi số lần gọi tăng từ 2 lên 150, nhưng chỉ trên hai mô hình frontier, và abstract không tách nguyên nhân. Chưa thấy phân tích nhân quả này trong các nguồn đã tra (search 2026-12-23: "deep research agent benchmark 2026 arXiv report citation evaluation") | chưa viết |
| **DR4** | **Kiểm tra agent tìm kiếm mở có thật sự tìm không.** Với checkpoint công khai của Search-R1, ReSearch và agent nhỏ, đo closed-book accuracy và độ đúng khi bỏ tài liệu chứa đáp án khỏi corpus, trên các bộ multi-hop QA mà chính chúng dùng để huấn luyện và đánh giá (NQ, HotpotQA và tương tự) | LiveBrowseComp 2605.28721 cho thấy agent trả lời được tới 44.5% BrowseComp không cần công cụ, nhưng làm trên BrowseComp và mô hình mạnh. 2508.13180 làm trên HLE, SimpleQA, GPQA. Chưa thấy audit tương tự cho các RL search agent nhỏ trên bộ QA Wikipedia (dựa trên search 2026-12-23: "BrowseComp answer leakage contamination search agents find benchmark answers online HuggingFace") | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| DR1 Benchmark tìm kiếm tiếng Việt | Cao | Trung bình: chi phí chính là người viết và kiểm câu hỏi (vài trăm câu), crawl và đóng băng corpus | **Hướng chính**. Dùng lại được cho DR2 và cho vietnamese-llm |
| DR2 RL tìm kiếm tiếng Việt cho mô hình nhỏ | Trung bình–cao | Trung bình: DAVID-GRPO báo chạy được trên 4 RTX 3090 với 1.5B | Làm sau khi có DR1 hoặc tạm dùng bộ multi-hop dịch |
| DR3 Trích dẫn sai theo độ dài trajectory | Trung bình–cao | Thấp–trung bình: inference trên mô hình mở, chấm bằng judge có kiểm tra người một phần | **Làm trước**. Nối với LC2 của long-context |
| DR4 Audit agent có thật sự tìm | Trung bình | Thấp: chỉ inference trên checkpoint công khai | Làm nhanh, cho kết quả phụ cho DR2 |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn, chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (ICLR 2027 submissions):
1. `deep research agent`
2. `search agent reinforcement learning`
3. `BrowseComp`
4. `citation accuracy deep research report`
5. `multilingual search agent`
6. `search agent contamination memorization`
7. `small search agent retrieval`
8. `deep research benchmark multilingual`, `search agent closed-book shortcut`
9. ARR Oct 2026 và ARR Aug 2026 (venue `aclweb.org/ACL/ARR/2026/October/Submission`, `.../August/Submission`, chỉ bài API trả về công khai): `agent memory`, `multi-agent`, `function calling tool`, `GUI agent`, `deep research search agent`, `context compaction`, `Vietnamese`

arXiv API trả lỗi 429 suốt phiên tra, nên chưa quét preprint arXiv 2026-10 → 2026-12. Hai bài đã có trong bản đồ nay thấy bản ARR công khai: XBCP ([xDwltYSBq4](https://openreview.net/forum?id=xDwltYSBq4), ARR Oct 2026, 12 ngôn ngữ) và LiveBrowseComp ([ab82zdAlly](https://openreview.net/forum?id=ab82zdAlly), ARR Aug 2026). Chưa đối chiếu nội dung với bản arXiv.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **DR1** Benchmark tìm kiếm nhiều bước tiếng Việt, corpus cố định, hai chế độ chéo ngôn ngữ | **Bị đe dọa một phần** (phần chéo ngôn ngữ) | [CocoonBench](https://openreview.net/forum?id=qjyAEMqZeK); [HyperBrowseComp](https://openreview.net/forum?id=GFA2b8VHgo); [LoHoSearch](https://openreview.net/forum?id=PawuLS3p2L) | CocoonBench làm đúng ý "câu hỏi một ngôn ngữ, bằng chứng ngôn ngữ khác" trên đồ thị đóng băng, có prompt khớp 3 ngôn ngữ; abstract không nói ngôn ngữ nào, cần mở PDF. LoHoSearch cho cách sinh câu tự động từ đồ thị tri thức có kiểm tính duy nhất, dùng được để giảm chi phí người viết. XBCP (ARR Oct 2026) giữ câu hỏi tiếng Anh, đổi ngôn ngữ tài liệu sang 12 ngôn ngữ; theo ghi chú cũ trong bảng B là không có tiếng Việt. **Vẫn chưa thấy** benchmark viết từ nguồn tiếng Việt (báo, văn bản pháp luật) với corpus đóng băng |
| **DR2** RL tìm kiếm ngân sách thấp cho mô hình nhỏ trên corpus tiếng Việt | **Vẫn mở** | — | Truy vấn 2 và 7 không ra bài RL search cho tiếng Việt hay đa ngôn ngữ ngân sách thấp |
| **DR3** Vì sao trích dẫn sai nhiều hơn khi tìm lâu hơn | **Vẫn mở** (có công cụ đo mới) | [ClaimProbe](https://openreview.net/forum?id=K4mofqmtWv); [Found but Not Written](https://openreview.net/forum?id=pQUETXUCYx); [Verified Misguidance](https://openreview.net/forum?id=2jcj1hIlL7); [CESS](https://openreview.net/forum?id=cnb7XeypgW) | Các bài đo faithfulness mức claim, bằng chứng bị rơi khi viết, và thiên lệch chọn bằng chứng, nhưng không thấy bài nào giữ cố định tập tài liệu rồi chỉ đổi độ dài trajectory. ClaimProbe là bộ đo phù hợp cho DR3; "attrition" (Found but Not Written) là nguyên nhân thứ tư cần thêm vào thiết kế |
| **DR4** Agent tìm kiếm mở có thật sự tìm không | **Có thể đã bị lấp** | [Answer-Witness Deletion](https://openreview.net/forum?id=By7lvMLvhv) | Bài này xóa đoạn chứa đáp án ở mỗi lần retrieval và chạy lại policy, trên checkpoint Search-R1 công khai 3B và 14B, so với closed-book; gần như đúng thiết kế DR4. Phần còn lại hẹp: áp cho các agent nhỏ khác (ReSearch, DAVID-GRPO) và cho corpus tiếng Việt (gộp vào DR2) |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **DR5** | **Bằng chứng bị rơi khi ngôn ngữ báo cáo khác ngôn ngữ nguồn.** Found but Not Written đo attrition trên bộ song ngữ nhưng abstract không tách theo cặp ngôn ngữ nguồn–báo cáo. Đo attrition và faithfulness mức claim (ClaimProbe) khi agent viết báo cáo tiếng Việt từ nguồn tiếng Anh, so với nguồn và báo cáo cùng ngôn ngữ | [pQUETXUCYx](https://openreview.net/forum?id=pQUETXUCYx), [K4mofqmtWv](https://openreview.net/forum?id=K4mofqmtWv) (abstract, truy vấn 4, tra 2026-12-23) | Rẻ: chỉ inference và chấm; dùng lại corpus của DR1 |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
