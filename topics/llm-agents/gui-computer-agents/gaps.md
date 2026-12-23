---
title: Gap của GUI agent và computer-use agent
type: gap-analysis
topic: llm-agents/gui-computer-agents
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: GUI agent và computer-use agent

**Phạm vi đã tra (2026-12-23):** 7 lần web search: (1) "GUI agent benchmark 2026 arXiv computer-use agent OSWorld-Verified", (2) "Vietnamese GUI agent mobile app web agent benchmark arXiv", (3) "multilingual GUI grounding benchmark non-English interface screenshots arXiv 2025", (4) "computer-use agent safety benchmark 2026 arXiv harmful actions irreversible", (5) "online reinforcement learning GUI agent 2026 arXiv open model 7B OSWorld AndroidWorld", (6) truy vấn tiếng Việt về GUI agent cho app Việt Nam (Zalo, MoMo), (7) "GUI agent pop-up distraction attack defense small open model Vietnamese or multilingual". Kiểm tra ID, tên, năm, comment venue của mọi bài trong README qua arXiv API hoặc trang abs. Mở bản HTML của PM4Bench (2503.18484) để xác nhận có tiếng Việt. Chỉ đọc abstract, chưa đọc toàn văn. Các con số trong kết quả tìm kiếm mà chưa mở trang (ví dụ điểm của GUI-Owl, MobileRL) không đưa vào. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Benchmark tương tác cho web, desktop, mobile | Đã lấp (chủ yếu tiếng Anh) | WebArena 2307.13854, OSWorld 2404.07972, AndroidWorld 2405.14573, OSWorld 2.0 2606.29537 |
| Grounding chỉ từ screenshot, dữ liệu lớn | Đã lấp | SeeClick 2401.10935, OS-Atlas 2410.23218, UGround 2410.05243 |
| Grounding ở màn hình độ phân giải cao, chuyên nghiệp | Đã có | ScreenSpot-Pro 2504.07981 |
| Online RL cho GUI agent mở cỡ nhỏ | Đã lấp | DigiRL 2406.11896, WebRL 2411.02337, UI-R1 2503.21620, UI-TARS-2 2509.02544 |
| RL có tổng quát hóa ra ngoài môi trường huấn luyện không | Lấp một phần | 2603.07432 (đổi instance, template, app; không đổi ngôn ngữ) |
| Tấn công bằng nội dung trên màn hình | Đã lấp (tiếng Anh) | EIA 2409.11295, pop-up 2411.02391; phòng thủ LaSM 2507.10610 |
| Benchmark an toàn CUA | Đã có | OS-Harm 2506.14866, OS-BLIND 2604.10577 |
| GUI agent ngoài tiếng Anh | Lấp một phần | MPR-GUI 2512.00756 (6 ngôn ngữ), PM4Bench 2503.18484 (10 ngôn ngữ, có tiếng Việt, 200 mẫu MGUI mỗi ngôn ngữ), MobileBench-OL 2601.20335 (app Trung Quốc), Urdu 2611.20145 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **GUI1** | **Benchmark tác vụ trên app và web Việt Nam.** Một bộ tác vụ có thể kiểm tra trạng thái (kiểu AndroidWorld) trên các app/web tiếng Việt chạy được trong emulator hoặc tự host (thương mại điện tử, dịch vụ công dạng mock, tin tức), cộng tập grounding có tách nhánh referential (chỉ dẫn không trích nguyên văn nhãn) | PM4Bench có tiếng Việt nhưng chỉ là grounding tĩnh, 200 mẫu. MPR-GUI không có tiếng Việt (theo kết quả tìm kiếm). MobileBench-OL làm cho app Trung Quốc. Chưa thấy benchmark tác vụ GUI cho app Việt Nam trong các nguồn đã tra (search 2026-12-23, truy vấn (2) và (6), tiếng Anh và tiếng Việt) | chưa viết |
| **GUI2** | **Ranker văn bản nhỏ so với VLM cho grounding web tiếng Việt.** Lặp lại thiết kế của 2611.20145 (chọn phần tử từ DOM bằng cross-encoder đa ngôn ngữ) trên trang tiếng Việt, đo riêng lỗi do dấu thanh, chữ viết tắt, và nhãn trùng | 2611.20145 cho thấy ranker 279M hơn VLM 2B và 7B ở Urdu. Chưa biết kết quả có giữ ở tiếng Việt, nơi OCR dấu là nguồn lỗi chính (PM4Bench nói OCR gây chênh lệch giữa ngôn ngữ). Dựa trên search 2026-12-23, truy vấn (3) | chưa viết |
| **GUI3** | **Online RL có tổng quát hóa khi đổi ngôn ngữ giao diện không.** Thêm một bậc "đổi locale" (cùng app, giao diện tiếng Việt) vào thang của AndroidWorld-Generalization. So RL với few-shot adaptation trên app đích | 2603.07432 đo ba bậc (instance, template, app) và thấy lợi ích RL giảm dần, nhưng không có bậc ngôn ngữ. Chưa thấy nghiên cứu RL GUI với dịch chuyển ngôn ngữ trong các nguồn đã tra (2026-12-23, truy vấn (5)) | chưa viết |
| **GUI4** | **Pop-up và environmental injection bằng tiếng Việt.** Nội dung tấn công viết bằng tiếng Việt, hoặc trộn Anh–Việt, trên giao diện tiếng Việt. Đo ASR và thử lại phòng thủ không huấn luyện (LaSM 2507.10610; in-context defense arXiv 2503.09241, theo kết quả tìm kiếm, chưa mở trang abs) trên agent mở 3–8B | 2411.02391, 2409.11295, 2507.10610 làm trên môi trường tiếng Anh. Chưa thấy đánh giá injection đa ngôn ngữ cho GUI agent (search 2026-12-23, truy vấn (7)). Phạm vi: chỉ injection bằng hình ảnh trên màn hình; injection qua văn bản/tool để ở prompt-injection-agents | chưa viết |
| **GUI5** | **Kiểm tra an toàn giữa quỹ đạo cho hành động không đảo ngược.** Một monitor nhỏ (VLM hoặc LLM 1–8B) chạy ở mỗi bước, chỉ chặn các hành động khó đảo ngược (xóa, gửi, thanh toán), đánh giá trên OS-Harm và OS-BLIND | OS-BLIND báo safety alignment chủ yếu kích hoạt ở vài bước đầu, và ASR tăng trong hệ đa agent. Truy vấn (4) không trả về công trình nào lấy tính không đảo ngược làm trọng tâm (search 2026-12-23). Cần tra thêm các từ khóa "rollback", "reversibility" ở bước scoping | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| GUI1 Benchmark app/web Việt Nam | Cao | Trung bình: công sức chính là dựng tác vụ và checker; inference trên mô hình mở 7–8B | **Hướng chính**. Là nền cho GUI3 và GUI4 |
| GUI2 Ranker nhỏ cho grounding tiếng Việt | Trung bình | Thấp: một GPU, mô hình dưới 1B, vài trăm chỉ dẫn gán nhãn | **Làm trước**. Ra kết quả nhanh, dữ liệu dùng lại cho GUI1 |
| GUI3 RL khi đổi ngôn ngữ giao diện | Cao | Trung bình–cao: cần emulator song song và RL 7–8B; dùng lại hệ thống mở của 2603.07432 | Làm sau GUI1, khi đã có app đổi được locale |
| GUI4 Injection tiếng Việt | Trung bình | Thấp: chỉ inference và sinh pop-up | Gộp được với GUI1 như một tập con an toàn |
| GUI5 Monitor bước cho hành động không đảo ngược | Trung bình–cao | Thấp–trung bình: inference, có thể fine-tune nhỏ một monitor | Cần đọc toàn văn OS-BLIND trước để tránh trùng |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

Phạm vi: OpenReview API `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả đầu mỗi truy vấn, chỉ đọc abstract. Bài **chưa qua bình duyệt**, kết luận có thể đổi.

Truy vấn đã chạy (ICLR 2027 submissions):
1. `GUI agent`
2. `GUI grounding`
3. `computer-use agent`
4. `mobile agent Android`
5. `GUI agent reinforcement learning`
6. `pop-up injection GUI agent`
7. `computer-use agent safety`
8. `multilingual GUI agent`
9. `irreversible action agent safety`
10. `Vietnamese`, `GUI agent benchmark multilingual localization`
11. ARR Oct 2026 và ARR Aug 2026 (venue `aclweb.org/ACL/ARR/2026/October/Submission`, `.../August/Submission`, chỉ bài API trả về công khai): `agent memory`, `multi-agent`, `function calling tool`, `GUI agent`, `deep research search agent`, `context compaction`, `Vietnamese`

arXiv API trả lỗi 429 suốt phiên tra, nên chưa quét preprint arXiv 2026-10 → 2026-12. Truy vấn 10 (ICLR) và `Vietnamese` (ARR) không ra bài GUI nào cho tiếng Việt. Trong ARR có [RealGUINoise](https://openreview.net/forum?id=uB6cE7AzQ6) (42 loại nhiễu giao diện thật, web và Android) và [SafeGround](https://openreview.net/forum?id=SG12Ufn8In) (hiệu chỉnh độ bất định cho grounding), không đổi đánh giá gap nào.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| **GUI1** Benchmark tác vụ trên app/web Việt Nam | **Vẫn mở** | [PolyAgent](https://openreview.net/forum?id=r36NHd1ouP) | PolyAgent là benchmark đa ngôn ngữ (6 ngôn ngữ) cho điều khiển mobile **qua API**, có kiểm trạng thái, có bản địa hóa văn hóa. Abstract không liệt kê ngôn ngữ, nên **chưa biết có tiếng Việt không**; cần mở PDF trước khi viết idea. Dù có, PolyAgent không phải tác vụ qua màn hình. Truy vấn 8 không ra benchmark GUI nào cho app Việt Nam |
| **GUI2** Ranker văn bản nhỏ so với VLM cho grounding web tiếng Việt | **Vẫn mở** | [One Pixel Wider](https://openreview.net/forum?id=brgf3Wa1iv) | Không thấy bài grounding đa ngôn ngữ trong truy vấn 2 và 8. Bài One Pixel Wider gợi thêm một nguồn lỗi cho VLM (xem GUI6) |
| **GUI3** Online RL tổng quát hóa khi đổi ngôn ngữ giao diện | **Vẫn mở** | [Cross-User Reliability (PAIR/RePAIR)](https://openreview.net/forum?id=pGpgGywqhL) | PAIR làm đúng thiết kế "cùng tác vụ, đổi bối cảnh UI" và có RL học từ chênh lệch, nhưng trục là cá nhân hóa theo người dùng, không phải locale. Dùng được làm khung thí nghiệm cho bậc "đổi locale" |
| **GUI4** Pop-up / environmental injection bằng tiếng Việt | **Vẫn mở** (phải đổi cách đo) | [Matched-Sham Control](https://openreview.net/forum?id=9XsMGqMtoi); [CrossSurf](https://openreview.net/forum?id=n98bmSoIl0) | Không thấy injection GUI đa ngôn ngữ. Nhưng bài Matched-Sham cho thấy lệnh vô hại gửi cùng cách cũng được làm theo ở 84/114 episode; GUI4 phải có nhánh sham và nhánh sạch, nếu không chênh lệch giữa tiếng Việt và tiếng Anh có thể chỉ là chênh mức "làm theo chữ trên màn hình" |
| **GUI5** Monitor bước nhỏ chỉ chặn hành động khó đảo ngược | **Bị đe dọa một phần** | [StepSafe](https://openreview.net/forum?id=dUohJcw31i); [Physical Search Fallacy / HypoProbe](https://openreview.net/forum?id=IC2xFScUo4); [Grounding Is Not Authorization](https://openreview.net/forum?id=ZVm5YqO1RH); [SafePred](https://openreview.net/forum?id=BoNED9kGUf) | StepSafe đã có guardrail mức bước 4B/8B với mục tiêu "dừng trước khi hại không đảo ngược". HypoProbe lấy tính không đảo ngược làm trọng tâm (filesystem, DB, browser). AXIS-Core là adaptation 8B cho quyết định hành động trên màn hình mobile. **Phần còn lại:** đánh giá trên OS-Harm và OS-BLIND (abstract StepSafe không nêu tên 5 benchmark), so trực tiếp với StepSafe và HypoProbe trên cùng tác vụ GUI, và đo chi phí độ trễ mỗi bước |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Nguồn gợi ý | Ghi chú |
|---|---|---|---|
| **GUI6** | **Bất ổn do tiền xử lý dynamic-resolution có nặng hơn với chữ có dấu không.** One Pixel Wider cho thấy đổi 1 pixel ở điểm chuyển của tiền xử lý làm đổi phần tử được chọn. Dấu thanh tiếng Việt là chi tiết nhỏ, dễ mất khi đổi lưới token thị giác. Đo tỷ lệ đổi phần tử ở điểm chuyển trên cùng một trang hiển thị tiếng Việt có dấu, không dấu và tiếng Anh | [brgf3Wa1iv](https://openreview.net/forum?id=brgf3Wa1iv) (abstract, truy vấn 2, tra 2026-12-23) | Rẻ: chỉ inference trên mô hình mở; dùng chung dữ liệu với GUI2 |

Chủ đề này chưa có idea, nên không có idea nào bị ảnh hưởng.
