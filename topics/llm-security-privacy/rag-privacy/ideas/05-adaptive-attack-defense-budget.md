---
title: "Phòng thủ RAG dưới attacker thích nghi: đường cong privacy, utility và query budget"
type: research-idea
topic: llm-security-privacy/rag-privacy
status: seed
owner:
date: 2026-12-22
seed_papers: [zeng-2024-rag-privacy]
gaps: [G5]
tags: [defense, adaptive-attack, chunking, hybrid-retrieval]
target_venue: "Findings, SaTML"
repo:
---

# Phòng thủ dưới attacker thích nghi

## Một câu
Đánh giá các phòng thủ của RAG (distance threshold, summarization, reranker, DP-RAG, RAG-CT) trước attacker **thích nghi**: attacker biết có phòng thủ, tự sinh query theo kiểu RAG-Thief hoặc ALDEN, và bị giới hạn query budget. Ta cũng xem **chunk size và hybrid retrieval** (BM25 kết hợp dense) như các tham số privacy.

## Động lực
- Seed paper thử mọi phòng thủ với một tấn công cố định: 250 prompt, command C3, k = 2, một tài liệu một chunk, dense L2.
- RAG-Thief và ALDEN đã cho thấy attacker tự động mạnh hơn nhiều, nhưng chưa thấy một đánh giá có hệ thống tất cả phòng thủ dưới **cùng một attacker thích nghi**, có báo cáo chi phí (số query).

## Thiết kế
- **Trục 1, phòng thủ:** none / threshold p / Sum / Sum.Para / rerank / DP-RAG / kết hợp.
- **Trục 2, attacker:** cố định (seed paper) / RAG-Thief / phiên bản biết phòng thủ (ví dụ yêu cầu xuất từng phần nhỏ để vượt summarization).
- **Trục 3, thiết kế retrieval:** chunk size 128/256/512, dense / BM25 / hybrid.
- **Kết quả:** đường cong (lượng rò rỉ, utility) theo số query, mỗi phòng thủ một đường.

## Bước tiếp theo
- [ ] Đọc RAG-Thief, ALDEN và RAG-CT, kiểm tra code có công khai không.
