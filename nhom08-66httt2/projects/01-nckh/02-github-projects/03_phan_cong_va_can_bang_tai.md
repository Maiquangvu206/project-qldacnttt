# Phân công, cân bằng tải và vận hành Issue

## Phân bổ ngày 17/12/2026

Số giờ theo Assignee quy toàn bộ E cho người chịu trách nhiệm chính. Cột sau phân công tính giờ thực hiện, hỗ trợ và rà soát theo [Task 03](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md). Mỗi giờ chỉ xuất hiện một lần trong từng cột.

| Thành viên | Issue chính | Số gói | Theo Assignee (h) | Sau phân công (h) | Thay đổi (h) |
|---|---|---:|---:|---:|---:|
| Quang | #1 | 1 | 4 | 33 | +29 |
| Huyền | #5 | 1 | 3 | 32 | +29 |
| Tiên | #2, #7 | 2 | 55 | 49 | −6 |
| Hiếu | #4, #6 | 2 | 39 | 34 | −5 |
| Vy | #3, #8, #9, #10 | 4 | 88 | 41 | −47 |
| Tổng | #1–#10 | 10 | 189 | 189 | 0 |

Vy giữ trách nhiệm bàn giao #8–#10. Trong 84 giờ của ba gói này, Vy giữ 23 giờ và giao 61 giờ hỗ trợ. Vy nhận thêm 14 giờ ở #6–#7 và đã có 4 giờ dự toán cho #3. Chia lại việc vẫn không đủ để hoàn thành trước 27/12.

## Minh chứng vòng đời #1 và #2

| Issue | Đầu ra Task 01 | Commit tham chiếu Task 02 | Kết quả trên GitHub |
|---|---|---|---|
| [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | [Tổng quan và SMART](https://github.com/Maiquangvu206/project-qldacnttt/commit/d908656f190a75c735d0804169661a14b2e423ee) | [3ba55e8](https://github.com/Maiquangvu206/project-qldacnttt/commit/3ba55e88045b45d8bea4a588d67d30fba1137848) | Completed ngày 13/12/2026, Done |
| [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | [Tuyên bố phạm vi](https://github.com/Maiquangvu206/project-qldacnttt/commit/dd74f299fea1b7c63ef2fe1b2e415dfd4f296d77) | [bc87177](https://github.com/Maiquangvu206/project-qldacnttt/commit/bc87177d93c9ab4ee943b7fad0725bff141c5bb0) | Completed ngày 13/12/2026, Done |

GitHub CLI ngày 17/12 xác nhận trạng thái đóng. Cả hai Issue chưa có bình luận. Commit và trạng thái đóng chỉ chứng minh đầu ra và kết quả cuối. Chưa có bằng chứng riêng cho thời điểm nhận việc hoặc phê duyệt ở In Review.

## Quy trình cho các gói đang triển khai

1. Người phụ trách chuyển In Progress khi bắt đầu và ghi nhận trở ngại trong trường Cảnh báo tiến độ.
2. Khi có đầu ra, đính kèm commit hoặc kết quả chạy, đối chiếu Acceptance Criteria và chuyển In Review.
3. Người xác nhận theo [RACI](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) ghi kết quả kiểm tra. Trả về In Progress nếu còn lỗi. Chỉ đóng Completed khi đủ tiêu chí.

## Phiếu mô phỏng CR-01

[Issue #11](https://github.com/Maiquangvu206/project-qldacnttt/issues/11) đề nghị đồng bộ Google Calendar. Thay đổi sẽ ảnh hưởng nhập liệu #6, lịch #7 và các ca kiểm quyền #9. [Quyết định của Quang](https://github.com/Maiquangvu206/project-qldacnttt/issues/11#issuecomment-7648744946) giữ nhập tay và hoãn đồng bộ. Issue có nhãn `type:change-request` và `out-of-scope`, đã đóng Not planned ngày 13/12. Xem [ảnh CR-01](./images/issue_review_sample.png). Không tính #11 vào 189 giờ.

## Đóng góp cá nhân

Mỗi thành viên tự cập nhật các issue mình giữ vai trò R, gồm mô tả, nghiệm thu, Estimate, ngày và bình luận nhận việc. Sau đó tự cập nhật dòng ánh xạ tương ứng trong tệp 02. Mỗi bạn dùng định danh GitHub cá nhân để có ít nhất một commit `[task02]`. Ghi mã commit thật khi đã đẩy lên nhánh nhóm.

## Phân công cập nhật hồ sơ và issue

| Thành viên | Phần việc trên GitHub | Phần hồ sơ tự cập nhật |
| --- | --- | --- |
| Quang | Nhận #1, rà #2, ghi quyết định CR-01 | Cấu hình Project và minh chứng các view, dòng #1 trong ma trận |
| Tiên | Nhận #2, mô phỏng đủ vòng đời và rà #7 | Dòng #2 và #7, gửi link commit thật của #2 cho Huyền |
| Vy | Rà #3, #8, #9, #10 và mốc bàn giao | Dòng #3, #8, #9, #10 và đối chiếu đủ 10 gói |
| Huyền | Rà #5 và kiểm chứng review #1–#2 | Dòng #5, phần tải và minh chứng vòng đời |
| Hiếu | Rà #4, #6 và theo dõi CR-01 | Dòng #4 và #6, phần tác động và quyết định CR-01 |

Mỗi người sửa dòng hoặc mục được giao, kiểm tra thay đổi và ghi một commit của chính mình có mã [task02]. Khi cập nhật tệp dùng chung, lấy phiên bản mới nhất trước để tránh ghi đè phần người khác.
