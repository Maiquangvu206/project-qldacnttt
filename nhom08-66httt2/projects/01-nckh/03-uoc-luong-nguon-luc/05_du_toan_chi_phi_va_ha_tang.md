# Dự toán chi phí và hạ tầng

## Hạ tầng và dữ liệu cho bản demo

- **Máy tính:** 5 máy cá nhân theo kế hoạch, lấy CPU 2 nhân và RAM 8 GB làm mức kiểm tra ban đầu cho web chạy cục bộ. Dùng máy của thành viên khác làm dự phòng trình bày. Mức này là giả định, cần chạy thử trên máy được chọn.
- **Cloud/GPU:** 0 giờ GPU và 0 tháng thuê VPS trong phương án demo cục bộ. Khi cần chia sẻ bản trình diễn, thống nhất lại cách triển khai và chi phí trước khi đưa vào phạm vi.
- **Dữ liệu:** 5 bộ ca NT dùng đầu vào giả lập do nhóm viết. Không phát sinh gán nhãn tập lớn. Dự trù dưới 50 MB cho bộ thử, phản hồi mô phỏng và minh chứng văn bản. Ảnh hoặc video nếu có được đo riêng.
- **OpenAI API (GPT-5 mini, `gpt-5-mini`)** Dự trù tối đa 70 lượt, gồm 45 lượt xây dựng và 25 lượt kiểm thử. Với giả định 2.000 token/lượt, mức sử dụng dự kiến là 140.000 token. Dùng phản hồi mô phỏng khi mất mạng, hết hạn mức hoặc cần tái hiện lỗi.
- **Công cụ:** 5 tài khoản GitHub, IDE và trình duyệt sẵn có. Dự kiến không mua giấy phép, tên miền và thiết bị khảo sát.

## Bảng cung ứng và dự toán phi nhân lực

Đơn giá bằng 0 là chi phí tăng thêm dự kiến khi dùng tài nguyên sẵn có. Hai dòng API tính theo lượng token dự kiến. Hạn mức chi tiêu của nhóm trình bày riêng bên dưới.

| Nhóm | Hạng mục | Số lượng | Đơn vị | VNĐ/đơn vị | Tổng VNĐ | Giới hạn và phương án thay thế |
|---|---|---:|---|---:|---:|---|
| Hạ tầng | Máy cá nhân | 5 | máy | 0 | 0 | Kiểm tra CPU và RAM trước demo, đổi sang máy thứ hai nếu chạy không ổn định |
| Hạ tầng | GPU đám mây | 0 | giờ | 0 | 0 | Không huấn luyện hoặc chạy mô hình cục bộ, không cần VRAM chuyên dụng |
| Hạ tầng | Hosting và tên miền | 0 | tháng | 0 | 0 | Chạy trên máy nhóm, không cam kết truy cập công khai |
| Dữ liệu | Ca nghiệm thu tự tạo | 5 | bộ | 0 | 0 | Dưới 50 MB cho dữ liệu văn bản, tạo lại từ đặc tả nếu thiếu tệp |
| API | GPT-5 mini, đầu vào | 0,07 | triệu token | 6.500 | 455 | Dùng dữ liệu mẫu khi thử lặp |
| API | GPT-5 mini, đầu ra | 0,07 | triệu token | 52.000 | 3.640 | Theo dõi cả token suy luận |
| Công cụ | GitHub | 5 | tài khoản | 0 | 0 | Cần quyền truy cập Project. Khi gián đoạn, ghi thay đổi cục bộ và đồng bộ lại khi có quyền |
| Công cụ | IDE và trình duyệt | 5 | bộ | 0 | 0 | Dùng bản có quyền sử dụng phù hợp, đổi công cụ nếu tính năng cần trả phí |
| **Tổng** | **Trước dự phòng** | | | | **4.095** | |

## Căn cứ tính chi phí GPT-5 mini

Theo [bảng giá GPT-5 mini của OpenAI](https://developers.openai.com/api/docs/models/gpt-5-mini), mỗi triệu token đầu vào thông thường có giá 0,25 USD và mỗi triệu token đầu ra có giá 2,00 USD. Nhóm dùng tỷ giá giả định 26.000 VNĐ/USD để lập dự toán ngày 16/12/2026, chưa tính thuế và phí thanh toán. Không giả định có giảm giá do lưu đệm.

Mỗi lượt dự kiến 1.000 token đầu vào và 1.000 token đầu ra tính phí, bao gồm cả [token suy luận](https://developers.openai.com/api/docs/guides/reasoning). Chi phí 70 lượt bằng (70.000 × 0,25 + 70.000 × 2,00) ÷ 1.000.000 = **0,1575 USD**, tương đương **4.095 VNĐ**.

| Gói | Lượt gọi thật | Token đầu vào | Token đầu ra | Dự toán (VNĐ) |
|---|---:|---:|---:|---:|
| #7 Phát triển | 45 | 45.000 | 45.000 | 2.632,50 |
| #9 Kiểm thử | 25 | 25.000 | 25.000 | 1.462,50 |
| Tổng | 70 | 70.000 | 70.000 | 4.095,00 |

Nếu đầu ra tính phí tăng lên 2.000 token mỗi lượt và đầu vào giữ nguyên, chi phí 70 lượt tăng lên 7.735 VNĐ. Khi chạy thật, dùng số token tính phí trong báo cáo sử dụng, tránh cộng token suy luận hai lần.

## Ngân sách tiền mặt dự kiến

Trần API **100.000 VNĐ** là mức giả định để nhóm xác nhận, không phải giá của nhà cung cấp. Chi phí thực tế phải đối chiếu bảng giá và khả năng chi trả trước khi mua.

| Khoản | Hạn mức (VNĐ) |
| --- | --- |
| Trần API cơ sở | 100.000 |
| Hosting, GPU và tên miền | 0 |
| Dữ liệu, khảo sát và in ấn | 0 |
| Dự phòng tiền mặt (15%) | 15.000 |
| Trần tiền mặt dự kiến | 115.000 |

## Nhân công quy đổi phục vụ bài tập

| Vai trò | Giờ cả dự án | Giờ còn lại | Đơn giá giả định (VNĐ/giờ) | Cả dự án (VNĐ) | Còn lại (VNĐ) |
|---|---:|---:|---:|---:|---:|
| Quang – PM | 33 | 29 | 70.000 | 2.310.000 | 2.030.000 |
| Huyền – BA | 32 | 29 | 60.000 | 1.920.000 | 1.740.000 |
| Tiên – AI/backend | 49 | 44 | 90.000 | 4.410.000 | 3.960.000 |
| Hiếu – Frontend/QA | 34 | 31 | 75.000 | 2.550.000 | 2.325.000 |
| Vy – Dev/QA | 41 | 37 | 75.000 | 3.075.000 | 2.775.000 |
| Nhân công cơ sở | 189 | 170 | | 14.265.000 | 12.830.000 |
| Dự phòng 15% | 28,35 | 25,50 | | 2.139.750 | 1.924.500 |
| Tổng nhân công | 217,35 | 195,50 | | 16.404.750 | 14.754.500 |

Theo mức tiêu thụ dự kiến, nhân công cơ sở cộng API là 14.265.000 + 4.095 = **14.269.095 VNĐ** trước dự phòng. Khoản 4.095 VNĐ nằm trong trần 100.000 VNĐ, không cộng thêm vào trần.

Tổng quy đổi tối đa theo ngân sách cả dự án gồm nhân công có dự phòng và trần tiền mặt 115.000 VNĐ là **16.519.750 VNĐ**. Phần #6–#10 tương ứng **14.869.500 VNĐ** nếu dành toàn bộ hạn mức API cho phần chưa làm. Hai số không cộng dồn. Đơn giá phục vụ bài tập, không phải khoản lương đã chi. Giữ hạn mức tiền mặt theo số lượt gọi, không nhân lên theo số tuần. Nếu thử lại nhiều hơn 70 lượt, cần rà giá và phê duyệt riêng trước khi chi thêm.

## Chi phí gắn với phương án kỹ thuật

- **#6 và #8.** Nhóm dự kiến chạy React và Vite trên máy cá nhân, dùng Node.js với Express và tệp SQLite cục bộ. Dự toán tăng thêm cho máy chủ và cơ sở dữ liệu là 0 VNĐ nếu hai máy demo chạy được cấu hình này.
- **#7.** Chỉ máy chủ Express gọi OpenAI API. Khóa nằm trong biến môi trường phía máy chủ, không đưa vào mã React hoặc kho Git. Dự kiến 45 lượt × 2.000 token = 90.000 token cho phát triển. Mô hình dự kiến là `gpt-5-mini`.
- **#9.** Dành tối đa 25 lượt × 2.000 token = 50.000 token cho kiểm thử thật. Vitest dùng phản hồi mẫu cho lỗi định dạng và hết thời gian chờ. Playwright chạy lại luồng với cơ sở dữ liệu thử riêng. Ghi rõ lượt nào thực sự gọi API.
- **#10.** Dùng lại kết quả đã lưu khi diễn tập. Nếu cần gọi thật lúc trình diễn, trừ lượt đó khỏi 25 lượt kiểm thử. Không cấp thêm hạn mức ngoài 70 lượt chung.

## Theo dõi hạn mức API

70 lượt là trần lập kế hoạch, chia thành 45 lượt xây dựng và 25 lượt kiểm thử. Ghi theo mã issue, ngày, mục đích, chế độ chạy, token đầu vào và đầu ra. Theo dõi cả lượt lỗi nếu nhà cung cấp tính phí. Phản hồi mô phỏng được ghi riêng để người khác có thể chạy lại.

| Mốc | Điều kiện | Xử lý |
| --- | --- | --- |
| Bình thường | Dưới 50 lượt và chưa dùng 70% trần API | Ưu tiên ca cần xác minh tích hợp thật |
| Gần trần | Từ 50 lượt hoặc đã dùng 70% trần API | Dùng mẫu phản hồi cho ca lặp và rà số lượt cần cho nghiệm thu |
| Chạm trần | 70 lượt hoặc 100.000 VNĐ API cơ sở | Rà nhu cầu trước khi gọi thêm. Chỉ dùng dự phòng khi nhóm thống nhất và ghi lý do |

Trước khi gọi thật, kiểm tra quyền truy cập mô hình, hạn mức tài khoản và giá hiện hành.

## So sánh phương án demo

| Phương án | Điều kiện | Tiền mặt dự kiến | Mục đích |
| --- | --- | ---: | --- |
| Cục bộ, dùng phản hồi mô phỏng | Có dữ liệu mẫu và đã thử trên máy của nhóm | 0 VNĐ tiền API | Kiểm quy tắc xếp lịch và tái hiện lỗi |
| Cục bộ, kết nối OpenAI API | Có mạng và quyền dùng API, đã thử cấu hình | Tối đa 115.000 VNĐ gồm dự phòng | Xác minh phần gọi AI thật và chạy demo |

### Rà hạ tầng và ghi chi phí sau khi chạy

- Chạy NT-01 và NT-05 trên máy chính. Mở lại trên máy dự phòng bằng phản hồi mô phỏng để kiểm việc chuyển máy.
- Xác nhận tệp đầu vào dùng lịch và mã nhiệm vụ giả lập. Không cần đưa thông tin cá nhân thật vào dữ liệu demo.
- Ghi số lượt, token và phần tiền thực tế theo chứng từ hoặc bảng sử dụng của nhà cung cấp. Khoản chưa phát sinh giữ ở cột dự kiến.
- Nếu dùng giờ dự phòng, ghi người làm, số giờ và đơn giá quy đổi tương ứng. Tiền quy đổi nhân công và chi tiền mặt được theo dõi riêng.

## Kết luận khả thi theo năm câu hỏi nghiệm thu

1. **Nguồn và quyền sử dụng dữ liệu.** Nhóm tự tạo dữ liệu từ [đặc tả NT-01 đến NT-05](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md). Không tải bộ dữ liệu bên ngoài. Nếu bổ sung dữ liệu chưa rõ quyền sử dụng, dừng ca liên quan cho đến khi có nguồn hợp lệ.
2. **Khối lượng gắn nhãn.** Trong #9, 5 giờ cho 5 bộ tương đương trung bình 60 phút/bộ để tạo đầu vào, gắn mã và ghi kết quả mong đợi. Đây là nhãn ca kiểm thử, không phải nhãn huấn luyện. Tám giờ chạy thử bao gồm cả hai biến thể của NT-04 và NT-05. Còn 8 giờ sửa lỗi, 5 giờ hồi quy và 3 giờ cập nhật tài liệu trong M = 29 giờ.
3. **Cấu hình.** #6–#10 dùng trình duyệt và dịch vụ từ xa. Chưa có số đo RAM thực tế. Hiếu cần chạy NT-01 và NT-05 trên hai máy, ghi cấu hình, lỗi và khả năng mở lại lịch. Chỉ xác nhận máy sẵn sàng sau khi chạy thành công.
4. **API và hosting.** Chạy cục bộ dự kiến không phát sinh phí hosting. Mức tiêu thụ 4.095 VNĐ cho GPT-5 mini thấp hơn trần cơ sở 95.905 VNĐ. Nhóm vẫn cần xác nhận tài khoản có quyền gọi API trước khi nghiệm thu.
5. **Khi hết hạn mức.** Tiên chuẩn bị mẫu hợp lệ, mẫu thời lượng âm và tình huống hết thời gian chờ theo NT-04. Vy kiểm tra khả năng giữ dữ liệu và nhập tay. Thiếu quyền API thì hoãn kiểm tra kết nối thật của #7, ghi rõ phần chưa nghiệm thu trong #9 và #10. Phản hồi mô phỏng chỉ chứng minh cách ứng dụng xử lý đầu vào.

**Kết luận.** Phương án cục bộ phù hợp để chuẩn bị và kiểm thử quy tắc với dữ liệu giả lập. Quyết định demo tích hợp thật còn phụ thuộc vào kết quả thử máy, quyền API, đơn giá và quỹ giờ trước hạn trong [bảng cân bằng](./03_danh_gia_va_can_bang_nguon_luc.md).
