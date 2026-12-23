---
title: Gap của 3D Gaussian Splatting và tái dựng feed-forward
type: gap-analysis
topic: 3d-vision/gaussian-splatting
status: draft
owner:
date: 2026-12-23
seed_papers: []
---

# Gap: 3D Gaussian Splatting và tái dựng feed-forward

**Phạm vi đã tra (2026-12-23):** 12 lần web search: (1) feed-forward 3DGS 2026 dựa trên VGGT, pose-free; (2) feed-forward 4DGS từ video một camera; (3) chuẩn hóa nén 3DGS (MPEG, JPEG) và benchmark nén; (4) 3DGS SLAM dùng prior feed-forward; (5) TRELLIS và sinh 3D native; (6) stress-test mô hình feed-forward in the wild; (7) nén đầu ra của feed-forward 3DGS; (8) feed-forward 3DGS với vật thể tạm thời (transient, distractor); (9) và (10) độ bất định, dự đoán lỗi render cho feed-forward 3DGS; (11) bias văn hóa trong text-to-3D; (12) nén 4D feed-forward. Thêm một lần tra chéo với chủ đề VLA (3DGS sinh góc nhìn cho dữ liệu robot). Mở trang arXiv abs của mọi bài trong README. Chỉ đọc abstract, chưa đọc toàn văn. Mọi gap "mở" cần tra lại ở bước `scoping`.

## A. Đã có người làm

| Câu hỏi | Trạng thái | Công trình |
|---|---|---|
| Render thời gian thực chất lượng cao từ ảnh có pose | Đã lấp | 3DGS 2308.04079, Mip-Splatting 2311.16493 |
| Tái dựng hình học và pose không cần SfM | Đã lấp | DUSt3R 2312.14132, MASt3R 2406.09756, VGGT 2503.11651, π3 2507.13347, DA3 2511.10647 |
| Sinh Gaussian feed-forward từ ảnh chưa có pose | Đã lấp | NoPoSplat 2410.24207, AnySplat 2505.23716, TokenSplat 2603.00697, Off The Grid 2512.15508 |
| Feed-forward 3DGS với ảnh in the wild, vật thể tạm thời | Đã có | Wild3R 2606.11894, WildAnySplat 2611.31023, 2608.26951 |
| Feed-forward geometry gãy khi phân phối lệch | Đã có (geometry, pose) | 2609.24839, RealX3D 2512.23437, SpatialArena 2611.32816 |
| Mô hình feed-forward có "biết" khi nó sai pose không | Đã có (pose, cặp ảnh) | 2610.35806 |
| Độ bất định từng pixel cho 3DGS | Đã có (per-scene) | PRIMU 2508.02443, 2603.22786 |
| 4D feed-forward từ video một camera | Đã có, đang cạnh tranh | 4DGT 2506.08015, MoVieS 2507.10065, C4G 2605.31595, GAMMA 2612.04905 |
| Nén 3DGS tối ưu từng cảnh | Đã lấp, đang chuẩn hóa | LightGaussian 2311.17245, HAC 2403.14530, survey 2407.09510; MPEG GSC (theo kết quả tìm kiếm) |
| Nén đầu ra feed-forward 3DGS | Đã có | TinySplat 2506.09479, CodecSplat 2605.25563. D-FCGS 2507.05859 (nén 3DGS động feed-forward) đã bị rút, không tính |
| SLAM dựa trên prior feed-forward | Đã có | MASt3R-SLAM 2412.12392, VGGT-SLAM 2505.12549, VGGT-SLAM 2.0 2601.19887, Flash-Mono 2604.03092, VGGT-GS SLAM 2609.19628 |

## B. Còn mở

| Mã | Gap | Vì sao còn mở | Idea |
|---|---|---|---|
| **GS1** | **Feed-forward 3DGS có biết khi nào render sẽ hỏng không.** Probe trên đặc trưng đóng băng của AnySplat hoặc mô hình tương tự để dự đoán lỗi render theo vùng ở góc nhìn mới, rồi dùng làm cổ: tin kết quả feed-forward, hay chạy thêm vài trăm bước tối ưu từng cảnh, hay báo cần chụp thêm | 2610.35806 làm cho lỗi pose trên cặp ảnh, không phải lỗi render. PRIMU và 2603.22786 làm cho 3DGS tối ưu từng cảnh, cần ảnh holdout hoặc residual. ATSplat (2607.20417, theo kết quả tìm kiếm, chưa mở trang abs) học MLP xấp xỉ lỗi render nhưng để thêm Gaussian, không để từ chối. Chưa thấy cơ chế từ chối và chuyển sang tối ưu (search 2026-12-23: "uncertainty estimation feed-forward 3D Gaussian splatting", "feed-forward Gaussian splatting confidence uncertainty head ... abstain fallback") | chưa viết |
| **GS2** | **Kiểm toán lỗi tích hợp khi ghép module đóng băng.** Ma trận {VGGT, π3, DA3, CUT3R} × {đầu sinh Gaussian có pose: MVSplat, TokenGS...}: đo riêng phần do pose, do hệ tọa độ, do tỉ lệ; mở rộng sang chuỗi video (submap) và sang 4D | 2610.23039 chỉ thử một cặp (VGGT + TokenGS) trên DL3DV và MipNeRF360, và cho thấy phần lớn suy giảm do lệch hệ tọa độ, lệch tỉ lệ chứ không do pose. SpatialArena cũng nhấn mạnh căn chỉnh sai làm sai lệch so sánh. Chưa thấy kiểm toán trên nhiều cặp mô hình (dựa trên search 2026-12-23 về feed-forward 3DGS 2026 và stress-test) | chưa viết |
| **GS3** | **Cảnh tĩnh với vật thể tạm thời dày đặc, chụp bằng điện thoại.** Bộ dữ liệu nhỏ (vài chục cảnh) ở phố đông xe máy, chợ, mặt tiền cửa hàng, có ảnh sạch tham chiếu; đánh giá các phương pháp lọc distractor feed-forward (2608.26951, WildAnySplat, Wild3R) khi tỉ lệ pixel tạm thời cao và có motion blur | Các phương pháp hiện có thử trên benchmark distractor và WildCity (200 cảnh). Từ abstract không thấy mức mật độ transient. Chưa tra cụ thể dữ liệu ở Đông Nam Á hay mật độ transient cao; đây là giả thuyết cần tra ở bước `scoping` (search 2026-12-23: "feed-forward Gaussian splatting transient distractors moving objects in-the-wild") | chưa viết |
| **GS4** | **Độ trung thành văn hóa của image/text-to-3D.** Đo TRELLIS và mô hình mở tương tự khi sinh vật thể Việt Nam (nón lá, áo dài, đồ thờ, kiến trúc đình) từ ảnh và từ văn bản, có người Việt chấm. Tách lỗi do bước text-to-image và do bước image-to-3D | Search 2026-12-23 ("text-to-3D cultural bias non-Western objects benchmark multilingual prompts") chỉ ra benchmark văn hóa cho text-to-image (C3 2307.02971, WORLDVIEW EMNLP 2026, theo kết quả tìm kiếm), không ra bài nào cho 3D. Repo TRELLIS khuyên sinh ảnh trước, nên bias có thể nằm ở bước 2D | chưa viết |

Góc tiếng Việt: chỉ GS4 có liên quan trực tiếp đến ngôn ngữ. GS3 liên quan đến bối cảnh chụp ở Việt Nam, không phải ngôn ngữ. GS1, GS2 không có góc ngôn ngữ tự nhiên.

## Ưu tiên đề xuất

| Gap | Novelty | Chi phí | Gợi ý |
|---|---|---|---|
| GS1 Dự đoán lỗi render và cờ từ chối | Cao | Thấp: mô hình đóng băng, chỉ huấn luyện probe; tính lỗi render thật trên DL3DV, RealEstate10K | **Hướng chính**. Có ứng dụng ngay cho SLAM và cho VLA5 |
| GS2 Kiểm toán ghép module đóng băng | Trung bình–cao | Thấp: chỉ inference, một GPU 24–48 GB | **Làm trước**, vì công cụ đo dùng lại cho GS1 |
| GS4 Văn hóa trong image/text-to-3D | Trung bình–cao | Thấp: inference, vài trăm prompt, chi phí nằm ở người chấm | Phù hợp nhóm ở Việt Nam; cần tra thêm bài 3D trước khi chốt |
| GS3 Transient dày đặc | Trung bình | Trung bình: tự thu dữ liệu, cần ảnh sạch tham chiếu | Đóng góp chủ yếu là dữ liệu; kết hợp được với GS1 |

## C. Đối chiếu với bài đang review (tra 2026-12-23)

**Truy vấn đã chạy (2026-12-23).** OpenReview `/notes/search`, venue ICLR 2027 Submission: (1) "feed-forward Gaussian splatting", (2) "3D Gaussian splatting", (3) "pose-free reconstruction VGGT", (4) "uncertainty Gaussian splatting", (5) "4D Gaussian dynamic scene", (6) "image-to-3D generation", (7) "in-the-wild transient Gaussian splatting", (8) "feed-forward reconstruction failure prediction", (9) "cultural 3D generation", (10) "VGGT Gaussian head", (11) "3D reconstruction benchmark evaluation". arXiv advanced search (abstract, nộp 2026-10-01 → 2026-12-23, cs): (12) "feed-forward Gaussian splatting", (13) "Gaussian splatting uncertainty", (14) "Gaussian splatting transient", (15) "image-to-3D cultural". Chỉ đọc abstract. Nhánh feed-forward 3DGS rất đông trong ICLR 2027 (truy vấn (1) trả đủ 25 kết quả, hầu hết là kiến trúc và nén); bảng chỉ giữ bài chạm vào các gap. Truy vấn (9), (15) không ra bài nào về văn hóa trong sinh 3D.

| Gap | Đánh giá | Bài liên quan | Ghi chú |
|---|---|---|---|
| GS1 Feed-forward 3DGS biết khi nào render sẽ hỏng, có cờ từ chối | **Bị đe dọa một phần** | VERA (sB5mcl9gNu), Beyond Coverage (qW9RS4cS4n), Gate3R (5fhvojTixh), 2612.15426, QuantileGS 2611.21253 | Ba mảnh của GS1 đều đã có người làm riêng: dự đoán bản đồ rủi ro lỗi dày cho VGGT (VERA, nhưng là lỗi depth, không phải lỗi render ở góc mới); dự đoán lỗi render từ một ảnh render, chuyển chéo cảnh (Beyond Coverage, nhưng cho 3DGS tối ưu từng cảnh); cổng bỏ prior rồi quay về đường dự phòng (Gate3R, nhưng là prior đầu vào). Conformal cho 3DGS (2612.15426, QuantileGS) cũng chỉ cho tối ưu từng cảnh. Chưa thấy ghép thành: dự đoán lỗi render của mô hình feed-forward rồi quyết định tin, tối ưu thêm hay xin chụp thêm (theo abstract). Phải dùng VERA và Beyond Coverage làm baseline |
| GS2 Kiểm toán lỗi khi ghép module đóng băng | **Bị đe dọa một phần** | 2612.17828, GSteeR 2612.07225, aFYfsGf69Z, InfiniSplat v2 (oSTZF0NgBO) | 2612.17828 tìm ra một lỗi tích hợp cụ thể do tỉ lệ (near-plane cố định với VGGT không có tỉ lệ thật). GSteeR làm phương pháp giảm nhạy với quy ước tọa độ và tỉ lệ khi đổi backbone. Chưa thấy ma trận nhiều cặp {backbone hình học} × {đầu sinh Gaussian} tách riêng lỗi do pose, tọa độ, tỉ lệ (theo abstract). Phần kiểm toán vẫn còn, và nay có sẵn hai loại lỗi đã biết để kiểm |
| GS3 Vật thể tạm thời dày đặc, chụp bằng điện thoại | **Vẫn mở** (phần dữ liệu) | 1F9W34KhUv, DF³-3DGS 2612.32404, Wild-NVS (5dWjXQoyPp), T-FastGS (hLt3FEd3sO), TRACE (2k89hingFi) | Thêm ít nhất hai phương pháp lọc distractor cho feed-forward (một không huấn luyện) và một benchmark ảnh internet. Không bài nào nêu mức mật độ vật tạm thời hay cảnh phố đông xe máy (theo abstract). Danh sách baseline cho GS3 dài thêm; đóng góp vẫn chủ yếu là dữ liệu |
| GS4 Độ trung thành văn hóa của image/text-to-3D | **Vẫn mở** | Không có | Không thấy bài nào. Gần nhất là các bài văn hóa cho VLM hoặc sinh video (PjHrWZT3Pm, 5r4G7p1vaq trong kết quả truy vấn (9)), không xét 3D |
| **GS5 (mới)** | **Vẫn mở** | Gợi ra từ aFYfsGf69Z, VERA (sB5mcl9gNu) | **Phát hiện đầu vào "không tái dựng được" trước khi feed-forward.** aFYfsGf69Z cho thấy VGGT, MASt3R, DUSt3R, Fast3R vẫn dựng hình học và hỗ trợ chéo view cho ảnh của các cảnh không liên quan, kể cả nhiễu. Như vậy probe dự đoán lỗi kiểu GS1 có thể bị đánh lừa nếu chỉ đọc đặc trưng của backbone. Chưa thấy bài nào đánh giá tín hiệu tin cậy (confidence của VGGT, VERA) trên đầu vào ngoài phân phối như thế (theo abstract, 2026-12-23). Nên làm như một phần kiểm tra bắt buộc của GS1 |

**Ảnh hưởng tới ưu tiên.** GS1 vẫn là hướng chính nhưng phải đổi phần novelty: không còn là "dự đoán lỗi" mà là quyết định ba lựa chọn (tin, tối ưu thêm, chụp thêm) cho mô hình feed-forward, có kiểm tra GS5. GS2 vẫn "làm trước" được, có thêm hai lỗi đã biết để làm đối chứng dương. Thư mục `ideas/` chưa có, nên không có idea nào bị ảnh hưởng.
