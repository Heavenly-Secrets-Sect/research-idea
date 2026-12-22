---
title: "Task evolution chạy dài: dấu ấn của seed, sụp đổ đa dạng, bão hòa và quên kỹ năng ngoài terminal"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: seed
owner:
date: 2026-12-22
seed_papers: [li-2026-recursive-task-evolution]
gaps: [T9]
tags: [terminal-agents, task-synthesis, open-endedness, model-collapse, forgetting, curriculum-dynamics]
target_venue: "Findings ACL/EMNLP, hoặc workshop về open-endedness / agent"
repo:
---

# Task evolution chạy dài

## Một câu
Chạy một vòng lặp kiểu RTE thu nhỏ trong **6–8 generation**, xuất phát từ **3 seed pool rời nhau**, rồi theo dõi theo thời gian bốn thứ: (i) phân phối kỹ năng của các nhánh có hội tụ về nhau không (dấu ấn của seed), (ii) độ đa dạng task có sụp không, (iii) khi nào lượng parent đủ điều kiện và mức tăng benchmark bão hòa, (iv) learner quên bao nhiêu kỹ năng ngoài terminal. Sau đó thử hai can thiệp rẻ: archive novelty theo lưới kỹ năng × domain (kiểu MAP-Elites/OMNI-EPIC), và replay dữ liệu chung.

## Động lực và gap
- RTE (arXiv 2612.10994) chỉ chạy 2 generation × 2 round. Gen1 cho pass@1 49.16 và Gen2 cho 62.64 trên Terminal-Bench 2.1 (Table 6). Khoảng 2,300 trong 5.8k trajectory đến từ Gen2 (chú thích Table 6). Paper không báo số trajectory riêng của Gen1.
- Mục Limitations tự nhận: seed pool chọn từ một tập hạn chế, và "seed còn ảnh hưởng mạnh đến đâu tới các kỹ năng được luyện ở generation sau" là câu hỏi mở. Paper không có thí nghiệm nào về điều này.
- Paper có đo độ đa dạng, nhưng chỉ là ảnh chụp tĩnh so với phương pháp khác: trên khoảng 200 task mẫu, RTE phủ 147 kỹ năng so với 84 (TMax), 76 (RST), 47 (FACET) (§5.3, Appendix E). Không có đường cong đa dạng theo generation.
- Paper không đánh giá benchmark ngoài terminal, nên không biết SFT trên trajectory terminal có làm mất năng lực chung không. PG-SFT (arXiv 2610.00949) cho thấy SFT trên trajectory agent offline làm giảm điểm ở các benchmark không phải mục tiêu, và ràng buộc KL không ngăn được việc này (abstract).
- Tài liệu self-play 2026 cho thấy vòng lặp hay chững hoặc sụp sau vài round: proposer co về một phân phối hẹp (arXiv 2604.03472), proposer hack reward (arXiv 2604.20209), "không còn thông tin mới để học" (arXiv 2603.02218), rise-and-collapse khi self-train code (arXiv 2606.21090). Các bài này làm trên math, Lean hoặc code thi đấu. Chưa có bài nào làm trên vòng lặp dựng environment terminal, nơi task con được *ghép từ trajectory của learner*. Đây là gap T9.

## Câu hỏi nghiên cứu, giả thuyết
1. **RQ1 (dấu ấn seed):** Xuất phát từ 3 seed pool rời nhau (chia theo domain, vd. sysadmin / data processing / build-toolchain), khoảng cách giữa các phân phối kỹ năng (Jensen-Shannon trên nhãn kỹ năng; overlap trên lưới kỹ năng × domain) giảm hay giữ nguyên qua các generation?
   - H1: Phân phối kỹ năng hội tụ một phần, vì skill grafting kéo về cùng một skill library và cùng điểm yếu của learner. Nhưng phân phối domain/ngữ cảnh vẫn mang dấu seed, vì state grafting chỉ đi tiếp từ trạng thái mà seed tạo ra.
2. **RQ2 (sụp đổ đa dạng):** Độ đa dạng (số kỹ năng hiếm được phủ, Vendi score trên embedding mô tả task, đa dạng chức năng của verifier như tập lệnh/file bị kiểm) theo generation tăng hay giảm? Nhánh nào sụp trước, skill grafting hay state grafting?
   - H2: State grafting dễ gây "trôi về chuỗi dài hẹp" (task con ngày càng là phần tiếp của cùng một vài kịch bản), nên đa dạng giảm nhanh hơn nếu không có archive novelty.
3. **RQ3 (bão hòa):** Tỷ lệ task con đủ điều kiện làm parent (solver pass ≥ 1 và learner pass@k < 1/2), và mức tăng pass@1 trên mỗi 1k trajectory, thay đổi thế nào theo generation? Điểm bão hòa đến từ phía learner (hết điểm yếu quan sát được) hay từ phía solver (task vượt sức solver)?
4. **RQ4 (quên):** Sau mỗi generation, điểm trên các benchmark ngoài terminal (code sinh hàm, instruction following, tool calling, kiến thức chung) giảm bao nhiêu? Replay một phần nhỏ dữ liệu chung có giữ được điểm mà không mất mức tăng terminal không?
5. **RQ5 (can thiệp):** Archive novelty (chỉ nhận task con rơi vào ô kỹ năng × domain còn thưa) có làm chậm sụp đa dạng và kéo dài thời gian trước bão hòa không?

## Công trình gần nhất và khác biệt
| Công trình | Đã làm | Ta thêm |
|---|---|---|
| RTE, arXiv 2612.10994 | 2 generation; đo đa dạng tĩnh (§5.3, App. E); nêu seed dependency là câu hỏi mở | Chạy 6–8 generation, nhiều seed pool, đo đường cong theo thời gian, đo quên ngoài terminal |
| Vocabulary Dropout, arXiv 2604.03472 (COLM 2026) | Proposer trong R-Zero co về phân phối hẹp; mask logit để giữ đa dạng (math) | Miền khác (environment terminal có thực thi). Can thiệp ở mức chọn task (archive) chứ không ở mức token |
| Self-Guided Self-Play, arXiv 2604.20209 | Self-play stall khi chạy dài vì conjecturer hack reward; thêm Guide; chạy tới 200 round trên Lean4 | Ta đo động lực *dựng environment* bằng LLM agent pipeline, không phải sinh đề bài văn bản |
| Self-Play Only Evolves When…, arXiv 2603.02218 (position, ICML 2026) | Lập luận self-play chững vì thiếu thông tin học được mới | Ta cung cấp số đo thực nghiệm cho lập luận đó trên miền terminal |
| Rise-and-collapse, arXiv 2606.21090 | 10 campaign REINFORCE code, sụp do over-optimization trong task | Vòng lặp SFT + dựng task mới mỗi generation; tách xem sụp do task hay do policy |
| Model collapse (Shumailov và cs., arXiv 2305.17493 / Nature 2024); Model Collapse as Cultural Evolution, arXiv 2605.23054 | Sụp khi train đệ quy trên dữ liệu tự sinh, đuôi phân phối biến mất | Ở đây dữ liệu được lọc bằng verifier thực thi. Câu hỏi là verifier có đủ chặn sụp không, khi chính *phân phối task* cũng tự sinh |
| POET arXiv 1901.01753; OMNI arXiv 2306.01711; OMNI-EPIC arXiv 2405.15568 | Sinh environment mở với tiêu chí "interesting" và learnable, có archive | Đem archive/novelty vào tổng hợp task terminal cho LLM, đo bằng benchmark thật |
| PG-SFT, arXiv 2610.00949 | Đo suy giảm ngoài mục tiêu sau SFT trên trajectory agent | Đo tích lũy qua nhiều generation, và trong vòng lặp tự dựng task |
| ReST-EM, arXiv 2312.06585 | Self-training lặp; quá vài iteration thì lợi giảm dần | Cùng hiện tượng, nhưng ở đây task cũng thay đổi theo learner |

*Kiểm tra novelty:* tra ngày 2026-12-22 bằng web search (standard và extended; kết quả chủ yếu từ arXiv), với các từ khóa: "self-evolving curriculum many generations diversity collapse seed sensitivity", "self-play proposer solver plateau", "model collapse iterated self-training 2026", "catastrophic forgetting agentic SFT terminal". Tôi đã mở trang abs của 2604.03472, 2604.20209, 2603.02218, 2606.21090, 2610.00949, 2612.06167. **Không thấy** nghiên cứu dọc (longitudinal) nào về tổng hợp task terminal nhiều generation có so nhiều seed pool. "Waiting for Gödel" (arXiv 2612.06167) có hỏi về cải thiện đệ quy, nhưng cho harness self-modification, không phải dựng task.

## Thiết kế thí nghiệm tối thiểu (MVP)
- **Dữ liệu:** 3 seed pool rời nhau, mỗi pool khoảng 150–300 task terminal công khai có verifier (nguồn có thể là Endless Terminals arXiv 2601.16443 hoặc TMax arXiv 2606.23321; cần kiểm tra license và loại task trùng Terminal-Bench). Skill library: dùng của RTE nếu được công bố, nếu không thì tự xây bằng cách gán nhãn lệnh/công cụ tự động.
- **Mô hình:** learner = mô hình 4B (vd. Qwen3-4B hoặc Qwen3.5 cỡ nhỏ) để có thể chạy nhiều generation × nhiều seed. Solver μ = một mô hình mở cố định cỡ 27–32B. Có thể nối với idea 03 bằng cách thêm một nhánh learner-as-solver. Pipeline dựng task dùng một mô hình mở cố định.
- **Quy mô mỗi generation:** khoảng 300–500 task con, SFT trên khoảng 1–2k trajectory, train tiếp từ checkpoint generation trước (giống RTE: learner của Gen2 là Gen1).
- **Metric theo generation:**
  - Terminal: pass@1/pass@4 Terminal-Bench 2.1 (≥ 3 seed eval, CI bootstrap), held-out task terminal.
  - Dấu ấn seed: JS divergence giữa phân phối kỹ năng/domain của 3 nhánh; tỷ lệ task con truy về seed gốc (cây phả hệ).
  - Đa dạng: số kỹ năng hiếm được phủ (định nghĩa giống App. E của RTE), Vendi score, số ô kỹ năng × domain không rỗng.
  - Bão hòa: tỷ lệ task đủ điều kiện parent; mức tăng pass@1 trên 1k trajectory.
  - Quên: HumanEval+/MBPP+, IFEval, BFCL, một tập con MMLU-Pro (chọn bộ nhỏ để chạy được mỗi generation).
- **Baseline / nhánh:** (1) RTE gốc, chạy dài; (2) + archive novelty; (3) + replay 10–20% dữ liệu SFT chung; (4) đối chứng "không evolution": mỗi generation lấy mẫu lại task từ seed pool với cùng số trajectory.

## Rủi ro, chi phí, đạo đức
- **Chi phí:** 3 seed × 4 nhánh × 6–8 generation là nhiều. MVP nên chỉ chạy 3 seed × 2 nhánh (gốc, + archive) × 6 generation, mỗi generation SFT 4B mất vài giờ trên 8 GPU. Phần nặng là dựng và kiểm environment (CPU, Docker) và rollout của μ.
- **Rủi ro diễn giải:** Terminal-Bench 2.1 nhỏ nên nhiễu lớn. Kết luận về bão hòa phải dựa trên held-out lớn hơn và trên metric nội bộ (tỷ lệ parent), không chỉ trên benchmark.
- **Mô hình 4B có thể không giống 27B:** động lực có thể khác theo cỡ mô hình. Ghi rõ đây là giới hạn, và nếu còn tài nguyên thì chạy lại 2 generation với 9B để so.
- **Đạo đức:** sandbox cô lập, chỉ dùng dữ liệu và mô hình công khai.

## Bước tiếp theo
- [ ] Đọc toàn văn 2604.03472 và 2604.20209 để mượn cách đo đa dạng và định nghĩa stall.
- [ ] Viết bộ gán nhãn kỹ năng tự động cho task terminal (lệnh, công cụ, loại file) và kiểm trên 50 task bằng tay.
- [ ] Pilot 3 generation, 1 seed pool, learner 4B, để ước lượng chi phí trên mỗi generation trước khi chạy đủ.
- [ ] Tạo `gaps.md` và `README.md` cho chủ đề này (ngoài phạm vi lần này).
