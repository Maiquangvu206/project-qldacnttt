# Đánh giá và cân bằng nguồn lực ngày 17/12/2026

**Giữ mốc gốc 27/12/2026.** Dự toán ngày 16/12 tính 170 giờ cơ sở cho #6–#10 từ đầu. Ngày 17/12, Hiếu đang làm #6, #7–#10 chưa bắt đầu. Chưa có giờ thực hiện và dự báo còn lại cho #6 nên các bảng vẫn dùng toàn bộ 170 giờ làm cơ sở so sánh. Lịch ở mục 4 là phương án đề xuất. GitHub Projects đã cập nhật Estimate và giữ nguyên các ngày gốc.

## 1. Đối chiếu lịch gốc với PERT mới

Nguồn Estimate cũ là [bản Task 02 tại 7782893](https://github.com/Maiquangvu206/project-qldacnttt/blob/7782893f4c7f37a64cf6dccc3fd2bfb6b2a538da/nhom08-66httt2/projects/01-nckh/02-github-projects/02_bang_anh_xa_wbs_issues.md) và nhật ký đối chiếu [Table](https://github.com/users/Maiquangvu206/projects/5/views/1) ngày 12/12. Giá trị mới lấy từ [PERT](./02_bang_uoc_luong_pert_wbs.md). #1–#5 đã có đầu ra. #6 đang trễ hạn 15/12. #7 đến hạn 17/12 nhưng chưa bắt đầu.

| WBS | Issue | Phụ trách | Bắt đầu 2026 | Hạn 2026 | E cũ (h) | E mới (h) | Tăng (h) |
|---|---|---|---|---|---:|---:|---:|
| 1.1.1 | #1 | Maiquangvu206 | 30/11 | 01/12 | 4,00 | 4 | 0 |
| 1.1.2 | #2 | DoMinhTien21 | 02/12 | 03/12 | 5,00 | 5 | 0 |
| 1.1.3 | #3 | phanhoanglevy | 04/12 | 04/12 | 4,00 | 4 | 0 |
| 1.1.4 | #4 | hieuhayho1204 | 05/12 | 05/12 | 3,00 | 3 | 0 |
| 1.1.5 | #5 | huyenthule | 06/12 | 06/12 | 3,00 | 3 | 0 |
| 1.2.1 | #6 | hieuhayho1204 | 07/12 | 15/12 | 12,00 | 36 | 24 |
| 1.2.2 | #7 | DoMinhTien21 | 10/12 | 17/12 | 22,00 | 50 | 28 |
| 1.2.3 | #8 | phanhoanglevy | 14/12 | 20/12 | 12,00 | 30 | 18 |
| 1.3.1 | #9 | phanhoanglevy | 21/12 | 25/12 | 12,00 | 30 | 18 |
| 1.3.2 | #10 | phanhoanglevy | 22/12 | 27/12 | 8,00 | 24 | 16 |
| Tổng | 10 gói | | 30/11 | 27/12 | 85 | 189 | 104 |

## 2. Mức thiếu hụt tại mốc 27/12

| Phạm vi so sánh | Quỹ hữu ích (h) | E (h) | Thiếu trước dự phòng (h) | E kèm 15% (h) | Thiếu sau dự phòng (h) |
|---|---:|---:|---:|---:|---:|
| Toàn bộ 4 tuần gốc | 111,00 | 189 | 78,00 | 217,35 | 106,35 |
| Chỉ #6–#10, tính cả hai tuần 14–27/12 | ≤ 55,50 | 170 | ≥ 114,50 | 195,50 | ≥ 140,00 |

Không cộng hai dòng. Quỹ 55,50 giờ là cận trên vì đã tính cả phần tuần 14–20/12 trôi qua. Chưa có lịch theo ngày để xác định số giờ thực sự còn trống. Không chuyển giờ rảnh trước 14/12 sang giai đoạn sau. Giữ hạn 27/12 đồng nghĩa phải báo thiếu nguồn lực ngay. Đến mốc gốc, nhóm nên trình bày tài liệu và phần chạy được đã kiểm chứng, ghi rõ chức năng chưa đạt. Không tự giảm tiêu chí nghiệm thu.

## 3. Giờ công theo Issue sau khi chia việc

Mỗi dòng gồm cả người phụ trách và người hỗ trợ. Mọi giờ điều chuyển đều nằm trong E, chưa gồm dự phòng.

| Issue | Quang | Huyền | Tiên | Hiếu | Vy | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| #1 | 4 | 0 | 0 | 0 | 0 | 4 |
| #2 | 0 | 0 | 5 | 0 | 0 | 5 |
| #3 | 0 | 0 | 0 | 0 | 4 | 4 |
| #4 | 0 | 0 | 0 | 3 | 0 | 3 |
| #5 | 0 | 3 | 0 | 0 | 0 | 3 |
| #6 | 6 | 6 | 8 | 8 | 8 | 36 |
| #7 | 9 | 9 | 15 | 7 | 10 | 50 |
| #8 | 5 | 5 | 7 | 6 | 7 | 30 |
| #9 | 5 | 5 | 8 | 6 | 6 | 30 |
| #10 | 4 | 4 | 6 | 4 | 6 | 24 |
| Còn lại | 29 | 29 | 44 | 31 | 37 | 170 |
| Cả dự án | 33 | 32 | 49 | 34 | 41 | 189 |

- **#6** Hiếu phụ trách giao diện React và TypeScript trên Vite. Vy làm phần chỉnh phiên, Tiên khởi tạo dự án và kiểm dữ liệu. Quang và Huyền đối chiếu trường nhập, quy tắc và mẫu lỗi.
- **#7** Tiên phụ trách gọi GPT-5 mini qua OpenAI API từ Express trên Node.js và kiểm JSON. Vy hỗ trợ thuật toán lập lịch, Hiếu nối giao diện, Quang và Huyền chuẩn bị quy tắc ưu tiên, dữ liệu mẫu và kiểm kết quả.
- **#8** Vy phụ trách lưu tiến độ vào SQLite, Tiên hỗ trợ cập nhật lịch, Hiếu nối giao diện tiến độ. Quang và Huyền đối chiếu thay đổi với NT-03.
- **#9–#10** Vy chịu trách nhiệm nghiệm thu và báo cáo. Hiếu kiểm thử chéo bằng Vitest và Playwright, Tiên sửa lỗi kỹ thuật và viết hướng dẫn. Huyền kiểm dữ liệu và Quang tổng hợp minh chứng, rà nội dung bảo vệ.

### Đối chiếu kỹ năng và giờ hỗ trợ của #7

Tiên phụ trách #7 nhưng chỉ được phân bổ 15 trong 50 giờ. Bảng sau phân tách 47 giờ M theo [cơ sở PERT](./02_bang_uoc_luong_pert_wbs.md) để tránh mặc định Tiên phải tự viết toàn bộ thuật toán và dịch vụ.

| Khoản trong M | Quang | Huyền | Tiên | Hiếu | Vy | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| Cấu hình Express và OpenAI API | 0 | 0 | 5 | 0 | 0 | 5 |
| Đặc tả yêu cầu và JSON mẫu | 1 | 3 | 2 | 0 | 0 | 6 |
| Kiểm dữ liệu, lỗi và luồng nhập tay | 1 | 2 | 2 | 2 | 1 | 8 |
| Quy tắc và thuật toán xếp lịch | 2 | 1 | 3 | 1 | 7 | 14 |
| Báo phần thiếu giờ | 1 | 1 | 0 | 3 | 0 | 5 |
| Tích hợp và kiểm thử | 3 | 1 | 3 | 1 | 1 | 9 |
| Tổng M | 8 | 8 | 15 | 7 | 9 | 47 |
| Phân bổ chênh lệch E − M | 1 | 1 | 0 | 0 | 1 | 3 |
| Tổng E | 9 | 9 | 15 | 7 | 10 | 50 |

Quang và Huyền chuẩn bị quy tắc, ca mẫu, dữ liệu đối chiếu và kiểm kết quả. Tiên và Vy thực hiện phần thuật toán, Hiếu nối giao diện. Chênh lệch 3 giờ là phần kỳ vọng làm lại đã nằm trong E, không trích thêm từ dự phòng. Nếu Vy chưa đủ năng lực xử lý phần được giao, kích hoạt R05.

### Kiểm tra tải nếu vẫn phải hoàn tất trước 27/12

Ước tính dưới đây dùng toàn bộ quỹ hai tuần cuối làm cận trên, kể cả ngày đã qua. Cột trước giao toàn bộ E cho người phụ trách, cột sau thử áp dụng cách chia hỗ trợ ở mục 3. Đây là phép kiểm tra sức chứa của lịch gốc, không phải lịch giao việc đã duyệt.

| Người | Quỹ tối đa (h) | Trước (h) | Tải trước | Sau (h) | Tải sau tối thiểu | Thiếu sau chia (h) |
|---|---:|---:|---:|---:|---:|---:|
| Quang | 9 | 0 | 0% | 29 | 322,22% | 20 |
| Huyền | 9 | 0 | 0% | 29 | 322,22% | 20 |
| Tiên | 15 | 50 | 333,33% | 44 | 293,33% | 29 |
| Hiếu | 10,50 | 36 | 342,86% | 31 | 295,24% | 20,50 |
| Vy | 12 | 84 | 700,00% | 37 | 308,33% | 25 |
| Tổng | 55,50 | 170 | 306,31% | 170 | 306,31% | 114,50 |

Cả năm người đều vượt 100% sau chia việc nếu giữ nguyên hạn. Phần thiếu 114,50 giờ chưa gồm dự phòng. Không thể giải quyết bằng cách đổi người phụ trách trong cùng quỹ giờ.

## 4. Lịch đề xuất riêng cho phần chưa làm

Giả sử bắt đầu từ tuần trọn vẹn tiếp theo, **21/12/2026 đến 14/02/2027**. Đây là lịch thay thế có điều kiện, tuần đầu trùng tuần cuối kế hoạch gốc và chỉ tính một lần. Từ 17–20/12 Hiếu tiếp tục #6 và báo phần đã làm trước T1. Không giao lại đầu ra đã đạt. Cập nhật lịch bằng ước lượng phần còn lại sau khi kiểm tra, không tự suy ra tỷ lệ hoàn thành từ trạng thái In Progress.

195,50 ÷ 27,75 ≈ 7,05 tuần nên cần ít nhất 8 tuần nguyên với quỹ cả nhóm đã xác nhận ngày 17/12, gồm thời gian sau khi trừ lịch thi và nghỉ Tết. Nếu mất trọn một tuần thì lùi mốc tương ứng đến 21/02/2027 với điều kiện tuần bù đủ giờ.

| Tuần | Khoảng ngày | Phần việc và giờ cơ sở | Quang | Huyền | Tiên | Hiếu | Vy | Tổng | Dư (h) |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| T1 | 21–27/12/2026 | #6 khởi tạo và nhập liệu (23) | 4 | 4 | 6 | 4 | 5 | 23 | 4,75 |
| T2 | 28/12/2026–03/01/2027 | #6 chỉnh phiên (13), #7 thử API (10) | 4 | 4 | 6 | 4 | 5 | 23 | 4,75 |
| T3 | 04–10/01/2027 | #7 xếp lịch, xử lý lỗi (23) | 4 | 4 | 6 | 4 | 5 | 23 | 4,75 |
| T4 | 11–17/01/2027 | #7 nối giao diện (17), #8 lưu trạng thái (6) | 4 | 4 | 6 | 4 | 5 | 23 | 4,75 |
| T5 | 18–24/01/2027 | #8 lập lại lịch, thử NT-03 (24) | 4 | 4 | 6 | 5 | 5 | 24 | 3,75 |
| T6 | 25–31/01/2027 | #9 chạy 5 ca và sửa lỗi (23) | 4 | 4 | 6 | 4 | 5 | 23 | 4,75 |
| T7 | 01–07/02/2027 | #9 hồi quy (7), #10 báo cáo (16) | 4 | 4 | 6 | 4 | 5 | 23 | 4,75 |
| T8 | 08–14/02/2027 | #10 diễn tập, hoàn thiện và bàn giao (8) | 1 | 1 | 2 | 2 | 2 | 8 | 19,75 |
| Tổng | 8 tuần | #6–#10 | 29 | 29 | 44 | 31 | 37 | 170 | 52,00 |

**Kiểm tra các tuần có hai gói.** Giờ theo thứ tự Quang, Huyền, Tiên, Hiếu, Vy. T2 chia #6 (2, 2, 2, 4, 3) và #7 (2, 2, 4, 0, 2). T4 chia #7 (3, 3, 5, 3, 3) và #8 (1, 1, 1, 1, 2). T7 chia #9 (1, 1, 2, 2, 1) và #10 (3, 3, 4, 2, 4). Có thể chuẩn bị độc lập bằng dữ liệu mẫu. Chỉ nối thật sau khi gói trước bàn giao và chỉ chốt báo cáo khi #9 có kết quả.

Tổng quỹ 222 giờ trừ 170 giờ cơ sở và 25,50 giờ dự phòng còn 26,50 giờ. Có thể dành 3,50 giờ mỗi tuần T1–T7 và 1 giờ T8 cho dự phòng chung. Phải kiểm người đủ kỹ năng và giờ thực còn trống, không mặc định phần dư của người khác thay được Tiên. Riêng T5, Hiếu dùng 5/5,25 giờ (95,24%), không nhận thêm việc.

## 5. Cân bằng tải của lịch đề xuất

Ngày lập đề xuất 16/12/2026. Resource Leveling kéo dài lịch riêng vì bốn tuần không đủ. Resource Smoothing chia việc trong tám tuần mà vẫn giữ người chịu trách nhiệm. Trước cân bằng, toàn bộ E thuộc về người phụ trách. Sau cân bằng dùng bảng mục 3, chỉ tính #6–#10. Utilization = giờ giao / giờ hữu ích × 100%.

| Người | Quỹ 8 tuần | Trước (h) | Tải trước | Giao đi | Nhận về | Sau (h) | Tải sau |
|---|---:|---:|---:|---:|---:|---:|---:|
| Quang | 36 | 0 | 0,00% | 0 | 29 | 29 | 80,56% |
| Huyền | 36 | 0 | 0,00% | 0 | 29 | 29 | 80,56% |
| Tiên | 60 | 50 | 83,33% | 35 | 29 | 44 | 73,33% |
| Hiếu | 42 | 36 | 85,71% | 28 | 23 | 31 | 73,81% |
| Vy | 48 | 84 | 175,00% | 61 | 14 | 37 | 77,08% |
| Tổng | 222 | 170 | 76,58% | 124 | 124 | 170 | 76,58% |

Vy quá tải vì một mình phụ trách cả #8–#10. Chuyển 61 giờ hỗ trợ cho bốn người còn lại và nhận 14 giờ ở #6–#7. Sau điều chỉnh, chênh lệch lớn nhất là 7,22 điểm phần trăm trên toàn tám tuần. Dưới 60% là dư tải, 60–85% tối ưu, trên 85% đến 100% cận biên, trên 100% quá tải. Tỷ lệ toàn kỳ không thay thế việc kiểm tra từng tuần.

**Kiểm tra chênh lệch theo tuần.** T1–T4, T6 và T7 dao động từ 76,19% đến 88,89% (chênh 12,70 điểm). T5 dao động từ 80% đến 95,24% (15,24 điểm). T8 dao động từ 22,22% đến 38,10% (15,87 điểm), vì nhóm chỉ còn 8 giờ bàn giao. Mỗi tỷ lệ tính trên quỹ hữu ích riêng của thành viên trước khi dùng dự phòng.

## 6. Kiểm soát thay đổi

### Các điểm bàn giao phụ thuộc

Mốc T1–T8 dưới đây thuộc phương án thay thế. Các ngày chính thức vẫn ở mục 1. Chưa có dữ liệu thời lượng theo ngày và độ trễ của từng quan hệ để kết luận đường găng bằng CPM.

| Bàn giao | Phần có thể làm song song | Điều kiện chuyển bước | Người kiểm tra và mốc đề xuất |
|---|---|---|---|
| #6 sang #7 | Tiên thử dịch vụ bằng dữ liệu mẫu | Hiếu gửi cấu trúc đầu vào và 3 mẫu. Chỉ nối thật sau khi kiểm được trường bắt buộc và giờ rảnh | Tiên, cuối T2 |
| #6 và #7 sang #8 | Vy dựng lưu trạng thái trên SQLite bằng lịch mẫu | Nhận danh sách phiên hợp lệ, phần chưa xếp và ca lỗi không mất dữ liệu | Tiên và Vy, cuối T4 |
| #6–#8 sang #9 | Huyền chuẩn bị dữ liệu, Hiếu viết kịch bản | Chạy xuyên suốt từ nhập đến đổi hạn và giữ việc đã xong trên cùng phiên bản | Hiếu, cuối T5 |
| #9 sang #10 | Quang và Vy soạn khung báo cáo | 5 mã NT có kết quả thực tế và bằng chứng, ghi rõ ca chưa đạt. Không xác nhận nghiệm thu nếu còn lỗi chặn | Hiếu rà T7, Quang duyệt bàn giao T8 |

Nếu #7 chậm một tuần, Vy tiếp tục phần lưu độc lập. Khi chưa nhận phản hồi thật, không chốt tích hợp #8, lùi lượt nghiệm thu liên quan ở #9 và chưa kết luận đạt trong #10. Quang tính lại lịch theo số giờ còn lại của từng người và báo mốc sớm nhất. Không tự động cộng một tuần cho tất cả gói.

### Dự phòng theo năng lực

Đến hết T4, nhóm có 4 × 4,75 = 19 giờ trống theo lịch đề xuất. Riêng Tiên chỉ còn 3 × (7,50 − 6) = 4,50 giờ trong T2–T4 của #7. Nếu Tiên cần thêm 6 giờ trước khi bàn giao thì thiếu 1,50 giờ. Chỉ giao phần kiểm thử có thể thay thế cho Vy sau khi đạt bài thử ở tệp 01, nếu không thì báo Quang điều chỉnh lịch. Không dùng giờ T8 để chứng minh đủ người ở T4.

Nếu #7 tăng từ 50 lên 80 giờ, thiếu 4,50 giờ so với dự phòng. Rà giờ còn lại trước T4, thử luồng với dữ liệu mẫu và đánh giá lại #8–#10. Nếu chưa xác nhận quyền gọi OpenAI API, không ghi đạt phần tích hợp thật. Xem [rủi ro kỹ năng](./01_co_cau_va_nang_luc_nguon_luc.md) và [điều kiện ngân sách](./05_du_toan_chi_phi_va_ha_tang.md).

### Nhật ký đồng bộ GitHub Projects ngày 16/12/2026

Nhóm dùng GitHub CLI cập nhật trường Estimate trên [Project #5](https://github.com/users/Maiquangvu206/projects/5/views/1) vì phải xây dựng từ đầu. #6 tăng từ 12 lên 36 giờ, #7 từ 22 lên 50, #8 và #9 từ 12 lên 30 mỗi gói, #10 từ 8 lên 24. Không đổi người phụ trách, trạng thái hay thời hạn.

Kết quả truy vấn lại #1–#10 theo thứ tự là **4, 5, 4, 3, 3, 36, 50, 30, 30, 24 giờ**, tổng 189 giờ. Start Date và Target Date vẫn khớp mục 1. #11 không có Estimate. [Roadmap](https://github.com/users/Maiquangvu206/projects/5/views/6) sử dụng mốc gốc đến 27/12/2026. Lịch T1–T8 chỉ dùng để đánh giá phương án khả thi.

Bình luận giải trình ngày 16/12/2026 ghi công nghệ dự kiến, lý do thay đổi, E cũ và mới cùng người phụ trách tại [#6](https://github.com/Maiquangvu206/project-qldacnttt/issues/6#issuecomment-7768338080), [#7](https://github.com/Maiquangvu206/project-qldacnttt/issues/7#issuecomment-7768340044), [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8#issuecomment-7768341939), [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9#issuecomment-7768344182), [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10#issuecomment-7768346247).

### Đối chiếu vận hành ngày 17/12/2026

GitHub CLI xác nhận #1–#5 Done, #6 In Progress, #7–#10 Todo. Milestone 1.2 đổi từ 19/12 sang 20/12, không thay đổi ngày từng Issue. Trường **Cảnh báo tiến độ** đã ghi tình trạng #6–#10. #11 đóng Not planned, không có Estimate.

Hiếu báo số giờ đã dùng, đầu ra đã kiểm, lỗi còn lại và giờ cần để xong #6. Tiên báo điều kiện bắt đầu #7 trong ngày 17/12. Quang đối chiếu lại vào 20/12 và 27/12. Dự báo mới cho một gói bằng giờ đã dùng cộng giờ ước lượng còn lại. Tách phần đã dùng khỏi nhu cầu tương lai.

## 7. Sổ rủi ro và vấn đề

Đánh giá ưu tiên theo ảnh hưởng đến nghiệm thu và khả năng thay thế. R01 đã xảy ra. Các mục khác chỉ đóng khi có bằng chứng.

| Mã | Mức | Tín hiệu | Phụ trách | Hành động và bằng chứng đóng |
|---|---|---|---|---|
| R01 | Rất cao | #6 trễ, #7 đến hạn chưa bắt đầu | Quang | Rà hằng ngày từ 17/12. Ghi giờ còn lại, báo thiếu nguồn lực và lấy quyết định về lịch. Chỉ đóng khi có lịch đáp ứng quỹ giờ và được duyệt. |
| R02 | Cao | #7 không gọi được GPT-5 mini hoặc chạm hạn mức | Tiên | Chạy mẫu để tiếp tục kiểm thử. Xác minh lại kết nối thật và ghi mức dùng trước khi chốt #7. |
| R03 | Cao | NT-01 hoặc NT-02 trùng lịch, vượt hạn hoặc không báo thiếu giờ | Tiên | Cô lập đầu vào, sửa thuật toán và lưu kết quả Vitest đạt cả hai ca trước #9. |
| R04 | Cao | NT-03 làm mất trạng thái | Vy | Tái hiện trên SQLite thử, kiểm tra sau tải lại và lưu kết quả Playwright trước #9. |
| R05 | Cao | Vy chưa tự xử lý được lỗi #7 | Tiên | Kiểm tra ghép cặp T2 theo tệp 01. Ghi kết quả chạy độc lập, giữ cảnh báo nếu chưa đạt. |
| R06 | Trung bình | Lịch học hoặc nghỉ thay đổi sau xác nhận | Quang | Rà đầu tuần. Cập nhật tải từng người, chỉ kết thúc điều chỉnh khi không ai vượt 100%. |
| R07 | Trung bình | Máy dự phòng không chạy được demo | Hiếu | Thử trên hai máy trước bàn giao, lưu cấu hình và kết quả NT-01, NT-05. |
