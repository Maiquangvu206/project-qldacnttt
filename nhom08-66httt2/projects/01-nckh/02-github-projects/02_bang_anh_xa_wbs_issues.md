# Bảng ánh xạ WBS sang GitHub Issues

Bảng này nối **10 gói WBS cấp 3** với issue #1–#10 của bản web demo. Dùng [WBS TASK01](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) để kiểm tra mã gói và [RACI](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) để kiểm tra người thực hiện.

- Ngày 17/12/2026 nhóm dùng GitHub CLI đọc lại [Project #5](https://github.com/users/Maiquangvu206/projects/5/views/1). [Ảnh ngày 13/12](./images/table_view.png) chỉ phản ánh lần chụp trước.
- **Estimate** là giờ công kế hoạch. Nhóm đã đối chiếu với Task 03 và kiểm tra các liên kết **Depends on** trong từng Issue.

## Ma trận truy vết

| Mã WBS | Gói công việc | Issue | Milestone | R (GitHub) | Estimate (giờ) | Start Date | Target Date | Depends on | Status 17/12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.1.1 | Viết tổng quan và mục tiêu SMART | [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | Maiquangvu206 | 4 | 30/11/2026 | 01/12/2026 | — | Done |
| 1.1.2 | Chốt phạm vi web demo và tiêu chí nghiệm thu | [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | DoMinhTien21 | 5 | 02/12/2026 | 03/12/2026 | #1 | Done |
| 1.1.3 | Lập cây và từ điển WBS | [#3](https://github.com/Maiquangvu206/project-qldacnttt/issues/3) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | phanhoanglevy | 4 | 04/12/2026 | 04/12/2026 | #2 | Done |
| 1.1.4 | Lập ma trận RACI | [#4](https://github.com/Maiquangvu206/project-qldacnttt/issues/4) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | hieuhayho1204 | 3 | 05/12/2026 | 05/12/2026 | #3 | Done |
| 1.1.5 | Soạn quy trình kiểm soát thay đổi | [#5](https://github.com/Maiquangvu206/project-qldacnttt/issues/5) | [1.1](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | huyenthule | 3 | 06/12/2026 | 06/12/2026 | #2, #3, #4 | Done |
| 1.2.1 | Xây dựng màn hình nhập và chỉnh kế hoạch | [#6](https://github.com/Maiquangvu206/project-qldacnttt/issues/6) | [1.2](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | hieuhayho1204 | 36 | 07/12/2026 | 15/12/2026 | #2 | In Progress |
| 1.2.2 | Tích hợp gợi ý AI và xếp phiên học | [#7](https://github.com/Maiquangvu206/project-qldacnttt/issues/7) | [1.2](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | DoMinhTien21 | 50 | 10/12/2026 | 17/12/2026 | #2, #6 | Todo |
| 1.2.3 | Theo dõi tiến độ và lập lại lịch | [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8) | [1.2](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | phanhoanglevy | 30 | 14/12/2026 | 20/12/2026 | #6, #7 | Todo |
| 1.3.1 | Chạy nghiệm thu NT-01 đến NT-05 | [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9) | [1.3](https://github.com/Maiquangvu206/project-qldacnttt/milestone/3) | phanhoanglevy | 30 | 21/12/2026 | 25/12/2026 | #6, #7, #8 | Todo |
| 1.3.2 | Tổng hợp báo cáo và hướng dẫn chạy demo | [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10) | [1.3](https://github.com/Maiquangvu206/project-qldacnttt/milestone/3) | phanhoanglevy | 24 | 22/12/2026 | 27/12/2026 | #9 | Todo |

Tổng mới **189 giờ công** gồm 19 giờ cho 1.1, 116 giờ cho 1.2 và 54 giờ cho 1.3. Mốc cũ 85 giờ được lưu trong [bảng chênh lệch](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md).

## Bàn giao giữa các gói do Vy phụ trách

- [#3](https://github.com/Maiquangvu206/project-qldacnttt/issues/3) giao cho Hiếu cây WBS ba cấp và từ điển 10 gói. Hiếu dùng danh sách mã cấp 3 để lập và rà ma trận ở #4.
- [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8) nhận lịch đề xuất từ #7. Khi bàn giao cho #9, lưu một lịch trước và sau khi thay đổi hạn hoặc giờ rảnh, kèm trạng thái nhiệm vụ để kiểm tra ca NT-03.
- [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9) dùng bản demo đã nối luồng và bộ ca NT-01 đến NT-05. Mỗi phiếu ghi phiên bản demo, dữ liệu đầu vào, kết quả thực tế và trạng thái. Hiếu cần đủ dữ liệu để kiểm lại ca chưa đạt.
- [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10) có thể soạn khung báo cáo khi #9 đang chạy. Khi chốt báo cáo, dùng kết quả thực tế của #9 và kèm hướng dẫn để người khác chạy lại ít nhất một ca.

## Tiêu chí nghiệm thu theo issue

Nhóm đã đối chiếu hai tiêu chí của mỗi gói #1–#5 với [hồ sơ phạm vi](../01-pham-vi-du-an/). Các tiêu chí của #6–#10 chờ kiểm tra bản demo. Danh sách chi tiết nằm trong từng Issue.

### Issue #1

**Đối chiếu đầu ra #1.** Tệp tổng quan của TASK01 trình bày tình huống sinh viên mất một buổi học và cách bản web demo đề xuất lịch mới. Ba mốc SMART từ tuần 2 đến tuần 4 là đầu vào để #2 xác định chức năng và năm ca nghiệm thu.

- [x] Tệp 01 có bối cảnh, tình huống sinh viên mất giờ rảnh và các bên liên quan.
- [x] Mục tiêu SMART nêu mốc tuần 2–4 và cách đo.

### Issue #2

**Đối chiếu đầu ra #2.** Phạm vi đã chốt là bản web demo chạy trên trình duyệt. Năm ca NT-01 đến NT-05 lần lượt kiểm đủ giờ, thiếu giờ, đổi hạn, lỗi AI và chỉnh lịch sai. Mỗi ca có đầu vào, thao tác và kết quả mong đợi. Đồng bộ lịch bên ngoài để ngoài phạm vi demo.

- [x] Tệp 02 phân định rõ phạm vi của web demo và phần loại trừ.
- [x] Năm ca NT-01–NT-05 có đầu vào, thao tác và kết quả mong đợi.

### Issue #3

- [x] Cây có đủ ba cấp và 10 mã cấp 3 khớp với bảng truy vết.
- [x] Từ điển có đầu ra và điều kiện hoàn tất của từng gói để Hiếu dùng khi lập RACI.

### Issue #4

**Đối chiếu #4.** So các mã WBS cấp 3 với ma trận RACI và assignee trên Project. Mỗi gói có đúng một người chịu trách nhiệm cuối cùng.

- [x] Mỗi gói có đúng một A và ít nhất một R.
- [x] Người thực hiện khớp danh sách và các mã WBS.

### Issue #5

**Đối chiếu đầu ra #5.** Phiếu thay đổi ghi nguồn phát sinh, gói WBS chịu tác động, phương án xử lý và người quyết định. Ví dụ CR-01 dùng để rà quy trình hoãn yêu cầu khỏi bản demo.

- [x] Tệp 05 có quy trình, mẫu phiếu và ví dụ CR-01.
- [x] Ví dụ ghi rõ mã WBS chịu tác động, lý do hoãn và điều kiện xem lại.

### Issue #6

**Minh chứng cần lưu cho #6.** Hiếu giao ba mẫu cùng phiên bản giao diện cho Tiên. Mẫu hợp lệ phải chuyển được sang bộ xếp lịch. Hai mẫu thiếu hạn và sai giờ phải chỉ rõ trường lỗi và giữ nguyên các giá trị hợp lệ. Ghi kết quả thực tế trước khi đánh dấu đạt.

**Đối chiếu #6.** Bàn giao cho #7 ba mẫu nhập: hợp lệ, thiếu hạn và khung giờ sai. Chỉ chuyển dữ liệu hợp lệ sang bộ xếp lịch.

- [ ] Form nhận được mục tiêu, hạn, ưu tiên và khung giờ rảnh.
- [ ] Thiếu hạn hoặc giờ sai có thông báo và dữ liệu hợp lệ được giữ.

### Issue #7

**Minh chứng cần lưu cho #7.** Ghi đầu vào, lịch đầu ra và phần chưa xếp cho NT-01, NT-02. Với NT-04, phân biệt phản hồi mẫu và kết nối thật, ghi cách khôi phục khi phản hồi sai hoặc hết thời gian. Không đưa khóa API vào minh chứng.

**Bàn giao từ #7 sang #8.** Đầu ra gồm danh sách phiên học và những việc chưa có chỗ trước hạn. Dùng dữ liệu hợp lệ từ #6 khi nối luồng thật. Khi AI lỗi, giữ dữ liệu đã nhập để sinh viên thử lại hoặc nhập nhiệm vụ thủ công.

- [ ] Các phiên nằm trong giờ rảnh, không trùng và không vượt hạn.
- [ ] Thiếu giờ hoặc lỗi AI có thông báo và giữ dữ liệu để thử lại.

### Issue #8

- [ ] Chạy NT-03 với một việc đã hoàn thành và một việc còn lại. Sau khi đổi hạn và lập lại lịch, trạng thái việc đã xong vẫn giữ nguyên.
- [ ] Lịch mới tuân theo hạn và giờ rảnh cập nhật. Nếu giờ rảnh thiếu, danh sách hiển thị việc chưa xếp được.

### Issue #9

- [ ] Mỗi ca NT-01–NT-05 có mã phiên bản, dữ liệu đầu vào, kết quả mong đợi và kết quả thực tế.
- [ ] Mỗi ca chưa đạt ghi bước tái hiện để Hiếu hoặc thành viên khác chạy lại được.

### Issue #10

- [ ] Báo cáo khớp phiếu nghiệm thu và ghi rõ ca chưa đạt hoặc chưa chạy.
- [ ] Thành viên khác có thể mở demo và chạy lại ít nhất một ca.

## Đầu ra, nhãn đã gán và người xác nhận

Người xác nhận lấy theo vai trò A trong RACI. Các nhãn dưới đây khớp với kho Fork ngày 13/12/2026.

| Issue | Việc thực hiện và đầu ra cần ghi | Nhãn đã gán | Người xác nhận |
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

## Nhật ký đối chiếu

- **17/12/2026.** Milestone 1.2 và #8 cùng hạn 20/12. #6 đang làm, đã trễ hạn 15/12. #7 chưa bắt đầu dù đến hạn hôm nay. #8–#10 vẫn Todo, phụ thuộc kết quả tích hợp.
- **Trạng thái ngày 13/12/2026.** #1–#5 đã hoàn tất 10 tiêu chí và đóng với lý do Completed. #6–#10 vẫn ở Todo. [CR-01](https://github.com/Maiquangvu206/project-qldacnttt/issues/11) nằm ngoài 10 gói và đã đóng với lý do Not planned.

### Cách ghi minh chứng trong issue

Tiêu chí nghiệm thu cần trỏ được tới đầu ra đã nêu. Với #6, người thực hiện gửi đường dẫn bản chạy hoặc minh chứng thử form và bộ đầu vào. Với #7, lưu lịch đề xuất kèm dữ liệu dùng để tạo lịch. Với #9, lưu mã ca, phiên bản demo, kết quả mong đợi, kết quả thực tế và bước tái hiện nếu lỗi. Người xác nhận chỉ tick các tiêu chí đã kiểm được.
