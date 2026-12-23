---
title: "Chủ đề: GUI agent và computer-use agent"
type: topic
topic: llm-agents/gui-computer-agents
status: active
owner:
date: 2026-12-23
---

# GUI agent và computer-use agent

- **GUI agent / computer-use agent (CUA):** agent điều khiển máy tính, điện thoại hoặc trình duyệt qua giao diện đồ họa (GUI, graphical user interface) như người dùng: nhìn screenshot hoặc accessibility tree (cây mô tả các phần tử giao diện), rồi click, gõ phím, cuộn. *Web agent* là trường hợp riêng chỉ làm trên trình duyệt.
- **GUI grounding:** ánh xạ một câu chỉ dẫn ("bấm nút lưu") sang tọa độ hoặc phần tử trên màn hình. Đây là nút thắt chính của agent chỉ dùng ảnh. Benchmark tiêu biểu: ScreenSpot, ScreenSpot-Pro.
- **RL cho GUI agent:** huấn luyện bằng reinforcement learning (học tăng cường) trong môi trường tương tác thật (máy ảo, emulator Android), reward thường do script kiểm tra trạng thái hoặc do VLM chấm. Có loại offline, online và semi-online.
- **An toàn khi agent điều khiển máy:** người dùng cố ý lạm dụng, nội dung trên màn hình chèn lệnh (pop-up, environmental injection), và agent tự gây hại dù chỉ dẫn vô hại. Phần prompt injection qua tool và văn bản nói chung nằm ở [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md); chủ đề này chỉ giữ phần đặc thù GUI (tấn công bằng hình ảnh trên màn hình, hành động trên OS).

Chủ đề này **chưa có seed paper được phân tích kỹ**. Bản đồ dưới đây dựng từ các lần tra ngày 2026-12-23 (web search, trang arXiv abs và arXiv API). Chỉ đọc abstract, chưa đọc toàn văn bài nào. Venue chỉ ghi khi trang arXiv ghi; các bài nền tảng khác (OSWorld, AndroidWorld, SeeClick, OS-Atlas) có thể đã được nhận ở hội nghị nhưng trang arXiv không ghi, nên chỉ ghi năm.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Benchmark web | [Mind2Web, arXiv 2306.06070](https://arxiv.org/abs/2306.06070) (NeurIPS 2023 Spotlight, theo comment arXiv) | Hơn 2.000 tác vụ mở trên 137 website thật, 31 miền. Dữ liệu tĩnh, chuỗi hành động do người làm |
| Benchmark web | [WebArena, arXiv 2307.13854](https://arxiv.org/abs/2307.13854) (2023) | Website thật tự host ở 4 miền. Agent GPT-4 tốt nhất đạt 14.41% end-to-end, người đạt 78.24% |
| Benchmark desktop | [OSWorld, arXiv 2404.07972](https://arxiv.org/abs/2404.07972) (2024) | 369 tác vụ trên máy tính thật, nhiều ứng dụng. Người đạt trên 72.36%, mô hình tốt nhất 12.24%, yếu chủ yếu ở grounding và kiến thức thao tác |
| Benchmark desktop | [OSWorld 2.0, arXiv 2606.29537](https://arxiv.org/abs/2606.29537) (2026) | 108 workflow dài, người mất trung vị khoảng 1.6 giờ. Mô hình tốt nhất chỉ hoàn thành 20.6% ở 500 bước. Lỗi chính là quên ràng buộc, bỏ thông tin đến giữa chừng, đoán thay vì hỏi |
| Benchmark mobile | [AndroidWorld, arXiv 2405.14573](https://arxiv.org/abs/2405.14573) (2024) | 116 tác vụ có reward lập trình trên 20 app Android, tham số hóa để sinh vô hạn biến thể. Agent tốt nhất lúc đó đạt 30.6% |
| Grounding | [SeeClick, arXiv 2401.10935](https://arxiv.org/abs/2401.10935) (2024) | Agent chỉ dùng screenshot, pre-train grounding. Ra mắt ScreenSpot (mobile, desktop, web). Grounding tốt hơn thì tác vụ downstream tốt hơn |
| Grounding | [OS-Atlas, arXiv 2410.23218](https://arxiv.org/abs/2410.23218) (2024) | Bộ công cụ sinh dữ liệu grounding đa nền tảng, corpus mở hơn 13 triệu phần tử GUI |
| Grounding | [UGround, arXiv 2410.05243](https://arxiv.org/abs/2410.05243) (ICLR 2025 Oral) | 10 triệu phần tử trên 1.3 triệu screenshot. Hơn các mô hình grounding trước tới 20% tuyệt đối, chỉ dùng thị giác |
| Grounding | [ScreenSpot-Pro, arXiv 2504.07981](https://arxiv.org/abs/2504.07981) (2025) | Màn hình độ phân giải cao, 23 ứng dụng chuyên nghiệp. Mô hình tốt nhất chỉ 18.9%. Thu hẹp vùng tìm (ScreenSeekeR) lên 48.1% không cần huấn luyện |
| Native agent | [UI-TARS, arXiv 2501.12326](https://arxiv.org/abs/2501.12326) (2025) | Mô hình end-to-end chỉ nhìn screenshot. OSWorld 24.6 (50 bước), AndroidWorld 46.6 |
| Native agent | [OpenCUA, arXiv 2508.09123](https://arxiv.org/abs/2508.09123) (2025) | Khung, dữ liệu và mô hình mở cho CUA. OpenCUA-72B đạt 45.0% trên OSWorld-Verified, cao nhất trong mô hình mở theo abstract |
| RL | [DigiRL, arXiv 2406.11896](https://arxiv.org/abs/2406.11896) (2024) | Offline rồi offline-to-online RL cho VLM 1.3B trên Android-in-the-Wild: từ 17.7% lên 67.2% so với SFT |
| RL | [WebRL, arXiv 2411.02337](https://arxiv.org/abs/2411.02337) (ICLR 2025) | Curriculum tự sinh tác vụ từ lần thất bại, có outcome reward model. Llama-3.1-8B trên WebArena-Lite từ 4.8% lên 42.4% |
| RL | [UI-R1, arXiv 2503.21620](https://arxiv.org/abs/2503.21620) (2025); [GUI-R1, arXiv 2504.10458](https://arxiv.org/abs/2504.10458) (2025) | RL kiểu R1 với reward theo luật cho dự đoán hành động. UI-R1 chỉ dùng 136 tác vụ cho mô hình 3B |
| RL | [UI-TARS-2, arXiv 2509.02544](https://arxiv.org/abs/2509.02544) (2025) | Multi-turn RL, môi trường lai GUI cộng file system và terminal. OSWorld 47.5, AndroidWorld 73.3, Online-Mind2Web 88.2 |
| RL | [AndroidWorld-Generalization, arXiv 2603.07432](https://arxiv.org/abs/2603.07432) (2026) | Cùng một thuật toán RL, lợi ích giảm dần khi đổi instance, template, rồi app (UI-TARS-7B-SFT: +17.5/+11.1/+4.2; Qwen3-VL-8B: +10.3/+7.4/+0). Mở hệ thống huấn luyện và weights |
| An toàn | [EIA, arXiv 2409.11295](https://arxiv.org/abs/2409.11295) (ICLR 2025) | Chèn phần tử ẩn vào web để lấy PII. ASR tới 70% với PII cụ thể, 16% với toàn bộ yêu cầu người dùng |
| An toàn | [Pop-up attacks, arXiv 2411.02391](https://arxiv.org/abs/2411.02391) (ACL 2025) | Pop-up đối kháng trên OSWorld và VisualWebArena: ASR trung bình 86%, tỷ lệ hoàn thành giảm 47% |
| An toàn | [LaSM, arXiv 2507.10610](https://arxiv.org/abs/2507.10610) (CVPR 2026) | Phòng thủ pop-up không cần huấn luyện bằng cách khuếch đại attention và MLP ở vài layer quan trọng. Abstract không ghi số cụ thể |
| An toàn | [OS-Harm, arXiv 2506.14866](https://arxiv.org/abs/2506.14866) (NeurIPS 2025 D&B Spotlight) | 150 tác vụ trên OSWorld, 3 loại: lạm dụng, prompt injection, mô hình tự làm sai. Judge tự động F1 0.76 và 0.79 so với người |
| An toàn | [OS-BLIND, arXiv 2604.10577](https://arxiv.org/abs/2604.10577) (2026) | 300 tác vụ với chỉ dẫn vô hại nhưng gây hại do ngữ cảnh. Phần lớn CUA có ASR trên 90%, Claude 4.5 Sonnet 73.0%, lên 92.7% trong hệ đa agent. Safety alignment chủ yếu kích hoạt ở vài bước đầu |
| Đa ngôn ngữ | [MPR-GUI, arXiv 2512.00756](https://arxiv.org/abs/2512.00756) (2025) | Môi trường căn chỉnh 6 ngôn ngữ (theo kết quả tìm kiếm: EN, ZH, FR, RU, JA và một ngôn ngữ nữa, không có tiếng Việt). Khoảng cách Anh với ngôn ngữ khác rõ nhất ở tác vụ cần suy luận. GUI-XLI tăng trung bình 6.5% |
| Đa ngôn ngữ | [PM4Bench, arXiv 2503.18484](https://arxiv.org/abs/2503.18484) (EMNLP 2026 Main) | 10 ngôn ngữ song song, có tiếng Việt. Có tác vụ MGUI (grounding GUI đa ngôn ngữ, 200 mẫu mỗi ngôn ngữ, theo bản HTML). OCR là nguyên nhân chính của chênh lệch giữa ngôn ngữ |
| Đa ngôn ngữ | [Urdu GUI grounding, arXiv 2611.20145](https://arxiv.org/abs/2611.20145) (2026) | Ranker văn bản 279M (mDeBERTa) chọn phần tử từ DOM đạt 73.4%, so với UI-TARS-2B 29.6% và Qwen2.5-VL-7B 23.7% zero-shot, trên 304 chỉ dẫn từ 6 trang tin Urdu |
| Benchmark tiếng Trung | [MobileBench-OL, arXiv 2601.20335](https://arxiv.org/abs/2601.20335) (2026) | 1.080 tác vụ trên 80 app Trung Quốc, môi trường thật. Cho thấy hướng "benchmark app bản địa" đã có ở tiếng Trung |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **AndroidWorld-Generalization, arXiv 2603.07432.** Mở hệ thống RL, công thức và weights cỡ 7–8B. Thang "khoảng cách ngữ cảnh" của bài là khung tự nhiên để thêm bậc "đổi ngôn ngữ giao diện" (GUI3).
2. **Urdu GUI grounding, arXiv 2611.20145.** Rẻ, làm được trên một GPU. Cách dựng test set (cấm domain test khỏi dữ liệu huấn luyện, tách nhánh referential) dùng lại được cho tiếng Việt (GUI1, GUI2).
3. **OS-BLIND, arXiv 2604.10577.** Phát hiện "safety chỉ kích hoạt ở vài bước đầu" là điểm xuất phát cho GUI5. Cần đọc toàn văn để biết bộ dữ liệu đã công bố chưa.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra: OpenReview API (`/notes/search`, venue `ICLR.cc/2027/Conference/Submission`), truy vấn đánh số ở mục C của [gaps.md](gaps.md). Chỉ đọc abstract. Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ẩn danh nên không ghi tác giả. Con số lấy từ abstract trên OpenReview.

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Đa ngôn ngữ | [PolyAgent: A Multilingual Benchmark for API-Driven Mobile Device Control](https://openreview.net/forum?id=r36NHd1ouP) | ICLR 2027 submission, đang review | Hơn 5.400 truy vấn do người bản ngữ kiểm, 6 ngôn ngữ đa dạng về loại hình (abstract không liệt kê), 47 API mobile, chạy trên ToolSandbox. Qwen giảm mạnh ở vài ngôn ngữ không phải tiếng Anh, Gemma ổn định hơn. Là điều khiển qua API, không qua màn hình |
| Đổi bối cảnh UI | [Can Agent Work for Everyone? Cross-User Reliability](https://openreview.net/forum?id=pGpgGywqhL) | ICLR 2027 submission, đang review | Cùng tác vụ, giao diện cá nhân hóa theo người dùng: subgoal thấp hơn 6.98–15.4 điểm, tới 22.0 điểm với mục tiêu lấy từ nội dung riêng. RePAIR (RL) +8.92 điểm Task SR trên người dùng chưa thấy |
| Injection | [CrossSurf: Cross-Surface Prompt Injection against Mobile GUI Agents](https://openreview.net/forum?id=n98bmSoIl0) | ICLR 2027 submission, đang review | Tách bước điều hướng (lệnh ngắn trên trường bị kiểm soát) khỏi mục tiêu tấn công (trang ngoài), benchmark 117 ca mobile |
| Injection, phương pháp đo | [What Do Attack-Success Rates Measure? A Matched-Sham Control](https://openreview.net/forum?id=9XsMGqMtoi) | ICLR 2027 submission, đang review | Ba nhánh: độc hại, sham (lệnh vô hại gửi cùng cách), sạch. Trên 57 ca VPI-Bench, lệnh sham được làm theo ở 52/114 hành động đầu sau khi thấy và 84/114 episode, so với 112/114 và 114/114 với lệnh độc. ASR đơn thuần không tách được "làm theo bất kỳ lệnh nào trên màn hình" |
| An toàn theo bước | [StepSafe: Learning Timely Intervention](https://openreview.net/forum?id=dUohJcw31i) | ICLR 2027 submission, đang review | Guardrail mức bước, thưởng hành động đúng giai đoạn: tiếp tục, hỏi lại, hoặc dừng trước khi hại không đảo ngược được. Youden's J 50.6 (4B) và 53.2 (8B) so với 46.2, trên 5 benchmark an toàn agent |
| Hành động không đảo ngược | [The Physical Search Fallacy: Exact-Effect Authorization](https://openreview.net/forum?id=IC2xFScUo4) | ICLR 2027 submission, đang review | Không cho phép hành động không đảo ngược tới khi bằng chứng chỉ còn một tác động vật lý khớp tác vụ. Trên 252 ca (filesystem, PostgreSQL, settings, browser): luật cũ gây 84 kết quả phá hủy, VBE+ 47, HypoProbe 0 quan sát được |
| Quyền và màn hình | [Grounding Is Not Authorization](https://openreview.net/forum?id=ZVm5YqO1RH) | ICLR 2027 submission, đang review | Màn hình liên quan làm tỷ lệ hỏi lại giảm từ 60–73% xuống 3–21%. AXIS-Core trên UI-Venus-1.5-8B: 98.5% độ đúng giữ lại, 0 hành động không an toàn trên 134 bản ghi nguy hiểm |
| Guardrail dự đoán | [SafePred](https://openreview.net/forum?id=BoNED9kGUf) | ICLR 2027 submission, đang review | Dùng world model dự đoán rủi ro ngắn và dài hạn (ví dụ xóa log làm mất khả năng audit) để chặn trước |
| Yêu cầu của chính người dùng | [SafeDroid: The Cost of Obedience](https://openreview.net/forum?id=xLPmPvbfVX) | ICLR 2027 submission, đang review | Khảo sát 2.240 người dùng: 11% thay đổi được yêu cầu bị coi là có hại. VLM tổng quát đạt trạng thái được yêu cầu ở 58.3% lượt, 93.6% trong số đó không nhận ra hậu quả |
| Grounding | [One Pixel Wider, a Different Click](https://openreview.net/forum?id=brgf3Wa1iv) | ICLR 2027 submission, đang review | Đổi kích thước screenshot 1 pixel có thể đổi phần tử được chọn; tỷ lệ đổi gần gấp đôi ở các "điểm chuyển" của tiền xử lý dynamic-resolution, trên 8 mô hình và 3 benchmark |
| Benchmark | [OSWorld 2.0](https://openreview.net/forum?id=ddJW429f5j) | ICLR 2027 submission, đang review | 108 workflow dài (trung vị khoảng 1.6 giờ người làm, trung bình 435 hành động với Claude Opus 5), có báo cáo an toàn riêng |

## Liên hệ với chủ đề khác
- [prompt-injection-agents](../../llm-security-privacy/prompt-injection-agents/README.md): injection qua văn bản và tool. Ở đây chỉ giữ injection bằng hình ảnh trên màn hình (pop-up, EIA) và rủi ro hành động trên OS.
- [rag-privacy](../../llm-security-privacy/rag-privacy/README.md): EIA lấy PII qua web agent; phần bí mật dữ liệu ghi ở đó.
- [terminal-task-synthesis](../terminal-task-synthesis/README.md) và [context-harness-engineering](../context-harness-engineering/README.md): UI-TARS-2 gộp GUI với terminal; OSWorld 2.0 cho thấy lỗi dài hạn giống lỗi harness (quên ràng buộc).
- [agent-memory](../agent-memory/README.md): workflow dài kiểu OSWorld 2.0 cần nhớ trạng thái ẩn qua nhiều bước.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): UI-R1, GUI-R1 dùng reward theo luật kiểu RLVR.
- [document-understanding](../../multimodal-lvlm/document-understanding/README.md) và [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): OCR tiếng Việt có dấu là nút thắt chung với grounding GUI.
- [vision-language-action](../../embodied-ai/vision-language-action/README.md): GUI-R1 tự gọi là "vision-language action model"; cùng bài toán ánh xạ quan sát sang hành động.
