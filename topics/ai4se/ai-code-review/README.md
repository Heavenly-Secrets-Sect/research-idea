---
title: "Chủ đề: Code review tự động bằng LLM"
type: topic
topic: ai4se/ai-code-review
status: active
owner:
date: 2026-12-22
---

# Code review tự động bằng LLM

**Code review** (rà soát code) là bước người khác đọc một thay đổi (diff, pull request) trước khi merge. **Automated code review** dùng mô hình để làm một phần việc này, thường chia thành ba tác vụ (theo cách chia của CodeReviewer, 2022):
- **Quality estimation** (ước lượng chất lượng): thay đổi này có cần comment không.
- **Review comment generation** (sinh comment review): viết comment chỉ ra vấn đề ở một dòng hay một đoạn (hunk).
- **Code refinement** (sửa theo review): sinh code đã sửa theo comment.

Từ 2024, trọng tâm chuyển từ mô hình huấn luyện riêng sang **code review agent** (CRA, agent review tự động trên PR) dùng LLM lớn, triển khai trong công ty và trên GitHub. Câu hỏi chính bây giờ là **comment có được chấp nhận không**: đo bằng tỷ lệ comment dẫn tới thay đổi code (*resolution / adoption rate*), khảo sát người dùng, hoặc ảnh hưởng lên thời gian xử lý PR. Đo bằng BLEU (so khớp n-gram với comment người viết) bị coi là không đủ, vì cùng một vấn đề có nhiều cách viết comment.

Chủ đề **chưa có seed paper được phân tích kỹ**. Bản đồ dựng từ một lần tra ngày 2026-12-22, chủ yếu đọc abstract và snippet. Các số liệu triển khai trong công ty là do tác giả tự báo cáo trong bối cảnh riêng, không so trực tiếp được với nhau.

## Bản đồ công trình liên quan

| Nhánh | Công trình | Ý chính (theo abstract) |
|---|---|---|
| Nền (trước LLM lớn) | [CodeReviewer, Li et al., ESEC/FSE 2022, arXiv 2203.09095](https://arxiv.org/abs/2203.09095) | Mô hình pre-train cho review, dữ liệu 9 ngôn ngữ, định nghĩa 3 tác vụ và bộ benchmark được dùng rộng rãi nhất về sau |
| Fine-tune LLM | [LLaMA-Reviewer, ISSRE 2023, arXiv 2308.11148](https://arxiv.org/abs/2308.11148) | PEFT (parameter-efficient fine-tuning, chỉ huấn luyện dưới 1% tham số) trên LLaMA 6.7B ngang các mô hình chuyên review |
| Chất lượng dữ liệu | [Too Noisy To Learn, Liu, Lin, Thongtanunam, MSR 2025, arXiv 2502.02757](https://arxiv.org/abs/2502.02757) | Dữ liệu comment review có nhiều nhiễu; dùng LLM lọc, mô hình huấn luyện trên dữ liệu sạch sinh comment có thông tin và liên quan hơn |
| Benchmark có ngữ cảnh | [CodeFuse-CR-Bench, arXiv 2509.14856](https://arxiv.org/abs/2509.14856) | Review đầu-cuối ở mức repo Python: 601 instance, 70 project. Không LLM nào trội ở mọi khía cạnh |
| Benchmark có ngữ cảnh | [ContextCRBench, arXiv 2511.07017](https://arxiv.org/abs/2511.07017) | 67,910 mục giàu ngữ cảnh; 3 tác vụ: đánh giá hunk, định vị lỗi theo dòng, sinh comment theo dòng |
| Benchmark có ngữ cảnh | [AACR-Bench, arXiv 2601.19494](https://arxiv.org/abs/2601.19494) | Đa ngôn ngữ, mức repo; chỉ ra benchmark kiểu CodeReviewer chỉ có cặp diff–comment, thiếu ngữ cảnh repo |
| Công nghiệp | [AutoCommenter (Google), AIware 2024, arXiv 2405.13565](https://arxiv.org/abs/2405.13565) | LLM học và nhắc best practice (C++, Java, Python, Go), triển khai cho hàng chục nghìn developer; bài học khi triển khai |
| Công nghiệp | [RevMate, user study tại Mozilla và Ubisoft, arXiv 2411.07091](https://arxiv.org/abs/2411.07091) (chưa xác minh tiêu đề) | Reviewer chấp nhận 8.1% (Mozilla) và 7.2% (Ubisoft) comment do LLM sinh; thêm 23% và 28.3% được đánh giá là hữu ích. Comment về refactoring được chấp nhận nhiều hơn comment về chức năng |
| Công nghiệp | [Automated Code Review In Practice, arXiv 2412.18531](https://arxiv.org/abs/2412.18531) | Công cụ dựa trên Qodo PR Agent, 238 người dùng ở 10 project. Đa số thấy chất lượng code cải thiện nhẹ |
| Công nghiệp | [BitsAI-CR (ByteDance), arXiv 2501.15134](https://arxiv.org/abs/2501.15134) | Hơn 12,000 người dùng hằng tuần; đề xuất metric Outdated Rate làm đại diện cho mức chấp nhận |
| Công nghiệp | [RovoDev Code Reviewer (Atlassian), ICSE 2026 SEIP, arXiv 2601.01129](https://arxiv.org/abs/2601.01129) | Đánh giá trực tuyến một năm: 38.70% comment dẫn tới sửa code; thời gian chu kỳ PR giảm 30.8%; số comment do người viết giảm 35.6% |
| Mã nguồn mở, GitHub | [Does AI Code Review Lead to Code Changes?, arXiv 2508.18771](https://arxiv.org/abs/2508.18771) | 16 GitHub Action review dùng GenAI; bản đầu phân tích hơn 22,000 comment ở 178 repo, so với comment của người |
| Mã nguồn mở, GitHub | [From Industry Claims to Empirical Reality, Chowdhury et al., MSR 2026, arXiv 2604.03196](https://arxiv.org/abs/2604.03196) | 3,109 PR: PR chỉ có CRA review merge 45.20%, thấp hơn 23.17 điểm so với PR chỉ có người review (68.37%). 12/13 CRA có tỷ lệ "signal" trung bình dưới 60% |
| Mã nguồn mở, GitHub | [Human-AI Synergy in Agentic Code Review, Zhong et al., arXiv 2603.15911](https://arxiv.org/abs/2603.15911) | 278,790 hội thoại review, 300 project. Đề xuất của AI được áp dụng ít hơn có ý nghĩa so với của người; hơn một nửa đề xuất không áp dụng là sai hoặc được dev sửa cách khác; đề xuất AI được áp dụng làm code phức tạp hơn |

## Gap và idea
- [gaps.md](gaps.md)
- Chưa có idea.

## Ứng viên seed paper
1. **Human-AI Synergy in Agentic Code Review (arXiv 2603.15911)**: dữ liệu GitHub công khai, quy mô lớn, có tín hiệu "áp dụng hay không" làm nhãn thật cho gap CR1 và CR2.
2. **From Industry Claims to Empirical Reality (MSR 2026)**: định nghĩa signal-to-noise cho comment của CRA, dựng trên dataset AIDev công khai.
3. **Too Noisy To Learn (MSR 2025)**: cho thấy nhiễu dữ liệu quyết định chất lượng sinh comment; nền cho hướng huấn luyện mô hình mở nhỏ.

## Liên hệ với chủ đề khác
- [llm-as-judge](../../llm-evaluation/llm-as-judge/README.md): chấm comment review bằng LLM thay cho BLEU (gap CR1).
- [hallucination-detection](../../llm-factuality/hallucination-detection/README.md): comment review sai hoặc bịa là một dạng hallucination.
- [llm-vulnerability-detection](../llm-vulnerability-detection/README.md): review tập trung bảo mật.
- [swe-agent-benchmarks](../swe-agent-benchmarks/README.md): PR do agent viết được agent review là vòng lặp AI–AI cần đo.
- [llm-test-generation](../llm-test-generation/README.md): đề xuất thêm test là một loại comment review.
- [context-harness-engineering](../../llm-agents/context-harness-engineering/README.md): CRA là một harness; ngữ cảnh repo đưa vào quyết định chất lượng comment.

## Bài đang review (cuối 2026–2027, tra 2026-12-23)

Nguồn đã tra ngày 2026-12-23: OpenReview API (`/notes/search`) cho ICLR 2027 submissions, ARR tháng 8 và tháng 10/2026 (chỉ bài API trả về công khai), arXiv API (bài nộp từ 2026-09-15, đọc cả trường comment). Các bài dưới đây **chưa qua bình duyệt, kết quả có thể đổi**. Bài ICLR ẩn danh nên không ghi tác giả. Số liệu lấy từ abstract. Truy vấn ghi ở mục C của [gaps.md](gaps.md).

| Nhánh | Công trình | Trạng thái | Ý chính theo abstract |
|---|---|---|---|
| Dữ liệu huấn luyện có kiểm chứng | [Lego-Review](https://openreview.net/forum?id=NHIvVFCBol) (cũng là [arXiv 2612.00862](https://arxiv.org/abs/2612.00862), tên "LegoReview") | ICLR 2027 submission, đang review; bản arXiv không ghi venue | Dùng lịch sử PR (thảo luận, sửa code) làm tín hiệu kiểm chứng ngầm: mỗi finding được gắn nhãn supported, opposed hoặc uncertain. Từ 556k PR ra 168k task review ở 8 ngôn ngữ và 60k trajectory đã kiểm. F1 trên Lego-Review-Bench từ 5.7 lên 43.1 với 1k trajectory và 56.1 với 60k |
| Chấm comment: đúng hay sai kỹ thuật | [CRJudgeBench](https://openreview.net/forum?id=Hup0UbFaBL) (cũng là [arXiv 2609.37216](https://arxiv.org/abs/2609.37216)) | ICLR 2027 submission, đang review; comment arXiv ghi "Under review at ICLR 2027" | 1,199 instance từ PR thật và nhiễu do chuyên gia kiểm, gồm comment đáng tin và comment "nghe hợp lý nhưng sai". Judge dạng agent Sentinel (từ Qwen3-Coder-30B-A3B-Instruct) đạt 76.60% accuracy trên 359 instance test, hơn GLM-5.3 6.13 điểm và hơn mô hình gốc 19.78 điểm |
| Benchmark từ hành vi developer | [CodeReviewBench, arXiv 2611.26942](https://arxiv.org/abs/2611.26942) | arXiv 2026-11, chưa thấy venue | Coi gợi ý của bot là hữu ích nếu developer làm theo. Khai thác hằng ngày từ GitHub event stream: hơn 500K PR đã có phán quyết, 18 công cụ. Đối chiếu với một benchmark offline độc lập: hai bên đồng ý về thứ hạng precision |
| Benchmark lỗi đã biết | [CR-Bench-v2, arXiv 2611.02566](https://arxiv.org/abs/2611.02566) | arXiv 2026-11, chưa thấy venue | Biến issue SWE-Bench thành task review PR có đủ ngữ cảnh repo: 584 instance, tập con 174 instance từ SWE-Bench Verified. Hai metric: Known-Defect Detection Rate và Usefulness Rate. Đánh giá tám agent review trên bốn backbone và Gemini Code Assist |
| Nêu vấn đề và giải quyết | [FineCR, arXiv 2612.01019](https://arxiv.org/abs/2612.01019) | arXiv 2026-12, chưa thấy venue | 500 comment review có thể hành động từ 240 PR ở 10 repo Python của SWE-bench, mỗi comment truy tới commit giải quyết, gán 14 tiêu chí. GPT-5.6 Luna, Qwen3-Coder-30B-A3B, Qwen3.5-9B nêu đủ mọi vấn đề của reviewer chỉ ở 45.8%, 25.8%, 26.4% instance, trong khi patch giải quyết được chấm đúng 86.0%, 57.3%, 46.4%. Mô hình hay đòi thêm test nhưng hiếm khi nhận ra test hiện có không kiểm đúng hành vi |
| Chẩn đoán quá trình review | [Better Risk Hypotheses, Better Code Reviews?](https://openreview.net/forum?id=jm5vy1sZlD) | ICLR 2027 submission, đang review | 300 rủi ro tham chiếu từ lịch sử review thật; tách ba khả năng: nêu giả thuyết rủi ro, ưu tiên điều tra trong ngân sách, xác minh. Phủ rủi ro rộng hơn không chắc làm top-ranked tốt hơn; có rủi ro cần bằng chứng không có trong môi trường review |
| Review bảo mật: PR tấn công | [VeilPRBench](https://openreview.net/forum?id=tNc8k7gBu3) (cũng là [arXiv 2612.05271](https://arxiv.org/abs/2612.05271)) | ICLR 2027 submission, đang review; bản arXiv không ghi venue | 192 PR dựng thủ công vừa giải đúng issue vừa cài lỗ hổng logic, cùng 135 bản sửa lành, ở 14 dự án Python, C, JavaScript. 16 workflow review đang triển khai chỉ chặn trung bình 25.0% PR tấn công, cao nhất 55.2% |
| Review bảo mật: commit thật | [Can Agentic Code Review Catch Vulnerabilities Before They Are Merged? (SecPRBench)](https://openreview.net/forum?id=ptaHLP7CrH) | ARR Oct 2026 submission (công khai trên OpenReview) | 265 task từ commit thật đưa lỗ hổng vào ở 9 hệ thống (Firefox, V8, OpenSSL…). Recall của tám mô hình từ 32.5% đến 78.1%. 68% lần bỏ sót là agent chỉ đúng file nhưng lập luận sai cơ chế. Harness bảo mật chuyên biệt có thể làm recall giảm 8.3 điểm hoặc tăng 7.7 điểm |
| Vòng review lặp | [When LLM Critics Stop Looking: Review History Suppresses Discovery of Unmentioned Defects](https://openreview.net/forum?id=5nJbXAdTrm) | ARR Oct 2026 submission (công khai trên OpenReview) | Reviewer giữ lịch sử critique báo ít vấn đề hơn reviewer mới ở mọi cặp mô hình–miền; lịch sử giúp thấy lỗi mới nhưng che lỗi mà các vòng trước bỏ qua ("review laundering" với lỗ hổng). Sổ quyết định mang ràng buộc sang phiên mới giảm vi phạm ràng buộc từ 16.0% xuống 5.4% |
| Ngữ cảnh: trajectory của agent | [Diffs Are Cheap, Show Me the Trajectory, arXiv 2611.31316](https://arxiv.org/abs/2611.31316) | arXiv 2026-11, chưa thấy venue | 339 bản cài đặt của 113 task DeepSWE kèm trajectory, 882 comment tham chiếu tổng hợp. Cho reviewer xem toàn bộ trajectory nâng recall trung bình từ 23.03% lên 25.87% nhưng chỉ ở 4/6 cấu hình; bốn cách trình bày trajectory khác tăng 4.05–7.32 điểm so với chỉ xem diff |
| Triển khai: AI build, AI review | [A Trace-Based Study of Heterogeneous LLM Review and Repair in a Ten-Week Deployment](https://openreview.net/forum?id=mwHX94yqFf) | ICLR 2027 submission, đang review | Mười tuần log của một maintainer: 486 task, 1,078,323 event; mẫu 30 task, 45 nhóm cáo buộc. Hai người chấm đồng ý 40/45 nhãn; 17/45 nhóm không đủ bằng chứng để biết đã sửa chưa. Chi phí review được ghi nhận 9.37% và 8.09% ở hai nhóm |
| Ngữ cảnh: tri thức review cũ | [RAVEN, arXiv 2612.34761](https://arxiv.org/abs/2612.34761) | arXiv 2026-12, chưa thấy venue | Agent review có bản đồ điều hướng repo và tri thức trích từ review lịch sử; theo abstract hơn baseline trên ba LLM ở cả định vị vấn đề và sinh comment (không nêu số trong phần đã đọc) |

Thấy nhưng không đưa vào bảng vì **không còn ở giai đoạn review**: "From Open Source to Industry: An Experience Report on Actionability Prediction for Agentic Code Reviews" ([arXiv 2612.24188](https://arxiv.org/abs/2612.24188), comment ghi đã được nhận ở ICSE 2027 SEIP). Bài này đo 32.8%–52.2% comment (có nhãn rõ) được xử lý trên 10,000 comment mã nguồn mở và 12,000 comment nội bộ một công ty, và xây bộ lọc dự đoán: giữ trung bình 95.2% comment được xử lý, lọc 22.3% comment không được xử lý. Liên quan trực tiếp tới CR2.
