---
title: "Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents"
type: paper-analysis
topic: llm-agents/terminal-task-synthesis
status: draft
owner:
date: 2026-12-22
cite: "Li, Guo, et al. Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents. arXiv:2612.10994, 2026 (v2, 16/12/2026)."
link: https://arxiv.org/abs/2612.10994
code:
---

# Recursive Task Evolution (RTE)

**Tác giả, năm, nơi đăng:** Derek Li, Shaopeng Guo (đồng tác giả chính) và cộng sự, Huawei Noah's Ark Lab. arXiv preprint (cs.LG), v1 ngày 07/12/2026, v2 ngày 16/12/2026.

## Tóm tắt một đoạn
RTE coi việc sinh task huấn luyện cho terminal agent là một phần của vòng học, chứ không phải bước tiền xử lý. Ở mỗi generation, learner hiện tại và một solver (teacher) cố định cùng thử các task ứng viên. Task nào solver giải được mà learner chưa giải được thì làm "parent". Từ parent, hệ thống tạo task con bằng hai toán tử. **Skill grafting** đưa một skill mà learner hay bỏ sót vào task. **State grafting** bắt đầu task mới từ một "decision point" trong trajectory của learner. Một pipeline đa agent (Architect, Builder, Verifier Author bị che thông tin) dựng môi trường và verifier. Sau 2 generation và SFT trên 5.8k trajectory, pass@1 của Qwen3.5-27B trên Terminal-Bench 2.1 tăng từ 42.70% lên 62.64%.

## Bài toán, câu hỏi nghiên cứu
- **Task:** T = (E₀, g, c₀, V) gồm môi trường ban đầu, mục tiêu công khai, ngữ cảnh khởi đầu (có thể chứa lịch sử nếu task bắt đầu giữa trajectory), và verifier chạy được (§3.1).
- **Câu hỏi:** Làm sao mở rộng tập task chạy được sao cho task mới nhắm đúng vào chỗ learner hiện tại còn yếu?
- **Ký hiệu:** ở generation r, learner là π_{r−1} (π₀ là base model), solver μ cố định. Mỗi generation dùng cùng một công thức SFT.

## Phương pháp
- **Chọn parent (App. C, Eq. 2):** B = {T ∈ C : P_μ(T) ≠ ∅, p̂_π^(k)(T) < 1/2}, tức solver pass ít nhất một lần và xác suất learner thành công ít nhất một lần trong k lần thử dưới 1/2.
- **Đột biến:** T′ = M(T; E_t, c_t, ω).
  - *Skill grafting* (t = 0): chọn skill ω từ thư viện 517 skill và 1.697 passage card (§4.1) bằng BM25 + gợi ý LLM + LLM rerank. Có 6 loại mutation (parameter variation, erroneous initial state, workflow deepening, additional constraint, interface recontextualization, role conversion).
  - *State grafting* (t > 0): replay đến bước được Reviewer đánh dấu, khôi phục môi trường trên bản sao, nén lịch sử. Có 3 dạng task con: continuation, recovery, goal-extended. Continuation được chấm bằng V(τ_{<t} ⊕ τ_{≥t}^new).
- **Pipeline dựng task (§3.3, Table 5):** Reviewer → Skill selector → Task Architect → Environment Builder → Verifier Author. Verifier Author chỉ thấy instruction công khai và môi trường. Builder và Verifier Author là agent OpenCode. Sau đó là các gate phía host: môi trường build được, điều kiện ban đầu đúng, verifier từ chối trạng thái chưa sửa, chỉ có thay đổi được phép.
- **Nhận demonstration:** run của solver được nhận khi chạy hợp lệ và đáp ứng yêu cầu công khai, *kể cả khi bỏ qua skill mục tiêu* (App. C).

## Thiết lập thực nghiệm
| Thành phần | Giá trị (nguồn) |
|---|---|
| Base / learner | Qwen3.5-27B |
| Solver (teacher) μ | Cố định, **không nêu tên** trong bản v2 |
| Mô hình dựng task | GLM-5.2 (§3.4, Table 8) |
| Seed | TerminalWorld, Terminal-Lego, procedural families, skill-based synthesis theo kiểu Nemotron-Terminal (§4.1) |
| Lịch trình | 2 generation × 2 round (§4.1, Table 6) |
| Dữ liệu SFT | 5.8k trajectory; khoảng 2.300 từ Gen 2 (Table 6) |
| SFT | 3 epoch, AdamW (0.9/0.95), wd 0.1, LR 1e-5 cosine, batch 128, seq 262,144, không packing (App. D) |
| Đánh giá | Terminal-Bench 2.1, 89 task, 4 seed, Terminus-2/Harbor, T = 1.0, top-p 0.9, tối đa 300 lượt, 6 giờ mỗi lần thử (§4.2) |

## Kết quả chính (kèm bảng nguồn)
| Mô hình | pass@1 | pass@4 | Nguồn |
|---|---|---|---|
| Qwen3.5-27B base | 42.70 | 61.80 | Table 2 († tự chạy) |
| RST-27B (10.8k mẫu SFT) | 48.31 | 59.55 | Table 2 († tự chạy) |
| FACET-Terminal-27B | 47.6 | – | Table 2 (lấy từ báo cáo gốc) |
| Tmax-27B (base Qwen3.6-27B) | 44.9 | – | Table 2 (lấy từ báo cáo gốc) |
| RTE sau Gen 1 | 49.16 | – | Table 6 |
| **RTE-27B (Gen 2)** | **62.64** | **76.40** | Table 2, Table 6 |

- So với base, pass@4 của RTE cao hơn trên 23/89 task và thấp hơn trên 1. Với RST, con số là 8 và 7 (§5.1).
- 13 task mà base chưa giải được lần nào, RTE giải được trong 4 lần thử (§5.1).
- **Verifier (Table 7, 8 task mỗi phương pháp):** tỷ lệ "Both" (nhận lời giải đúng biến thể, từ chối lời giải sai) là RTE 7/8, TMax 5/8, RST 2/8.
- **Dựng task (Table 8, 858 case):** RTE thành công 73.0%, Nemotron-Terminal tái hiện 54.9%. Input token mỗi case là 222.0k so với 10.6k. Nếu tính output rỗng hoặc crash là thất bại, RTE còn 66.0%.
- **Coverage (§5.3, Fig. 5):** với khoảng 200 task, RTE phủ 147 skill (TMax 84, RST 76, FACET 47) và 150 rare skill (RST 25, TMax 26, FACET 14).

## Ablation, phân tích phụ
- **Không có ablation thành phần:** không có bản chỉ skill grafting, chỉ state grafting, hay chọn parent ngẫu nhiên.
- **Table 6** chỉ so sánh giữa các generation. Checkpoint Gen 2 vừa có task do learner mới dẫn hướng, vừa được SFT trên tập lớn hơn (khoảng 2.300 trong 5.8k trajectory cuối đến từ task Gen 2; paper không nêu số trajectory dùng cho checkpoint Gen 1), nên không tách được hai hiệu ứng. *(Đã sửa 2026-12-23: bản trước viết "Gen 2 thêm 2.300", diễn giải chưa chính xác.)*
- **Phân tích skill-gap (§5.2)** dùng Qwen3.5-9B với các bộ dữ liệu khác (TMax, SWE-Smith, Terminal-Lego, RST), không dùng dữ liệu RTE. Trong 19 cặp model–task được chọn có chủ đích, 8 cặp lần ra được skill tương ứng.

## Hạn chế do tác giả nêu
- Seed pool hạn chế, quyết định learner bộc lộ những lỗi nào ở round đầu. Ảnh hưởng của seed lên các generation sau còn là câu hỏi mở (mục Limitations).

## Nhận xét phản biện của nhóm
1. **Lợi thế construction không đồng đều.** Trên 201 seed mà bản tái hiện Nemotron build được, RTE đạt 75.0%, *thấp hơn* bản tái hiện (78.1%). Toàn bộ khoảng cách 73.0 so với 54.9 đến từ 85 seed mà bản tái hiện không build được lần nào (RTE pass 174/255) (App. F.1). Hai pipeline cũng khác nhau về giới hạn build và quy trình repair (chú thích Table 8).
2. **Skill mục tiêu thường không thực sự cần đến.** Trong audit tĩnh (Table 9), chỉ 25.0% task RTE thoả cả 3 tiêu chí. Riêng tiêu chí "Realized in the environment", RTE (47.5%) *thấp hơn* TMax (67.3%). Khoảng tin cậy của chênh lệch là [−10.8, 18.1]. Như vậy luận điểm "skill grafting nhắm đúng skill" chưa được chứng minh. Mức tăng có thể đến từ độ đa dạng và độ khó, chứ không phải từ việc nhắm đúng skill.
3. **Teacher không nêu tên, có thể lẫn với distillation.** Không rõ mức tăng bao nhiêu đến từ teacher mạnh và bao nhiêu đến từ cách chọn task.
4. **Không có kiểm tra contamination** giữa các nguồn seed (TerminalWorld, Terminal-Lego) và 89 task của TB 2.1.
5. **Baseline lấy chéo từ bài khác.** Phần lớn số liệu trong Table 2 lấy từ bài khác, với scaffold và base model khác nhau. Chỉ base và RST được chạy lại.
6. **Kiểm định thống kê mỏng.** Kết quả chính không có CI, chỉ 4 seed ở temperature 1.0. Table 7 chỉ có 8 task mỗi phương pháp, và các task đó khác nhau giữa các phương pháp.
7. **Chi phí không được báo cáo đầy đủ:** không có GPU-hours, không có chi phí rollout của learner và solver. Riêng input token của bước dựng task đã gấp khoảng 21 lần.
8. **Chỉ dùng SFT.** Task có verifier sẵn nhưng không thử RL.

## Gap rút ra → xem `../gaps.md`
