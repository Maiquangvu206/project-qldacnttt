# Dự toán chi phí và hạ tầng

## Hạ tầng và dữ liệu cho bản demo

- **Máy tính:** 5 máy cá nhân theo kế hoạch, lấy CPU 2 nhân và RAM 8 GB làm mức kiểm tra ban đầu cho web chạy cục bộ. Dùng máy của thành viên khác làm dự phòng trình bày. Mức này là giả định, cần chạy thử trên máy được chọn.
- **Cloud/GPU:** 0 giờ GPU và 0 tháng thuê VPS trong phương án demo cục bộ. Khi cần chia sẻ bản trình diễn, thống nhất lại cách triển khai và chi phí trước khi đưa vào phạm vi.
- **Dữ liệu:** 5 bộ ca NT dùng đầu vào giả lập do nhóm viết. Không phát sinh gán nhãn tập lớn. Dự trù dưới 50 MB cho bộ thử, phản hồi mô phỏng và minh chứng văn bản. Ảnh hoặc video nếu có được đo riêng.
- **API:** Dự trù tối đa 70 lượt, gồm 45 lượt xây dựng và 25 lượt kiểm thử. Với giả định 2.000 token/lượt, trần sử dụng là 140.000 token. Dùng phản hồi mô phỏng khi mất mạng, hết hạn mức hoặc cần tái hiện lỗi.
- **Công cụ:** 5 tài khoản GitHub, IDE và trình duyệt sẵn có. Dự kiến không mua giấy phép, tên miền và thiết bị khảo sát.

## Bảng cung ứng và dự toán phi nhân lực

Đơn giá bằng 0 là chi phí tăng thêm dự kiến khi dùng tài nguyên sẵn có. Dòng API là hạn mức cho một gói sử dụng nội bộ, chưa có báo giá. Bảng ngân sách bên dưới tổng hợp lại các khoản này.

| Nhóm | Hạng mục | Số lượng | Đơn vị | VNĐ/đơn vị | Tổng VNĐ | Giới hạn và phương án thay thế |
|---|---|---:|---|---:|---:|---|
| Hạ tầng | Máy cá nhân | 5 | máy | 0 | 0 | Kiểm tra CPU và RAM trước demo, đổi sang máy thứ hai nếu chạy không ổn định |
| Hạ tầng | GPU đám mây | 0 | giờ | 0 | 0 | Không huấn luyện hoặc chạy mô hình cục bộ, không cần VRAM chuyên dụng |
| Hạ tầng | Hosting và tên miền | 0 | tháng | 0 | 0 | Chạy trên máy nhóm, không cam kết truy cập công khai |
| Dữ liệu | Ca nghiệm thu tự tạo | 5 | bộ | 0 | 0 | Dưới 50 MB cho dữ liệu văn bản, tạo lại từ đặc tả nếu thiếu tệp |
| API | Dịch vụ LLM cho #7 và #9 | 1 | gói tối đa 70 lượt | 100.000 | 100.000 | Dừng gọi thật nếu chưa rõ quyền dùng, giá hoặc hết hạn mức. Chuyển sang mẫu cho phần kiểm thử độc lập |
| Công cụ | GitHub | 5 | tài khoản | 0 | 0 | Cần quyền truy cập Project. Khi gián đoạn, ghi thay đổi cục bộ và đồng bộ lại khi có quyền |
| Công cụ | IDE và trình duyệt | 5 | bộ | 0 | 0 | Dùng bản có quyền sử dụng phù hợp, đổi công cụ nếu tính năng cần trả phí |
| **Tổng** | **Trước dự phòng** | | | | **100.000** | |

## Ngân sách tiền mặt dự kiến

Trần API **100.000 VNĐ** là mức giả định để nhóm xác nhận, không phải giá của nhà cung cấp. Chi phí thực tế phải đối chiếu bảng giá và khả năng chi trả trước khi mua.

| Khoản | Mức cơ sở (VNĐ) |
| --- | --- |
| API | 100.000 |
| Hosting, GPU và tên miền | 0 |
| Dữ liệu, khảo sát và in ấn | 0 |
| Dự phòng tiền mặt (15%) | 15.000 |
| Trần tiền mặt dự kiến | 115.000 |

## Nhân công quy đổi phục vụ bài tập

| Vai trò | Giờ sau cân bằng | Đơn giá giả định (VNĐ/giờ) | Thành tiền (VNĐ) |
| --- | --- | --- | --- |
| Quang – PM | 15 | 70.000 | 1.050.000 |
| Huyền – BA | 14 | 60.000 | 840.000 |
| Tiên – AI/backend | 23 | 90.000 | 2.070.000 |
| Hiếu – Frontend/QA | 16 | 75.000 | 1.200.000 |
| Vy – Dev/QA | 17 | 75.000 | 1.275.000 |
| Tổng nhân công cơ sở | 85 |  | 6.435.000 |
| Dự phòng quy đổi 15% | 12,75 |  | 965.250 |
| Tổng nhân công có dự phòng | 97,75 |  | 7.400.250 |

Tổng dự toán quy đổi có dự phòng gồm trần tiền mặt và nhân công là **7.515.250 VNĐ**. Trong đó chỉ tối đa **115.000 VNĐ** là khoản tiền mặt dự kiến. Nếu nhóm dùng phương án mô phỏng hoàn toàn, chi phí API thực tế có thể bằng 0.

## Theo dõi hạn mức API

70 lượt là trần lập kế hoạch, chia thành 45 lượt xây dựng và 25 lượt kiểm thử. Ghi theo mã issue, ngày, mục đích, chế độ chạy, token đầu vào và đầu ra. Theo dõi cả lượt lỗi nếu nhà cung cấp tính phí. Phản hồi mô phỏng được ghi riêng để người khác có thể chạy lại.

| Mốc | Điều kiện | Xử lý |
| --- | --- | --- |
| Bình thường | Dưới 50 lượt và chưa dùng 70% trần API | Ưu tiên ca cần xác minh tích hợp thật |
| Gần trần | Từ 50 lượt hoặc đã dùng 70% trần API | Dùng mẫu phản hồi cho ca lặp và rà số lượt cần cho nghiệm thu |
| Chạm trần | 70 lượt hoặc 100.000 VNĐ API cơ sở | Rà nhu cầu trước khi gọi thêm. Chỉ dùng dự phòng khi nhóm thống nhất và ghi lý do |

Với giả định mỗi lượt có 1.000 token đầu vào và 1.000 token đầu ra, 70 lượt tương ứng khoảng 70.000 token mỗi loại. Khi hai loại có đơn giá khác nhau, tính chi phí theo từng loại. Lấy giá từ dịch vụ sau khi chọn, đối chiếu với trần nhóm thống nhất trước khi mua.

## So sánh phương án demo

| Phương án | Điều kiện | Tiền mặt dự kiến | Mục đích |
| --- | --- | ---: | --- |
| Cục bộ, dùng phản hồi mô phỏng | Có dữ liệu mẫu và đã thử trên máy của nhóm | 0 VNĐ tiền API | Kiểm quy tắc xếp lịch và tái hiện lỗi |
| Cục bộ, kết nối dịch vụ LLM | Có mạng và quyền dùng API, đã thử cấu hình | Tối đa 115.000 VNĐ gồm dự phòng | Xác minh phần gọi AI thật và chạy demo |

### Rà hạ tầng và ghi chi phí sau khi chạy

- Chạy NT-01 và NT-05 trên máy chính. Mở lại trên máy dự phòng bằng phản hồi mô phỏng để kiểm việc chuyển máy.
- Xác nhận tệp đầu vào dùng lịch và mã nhiệm vụ giả lập. Không cần đưa thông tin cá nhân thật vào dữ liệu demo.
- Ghi số lượt, token và phần tiền thực tế theo chứng từ hoặc bảng sử dụng của nhà cung cấp. Khoản chưa phát sinh giữ ở cột dự kiến.
- Nếu dùng giờ dự phòng, ghi người làm, số giờ và đơn giá quy đổi tương ứng. Tiền quy đổi nhân công và chi tiền mặt được theo dõi riêng.

## Kết luận khả thi theo năm câu hỏi nghiệm thu

1. **Nguồn và quyền sử dụng dữ liệu.** Nhóm tự tạo dữ liệu từ [đặc tả NT-01 đến NT-05](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md). Không tải bộ dữ liệu bên ngoài. Nếu bổ sung dữ liệu chưa rõ quyền sử dụng, dừng ca liên quan cho đến khi có nguồn hợp lệ.
2. **Khối lượng gắn nhãn.** Trong #9, 2 giờ cho 5 bộ tương đương trung bình 24 phút/bộ để tạo đầu vào, gắn mã và ghi kết quả mong đợi. Đây là nhãn ca kiểm thử, không phải nhãn huấn luyện. Bốn giờ chạy thử bao gồm cả hai biến thể của NT-04 và NT-05. Giữ riêng 5 giờ sửa lỗi và chạy lại trong M.
3. **Cấu hình.** #6–#10 dùng trình duyệt và dịch vụ từ xa. Chưa có số đo RAM thực tế. Hiếu cần chạy NT-01 và NT-05 trên hai máy, ghi cấu hình, lỗi và khả năng mở lại lịch. Chỉ xác nhận máy sẵn sàng sau khi chạy thành công.
4. **API và hosting.** Hosting cục bộ có chi phí tăng thêm 0 VNĐ. Với 70.000 token mỗi chiều và giá A, B tính bằng VNĐ trên một triệu token đầu vào và đầu ra, chi phí dự kiến là 0,07 × (A + B) cộng các phí khác. So với 100.000 VNĐ trước khi gọi. Nếu chưa chọn dịch vụ hoặc chưa có giá, khả năng chạy thật vẫn chưa được xác nhận.
5. **Khi hết hạn mức.** Tiên chuẩn bị mẫu hợp lệ, mẫu thời lượng âm và tình huống hết thời gian chờ theo NT-04. Vy kiểm tra khả năng giữ dữ liệu và nhập tay. Thiếu quyền API thì hoãn kiểm tra kết nối thật của #7, ghi rõ phần chưa nghiệm thu trong #9 và #10. Phản hồi mô phỏng chỉ chứng minh cách ứng dụng xử lý đầu vào.

**Kết luận.** Phương án cục bộ phù hợp để chuẩn bị và kiểm thử quy tắc với dữ liệu giả lập. Quyết định demo tích hợp thật còn phụ thuộc vào kết quả thử máy, quyền API, đơn giá và quỹ giờ trước hạn trong [bảng cân bằng](./03_danh_gia_va_can_bang_nguon_luc.md).
