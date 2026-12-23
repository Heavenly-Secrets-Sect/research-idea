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

Vòng 5 (tra 2026-12-23): mọi chủ đề có thêm mục "Bài đang review" trong README và mục C (hoặc D) "Đối chiếu với bài đang review" trong gaps.md, dựa trên ICLR 2027 submission, ARR 2026 công khai và preprint arXiv 2026-10 → 12. Các bài này chưa qua bình duyệt.

| Lĩnh vực | Chủ đề | Seed paper | Số idea | Ghi chú |
|---|---|---|---|---|
| llm-security-privacy | [rag-privacy](topics/llm-security-privacy/rag-privacy/README.md) | [Zeng et al., Findings ACL 2024](topics/llm-security-privacy/rag-privacy/papers/zeng-2024-rag-privacy.md) | 6 → 4 paper | Sau 3 vòng kiểm chứng: **P-B tiếng Việt: GO** (ổn định); P-C, P-D, P-A: GO có điều kiện ([gaps.md](topics/llm-security-privacy/rag-privacy/gaps.md)) |
| llm-security-privacy | [prompt-injection-agents](topics/llm-security-privacy/prompt-injection-agents/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Toàn vẹn hành động agent; tách khỏi rag-privacy (bí mật) |
| llm-security-privacy | [machine-unlearning](topics/llm-security-privacy/machine-unlearning/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Relearning, unlearning đa ngôn ngữ, kiểm toán tuân thủ pháp lý |
| llm-security-privacy | [jailbreak-safety-alignment](topics/llm-security-privacy/jailbreak-safety-alignment/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Jailbreak đa ngôn ngữ, shallow alignment, fine-tune làm trôi an toàn, guard, over-refusal tiếng Việt |
| llm-security-privacy | [llm-watermarking-detection](topics/llm-security-privacy/llm-watermarking-detection/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | KGW, SynthID-Text, tấn công dịch và ký tự; detector zero-shot; STEAM, VietBinoculars |
| llm-agents | [context-harness-engineering](topics/llm-agents/context-harness-engineering/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 5 → 3 | Sau 3 vòng kiểm chứng: **02 (+05) file hướng dẫn: ổn định**; 04 và 01: GO có điều kiện; 03 hoãn ([gaps.md](topics/llm-agents/context-harness-engineering/gaps.md)) |
| llm-agents | [terminal-task-synthesis](topics/llm-agents/terminal-task-synthesis/README.md) | [Li et al., arXiv 2612.10994 (RTE)](topics/llm-agents/terminal-task-synthesis/papers/li-2026-recursive-task-evolution.md) | 8 (7 scoping, 1 dropped) | Đã qua 2 vòng kiểm tra đối kháng; đề xuất gộp thành 2 bài: audit (06+05) và ablation 4–9B (07+03+08) |
| llm-agents | [gui-computer-agents](topics/llm-agents/gui-computer-agents/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | OSWorld/AndroidWorld, grounding màn hình, online RL, pop-up injection; GUI tiếng Việt |
| llm-agents | [agent-memory](topics/llm-agents/agent-memory/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | MemGPT, A-MEM, Mem0; LoCoMo, LongMemEval; cập nhật, quên, memory poisoning |
| llm-agents | [multi-agent-systems](topics/llm-agents/multi-agent-systems/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | CAMEL/AutoGen/MetaGPT, debate, MAS so với single agent khi cân compute, MAST; chi phí ép trao đổi bằng tiếng Anh, debate tiếng Việt |
| llm-agents | [tool-learning-function-calling](topics/llm-agents/tool-learning-function-calling/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | ToolLLM, BFCL, τ-bench, benchmark MCP, RL cho tool, tool hallucination; tool calling tiếng Việt nhiều lượt |
| llm-agents | [agent-harness-evolution](topics/llm-agents/agent-harness-evolution/README.md) | Chưa có (chủ yếu ICLR 2027 submission đang review) | 0 | Harness tự tiến hóa, overfit, thành công giả, an toàn khi tiến hóa; chuyển giao sang tiếng Việt |
| llm-reasoning | [reasoning-rl-verifiable-rewards](topics/llm-reasoning/reasoning-rl-verifiable-rewards/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | GRPO/RLVR, pass@k, overthinking, CoT faithfulness; góc tiếng Việt |
| llm-reasoning | [cot-monitorability](topics/llm-reasoning/cot-monitorability/README.md) | Chưa có (chủ yếu bài đang review ICLR 2027/ARR 2026) | 0 | Monitor CoT, implicit influence, length penalty và reward sai đặc tả làm giảm monitorability; CoT tiếng Việt |
| llm-alignment | [preference-optimization](topics/llm-alignment/preference-optimization/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | DPO và biến thể, online/offline, RM over-optimization, RLAIF; preference tiếng Việt |
| llm-evaluation | [llm-as-judge](topics/llm-evaluation/llm-as-judge/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Bias vị trí, độ dài, tự thiên vị; preference leakage; judge đa ngôn ngữ |
| llm-evaluation | [long-context](topics/llm-evaluation/long-context/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | RoPE scaling, RULER/NoLiMa/HELMET, context rot, LC vs RAG; thiếu benchmark tiếng Việt |
| llm-factuality | [hallucination-detection](topics/llm-factuality/hallucination-detection/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Semantic entropy, probe nội tại, trích dẫn faithful; có ViHallu tiếng Việt |
| llm-factuality | [knowledge-editing](topics/llm-factuality/knowledge-editing/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | ROME/MEMIT/AlphaEdit, WISE, MQuAKE, sụp khi sửa tuần tự, editing vs RAG; editing trên ViAdminShift |
| llm-interpretability | [sparse-autoencoders](topics/llm-interpretability/sparse-autoencoders/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | SAE, transcoder, circuit tracing; SAE so với baseline đơn giản; feature ngôn ngữ |
| low-resource-nlp | [vietnamese-llm](topics/low-resource-nlp/vietnamese-llm/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | CPT, tokenizer, VMLU, văn hóa (VIVID); gap contamination benchmark |
| information-extraction | [llm-generative-ie](topics/information-extraction/llm-generative-ie/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | UIE theo guideline/code, RLVR cho IE, document-level, IE tiếng Việt |
| sentiment-absa | [llm-absa](topics/sentiment-absa/llm-absa/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | ASQP, LLM gán nhãn, độ bền; UIT-ViSFD, VLSP 2018 |
| nli-semantics | [llm-nli](topics/nli-semantics/llm-nli/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | NLI cho factual consistency, độ bền, GRPO, HLV; ViNLI, ViANLI |
| multimodal-lvlm | [lvlm-hallucination](topics/multimodal-lvlm/lvlm-hallucination/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Object, relation, reasoning model; có góc tiếng Việt |
| multimodal-lvlm | [document-understanding](topics/multimodal-lvlm/document-understanding/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | OCR-free, parsing, ColPali RAG, dữ liệu tiếng Việt |
| vision-foundation-models | [open-vocabulary-perception](topics/vision-foundation-models/open-vocabulary-perception/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Grounding DINO, SAM 2/3/3.1, VOS khó; prompt tiếng Việt |
| generative-vision | [video-generation](topics/generative-vision/video-generation/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | VBench, benchmark vật lý 2024–2026, phát hiện video sinh |
| generative-vision | [ai-generated-image-detection](topics/generative-vision/ai-generated-image-detection/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | UnivFD, NPR, AIDE/Chameleon, MLLM có giải thích, watermark ảnh và tấn công; ảnh nhiều chữ tiếng Việt |
| 3d-vision | [gaussian-splatting](topics/3d-vision/gaussian-splatting/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Feed-forward pose-free (VGGT, AnySplat), 4D, nén, SLAM; độ bất định feed-forward |
| embodied-ai | [vision-language-action](topics/embodied-ai/vision-language-action/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | VLA mở, action tokenization, LIBERO bị thổi phồng; lệnh đa ngôn ngữ; world model |
| speech-audio | [speech-llm](topics/speech-audio/speech-llm/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Speech LLM, full-duplex, codec giữ thanh điệu, hallucination ASR; dữ liệu tiếng Việt |
| tabular-ml | [tabular-foundation-models](topics/tabular-ml/tabular-foundation-models/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | TabPFN, TabICL, LLM trên bảng, memorization; so với GBDT trên TabArena |
| time-series | [time-series-foundation-models](topics/time-series/time-series-foundation-models/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Chronos, TimesFM, Moirai; GIFT-Eval, fev-bench; rò rỉ dữ liệu khi đánh giá |
| graph-learning | [graph-llm](topics/graph-learning/graph-llm/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | LLM suy luận đồ thị, graph foundation model, GraphRAG; nối với rag-privacy |
| information-retrieval | [deep-research-agents](topics/information-retrieval/deep-research-agents/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | RL tìm kiếm (Search-R1), BrowseComp, contamination, độ đúng trích dẫn; thiếu benchmark tiếng Việt |
| information-retrieval | [text-embeddings-reranking](topics/information-retrieval/text-embeddings-reranking/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | BGE-M3, E5-Mistral, NV-Embed, MMTEB, BRIGHT, LLM reranker; thiếu benchmark retrieval cần suy luận tiếng Việt |
| recommender-systems | [generative-recommendation](topics/recommender-systems/generative-recommendation/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | TIGER, HSTU, OneRec; collision semantic ID, cold-start, rò rỉ benchmark; SID tiếng Việt |
| data-centric-ai | [synthetic-data](topics/data-centric-ai/synthetic-data/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Model collapse, lọc dữ liệu FineWeb-Edu/DCLM, contamination; góc tiếng Việt |
| ai4se | [swe-agent-benchmarks](topics/ai4se/swe-agent-benchmarks/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Leakage, test yếu/quá chặt, nhiễm dữ liệu; nối với harness |
| ai4se | [llm-test-generation](topics/ai4se/llm-test-generation/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Coverage vs mutation score, oracle, agent viết test (SWT-bench) |
| ai4se | [llm-vulnerability-detection](topics/ai4se/llm-vulnerability-detection/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Chất lượng dữ liệu (PrimeVul), suy luận, an toàn code AI sinh |
| ai4se | [ai-code-review](topics/ai4se/ai-code-review/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Mức chấp nhận comment AI, benchmark mức repo, triển khai công nghiệp |
| efficient-inference | [kv-cache-speculative-decoding](topics/efficient-inference/kv-cache-speculative-decoding/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Eviction, quantized KV, EAGLE, đa ngôn ngữ; nối context-harness |
| efficient-inference | [llm-quantization](topics/efficient-inference/llm-quantization/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | PTQ, rotation, BitNet, FP8/FP4; lượng tử hóa hại đa ngôn ngữ, suy luận, an toàn |
| efficient-training | [peft-model-merging](topics/efficient-training/peft-model-merging/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | LoRA, merging, chuyển ngôn ngữ, an toàn khi gộp adapter |
| llm-architecture | [ssm-linear-attention](topics/llm-architecture/ssm-linear-attention/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Mamba, Gated DeltaNet, hybrid; giới hạn recall; distill Transformer sang hybrid |
| llm-architecture | [mixture-of-experts](topics/llm-architecture/mixture-of-experts/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Fine-grained/shared expert, cân bằng tải không loss phụ; routing đa ngôn ngữ; pruning |
| llm-architecture | [diffusion-language-models](topics/llm-architecture/diffusion-language-models/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Masked diffusion LM, KV cache, parallel decoding, RL cho dLLM; dLLM tiếng Việt |
| llm-architecture | [looped-language-models](topics/llm-architecture/looped-language-models/README.md) | Chưa có (chủ yếu bài đang review ICLR 2027) | 0 | LoopLM, recurrent depth, luật dừng, batching độ sâu; lặp thêm có thể hại kiến thức |
| ai4math | [formal-theorem-proving](topics/ai4math/formal-theorem-proving/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | LeanDojo, DeepSeek/Goedel/Kimina-Prover, PutnamBench, metric ngữ nghĩa cho autoformalization; đề toán tiếng Việt |
| databases | [text-to-sql](topics/databases/text-to-sql/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | BIRD, Spider 2.0, CHASE-SQL, RL cho SQL; lỗi chú thích benchmark, EX so với metric ngữ nghĩa; rà ViText2SQL |
| trustworthy-ml | [federated-learning](topics/trustworthy-ml/federated-learning/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | FedIT, OpenFedLLM, LoRA khác rank, gradient inversion trên LoRA; tấn công trên văn bản tiếng Việt |
| trustworthy-ml | [llm-fairness-bias](topics/trustworthy-ml/llm-fairness-bias/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | BBQ theo văn hóa (KoBBQ, MBBQ), bias ngầm, audit tuyển dụng; chưa có ViBBQ, định kiến theo phương ngữ |
| medical-ai | [medical-foundation-models](topics/medical-ai/medical-foundation-models/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Med-PaLM 2, LLaVA-Med, pathology FM, MedQA bão hòa, MedHELM; ViX-Ray, hallucination theo ngôn ngữ |
| autonomous-driving | [end-to-end-driving](topics/autonomous-driving/end-to-end-driving/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | UniAD, VAD, phê bình open-loop, NAVSIM, Bench2Drive, VLA lái xe; giao thông nhiều xe máy |
| machine-learning | [continual-learning](topics/machine-learning/continual-learning/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | L2P, CODA-Prompt, RanPAC, TRACE, spurious forgetting; quên khi CPT sang tiếng Việt |
| software-security | [llm-fuzzing](topics/software-security/llm-fuzzing/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | TitanFuzz, Fuzz4All, ChatAFL, OSS-Fuzz-Gen, AIxCC, CyberGym; contamination benchmark PoC (hướng phòng thủ) |
| software-security | [smart-contract-security](topics/software-security/smart-contract-security/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | GPTScan, PropertyGPT, DeFi price manipulation, EVMbench; memorization của detector, auditor nhỏ |
| ml-systems | [llm-serving-systems](topics/ml-systems/llm-serving-systems/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | vLLM, Sarathi-Serve, DistServe/Mooncake, multi-LoRA, lập lịch cho agent; SLO theo token thiệt cho tiếng Việt |
| ai-education | [llm-in-education](topics/ai-education/llm-in-education/README.md) | Chưa có (bản đồ tài liệu từ lần tra nhanh) | 0 | Tutor lập trình có guardrail, RCT tác động học tập, chấm câu trả lời ngắn, knowledge tracing; RCT lớp CS1 tiếng Việt |
