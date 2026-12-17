# Checklist tự kiểm TASK03

Dấu kiểm chỉ áp dụng cho tiêu chí có minh chứng trong bản làm việc. Mục còn mở cần xác nhận thực tế của nhóm hoặc GitHub.

## A. Phạm vi và độ bao phủ

Đối chiếu [WBS gốc](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) → [ánh xạ Issue](../02-github-projects/02_bang_anh_xa_wbs_issues.md) → [PERT và sáu nhóm công việc ẩn](./02_bang_uoc_luong_pert_wbs.md).

- [x] **C01.** Đủ 10 mã WBS và ánh xạ issue #1–#10. Minh chứng ở tệp 02 và bảng mốc tệp 03.
- [x] **C02.** Có họp, chuẩn bị và làm sạch dữ liệu giả lập, tích hợp, kiểm thử, sửa lỗi, báo cáo và slide. Xem cơ sở ước lượng tệp 02.
- [x] **C03.** Không tính đồng bộ lịch ngoài, huấn luyện mô hình riêng hay triển khai toàn trường. Đối chiếu phạm vi TASK01.
- [x] **C04.** Có bốn nhóm RBS, giờ công, thiết bị, API, dung lượng và chi phí. Xem tệp 01, 02 và 05.

## B. Phương pháp và độ tin cậy

- [x] **C05.** Đủ O, M, P, E và sigma theo công thức. Xem bảng PERT tệp 02.
- [x] **C06.** Đánh dấu các gói sigma từ 2 giờ và giải thích cách giảm rủi ro. Xem tệp 02–03.
- [x] **C07.** Tệp 02 mục 2 đối chiếu công nghệ, đầu ra, số giờ M và hai biên O/P của từng gói. Công nghệ là dự kiến, chưa có số giờ thực tế để đối chiếu.
- [x] **C08.** Focus Factor 0,75 và dự phòng tách riêng 15%. Xem tệp 01, 02 và 05.

## C. Tải và tính khả thi

Xem [quỹ giờ và ma trận](./01_co_cau_va_nang_luc_nguon_luc.md), [bảng điều chuyển](./03_danh_gia_va_can_bang_nguon_luc.md) và [năm câu hỏi khả thi](./05_du_toan_chi_phi_va_ha_tang.md).

- [x] **C09.** Ngày 17/12, nhóm xác nhận đủ 5 người trong 8 tuần sau khi trừ thi, việc cá nhân và nghỉ Tết. Xem tệp 01. Quỹ lịch gốc 111 giờ, lịch thay thế 222 giờ.
- [x] **C10.** Trong phương án sau cân bằng T1–T8, quỹ đã xác nhận đủ 222 giờ, tải cao nhất một tuần 95,24%, chênh toàn kỳ 7,22 điểm phần trăm. Kết quả này không áp dụng cho hạn gốc 27/12 đang thiếu nguồn lực. Xem tệp 03 mục 4–5.
- [x] **C11.** Có ma trận kỹ năng dự kiến, khoảng trống LLM, người dự phòng và giờ hỗ trợ. Thành viên cần xác nhận điểm ở tệp 01.
- [x] **C12.** Có đánh giá dữ liệu giả lập, cấu hình, hạn mức và phương án dùng máy cá nhân/phản hồi mô phỏng. Tệp 05 dẫn bảng giá GPT-5 mini và tính 4.095 VNĐ cho 70 lượt. Cấu hình máy và quyền API còn chờ kiểm tra.

## D. GitHub Projects và Git

- [ ] **C13.** Ngày 17/12/2026 đã đọc lại [Table](https://github.com/users/Maiquangvu206/projects/5/views/1) bằng GitHub CLI. Cả 10 Estimate khớp PERT, tổng 189 giờ. Ngày bắt đầu và kết thúc khớp lịch gốc trong tệp 03 mục 1. Đã đăng và kiểm tra 5 bình luận thay đổi, xem mục 6 tệp 03. Còn mở phần ngày sau cân bằng vì lịch T1–T8 chưa được duyệt và chưa áp dụng lên Project.
- [x] **C14.** Với bản gốc, cả 5 thành viên đã tự rà phần ước lượng và có commit cá nhân mang mã `[task03]`.
- [x] **C15.** Đã kiểm tra nhánh nhom08-66httt2. Các tệp thay đổi so với origin/main trong lịch sử nhánh đều thuộc thư mục nhóm.

## Bảng đối chiếu đóng góp Task 03

| Thành viên | Phần đã rà | Commit |
| --- | --- | --- |
| Vũ Mai Quang | Cơ cấu nguồn lực và quỹ giờ | 549aa64 |
| Đỗ Minh Tiên | Ước lượng PERT | c2d98cb |
| Phan Hoàng Lê Vy | Cân bằng tải | a408183 |
| Đỗ Minh Hiếu | Checklist và minh chứng | 581bc4d |
| Lê Thị Thu Huyền | Hạ tầng, chi phí và dự phòng | e19f213 |

## Đối chiếu dự toán 16/12 và cập nhật 17/12/2026

- **C01–C08.** Giữ 10 Issue. #1–#5 có tài liệu, tương ứng 19 giờ dự toán. #6–#10 xây từ đầu, cần 170 giờ cơ sở. Tổng 189 giờ, phương sai 160,89 h², độ lệch chuẩn 12,68 giờ.
- **C09–C12.** Tổng nhu cầu còn lại 195,50 giờ gồm dự phòng. Ngày 17/12 nhóm xác nhận quỹ 222 giờ. Việc chạy thật còn phụ thuộc cấu hình máy, API và người thay thế ở #7.
- **C13–C15.** Giữ nguyên mốc gốc, tách lịch đề xuất khỏi Project. Năm commit trên thuộc bản trước. Các thành viên cần rà lại phần được phân công theo bảng mới trước khi đồng bộ.
