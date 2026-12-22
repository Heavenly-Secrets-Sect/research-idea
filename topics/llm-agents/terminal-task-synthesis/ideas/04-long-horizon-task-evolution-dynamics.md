---
title: "Task evolution chạy dài: dấu ấn của seed, sụp đổ đa dạng, bão hòa và quên kỹ năng ngoài terminal"
type: research-idea
topic: llm-agents/terminal-task-synthesis
status: scoping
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
**(Bản thu hẹp sau kiểm tra novelty vòng 1, 2026-12-22):** Việc tổng hợp task terminal chạy 15 round đã có người làm (RST, Environment Evolution), nhưng ở chế độ **vòng hở (open-loop)**: learner không quay lại điều khiển việc sinh task. Ta so trực tiếp vòng hở với **vòng kín (closed-loop)** kiểu RTE, trong đó learner được train lại mỗi generation và chọn parent cho generation sau. Chạy khoảng 5 generation, với learner 4B, từ 2–3 seed pool rời nhau. Câu hỏi là chính việc đóng vòng qua learner có gây thêm dấu ấn seed, sụp đa dạng và quên kỹ năng ngoài terminal hay không. Các bài kia đều chưa đo hai thứ: dấu ấn seed (so nhiều seed pool) và quên ngoài terminal qua nhiều generation.

*Bản gốc (giữ lại để đối chiếu):* Chạy một vòng lặp kiểu RTE thu nhỏ trong **6–8 generation**, xuất phát từ **3 seed pool rời nhau**, rồi theo dõi theo thời gian bốn thứ: (i) phân phối kỹ năng của các nhánh có hội tụ về nhau không (dấu ấn của seed), (ii) độ đa dạng task có sụp không, (iii) khi nào lượng parent đủ điều kiện và mức tăng benchmark bão hòa, (iv) learner quên bao nhiêu kỹ năng ngoài terminal. Sau đó thử hai can thiệp rẻ: archive novelty theo lưới kỹ năng × domain (kiểu MAP-Elites/OMNI-EPIC), và replay dữ liệu chung.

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

## Kiểm tra novelty vòng 1 (2026-12-22)

**Người kiểm:** reviewer phản biện (adversarial). Tra ngày 22–23/12/2026 bằng web search (chế độ extended), arXiv HTML, Hugging Face Papers, tìm submission ICLR 2027 trên OpenReview.

**Truy vấn đã chạy:**
1. "many generations iterative environment synthesis diversity collapse seed dependence coding agents longitudinal"
2. "iterated task synthesis rounds terminal agent diversity decreases across rounds seed pool sensitivity self-evolving environments"
3. "open-ended task generation LLM agents saturation multiple rounds skill coverage drift generations self-evolving curriculum agent 2026"
4. "catastrophic forgetting agentic fine-tuning terminal trajectories general capability degradation iterative rounds"
5. "openreview ICLR 2027 self-improving agent task generation collapse long-run iterations environment synthesis"
6. "self-play terminal agent proposer solver environment generation no teacher Terminal-Bench"
7. "teacher-free task synthesis terminal agent learner as its own solver self-improvement 2026" (dùng chung với idea 03)
8. "huggingface papers teacher-free self-training terminal agent ... random tasks control" (dùng chung với idea 03)

**Đã đọc toàn văn bản HTML** (qua WebFetch, phần lớn bị cắt ở khoảng 100k ký tự đầu): 2608.05466, 2609.04128, 2606.21090, 2607.22529, 2610.14163, 2612.23755, 2611.23876, 2607.14004.

### Công trình gần nhất

| Công trình | Đã làm (mục/bảng) | Khác biệt còn lại |
|---|---|---|
| **RST**, arXiv [2608.05466](https://arxiv.org/abs/2608.05466) | **15 round tổng hợp đệ quy** (R1–R15, 639 seed TerminalWorld, 37,484 task; §4.1, §5). Đo theo round: yield, pass rate (Fig. 6), độ khó (pass@4 của DeepSeek-V4-Pro giảm 90% → 20% → 2.5% ở R1/R6/R15; §5.3), entropy domain 0.821 (Seed) → 0.817 (R15) *(đã sửa vòng 2: mốc đầu là tập seed, không phải R1; số này ở §4.1)*, độ phủ seed gốc 98.3% (R2) → 60.1% (R15), similarity láng giềng gần nhất (median) 0.223 → 0.464 (§5.3–5.4, Fig. 4, 18–22). Có ablation 2×2 recursive vs non-recursive trong 3 round (Table 3). Generator là DeepSeek-V4-Pro, **learner không quay lại vòng** (§5.5) | **Lấp phần lớn RQ2/RQ3 cho vòng hở**: đã có đường cong đa dạng và độ khó theo round. Còn thiếu: vòng kín qua learner, so nhiều seed pool (bài này tự nhận "không phụ thuộc seed", §1, nhưng không có thí nghiệm kiểm), đo quên ngoài terminal |
| **Environment Evolution**, arXiv [2609.04128](https://arxiv.org/abs/2609.04128) | Mỗi lineage tiến hóa **15 generation**, off-policy, không cần rollout của learner (§4, §5.2). Ở mức effort high/max, pass rate giảm đơn điệu về 0 (Fig. 3, Table 1). *(Đã sửa vòng 2: paper không nói thẳng co-evolution "làm giảm đa dạng". Paper nói môi trường co-evolve bị "constrained by the rollout model and initial environment distribution, limiting generalization".)* Có so evolution với co-evolution và ensemble (§5.5, Fig. 7: peak accuracy trên Terminal-Bench 2.1 Verified, trung bình 5 run, 27B: 71.5 / 62.9 / 60.0; 35B-A3B: 64.9 / 55.1 / 52.8) | Đã so off-policy evolution với co-evolution, nghĩa là đã chạm câu hỏi vòng kín và vòng hở, nhưng chỉ so điểm cuối, không đo đa dạng hay dấu ấn seed theo generation. Chỉ có 1 seed pool (§5.1). Không đo quên (§6) |
| AutoEnvScaling, arXiv [2610.14163](https://arxiv.org/abs/2610.14163) | Vòng kín qua solver failure, RL (§3.3). Có đường cong TB 2.1/4.0 theo bước train (Fig. 6) | Không nêu số round. Không đo đa dạng, seed hay quên. Tác giả tự nhận chưa biết lợi có kéo dài khi train lâu hơn không (§A.1) |
| TraceGym, arXiv [2612.23755](https://arxiv.org/abs/2612.23755) | 7 round curriculum GRPO trên pool cố định. Theo dõi bão hòa: số env giải được một phần giảm 52 → 27 (§5.6). Có kiểm quên một lần: SWE-bench Verified 76.5 so với 76.5, Aider 47.9 → 49.0 (Table 5) | Pool cố định, không sinh task mới mỗi round. Quên chỉ đo một lần, không qua nhiều generation |
| SWE-growth, arXiv [2611.23876](https://arxiv.org/abs/2611.23876) | 3 round (0–2), dừng khi dev plateau (§5.4). Lợi cross-domain không đơn điệu khi scale số source task (§5.4) | Không đo đa dạng hay quên (đã kiểm Table 2–3) |
| Skill Self-Play, arXiv [2607.22529](https://arxiv.org/abs/2607.22529) | 5 iteration. Đa dạng qua PCA embedding (Fig. 5b, không có số). Skill active 86, effective 46 (Fig. 6). Unguided SP plateau sớm (Fig. 4a) | Tool-call và ZebraLogic, không có terminal, không so seed, không đo quên |
| Rise-and-collapse, arXiv [2606.21090](https://arxiv.org/abs/2606.21090) | Rise-then-collapse trong RL code một lượt (Qwen2.5-3B/7B, chuỗi 10 × 20 step; §5.6, Table 6). Tác giả quy cho over-optimization trên phân phối cố định (abstract) | Không có agent, không sinh task, task set cố định |
| Do Agent Optimizers Compound?, arXiv [2607.14004](https://arxiv.org/abs/2607.14004) | 2 phase tối ưu harness trên TB 2.0 (GPT-5.5), có đo regression (Table 8) | Chỉ tối ưu harness, không đổi trọng số, không sinh task |
| Seed-Evolve-X, arXiv [2611.38911](https://arxiv.org/abs/2611.38911) ✓ (vòng 2 đã mở trang abs: Liu và cs., 28/11/2026) | *(Đã sửa vòng 2.)* Tiến hóa chiến lược sinh task dựa trên phản hồi đa dạng của seed pool tích lũy. Post-train Qwen3.6-35B-A3B trên 4.026 trajectory. Benchmark agentic chung (tool use, office), abstract không nhắc terminal và không có đường cong đa dạng theo round | Dùng đa dạng làm *tín hiệu điều khiển*, không đo dấu ấn seed hay quên. Không phải scoop |

### Đánh giá

| Tiêu chí | Điểm (1–5) | Lý do |
|---|---|---|
| Novelty | 2 | "Chạy nhiều generation, đo đa dạng và độ khó theo thời gian" đã có ở RST (15 round, nhiều metric đa dạng) và Environment Evolution (15 generation). Phần còn mới: (i) **vòng kín qua learner** so với vòng hở, có đo đa dạng theo generation, (ii) **so nhiều seed pool rời nhau**: chưa bài nào làm, RST chỉ tuyên bố mà không kiểm, (iii) **quên ngoài terminal tích lũy qua nhiều generation**: TraceGym chỉ đo một lần |
| Feasibility (≤ 8 GPU, 4–9B) | 2 | Mỗi generation của vòng kín cần rollout learner, rollout solver, dựng environment và SFT. Với 3 seed × 2 vòng × 5 gen là 30 lượt. Dựng env chủ yếu tốn CPU và inference của mô hình dựng 27–32B. Đây là idea đắt nhất trong topic |
| Impact | 3 | Thông tin hữu ích cho cộng đồng (vòng kín có đáng chi phí không). Nhưng nếu kết quả là "không khác biệt" thì khó đăng |
| Scoop risk | 3 | RST và Environment Evolution đã có hạ tầng 15 round, chỉ cần thêm learner vào vòng là chạm ý này. Phần so nhiều seed pool ít bị tranh hơn |

**Kết luận: THU HẸP.** Không BỎ, vì ba phần (i)–(iii) nói trên vẫn chưa ai làm (theo phạm vi đã tra). Tuy vậy, đây là idea yếu nhất về tỷ lệ novelty trên chi phí. Nên chỉ làm khi idea 07 (ablation nền) đã cho thấy chọn task theo learner có tác dụng ở 4–9B.

**Luận điểm đóng góp còn lại (đã thu hẹp):** Đây là nghiên cứu dọc đầu tiên (theo phạm vi đã tra) so **vòng kín theo learner** với **vòng hở** trong tổng hợp task terminal. Nó đo dấu ấn seed bằng nhiều seed pool rời nhau, và đo quên ngoài terminal tích lũy qua các generation.

**Câu hỏi nghiên cứu sau khi sửa (thay đổi so với bản gốc):**
- **RQ1 (giữ, thành trọng tâm):** dấu ấn seed, đo trên 2–3 seed pool rời nhau, so giữa vòng kín và vòng hở.
- **RQ2 (thu hẹp):** không còn hỏi chung "đa dạng có sụp không" (RST đã có đường cong cho vòng hở). Câu hỏi mới: *vòng kín có làm đa dạng giảm nhanh hơn vòng hở không*, đo bằng các metric RST dùng (entropy domain, độ phủ seed, similarity láng giềng gần nhất, §5.3–5.4) để so trực tiếp được.
- **RQ3 (giữ):** bão hòa đến từ phía learner hay phía solver. Bổ sung: so với đường cong độ khó của RST (§5.3).
- **RQ4 (giữ):** quên ngoài terminal qua các generation, có nhánh replay.
- **RQ5 (đẩy xuống phụ):** archive novelty chỉ chạy nếu RQ2 cho thấy vòng kín sụp nhanh hơn.
- **Giảm quy mô:** 5 generation (thay vì 6–8), 2 vòng × 2–3 seed pool, learner 4B. Nhánh "không evolution" có thể lấy RST làm mốc so sánh định tính thay vì chạy lại.

**Việc cần làm trước khi sang `approved`:** đọc phần còn lại của RST (offset > 100k) để xem phụ lục về seed dependence. Đọc Seed-Evolve-X 2611.38911. Kiểm tra RST và Environment Evolution có công bố pool theo round không. Nếu có, nhánh vòng hở có thể dùng lại thay vì tự dựng.

## Kiểm tra chéo vòng 2 (2026-12-23)

**Người kiểm:** reviewer độc lập vòng 2. Tự mở trang abs/HTML trên arXiv qua WebFetch ngày 2026-12-23. Các bài dài chỉ đọc khoảng 100k ký tự đầu, riêng AutoEnvScaling đã đọc hết.

### Kiểm tra sự thật

| Nhận định vòng 1 | Kết quả | Vị trí nguồn |
|---|---|---|
| RST: 15 round, 639 seed TerminalWorld, 37.484 task | ĐÚNG. Bản đã kiểm là v4 (5/11/2026) | §4.1, §5 (arxiv.org/html/2608.05466) |
| RST: pass@4 của DeepSeek-V4-Pro giảm 90% → 20% → 2.5% ở R1/R6/R15 | ĐÚNG | §5.3 |
| RST: entropy domain 0.821 → 0.817 | ĐÚNG về số, sai về mốc và vị trí. Mốc đầu là tập seed, không phải R1, và số nằm ở §4.1, không phải §5.3–5.4 (đã sửa ở bảng vòng 1) | §4.1 |
| RST: độ phủ seed gốc 98.3% (R2) → 60.1% (R15), median similarity láng giềng gần nhất 0.223 (R1) → 0.464 (R15) | ĐÚNG | §5.4 |
| RST: Table 3 là ablation 2×2 recursive vs non-recursive trong 3 round | ĐÚNG. Hai trục là thứ tự sinh (instruction-first / solution-first) × cập nhật seed (non-recursive / recursive). Đo tỷ lệ qua validation trên subsample ghép cặp R1–R3. Tốt nhất là solution-first recursive, trung bình 74.1%. Tác giả ghi số candidate nhỏ và dao động | Table 3 |
| RST: learner không quay lại vòng sinh task, tự nhận "không phụ thuộc seed" nhưng không kiểm | ĐÚNG về nội dung. Câu gốc: "the pipeline depends on no particular seed domain or generation model" (§1). Không có thí nghiệm nhiều seed pool, không đo quên. Generator là DeepSeek-V4-Pro, rollout Qwen3.5 chỉ dùng cho SFT/RL. Chưa xác nhận được vị trí "§5.5" mà vòng 1 ghi | §1, §4–5 |
| Environment Evolution: 15 generation mỗi lineage, off-policy, một seed pool | ĐÚNG. Pool 500 môi trường, lấy từ 47.678 môi trường lọc còn 127 rồi bổ sung bằng SkillSynth. "without target-agent rollouts" | §5.1, §5.2, §5.5 |
| Environment Evolution Fig. 7: evolution 71.5 vs co-evolution 62.9 (27B) | ĐÚNG. Đầy đủ: 27B 71.5 / 62.9 / 60.0 (evolution / co-evolution / ensemble), 35B-A3B 64.9 / 55.1 / 52.8. Là peak accuracy trên "Terminal-Bench 2.1 Verified", trung bình 5 run | §5.5, Fig. 7 |
| Environment Evolution: "có lập luận co-evolution làm giảm đa dạng" | SAI (đã sửa ở bảng vòng 1). Paper nói môi trường co-evolve "constrained by the rollout model and initial environment distribution, limiting generalization", và hết tín hiệu khi train bão hòa. Không nói thẳng về đa dạng. Paper không đo quên | §5.5, §6 |
| TraceGym Table 5: SWE-bench Verified 76.5 / 76.5, Aider 47.9 → 49.0. 7 round curriculum, env giải được một phần 52 → 27 | ĐÚNG. Paper không dùng chữ "forgetting" mà ghi "does not regress". Số lấy từ một batch đánh giá riêng. 52 → 27 là từ đầu round 2 đến đầu round 7 | Table 5, §5.1, §5.6 |
| AutoEnvScaling §A.1: chưa biết lợi có kéo dài khi train lâu hơn không | ĐÚNG. Câu gốc: "do not establish whether these gains continue with longer training" | App. A.1 |
| RTE Limitations: seed dependency là câu hỏi mở. Không đánh giá ngoài terminal | ĐÚNG. "How strongly the choice of seeds continues to influence the skills practiced in later generations remains an open question." Chỉ đánh giá trên TB 2.1 (89 task) | Limitations, §5 |

**Tổng:** 12 nhận định được kiểm. 10 ĐÚNG, 1 ĐÚNG nhưng sai mốc và vị trí (entropy), 1 SAI (Environment Evolution và đa dạng). Cả hai đã sửa ở bảng vòng 1.

### Truy vấn mới (web search, chế độ extended, 2026-12-23)
1. "closed-loop vs open-loop task generation learner feedback terminal agent environment synthesis rounds"
2. "seed pool sensitivity synthetic environments terminal tasks different seed sets evolution"
3. "multi-generation forgetting agent self-improvement iterative SFT general capability degradation generations terminal"
4. "\"Recursive Synthesis for Long-Horizon Terminal Tasks\" OR \"SWE-growth\" cited follow-up seed dependence forgetting rounds" (tìm bài trích dẫn RST/SWE-growth)
5. "arXiv December 2026 recursive task evolution terminal agents ablation learner-guided random tasks teacher-free" (dùng chung với 03)
6. "teacher vs self-generated trajectories controlled comparison agent SFT ..." (dùng chung với 03)

Đã mở thêm trang abs/HTML: 2610.22192 (Terminal-RSI, HTML), 2605.09315, 2611.41901 (EnvOpt), 2610.12593 (EvoSyn), 2611.38911 (Seed-Evolve-X), 2612.10994 (RTE, kiểm lại Table 1, Table 5, Table 6, Limitations).

### Đe dọa mới

| Công trình | Liên quan | Mức đe dọa |
|---|---|---|
| **Terminal-RSI**, arXiv [2610.22192](https://arxiv.org/html/2610.22192) (v3 30/10/2026, cùng nhóm tác giả với RST) | 5 stage tự cải thiện trên terminal (RSR/RPR × 2 chu kỳ), pool cố định 3.000 task. Có quan sát đánh đổi giữa các bộ benchmark: TB 4.0 giảm 16.67 → 11.11% trong lúc TB 2.1 tăng (§3.3). Không đo đa dạng, không đo phụ thuộc seed, không đo quên ngoài terminal | Trung bình. Nhóm này đã có cả hạ tầng 15 round (RST) lẫn vòng tự cải thiện nhiều stage. Họ chỉ cần ghép hai thứ là chạm phần "vòng kín nhiều generation". Rủi ro bị scoop tăng |
| **Do Self-Evolving Agents Forget?**, arXiv [2605.09315](https://arxiv.org/abs/2605.09315) (5/2026, abs) | Năng lực cũ bị bào mòn khi agent tự tiến hóa qua 4 kênh (workflow, skill, model, memory). Đề xuất CPE | Trung bình đối với RQ4. "Quên khi tự tiến hóa" không còn là câu hỏi mới ở mức chung. Phần còn lại là quên **trong vòng lặp dựng task terminal**, đo theo generation |
| **EnvOpt**, arXiv [2611.41901](https://arxiv.org/abs/2611.41901) (abs) | Tối ưu môi trường theo vòng kín cho post-training agent. τ²-Bench, BFCL-v4, AppWorld | Thấp. Không so vòng hở, không đo đa dạng, seed hay quên |
| **EvoSyn**, arXiv [2610.12593](https://arxiv.org/abs/2610.12593) (abs) | Tổng hợp vòng kín theo phản hồi learner. Abstract ngụ ý so với không có phản hồi ("missed without learner feedback"). τ²-Bench, CAR-Bench | Thấp–trung bình. Có thể đã có so sánh vòng kín/vòng hở ở mức điểm cuối, ngoài terminal. Cần đọc toàn văn |
| **Envs-FORGE**, arXiv [2608.14312](https://arxiv.org/html/2608.14312v1) (chỉ snippet) | Chọn hướng tiến hóa theo từng seed. Để việc mở rộng seed pool cho tương lai | Thấp. Ủng hộ gap về seed |

**Không thấy** bài nào (đến ngày 2026-12-23, trong phạm vi các truy vấn trên) chạy tổng hợp task terminal từ nhiều seed pool rời nhau để kiểm dấu ấn seed. Truy vấn 2 xác nhận RST, Environment Evolution, SETA và Envs-FORGE đều chỉ dùng một pool. Cũng không thấy bài nào đo quên ngoài terminal theo từng generation của vòng dựng task.

### Nhận định cuối
- **Kết luận: THU HẸP THÊM.** Bản vòng 1 vẫn còn ba trục (vòng kín/vòng hở, nhiều seed pool, quên), với chi phí cao nhất topic (30 lượt dựng + train). Phần "vòng kín vs vòng hở" có rủi ro scoop tăng vì Terminal-RSI, và Environment Evolution đã so điểm cuối. Phần chắc chắn còn trống và rẻ nhất là **kiểm tuyên bố "không phụ thuộc seed"**.
- **Câu đóng góp cuối:** *Ta kiểm thực nghiệm tuyên bố "không phụ thuộc seed" của các pipeline tổng hợp task terminal: chạy một pipeline vòng hở kiểu RST và một pipeline vòng kín kiểu RTE-lite (learner 4B), mỗi cái từ 2–3 seed pool rời nhau, trong 3 generation, và đo dấu ấn seed (JS divergence trên phân phối skill/domain, tỷ lệ truy về seed gốc), đa dạng (dùng đúng các metric của RST §4.1, §5.4) và quên ngoài terminal theo generation. Đến ngày 2026-12-23, chưa thấy bài nào so nhiều seed pool trong miền này.* Bỏ archive novelty (RQ5) khỏi MVP. Rút từ 5 xuống 3 generation, vì RTE chỉ có 2 generation, còn RST cho thấy đa dạng đổi chậm (entropy 0.821 → 0.817 sau 15 round), nên tín hiệu chủ yếu phải đến từ khác biệt giữa các seed pool, không đến từ số generation.
- **Điểm đóng góp tổng thể:** 2/5. Câu hỏi hữu ích nhưng hẹp, chi phí cao, và kết quả null ("seed không để lại dấu") khó đăng.
- **Venue thực tế:** workshop về open-endedness hoặc data-centric agent. Findings chỉ khả thi nếu kết quả cho thấy dấu ấn seed mạnh hoặc quên rõ rệt.
- **Khuyến nghị gộp:** **không gộp vào lõi của idea 07**, vì 07 chỉ chạy một generation và câu hỏi của 07 là nhân quả giữa các thành phần, không phải động lực theo thời gian. Nên coi 04 là **giai đoạn 2 của 07**: tái dùng pipeline RTE-lite (nhánh A6) và baseline không evolve (A1) của 07, chạy tiếp nhiều generation trên nhiều seed pool. Nhánh vòng hở có thể lấy đường cong đã công bố của RST làm mốc định tính thay vì chạy lại, nếu thiếu ngân sách. Chỉ khởi động khi 07 cho thấy chọn task theo learner có tác dụng ở 4B.
- **Trạng thái:** giữ `scoping`.
