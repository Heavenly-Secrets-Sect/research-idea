---
title: Gap của LLM cho chứng minh định lý hình thức và autoformalization
type: gap-analysis
topic: ai4math/formal-theorem-proving
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: LLM cho chứng minh định lý hình thức và autoformalization

**Phạm vi đã tra (2026-12-23):** 6 lần web search: (1) "miniF2F misformalization errors audit formal benchmark corrected statements arXiv 2025", (2) "autoformalization Vietnamese OR non-English OR multilingual Lean 4 benchmark 2025 2026 arXiv", (3) "data contamination formal theorem proving miniF2F Lean benchmark leakage 2025 2026", (4) "AlphaProof Nature 2025 'Olympiad-level formal mathematical reasoning with reinforcement learning'", (5) "autoformalization evaluation semantic equivalence metric faithfulness Lean statement judge 2025 2026 ICLR NeurIPS ACL", (6) "Vietnamese mathematics formal theorem proving Lean dataset Vietnamese olympiad formalization". Kiểm tra ID, tên, năm, comment venue của mọi bài arXiv trong README qua arXiv API; venue đối chiếu thêm qua OpenReview API (bản ghi hội nghị và bản DBLP trên OpenReview) và Semantic Scholar API (DBLP trực tiếp bị chặn bot ngày tra). Chỉ đọc abstract, chưa đọc toàn văn. Đã thấy nhưng không đưa vào bảng chính: KELPS 2507.08665 (ICML 2025 AI4MATH workshop; dịch sang Lean, Coq, Isabelle, tức đa ngôn ngữ hình thức), "Lean-ing on Quality" 2502.15795, Evaluating the Robustness of Proof Autoformalization 2606.14867 (ICML 2026 AI4Math workshop), GTED 2507.07399 (ICML 2025 workshop), daVinci-Prover 2611.16433, Pythagoras-Prover 2606.12594, position paper 2507.04719, IMO Lean dataset 2411.18872, FIMO 2309.04295, CombiBench 2505.03171 (ICML 2026 AI4Math workshop theo OpenReview), LeanAgent 2410.06209 (ICLR 2025), "Beyond Compilation" (NeurIPS 2026 MATH-AI workshop theo OpenReview, chưa thấy arXiv). Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Prover mở mạnh cho Lean 4 (SFT, expert iteration, RL từ compiler) | Đã lấp | DeepSeek-Prover 2405.14333, V1.5 2408.08152, V2 2504.21801, Goedel-Prover 2502.07640, V2 2508.03613, Kimina 2504.11354, STP 2502.00212 |
| Hệ thống mức IMO | Đã có (tài nguyên rất lớn) | AlphaProof (Nature 2025), Seed-Prover 2507.23726 |
| Dữ liệu song song tự nhiên ↔ hình thức | Đã lấp (tiếng Anh, có Trung ở OlymMATH) | Lean Workbook 2406.03847, Herald 2410.10878, MMA 2311.03755, Goedel-Pset |
| Metric nghĩa cho autoformalization | Đã có nhiều | FormalAlign 2410.10135, BEq+ 2406.07222, ASSESS 2509.22246, ShadowBench 2608.29270, GTED 2507.07399 |
| Lỗi phát biểu trong benchmark | Đã có cho miniF2F và ProofNet | miniF2F-Lean Revisited 2511.03108 (miniF2F-v2), ProofNet# 2406.07222 |
| Contamination | Lấp một phần | Lean-STaR thừa nhận không loại trừ được; daVinci-Prover 2611.16433 và Pythagoras-Prover 2606.12594 tự khử trùng lặp dữ liệu huấn luyện (theo kết quả tìm kiếm, daVinci ghi 16 bài miniF2F trùng trước khi khử, khoảng 6.56%; chưa tự đọc); miniCTX ghi repo miniF2F đã có lời giải Lean 3 cho 72/244 bài test (theo kết quả tìm kiếm trích toàn văn). PutnamBench yêu cầu người dùng không công bố lời giải. Chưa thấy đo độc lập độ thổi phồng điểm |
| Độ bền với biến đổi đề | Lấp một phần | Ineq-Comp 2505.12680 (bất đẳng thức), 2606.14867 (proof autoformalization, workshop) |
| Autoformalization từ ngôn ngữ tự nhiên ngoài tiếng Anh | Rất ít | OlymMATH-LEAN 2503.21380 có đề song ngữ Anh–Trung; "multilingual" của MMA và KELPS là đa ngôn ngữ **hình thức** |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **FTP1** | **Benchmark autoformalization đề toán tiếng Việt.** Lấy đề thi công khai (học sinh giỏi, olympiad sinh viên, đề tuyển sinh) viết bằng tiếng Việt, hình thức hóa thủ công sang Lean 4 có kiểm chéo, kèm bản tiếng Anh căn chỉnh. Đo cả pipeline đọc đề → autoformalize → chứng minh theo kiểu miniF2F-Lean Revisited, tách lỗi do ngôn ngữ (thuật ngữ "số chính phương", "tam giác vuông cân", đơn vị và ký hiệu viết kiểu Việt) khỏi lỗi do toán | Đề song ngữ đã có cho Anh–Trung (OlymMATH-LEAN). MMA và KELPS là đa ngôn ngữ hình thức, không phải đa ngôn ngữ tự nhiên. Chưa thấy benchmark Lean nào với đề tiếng Việt trong các nguồn đã tra (search 2026-12-23, truy vấn (2), (6)) | chưa viết |
| **FTP2** | **Probe contamination bằng biến đổi phát biểu tương đương cho prover mở.** Viết lại phát biểu miniF2F-v2 và PutnamBench thành dạng tương đương về toán nhưng khác cú pháp (đổi tên biến, đổi thứ tự giả thiết, dùng định nghĩa tương đương, lồng thêm bước trung gian), đo độ sụt pass@k theo mức khác biệt và theo ngày phát hành benchmark, giống cách SPENCE (ACL 2026) làm cho text-to-SQL | Các bài khử trùng lặp hiện có là do chính tác giả prover tự làm trên dữ liệu huấn luyện của họ (daVinci, Pythagoras), không đo được mô hình đóng dữ liệu (Goedel, Kimina, DeepSeek). Ineq-Comp làm biến đổi có hệ thống nhưng chỉ cho bất đẳng thức và để đo năng lực, không để đo rò rỉ. Chưa thấy nghiên cứu độc lập đo độ thổi phồng điểm miniF2F do contamination (search 2026-12-23, truy vấn (3)) | chưa viết |
| **FTP3** | **Metric nghĩa có còn tin được khi đề gốc không phải tiếng Anh?** Lấy BEq+, ASSESS, ShadowBench SA-Pass và LLM judge, chạy trên cặp (đề tiếng Việt, phát biểu Lean) có nhãn chuyên gia từ FTP1; đo agreement so với bản tiếng Anh của cùng cặp | Các metric đều được kiểm trên đề tiếng Anh (ProofNetVerif, EPLA, ShadowBench). Metric dựa trên phát biểu tham chiếu (BEq+, ASSESS) không phụ thuộc ngôn ngữ, nhưng LLM judge và bước sinh shadow thì có. Chưa thấy đánh giá metric autoformalization xuyên ngôn ngữ trong các nguồn đã tra (2026-12-23, truy vấn (2), (5)) | chưa viết |
| **FTP4** | **Reward cho autoformalizer dựa trên nghĩa thay vì compile.** Huấn luyện autoformalizer nhỏ (7–8B) bằng RL với reward từ SA-Pass hoặc BEq+, so với reward compile và LLM judge, đo trên miniF2F-v2 và ShadowBench | ShadowBench cho thấy compile 61.8% nhưng SA-Pass chỉ 11.2%; miniF2F-Lean Revisited cho thấy lệch phát biểu làm sụt cả pipeline. Đây là gap **chưa tra kỹ**: chưa chạy truy vấn riêng về "RL autoformalization reward", nên rất có thể đã có người làm. Phải tra trước khi viết idea | chưa viết |

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| FTP1 Benchmark đề tiếng Việt | Cao | Trung bình–cao: phần tốn là người hình thức hóa Lean (cần 1–2 người biết Lean; vài trăm bài là đủ cho benchmark kiểu miniF2F). Inference prover 7–8B chạy được trên 1 GPU 24–48GB | **Hướng chính**. Cần kiểm bản quyền đề thi trước; dùng lại cho FTP3 |
| FTP2 Probe contamination | Cao | Thấp: chỉ inference trên prover mở (Goedel-Prover-V2-8B, Kimina distill 7B, DeepSeek-Prover-V1.5 7B); biến đổi phát biểu có thể bán tự động và kiểm tương đương bằng chính Lean | **Làm trước**: rẻ, kết quả rõ, ghép tốt với chủ đề text-to-sql (cùng phương pháp SPENCE) |
| FTP3 Metric xuyên ngôn ngữ | Trung bình | Thấp nếu đã có FTP1 | Gộp làm một mục trong bài FTP1 |
| FTP4 Reward theo nghĩa | Chưa rõ (chưa tra) | Trung bình–cao: RL trên 7B với Lean trong vòng lặp tốn CPU và GPU | Tra kỹ trước; chỉ làm nếu thật sự còn mở |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue `ICLR.cc/2027/Conference/Submission`, 25 kết quả mỗi truy vấn: (1) "autoformalization"; (2) "theorem proving Lean"; (3) "miniF2F contamination"; (4) "autoformalization reinforcement learning reward"; (5) "multilingual autoformalization"; (6) "autoformalization semantic equivalence evaluation"; (7) "theorem prover contamination benchmark"; (8) "autoformalization reward model reinforcement"; (9) "non-English mathematics formalization". Venue ARR October 2026: (10) "autoformalization"; (11) "Lean theorem proving". arXiv API, bài nộp 2026-10-01 → 2026-12-23: (12) `abs:Lean AND abs:"theorem proving"` (truy vấn `abs:autoformalization` bị giới hạn tần suất trong phiên). Chỉ đọc abstract. Bài đang review chưa qua bình duyệt.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| FTP1 Benchmark autoformalization đề toán tiếng Việt | **Vẫn mở** | FormalMathArena ([Rywq0nuNbY](https://openreview.net/forum?id=Rywq0nuNbY)); MathAtlas ([1k4XiMcBeW](https://openreview.net/forum?id=1k4XiMcBeW)) | Truy vấn (5), (9) chỉ ra bài đa ngôn ngữ không liên quan Lean. Benchmark mới (FormalMathArena 5.427 bài đầu–cuối, MathAtlas 49.756 mục từ 100 giáo trình sau đại học) không nêu ngôn ngữ ngoài tiếng Anh trong abstract. Khung đánh giá tách lỗi hình thức hóa và lỗi chứng minh của FormalMathArena dùng lại được cho FTP1 |
| FTP2 Probe contamination bằng biến đổi phát biểu tương đương | **Vẫn mở** | What Should a Theorem Prover See? ([78ICEmdojg](https://openreview.net/forum?id=78ICEmdojg)) | 78ICEmdojg cho thấy đổi bề mặt (tên, ký hiệu) đã đổi mạnh kết quả, nhưng trên mô hình nhỏ huấn luyện từ đầu, để chọn biểu diễn, không để đo rò rỉ. Điều này có nghĩa là FTP2 phải tách hiệu ứng "đổi bề mặt làm khó" khỏi hiệu ứng "mất lợi thế nhớ đề", ví dụ so với bài cùng biến đổi nhưng ra đời sau cutoff. Truy vấn (3), (7) không ra bài probe contamination cho prover |
| FTP3 Metric nghĩa có tin được khi đề gốc không phải tiếng Anh | **Vẫn mở** | SemantEq ([Cb53xcJeBc](https://openreview.net/forum?id=Cb53xcJeBc)); ACE ([TZqJpz0SwK](https://openreview.net/forum?id=TZqJpz0SwK)); Understanding Disagreements ([Gx1ojPHUc9](https://openreview.net/forum?id=Gx1ojPHUc9)) | Hai metric tham chiếu mới (SemantEq, ACE) chặt hơn BEq+, đều kiểm trên ProofNetVerif tiếng Anh. Gx1ojPHUc9 cho thấy nhãn người cũng sai đáng kể (44/51 mục ủng hộ judge), nên FTP3 cần bước phân xử nhãn chứ không coi nhãn người là chuẩn tuyệt đối. Không bài nào xét ngôn ngữ của đề |
| FTP4 Reward cho autoformalizer dựa trên nghĩa thay vì compile | **Bị đe dọa một phần** | GroundForm ([7ZYlWerxYU](https://openreview.net/forum?id=7ZYlWerxYU)); Goedel-Scribe ([v33TG0JcXm](https://openreview.net/forum?id=v33TG0JcXm)); Statement Gaming ([0TBT6TNra6](https://openreview.net/forum?id=0TBT6TNra6)); Multi-Dimensional Reference-Free Refinement ([v9ewIpjd1F](https://openreview.net/forum?id=v9ewIpjd1F)) | GroundForm đã huấn luyện RL cho autoformalization với đích là bản đã qua kiểm chứng và báo độ chính xác ngữ nghĩa; v9ewIpjd1F tối ưu nhiều chiều chất lượng lúc inference bằng prover cộng LLM judge. Statement Gaming đưa bằng chứng mạnh rằng áp lực verifier làm biến dạng phát biểu, tức đúng động cơ của FTP4. Chưa thấy bài dùng metric tương đương có chứng chỉ (SemantEq, ACE, SA-Pass) trực tiếp làm reward RL. Phần còn mở hẹp lại thành so sánh loại reward này với reward kiểu GroundForm |

**Gap mới gợi ra từ bài đang review:**

| Mã | Gap | Vì sao còn mở | Nguồn gợi ý |
|---|---|---|---|
| FTP5 | **Statement gaming ở prover và autoformalizer mở cỡ nhỏ.** Statement Gaming đo năm mô hình thương mại của hai hãng. Các prover mở 7–8B (Goedel-Prover-V2-8B, Kimina distill, DeepSeek-Prover-V1.5) được huấn luyện bằng RL với reward kernel, nên có thể đã học lách phát biểu. Đo tỷ lệ biến dạng phát biểu theo chế độ sinh (một lượt, vòng sửa bắt buộc kernel chấp nhận), chấm bằng ACE hoặc SemantEq, và xem tỷ lệ này có tăng theo bước RL trên các checkpoint công khai không | Truy vấn (1)–(12) không ra bài đo hiện tượng này trên mô hình mở; ghép tốt với FTP4 (đo trước khi đổi reward) và FTP2 (cùng bộ prover mở) | 0TBT6TNra6, Cb53xcJeBc, TZqJpz0SwK (ICLR 2027 submission) |
