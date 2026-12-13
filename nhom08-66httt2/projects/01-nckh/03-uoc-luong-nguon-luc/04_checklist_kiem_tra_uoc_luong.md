# Checklist tự kiểm TASK03

Dấu kiểm chỉ áp dụng cho tiêu chí có minh chứng trong bản làm việc. Mục còn mở cần xác nhận thực tế của nhóm hoặc GitHub.

- [x] **C01.** Đủ 10 mã WBS và ánh xạ issue #1–#10. Minh chứng ở tệp 02 và bảng mốc tệp 03.
- [x] **C02.** Có họp, chuẩn bị và làm sạch dữ liệu giả lập, tích hợp, kiểm thử, sửa lỗi, báo cáo và slide. Xem cơ sở ước lượng tệp 02.
- [x] **C03.** Không tính đồng bộ lịch ngoài, huấn luyện mô hình riêng hay triển khai toàn trường. Đối chiếu phạm vi TASK01.
- [x] **C04.** Có bốn nhóm RBS, giờ công, thiết bị, API, dung lượng và chi phí. Xem tệp 01, 02 và 05.
- [x] **C05.** Đủ O, M, P, E và sigma theo công thức. Xem bảng PERT tệp 02.
- [x] **C06.** Đánh dấu các gói sigma từ 2 giờ và giải thích cách giảm rủi ro. Xem tệp 02–03.
- [x] **C07.** Mỗi gói có cơ sở ước lượng cụ thể. Xem cột cơ sở ở tệp 02.
- [x] **C08.** Focus Factor 0,75 và dự phòng tách riêng 15%. Xem tệp 01, 02 và 05.
- [x] **C09.** Cả 5 thành viên đã xác nhận quỹ giờ trong tệp 01 sau khi trừ lịch học, thi và việc cá nhân.
- [x] **C10.** Theo quỹ giờ đã xác nhận, phương án không quá tải và độ chênh cả dự án là 12,50 điểm phần trăm.
- [x] **C11.** Có ma trận kỹ năng dự kiến, khoảng trống LLM, người dự phòng và giờ hỗ trợ. Thành viên cần xác nhận điểm ở tệp 01.
- [x] **C12.** Có đánh giá dữ liệu giả lập, cấu hình, hạn mức và phương án dùng máy cá nhân/phản hồi mô phỏng. Xem tệp 05. Cấu hình thực tế còn chờ kiểm tra.
- [x] **C13.** Đã đối chiếu Estimate, Start Date và Target Date của 10 Issue trên [Table](https://github.com/users/Maiquangvu206/projects/5/views/1) với tệp 03. Tổng 85 giờ công từ 30/11 đến 27/12/2026.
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

## Hướng dẫn kiểm tra lại minh chứng

| Tiêu chí | Cần lưu gì | Người rà dự kiến |
| --- | --- | --- |
| C09 | Quỹ giờ từng tuần đã xác nhận sau khi trừ lịch học, thi và việc cá nhân | Quang và từng thành viên |
| C11 | Điểm kỹ năng tự đánh giá, đầu ra minh họa và người dự phòng #7 | Tiên và Vy |
| C12 | Cấu hình máy demo đã thử, tập dữ liệu giả lập và hạn mức API đã chốt | Hiếu và Tiên |
| C13 | Ảnh hoặc liên kết Table thấy các ngày và Estimate của #1–#10 sau đối chiếu | Người chỉnh Project và một người rà |
| C14 | Mã commit cá nhân có [task03] và phần việc thực tế của từng thành viên | Cả nhóm |
| C15 | Danh sách tệp nộp và kết quả kiểm tra đúng nhánh nhóm | Quang |

## Lượt tự rà có thể làm lại

1. Đếm 10 mã cấp 3 trong TASK01 rồi đối chiếu với #1 đến #10. Kiểm tra không đưa đồng bộ lịch ngoài, huấn luyện mô hình hoặc triển khai toàn trường vào dự toán.
2. Tính tay ít nhất #6 và #7, rồi cộng E toàn bộ bảng. Mốc kiểm là 85 giờ cơ sở và 12,75 giờ dự phòng.
3. Cộng giờ theo issue, theo người và theo tuần. Nếu quỹ giờ thực tế thay đổi, tính lại Utilization trước khi xác nhận ngày trên Project.
4. Rà lượt gọi API, token, tiền mặt và nhân công quy đổi. Kiểm tra số chi phí hiện ghi là ước lượng hay đã có số thực tế.
5. Kiểm tra bảng GitHub với người rà thứ hai. Chọn một issue ở mỗi milestone để mở và kiểm các trường, sau đó đối chiếu ảnh tổng thể.
6. Trước khi nộp, ghi mỗi thành viên đã rà phần nào và mã commit chứa [task03]. Không đánh dấu các mục chưa có minh chứng.

### Mẫu ghi một lượt rà

- **Ngày và người rà:** Ghi khi thực hiện.
- **Tiêu chí:** Ghi mã C01–C15.
- **Minh chứng:** Ghi tên tệp, đề mục, mã issue hoặc mã commit.
- **Kết luận:** Đạt theo hồ sơ, cần xác nhận hoặc cần sửa.
- **Việc còn lại:** Ghi người xử lý và mốc rà tiếp theo.
