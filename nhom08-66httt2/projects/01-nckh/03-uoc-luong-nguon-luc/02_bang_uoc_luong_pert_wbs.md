# Báo cáo tính PERT theo WBS cấp 3 • Nhóm 08 • 66HTTT2

## 1. Phương pháp và quy ước

Nhóm ước lượng **85,00 giờ công** cho 10 gói trong phạm vi. Giờ công gồm cả phần hỗ trợ. Loại trừ yêu cầu thay đổi #11, đồng bộ Google Calendar và huấn luyện mô hình riêng. Xem [bảng ánh xạ WBS](../02-github-projects/02_bang_anh_xa_wbs_issues.md) và [ngân sách](./05_du_toan_chi_phi_va_ha_tang.md).

- O, M, P là số giờ thuận lợi, khả dĩ nhất và bất lợi, với 0 < O ≤ M ≤ P.
- Kỳ vọng Eᵢ = (Oᵢ + 4Mᵢ + Pᵢ)/6. Độ lệch chuẩn σᵢ = (Pᵢ − Oᵢ)/6. Phương sai Vᵢ = σᵢ² (h²). Cảnh báo khi σᵢ ≥ 2 giờ.
- Mỗi milestone và toàn dự án dùng E_tổng = ΣEᵢ và σ_tổng = √(ΣVᵢ) với giả định các gói độc lập. Nếu lỗi API ảnh hưởng đồng thời đến #7–#9, độ bất định thực tế có thể cao hơn.
- Chỉ làm tròn khi hiển thị đến hai chữ số thập phân. Trường Estimate trên [GitHub Projects](https://github.com/users/Maiquangvu206/projects/5/views/1) lấy E gần nhất theo giờ nguyên, từ 0,5 làm tròn lên. Cả 10 giá trị E đã nguyên, khớp [bảng tải](./03_danh_gia_va_can_bang_nguon_luc.md) trước dự phòng.

## 2. Bảng PERT chi tiết

| Mã WBS | Issue | Tên gói công việc | Phụ trách R | O (h) | M (h) | P (h) | E (h) | σ (h) | V = σ² (h²) | Cảnh báo | Cơ sở ước lượng (Basis of Estimates) | Phi nhân lực |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---|---|---|
| 1.1.1 | [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | Viết tổng quan và mục tiêu SMART | Maiquangvu206 | 2 | 4 | 6 | 4,00 | 0,67 | 0,44 | Thường | Ví dụ trước và sau đổi lịch, ba mốc SMART, một lượt họp chốt mục tiêu | Máy cá nhân và 1 tệp Markdown |
| 1.1.2 | [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | Chốt phạm vi web demo và tiêu chí nghiệm thu | DoMinhTien21 | 3 | 5 | 7 | 5,00 | 0,67 | 0,44 | Thường | Một luồng chính, quy tắc xếp lịch, 5 ca NT và rà chéo | Máy cá nhân, 5 bộ thử |
| 1.1.3 | [#3](https://github.com/Maiquangvu206/project-qldacnttt/issues/3) | Lập cây và từ điển WBS | phanhoanglevy | 2 | 4 | 6 | 4,00 | 0,67 | 0,44 | Thường | Cây 3 cấp, từ điển 10 gói và kiểm phụ thuộc | Máy cá nhân, 1 tệp Markdown |
| 1.1.4 | [#4](https://github.com/Maiquangvu206/project-qldacnttt/issues/4) | Lập ma trận RACI | hieuhayho1204 | 1 | 3 | 5 | 3,00 | 0,67 | 0,44 | Thường | 10 dòng RACI và đối chiếu 5 người | Máy cá nhân, 1 ma trận |
| 1.1.5 | [#5](https://github.com/Maiquangvu206/project-qldacnttt/issues/5) | Soạn quy trình kiểm soát thay đổi | huyenthule | 1 | 3 | 5 | 3,00 | 0,67 | 0,44 | Thường | Mẫu phiếu, ví dụ CR-01 và một lượt rà | Máy cá nhân, 1 phiếu mẫu |
| 1.2.1 | [#6](https://github.com/Maiquangvu206/project-qldacnttt/issues/6) | Xây dựng màn hình nhập và chỉnh kế hoạch | hieuhayho1204 | 8 | 11 | 20 | 12,00 | 2,00 | 4,00 | ⚠ Cao | 1 form, kiểm tra 3 mẫu nhập, 1 màn hình sửa phiên và tích hợp giao diện | Máy cá nhân, 3 mẫu nhập |
| 1.2.2 | [#7](https://github.com/Maiquangvu206/project-qldacnttt/issues/7) | Tích hợp gợi ý AI và xếp phiên học | DoMinhTien21 | 12 | 20 | 40 | 22,00 | 4,67 | 21,78 | ⚠ Cao | 1 tích hợp LLM, bộ kiểm cấu trúc, xếp lịch và xử lý thiếu giờ/lỗi AI | Tối đa 45 lượt LLM, 0 giờ GPU |
| 1.2.3 | [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8) | Theo dõi tiến độ và lập lại lịch | phanhoanglevy | 6 | 11 | 22 | 12,00 | 2,67 | 7,11 | ⚠ Cao | 2 luồng xác nhận, lưu tiến độ, xếp lại lịch, tích hợp và sửa lỗi | Máy cá nhân, 2 luồng thử |
| 1.3.1 | [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9) | Chạy nghiệm thu NT-01 đến NT-05 | phanhoanglevy | 6 | 11 | 22 | 12,00 | 2,67 | 7,11 | ⚠ Cao | Chuẩn bị và làm sạch dữ liệu giả lập, 5 ca NT, ghi lỗi và chạy lại | 5 bộ thử, tối đa 25 lượt LLM |
| 1.3.2 | [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10) | Tổng hợp báo cáo và hướng dẫn chạy demo | phanhoanglevy | 4 | 8 | 12 | 8,00 | 1,33 | 1,78 | Thường | 1 báo cáo, hướng dẫn chạy, chuẩn bị slide và diễn tập | Máy cá nhân, 1 báo cáo và 1 bộ slide |

Ví dụ #7 có E = (12 + 4 × 20 + 40)/6 = 22 giờ, σ = 28/6 ≈ 4,67 giờ và V = (28/6)² ≈ 21,78 h².

### Phân rã kịch bản khả dĩ nhất M

| Issue | Đầu việc và giờ công cấu thành | M (giờ) | Điều làm tăng lên P |
| --- | --- | ---: | --- |
| #1 | Họp chốt mục tiêu 1 giờ, viết tổng quan và SMART 2 giờ, rà ví dụ 1 giờ | 4 | Phải viết lại mục tiêu sau góp ý |
| #2 | Liệt kê chức năng và giới hạn 1 giờ, viết quy tắc và ca thử 3 giờ, rà chéo 1 giờ | 5 | Phải làm lại ca vì hiểu khác phạm vi |
| #3 | Lập cây 1 giờ, viết từ điển 2 giờ, rà phụ thuộc 1 giờ | 4 | Đổi cách chia gói và cập nhật mã |
| #4 | Chuẩn bị mã 1 giờ, lập ma trận 1 giờ, so phân công 1 giờ | 3 | Có gói chưa rõ người chịu trách nhiệm |
| #5 | Viết quy trình 1 giờ, điền CR-01 1 giờ, rà WBS/RACI 1 giờ | 3 | Phải sửa tiêu chí duyệt và đóng phiếu |
| #6 | Màn hình nhập 4 giờ, kiểm dữ liệu 2 giờ, chỉnh phiên 3 giờ, nối luồng và sửa lỗi 2 giờ | 11 | Đổi cấu trúc dữ liệu hoặc sửa lỗi giao diện nhiều bước |
| #7 | Cấu hình gọi AI 4 giờ, kiểm phản hồi 4 giờ, xếp lịch 7 giờ, tích hợp và sửa lỗi 5 giờ | 20 | API giới hạn lượt gọi hoặc phản hồi sai, phải chỉnh bộ xếp lịch |
| #8 | Lưu tiến độ 3 giờ, xếp lại lịch 5 giờ, nối luồng và sửa lỗi 3 giờ | 11 | Lịch mới ghi đè việc đã hoàn thành |
| #9 | Rà dữ liệu 2 giờ, chạy năm ca 4 giờ, ghi lỗi và chạy lại 5 giờ | 11 | Lỗi nối luồng khiến nhiều ca phải chạy lại |
| #10 | Viết báo cáo 3 giờ, hướng dẫn và dữ liệu mẫu 2 giờ, slide và diễn tập 3 giờ | 8 | Phải chạy lại demo để lấy minh chứng |

Kịch bản O giả định đầu vào và tiêu chí đã rõ, dữ liệu mẫu dùng được và chỉ cần một lượt rà. Với gói kỹ thuật, O còn giả định dùng lại được giao diện hoặc quy tắc hiện có. P phản ánh phần có khả năng phải làm lại như nêu trong bảng. Các số là ước lượng ban đầu để thành viên trực tiếp thực hiện rà, chưa phải giờ đã làm.


### Căn cứ chọn hai biên O và P

Các kịch bản dưới đây là giả định lập kế hoạch có thể kiểm tra khi thực hiện. Cột cuối cho biết số giờ làm lại cộng vào M để đạt P. Cả ba kịch bản đều giữ nguyên đầu ra và tiêu chí nghiệm thu.

| Issue | Khi thuận lợi (O) | Phần phát sinh so với M khi bất lợi (P) |
|---|---|---|
| #1 | 2 giờ nếu đã thống nhất mục tiêu, chỉ cần viết và rà ví dụ | 4 + 2 = 6 giờ khi phải sửa ba mốc SMART và rà lại ví dụ |
| #2 | 3 giờ nếu dùng ngay được luồng đã chốt và mẫu ca thử | 5 + 2 = 7 giờ để sửa quy tắc ưu tiên và đối chiếu lại 5 ca |
| #3 | 2 giờ nếu danh sách 10 đầu ra và quan hệ phụ thuộc đã rõ | 4 + 2 = 6 giờ khi phải tách lại nhánh, sửa mã và kiểm tra phụ thuộc |
| #4 | 1 giờ nếu có sẵn phân công và chỉ cần đối chiếu 10 dòng | 3 + 2 = 5 giờ khi phải thống nhất lại người chịu trách nhiệm và rà chéo |
| #5 | 1 giờ nếu mẫu và luồng duyệt đã có, chỉ cần kiểm tra CR-01 | 3 + 2 = 5 giờ để sửa điều kiện duyệt, thử lại phiếu và đối chiếu WBS |
| #6 | 8 giờ nếu dùng lại được trường nhập và bộ kiểm dữ liệu | 11 + 5 giờ sửa biểu mẫu + 4 giờ nối lại và thử 3 mẫu = 20 giờ |
| #7 | 12 giờ nếu phản hồi đúng cấu trúc và dùng lại được quy tắc xếp lịch | 20 + 6 giờ xử lý phản hồi lỗi + 8 giờ sửa xếp lịch + 6 giờ kiểm tra tích hợp = 40 giờ |
| #8 | 6 giờ nếu dùng lại được cấu trúc lưu và hàm xếp lịch | 11 + 6 giờ sửa lưu trạng thái + 5 giờ kiểm lại hai luồng = 22 giờ |
| #9 | 6 giờ nếu dữ liệu dùng ngay và cả 5 ca đạt ở lượt đầu | 11 + 6 giờ tái hiện và sửa lỗi liên luồng + 5 giờ chạy hồi quy, cập nhật phiếu = 22 giờ |
| #10 | 4 giờ nếu phiếu kết quả và khung báo cáo đã sẵn sàng | 8 + 2 giờ lấy lại minh chứng + 2 giờ cập nhật slide và diễn tập = 12 giờ |

### Rà soát 6 nhóm công việc ẩn trước khi cộng giờ

| Công việc ẩn | WBS cấp 3 và Issue | Phần giờ đã tính trong M |
|---|---|---|
| 1. Họp định kỳ và họp xử lý rủi ro | 1.1.1 (#1), 1.1.5 (#5) | #1 dành 1 giờ công để họp chốt mục tiêu. #5 lồng ghép họp định kỳ và xử lý rủi ro thay đổi phạm vi trong 1 giờ rà WBS/RACI. |
| 2. Thu thập, làm sạch và gắn nhãn dữ liệu | 1.3.1 (#9) | 2 giờ chuẩn bị 5 bộ dữ liệu giả lập, gắn mã NT-01 đến NT-05 để đối chiếu với từng ca thử. |
| 3. Tích hợp các thành phần | 1.2.1–1.2.3 (#6–#8) | #6 nối biểu mẫu với bộ xếp lịch (2 giờ), #7 nối phản hồi AI với bộ xếp lịch (5 giờ), #8 nối tiến độ với chức năng xếp lại lịch (3 giờ). Các khoản này gồm cả sửa lỗi tích hợp. |
| 4. Kiểm thử, sửa lỗi và chỉnh sửa tài liệu | 1.3.1 (#9) | 4 giờ chạy 5 ca và 5 giờ ghi nhận lỗi, sửa lỗi hệ thống, cập nhật tài liệu và chạy lại. |
| 5. Viết báo cáo NCKH | 1.3.2 (#10) | 3 giờ viết báo cáo, tách khỏi 2 giờ soạn hướng dẫn và chuẩn bị dữ liệu mẫu. |
| 6. Chuẩn bị slide và kịch bản bảo vệ | 1.3.2 (#10) | 3 giờ làm slide, viết kịch bản và diễn tập demo. |

Các khoản trên đã nằm trong M của từng gói. Ví dụ, #9 có M = 2 + 4 + 5 = 11 giờ. Khi cộng lên milestone 1.3, nhóm chỉ dùng E của #9 một lần, tức (6 + 4 × 11 + 22)/6 = 12 giờ.

## 3. Tổng hợp Bottom-Up

Nhóm cộng E của từng Issue cấp 3 lên WBS cấp 2. Milestone 1.1 gồm #1–#5 (4 + 5 + 4 + 3 + 3 = 19 giờ), 1.2 gồm #6–#8 (12 + 22 + 12 = 46 giờ) và 1.3 gồm #9–#10 (12 + 8 = 20 giờ). Sau khi cộng ba milestone, nhóm tính dự phòng một lần trên tổng 85 giờ công.

| WBS cấp 2 | Tên Milestone | Số gói | ΣO (h) | ΣM (h) | ΣP (h) | ΣE (h) | ΣV (h²) | σ hợp nhất (h) | Nhận xét rủi ro |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1.1 | Xác định và kiểm soát phạm vi | 5 | 9 | 19 | 29 | 19,00 | 2,22 | 1,49 | Chủ yếu do phải rà lại phạm vi |
| 1.2 | Thiết kế và xây dựng web demo | 3 | 26 | 42 | 82 | 46,00 | 32,89 | 5,73 | Chiếm gần 75% phương sai, chủ yếu do #7 |
| 1.3 | Kiểm thử và bàn giao | 2 | 10 | 19 | 34 | 20,00 | 8,89 | 2,98 | Có thể phải chạy lại các ca kiểm thử |
| **Tổng** | **Toàn dự án** | **10** | **45** | **80** | **145** | **85,00** | **44,00** | **6,63** | Ưu tiên kiểm tra tích hợp sớm |

| Khoản mục | Cách tính | Giờ công |
|---|---|---:|
| Cơ sở | 19 + 46 + 20 | 85,00 |
| Contingency Reserve | 15% × 85 | 12,75 |
| Kế hoạch có dự phòng | 85 + 12,75 | **97,75** |
| Quỹ giờ hữu dụng | 18 + 18 + 30 + 21 + 24 | 111,00 |
| Còn lại | 111 − 97,75 | 13,25 |

Nhóm chọn 15% vì có bốn gói cảnh báo. Mức 10% chỉ cho 8,50 giờ, trong khi riêng #7 có thể vượt kỳ vọng 18 giờ. Mức 15% gần bằng hai độ lệch chuẩn và phù hợp nếu nhóm thử sớm bằng phản hồi AI giả lập. Nếu #7 tiến gần 40 giờ, cần rà lại phân công vì dự phòng chung sẽ thiếu 5,25 giờ ngay cả khi các gói khác đúng kỳ vọng.

## 4. Khoảng tin cậy và đánh giá khả thi

Theo xấp xỉ chuẩn, tổng giờ công có kỳ vọng 85 giờ và độ lệch chuẩn √44 ≈ 6,63 giờ. Các khoảng dưới đây dùng √44 trước khi làm tròn.

| Mức bao phủ xấp xỉ | Công thức | Cận dưới (h) | Cận trên (h) | Quỹ 111 h còn lại ở cận trên |
|---|---|---:|---:|---:|
| 68,26% | E ± 1σ | 78,37 | 91,63 | 19,37 |
| 95,45% | E ± 2σ | 71,73 | 98,27 | 12,73 |
| 99,73% | E ± 3σ | 65,10 | 104,90 | 6,10 |

Kế hoạch 97,75 giờ thấp hơn cận trên 2σ khoảng 0,52 giờ. Với Z = (97,75 − 85)/√44 ≈ 1,92, xác suất một phía để tổng công không vượt kế hoạch khoảng 97,27%. Tổng quỹ bốn tuần đủ ở cận trên 3σ. Tuy nhiên [phân tích theo tuần](./03_danh_gia_va_can_bang_nguon_luc.md) cho thấy tuần 3 chỉ còn tối đa 3,75 giờ trên kế hoạch, nên không thể mặc định dùng cả 12,75 giờ dự phòng cho #7. Đây là đánh giá về tổng công. Các gói có thể chạy song song và phụ thuộc nhau nên cần kiểm tra lịch từng người trước khi kết luận về ngày bàn giao.

## 5. Cảnh báo các gói có σ ≥ 2 giờ

| WBS | Issue | P − O (h) | σ (h) | Nguyên nhân | Biện pháp giảm thiểu |
|---|---|---:|---:|---|---|
| 1.2.1 | #6 | 12 | 2,00 | Đổi cấu trúc đầu vào | Chốt cấu trúc với #7 và thử 3 mẫu nhập trước khi nối giao diện |
| 1.2.2 | #7 | 28 | 4,67 | API giới hạn lượt gọi hoặc trả sai cấu trúc | Dùng phản hồi giả lập, kiểm tra cấu trúc và thử ca thiếu giờ trước khi gọi API thật |
| 1.2.3 | #8 | 16 | 2,67 | Xếp lại lịch ghi đè tiến độ | Lưu trạng thái trước khi xếp lại và đối chiếu các phiên đã hoàn thành ở cả 2 luồng |
| 1.3.1 | #9 | 16 | 2,67 | Lỗi tích hợp khiến nhiều ca phải chạy lại | Cố định 5 bộ dữ liệu, chạy thử một ca xuyên suốt rồi kiểm thử hồi quy sau sửa lỗi |

Nếu #7 đã dùng 18 giờ và còn 6 giờ dự kiến, dự báo mới là 24 giờ. Chênh 2 giờ so với E đưa vào lượt rà tải. Giữ E cơ sở, ghi riêng giờ đã dùng, giờ còn lại, nguyên nhân và người đủ quỹ để hoàn tất. Quỹ dự phòng 12,75 giờ là quỹ chung, chỉ sử dụng khi xác định được người và khung giờ có thể làm.

## Checklist tự kiểm tra P01–P10

- [x] `P01`. Bao phủ 100% gói WBS Cấp 3 In-Scope, khớp 1-1 với GitHub Issues; không đưa Out-of-Scope vào bảng.
- [x] `P02`. Đã bao gồm đủ 6 nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ).
- [x] `P03`. 100% dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `O = M - x%`, `P = M + x%` cho toàn bảng.
- [x] `P04`. 100% dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$.
- [x] `P05`. 100% dòng có `Basis of Estimates` định lượng, kiểm chứng được.
- [x] `P06`. Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học.
- [x] `P07`. Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$ (không cộng tuyến tính $\sigma_i$).
- [x] `P08`. Tách riêng dòng `Contingency Reserve` trong khoảng `10%–20%` và giải thích căn cứ chọn tỷ lệ.
- [x] `P09`. Đánh dấu cảnh báo và đề xuất biện pháp giảm thiểu cho các gói có $\sigma$ lớn.
- [x] `P10`. Giá trị `E` sau quy tròn khớp với trường `Estimate` trên GitHub Projects và bảng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`.
