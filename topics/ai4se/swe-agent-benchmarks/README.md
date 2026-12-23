---
title: "Chủ đề: Benchmark cho SWE agent (SWE-bench và các biến thể)"
type: topic
topic: ai4se/swe-agent-benchmarks
status: active
owner:
date: 2026-12-22
---

# Benchmark cho SWE agent

**SWE agent** (software engineering agent, agent tự sửa code trong một repository thật) thường được đo bằng bài toán **issue resolution** (giải quyết issue): cho mô tả một issue GitHub và mã nguồn repo, agent phải sinh **patch** (bản vá) sao cho các test ẩn chuyển từ fail sang pass (*FAIL_TO_PASS*) mà không làm hỏng test cũ (*PASS_TO_PASS*). SWE-bench (2023) là khuôn gốc. Sau đó có nhiều biến thể: Verified (lọc thủ công), Multimodal (issue có ảnh), Multilingual / Multi-SWE-bench (ngoài Python), Live và rebench (liên tục lấy task mới), Pro (task dài, có tập riêng tư).

Chủ đề này tập trung vào **phía benchmark**: benchmark có đo đúng năng lực không. Ba nhóm vấn đề validity (tính hợp lệ của phép đo) chính:
- **Solution leakage** (rò lời giải): lời giải hoặc gợi ý nằm sẵn trong issue hay comment.
- **Weak tests** (test yếu): test không đủ chặt nên patch sai vẫn pass; ngược lại, **overspecified tests** (test đòi chi tiết mà issue không nói) làm patch đúng bị đánh trượt.
- **Contamination** (nhiễm dữ liệu): repo và lời giải nằm trong dữ liệu huấn luyện, mô hình "nhớ" thay vì suy luận.

Phần thiết kế harness (vòng lặp agent, tool, compaction) và ảnh hưởng của nó lên điểm số **không** nằm ở đây, xem [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md).

Chủ đề **chưa có seed paper được phân tích kỹ**. Bản đồ dựng từ một lần tra ngày 2026-12-22 (web search và mở trang arXiv), chủ yếu đọc abstract. Một số con số khác nhau giữa các phiên bản arXiv, được ghi cả hai.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Gốc | [SWE-bench, Jimenez et al., ICLR 2024, arXiv 2310.06770](https://arxiv.org/abs/2310.06770) | 2,294 task từ issue và PR thật của 12 repo Python. Kèm tập train và mô hình SWE-Llama |
| Gốc | [SWE-bench Verified (swebench.com, hợp tác với OpenAI)](https://swebench.com/verified) | Tập con 500 task được người duyệt: mô tả rõ, test đúng, giải được |
| Biến thể | [SWE-bench Multimodal, Yang et al., ICLR 2025, arXiv 2410.03859](https://arxiv.org/abs/2410.03859) | Bug trong phần mềm JavaScript có yếu tố hình ảnh. Số task không khớp giữa các nguồn: PDF ghi 617, bản HTML ghi 619, trang swebench.com ghi 517. SWE-agent giải 12% so với 6% của hệ thống kế tiếp |
| Biến thể | [Multi-SWE-bench, Zan et al., NeurIPS 2025 D&B, arXiv 2504.02605](https://arxiv.org/abs/2504.02605) | 7 ngôn ngữ (Java, TS, JS, Go, Rust, C, C++). Abstract arXiv ghi 1,632 instance; trang poster NeurIPS ghi 2,132. Mô hình tốt ở Python nhưng tổng quát hóa kém sang ngôn ngữ khác |
| Biến thể chống nhiễm | [SWE-bench-Live, NeurIPS 2025, arXiv 2505.23419](https://arxiv.org/abs/2505.23419) | Pipeline tự động tạo task và môi trường Docker. Bản đầu 1,319 task / 93 repo; trang NeurIPS ghi 1,890 task / 223 repo. Điểm thấp hơn rõ so với SWE-bench, gợi ý overfit benchmark tĩnh |
| Biến thể chống nhiễm | [SWE-rebench, Badertdinov et al., NeurIPS 2025 D&B, arXiv 2505.20411](https://arxiv.org/abs/2505.20411) | 21,336 task từ 3,468 repo, leaderboard liên tục và đã khử nhiễm. Một số mô hình có điểm Verified có thể bị thổi phồng do nhiễm |
| Biến thể khó | [SWE-Bench Pro, Deng et al., ICML 2026, arXiv 2509.16941](https://arxiv.org/abs/2509.16941) | 1,865 bài từ 41 repo, có tập public, held-out và commercial. Bản v1: GPT-5 cao nhất 23.3% Pass@1; bản v2 / ICML: dưới 45% ở tập public, dưới 20% ở tập riêng |
| Validity: leakage, test yếu | [SWE-Bench+, arXiv 2410.06992](https://arxiv.org/abs/2410.06992) | Abstract v2: 32.67% patch "thành công" là gian lận (lời giải có sẵn trong issue/comment), 31.08% đáng ngờ do test yếu. Một bản khác (kho YorkSpace) ghi 33.47% và 24.70%; cần đối chiếu bản cuối |
| Validity: test yếu | [UTBoost, Yu et al., ACL 2025, arXiv 2506.09289](https://arxiv.org/abs/2506.09289) | Sinh thêm test bằng LLM: 36 task có test không đủ; 28.4% patch ở Lite và 15.7% ở Verified là sai; ảnh hưởng 40.9% (Lite) và 24.4% (Verified) mục leaderboard |
| Validity: test yếu | [Are "Solved Issues" Really Solved Correctly?, Wang, Pradel, Liu, ICSE 2026, arXiv 2503.15223](https://arxiv.org/abs/2503.15223) | 7.8% patch được tính là đúng dù fail bộ test của dev, vì chỉ chạy test file trong PR. Đề xuất PatchDiff (differential testing, so hành vi hai patch bằng test sinh ra) |
| Validity: test quá chặt | [Spec-Test Coverage Gap, Aggarwal & Hu, arXiv 2611.31839](https://arxiv.org/abs/2611.31839) | Hai LLM judge gắn cờ task overspecified: 23% của 500 task Verified, 35% của 731 task Pro public. Nới test thì 61% patch fail trên task bị gắn cờ lại pass; resolve rate tăng tới 12 điểm |
| Contamination | [The SWE-Bench Illusion, Liang et al., arXiv 2506.12286](https://arxiv.org/abs/2506.12286) (listing NeurIPS 2025) | o3 đoán đúng file cần sửa tới 76% chỉ từ issue, không có repo; với repo ngoài SWE-bench giảm còn tới 53%. Coi là dấu hiệu nhớ, chưa phải bằng chứng |
| Contamination | [Does SWE-Bench-Verified Test Agent Ability or Model Memory?, Prathifkumar et al., arXiv 2512.10218](https://arxiv.org/abs/2512.10218) | Hai mô hình Claude tìm file liên quan tốt hơn khoảng 3 lần trên Verified so với BeetleBox và SWE-rebench |
| Thực tiễn | [OpenAI: Why we no longer evaluate SWE-bench Verified (2026)](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) | Ngừng báo cáo Verified vì nhiễm và test lỗi, khuyến nghị dùng SWE-bench Pro (đọc qua snippet, chưa mở trang) |

## Gap và idea
- [gaps.md](gaps.md)
- Chưa có idea.

## Ứng viên seed paper
1. **SWE-Bench+ (arXiv 2410.06992)**: định nghĩa rõ hai loại lỗi (leakage, test yếu) và có công cụ đi kèm. Số liệu khác nhau giữa các phiên bản nên cần đọc toàn văn để chốt.
2. **Are "Solved Issues" Really Solved Correctly? (ICSE 2026)**: phương pháp PatchDiff tái lập được bằng mô hình mở, là nền cho gap SB1.
3. **The SWE-Bench Illusion (arXiv 2506.12286)**: probe nhiễm dữ liệu rẻ (không cần chạy agent), dễ mở rộng sang mô hình mở (gap SB2).

## Liên hệ với chủ đề khác
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): ảnh hưởng của harness lên điểm SWE-bench. Ở đây chỉ bàn phép đo.
- [llm-test-generation](../llm-test-generation/README.md): UTBoost, PatchDiff và SWT-bench đều dùng test sinh bằng LLM để kiểm tra patch.
- [llm-vulnerability-detection](../llm-vulnerability-detection/README.md): patch "đúng" theo test vẫn có thể mở lỗ hổng bảo mật.
- [ai-code-review](../ai-code-review/README.md): review patch của agent là một bộ lọc ngoài test.
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): STCG dùng LLM judge để gắn cờ task lỗi.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): SWE-rebench và Multi-SWE-RL là dữ liệu cho RL; test yếu nghĩa là reward bị hack được.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions (venueid `ICLR.cc/2027/Conference/Submission`), ARR tháng 8 và tháng 10/2026 (chỉ những bài API trả về công khai), và arXiv API (bài nộp từ 2026-09-15, đọc cả trường comment). Các bài dưới đây **chưa qua bình duyệt, kết quả và số liệu có thể đổi** ở bản cuối. Bài ICLR ẩn danh nên không ghi tác giả. Mọi số liệu lấy từ abstract. Truy vấn cụ thể ghi ở mục C của [gaps.md](gaps.md).

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Validity: rò lời giải, oracle yếu | [Fails Before Repair Is Not Enough: Auditing the Validity of Executable Repair Benchmarks](https://openreview.net/forum?id=4ip2kwi9SM) | ICLR 2027 submission, đang review | Bộ 81 task sửa lỗi Verilog, ba công cụ kiểm validity áp được cho mọi benchmark sửa lỗi chạy được. 89.5% task có lời giải nằm sẵn trong input; bỏ đi thì mô hình 1.5B mất 16.9 điểm pass@1, bốn mô hình API thay đổi từ −0.6 đến 3.3 điểm. Testbench chỉ bắt 61.6% mutant (RTLLM 52.9%, VerilogEval 91.8%). Không làm trên SWE-bench |
| Validity: shortcut của agent | [HackDetect: Benchmark Validity in the Age of Agentic AI](https://openreview.net/forum?id=LBOKEpNNaD) | ICLR 2027 submission, đang review | Audit hậu kiểm bằng LLM judge: benchmark có lộ shortcut không (Exposure), agent có dùng không (Engagement), điểm có sai lệch không (Mislead). 1,404 record từ 11 benchmark agent; agent dùng shortcut ở 67.0% trace Frontier Science; năm ca chênh điểm 0.60–1.00 giữa có và không có shortcut |
| Validity: đặc tả quá chi tiết | [Between Spoilers and Guesswork, arXiv 2610.22760](https://arxiv.org/abs/2610.22760) | arXiv 2026-10, chưa thấy venue (comment chỉ ghi link code) | Gợi ý lấy từ ground truth để chữa under-specification trong SWE-bench Pro, FEA-bench, Doc2Feat-bench, Multi-SWE-bench gây over-specification ("spoiler"). Thử nhiều mức đặc tả, đề xuất cách viết gợi ý tối giản. Abstract không ghi số |
| Validity: test yếu, đa ngôn ngữ | [SWEPatchTest](https://openreview.net/forum?id=so4DHZgiyi) (cũng là [arXiv 2610.18004](https://arxiv.org/abs/2610.18004)) | ICLR 2027 submission, đang review; bản arXiv không ghi venue | 619 task từ SWE-bench Pro, SWE-bench Multilingual, DeepSWE và 82,579 patch ứng viên từ trajectory agent. Joint Validation Rate (JVR) đòi đồng thời tái hiện lỗi, nhận patch đúng, loại patch sai: cấu hình tốt nhất chỉ 9.21% JVR dù tái hiện được 59.29% task |
| Validity: nhãn từ test sinh | [Generated-Test Discrepancy Labels Measure Test Defects, Not Patch Defects](https://openreview.net/forum?id=jS81UjcuoC) | ARR Aug 2026 submission (công khai trên OpenReview) | Kiểm lại cách gắn nhãn "patch sai" bằng test do LLM sinh (kiểu UTBoost, PatchDiff). Chạy bundle test trên patch tham chiếu của maintainer ở 270 instance: 26/119 bundle qua (validity 0.218); không instance nào trong 91 instance bị gắn cờ còn đứng, so với 26/28 ở nhóm đối chứng. Đề nghị mọi giao thức có nhánh đối chứng gold patch |
| Contamination | [Detecting Functional Memorization in Code Language Models](https://openreview.net/forum?id=oNRr3O4ZbT) | ICLR 2027 submission, đang review | So mô hình đích (đã thấy code) với mô hình tham chiếu (chưa thấy) bằng test chức năng do agent sinh. 4 mô hình mở, 5 ngôn ngữ: 0.3–3.4% hàm bị "nhớ chức năng" mà metric so văn bản không thấy; LLM judge đạt TPR 68% tại FPR 1%. Không làm trên SWE-bench |
| Xếp hạng | [Pairwise Order Stability on SWE-bench Verified](https://openreview.net/forum?id=4y2KvP4v7b) | ICLR 2027 submission, đang review | Dùng kết quả từng task của 174 submission công khai trên Verified. Thứ tự giữa hai hệ thống cách nhau dưới 2 điểm dễ vỡ khi lấy tập con hoặc chạy lại; tập task rút gọn giữ thứ tự kém. Đưa công thức xấp xỉ cho khoảng cách nhỏ nhất benchmark phân giải được |
| Xếp hạng | [How Much of Agent-Benchmark Progress Is Certifiable?, arXiv 2612.36344](https://arxiv.org/abs/2612.36344) | arXiv 2026-12, chưa thấy venue | Tính "chi phí chọn lọc" bằng bit. Điểm tốt nhất trên Verified tăng 74.8 điểm; 61.9 điểm sống sót qua 15.0 bit chọn lọc. Với claim "tốt hơn trên repo mới", 12 repo của Verified chỉ trả được tối đa 7.7 bit; trên SWE-bench Multilingual (41 repo) có 11/91 cặp được chứng nhận |
| Tập con, độ khó | [swespoke](https://openreview.net/forum?id=Bu7ASAijFF) | ICLR 2027 submission, đang review | Người dùng khai báo thuộc tính task, hệ thống dựng benchmark theo yêu cầu kèm môi trường và test. Chỉ số độ khó TDI: pass rate trung bình của agent từ 68% xuống 46% trên 10% task TDI xếp khó nhất. Tạo task nhanh 7.27–12.48×, giảm chi phí LLM 2.39–4.85× |
| Ngoài pass/fail: hiệu năng | [SWE-PACE](https://openreview.net/forum?id=SNVMUScyGl) | ARR Oct 2026 submission (công khai trên OpenReview) | 143 ca trong đó nhiều patch đúng có hiệu năng khác nhau có ý nghĩa thống kê. Xếp hạng theo hiệu năng patch không khớp xếp hạng theo resolve rate. Kế tiếp nghiên cứu thực nghiệm [arXiv 2610.13563](https://arxiv.org/abs/2610.13563) (arXiv 2026-10, chưa thấy venue; 262 ca có ít nhất hai lời giải đúng) |
| Ngoài pass/fail: chất lượng code | [SWE-Quality](https://openreview.net/forum?id=Nkw7Oa9S9R) | ICLR 2027 submission, đang review | 72 metric tĩnh trên 3,402 completion của 26 mô hình (DeepSWE v1.1). Chỉ số học từ các metric tái tạo 78% thứ tự cặp do ba LLM judge đồng thuận, Spearman ρ = 0.88 khi xếp hạng mô hình |
| Ngoài pass/fail: chất lượng code | [Same Issues, Different Fixes, arXiv 2612.23351](https://arxiv.org/abs/2612.23351) | arXiv 2026-12, chưa thấy venue | 704 cặp patch LLM và patch người trên ba repo Python của SWE-Bench Pro: patch LLM thêm cyclomatic complexity, nhiều unused import và bắt exception quá rộng hơn, dù qua cùng bộ test |

Thấy nhưng không đưa vào bảng vì **không còn ở giai đoạn review**: BenchChecker ([arXiv 2610.19447](https://arxiv.org/abs/2610.19447), comment ghi đã đăng ở USENIX Security 2026), bài audit leaderboard [arXiv 2610.05830](https://arxiv.org/abs/2610.05830) (journal_ref ghi NeurIPS 2026 Workshop LCFM), Senior SWE-bench ([arXiv 2612.35119](https://arxiv.org/abs/2612.35119), comment ghi "Published as a conference paper at ICLR 2027", trong khi trên OpenReview venueid vẫn là Submission; chưa đối chiếu được).
