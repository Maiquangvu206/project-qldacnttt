# Bảng ánh xạ WBS sang GitHub Issues

<!-- GHI CHÚ TẠM TH02 — TỆP 02 DÙNG CHUNG
Vy đưa bản đầu lên nhánh nhóm và rà các dòng #3, #8, #9, #10.
Quang cập nhật dòng #1. Tiên cập nhật #2, #7. Hiếu cập nhật #4, #6. Huyền cập nhật #5.
Mỗi bạn lấy bản mới nhất trước khi sửa, đối chiếu các dòng mình phụ trách với issue thật, rồi tự commit phần vừa cập nhật.
Gợi ý cho Vy: docs(nhom08-66httt2): [task02] lap ma tran truy vet WBS va doi chieu tien do
Gợi ý cho Tiên: docs(nhom08-66httt2): [task02] cap nhat nghiem thu va phu thuoc (Refs #2, Refs #7)
-->

Bảng đối chiếu đủ 10 gói cấp 3 từ [WBS TASK01](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md). Link, assignee, milestone và trạng thái mở được kiểm tra trên kho Fork. Start Date, Target Date và trạng thái Todo lấy từ ảnh Table tại thời điểm chụp. Estimate dùng số sơ bộ của TASK02 vì ảnh chưa thấy giá trị trên Project. Cột Depends on là nội dung cần bổ sung vào mô tả khi rà từng issue.

| Mã WBS | Gói công việc | Issue | Milestone | R (GitHub) | Estimate (giờ) | Start Date | Target Date | Depends on | Status trong ảnh |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.1.1 | Viết tổng quan và mục tiêu SMART | [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | Maiquangvu206 | 4 | 30/11/2026 | 01/12/2026 | — | Todo |
| 1.1.2 | Chốt phạm vi web demo và tiêu chí nghiệm thu | [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | DoMinhTien21 | 5 | 02/12/2026 | 03/12/2026 | #1 | Todo |
| 1.1.3 | Lập cây và từ điển WBS | [#3](https://github.com/Maiquangvu206/project-qldacnttt/issues/3) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | phanhoanglevy | 4 | 04/12/2026 | 04/12/2026 | #2 | Todo |
| 1.1.4 | Lập ma trận RACI | [#4](https://github.com/Maiquangvu206/project-qldacnttt/issues/4) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | hieuhayho1204 | 3 | 05/12/2026 | 05/12/2026 | #3 | Todo |
| 1.1.5 | Soạn quy trình kiểm soát thay đổi | [#5](https://github.com/Maiquangvu206/project-qldacnttt/issues/5) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | huyenthule | 3 | 06/12/2026 | 06/12/2026 | #2, #3, #4 | Todo |
| 1.2.1 | Xây dựng màn hình nhập và chỉnh kế hoạch | [#6](https://github.com/Maiquangvu206/project-qldacnttt/issues/6) | [1.2](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | hieuhayho1204 | 12 | 07/12/2026 | 15/12/2026 | #2 | Todo |
| 1.2.2 | Tích hợp gợi ý AI và xếp phiên học | [#7](https://github.com/Maiquangvu206/project-qldacnttt/issues/7) | [1.2](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | DoMinhTien21 | 22 | 10/12/2026 | 17/12/2026 | #2, #6 | Todo |
| 1.2.3 | Theo dõi tiến độ và lập lại lịch | [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8) | [1.2](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | phanhoanglevy | 12 | 14/12/2026 | 20/12/2026 | #6, #7 | Todo |
| 1.3.1 | Chạy nghiệm thu NT-01 đến NT-05 | [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9) | [1.3](https://github.com/Maiquangvu206/project-qldacnttt/milestone/3) | phanhoanglevy | 12 | 21/12/2026 | 25/12/2026 | #6, #7, #8 | Todo |
| 1.3.2 | Tổng hợp báo cáo và hướng dẫn chạy demo | [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10) | [1.3](https://github.com/Maiquangvu206/project-qldacnttt/milestone/3) | phanhoanglevy | 8 | 22/12/2026 | 27/12/2026 | #9 | Todo |

### Đối chiếu đầu ra các gói do Vy phụ trách

- [#3](https://github.com/Maiquangvu206/project-qldacnttt/issues/3) bàn giao cây WBS ba cấp và từ điển 10 gói. Hiếu dùng cùng bộ mã để lập và rà RACI.
- [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8) bàn giao lịch trước và sau khi đổi hạn hoặc giờ rảnh. Khi lập lại lịch, giữ nguyên trạng thái của việc đã hoàn thành.
- [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9) bàn giao kết quả NT-01 đến NT-05. Ca chưa đạt cần có dữ liệu đầu vào, thao tác và kết quả để người khác chạy lại.
- [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10) có thể soạn khung báo cáo khi #9 đang chạy. Chỉ chốt kết quả sau khi có phiếu nghiệm thu.
- Hạn #8 cần khớp milestone 1.2 trong bản chốt. Ghi ngày đã xác nhận vào đúng dòng #8 nếu khác bản chụp.

Các quan hệ #6 → #7 → #8 cho phép làm trước phần mẫu. Tích hợp thật cần đầu ra gói trước. #10 có thể chuẩn bị khung báo cáo trước #9, rồi chốt số liệu sau nghiệm thu.

## Tiêu chí nghiệm thu để bổ sung vào từng issue

Khi kiểm tra kho Fork, các mô tả #1–#10 chưa có checklist dạng ô đánh dấu. Dán các tiêu chí dưới đây vào đúng issue và chỉ đánh dấu sau khi người rà xác nhận.

### Issue #1

<!-- Quang — Rà hai tiêu chí ở mục này và cập nhật dòng #1 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Tệp 01 có bối cảnh, tình huống sinh viên mất giờ rảnh và các bên liên quan.
- [ ] Mục tiêu SMART nêu mốc tuần 2–4 và cách đo.

### Issue #2

<!-- Tiên — Rà hai tiêu chí ở mục này và cập nhật dòng #2 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Tệp 02 phân định rõ phạm vi của web demo và phần loại trừ.
- [ ] Năm ca NT-01–NT-05 có đầu vào, thao tác và kết quả mong đợi.

### Issue #3

<!-- Vy — Rà hai tiêu chí ở mục này và cập nhật dòng #3 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Cây có đủ ba cấp và đúng 10 mã cấp 3.
- [ ] Từ điển nêu đầu ra và điều kiện hoàn tất của từng gói.

### Issue #4

<!-- Hiếu — Rà hai tiêu chí ở mục này và cập nhật dòng #4 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Mỗi gói có đúng một A và ít nhất một R.
- [ ] Người thực hiện khớp danh sách và các mã WBS.

### Issue #5

<!-- Huyền — Rà hai tiêu chí ở mục này và cập nhật dòng #5 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Tệp 05 có quy trình, mẫu phiếu và ví dụ CR-01.
- [ ] Ví dụ ghi rõ mã WBS chịu tác động, lý do hoãn và điều kiện xem lại.

### Issue #6

<!-- Hiếu — Rà hai tiêu chí ở mục này và cập nhật dòng #6 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Form nhận được mục tiêu, hạn, ưu tiên và khung giờ rảnh.
- [ ] Thiếu hạn hoặc giờ sai có thông báo và dữ liệu hợp lệ được giữ.

### Issue #7

<!-- Tiên — Rà hai tiêu chí ở mục này và cập nhật dòng #7 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Các phiên nằm trong giờ rảnh, không trùng và không vượt hạn.
- [ ] Thiếu giờ hoặc lỗi AI có thông báo và giữ dữ liệu để thử lại.

### Issue #8

<!-- Vy — Rà hai tiêu chí ở mục này và cập nhật dòng #8 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Lập lại lịch giữ trạng thái của việc đã hoàn thành.
- [ ] Lịch mới dùng hạn và giờ rảnh mới, báo việc chưa xếp được.

### Issue #9

<!-- Vy — Rà hai tiêu chí ở mục này và cập nhật dòng #9 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Có kết quả thực tế và minh chứng cho cả năm ca NT-01–NT-05.
- [ ] Ca chưa đạt có dữ liệu và bước tái hiện để chạy lại.

### Issue #10

<!-- Vy — Rà hai tiêu chí ở mục này và cập nhật dòng #10 trong bảng truy vết sau khi sửa issue thật. -->

- [ ] Báo cáo khớp phiếu nghiệm thu và ghi rõ ca chưa đạt hoặc chưa chạy.
- [ ] Thành viên khác có thể mở demo và chạy lại ít nhất một ca.

## Chi tiết để hoàn thiện mô tả của 10 issue

Dùng nội dung dưới đây cùng hai ô nghiệm thu ở trên. Khi sửa trên GitHub, giữ số issue gốc và đổi tiền tố tiêu đề sang dạng WBS có dấu gạch ngang. Nhãn bên dưới là đề xuất để đưa về bộ nhãn chuẩn của đề.

| Issue | Việc thực hiện và đầu ra cần ghi | Nhãn đề xuất | Người xác nhận |
| --- | --- | --- | --- |
| #1 | Đọc phạm vi, bổ sung ví dụ mất giờ rảnh và mốc SMART. Gắn link tệp 01 và ghi cách đo từng tuần | type:docs, priority:high | Quang |
| #2 | Chốt web app, các giới hạn, quy tắc xếp lịch và năm ca NT. Gắn tệp 02 và Depends on #1 | type:docs, priority:high | Quang |
| #3 | Lập cây từ phạm vi đã chốt, điền từ điển 10 gói và đầu ra. Dẫn tệp 03 và Depends on #2 | type:design, priority:high | Quang |
| #4 | Dùng danh sách gói để lập RACI và so assignee trên Project. Dẫn tệp 04 và Depends on #3 | type:docs, priority:medium | Quang |
| #5 | Soạn mẫu yêu cầu thay đổi, người duyệt, ví dụ và cách đóng phiếu. Dẫn tệp 05 và Depends on #2, #3, #4 | type:docs, priority:medium | Quang |
| #6 | Làm form nhập dữ liệu và giao diện sửa phiên học. Giao ba đầu vào mẫu gồm đúng, thiếu hạn và sai giờ. Depends on #2 | type:dev, priority:high | Tiên |
| #7 | Nhận gợi ý AI, kiểm cấu trúc rồi xếp phiên. Giao lịch mẫu, danh sách việc chưa xếp và phản hồi mô phỏng. Depends on #2, #6 | type:dev, priority:high | Tiên |
| #8 | Lưu lịch, đánh dấu việc đã xong, xếp lại phần còn lại sau khi đổi giờ. Giao lịch trước và sau để chạy NT-03. Depends on #6, #7 | type:dev, priority:high | Tiên |
| #9 | Chạy NT-01–NT-05, lưu phiếu kết quả và thao tác tái hiện lỗi. Depends on #6, #7, #8 | type:test, priority:high | Hiếu |
| #10 | Viết báo cáo và hướng dẫn để người khác mở demo, nhập dữ liệu mẫu và chạy thử. Chốt báo cáo sau kết quả #9. Depends on #9 | type:docs, priority:medium | Quang |

### Đối chiếu phụ thuộc với lịch

- #7 bắt đầu trước hạn #6. Tiên có thể chuẩn bị phản hồi mô phỏng trong lúc Hiếu làm giao diện. Khi #6 bàn giao cấu trúc dữ liệu và ba mẫu nhập, mới xác nhận phần tích hợp.
- #8 bắt đầu trước hạn #7. Vy có thể làm phần lưu trạng thái bằng lịch mẫu. Khi #7 giao lịch hợp lệ và danh sách việc chưa xếp, Vy kiểm lại kết quả đổi thời gian.
- #9 cần đầu ra của #6–#8 trước khi nghiệm thu. #10 có thể chuẩn bị khung báo cáo song song, nhưng chỉ ghi kết luận đạt hay chưa đạt sau khi có minh chứng từ #9.
- Nếu đổi hạn #8 để khớp milestone 1.2 hoặc đổi hạn milestone, cập nhật cả Project và bảng này sau khi nhóm đồng ý.

### Cách ghi minh chứng trong issue

Tiêu chí nghiệm thu cần trỏ được tới đầu ra đã nêu. Với #6, người thực hiện gửi đường dẫn bản chạy hoặc minh chứng thử form và bộ đầu vào. Với #7, lưu lịch đề xuất kèm dữ liệu dùng để tạo lịch. Với #9, lưu mã ca, phiên bản demo, kết quả mong đợi, kết quả thực tế và bước tái hiện nếu lỗi. Người xác nhận chỉ tick các tiêu chí đã kiểm được.
