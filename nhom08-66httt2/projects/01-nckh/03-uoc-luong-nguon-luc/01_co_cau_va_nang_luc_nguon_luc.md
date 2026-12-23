# Cơ cấu và năng lực nguồn lực

**Nhóm** nhom08-66httt2  
**Sản phẩm** Web app hỗ trợ lập kế hoạch học tập cá nhân hóa bằng AI  
**Cơ sở lập** WBS/RACI TASK01 và ảnh Table của Project TASK02. Kế hoạch gốc kéo dài từ 30/11 đến 27/12/2026. Nhóm đã xác nhận quỹ giờ. Điểm kỹ năng và cấu hình thiết bị vẫn là dự kiến.

## RBS

1. **Nhân lực.** Năm thành viên đảm nhiệm PM, BA, tích hợp AI/backend, frontend và QA. Bảng dưới quy đổi giờ rảnh dự kiến sang giờ làm việc hữu ích.
2. **Hạ tầng.** Dự kiến 5 máy cá nhân. Máy chạy demo cần trình duyệt, mạng ổn định, CPU tối thiểu 2 nhân và RAM 8 GB theo giả định lập kế hoạch. Nhóm dự kiến 0 giờ GPU và 0 tháng thuê máy chủ. Kiểm tra cấu hình thực trước khi chạy demo.
3. **Phần mềm, API và dữ liệu.** 5 tài khoản GitHub, trình duyệt và IDE trên máy nhóm. Nhóm dự kiến dùng GPT-5 mini (`gpt-5-mini`) qua OpenAI API trên máy chủ Node.js và Express. Chuẩn bị 5 bộ ca giả lập NT-01 đến NT-05 và tệp phản hồi mẫu. Dự kiến dưới 50 MB, không dùng dữ liệu hồ sơ thật của sinh viên.
4. **Ngân sách và dự phòng.** Tách tiền mặt và giờ công quy đổi. Dùng dự phòng 15% cho cả hai loại, tính riêng theo đơn vị tại [dự toán](./05_du_toan_chi_phi_va_ha_tang.md).

## Công nghệ dự kiến và năng lực cần kiểm chứng

Ngày 16/12/2026 nhóm mới có tài liệu Task 01–02. Các lựa chọn sau là căn cứ lập dự toán cho bản demo chạy trên máy cá nhân. Điểm kỹ năng bên dưới là giả định theo vai trò, chưa chứng minh mức thành thạo từng công cụ.

| Thành phần | Công nghệ | Người phụ trách và cách kiểm tra |
|---|---|---|
| Giao diện #6, #8 | React, TypeScript, Vite | Hiếu dựng biểu mẫu và trình chỉnh phiên. Vy kiểm tra việc giữ dữ liệu khi người dùng đổi hạn hoặc khi AI lỗi. |
| Dịch vụ #7 | Node.js, Express, OpenAI API (GPT-5 mini) | Tiên nhận dữ liệu từ trình duyệt, gọi OpenAI từ phía máy chủ và kiểm tra cấu trúc JSON. Vy thử phản hồi sai và luồng nhập tay. |
| Xếp lịch #7, #8 | TypeScript chạy trên Node.js | Tiên viết quy tắc ưu tiên, giới hạn giờ rảnh và hạn nộp. Vy kiểm tra việc loại nhiệm vụ đã xong khỏi lần xếp tiếp theo. |
| Lưu trữ #8 | SQLite cục bộ, truy cập qua Express | Vy lưu kế hoạch, phiên học và trạng thái. Tiên kiểm tra việc đọc lại sau khi khởi động lại máy chủ. |
| Kiểm thử #6–#9 | Vitest và Playwright | Hiếu và Vy kiểm tra quy tắc riêng bằng Vitest, sau đó dùng Playwright chạy các luồng NT-01 đến NT-05 trên trình duyệt. |

Nếu chưa ai tự chạy lại được luồng tích hợp của Tiên, #7 vẫn phụ thuộc một người. Cặp Tiên và Vy cần chứng minh khả năng xử lý lỗi bằng mẫu trước khi dùng hạn mức thật.

## Quỹ giờ khả dụng

Cả 5 thành viên đã xác nhận giờ rảnh sau khi trừ thời gian học, thi và lịch cá nhân. Nhóm dùng hệ số tập trung 0,75. Quỹ theo giai đoạn lần lượt bằng 1, 2 và 1 lần quỹ tuần.

| Thành viên | Vai trò chính | Giờ rảnh/tuần | Focus Factor | Số tuần | Giờ hữu ích/tuần | Giờ/4 tuần |
| --- | --- | --- | --- | --- | --- | --- |
| Quang | PM | 6 | 0,75 | 4 | 4,50 | 18,00 |
| Huyền | BA | 6 | 0,75 | 4 | 4,50 | 18,00 |
| Tiên | AI/backend | 10 | 0,75 | 4 | 7,50 | 30,00 |
| Hiếu | Frontend/QA | 7 | 0,75 | 4 | 5,25 | 21,00 |
| Vy | Phát triển/QA | 8 | 0,75 | 4 | 6,00 | 24,00 |

**Available Hours = giờ rảnh mỗi tuần × Focus Factor × số tuần.** Năm người có 37 giờ rảnh mỗi tuần, tương đương 148 giờ trong bốn tuần. Hệ số 0,75 dành 37 giờ cho gián đoạn và chuyển việc, còn 111 giờ hữu ích. Họp chuyên môn đã phân bổ trong WBS được tính vào giờ thực hiện. Dự phòng PERT là phần nhu cầu có thể phát sinh, không trừ lần nữa khỏi quỹ giờ.

Nếu một người giảm 2 giờ rảnh trong tuần thi, trừ tiếp 1,5 giờ hữu ích ở đúng tuần đó và tính lại mức tải trước khi chốt ngày.

## Ma trận kỹ năng dự kiến

Thang 1–4 (phạm vi sinh viên, mức 4 là trần): 1 chưa biết hoặc cần hướng dẫn nhiều; 2 hiểu cơ bản, chưa tự làm trọn vẹn; 3 làm được việc cơ bản độc lập; 4 thành thạo, xử lý được vấn đề phức tạp và kèm được bạn. Không dùng mức 5. Đây là điểm dự kiến, chờ từng thành viên tự xác nhận.

| Kỹ năng | Quang | Huyền | Tiên | Hiếu | Vy |
| --- | --- | --- | --- | --- | --- |
| Lập kế hoạch, phối hợp | 4 | 3 | 3 | 2 | 3 |
| Phân tích yêu cầu, tài liệu | 4 | 4 | 3 | 3 | 3 |
| Frontend, kiểm tra đầu vào | 2 | 2 | 3 | 4 | 3 |
| Backend và tích hợp LLM | 2 | 1 | 4 | 2 | 2 |
| Xếp lịch và xử lý dữ liệu | 2 | 2 | 4 | 3 | 3 |
| Kiểm thử và ghi minh chứng | 3 | 3 | 3 | 4 | 4 |

## Quỹ giờ gốc và điều kiện áp dụng lịch thay thế

Ngày 12/12/2026 nhóm đã xác nhận mức giờ rảnh của bốn tuần gốc sau khi trừ lịch học, thi và việc cá nhân. Ngày 16/12 nhóm cho biết chỉ có tài liệu Task 01–02, chưa có mã nguồn. Các mốc tích hợp và nghiệm thu cũ không phản ánh tiến độ thực tế.

[Lịch đề xuất T1–T8](./03_danh_gia_va_can_bang_nguon_luc.md) áp dụng hệ số 0,75 và quỹ tuần đã xác nhận từ 21/12/2026 đến 14/02/2027. Quỹ dự kiến của Quang, Huyền, Tiên, Hiếu, Vy lần lượt là 36, 36, 60, 42, 48 giờ. Tổng 222 giờ đã bao gồm tuần 21–27/12, không cộng thêm quỹ 111 giờ của lịch cũ.

Ngày 17/12/2026, nhóm xác nhận cả 5 người có đủ quỹ T1–T8 sau khi xét lịch thi, việc cá nhân và nghỉ Tết. Quỹ hữu ích mỗi tuần theo thứ tự trên là 4,50 + 4,50 + 7,50 + 5,25 + 6 = 27,75 giờ. Xác nhận này chỉ áp dụng cho nguồn lực, không thay đổi hạn 27/12. Nếu lịch thay đổi, tính lại quỹ của tuần bị ảnh hưởng. Nếu Tiên mất 2 giờ rảnh ở T3 thì quỹ hữu ích còn 6 giờ, vừa đủ phần giao 6 giờ và không còn thời gian phát sinh. Quang rà tải và đề xuất chuyển phần kiểm thử hoặc dời mốc khi thiếu quỹ.

## Cách xác nhận kỹ năng và tài nguyên

| Kỹ năng | Việc thử | Minh chứng |
| --- | --- | --- |
| PM | Đánh giá một đề xuất thay đổi | Xác định được gói bị ảnh hưởng và người ra quyết định |
| BA | Viết dữ liệu cho NT-02 | Người khác chạy lại được mà không phải đoán hạn hoặc ưu tiên |
| AI/backend | Thử phản hồi hợp lệ và sai cấu trúc | Giải thích cách lọc dữ liệu và báo lỗi trước khi xếp lịch |
| Frontend | Nhập thiếu hạn và nhập sai giờ | Chỉ đúng trường cần sửa, dữ liệu hợp lệ vẫn còn |
| QA | Tái hiện lỗi trùng lịch ở NT-05 | Ghi đủ phiên bản, dữ liệu, bước chạy và kết quả |

Điểm 3 cần minh chứng làm được việc cơ bản độc lập; điểm 4 cần minh chứng xử lý được vấn đề phức tạp và kèm được thành viên khác. Vì là sinh viên, thang chỉ dùng 1–4, không kỳ vọng mức 5; mỗi thành viên tự rà điểm trước khi chốt ma trận.

Chọn máy demo chính và một máy dự phòng. Chạy cùng bộ dữ liệu giả lập trên cả hai máy. Xác nhận người tích hợp có quyền truy cập kho, người kiểm thử mở được issue và khóa API nằm trong cấu hình cục bộ.

## Khoảng trống kỹ năng và kế hoạch ghép cặp

Mức yêu cầu dưới đây là giả định để phân công theo ma trận. Chênh lệch bằng mức yêu cầu trừ mức hiện có nếu thiếu. Người hỗ trợ chỉ nhận phần đã thử được.

| Gói | Kỹ năng và mức cần | Người thực hiện và mức dự kiến | Cặp hỗ trợ và giờ công | Điều kiện kết thúc |
|---|---|---|---|---|
| #6 | Frontend 4 | Hiếu 4, đủ | Vy 3 thử đầu vào theo mẫu | Chặn dữ liệu sai và giữ trường hợp lệ |
| #7 | Tích hợp LLM 4 | Tiên 4, Vy 2 thiếu 2 mức khi thay Tiên | Tiên và Vy cùng làm 2 giờ ở T2, tương ứng 4 giờ công | Vy tự chạy lại NT-04, phân biệt lỗi hết thời gian và phản hồi sai, mô tả cách khôi phục |
| #8 | Xử lý lịch 4 | Vy 3, thiếu 1 mức | Tiên và Vy cùng làm 1 giờ ở T4, tương ứng 2 giờ công | Vy tự chạy NT-03, giữ trạng thái việc đã xong và xếp lại việc còn lại |
| #9 | QA 4 | Vy 4, Hiếu 4, đủ | Hiếu kiểm tra chéo kết quả của Vy | Người thứ hai tái hiện được cả hai lỗi NT-05 |
| #10 | Tài liệu 3 | Vy 3, đủ | Quang và Huyền cùng rà nội dung | Kết luận đối chiếu được với phiếu NT-01 đến NT-05 |

Tổng thời gian hướng dẫn dự kiến là **3 giờ ghép cặp, tương ứng 6 giờ công**, đã nằm trong phần Tiên và Vy nhận ở [bảng tải](./03_danh_gia_va_can_bang_nguon_luc.md). #7 vẫn là điểm phụ thuộc duy nhất (SPOF) cho đến khi có người thứ hai tự xử lý được tích hợp thật. Nếu Tiên vắng mặt, Vy tiếp tục kiểm tra bằng mẫu, Quang rà lại ngày tích hợp. Kết quả thử mẫu không xác nhận kết nối API thật.

Xem [bảng cung ứng, hạn mức và chi phí](./05_du_toan_chi_phi_va_ha_tang.md) để đối chiếu ba nhóm nguồn lực còn lại.

### Kiểm tra người thay thế ở #7

Trong 2 giờ ghép cặp T2, Tiên hướng dẫn 30 phút, Vy tự chạy 60 phút và hai người đối chiếu kết quả 30 phút. Vy phải tự khởi chạy dịch vụ, thử JSON hợp lệ, phản hồi thời lượng âm và tình huống hết thời gian chờ. Lưu lệnh chạy, mã commit, kết quả Vitest và bằng chứng dữ liệu đầu vào không mất. Không đưa khóa API vào minh chứng.

Tiên kiểm tra kết quả trước khi kết thúc T2. Chỉ xác nhận Vy đủ khả năng thay thế sau khi tự kiểm tra được một lượt kết nối thật trong hạn mức #7 và giải thích được cách phục hồi. Nếu chưa đạt, giữ Tiên là đầu mối, dùng mẫu cho phần độc lập và báo Quang để rà lịch trước T3. Hiện chưa có kết quả thực nghiệm.
