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
- [x] **C07.** Mỗi gói có cơ sở ước lượng cụ thể. Xem cột cơ sở ở tệp 02.
- [x] **C08.** Focus Factor 0,75 và dự phòng tách riêng 15%. Xem tệp 01, 02 và 05.

## C. Tải và tính khả thi

Xem [quỹ giờ và ma trận](./01_co_cau_va_nang_luc_nguon_luc.md), [bảng điều chuyển](./03_danh_gia_va_can_bang_nguon_luc.md) và [năm câu hỏi khả thi](./05_du_toan_chi_phi_va_ha_tang.md).

- [x] **C09.** Cả 5 thành viên đã xác nhận quỹ giờ trong tệp 01 sau khi trừ lịch học, thi và việc cá nhân.
- [x] **C10.** Theo quỹ giờ đã xác nhận, phương án không quá tải và độ chênh cả dự án là 12,50 điểm phần trăm. Tuần 1, 2 và 4 còn chênh trên 20 điểm. Xem phân tích theo tuần tại tệp 03.
- [x] **C11.** Có ma trận kỹ năng dự kiến, khoảng trống LLM, người dự phòng và giờ hỗ trợ. Thành viên cần xác nhận điểm ở tệp 01.
- [x] **C12.** Có đánh giá dữ liệu giả lập, cấu hình, hạn mức và phương án dùng máy cá nhân/phản hồi mô phỏng. Xem tệp 05. Cấu hình thực tế còn chờ kiểm tra.

## D. GitHub Projects và Git

- [x] **C13.** Theo nhật ký 12/12/2026 ở tệp 03, nhóm đã đối chiếu Estimate, Start Date và Target Date của 10 Issue trên [Table](https://github.com/users/Maiquangvu206/projects/5/views/1) với tệp 03. Tổng 85 giờ công từ 30/11 đến 27/12/2026.
- [x] **C14.** Cả 5 thành viên đã tự rà phần ước lượng và có commit cá nhân mang mã `[task03]`.
- [x] **C15.** Đã kiểm tra nhánh nhom08-66httt2. Các tệp thay đổi so với origin/main trong lịch sử nhánh đều thuộc thư mục nhóm.

## Bảng đối chiếu đóng góp Task 03

| Thành viên | Phần đã rà | Commit |
| --- | --- | --- |
| Vũ Mai Quang | Cơ cấu nguồn lực và quỹ giờ | 549aa64 |
| Đỗ Minh Tiên | Ước lượng PERT | c2d98cb |
| Phan Hoàng Lê Vy | Cân bằng tải | a408183 |
| Đỗ Minh Hiếu | Checklist và minh chứng | 581bc4d |
| Lê Thị Thu Huyền | Hạ tầng, chi phí và dự phòng | e19f213 |

## Kết quả rà soát hồ sơ ngày 16/12/2026

| Nội dung | Kết quả có thể kiểm tra | Giới hạn minh chứng |
|---|---|---|
| C01–C08 | 10 gói, 3 milestone, 85 giờ, tổng phương sai 44 h², dự phòng 12,75 giờ | Các kịch bản trong tệp 02 là ước lượng ban đầu |
| C09–C10 | Quỹ 111 giờ, giao 85 giờ. Tổng giao đi bằng tổng nhận về 40 giờ | Quỹ chưa giao của tuần 3 và 4 tối đa 11,50 giờ theo kế hoạch cả tuần. Cần cập nhật giờ thực tế trước khi dùng dự phòng |
| C11–C12 | Dự kiến ghép cặp 6 giờ công. Trần tiền mặt 115.000 VNĐ | Cần xác nhận điểm kỹ năng, chạy thử hai máy và kiểm tra giá cùng quyền dùng API trước demo thật |
| C13 | [Ảnh Table](../02-github-projects/images/table_view.png), [Roadmap](../02-github-projects/images/roadmap_view.png) và bảng mốc tệp 03 | Ảnh là bản chụp. Nếu Project đã đổi, đối chiếu lại từng dòng trên Table trước khi nộp |
| C14–C15 | Năm mã commit cá nhân ở trên, nhánh nhom08-66httt2 | Lịch sử Git chỉ chứng minh nội dung đã commit. Bản chỉnh sửa trong thư mục làm việc cần được phân biệt với bản trên GitHub |
