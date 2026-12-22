---
title: Danh mục công trình liên quan, tổng hợp từ các lượt tra
type: related-work
topic: llm-agents/terminal-task-synthesis
status: draft
owner:
date: 2026-12-23
---

# Danh mục công trình liên quan: tổng hợp task cho terminal agent

File này gom mọi công trình mà 12 lượt tra tìm được: vòng 0 dò tài liệu, vòng 1 phản biện, vòng 2 kiểm chéo, tra từ 2026-12-22 đến 2026-12-23. Bảng rút gọn nằm trong [README](README.md). Phân tích từng công trình so với idea nằm trong mục "Kiểm tra novelty" của từng file `ideas/`.

**Cột "Kiểm":**
- ✓: đã mở trang abs/HTML/PDF hoặc kiểm qua arXiv API.
- **TV**: đã đọc toàn văn, có thể bị cắt ở khoảng 100k ký tự đầu.
- ?: chỉ thấy qua kết quả tìm kiếm. Cần mở trang abs trước khi trích dẫn.

Cột "Ý chính" tóm theo abstract hoặc theo lần đọc của agent, chưa phải đọc kỹ. Con số nào định dùng trong paper phải kiểm lại ở bảng gốc.

## 1. Seed paper và tổng hợp task terminal

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| RTE: Recursive Task Evolution | [2612.10994](https://arxiv.org/abs/2612.10994) | TV | Skill/state grafting theo lỗi của learner, SFT; TB 2.1 pass@1 42.70 → 62.64 (Table 2). Xem [phân tích](papers/li-2026-recursive-task-evolution.md) | tất cả |
| RST | [2608.05466](https://arxiv.org/abs/2608.05466) | TV | Tổng hợp đệ quy, 15 round; đo đa dạng, độ khó (§4.1, §5.3–5.4) và độ trôi khỏi benchmark bằng n-gram (Table 2); tự nhận "không phụ thuộc seed" (§1) | 04, 05, 07 |
| Nemotron-Terminal (Data Engineering for Terminal) | [2602.21193](https://arxiv.org/abs/2602.21193) | ✓ | Terminal-Task-Gen; lọc 14-gram với TB 2.0 | 05, 08 |
| FACET | [2608.18580](https://arxiv.org/abs/2608.18580) | ✓ | Giữ ý định gốc và trạng thái thực thi khi tổng hợp; bộ 6k task | 07 |
| CalibForge | [2608.06352](https://arxiv.org/abs/2608.06352) | TV (v3) | Chọn vùng learnable theo bất đồng giữa solver; Phụ lục D: screening bỏ sót biến thể, đã gỡ 405 task; có so có và không có solver feedback ở SFT | 02, 05, 07 |
| TerminalWorld (benchmark) | [2605.22535](https://arxiv.org/abs/2605.22535) | ✓ (trích trong RTE) | Nguồn seed của RTE | 05 |
| Terminal-World | [2605.20876](https://arxiv.org/abs/2605.20876) | ✓ | Skill làm đơn vị tổng hợp, 5.723 môi trường | 07 |
| Terminal-Lego / EGS | [2606.03461](https://arxiv.org/abs/2606.03461) | TV | Teacher mạnh chưa chắc dạy tốt hơn; nguồn seed của RTE | 03, 07 |
| WorkBorne | [2610.14915](https://arxiv.org/abs/2610.14915) | ✓ | Task từ các bước chuyển giữa artifact thật | 07 |
| TerminalHorizon | [2610.13166](https://arxiv.org/abs/2610.13166) | ✓ | Task horizon dài, chỉ thử ở 27B | 08 |
| NexForge | [2607.14186](https://arxiv.org/abs/2607.14186) | TV | Tổng hợp theo năng lực; ablation ở Table 6 | 07 |
| Environment Evolution for Terminal Agents | [2609.04128](https://arxiv.org/abs/2609.04128) | TV | Tiến hóa môi trường 15 generation, vòng hở; so evolution với co-evolution (Fig. 7) | 02, 04 |
| ArtRL | [2612.21970](https://arxiv.org/abs/2612.21970) | TV | Decontam bằng 13-gram; auditor LLM tĩnh làm cổng lọc | 05, 06 |
| SkillSynth | [2604.25727](https://arxiv.org/abs/2604.25727) | ✓ | Tổng hợp theo skill, gắn nhãn skill nhưng không kiểm bằng can thiệp | 06 |
| CLI-Universe | [2606.22883](https://arxiv.org/abs/2606.22883) | ? | Tổng hợp task CLI | 06 |
| Terminal-Universe | [2609.04148](https://arxiv.org/abs/2609.04148) | ? | Tổng hợp môi trường terminal | 03 |

## 2. RL cho terminal và SWE agent

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| TMax | [2606.23321](https://arxiv.org/abs/2606.23321) | TV | RL chỉ dùng outcome reward, 2B–27B; decontam 13-gram với TB 2.0/TB-Lite (App. C.5, Table 11) | 05, 07 |
| SETA | [2607.10891](https://arxiv.org/abs/2607.10891) | ✓ | Scale môi trường terminal, GRPO trên Qwen3-8B | 01 |
| Endless Terminals | [2601.16443](https://arxiv.org/abs/2601.16443) | ✓ | Scale môi trường RL cho terminal | 01 |
| Envs-FORGE | [2608.14312](https://arxiv.org/abs/2608.14312) | TV | Chọn hành động tổng hợp quanh frontier pass rate 0.5 (§3.2, Eq. 2) bằng MILP, rồi GRPO; không có phân tích độ nhạy | 02 |
| T1 | [2609.11042](https://arxiv.org/abs/2609.11042) | ✓ | RL actor-critic, MoE 122B | 01 |
| TraceGym | [2612.23755](https://arxiv.org/abs/2612.23755) | TV | Biến lỗi của learner thành môi trường, RFT → GRPO; có 4B, OOD; sổ H200-hour (Table 7, App. D) | 01, 02, 07, 08 |
| ReTerm | [2610.18484](https://arxiv.org/abs/2610.18484) | TV | GRPO fork từ failure state, Qwen3.5-9B; Table 4 so SFT/GRPO/ReTerm-GRPO trên TB 2.0 | 01 |
| TMin | [2612.04874](https://arxiv.org/abs/2612.04874) | TV | RL terminal rẻ, làm được với tài nguyên học thuật; dải lọc task cố định | 01, 02, 06 |
| AutoEnvScaling | [2610.14163](https://arxiv.org/abs/2610.14163) | TV | Một policy vừa propose vừa solve môi trường terminal (§4.3); Table 3: bỏ solver feedback thì điểm giảm (nhãn hàng bị đảo) | 03, 07, 08 |
| Terminal-RSI | [2610.22192](https://arxiv.org/abs/2610.22192) | TV | Tự cải thiện 5 stage trên terminal, pool task cố định; cùng nhóm với RST | 03, 04 |
| When Terminal-Agent Training Stalls | [2610.02405](https://arxiv.org/abs/2610.02405) | TV | Nguyên nhân khiến RL terminal bị đình trệ | 06 |
| Shepherd | [2605.10913](https://arxiv.org/abs/2605.10913) | ? | Fork rollout để credit assignment trên TB 2.0 | 01 |
| OpenThoughts-Agent | [2606.24855](https://arxiv.org/abs/2606.24855) | TV | Hơn 100 ablation data recipe, 100K mẫu | 07 |
| SWE-RL | [2502.18449](https://arxiv.org/abs/2502.18449) | ✓ | RL trên lịch sử phát triển phần mềm | 01 |
| SkyRL-Agent | [2511.16108](https://arxiv.org/abs/2511.16108) | ✓ | Framework RL multi-turn | 01 |
| DeepSWE | [blog](https://together.ai/blog/deepswe) | ? | RL thuần từ Qwen3-32B; không có arXiv | 01 |
| SPROUT | [2610.14405](https://arxiv.org/abs/2610.14405) | ✓ | Snapshot sau mỗi lượt, branch trong RL cho SWE | 01 |
| SWE-smith | [2504.21798](https://arxiv.org/abs/2504.21798) | ✓ | 50k task SWE | 07 |
| SWE-Gym | [2412.21139](https://arxiv.org/abs/2412.21139) | ✓ | 2.438 task SWE thật | 07 |

## 3. Start-state và reverse curriculum

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| Reverse Curriculum Generation | [1707.05300](https://arxiv.org/abs/1707.05300) | ✓ | Start-state lan dần ra từ đích | 01 |
| R³ | [2402.05808](https://arxiv.org/abs/2402.05808) | ✓ | Reverse curriculum cho reasoning | 01 |
| Depth Before Breadth | [2611.24697](https://arxiv.org/abs/2611.24697) | TV | Reverse-to-forward curriculum, ALFWorld/WebShop | 01 |
| Where to Start | [2610.19349](https://arxiv.org/abs/2610.19349) | TV | Start-state curriculum dưới GRPO, BFCL/AppWorld | 01 |
| Prefix Sampling | [2605.05112](https://arxiv.org/abs/2605.05112) | ✓ | Replay prefix để đưa pass rate về khoảng 50% | 01 |
| Returning to Dev States | [2610.13841](https://arxiv.org/abs/2610.13841) | ✓ | Sandbox snapshot làm trạng thái tìm kiếm | 01 |
| Reach or Solve | [2609.19636](https://arxiv.org/abs/2609.19636) | TV | Checkpoint handoff tách Reach/Solve; frontier chỉ định nghĩa trên ALFWorld/TravelPlanner | 01 |
| VH-GPO | [2610.14000](https://arxiv.org/abs/2610.14000) | TV | Teacher tiếp quản từ failure state trong nhóm GRPO toàn thất bại | 01 |
| Per-Context Reverse Curricula | [2607.26417](https://arxiv.org/abs/2607.26417) | ? (abstract) | Reverse curriculum cho robotics | 01 |
| Thinking Seeds | [2601.21476](https://arxiv.org/abs/2601.21476) | ? | Restart RL từ state của chính model, bài toán suy luận | 01 |
| Prefix-GRPO | [2607.19395](https://arxiv.org/abs/2607.19395) | ✓ | **Đã rút (withdrawn)** ở v2, không trích dẫn | — |

## 4. Curriculum online, UED, chọn task

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| PLR | [2010.03934](https://arxiv.org/abs/2010.03934) | ✓ | Replay level theo regret | 02 |
| PAIRED | [2012.02096](https://arxiv.org/abs/2012.02096) | ✓ | UED đối kháng | 02 |
| ACCEL | [2203.01302](https://arxiv.org/abs/2203.01302) | ✓ | Regret + đột biến level | 02 |
| No Regrets | [2408.15099](https://arxiv.org/abs/2408.15099) | ✓ | Đánh giá lại các proxy regret | 02 |
| POET | [1901.01753](https://arxiv.org/abs/1901.01753) | ✓ | Cùng tiến hóa môi trường và agent | 04 |
| OMNI | [2306.01711](https://arxiv.org/abs/2306.01711) | ✓ | Learning progress + lọc theo độ "thú vị" | 02, 04 |
| OMNI-EPIC | [2405.15568](https://arxiv.org/abs/2405.15568) | ? | Sinh môi trường mở bằng code | 04 |
| MAGELLAN | [2502.07709](https://arxiv.org/abs/2502.07709) | ✓ | LLM agent tự dự đoán learning progress | 02 |
| PACE | [2612.23090](https://arxiv.org/abs/2612.23090) | TV | Curriculum theo tiến bộ trên từng nhóm lỗi, ALFWorld; có baseline PCL (Table 1) | 02 |
| SPG-Select ("What to Practice Next?") | [2611.18818](https://arxiv.org/abs/2611.18818) | TV | Chọn task trong pool cố định, không cập nhật trọng số; ALFWorld/WebShop | 02 |
| SENTINEL | [2606.12908](https://arxiv.org/abs/2606.12908) | ✓ | Tiến hóa task theo điểm yếu, τ-bench, RL | 02, 07 |
| DAPO | [2503.14476](https://arxiv.org/abs/2503.14476) | ✓ | Dynamic sampling, bỏ nhóm toàn đúng/toàn sai | 02 |
| Online Difficulty Filtering | [2504.03380](https://arxiv.org/abs/2504.03380) | ✓ | Lọc prompt theo độ khó khi RL | 02 |
| Data-efficient RL | [2506.05316](https://arxiv.org/abs/2506.05316) | ✓ | Chọn theo độ khó + rollout replay | 02 |
| Self-Evolving Curriculum (SEC) | [2505.14970](https://arxiv.org/abs/2505.14970) | ✓ | Curriculum dạng bandit không dừng | 02 |
| Kalman curriculum | [2607.27610](https://arxiv.org/abs/2607.27610) | ✓ | Ước lượng success bằng Kalman filter | 02 |
| Thompson curriculum | [2611.39369](https://arxiv.org/abs/2611.39369) | ✓ | Thompson sampling cho GRPO | 02 |
| Is it RL or Data? | [2610.25812](https://arxiv.org/abs/2610.25812) | ✓ | GRPO so với RFT trên cùng prompt; dải độ khó tối ưu khác nhau | 01, 02 |
| ReLIFT | [2506.07527](https://arxiv.org/abs/2506.07527) | ? | Xen kẽ SFT và RL theo độ khó | 02 |
| Predicting Task Difficulty Without Rollouts | [2608.05797](https://arxiv.org/abs/2608.05797) | ✓ | Dự đoán độ khó trước khi chạy agent | 08 |

## 5. Self-play, không teacher, thông tin đặc quyền

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| Absolute Zero | [2505.03335](https://arxiv.org/abs/2505.03335) | ✓ | Proposer/solver tự sinh, không dữ liệu ngoài | 03 |
| R-Zero | [2508.05004](https://arxiv.org/abs/2508.05004) | ✓ | Challenger–solver tự tiến hóa | 03 |
| Agent0 | [2511.16043](https://arxiv.org/abs/2511.16043) | ✓ | Agent tự tiến hóa với tool | 03 |
| SPIRAL | [2506.24119](https://arxiv.org/abs/2506.24119) | ✓ | Self-play trên game zero-sum | 03 |
| Self-Challenging Agents | [2506.01716](https://arxiv.org/abs/2506.01716) | ✓ | Code-as-Task cho tool-use | 03 |
| Self-Play SWE-RL | [2512.18552](https://arxiv.org/abs/2512.18552) | ✓ | Một policy vừa chèn vừa sửa bug | 03 |
| SWE-growth | [2611.23876](https://arxiv.org/abs/2611.23876) | TV | Có teacher so với self-play chỉ có student; không có ô "task ngẫu nhiên + cùng teacher" (Table 2–3) | 03 |
| SPADE | [2608.19197](https://arxiv.org/abs/2608.19197) | ✓ | Designer viết môi trường chạy được | 03 |
| Skill Self-Play | [2607.22529](https://arxiv.org/abs/2607.22529) | TV | Proposer cùng tiến hóa với skill library | 03 |
| JOLT | [2610.10447](https://arxiv.org/abs/2610.10447) | TV | Policy làm teacher có thông tin đặc quyền (verifier source) trên Terminal-Bench (Table 2) | 03 |
| SEED | [2607.14777](https://arxiv.org/abs/2607.14777) | TV | Tự distillation từ hindsight skill | 03 |
| π-Play | [2604.14054](https://arxiv.org/abs/2604.14054) | TV | Dùng đường dựng câu hỏi làm thông tin đặc quyền, search QA (Table 3) | 03 |
| Privileged-information configs | [2610.22512](https://arxiv.org/abs/2610.22512) | ✓ | So 16 cấu hình thông tin đặc quyền trên benchmark agentic | 03 |
| PI làm hỏng self-distillation | [2608.04794](https://arxiv.org/abs/2608.04794) | ✓ | Bằng chứng ngược: teacher có PI làm self-distillation kém đi | 03 |
| Student-compatible self-generated data | [2605.31126](https://arxiv.org/abs/2605.31126) | ✓ | Dữ liệu tự sinh có lợi vì tương thích với student | 07 |
| AutoMaster | [2611.26510](https://arxiv.org/abs/2611.26510) | TV | SD trên TB 2.1 (Table A4); giữ instruction trong SFT tốt hơn | 03, 07 |
| LearnWeak | [2605.28775](https://arxiv.org/abs/2605.28775) | TV | Sinh dữ liệu theo điểm yếu, computer-use; Table 6 cùng ngân sách, Table 3 dữ liệu cho chính student | 07 |
| EvoSyn | [2610.12593](https://arxiv.org/abs/2610.12593) | ✓ | Vòng kín theo phản hồi learner, ngoài terminal | 04, 07 |
| Seed-Evolve-X | [2611.38911](https://arxiv.org/abs/2611.38911) | ✓ (abstract) | Tiến hóa seed | 04 |
| STaR | [2203.14465](https://arxiv.org/abs/2203.14465) | ✓ | Self-taught reasoner | 03, 04 |
| ReST-EM | [2312.06585](https://arxiv.org/abs/2312.06585) | ? | Self-training dạng EM | 04 |

## 6. Collapse, quên, tự cải thiện đệ quy

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| Model collapse (Shumailov, Nature 2024) | [2305.17493](https://arxiv.org/abs/2305.17493) | ✓ | Đuôi phân phối biến mất khi train đệ quy | 04 |
| Self-play stall | [2603.02218](https://arxiv.org/abs/2603.02218) | ✓ | Proposer co về phân phối hẹp | 04 |
| Vocab Dropout | [2604.03472](https://arxiv.org/abs/2604.03472) | ✓ | Proposer hack reward | 04 |
| SGS | [2604.20209](https://arxiv.org/abs/2604.20209) | ✓ | Hết thông tin học được mới | 04 |
| Rise-and-collapse | [2606.21090](https://arxiv.org/abs/2606.21090) | TV | Sụp do over-optimization (math, Lean, code) | 04 |
| Recursive training collapse | [2605.23054](https://arxiv.org/abs/2605.23054) | ? | Collapse khi tự huấn luyện đệ quy | 04 |
| Forgetting in self-evolving agents | [2605.09315](https://arxiv.org/abs/2605.09315) | ✓ | Agent tự tiến hóa bị quên năng lực chung | 04 |
| PG-SFT | [2610.00949](https://arxiv.org/abs/2610.00949) | ✓ | SFT trên trajectory agent làm giảm benchmark ngoài mục tiêu | 04 |
| Waiting for Gödel | [2612.06167](https://arxiv.org/abs/2612.06167) | ✓ | Agent tự sửa harness không cải thiện ổn định | 04 |
| Do Agent Optimizers Compound? | [2607.14004](https://arxiv.org/abs/2607.14004) | TV | Các bộ tối ưu agent có cộng dồn được không | 04 |
| The RSI Tax | [2611.13524](https://arxiv.org/abs/2611.13524) | ✓ (abstract) | Chi phí của tự cải thiện đệ quy | 08 |
| Auditing the Product, Not the Recursion | [2610.27610](https://arxiv.org/abs/2610.27610) | ✓ (abstract) | Chỉ 4/26 nghiên cứu so ở cùng ngân sách | 07 |

## 7. Contamination

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| Terminal-Bench | [2601.11868](https://arxiv.org/abs/2601.11868) | ✓ | Canary string chỉ là "symbolic safeguard" | 05 |
| Benchmarks as Software | [2611.08417](https://arxiv.org/abs/2611.08417) | ✓ (abstract) | Khoảng 30% task TB 2.0 có vấn đề, sửa thành TB 2.1 | 05 |
| marin issue #10832 | [GitHub](https://github.com/marin-community/marin/issues/10832) | TV | 404/5.431 task là biến thể TB 2.1, n-gram chỉ bắt 32; SFT 4B: 18.7 so với 18.7 | 05 |
| calibforge-decontam | [GitHub](https://github.com/rdolmedo/calibforge-decontam) | TV | 6 tín hiệu truy hồi + LLM judge; README báo P≈0.8, R≈0.9 ở mức cặp | 05 |
| CalibForge-decontaminated | [HF dataset](https://huggingface.co/datasets/ricdomolm/CalibForge-decontaminated) | ✓ | Bản đã gỡ biến thể; bản 5.431 task gốc chỉ còn trong lịch sử commit | 05 |
| Soft Contamination | [2602.12413](https://arxiv.org/abs/2602.12413) | ✓ | Semantic duplicate làm điểm tăng nhưng chỉ là shallow generalization | 05 |
| Hierarchical contamination detection | [2511.17602](https://arxiv.org/abs/2511.17602) | ✓ | Phát hiện nhiều tầng cho dữ liệu tổng hợp | 05 |
| Tracing the Roots | [2604.10480](https://arxiv.org/abs/2604.10480) | TV | Contamination lan theo phả hệ dataset | 05 |
| SWE-Bench Illusion | [2506.12286](https://arxiv.org/abs/2506.12286) | ✓ | Dấu hiệu ghi nhớ trên SWE-bench | 05 |
| SWE-rebench | [2505.20411](https://arxiv.org/abs/2505.20411) | ✓ | Benchmark liên tục lấy task mới | 05 |

## 8. Verifier, reward hacking, auditor

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| Hacker-Fixer / Terminal Wrench | [2606.08960](https://arxiv.org/abs/2606.08960) | TV | Agent "hacker" thử pass verifier mà không giải task. Các bài cùng nhóm cho số khác nhau (323/1.968; 409/1.860; 331 môi trường) | 06 |
| Terminal Wrench dataset card | [2604.17596](https://arxiv.org/abs/2604.17596) | ✓ (abstract) | Bộ exploit đã xác nhận | 06 |
| Hacker-Fixer follow-up | [2610.15924](https://arxiv.org/abs/2610.15924) | TV | 409/1.860; TB 2.0 47/89 | 06 |
| RIVER | [2608.22631](https://arxiv.org/abs/2608.22631) | TV | Auditor LLM tĩnh; TMax chỉ 35.8% CLEAN; CLEAN được model thứ hai xác nhận 6/15 | 06 |
| envaudit | [GitHub](https://github.com/aryanpatel-ctrl/envaudit) | TV | Mutation trên snapshot, lời giải thay thế, exploit replay; luật tĩnh chỉ bắt 23/90 task held-out. **Mối đe dọa lớn nhất của idea 06** | 06 |
| VerifierBench | [2610.28679](https://arxiv.org/abs/2610.28679) | TV | Audit verifier bằng mutation; loại cả 37 task TB ở bước sàng lọc (App. B) | 06 |
| Auditing Reward Hackability | [2606.16062](https://arxiv.org/abs/2606.16062) | ✓ (§1–2, v4) | 22.4% task SWE-bench Verified nhận patch sai; LLM judge và thực thi đạt κ = 0.41 | 06 |
| Signed RL Envs | [2611.39532](https://arxiv.org/abs/2611.39532) | TV | Release gate: lời giải trung thực được 1, cheat được 0 | 06 |
| PRISM | [2611.11539](https://arxiv.org/abs/2611.11539) | TV | Che tool MCP để tối thiểu quyền; AgentDojo/τ-bench/ToolEmu | 06 |
| Counterfactual Trace Auditing | [2605.11946](https://arxiv.org/abs/2605.11946) | TV | Có hay không có skill thì pass rate gần như không đổi, trace khác hẳn | 06 |
| UTBoost | [2506.09289](https://arxiv.org/abs/2506.09289) | ✓ | Test SWE-bench không đủ, sinh thêm test | 06 |
| State Validity | [2612.05893](https://arxiv.org/abs/2612.05893) | ✓ | Chương trình qua hết test ẩn nhưng sai | 06 |
| Side-effect loopholes | [2610.09142](https://arxiv.org/abs/2610.09142) | ✓ (abstract) | Lỗ hổng side-effect của verifier AppWorld/WorkArena | 06 |
| Leaky Reward Suite | [2607.11022](https://arxiv.org/abs/2607.11022) | ✓ | False positive tự nhiên của RLVR | 06 |
| Online Env Repair | [2611.32037](https://arxiv.org/abs/2611.32037) | ✓ | Vá môi trường trong lúc RL | 06 |
| CATCH | [2609.39533](https://arxiv.org/abs/2609.39533) | TV | Testbed quan sát reward hacking | 06 |
| Gaming Verifiers | [2604.15149](https://arxiv.org/abs/2604.15149) | ✓ | Model khai thác giả định ngầm của verifier | 06 |
| Agentic Benchmark Checklist (ABC) | [2507.02825](https://arxiv.org/abs/2507.02825) | ✓ | Checklist cho benchmark agent | 06 |
| Trajectory judge | [2609.00038](https://arxiv.org/abs/2609.00038) | ✓ | Judge bỏ sót lỗi "im lặng" | 06 |
| False Success | [2606.09863](https://arxiv.org/abs/2606.09863) | ✓ | Agent báo thành công giả | 06 |
| ProgramGen | [2612.03336](https://arxiv.org/abs/2612.03336) | ? | Audit độ mạnh verifier bằng mutation; chưa mở | 06 |
| Meta-Task | [2607.27929](https://arxiv.org/abs/2607.27929) | ? | — | 06 |
| Executable-Contract Audit | [2609.37315](https://arxiv.org/abs/2609.37315) | ? | — | 06 |
| Cross-Context Verification | [2603.21454](https://arxiv.org/abs/2603.21454) | ? | — | 06 |

## 9. Dữ liệu hiệu quả, chi phí, harness, chuyển giao

| Công trình | ID | Kiểm | Ý chính | Idea |
|---|---|---|---|---|
| How Data Scales in Agentic RL | [2610.23946](https://arxiv.org/abs/2610.23946) | TV (khoảng 200k ký tự) | Định giá 9 phương pháp sinh dữ liệu, phân bổ ngân sách tối ưu; có tiền API (App. L, Q); không có terminal | 08 |
| CoTrace | [2610.10426](https://arxiv.org/abs/2610.10426) | TV | Mức tăng SFT phụ thuộc harness | 07, 08 |
| Cross-Benchmark Generalization | [2608.00181](https://arxiv.org/abs/2608.00181) | ✓ | Train trên task MCP, tăng trên SWE-Bench Pro và TB2 | 08 |
| LIMI | [2509.17567](https://arxiv.org/abs/2509.17567) | ✓ | 78 mẫu tuyển chọn cho agentic | 08 |
| STITCH | [2604.00824](https://arxiv.org/abs/2604.00824) | ✓ | Lọc nội dung trajectory SWE | 08 |
| Selecting Long-Horizon Trajectories | [2610.05831](https://arxiv.org/abs/2610.05831) | ✓ (abstract; HTML 404) | Horizon 12K tốt hơn 16K, giảm 30% thời gian huấn luyện | 08 |
| DataSense-Bench | [2610.12190](https://arxiv.org/abs/2610.12190) | ✓ | Chọn dữ liệu chỉ tốt hơn ngẫu nhiên một chút | 08 |
| SWE-Prime | [2608.27449](https://arxiv.org/abs/2608.27449) | ✓ | Chọn ít trajectory cho SWE | 08 |
| AutoGym | [2609.22592](https://arxiv.org/abs/2609.22592) | ✓ | Xây môi trường tự động; abstract không nói chi phí | 08 |
| ScaleEnv | [2602.06820](https://arxiv.org/abs/2602.06820) | ✓ | Scale môi trường; abstract không nói chi phí | 08 |
| CrossEnv | [2611.22777](https://arxiv.org/abs/2611.22777) | ✓ | Môi trường chéo miền; abstract không nói chi phí | 08 |
| Trajectory2Gym | [2610.33568](https://arxiv.org/abs/2610.33568) | ✓ (abstract) | Trajectory thành môi trường | 08 |
| DEPTH | [2611.01927](https://arxiv.org/abs/2611.01927) | ✓ (abstract) | — | 08 |
| RESCUE | [2612.22000](https://arxiv.org/abs/2612.22000) | ? | Sổ chi phí end-to-end | 08 |
| From Manuals to Worlds | [2612.23819](https://arxiv.org/abs/2612.23819) | ? | Sổ chi phí end-to-end | 08 |
| AttnCompress | [2609.08318](https://arxiv.org/abs/2609.08318) | ? | Nén observation | 08 |
| RE-TRAC | [2602.02486](https://arxiv.org/abs/2602.02486) | ? | Nén state | 08 |
| General Agent Evaluation | [2602.22953](https://arxiv.org/abs/2602.22953) | ? | Phương sai theo seed và theo chọn task | 07 |
| Efficient Benchmarking | [2603.23749](https://arxiv.org/abs/2603.23749) | ? | CI cho benchmark agent | 07 |

## 10. Chưa phân loại (chỉ thấy qua tìm kiếm, cần đọc)
ClawLoop 2610.14118 · Socratic-SWE 2606.07412 · COGENT 2612.30374 · SEAL 2605.24426 · NebulaExp-8B 2606.26671 · TopoCurate 2603.01714 · GRAPE 2611.26803 · 2609.17848 · 2610.27645 (bài duy nhất đang trích ReTerm, về computer-use) · EnvOpt (chưa có ID).
