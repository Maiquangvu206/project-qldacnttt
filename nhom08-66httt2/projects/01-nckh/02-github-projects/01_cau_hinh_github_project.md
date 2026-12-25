# Cấu hình GitHub Project

**Nhóm** nhom08-66httt2  
**Repo** [Kho Fork](https://github.com/Maiquangvu206/project-qldacnttt) và [tab Issues](https://github.com/Maiquangvu206/project-qldacnttt/issues)  
**Project:** [QLDACNTT] nhom08-66httt2 - Ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI

[Project nhóm 08](https://github.com/users/Maiquangvu206/projects/5) ở chế độ Public. Maiquangvu206 là chủ Project. Bốn tài khoản DoMinhTien21, hieuhayho1204, huyenthule và phanhoanglevy có quyền Write.

## Milestones đã đối chiếu trên kho Fork

| WBS cấp 2 | Milestone | Due date |
| --- | --- | --- |
| 1.1 | [Xác định và kiểm soát phạm vi](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | 06/12/2026 |
| 1.2 | [Thiết kế và xây dựng web demo](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | 20/12/2026 |
| 1.3 | [Kiểm thử và bàn giao](https://github.com/Maiquangvu206/project-qldacnttt/milestone/3) | 27/12/2026 |

Hạn milestone 1.2 đang sớm hơn Target Date của #8 trong ảnh một ngày. Nhóm cần đối chiếu lại rồi chốt đổi hạn milestone hoặc điều chỉnh issue. Bảng truy vết giữ nguyên hai giá trị đã quan sát.

Ngày 17/12/2026 nhóm dời Milestone 1.2 từ 19/12 đến 20/12 để khớp hạn #8. Giữ nguyên ngày từng Issue và mốc cuối 27/12. Ảnh ngày 13/12 là minh chứng lịch sử. Xem [bảng hiện hành](./02_bang_anh_xa_wbs_issues.md) để đối chiếu thay đổi.

Ngày 25/12/2026, theo Task 04, nhóm chốt lại Due Date 3 Milestone theo EF của gói cuối trong từng Milestone: `1.1` → `26/12/2026` (EF #5 = 26), `1.2` → `28/12/2026` (EF #7 = 28), `1.3` → `07/01/2027` (EF #10 = 38). Trường `Start Date` và `Target Date` của 10 Issue trên Project #5 cũng được đồng bộ theo CPM baseline tại [Schedule Baseline Task 04](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md). Bảng Milestone phía trên là mốc lịch sử Task 02.

## Labels và Custom Fields

- **Cảnh báo tiến độ** (Text) ghi ngày rà, nguy cơ và việc tiếp theo cho #6–#10. Xem trong chi tiết từng mục trên Project. Quang cập nhật sau mỗi lần rà hạn.

- **Loại công việc theo đề:** `type:research`, `type:docs`, `type:design`, `type:dev`, `type:test`, `type:change-request`.
- **Ưu tiên theo đề:** `priority:high`, `priority:medium`, `priority:low`.
- **Kiểm soát trạng thái và phạm vi:** `blocked`, `out-of-scope`.
- Nhóm giữ các nhãn gốc và bổ sung nhãn loại công việc cùng mức ưu tiên cho cả 10 gói WBS.
- **Phase** kiểu Single select, gồm 1.1, 1.2 và 1.3. **Priority** kiểu Single select, gồm High, Medium và Low. **Estimate** kiểu Number, đơn vị giờ công. **Start Date** và **Target Date** kiểu Date.

## Ba khung nhìn của nhóm

1. **Table:** Hiện Title, Assignees, Status, Milestone, Labels, Priority, Estimate, Start Date và Target Date. Nhóm theo Milestone.
2. **Board:** Group by Status. Có bốn cột Todo, In Progress, In Review và Done.
3. **Roadmap:** Dùng Start Date và Target Date làm hai mốc cho mỗi issue. Kiểm tra khoảng thời gian của #8 sau khi xử lý lệch hạn ở trên.

## Mẫu Issue

Tiêu đề theo đề có dạng `[WBS-x.y.z] Tên gói công việc`, ví dụ `[WBS-1.2.2] Tích hợp gợi ý AI và xếp phiên học`. Mỗi issue dùng mẫu sau.

```markdown
## Mã WBS
1.2.2

## Mô tả công việc
Nhận gợi ý AI, kiểm tra cấu trúc phản hồi và xếp phiên học.

## Sản phẩm đầu ra
Lịch đề xuất và danh sách nhiệm vụ chưa xếp được.

## Phụ thuộc công việc
Depends on #2, #6

## Tiêu chí nghiệm thu
- [ ] Phiên học nằm trong giờ rảnh, không trùng và không quá hạn.
- [ ] Khi thiếu giờ hoặc AI lỗi, có thông báo và dữ liệu đã nhập vẫn còn.
```

## Ảnh minh chứng ngày 13/12/2026

[Table](https://github.com/users/Maiquangvu206/projects/5/views/1) hiển thị 10 gói WBS theo ba mốc và một yêu cầu thay đổi ngoài phạm vi. [Mốc 1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) có 5 Issue hoàn tất và không còn Issue mở.

![Table theo Milestone, có Estimate, Priority, Phase và hai trường ngày](./images/table_view.png)

[Board](https://github.com/users/Maiquangvu206/projects/5/views/2) có 5 gói ở Todo và 5 gói ở Done. Thẻ thứ sáu ở Done là CR-01 đã đóng với lý do Not planned. Nhóm không tính thẻ này vào số gói đã thực hiện.

![Board với Todo, In Progress, In Review và Done](./images/board_view.png)

[Roadmap](https://github.com/users/Maiquangvu206/projects/5/views/6) dùng Start Date và Target Date. Mười thanh tiến độ trải từ 30/11 đến 27/12/2026. CR-01 không có lịch triển khai.

![Roadmap của 10 gói WBS](./images/roadmap_view.png)

### Kết quả xử lý yêu cầu thay đổi CR-01

[Issue #11](https://github.com/Maiquangvu206/project-qldacnttt/issues/11) đề nghị đồng bộ Google Calendar. Theo [quyết định của nhóm trưởng](https://github.com/Maiquangvu206/project-qldacnttt/issues/11#issuecomment-7648744946), nhóm giữ cách nhập giờ rảnh thủ công cho bản demo. Nhóm đã gắn nhãn `type:change-request` và `out-of-scope`, sau đó đóng Issue với lý do `not_planned`. Nhóm chỉ xem xét lại sau khi chạy đủ NT-01 đến NT-05 và kiểm thử quyền truy cập lịch.

![Issue 11, quyết định hoãn, hai nhãn và trạng thái Not planned](./images/issue_review_sample.png)

### Quy tắc dùng trường khi giao việc

| Trường | Ai cập nhật | Khi nào và kiểm thế nào |
| --- | --- | --- |
| Assignees | Người nhận việc hoặc người điều phối | Đối chiếu vai trò R trong tệp 04 của TASK01 |
| Milestone và Phase | Người phụ trách issue | Dùng cùng nhóm WBS cấp 2 ở cả hai trường. Nếu ngày issue vượt hạn milestone, báo nhóm trước khi lưu lại mốc |
| Priority và nhãn ưu tiên | Người phụ trách issue, nhóm trưởng rà | High cho gói chặn luồng chính hoặc nghiệm thu. Medium cho phần có thể làm song song. Giữ Priority và nhãn cùng mức |
| Estimate | Người thực hiện xác nhận | Ghi giờ công của cả gói. Không ghi số ngày vào cùng cột giờ |
| Start Date và Target Date | Người thực hiện và người giao đầu vào | Kiểm tra Start không sau Target. Có thể bắt đầu bằng dữ liệu mẫu trong lúc chờ phụ thuộc, ghi rõ điều kiện tích hợp thật |
| Status | Người nhận việc, người rà xác nhận đầu ra | Chuyển khi có thao tác hoặc bằng chứng tương ứng. Nếu đang chờ đầu vào, ghi lý do và dùng nhãn blocked |

### Nhánh và ghi nhận thay đổi cấu hình

Ngày 12/12/2026, tài khoản Maiquangvu206 cấu hình các trường, bốn trạng thái và ba khung nhìn. Ngày 13/12/2026, nhóm đối chiếu tiêu chí, đóng #1–#5 và ghi nhận quyết định hoãn #11 trên nhánh nhom08-66httt2.
