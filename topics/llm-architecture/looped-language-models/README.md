---
title: "Chủ đề: Looped language model (mô hình lặp khối dùng chung trọng số)"
type: topic
topic: llm-architecture/looped-language-models
status: active
owner:
date: 2026-12-23
---

# Looped language model

- **Looped language model (LoopLM, còn gọi looped transformer hay recurrent-depth model):** lặp lại nhiều lần một khối Transformer dùng chung trọng số để tăng độ sâu hiệu dụng mà không tăng số tham số. Số vòng lặp là một "núm" điều chỉnh lượng tính toán lúc suy luận.
- **Latent reasoning (suy luận ẩn):** tăng tính toán bằng các vòng lặp trong không gian ẩn thay vì sinh thêm token chain-of-thought. Đổi lại, phần suy luận không còn hiện ra dưới dạng văn bản để giám sát.
- **Depth-adaptive inference (độ sâu thích ứng):** token "dễ" thoát vòng lặp sớm, token "khó" lặp thêm, thường nhờ một *exit gate* (cổng thoát) học được hoặc một luật dừng.
- **Vấn đề đặc thù:** sai số tích lũy qua các vòng (ảnh hưởng mạnh tới lượng tử hóa), khó so sánh công bằng với mô hình dense (cùng tham số thì looped tốn nhiều FLOPs hơn, cùng FLOPs thì dense có nhiều tham số hơn), và batching khó vì token trong cùng batch lặp số vòng khác nhau.

**Nguồn và mức tin cậy.** Chủ đề này được tạo ngày 2026-12-23 vì có nhiều submission ICLR 2027 về hướng này (truy vấn "looped transformer", "looped language model", "recurrent depth latent reasoning", "parameter sharing depth recurrence language model" trên OpenReview API, venue `ICLR.cc/2027/Conference/Submission`, ra hơn 50 bài liên quan). **Bản đồ dưới đây dựng chủ yếu từ bài đang review, chưa qua bình duyệt, kết quả có thể đổi.** Bài ẩn danh nên không ghi tác giả. Chỉ đọc abstract. Các mô hình nền được các abstract nhắc tới (Ouro, Huginn, Universal Transformer) chưa được đối chiếu ID arXiv trong phiên này (arXiv API trả HTTP 429), nên chưa đưa vào bảng. Chủ đề **chưa có seed paper được phân tích kỹ**.

## Bản đồ công trình liên quan

Mọi bài trong bảng có trạng thái "ICLR 2027 submission, đang review" (trường `venue` trên OpenReview ngày 2026-12-23).

| Nhánh | Công trình | Ý chính theo abstract |
|---|---|---|
| Công thức huấn luyện | [Closing the Loop: Practical Training Recipes for Looped Language Models](https://openreview.net/forum?id=zsC1D9PH9q) | Huấn luyện từ đầu hai giai đoạn với 310B token (abstract so với 7.7T của Ouro). LoopLM 1.4B hơn mô hình dense cùng tham số, cùng dữ liệu trên cả 12 benchmark (GSM8K +14, MATH +10, DROP +22 điểm). Ở cùng tính toán lúc suy luận tiến gần dense 3.9B với 37% tham số, dù dense rẻ hơn 1.4 lần khi huấn luyện. Chuyển được Qwen3-1.7B-Base dense thành looped |
| So sánh công bằng | [SMELT: Scaling Laws for Compute-Matched MoE Looped Transformers](https://openreview.net/forum?id=RFvMxqnGL9) | Nêu vấn đề: so cùng cỡ thì looped tốn thêm FLOPs, so cùng FLOPs thì looped thường thua vì dense có nhiều tham số hơn. So looped MoE với baseline khớp FLOPs mỗi token, tham số và KV cache; công thức lặp hai lần nửa giữa các lớp và thu hẹp mô hình để trả chi phí |
| Scaling law | [Scaling Laws for Looped Mixture of Experts](https://openreview.net/forum?id=wvQiB7TLyy) | Scaling law đầu tiên (theo tác giả) mô hình hóa chung recurrence, độ thưa MoE, cỡ mô hình và dữ liệu. Độ thưa cho khoảng 3× hiệu quả theo tham số kích hoạt, recurrence cho khoảng 2× theo tổng tham số |
| Khi nào lặp có ích | [What Makes Recurrence Effective in Looped Language Models?](https://openreview.net/forum?id=0mjJmLz7LT) | Lặp thêm có thể cải thiện suy luận vượt độ sâu huấn luyện nhưng **làm giảm năng lực kiến thức**; bài khó hơn không luôn được lợi hơn. Độ sâu hiệu dụng không đủ để dự đoán hành vi. Đề xuất history-state injection giữ kiến thức tốt hơn khi lặp dài |
| Giới hạn tổng quát độ dài | [Beyond the Training Horizon: Mechanisms and Limits of Length Generalization in Looped Transformers](https://openreview.net/forum?id=w5pN56hfMt) | Hai cấu hình looped học hai cơ chế khác nhau trên tác vụ ghép đa thức, máy trạng thái hữu hạn, knowledge graph; cả hai mất tin cậy ở độ sâu lớn, lỗi cục bộ tích lũy vì khả năng tự sửa hạn chế |
| Phản biện looping | [Dual-Mod Attention: Token Recurrence Beats Looping](https://openreview.net/forum?id=6G4PNsgJ3H) | Với các công thức looping được thử, cập nhật mỗi vòng nhỏ dần, độ chính xác ngừng đổi sau khoảng 32 vòng, không vượt số vòng hay độ dài đã huấn luyện. Đề xuất "token recurrence" ghi trạng thái vào KV dạng chỉ-thêm |
| Luật dừng | [What Does Another Loop Buy? Attention Reallocation Tracks the Marginal Value of Test-Time Compute](https://openreview.net/forum?id=mQUR2BQm7r) | Mức phân bổ lại attention giữa hai vòng liên tiếp đạt đỉnh gần chỗ lợi biên lớn nhất rồi giảm khi bão hòa; entropy hay độ đổi hidden state không cho cả hai tính chất. Luật dừng không cần huấn luyện: dừng sau vòng cuối có mức phân bổ lại trên 10% đỉnh, cộng một vòng dự phòng |
| Phục vụ, batching | [Depth-adaptive Inference of Looped Language Models via Continuous Depth Batching](https://openreview.net/forum?id=pluY5EzoJH) | Token lặp số vòng khác nhau không chung được một lượt forward nên vLLM không batch được. Continuous depth batching lập batch mới giữa các bước lặp, quản lý KV cache của vòng lặp, dự đoán token thoát sớm. Trên Ouro 1.4B và Huginn 3.5B, kiến trúc lặp toàn phần hợp với độ sâu thích ứng nhất |
| Speculative decoding | [WaveFront Decoding: Parallelized Self-Speculative Decoding for Looped Language Models](https://openreview.net/forum?id=RIXrEpabOM) | Dùng đầu ra của vòng nông làm bản nháp; vì dùng chung trọng số nên trạng thái ở nhiều vị trí và nhiều độ sâu xử lý được trong một lượt gọi khối, xếp thành "mặt sóng" chéo để nháp và kiểm tra cùng lúc. Không cần huấn luyện |
| Lượng tử hóa | [LoopQ: Quantization for Looped Language Models](https://openreview.net/forum?id=Ww8nQMWeiH) | Dùng chung khối làm LoopLM rất nhạy với PTQ; ba nguồn suy giảm: lệch phân bố theo vai trò, dùng lại trạng thái qua các vòng, sai số đệ quy tích lũy. Ở W4A4, cải thiện tương đối trung bình 67.8% độ chính xác năm tác vụ trên bốn backbone so với PTQ tĩnh mạnh nhất |
| Lượng tử hóa | [Loopy: Low-Bit Quantization Framework for Looped Language Models](https://openreview.net/forum?id=mxQL37KqBY) | Thứ hạng cấu hình lượng tử hóa (channel scaling, rotation) đổi theo độ sâu lặp, nên phải chọn ở đúng độ sâu triển khai; chọn theo loss dự đoán cuối ở độ sâu đích |
| Distillation | [LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models](https://openreview.net/forum?id=wc1I8t7wS6) | Đầu ra ở các độ sâu khác nhau sinh chuỗi suy luận khác độ dài và cấu trúc; giám sát riêng cho từng vòng được chọn. Trên Ouro-2.6B-Base với teacher Qwen3-30B-A3B, hơn baseline trên AIME24, AIME25, AIME26, OlympiadBench, tới 18.9 điểm phần trăm |
| Giám sát an toàn | [On the Chain-of-Thought Monitorability of Looped Language Models](https://openreview.net/forum?id=fvmXyVqc9U) | Đánh giá có hệ thống đầu tiên (theo tác giả) về khả năng giám sát CoT của LoopLM, trên tám tác vụ MonitorBench. Dưới stress test, khả năng giám sát giảm ở một số tác vụ, xu hướng phụ thuộc tác vụ |

## Gap và idea
- [gaps.md](gaps.md)
- Idea: Chưa có idea.

## Ứng viên seed paper
1. **Closing the Loop (zsC1D9PH9q).** Công thức huấn luyện rẻ hơn nhiều (310B token) và cách chuyển mô hình dense sẵn có thành looped; là điểm vào cho LOOP1 và LOOP3. Cần kiểm tra có công bố code và checkpoint không khi bài ra khỏi giai đoạn ẩn danh.
2. **What Makes Recurrence Effective in Looped Language Models? (0mjJmLz7LT).** Kết quả "lặp thêm hại kiến thức" là giả thuyết trực tiếp cho LOOP1.
3. **LoopQ (Ww8nQMWeiH) cùng luật dừng của mQUR2BQm7r.** Hai bài ghép lại cho câu hỏi LOOP2.

## Liên hệ với chủ đề khác
- [ssm-linear-attention](../ssm-linear-attention/README.md): một đường khác để tăng tính toán mà không sinh token (recurrent hybrid giữ state cố định); Dual-Mod Attention so trực tiếp hai đường này.
- [mixture-of-experts](../mixture-of-experts/README.md): SMELT và Loop Scaling Laws ghép looping với MoE.
- [llm-quantization](../../efficient-inference/llm-quantization/README.md): sai số lượng tử hóa của khối dùng chung tích lũy qua các vòng (LoopQ, Loopy).
- [kv-cache-speculative-decoding](../../efficient-inference/kv-cache-speculative-decoding/README.md): WaveFront Decoding và các bài self-speculative cho looped model; KV cache theo vòng lặp.
- [llm-serving-systems](../../ml-systems/llm-serving-systems/README.md): continuous depth batching là bài toán lập lịch mới cho engine phục vụ.
- [reasoning-rl-verifiable-rewards](../../llm-reasoning/reasoning-rl-verifiable-rewards/README.md): latent reasoning là phương án thay cho chain-of-thought dài.
- [jailbreak-safety-alignment](../../llm-security-privacy/jailbreak-safety-alignment/README.md): suy luận ẩn làm giảm khả năng giám sát CoT.
- [vietnamese-llm](../../low-resource-nlp/vietnamese-llm/README.md): chưa thấy LoopLM nào cho tiếng Việt (truy vấn OpenReview 2026-12-23).
