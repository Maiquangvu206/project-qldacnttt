# Cấu trúc phân rã công việc (WBS)

**Người phụ trách** Phan Hoàng Lê Vy

## Cây WBS ba cấp

- **1. Dự án lập kế hoạch học tập cá nhân hóa**
  - **1.1. Xác định và kiểm soát phạm vi**
    - **1.1.1.** Tổng quan và mục tiêu SMART
    - **1.1.2.** Tuyên bố phạm vi và tiêu chí nghiệm thu
    - **1.1.3.** Cây và từ điển WBS
    - **1.1.4.** Ma trận RACI
    - **1.1.5.** Quy trình kiểm soát thay đổi
  - **1.2. Thiết kế và xây dựng demo**
    - **1.2.1.** Luồng nhập dữ liệu và chỉnh kế hoạch
    - **1.2.2.** Đề xuất AI và kiểm tra hợp lệ khi xếp lịch
    - **1.2.3.** Theo dõi tiến độ và lập lại lịch
  - **1.3. Kiểm thử và bàn giao**
    - **1.3.1.** Kịch bản và kết quả kiểm thử
    - **1.3.2.** Báo cáo và hướng dẫn demo

## Từ điển WBS

| Mã WBS | Gói công việc | Mô tả | Đầu ra dự kiến |
| --- | --- | --- | --- |
| 1.1.1 | Tổng quan và SMART | Xác định bài toán, mục tiêu và bên liên quan | Tệp tổng quan và mục tiêu |
| 1.1.2 | Tuyên bố phạm vi | Chốt chức năng, giới hạn và tiêu chí nghiệm thu | Tệp tuyên bố phạm vi |
| 1.1.3 | Cây và từ điển WBS | Phân rã công việc thành ba cấp | Cây WBS và từ điển |
| 1.1.4 | Ma trận RACI | Xác định trách nhiệm theo mã WBS | Ma trận RACI |
| 1.1.5 | Kiểm soát thay đổi | Định nghĩa cách đề xuất, đánh giá và phê duyệt | Quy trình và mẫu yêu cầu thay đổi |
| 1.2.1 | Nhập và chỉnh kế hoạch | Tạo luồng nhập mục tiêu, hạn, ưu tiên, giờ rảnh và chỉnh lịch | Giao diện nhập và chỉnh kế hoạch |
| 1.2.2 | AI và xếp lịch | Kiểm tra các bước AI gợi ý rồi xếp vào giờ rảnh trước hạn | Lịch đề xuất, thông báo lỗi và danh sách việc chưa xếp được |
| 1.2.3 | Tiến độ và lập lại lịch | Xác nhận lịch, theo dõi hoàn thành và xếp lại phần còn lại | Luồng cập nhật tiến độ và lập lại lịch |
| 1.3.1 | Kiểm thử | Chạy năm tình huống NT-01 đến NT-05 trong tệp 02 | Kịch bản và kết quả kiểm thử |
| 1.3.2 | Báo cáo và bàn giao | Ghi rõ phần đã làm, kết quả chạy thử và cách mở bản demo | Báo cáo tổng kết và hướng dẫn demo |

## Phụ thuộc và điều kiện hoàn tất

| Gói | Đầu vào và phụ thuộc | Điều kiện hoàn tất |
| --- | --- | --- |
| 1.1.1 | Tên đề tài và yêu cầu TASK01 | Mục tiêu có mốc, chỉ số và cách đo. |
| 1.1.2 | Kết quả 1.1.1 | Mỗi sản phẩm có tiêu chí nghiệm thu. Phạm vi có giới hạn, giả định và ràng buộc. |
| 1.1.3 | Kết quả 1.1.2 | Mỗi gói cấp 3 có mã duy nhất và đầu ra rõ ràng. |
| 1.1.4 | Danh sách thành viên và 1.1.3 | Mỗi gói cấp 3 có ít nhất một R và đúng một A. |
| 1.1.5 | Kết quả 1.1.2–1.1.4 | Có quy trình đánh giá, duyệt, cập nhật và đóng yêu cầu thay đổi. |
| 1.2.1 | Phạm vi đã chốt | Nhập được dữ liệu hợp lệ, báo lỗi đầu vào và chỉnh được đề xuất. |
| 1.2.2 | Quy tắc từ 1.1.2 và dữ liệu từ 1.2.1 | Tạo lịch hợp lệ và báo phần chưa xếp hoặc lỗi AI. |
| 1.2.3 | Kết quả 1.2.1–1.2.2 | Xác nhận lịch, lưu trạng thái hoàn thành và xếp lại phần còn lại. |
| 1.3.1 | Bản demo và tiêu chí nghiệm thu | Mỗi kịch bản có dữ liệu thử, kết quả mong đợi, kết quả thực tế và trạng thái đạt hoặc chưa đạt. |
| 1.3.2 | Kết quả 1.3.1 | Thành viên khác có thể chạy lại demo và đối chiếu kết quả với báo cáo. |
