---
title: Gap của hệ đa agent dựa trên LLM
type: gap-analysis
topic: llm-agents/multi-agent-systems
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: hệ đa agent dựa trên LLM

**Phạm vi đã tra (2026-12-23):** 5 lần web search: (1) "multi-agent LLM system vs single agent 2026 arXiv benchmark single agent outperform multi-agent", (2) "multi-agent system safety benchmark 2026 arXiv LLM agents collusion propagation attack", (3) "Vietnamese multi-agent LLM framework debate arXiv", (4) "multilingual multi-agent debate non-English language performance degradation agents communicate language arXiv 2025 2026", (5) "automated failure attribution multi-agent systems Who&When follow-up 2026 arXiv accuracy step-level". Kiểm tra ID, tên, comment venue của mọi bài arXiv trong README qua arXiv API (export.arxiv.org) hoặc trang abs; venue đối chiếu thêm qua Semantic Scholar Graph API (batch theo arXiv ID). DBLP chặn truy cập tự động nên không dùng được. Chỉ đọc abstract, chưa đọc toàn văn. Thấy trong kết quả tìm kiếm nhưng chưa mở trang abs nên không đưa vào bảng: TRIAGE (AACL 2026, failure attribution), Who&When Pro (slide NeurIPS 2026), ColludeBench, MultiAgentFraudBench, AgentLeak, ORBIT 2609.33102, ViSemCrew (VLSP 2025). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Framework MAS theo vai, SOP, hội thoại | Đã lấp | CAMEL 2303.17760, AutoGen 2308.08155, MetaGPT 2308.00352, ChatDev 2307.07924 |
| Debate có giúp suy luận không | Đã có, kết quả trái chiều | Du 2305.14325, MAD 2305.19118, Khan 2402.06782 (có lợi); Smit 2311.17371, Debate or Vote 2508.17536, Talk Isn't Always Cheap 2509.05396 (lợi ích chủ yếu từ voting, debate có thể làm hại do conformity) |
| MAS có hơn SAS khi cân bằng compute | Đã có nhiều bằng chứng (tiếng Anh) | 2512.08296, 2604.02460, 2606.05670, 2606.13003, 2601.12307; ngược chiều 2601.11327 |
| Tối ưu topology và thiết kế MAS tự động | Đã lấp | GPTSwarm 2402.16823, G-Designer 2410.11782, AgentPrune 2410.02506, ADAS 2408.08435, AFlow 2410.10762, MaAS 2502.04180 |
| Taxonomy lỗi MAS | Đã lấp | MAST 2503.13657 |
| Failure attribution (agent nào, bước nào) | Đã có, độ đúng mức bước còn thấp | Who&When 2505.00212, 2602.23701 (TSE), StepFinder 2606.03467 (KDD 2026), TRIAGE (AACL 2026, chưa mở) |
| An toàn MAS: lan truyền, thông đồng, Byzantine | Đã có benchmark | Agent Smith 2402.08567, TAMAS 2511.05269, Colosseum 2602.15198, 2603.04474, Prompt Infection 2410.07283 |
| Ngôn ngữ giao tiếp nội bộ của MAS | Lấp một phần | 2609.15079 (Hindi, Trung, Tây Ban Nha, Ả Rập; Aya-23-8B), 2607.23442 (debate 6 ngôn ngữ), MAPS 2505.15935 (agent đơn, 11 ngôn ngữ; chưa kiểm tra danh sách có tiếng Việt không) |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **MAS1** | **Chi phí ép giao tiếp tiếng Anh trong MAS cho tác vụ tiếng Việt, cân bằng compute.** So 3 cấu hình trên QA và đọc hiểu tiếng Việt: MAS giao tiếp tiếng Việt, MAS ép tiếng Anh có dịch ngược, và SAS cùng token budget. Dùng mô hình mở 7–9B (Qwen, mô hình Việt) | 2609.15079 đo "English-forcing tax" cho 4 ngôn ngữ, không có tiếng Việt, và không so với SAS cùng budget. Nhóm MAS vs SAS (2604.02460, 2606.05670) chỉ dùng benchmark tiếng Anh. Search (3) không thấy framework hay benchmark MAS tiếng Việt nào ngoài ứng dụng hẹp (ViFA-Council cho nghệ thuật dân gian, ViSemCrew cho semantic parsing). Dựa trên search 2026-12-23, truy vấn (3), (4) | chưa viết |
| **MAS2** | **Failure attribution rẻ cho MAS mô hình nhỏ.** Dùng MAST làm nhãn kiểu lỗi, huấn luyện hoặc prompt một attributor nhỏ (≤ 8B) kết hợp replay phản thực (thay output một bước, xem lỗi có biến mất không) để quy lỗi mức bước; so với Who&When và các phương pháp 2026 | Who&When: 14.2% mức bước; theo kết quả tìm kiếm, phương pháp 2026 mới tới khoảng 29–40% ở một số tập con. 2602.23701 và StepFinder dùng đồ thị phụ thuộc hoặc ngữ nghĩa thời gian; từ abstract chưa thấy hướng replay phản thực với mô hình nhỏ. Nhánh này đang đông (search (5) ra nhiều bài 2026), cần đọc TRIAGE và 2509.08682 (causal inference, chưa mở) trước khi kết luận. Dựa trên search 2026-12-23, truy vấn (5) | chưa viết |
| **MAS3** | **Topology optimizer có còn robust trước tấn công thật không.** G-Designer và AgentPrune báo robust với "agent adversarial attacks" tự định nghĩa. Chạy topology học được của chúng trên TAMAS (Byzantine, thông đồng, mạo danh) và kiểu lan truyền lỗi của 2603.04474, đo cả Effective Robustness Score và chi phí token | Từ abstract, các bài topology chỉ thử tấn công đơn giản; TAMAS chỉ thử cấu hình AutoGen và CrewAI có sẵn, không thử topology tối ưu. Chưa thấy đánh giá chéo hai nhánh này trong các nguồn đã tra (2026-12-23, truy vấn (2)) | chưa viết |
| **MAS4** | **Debate hay voting trên dữ liệu tiếng Việt.** Lặp lại thí nghiệm tách voting và debate của 2508.17536 trên benchmark tiếng Việt (VMLU, đọc hiểu, toán tiếng Việt), đo thêm tỷ lệ đổi từ đúng sang sai theo kiểu 2509.05396 và mức lặp luận điểm theo kiểu 2607.23442 | 2607.23442 cho thấy hành vi debate khác nhau theo ngôn ngữ nhưng không có tiếng Việt và không đo độ đúng. Debate or Vote chỉ dùng benchmark tiếng Anh. Chưa thấy nghiên cứu debate tiếng Việt trong các nguồn đã tra (2026-12-23, truy vấn (3), (4)) | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| MAS1 English-forcing tax tiếng Việt | Trung bình–cao | Thấp: chỉ inference trên mô hình 7–9B, vài nghìn mẫu, chạy được trên 1 GPU 24–48 GB | **Hướng chính.** Thí nghiệm nhanh, gắn trực tiếp với góc tiếng Việt; dùng chung pipeline với MAS4 |
| MAS4 Debate vs voting tiếng Việt | Trung bình | Thấp: inference, có code của 2508.17536 | **Làm trước** cùng MAS1 (cùng mô hình, cùng dữ liệu); phù hợp short paper hoặc Findings |
| MAS3 Robustness của topology optimizer | Trung bình–cao | Trung bình: chạy lại G-Designer, AgentPrune trên TAMAS; tốn API hoặc GPU cho nhiều cấu hình | Kiểm tra trước TAMAS có hỗ trợ topology tùy chỉnh không; nối với prompt-injection-agents |
| MAS2 Failure attribution rẻ | Trung bình (nhánh đông) | Trung bình: replay phản thực tốn nhiều lượt gọi; huấn luyện attributor 7B cần GPU | Hoãn đến khi đọc TRIAGE, 2509.08682, Who&When Pro; dễ bị trùng |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn, chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (ICLR 2027 submissions):
1. `multi-agent system LLM`
2. `multi-agent debate`
3. `failure attribution multi-agent`
4. `multi-agent topology communication`
5. `multi-agent versus single agent compute`
6. `multi-agent robustness adversarial`
7. `multilingual multi-agent language`
8. ARR Oct 2026 và ARR Aug 2026 (venue `aclweb.org/ACL/ARR/2026/October/Submission`, `.../August/Submission`, chỉ bài API trả về công khai): `agent memory`, `multi-agent`, `function calling tool`, `GUI agent`, `deep research search agent`, `context compaction`, `Vietnamese`

arXiv API trả lỗi 429 suốt phiên tra, nên chưa quét preprint arXiv 2026-10 → 2026-12.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **MAS1** English-forcing tax trong MAS cho tác vụ tiếng Việt, cân compute | **Vẫn mở** | [BabelArena](https://openreview.net/forum?id=FfSqC4oxYz) (gián tiếp) | Truy vấn 7 không ra bài nào về ngôn ngữ giao tiếp giữa các agent. BabelArena (agent đơn, 23 ngôn ngữ, abstract không liệt kê) báo ngôn ngữ ít tài nguyên tốn tới khoảng 2 lần input token và chuyển sang tiếng Anh ở đầu ra có cấu trúc; củng cố lý do đo chi phí token trong MAS1 |
| **MAS2** Failure attribution rẻ, mô hình nhỏ, replay phản thực | **Bị đe dọa một phần** | [Stepwise Uncertainty](https://openreview.net/forum?id=3zqAD2LKr0); [Localization is not Attribution](https://openreview.net/forum?id=JRjH4Qyz7W); [GCCA](https://openreview.net/forum?id=Qpz5YrZl5k); [DeFA](https://openreview.net/forum?id=cPr98BKtKq); [CSD](https://openreview.net/forum?id=oH5zBCEKDa) | Nhánh này rất đông. Phần "rẻ, observer nhỏ, không huấn luyện" đã có ở 3zqAD2LKr0. Leave-one-out evidence attribution (gần với replay phản thực) đã là baseline trong JRjH4Qyz7W. [FirstCause](https://openreview.net/forum?id=CmglANVJkB) (ARR Aug 2026) tách bằng chứng thành Rupture, Origin, Persistence với nhãn bước thưa. **Còn lại hẹp:** replay phản thực thật (chạy lại hệ thống với output một bước bị thay) bằng mô hình ≤ 8B; nhưng cần đọc toàn văn 5 bài trước. Đề xuất giữ hoãn |
| **MAS3** Topology optimizer có robust trước tấn công thật | **Bị đe dọa một phần** | [MADBench](https://openreview.net/forum?id=u7O2Hyonmw); [Adversarial Influence Scale](https://openreview.net/forum?id=v0ntzSNixA); [MAStrike](https://openreview.net/forum?id=wkTsyrayxJ); [Topology Density](https://openreview.net/forum?id=Sc17cskeQl) | Có benchmark an toàn hệ thống cho debate (MADBench, có thông đồng) và red-teaming thông đồng cho MAS phân cấp (MAStrike). Abstract không thấy bài nào chạy **topology học được** (G-Designer, AgentPrune) dưới các tấn công này. Phần chéo hai nhánh vẫn mở, nhưng nay có sẵn bộ tấn công tốt hơn TAMAS để dùng |
| **MAS4** Debate hay voting trên dữ liệu tiếng Việt | **Vẫn mở** (phải đổi thiết kế) | [Not All Flips](https://openreview.net/forum?id=t3GhDuPdl5); [Amplifies but Rarely Creates](https://openreview.net/forum?id=cbrxK6YSH9); [No One Wins Forever](https://openreview.net/forum?id=Gdok4VM4N1) | Không bài nào làm tiếng Việt (truy vấn `Vietnamese` trên ARR cũng không ra). [Can LLM Agents Really Debate?](https://openreview.net/forum?id=gWh7QDE3DC) (ARR Oct 2026) thêm bằng chứng: sức suy luận nội tại và đa dạng nhóm là yếu tố chính, áp lực đa số chặn tự sửa. Ba bài ICLR cho thấy cần đối chứng tự suy ngẫm không có peer, self-consistency cùng ngân sách, và lọc câu thật sự bất đồng; MAS4 phải theo, nếu không sẽ lặp lại lỗi phương pháp các bài này đã chỉ ra |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **MAS5** | **Ảnh hưởng của peer có mạnh hơn khi tranh luận bằng tiếng Việt không.** Dùng thiết kế ba điều kiện của Not All Flips (tự suy ngẫm, chỉ đáp án peer, có lập luận) cho cùng mô hình, cùng câu hỏi song ngữ Anh–Việt. Giả thuyết: mô hình kém tự tin hơn ở tiếng Việt nên dễ đổi theo peer hơn, cả đúng lẫn sai | [t3GhDuPdl5](https://openreview.net/forum?id=t3GhDuPdl5), [v0ntzSNixA](https://openreview.net/forum?id=v0ntzSNixA) (abstract, truy vấn 2 và 6, tra 2026-12-23) | Gộp được với MAS4 thành một thí nghiệm; chỉ inference |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
