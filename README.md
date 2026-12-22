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
| llm-security-privacy | [rag-privacy](topics/llm-security-privacy/rag-privacy/README.md) | [Zeng et al., Findings ACL 2024](topics/llm-security-privacy/rag-privacy/papers/zeng-2024-rag-privacy.md) | 6 → 4 paper | Sau 3 vòng kiểm chứng: **P-B tiếng Việt: GO** (ổn định); P-C, P-D, P-A: GO có điều kiện ([gaps.md](topics/llm-security-privacy/rag-privacy/gaps.md)) |
| llm-security-privacy | [prompt-injection-agents](topics/llm-security-privacy/prompt-injection-agents/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Toàn vẹn hành động agent; tách khỏi rag-privacy (bí mật) |
| llm-security-privacy | [machine-unlearning](topics/llm-security-privacy/machine-unlearning/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Relearning, unlearning đa ngôn ngữ, kiểm toán tuân thủ pháp lý |
| llm-agents | [context-harness-engineering](topics/llm-agents/context-harness-engineering/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 5 → 3 | Sau 3 vòng kiểm chứng: **02 (+05) file hướng dẫn: ổn định**; 04 và 01: GO có điều kiện; 03 hoãn ([gaps.md](topics/llm-agents/context-harness-engineering/gaps.md)) |
| llm-agents | [terminal-task-synthesis](topics/llm-agents/terminal-task-synthesis/README.md) | [Li et al., arXiv 2612.10994 (RTE)](topics/llm-agents/terminal-task-synthesis/papers/li-2026-recursive-task-evolution.md) | 8 (7 scoping, 1 dropped) | Đã qua 2 vòng kiểm tra đối kháng; đề xuất gộp thành 2 bài: audit (06+05) và ablation 4–9B (07+03+08) |
| llm-reasoning | [reasoning-rl-verifiable-rewards](topics/llm-reasoning/reasoning-rl-verifiable-rewards/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | GRPO/RLVR, pass@k, overthinking, CoT faithfulness; góc tiếng Việt |
| llm-evaluation | [llm-as-judge](topics/llm-evaluation/llm-as-judge/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Bias vị trí, độ dài, tự thiên vị; preference leakage; judge đa ngôn ngữ |
| llm-factuality | [hallucination-detection](topics/llm-factuality/hallucination-detection/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Semantic entropy, probe nội tại, trích dẫn faithful; có ViHallu tiếng Việt |
| low-resource-nlp | [vietnamese-llm](topics/low-resource-nlp/vietnamese-llm/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | CPT, tokenizer, VMLU, văn hóa (VIVID); gap contamination benchmark |
| information-extraction | [llm-generative-ie](topics/information-extraction/llm-generative-ie/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | UIE theo guideline/code, RLVR cho IE, document-level, IE tiếng Việt |
| sentiment-absa | [llm-absa](topics/sentiment-absa/llm-absa/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | ASQP, LLM gán nhãn, độ bền; UIT-ViSFD, VLSP 2018 |
| nli-semantics | [llm-nli](topics/nli-semantics/llm-nli/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | NLI cho factual consistency, độ bền, GRPO, HLV; ViNLI, ViANLI |
| multimodal-lvlm | [lvlm-hallucination](topics/multimodal-lvlm/lvlm-hallucination/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Object, relation, reasoning model; có góc tiếng Việt |
| multimodal-lvlm | [document-understanding](topics/multimodal-lvlm/document-understanding/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | OCR-free, parsing, ColPali RAG, dữ liệu tiếng Việt |
| vision-foundation-models | [open-vocabulary-perception](topics/vision-foundation-models/open-vocabulary-perception/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Grounding DINO, SAM 2/3/3.1, VOS khó; prompt tiếng Việt |
| generative-vision | [video-generation](topics/generative-vision/video-generation/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | VBench, benchmark vật lý 2024–2026, phát hiện video sinh |
| tabular-ml | [tabular-foundation-models](topics/tabular-ml/tabular-foundation-models/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | TabPFN, TabICL, LLM trên bảng, memorization; so với GBDT trên TabArena |
| time-series | [time-series-foundation-models](topics/time-series/time-series-foundation-models/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Chronos, TimesFM, Moirai; GIFT-Eval, fev-bench; rò rỉ dữ liệu khi đánh giá |
| graph-learning | [graph-llm](topics/graph-learning/graph-llm/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | LLM suy luận đồ thị, graph foundation model, GraphRAG; nối với rag-privacy |
| data-centric-ai | [synthetic-data](topics/data-centric-ai/synthetic-data/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Model collapse, lọc dữ liệu FineWeb-Edu/DCLM, contamination; góc tiếng Việt |
| ai4se | [swe-agent-benchmarks](topics/ai4se/swe-agent-benchmarks/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Leakage, test yếu/quá chặt, nhiễm dữ liệu; nối với harness |
| ai4se | [llm-test-generation](topics/ai4se/llm-test-generation/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Coverage vs mutation score, oracle, agent viết test (SWT-bench) |
| ai4se | [llm-vulnerability-detection](topics/ai4se/llm-vulnerability-detection/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Chất lượng dữ liệu (PrimeVul), suy luận, an toàn code AI sinh |
| ai4se | [ai-code-review](topics/ai4se/ai-code-review/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Mức chấp nhận comment AI, benchmark mức repo, triển khai công nghiệp |
| efficient-inference | [kv-cache-speculative-decoding](topics/efficient-inference/kv-cache-speculative-decoding/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Eviction, quantized KV, EAGLE, đa ngôn ngữ; nối context-harness |
| efficient-training | [peft-model-merging](topics/efficient-training/peft-model-merging/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | LoRA, merging, chuyển ngôn ngữ, an toàn khi gộp adapter |
