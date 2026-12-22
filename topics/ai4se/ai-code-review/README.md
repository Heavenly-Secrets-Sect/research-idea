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
