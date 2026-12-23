---
title: "Chủ đề: Sinh unit test bằng LLM"
type: topic
topic: ai4se/llm-test-generation
status: active
owner:
date: 2026-12-22
---

# Sinh unit test bằng LLM

Dùng LLM để viết **unit test** (test cho từng hàm, lớp) hoặc test tái hiện lỗi, thay cho hoặc kết hợp với công cụ cổ điển như **search-based test generation** (sinh test bằng thuật toán tìm kiếm, ví dụ EvoSuite cho Java, Pynguin cho Python). Các khái niệm đo lường chính:
- **Coverage** (độ phủ): tỷ lệ dòng hay nhánh được test chạy qua. Dễ đo nhưng không nói test có bắt được lỗi không.
- **Mutation score** (điểm đột biến): cấy lỗi nhỏ vào code (tạo *mutant*), tính tỷ lệ mutant bị test "giết" (làm test fail). Gần với khả năng phát hiện lỗi thật hơn coverage.
- **Test oracle** (oracle kiểm tra): phần khẳng định kết quả đúng, thường là các *assertion*. Đây là chỗ khó: LLM hay viết assertion theo hành vi hiện tại của code, kể cả khi hành vi đó sai.
- **Fail-to-pass test**: test fail trên code lỗi và pass sau khi vá. Dùng trong SWT-bench để đánh giá agent viết test tái hiện issue.

Chủ đề **chưa có seed paper được phân tích kỹ**. Bản đồ dựng từ một lần tra ngày 2026-12-22, chủ yếu đọc abstract và snippet.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Kết hợp search + LLM | [CodaMosa, Lemieux et al., ICSE 2023](https://conf.researchr.org/details/icse-2023/icse-2023-technical-track/132/CodaMOSA-Escaping-Coverage-Plateaus-in-Test-Generation-with-Pre-trained-Large-Langua) ([PDF](https://microsoft.com/en-us/research/uploads/prod/2023/03/codamosa_icse23.pdf)) | Khi Pynguin bị chững coverage thì gọi Codex sinh test mẫu cho hàm ít được phủ. Trên 486 module Python: coverage cao hơn có ý nghĩa ở 173 và 279 module so với chỉ-search và chỉ-LLM |
| LLM thuần, vòng sửa lỗi | [TestPilot, Schäfer et al., IEEE TSE 2024, arXiv 2302.06527](https://arxiv.org/abs/2302.06527) | JavaScript, 25 package npm (1,684 hàm API), gpt-3.5-turbo: statement coverage trung vị 70.2%, branch 52.8%, so với 51.3% và 25.6% của Nessie |
| LLM thuần, vòng sửa lỗi | [ChatUniTest, Chen et al., FSE 2024 Demo, arXiv 2305.04764](https://arxiv.org/abs/2305.04764) | Java. Adaptive focal context (chọn ngữ cảnh đưa vào prompt) và vòng generation–validation–repair |
| Dẫn bằng coverage | [CoverUp, Altmayer Pizzorno & Berger, arXiv 2403.16218](https://arxiv.org/abs/2403.16218) | Đưa thông tin dòng/nhánh chưa phủ vào hội thoại với LLM. Coverage line+branch trung vị theo module 80% so với 47% của CodaMosa |
| Công nghiệp | [TestGen-LLM, Alshahwan et al. (Meta), FSE 2024, arXiv 2402.09171](https://arxiv.org/abs/2402.09171) | Mở rộng test Kotlin có sẵn qua chuỗi bộ lọc (build, pass ổn định, tăng coverage). Trên Reels/Stories: 75% build được, 57% pass ổn định, 25% tăng coverage; kỹ sư chấp nhận 73% đề xuất. Giả định test pass là đúng (không có oracle tự động) |
| Công nghiệp, dẫn bằng mutation | [ACH: Mutation-Guided LLM-based Test Generation at Meta, Foster et al., FSE Companion 2025, arXiv 2501.12862](https://arxiv.org/abs/2501.12862) | Sinh mutant từ mô tả vấn đề rồi sinh test giết mutant. 10,795 lớp Kotlin, 9,095 mutant, 571 test; 277 trong số đó sẽ bị loại nếu chỉ nhìn coverage. Agent phát hiện equivalent mutant: precision 0.79, recall 0.47 (0.95 và 0.96 sau tiền xử lý) |
| Benchmark | [TestGenEval, Jain et al., ICLR 2025, arXiv 2410.00752](https://arxiv.org/abs/2410.00752) | Dựng trên repo của SWE-bench: 68,647 test, 1,210 cặp code–test, 11 repo Python. Báo cáo cả coverage và mutation score |
| Coverage vs mutation | [MutGen: Mutation-Guided Unit Test Generation with a LLM, arXiv 2506.02954](https://arxiv.org/abs/2506.02954) | Nêu ví dụ bộ test 100% coverage nhưng mutation score chỉ 4%. Dùng phản hồi mutation để sinh test |
| Coverage vs mutation | [Class-level LLM test study, arXiv 2407.00225](https://arxiv.org/abs/2407.00225) (chưa xác minh tiêu đề) | Nhiều test pass nhắm vào interface hoặc hàm tầm thường, có trường hợp mutation score 0% |
| Oracle | [TOGLL, ICSE 2025, arXiv 2405.03786](https://arxiv.org/abs/2405.03786) | Fine-tune LLM sinh oracle, vượt TOGA trên lỗi thật Defects4J |
| Oracle | [Understanding LLM-Driven Test Oracle Generation, Bodicoat et al., arXiv 2601.05542](https://arxiv.org/abs/2601.05542) | Dùng GHRB (bug GitHub gần đây, hạn chế rò dữ liệu). Cách prompt ảnh hưởng hiệu quả oracle nhiều hơn việc chọn LLM |
| Agent viết test | [SWT-Bench, Mündler et al., NeurIPS 2024, arXiv 2406.12952](https://arxiv.org/abs/2406.12952) | Sinh test tái hiện issue (fail trước patch vàng, pass sau). Agent sửa code làm tốt hơn hệ thống chuyên sinh test. Lọc patch của SWE-Agent bằng test tự viết giúp precision tăng khoảng gấp đôi. Theo slide tác giả: 1,983 instance (Lite 276) |
| Agent viết test | [Otter, arXiv 2502.05368](https://arxiv.org/abs/2502.05368); [e-Otter++, arXiv 2508.06365](https://arxiv.org/abs/2508.06365) | Sinh test từ issue để kiểm patch. e-Otter++ dùng phản hồi thực thi, tự báo cáo 52.5% fail-to-pass trên SWT-bench Lite |
| Agent viết test | Echo, arXiv 2603.07326 (chưa xác minh tiêu đề) | Agent dùng code graph và phản hồi thực thi, tự báo cáo 66.28% trên SWT-Bench Verified |

## Gap và idea
- [gaps.md](gaps.md)
- Chưa có idea.

## Ứng viên seed paper
1. **TestGenEval (ICLR 2025)**: benchmark mở, có sẵn cả coverage và mutation score, dựng trên repo SWE-bench nên nối thẳng với gap nhiễm dữ liệu (TG2).
2. **SWT-Bench (NeurIPS 2024)**: nền cho hướng agent viết test, cầu nối với chủ đề benchmark SWE agent.
3. **ACH (Meta, FSE Companion 2025)**: hướng mutation-guided ở quy mô công nghiệp, nhưng dùng dữ liệu nội bộ; đáng phân tích để tái lập bằng dữ liệu mở (TG4).

## Liên hệ với chủ đề khác
- [swe-agent-benchmarks](../swe-agent-benchmarks/README.md): test sinh bằng LLM là công cụ để phát hiện test yếu (UTBoost, PatchDiff).
- [llm-vulnerability-detection](../llm-vulnerability-detection/README.md): test bảo mật và test khai thác (PoC) để kiểm bản vá lỗ hổng.
- [ai-code-review](../ai-code-review/README.md): reviewer hay đòi bổ sung test; test sinh tự động là một loại đề xuất review.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): mutation score và fail-to-pass là reward kiểm chứng được.
- [synthetic-data](../../data-centric-ai/synthetic-data/README.md): test sinh tự động là một dạng dữ liệu tổng hợp để huấn luyện mô hình code.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions, ARR tháng 8 và tháng 10/2026 (chỉ bài API trả về công khai), arXiv API (bài nộp từ 2026-09-15, đọc cả trường comment). Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ICLR ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract. Truy vấn ghi ở mục C của [gaps.md](gaps.md).

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Oracle: khóa hành vi lỗi | [On the Risks of using LLM-Generated Tests for Regression Testing, arXiv 2610.11835](https://arxiv.org/abs/2610.11835) | arXiv 2026-10, chưa thấy venue | Sinh regression test cho 145 PR đã merge của SciPy, Qiskit, pandas. 8%–17% test là *fault-enforcing* (khẳng định hành vi lỗi), chỉ 2.4%–4.8% làm lộ lỗi. Sau nhiều commit, 83%–91% test fault-enforcing vẫn còn và vẫn pass; bộ test của developer chỉ bắt được 14%–30% số lỗi bị "khóa" |
| Benchmark: bộ test từ đặc tả | [TestSuiteBench](https://openreview.net/forum?id=OFDY4zCy5b) | ICLR 2027 submission, đang review | 165 ứng dụng mã nguồn mở, mỗi cái có đặc tả, bản cài đặt và bộ test tham chiếu, trung bình 74 mutant sinh từ từng yêu cầu. Agent mạnh nhất vẫn dưới 60% mutation score dù 88% test của chúng pass trên bản tham chiếu; trong khi code sinh từ cùng đặc tả pass 82% test tham chiếu |
| Đánh giá test: nhiều lời giải | [TestPrism, arXiv 2610.12289](https://arxiv.org/abs/2610.12289) | arXiv 2026-10, chưa thấy venue | 300 task, 3000 bản cài đặt (nửa đúng nửa sai). Metric Joint Success Function đòi test fail ở trạng thái đầu, nhận mọi bản đúng, loại mọi bản sai: chỉ 28.00%, so với 59.67% khi chấm theo một lời giải tham chiếu |
| Đánh giá test: phân biệt patch | [SWEPatchTest](https://openreview.net/forum?id=so4DHZgiyi) (cũng là [arXiv 2610.18004](https://arxiv.org/abs/2610.18004)) | ICLR 2027 submission, đang review; bản arXiv không ghi venue | 619 task, 82,579 patch ứng viên. Joint Validation Rate tốt nhất 9.21% dù tái hiện được 59.29%. Dùng điểm validation để chọn dữ liệu SFT, JVR tăng khoảng ba lần |
| Agent viết test tái hiện: đa ngôn ngữ | [Multi-SWT-Bench](https://openreview.net/forum?id=gcpWySPzvc) (cũng là [arXiv 2609.34752](https://arxiv.org/abs/2609.34752)) | ICLR 2027 submission, đang review; bản arXiv không ghi venue | 1,963 instance, 8 ngôn ngữ. Với mọi phương pháp (MSWE-agent, MOpenHands, Codex, Claude Code) và mọi LLM, success rate trên Python cao hơn trung bình, trên C++ thấp hơn: đánh giá chỉ trên Python cho bức tranh quá lạc quan |
| Test tái hiện: độ chặt | [Beyond Fail-to-Pass: Iterative Hardening of Co-Generated Bug Reproduction Tests and Fixes](https://openreview.net/forum?id=udaDJMHDwy) | ICLR 2027 submission, đang review | Mutation Patch Evaluation (MPE) phân biệt test chặt và test lỏng; lợi ích cho sửa lỗi tập trung ở nhóm test chặt. Chỉ ra *error coupling*: test sinh ra chấp nhận patch sai do cùng hệ thống sinh. Vòng làm cứng test bằng biến thể đột biến của patch: 69.4% Resolved trên SWE-bench Verified |
| RL cho agent viết test | [Patches Hide Tests to Write (SWE-Flip)](https://openreview.net/forum?id=Ze6gLD2MEO) | ICLR 2027 submission, đang review | Đảo vai patch và test trong instance sửa issue để có 30,605 task sinh test fail-to-pass (23,520 qua audit verifier). Test phải fail cả trên snapshot có patch bị làm hỏng và pass trên bản viết lại giữ hành vi. 40 bước RL chung hai tác vụ: Qwen3.5-9B từ 48.2% lên 55.0% (SWE-bench Verified), từ 38.5% lên 44.5% (TDD-Bench Verified) |
| RL cho agent viết test | [ExecCritic](https://openreview.net/forum?id=9EZGmEIfiN) | ICLR 2027 submission, đang review | Tách agent viết test và agent sửa code, test bị đóng băng. Test kém làm hại: test của Test agent gốc kéo resolved rate từ 61.2% xuống 57.3%. Hậu huấn luyện riêng vai trò đưa Base-to-Gold của Test agent (Qwen-3.5-35B-A3B) từ 22.2% lên 62.2%; ghép hai agent đạt 72.6% |
| Agent viết test tái hiện | [Beyond Full-Trajectory Imitation (LoEC)](https://openreview.net/forum?id=ezmbV0t3L4) | ICLR 2027 submission, đang review | Chỉ dùng giám sát của expert ở trạng thái agent học trò bị kẹt. SWT-Bench Verified Pass@1 từ 21.11% lên 32.24% sau một vòng, 35.06% sau hai vòng; giảm hơn 91% token giám sát so với behavior cloning toàn trajectory |
| Sinh test có ràng buộc kích thước | [Small but Mighty (TeSearch)](https://openreview.net/forum?id=KILO5eVpqf) | ICLR 2027 submission, đang review | Tìm kiếm tiến hóa quality–diversity (MAP-Elites) tối ưu đồng thời coverage, mutation score và kích thước bộ test. Trên 129 module TestGenEval với ba LLM, đạt hypervolume cao hơn với bộ test nhỏ hơn rõ |
| Độ phủ có được kiểm không | [Covered Is Not Checked, arXiv 2610.33708](https://arxiv.org/abs/2610.33708) | arXiv 2026-10, chưa thấy venue | Không phải bài LLM; đo xem nhánh được phủ có thật sự được assertion kiểm. 11 dự án Java, 51,382 kết quả nhánh: 18% có thể đổi mà không test nào fail |
| Cấu hình sinh test | [Think harder, not hotter?, arXiv 2612.25263](https://arxiv.org/abs/2612.25263) | arXiv 2026-12, chưa thấy venue | 41,730 lần sinh cho 107 bug BugsInPy, sáu mô hình. Temperature ít ảnh hưởng; mức reasoning cao nhất cải thiện cả sáu chỉ số trên 3/4 mô hình và nhân khả năng phát hiện lỗi (strict) lên 1.8–4.2 lần |
