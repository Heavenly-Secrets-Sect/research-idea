---
title: Nhật ký kiểm tra novelty và số liệu
type: verification-log
topic: llm-agents/terminal-task-synthesis
status: draft
owner:
date: 2026-12-23
---

# Nhật ký kiểm tra: tổng hợp task cho terminal agent

## Quy trình

| Vòng | Ngày | Số agent | Việc làm | Kết quả |
|---|---|---|---|---|
| Đọc seed | 2026-12-22 | 1 | Đọc toàn văn RTE (PDF v2), đối chiếu Table 2, 6–9, App. C–F | [Phân tích paper](papers/li-2026-recursive-task-evolution.md) |
| 0: dò tài liệu | 2026-12-22 | 4 (mỗi agent 2 gap) | Web search standard/extended, mở trang abs, viết idea theo template | 8 idea, [bản đồ tài liệu](README.md) |
| 1: phản biện | 2026-12-22 | 4 (mỗi agent 2 idea) | Cố tìm bài đã làm trước, ≥8 truy vấn mỗi agent, đọc toàn văn 3–4 bài gần nhất, chấm điểm | Cả 8 idea phải THU HẸP, không idea nào bị bỏ |
| 2: kiểm chéo | 2026-12-23 | 4 (agent mới) | Không tin vòng 1, mở lại nguồn kiểm từng nhận định (ĐÚNG/SAI/KHÔNG KIỂM ĐƯỢC), tìm bài đã làm phần claim sau khi thu hẹp, đề xuất gộp | 7 idea `scoping`, 1 `dropped`; gộp thành 2 bài |

Truy vấn, bảng kiểm số liệu và URL đã đọc của từng vòng nằm ở cuối mỗi file `ideas/NN-*.md`.

## Kết quả kiểm số liệu vòng 1 (do vòng 2 thực hiện)

| Idea | Số nhận định kiểm | Đúng | Sai hoặc đúng một phần | Không kiểm được |
|---|---|---|---|---|
| 01 | 9 | 9 (số liệu) | 1 lỗi vị trí (state grafting ở §3.5) | 1 (cách ReTerm chọn fork) |
| 02 | 11 | 9 | 2 (Envs-FORGE; PACE có baseline PCL) | 0 |
| 03 | 10 | 9 | 0 | 1 (control random-subset của AutoMaster) |
| 04 | 12 | 10 | 2 (mốc entropy của RST; diễn giải Fig. 7 của Environment Evolution) | 0 |
| 05 | 7 | 6 | 1 (RST Table 2 đã đo độ trôi theo round) | 0 |
| 06 | 8 | 6 | 2 (số nguồn của Hacker-Fixer; nhãn Terminal Wrench không thuần thực thi) | 0 |
| 07 | 14 | 9 | 5 (SD của AutoMaster; số bảng NexForge; baseline CoTrace; diễn giải 2.300 trajectory của RTE; nguồn 19 cặp ở §5.2) | 0 |
| 08 | 12 | 9 | 2 (2610.23946 có tính tiền API; nhãn "screening" của TraceGym) | 1 (chi phí của AutoGym/ScaleEnv/CrossEnv) |
| **Tổng** | **83** | **67** | **15** | **3** |

Không lỗi nào làm đổi hướng kết luận. Các lỗi đã được sửa tại chỗ trong file idea và đánh dấu "đã sửa vòng 2".

## Lỗi của chính nhóm đã sửa
- **RTE Table 6:** khoảng 2.300 trong 5.8k trajectory *đến từ* task Gen 2. Bản đầu ghi "Gen 2 thêm 2.300", không chính xác. Đã sửa trong `gaps.md` và file phân tích paper.
- **Bản tóm tắt đầu tiên** về RTE do agent đọc HTML tạo ra, và phần sau §3.6 là tóm tắt do model sinh. Mọi số liệu trong file phân tích đã được đối chiếu lại với PDF.

## Phát hiện đáng chú ý về RTE (từ PDF)
- Chênh lệch construction success (73.0% so với 54.9%) đến hoàn toàn từ 85 seed khó. Trên 201 seed còn lại, RTE đạt 75.0%, bản tái hiện Nemotron đạt 78.1% (App. F.1).
- Tỷ lệ task mà môi trường thực sự hỗ trợ target skill ("Realized in env"): RTE 47.5%, TMax 67.3% (Table 9).
- §3.2 và App. C (Eq. 2) định nghĩa p̂ khác nhau.
- Solver μ không được nêu tên. Không có bước decontamination, không có ablation thành phần.

## Các bài đe dọa trực tiếp nhất (theo idea)

| Idea | Bài | Đã làm gì |
|---|---|---|
| 01 | ReTerm 2610.18484 | GRPO từ failure state trên terminal 9B, có so với SFT (Table 4) |
| 02 | Envs-FORGE 2608.14312, TMin 2612.04874 | Luật chọn theo pass rate cố định trên terminal, không có độ nhạy |
| 03 | AutoEnvScaling 2610.14163, 2610.22512 | Terminal không cần teacher; so 16 cấu hình thông tin đặc quyền |
| 04 | RST 2608.05466, Terminal-RSI 2610.22192 | 15 round vòng hở; 5 stage tự cải thiện |
| 05 | calibforge-decontam, RST Table 2 | Phát hiện biến thể TB 2.1; độ trôi theo round bằng n-gram |
| 06 | envaudit, Hacker-Fixer 2606.08960, RIVER 2608.22631 | Mutation, exploit replay; hack ở quy mô corpus; auditor tĩnh |
| 07 | CalibForge 2608.06352, LearnWeak 2605.28775 | Có và không có solver feedback ở SFT terminal; dữ liệu theo điểm yếu cùng ngân sách |
| 08 | 2610.23946, 2608.05797 | Phân bổ ngân sách sinh dữ liệu; dự đoán độ khó không cần rollout |

## Điểm mù và việc cần làm ở vòng sau
- [ ] Tra danh sách bài trích dẫn RTE, TraceGym, Hacker-Fixer, CalibForge, LearnWeak khi Semantic Scholar hết lỗi 429.
- [ ] Theo dõi `envaudit` hằng tuần, vì nó đe dọa trực tiếp idea 06.
- [ ] Đọc phụ lục cuối của các bài bị cắt ở khoảng 100k ký tự (RST, OpenThoughts-Agent, NexForge, CoTrace, LearnWeak).
- [ ] Mở trang abs cho các ID còn `?` trong [related-work.md](related-work.md) trước khi trích dẫn.
- [ ] Kiểm submission ICLR/ICML 2027 khi OpenReview mở công khai.
