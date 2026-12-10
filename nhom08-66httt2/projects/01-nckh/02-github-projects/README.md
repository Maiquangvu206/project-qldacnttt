# TASK02 — Đưa WBS của nhóm 08 lên GitHub Projects

**Nhóm** nhom08-66httt2  
**Kho làm việc** [Maiquangvu206/project-qldacnttt](https://github.com/Maiquangvu206/project-qldacnttt)  
**Sản phẩm** Bản demo web hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI.

**Kết quả đã ghi nhận** Project `nhom08-66httt2` có 10 issue (#1–#10). Xem [bảng đối chiếu và ảnh minh chứng](./ket_qua_task02.md) để dùng số issue và ngày đã nhập khi tiếp tục TASK03. Các mốc D+n và Estimate trong hướng dẫn bên dưới là kế hoạch sơ bộ.

Sinh viên mở web trên trình duyệt, nhập mục tiêu, hạn và giờ rảnh, rồi xem và chỉnh lịch được gợi ý. Bản demo gồm theo dõi việc đã xong, lập lại lịch và xử lý lỗi AI. Đồng bộ lịch ngoài, chấm điểm, huấn luyện mô hình và triển khai toàn trường nằm ngoài [phạm vi đã xác định](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md).

## 1. Đối chiếu công việc trước khi nhập lên GitHub

1. Mở [WBS](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) và [RACI](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md).
2. Ánh xạ mỗi gói WBS cấp 3 thành **một GitHub Issue**. Ánh xạ ba nhóm WBS cấp 2 thành **ba Milestone**. Cấp 1 là tên dự án.
3. Dùng vai trò **R** hoặc **A/R** để chọn assignee chính. Ghi người giữ vai trò **A** trong phần mô tả để biết ai xác nhận đầu ra.
4. Xác nhận username của từng thành viên trên GitHub. Nếu không tìm thấy một người trong danh sách assignee, kiểm tra quyền truy cập kho và việc người đó đã nhận lời mời cộng tác.
5. Chốt ngày bắt đầu **D** và ghi lại cùng đơn vị Estimate. Bảng dưới dùng ngày lịch tương đối và giờ công sơ bộ. Số PERT sẽ được tính ở TASK03.

## 2. Tạo Project và cấu hình hai view

1. Đăng nhập tài khoản sở hữu Project. Trong **Projects**, chọn **New project → Board**. Đặt tên **Nhóm 08 – NCKH – Web lập kế hoạch học tập**.
2. Trong view Board, chọn **Group by → Status**. Dùng ba cột **Todo**, **In Progress**, **Done**. Có thể dùng tên mặc định của GitHub.
3. Tạo thêm view **Table**. Hiện các trường **Title**, **Status**, **Assignees** và **Milestone**. Qua nút **+** ở hàng tiêu đề, thêm:
   - **Start Date** kiểu **Date** để ghi ngày bắt đầu.
   - **Target Date** kiểu **Date** để ghi hạn của từng issue.
   - **Estimate** kiểu **Number**. Đơn vị chung là giờ công.
4. Trong **Settings → Manage access**, cấp quyền chỉnh sửa Project cho thành viên cần cập nhật công việc. Kiểm tra quyền xem của giảng viên theo cách lớp nộp bài.
5. Nếu đã có Project của nhóm cho cùng TASK02, kiểm tra các trường và tận dụng lại để tránh chia dữ liệu giữa hai bảng.

Tham khảo [Quickstart for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects), [cấu hình cột Board](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-the-board-layout), [trường ngày](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-date-fields) và [trường số](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-text-and-number-fields).

## 3. Tạo milestone trên repo

Vào repo của nhóm, mở **Issues → Milestones → New milestone**. Nếu tab Issues đang tắt, chủ repo bật **Issues** trong phần **Settings → General → Features**.

- **1.1 — Xác định và kiểm soát phạm vi**, hạn D+6 (cuối tuần 1).
- **1.2 — Thiết kế và xây dựng web demo**, hạn D+20 (cuối tuần 3). Luồng nhập liệu có mốc kiểm tra D+13 (cuối tuần 2).
- **1.3 — Kiểm thử và bàn giao**, hạn D+27 (cuối tuần 4).

Ví dụ nếu D là thứ Hai thì D+6 là Chủ nhật của tuần 1. GitHub yêu cầu ngày cụ thể, nên thay D và các độ lệch bằng ngày thật sau khi nhóm chốt lịch.

## 4. Danh sách 10 issue để nhập

| WBS | Tiêu đề issue | Người làm (R) | Người xác nhận (A) | Start | Target | Estimate (giờ) |
| --- | --- | --- | --- | --- | --- | ---: |
| 1.1.1 | [WBS 1.1.1] Viết tổng quan và mục tiêu SMART | Quang | Quang | D | D+1 | 4 |
| 1.1.2 | [WBS 1.1.2] Chốt phạm vi web demo và tiêu chí nghiệm thu | Tiên | Quang | D+2 | D+3 | 5 |
| 1.1.3 | [WBS 1.1.3] Lập cây và từ điển WBS | Vy | Quang | D+4 | D+4 | 4 |
| 1.1.4 | [WBS 1.1.4] Lập ma trận RACI | Hiếu | Quang | D+5 | D+5 | 3 |
| 1.1.5 | [WBS 1.1.5] Soạn quy trình kiểm soát thay đổi | Huyền | Quang | D+6 | D+6 | 3 |
| 1.2.1 | [WBS 1.2.1] Xây dựng màn hình nhập và chỉnh kế hoạch | Hiếu | Tiên | D+7 | D+15 | 12 |
| 1.2.2 | [WBS 1.2.2] Tích hợp gợi ý AI và xếp phiên học | Tiên | Tiên | D+10 | D+17 | 22 |
| 1.2.3 | [WBS 1.2.3] Theo dõi tiến độ và lập lại lịch | Vy | Tiên | D+14 | D+20 | 12 |
| 1.3.1 | [WBS 1.3.1] Chạy nghiệm thu NT-01 đến NT-05 | Vy | Hiếu | D+21 | D+25 | 12 |
| 1.3.2 | [WBS 1.3.2] Tổng hợp báo cáo và hướng dẫn chạy demo | Vy | Quang | D+22 | D+27 | 8 |

**Cơ sở sơ bộ.** Năm issue hồ sơ ước theo khối lượng đọc, viết và rà chéo. Gói 1.2.2 có Estimate cao nhất vì gồm xử lý phản hồi AI, kiểm tra dữ liệu và xếp lịch đúng hạn. Gói 1.3.1 dành thời gian chuẩn bị dữ liệu, chạy năm ca, ghi lỗi và chạy lại. Tổng sơ bộ là **85 giờ công**. Ngày và tải của từng người cần được kiểm tra khi nhóm đối chiếu lịch học và cân bằng nguồn lực.

**Phụ thuộc cần ghi khi mở issue.** Gói 1.2.1 bàn giao phần nhập dữ liệu trước D+13. Tiên có thể chuẩn bị phản hồi AI mẫu trước khi nhận dữ liệu từ giao diện. Vy có thể bắt đầu phần lưu trạng thái bằng lịch mẫu, rồi nối kết quả thực của 1.2.2 trước khi bàn giao 1.2.3. Báo cáo có thể soạn khung song song với kiểm thử, nhưng chốt kết luận sau khi có kết quả từ 1.3.1.

## 5. Tạo issue, gán người và đưa lên Board

1. Trong repo vào **Issues → New issue**. Nếu gói đã có issue cùng mã WBS, mở issue đó và bổ sung thông tin.
2. Điền tiêu đề theo bảng. Trong mô tả ghi **mã WBS, việc cần làm, đầu ra, tiêu chí hoàn tất, phụ thuộc, người xác nhận**. Với gói TASK01 đã xong, dẫn đến tệp tương ứng làm minh chứng.
3. Trong thanh bên issue, chọn **Assignees**, **Milestone** và **Projects**. Chọn đúng kho fork của nhóm và đúng Project. Có thể dùng **Add item** từ Project để thêm issue đã có bằng số issue hoặc URL.
4. Mở view Table, điền **Start Date**, **Target Date**, **Estimate** và **Status**. Ghi số issue thật vào hồ sơ đối chiếu.
5. Dùng **Todo** khi chưa bắt đầu, **In Progress** khi đang làm, **Done** khi đã có đầu ra và người xác nhận đã rà. Xếp trạng thái theo tiến độ thực tế, kể cả với hồ sơ TASK01 đã hoàn thành.

Ví dụ mô tả issue **1.2.2**:

```markdown
## Việc cần làm
- Nhận mục tiêu, hạn, ưu tiên và giờ rảnh từ gói 1.2.1.
- Nhận gợi ý các bước học và thời lượng. Kiểm tra trước khi xếp lịch.
- Xếp phiên vào giờ rảnh trước hạn và liệt kê việc chưa xếp được.

## Đầu ra và điều kiện hoàn tất
- Có lịch đề xuất cho trường hợp đủ giờ và thông báo cho trường hợp thiếu giờ.
- Khi AI lỗi, dữ liệu đã nhập vẫn còn để thử lại hoặc nhập tay.
- Có dữ liệu mẫu cho NT-01, NT-02 và NT-04.

## Phụ thuộc và xác nhận
- Phụ thuộc issue của WBS 1.2.1. Thay bằng liên kết issue thật khi đã tạo.
- Người thực hiện và xác nhận là Tiên theo RACI.
```

Tham khảo [thêm và tạo issue từ GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-items-in-your-project/adding-items-to-your-project).

## 6. Rà soát và lưu đầu vào cho TASK03

- [ ] View Board có các cột trạng thái và đúng 10 thẻ issue.
- [ ] Mỗi mã WBS có đúng một issue. Các issue thuộc đúng một trong ba milestone.
- [ ] Mỗi issue có assignee, ngày bắt đầu, hạn, Estimate và điều kiện hoàn tất.
- [ ] Các ngày trên Project là ngày thật sau khi chốt D. Estimate dùng thống nhất giờ công.
- [ ] Người có quyền kiểm tra mở được Project và issue.
- [ ] Lưu URL Project, URL ba milestone, danh sách 10 issue kèm assignee và các trường đã nhập vào thư mục TASK02. Có thể kèm ảnh Board và Table nếu cần chứng minh cấu hình.

Khi làm TASK03, dùng số issue đã lưu để cập nhật Estimate theo PERT và ngày theo kết quả cân bằng tải. GitHub Issue, Milestone và Project là dữ liệu trên GitHub. Nhánh `nhom08-66httt2` lưu tài liệu và minh chứng của nhóm.
