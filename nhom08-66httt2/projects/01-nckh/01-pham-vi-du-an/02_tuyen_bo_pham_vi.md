# Tuyên bố phạm vi dự án

**Người phụ trách** Đỗ Minh Tiên  
**Trạng thái** Dự thảo để nhóm xác nhận

## Trong phạm vi

- Nhập mục tiêu, môn học hoặc nhiệm vụ, hạn hoàn thành, mức ưu tiên và khung giờ rảnh.
- Dùng AI để gợi ý các bước học và ước lượng thời gian. Xếp từng bước vào giờ rảnh và báo rõ việc nào chưa xếp được.
- Cho phép xem, chỉnh, xác nhận kế hoạch và đánh dấu nhiệm vụ đã hoàn thành.
- Lập lại lịch cho phần việc còn lại khi hạn hoặc giờ rảnh thay đổi. Giữ trạng thái của phần việc đã hoàn thành.
- Nếu AI gặp lỗi, giữ lại thông tin sinh viên đã nhập để họ thử lại hoặc tự thêm việc cần làm.

## Ngoài phạm vi

- Đồng bộ với hệ thống quản lý học tập hoặc lịch bên ngoài.
- Chấm điểm, đánh giá năng lực hoặc làm bài thay sinh viên.
- Huấn luyện mô hình AI riêng hoặc triển khai trên quy mô toàn trường.

## Quy tắc xếp lịch

- Giờ bắt đầu phải trước giờ kết thúc. Thời lượng nhiệm vụ phải lớn hơn 0. Dữ liệu thiếu hoặc sai phải được báo trước khi tạo lịch.
- Mỗi phiên học phải kết thúc trong khung giờ rảnh và đúng hạn của nhiệm vụ. Các phiên trong một kế hoạch không được chồng lên nhau.
- Khi nhiều nhiệm vụ cùng cần một khung giờ, xét hạn gần hơn trước. Với cùng hạn, xét mức ưu tiên cao hơn trước.
- Khi không đủ giờ, hiển thị phần đã xếp và phần còn thiếu. Sau khi sinh viên chỉnh tay, kiểm tra lại các điều kiện trước khi xác nhận.

## Sản phẩm bàn giao và tiêu chí nghiệm thu

- **Hồ sơ TASK01:** Đủ phần tổng quan và mục tiêu, tuyên bố phạm vi, WBS ba cấp và từ điển, RACI và quy trình thay đổi. Mọi gói công việc trong WBS có đúng một người chịu trách nhiệm cuối cùng trong RACI.
- **Bản demo:** Có thể nhập dữ liệu, nhận đề xuất, chỉnh và xác nhận lịch, cập nhật tiến độ và lập lại lịch. Các phiên học nằm trong giờ rảnh, không trùng nhau và không vượt hạn. Nhiệm vụ chưa xếp được và lỗi AI có thông báo tương ứng.
- **Kịch bản và kết quả kiểm thử:** Ghi dữ liệu đầu vào, kết quả mong đợi và kết quả thực tế cho cả năm tình huống NT-01 đến NT-05 bên dưới.
- **Báo cáo tổng kết:** Ghi nhận phạm vi thực hiện, kết quả kiểm thử, hạn chế của bản demo và cách tái hiện luồng minh họa.

### Kịch bản nghiệm thu bản demo

| Mã | Thiết lập và thao tác | Kết quả mong đợi |
| --- | --- | --- |
| NT-01 | Hai nhiệm vụ, thời lượng cộng lại 90 phút, có 120 phút rảnh trước hạn. Tạo và xác nhận lịch. | Cả hai nhiệm vụ được xếp. Không có phiên trùng giờ hoặc kết thúc sau hạn. |
| NT-02 | Cần 120 phút học nhưng chỉ có 60 phút rảnh trước hạn. Tạo lịch. | Lịch chỉ dùng tối đa 60 phút. Phần chưa xếp được hiển thị rõ để người dùng điều chỉnh. |
| NT-03 | Đánh dấu một nhiệm vụ hoàn thành, đổi hạn của nhiệm vụ còn lại rồi lập lại lịch. | Nhiệm vụ hoàn thành giữ nguyên trạng thái. Phần còn lại được xếp theo hạn mới hoặc báo không đủ giờ. |
| NT-04 | Mô phỏng AI hết thời gian chờ hoặc trả đề xuất sai định dạng. | Ứng dụng báo lỗi, giữ dữ liệu đã nhập và cho phép thử lại hoặc nhập nhiệm vụ thủ công. |
| NT-05 | Chỉnh một phiên sang giờ trùng phiên khác hoặc sau hạn rồi xác nhận. | Ứng dụng chỉ ra lỗi và cho phép sửa trước khi lưu. |

## Giả định và ràng buộc

- **Giả định:** Dữ liệu kiểm thử là dữ liệu giả lập. Sinh viên nhập mục tiêu và thời gian rảnh. Nhóm có quyền sử dụng dịch vụ AI phù hợp hoặc có thể dùng phản hồi mô phỏng để kiểm thử luồng.
- **Thời gian và nhân lực:** Năm thành viên hiện có đảm nhiệm công việc trong lịch học phần. Mốc bốn tuần là đề xuất, tính từ khi nhóm chốt phạm vi.
- **Công nghệ:** Nhóm sẽ chọn nền tảng và dịch vụ AI sau khi thử. Trước khi hiện lịch, ứng dụng kiểm tra đề xuất theo các quy tắc xếp lịch ở trên.
