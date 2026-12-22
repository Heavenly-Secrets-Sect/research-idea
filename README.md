# research-idea

Kho ý tưởng nghiên cứu của Thiên Cơ Môn (Heavenly Secrets Sect). Mỗi ý tưởng xuất phát từ một hoặc vài **paper gốc (seed paper)**. Ta phân tích paper, tìm **gap** (chỗ còn bỏ ngỏ), rồi viết thành **idea** có thể chạy thử.

Repo này chỉ chứa văn bản (Markdown). Khi một idea được duyệt để làm thật, nó **được tách ra repo riêng** theo khuôn `50_Template/repo-nghien-cuu.md` trong knowledge-base. Idea gốc ở đây giữ lại, đổi `status: promoted` và ghi link tới repo mới.

## Cấu trúc

```
research-idea/
├── README.md                      # trang này: cấu trúc, quy ước, bảng chỉ mục
├── CLAUDE.md                      # hướng dẫn cho Claude Code khi làm việc ở repo này
├── templates/
│   ├── paper-analysis.md          # mẫu phân tích một seed paper
│   └── research-idea.md           # mẫu một idea
└── topics/<linh-vuc>/<chu-de>/    # phân loại hai cấp: lĩnh vực → chủ đề
    ├── README.md                  # tổng quan chủ đề, bản đồ công trình liên quan
    ├── papers/<tacgia-nam-tukhoa>.md   # phân tích từng seed paper
    ├── gaps.md                    # danh sách gap của chủ đề (đã kiểm tra với tài liệu mới)
    └── ideas/<NN>-<ten-ngan>.md   # một idea một file
```

Phân loại hai cấp:

- **Lĩnh vực** (`topics/<linh-vuc>/`): nhóm lớn, ổn định, ví dụ `llm-security-privacy`, `llm-agents`, `multimodal-lvlm`, `information-extraction`, `nli-semantics`, `sentiment-absa`, `efficient-training`. Chỉ tạo thư mục khi có paper đầu tiên, không tạo thư mục rỗng.
- **Chủ đề** (`topics/<linh-vuc>/<chu-de>/`): một bài toán cụ thể, ví dụ `rag-privacy`.

Một idea dính tới nhiều lĩnh vực thì đặt ở lĩnh vực chính, và ghi các lĩnh vực phụ ở trường `tags`.

## Vòng đời của một idea (`status`)

`seed` (mới ghi) → `scoping` (đang đọc thêm, kiểm tra novelty) → `approved` (chốt làm) → `promoted` (đã có repo riêng) · hoặc `dropped` (ghi lý do, không xóa file).

## Quy ước

- Tên file và thư mục: không dấu, không dấu cách, dùng gạch ngang. Tiêu đề có dấu viết trong nội dung.
- Mỗi file có frontmatter theo `templates/`.
- Không commit PDF paper của người khác (dùng Zotero nhóm, dán link). Không commit dữ liệu, khóa API, hay dữ liệu chưa công bố.
- Mọi số liệu trích từ paper phải ghi bảng hoặc mục nguồn. Với các nhận định "chưa ai làm", ghi ngày tra và phạm vi đã tra, vì tài liệu mới ra liên tục.
- Nghiên cứu tấn công (privacy, security) chỉ chạy trên dữ liệu công khai và hệ thống tự dựng. Không thử trên hệ thống thật của người khác khi chưa được phép.

## Chỉ mục

| Lĩnh vực | Chủ đề | Seed paper | Số idea | Ghi chú |
|---|---|---|---|---|
| llm-security-privacy | [rag-privacy](topics/llm-security-privacy/rag-privacy/README.md) | [Zeng et al., Findings ACL 2024](topics/llm-security-privacy/rag-privacy/papers/zeng-2024-rag-privacy.md) | 6 | Có cả hướng mở rộng sang MCP và agent |
| llm-agents | [context-harness-engineering](topics/llm-agents/context-harness-engineering/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 5 | Compaction, file hướng dẫn, harness, tool budget; nối với rag-privacy |
| llm-agents | [terminal-task-synthesis](topics/llm-agents/terminal-task-synthesis/README.md) | [Li et al., arXiv 2612.10994 (RTE)](topics/llm-agents/terminal-task-synthesis/papers/li-2026-recursive-task-evolution.md) | 8 | RL từ state grafting, bỏ teacher, audit contamination/verifier, ablation 4–9B, chi phí |
