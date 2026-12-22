---
title: "Chủ đề: RAG privacy (và mở rộng sang agent, MCP)"
type: topic
topic: llm-security-privacy/rag-privacy
status: active
owner:
date: 2026-12-22
---

# RAG privacy

Hệ thống LLM lấy dữ liệu ngoài vào context: RAG, agent memory, và MCP (Model Context Protocol, giao thức chuẩn để LLM host gọi tool và đọc resource từ server bên ngoài). Chủ đề này hỏi ba câu: (a) dữ liệu ngoài đó có bị trích ra không, (b) nó ảnh hưởng thế nào tới rò rỉ dữ liệu huấn luyện, (c) phòng thủ ra sao.

## Seed paper
- [Zeng et al., 2024: The Good and The Bad](papers/zeng-2024-rag-privacy.md)

## Bản đồ công trình liên quan (tra ngày 2026-12-22, chưa đọc kỹ toàn văn)

| Nhánh | Công trình |
|---|---|
| Trích xuất kho RAG | Zeng et al. 2024 (seed); [RAG-Thief](https://arxiv.org/abs/2411.14110); [Fine-grained extraction via knowledge asymmetry (ICLR 2026)](https://arxiv.org/abs/2507.23229); [ALDEN](https://arxiv.org/abs/2605.18762); [LeakDojo](https://arxiv.org/abs/2605.05818) |
| Membership inference | [Is My Data in Your Retrieval Database?](https://arxiv.org/abs/2405.20446); [DCMI](https://arxiv.org/abs/2509.06026); [MEntA, USENIX Security 2026](https://www.usenix.org/system/files/usenixsecurity26-nguyen-nguyen.pdf); [phòng thủ MIA](https://arxiv.org/abs/2505.22061) |
| Phòng thủ | [DP-RAG](https://arxiv.org/abs/2412.19291); [DP-SynRAG](https://arxiv.org/abs/2510.06719); [RAG-CT](https://arxiv.org/abs/2609.16095) |
| Tổng quan, threat model | [SoK RAG privacy](https://arxiv.org/abs/2601.03979); [Formalizing RAG threat model](https://arxiv.org/abs/2509.20324) |
| Agent memory | [MEXTRA, ACL 2025](https://aclanthology.org/2025.acl-long.1227/); [Persistence-based memory extraction](https://arxiv.org/abs/2607.23444) |
| MCP | [MCP-UPD / Parasitic Toolchain](https://arxiv.org/abs/2509.06572); [MCIP](https://arxiv.org/abs/2505.14590); [MCPSecBench](https://arxiv.org/abs/2508.13220); [MSB](https://arxiv.org/abs/2510.15994) |
| Đa ngôn ngữ | [Li, Fan, Zhuang, MeLLM 2026](https://aclanthology.org/2026.mellm-1.28/) |

## Gap và idea
- [gaps.md](gaps.md): danh sách gap, trạng thái và thứ tự ưu tiên.
- Idea:
  1. [MCP query-only extraction](ideas/01-mcp-query-only-extraction.md)
  2. [Rò rỉ chéo giữa các MCP server](ideas/02-mcp-cross-server-bleed.md)
  3. [Làm lại RQ2 trên corpus mở](ideas/03-rq2-revisited-open-corpus.md)
  4. [Metric rò rỉ ngữ nghĩa](ideas/04-semantic-leakage-metric.md)
  5. [Phòng thủ dưới attacker thích nghi](ideas/05-adaptive-attack-defense-budget.md)
  6. [RAG privacy tiếng Việt](ideas/06-vietnamese-rag-privacy.md)

## Dữ liệu công khai dùng được
Enron Email, HealthcareMagic-101 / ChatDoctor, wikitext-103, w3c-email (đều dùng trong seed paper). Corpus mở của Pile / Dolma để kiểm tra memorization (Pythia, OLMo).
