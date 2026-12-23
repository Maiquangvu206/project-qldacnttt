# Phân tích 4 nhóm RBS — Cơ cấu phân rã nguồn lực

**Nhóm:** nhom08-66httt2  
**Sản phẩm:** Web app hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI  
**Nguồn phân tích:** slide *"Cơ Cấu Phân Rã Nguồn Lực (RBS — 4 Nhóm Bắt Buộc)"*, TASK03 — Ước lượng & Đảm bảo nguồn lực  
**Ngày lập:** 19/12/2026  
**Tài liệu liên quan:** [Cơ cấu và năng lực nguồn lực](./01_co_cau_va_nang_luc_nguon_luc.md), [Bảng ước lượng PERT](./02_bang_uoc_luong_pert_wbs.md), [Đánh giá và cân bằng nguồn lực](./03_danh_gia_va_can_bang_nguon_luc.md), [Dự toán chi phí và hạ tầng](./05_du_toan_chi_phi_va_ha_tang.md)

> **Mục đích.** Tài liệu này tách riêng để phân tích bốn nhóm nguồn lực bắt buộc theo RBS: nội dung slide yêu cầu gì, dự án hiện có gì, còn thiếu hoặc chưa kiểm chứng gì, và cần làm gì để bốn nhóm đủ điều kiện nghiệm thu. Mọi con số lấy lại từ các tệp hiện có, không đưa thêm số liệu mới chưa được nhóm xác nhận.

**Quy ước trạng thái dùng trong tài liệu:**

| Ký hiệu | Nghĩa |
| --- | --- |
| **Đã chốt** | Có xác nhận của nhóm hoặc có văn bản/đầu ra trong hồ sơ. |
| **Dự kiến** | Có trong kế hoạch nhưng chưa có bằng chứng thực tế. |
| **Cần xác minh** | Đang là giả định, phải có kết quả chạy hoặc xác nhận mới được tính là đạt. |

---

## 1. Nhân lực (Human Resources)

### 1.1. Yêu cầu của slide

- Vai trò (PM, BA, Dev, QA) và kỹ năng (thang 1–4; sinh viên chỉ chấm tối đa mức 4, không dùng mức 5 chuyên gia).
- Quỹ giờ rảnh/tuần đã trừ lịch học, thi.
- Hệ số tập trung (Focus Factor) 0,70–0,80.

### 1.2. Hiện trạng của dự án

| Hạng mục | Nội dung | Trạng thái |
| --- | --- | --- |
| Vai trò | Quang – PM; Huyền – BA; Tiên – AI/backend; Hiếu – Frontend/QA; Vy – Dev/QA | Đã chốt |
| Kỹ năng | Ma trận 6 nhóm kỹ năng, thang 1–4, theo vai trò (mức 4 là trần) | Dự kiến, chờ từng thành viên tự xác nhận |
| Giờ rảnh | Tổng 37 giờ/tuần cho 5 người (6 + 6 + 10 + 7 + 8) | Đã chốt ngày 17/12/2026 cho lịch T1–T8 |
| Focus Factor | 0,75 cho cả nhóm | Đã chốt |
| Quỹ hữu ích | 27,75 giờ/tuần; 111 giờ cho 4 tuần gốc; 222 giờ cho 8 tuần T1–T8 | Đã tính toán, khớp hồ sơ |
| Điểm nghẽn kỹ năng | #7 tích hợp LLM: Vy dự kiến 2/4, cần cặp với Tiên; #8 xếp lịch: Vy 3/4 | Dự kiến, cần thực nghiệm |
| Ghép cặp | 3 giờ ghép cặp, tương ứng 6 giờ công (2 giờ ở T2 cho #7, 1 giờ ở T4 cho #8) | Đã đưa vào kế hoạch |

### 1.3. Phân tích

**Điểm đạt.** Nhóm đã gọi đúng ba thành phần của nhóm nhân lực theo slide: vai trò, kỹ năng và quỹ giờ. Focus Factor 0,75 nằm trong khung 0,70–0,80 mà slide đặt ra. Cách quy đổi có công thức rõ ràng: *giờ rảnh × Focus Factor × số tuần*, không cộng dồn quỹ cũ với quỹ mới. Việc nhận diện #7 là điểm phụ thuộc đơn (SPOF) và đặt cặp hỗ trợ Tiên–Vy cho thấy nhóm không chỉ ghi tên vai trò mà có tính đến năng lực thay thế.

**Khoảng trống chính.**

1. **Điểm kỹ năng còn là giả định.** Cả ma trận chưa có thành viên nào tự xác nhận. Nếu điểm bị đánh cao hơn thực tế, các gói #6–#8 có thể tăng giờ hoặc phải nhờ người khác.
2. **Tải theo tuần chưa được xác nhận lại sau ngày 17/12.** Quỹ 222 giờ là quỹ 8 tuần T1–T8, nhưng ngày 17/12 nhóm vẫn giữ mốc gốc 27/12. Hai phương án này không thay thế nhau: giữ 27/12 thì cả 5 người đều vượt tải, thiếu tối thiểu 114,50 giờ chưa gồm dự phòng.
3. **Hiệu lực thay thế chưa được chứng minh.** Vy mới có kế hoạch cặp với Tiên ở T2/T4; chưa có kết quả tự chạy lại luồng #7. Vì vậy #7 vẫn là điểm phụ thuộc duy nhất.
4. **Rủi ro lịch cá nhân.** Thi, việc cá nhân hoặc nghỉ Tết thay đổi sẽ trừ trực tiếp quỹ hữu ích đúng tuần đó (ví dụ Tiên mất 2 giờ rảnh ở T3 thì còn 6 giờ hữu ích, vừa đủ phần giao 6 giờ, không còn thời gian phát sinh).

**Hành động đề xuất.**

- Từng thành viên tự rà điểm kỹ năng trước khi chốt ma trận; mức 3 cần minh chứng làm được việc cơ bản độc lập, mức 4 cần xử lý được vấn đề phức tạp và kèm được bạn. Chỉ dùng thang 1–4, không đặt mức 5.
- Chốt kết quả thử thay thế #7 trước khi kết thúc T2, có lưu lệnh chạy, mã commit, kết quả Vitest và bằng chứng dữ liệu đầu vào không mất; không đưa khóa API vào minh chứng.
- Rà quỹ giờ đầu mỗi tuần và tính lại tải khi có người vắng hoặc lịch thi đổi; Quang chịu trách nhiệm đề xuất chuyển việc hoặc dời mốc khi thiếu quỹ.

### 1.4. Tối ưu phân công theo thang điểm 1–4

**Nguyên tắc chung.** Vì là sinh viên, ma trận chỉ dùng mức 1–4: mức 4 là trần năng lực (thành thạo, xử lý vấn đề phức tạp và kèm được bạn), không kỳ vọng mức 5 chuyên gia. Việc chính giao cho người có mức 4 ở đúng nhóm kỹ năng; người mức 3 đủ làm việc cơ bản độc lập và hỗ trợ; người mức 1–2 chỉ làm phần đơn giản dưới kèm cặp, không đứng độc lập ở việc phức tạp.

| Nhóm kỹ năng | Người mức 4 (chính) | Hỗ trợ mức 3 | Lưu ý phân công tối ưu |
| --- | --- | --- | --- |
| Lập kế hoạch, phối hợp | Quang (4) | Huyền, Tiên, Vy (3) | Quang chịu trách nhiệm lịch, tải và rủi ro; Hiếu (2) chỉ hỗ trợ |
| Phân tích yêu cầu, tài liệu | Huyền (4), Quang (4) | Tiên, Hiếu, Vy (3) | Huyền là đầu mối BA; Quang kiểm tra tính nhất quán với kế hoạch |
| Frontend, kiểm tra đầu vào | Hiếu (4) | Tiên, Vy (3) | Hiếu là đầu mối giao diện; Quang/Huyền (2) không tự làm phần frontend chính |
| Backend và tích hợp LLM | Tiên (4) | Vy, Quang, Hiếu (2) | #7 là SPOF: Tiên kèm Vy; Huyền (1) không giao backend độc lập |
| Xếp lịch và xử lý dữ liệu | Tiên (4) | Hiếu, Vy (3) | Ưu tiên Tiên vì có 7,50 giờ hữu ích/tuần; Vy nhận phần lưu trữ/xếp lịch đã có mức 3 |
| Kiểm thử và ghi minh chứng | Vy (4), Hiếu (4) | Quang, Huyền, Tiên (3) | Vy–Hiếu chéo kiểm thử và lưu minh chứng; không dồn hết kiểm thử cho một người |

**Quy tắc tối ưu nguồn lực.**

1. **Khớp việc với mức 4:** ưu tiên người mức 4 cho việc chính của gói; người mức 3 nhận phần thường quy và hỗ trợ, giảm thời gian chờ hướng dẫn.
2. **Ghép cặp thay vì giao liều:** mỗi việc có yếu tố phức tạp giao cho người mức 4 kèm người mức 1–2; dùng 3 giờ ghép cặp = 6 giờ công (#7 Tiên–Vy 2 giờ ở T2; #8 Tiên–Vy 1 giờ ở T4), ưu tiên #7 vì Vy chỉ dự kiến 2/4 ở backend/LLM.
3. **Cân theo quỹ giờ hữu ích:** phân bổ việc nặng trước cho Tiên (7,50 giờ/tuần), Vy (6,00), Hiếu (5,25), rồi Quang và Huyền (4,50 mỗi người), nhưng chỉ trong nhóm kỹ năng người đó đạt mức 3–4. Không lấp kín 222 giờ; giữ 52 giờ dự phòng cho rủi ro và ghép cặp.
4. **Không vượt trần 4:** mức 4 là thành thạo và kèm được bạn, không phải chuyên gia; với việc ngoài mức 4 của nhóm, giảm phạm vi, dùng phản hồi mô phỏng hoặc báo Quang điều chỉnh lịch thay vì giả định có người mức 5.
5. **Chốt bằng minh chứng:** mức 3 gắn với minh chứng làm việc cơ bản độc lập; mức 4 gắn với minh chứng xử lý vấn đề phức tạp và kèm được bạn. Điểm chưa có minh chứng giữ trạng thái dự kiến, không dùng để chốt phân công cuối cùng.
---

## 2. Hạ tầng và Thiết bị

### 2.1. Yêu cầu của slide

- Máy cá nhân (CPU, RAM, GPU/VRAM).
- Cloud thử nghiệm (Colab, Kaggle, VPS).
- Hệ quản trị cơ sở dữ liệu và lưu trữ.

### 2.2. Hiện trạng của dự án

| Hạng mục | Nội dung | Trạng thái |
| --- | --- | --- |
| Máy cá nhân | 5 máy của thành viên; 1 máy demo chính, 1 máy dự phòng | Dự kiến, chưa kiểm cấu hình |
| Cấu hình tối thiểu | CPU 2 nhân, RAM 8 GB, trình duyệt và mạng ổn định | Giả định lập kế hoạch |
| GPU/VRAM | 0 giờ GPU, không huấn luyện/chạy mô hình cục bộ | Đã chốt theo phạm vi |
| Cloud | 0 tháng thuê VPS; không dùng Colab/Kaggle cho demo | Đã chốt theo phạm vi |
| Cơ sở dữ liệu | SQLite cục bộ, truy cập qua Express | Dự kiến |
| Lưu trữ dữ liệu | Dưới 50 MB cho bộ ca thử, phản hồi mô phỏng và minh chứng văn bản; ảnh/video đo riêng | Dự kiến |

### 2.3. Phân tích

**Điểm đạt.** Phương án hạ tầng được chọn là chạy cục bộ, không phụ thuộc VPS hay GPU. Điều này khớp với phạm vi TASK01 (không triển khai toàn trường, không huấn luyện mô hình riêng). Việc có máy dự phòng và dùng SQLite gọn nhẹ giúp bản demo ít phụ thuộc hơn. Dung lượng dữ liệu được ước lượng theo MB, đúng yêu cầu về dung lượng.

**Khoảng trống chính.**

1. **Chưa có số đo cấu hình thực tế.** CPU 2 nhân và RAM 8 GB chỉ là mức kiểm tra ban đầu. Chưa có kết quả chạy NT-01/NT-05 trên máy chính và máy dự phòng, nên chưa thể khẳng định đủ RAM khi chạy React + Express + SQLite cùng lúc.
2. **Phụ thuộc máy cá nhân.** Nếu máy demo lỗi hoặc cấu hình yếu, không có máy chủ thuê sẵn để thay thế; phương án dự phòng là máy thứ hai của thành viên.
3. **Phụ thuộc mạng cho phần AI.** Máy chủ Express gọi OpenAI API từ xa; mất mạng hoặc API không phản hồi thì phải chuyển sang phản hồi mô phỏng, không chứng minh được kết nối thật.
4. **SQLite chưa có kịch bản kiểm dữ liệu.** Cần thử đọc lại sau khi khởi động lại máy chủ, tránh mất trạng thái phiên học.
5. **Cloud miễn phí chưa nằm trong kế hoạch.** Colab/Kaggle hoặc VPS dùng thử có thể hữu ích khi cần chia sẻ bản trình diễn, nhưng hiện không được dự trù giờ hay chi phí.

**Hành động đề xuất.**

- Hiếu chạy NT-01 và NT-05 trên cả hai máy, ghi lại CPU, RAM, hệ điều hành, trình duyệt, lỗi phát sinh và khả năng mở lại lịch; chỉ xác nhận máy sẵn sàng sau khi chạy thành công.
- Tiên kiểm tra việc đọc lại dữ liệu SQLite sau khi khởi động lại dịch vụ.
- Ghi rõ trong tài liệu nghiệm thu rằng bản demo chạy cục bộ, không cam kết truy cập công khai. Nếu sau này cần hosting, phải thống nhất lại phạm vi và chi phí trước khi đưa vào kế hoạch.
- Nếu dùng Colab/Kaggle bản miễn phí để thử phụ trợ, áp dụng quy định tài nguyên miễn phí ở mục 5.

---

## 3. Phần mềm, API và Dữ liệu

### 3.1. Yêu cầu của slide

- IDE, GitHub, thư viện, framework.
- API (hạn mức request/token, tốc độ gọi).
- Dataset (dung lượng, giấy phép hợp pháp).

### 3.2. Hiện trạng của dự án

| Hạng mục | Nội dung | Trạng thái |
| --- | --- | --- |
| Công cụ | 5 tài khoản GitHub, IDE và trình duyệt sẵn có | Dự kiến |
| Framework giao diện | React, TypeScript, Vite | Dự kiến |
| Dịch vụ | Node.js, Express; SQLite cục bộ | Dự kiến |
| AI | OpenAI API, mô hình `gpt-5-mini` | Dự kiến, chưa kiểm quyền gọi thật |
| Hạn mức API | 70 lượt (45 phát triển + 25 kiểm thử), 2.000 token/lượt, tổng 140.000 token | Dự kiến |
| Kiểm thử | Vitest, Playwright; phản hồi mô phỏng cho ca lỗi | Dự kiến |
| Dữ liệu | 5 bộ ca giả lập NT-01 đến NT-05 do nhóm tự tạo, dưới 50 MB | Đã chốt nguồn; cần hoàn thiện tệp |
| Bảo mật khóa | Khóa API trong biến môi trường phía máy chủ, không đưa vào mã React hoặc Git | Đã chốt nguyên tắc |

### 3.3. Phân tích

**Điểm đạt.** Nhóm đã xác định được bộ công nghệ tối thiểu, gọn và phù hợp với bản demo cục bộ. Dữ liệu được tự sinh, không dùng dữ liệu hồ sơ thật của sinh viên, tránh rủi ro quyền riêng tư và giấy phép. Hạn mức API được chia theo mục đích sử dụng (phát triển/kiểm thử), có phản hồi mô phỏng để tái hiện lỗi và không phụ thuộc API thật.

**Khoảng trống chính.**

1. **Quyền gọi API và đơn giá chưa được xác minh khi chạy thật.** Nhóm chưa có kết quả gọi thật `gpt-5-mini`; bảng giá và tỷ giá 26.000 VNĐ/USD là giả định ngày 16/12/2026, chưa gồm thuế và phí thanh toán. Phải kiểm tra quyền truy cập mô hình, hạn mức tài khoản và giá hiện hành trước khi gọi.
2. **Giới hạn tốc độ gọi (rate limit) chưa được kiểm chứng.** Kế hoạch chỉ tính số lượt và token, chưa có ngưỡng requests/phút hay cách xử lý lỗi hết thời gian chờ ở phía gọi API. Cần có cơ chế thử lại có giới hạn, timeout và ghi nhận lỗi.
3. **Bộ dữ liệu NT-01 đến NT-05 mới ở mức đặc tả.** Chưa có đủ tệp đầu vào và phản hồi mong đợi để người khác chạy lại. Dung lượng dưới 50 MB là dự trù, chưa đo thực tế.
4. **Giấy phép công cụ và thư viện chưa được rà soát.** Cần dùng bản có quyền sử dụng phù hợp; nếu một thư viện hoặc tính năng IDE đòi trả phí thì phải đổi công cụ hoặc xin phê duyệt trước.
5. **Rủi ro lộ khóa.** Khóa API chỉ được đặt ở biến môi trường phía máy chủ. Cần kiểm tra không có khóa trong commit, ảnh chụp màn hình minh chứng hoặc tệp cấu hình được đẩy lên nhánh.

**Hành động đề xuất.**

- Tiên xác minh quyền gọi OpenAI API bằng một lượt thật trong hạn mức #7, ghi lại mã lỗi (nếu có), độ trễ và token sử dụng.
- Chuẩn hóa 5 bộ ca NT-01 đến NT-05: đầu vào, kết quả mong đợi, cách chạy lại; ghi rõ ca nào gọi API thật, ca nào dùng phản hồi mô phỏng.
- Ghi nhật ký sử dụng API theo mã issue, ngày, mục đích, chế độ chạy, token đầu vào và đầu ra; theo dõi cả lượt lỗi nếu nhà cung cấp tính phí.
- Rà soát giấy phép các thư viện chính (React, Vite, Express, Vitest, Playwright) và điều kiện sử dụng GitHub/IDE trước khi chốt tài liệu.

---

## 4. Ngân sách và Dự phòng

### 4.1. Yêu cầu của slide

- Chi phí Cloud, API, dữ liệu, hosting.
- Quy đổi nhất quán sang đơn vị VNĐ.
- Khoản dự phòng ngân sách (Contingency).

### 4.2. Hiện trạng của dự án

| Khoản | Giá trị | Ghi chú |
| --- | ---: | --- |
| Chi phí API dự kiến (70 lượt) | 4.095 VNĐ | Tương đương 0,1575 USD; 1.000 token vào + 1.000 token ra mỗi lượt |
| Trần API cơ sở (giả định) | 100.000 VNĐ | Chưa phải giá nhà cung cấp; nhóm cần xác nhận |
| Dự phòng tiền mặt 15% | 15.000 VNĐ | Trên trần cơ sở |
| Trần tiền mặt dự kiến | 115.000 VNĐ | Gồm dự phòng |
| Nhân công cơ sở (189 giờ) | 14.265.000 VNĐ | Đơn giá quy đổi phục vụ bài tập |
| Dự phòng nhân công 15% (28,35 giờ) | 2.139.750 VNĐ | Tách riêng khỏi tiền mặt |
| Tổng nhân công có dự phòng | 16.404.750 VNĐ | 217,35 giờ quy đổi |
| Tổng quy đổi tối đa | 16.519.750 VNĐ | Nhân công có dự phòng + trần tiền mặt; hai phần không cộng dồn |
| Ngưỡng cảnh báo API | Từ 50 lượt hoặc đã dùng 70% trần | Ưu tiên ca cần xác minh thật; còn lại dùng mẫu |
| Ngưỡng chạm trần | 70 lượt hoặc 100.000 VNĐ API cơ sở | Rà nhu cầu trước khi gọi thêm; chỉ dùng dự phòng khi nhóm thống nhất và ghi lý do |

### 4.3. Phân tích

**Điểm đạt.** Nhóm đã tách rõ hai loại ngân sách: tiền mặt thực chi và giờ công quy đổi. Cách tách này tránh nhầm lẫn giữa chi phí phải trả và giá trị nhân công phục vụ bài tập. Mọi khoản đều quy về VNĐ, có tỷ giá và công thức tính. Dự phòng 15% được tính cho cả hai loại và không cộng trùng. Các khoản hosting, GPU, tên miền, dữ liệu đều ghi 0 VNĐ nhưng vẫn có dòng theo dõi và điều kiện thay thế.

**Khoảng trống chính.**

1. **Trần API 100.000 VNĐ là mức giả định.** Nhóm cần xác nhận khả năng chi trả và giá hiện hành trước khi mua tín dụng. Chưa rõ phương thức thanh toán và có phát sinh phí chuyển đổi ngoại tệ hay không.
2. **Độ nhạy của chi phí API.** Nếu token đầu ra tăng lên 2.000 token/lượt (đầu vào giữ 1.000), chi phí 70 lượt là 7.735 VNĐ, vẫn dưới trần cơ sở nhưng gấp gần 1,9 lần dự toán ban đầu. Cần theo dõi token suy luận và tránh cộng trùng.
3. **Rủi ro vượt 70 lượt.** Kế hoạch chưa có cơ chế tự động chặn khi chạm trần; nếu thử lặp nhiều hơn, phải rà giá và phê duyệt riêng trước khi chi thêm.
4. **Chi phí nhân công chưa phải chi thực tế.** Các đơn giá 60.000–90.000 VNĐ/giờ là quy đổi phục vụ bài tập; không dùng để tính khoản phải trả hay đối chiếu chứng từ.
5. **Chưa có mẫu ghi chi phí sau khi chạy.** Cần phân biệt khoản đã phát sinh và khoản còn ở cột dự kiến; nếu dùng giờ dự phòng phải ghi người làm, số giờ và đơn giá quy đổi tương ứng.

**Hành động đề xuất.**

- Trước khi gọi thật, Tiên/Huyền xác nhận hạn mức tài khoản, quyền truy cập mô hình và đơn giá; ghi lại ngày kiểm tra.
- Duy trì bảng theo dõi lượt gọi và token theo mã issue; khi đạt 50 lượt hoặc 70% trần thì chuyển sang phản hồi mẫu cho các ca lặp.
- Ghi chi phí thực tế theo chứng từ hoặc bảng sử dụng của nhà cung cấp; phần chưa phát sinh giữ nguyên ở cột dự kiến.
- Nếu vượt 70 lượt hoặc cần dùng dự phòng, Quang tổng hợp lý do và xin ý kiến nhóm trước khi chi.

---

## 5. Quy định với tài nguyên miễn phí (giá 0 VNĐ)

Slide nhấn mạnh: tài nguyên giá 0 VNĐ (Colab/Kaggle/API Free) vẫn phải ghi rõ **giới hạn hạn mức** và **phương án thay thế nếu hết quota**. Đây là điều kiện áp dụng cho cả bốn nhóm, không chỉ nhóm ngân sách.

| Tài nguyên miễn phí | Giới hạn cần ghi nhận | Rủi ro khi hết quota | Phương án thay thế trong dự án |
| --- | --- | --- | --- |
| Colab/Kaggle (GPU miễn phí) | Giới hạn giờ phiên, thời gian chạy tối đa, có thể bị ngắt | Không dùng được để chạy nền hoặc demo ổn định | Phạm vi hiện tại không dùng GPU; nếu cần thử phụ trợ thì chạy trên máy cá nhân với dữ liệu mẫu |
| OpenAI API bản dùng thử/credit miễn phí | Hạn mức token/credit, tốc độ gọi, thời hạn credit | Hết credit hoặc bị giới hạn tốc độ giữa lúc kiểm thử | Dùng phản hồi mô phỏng đã lưu; chỉ gọi thật cho ca cần xác minh; xin phê duyệt mua tín dụng nếu cần |
| GitHub (tài khoản miễn phí) | Hạn mức kho riêng tư, Actions, số collaborator; phụ thuộc quyền truy cập Project | Không đẩy được commit hoặc không cập nhật được Project | Làm cục bộ, ghi thay đổi và đồng bộ lại khi có quyền; không để mất minh chứng |
| IDE và trình duyệt bản miễn phí | Tính năng trả phí, giới hạn thời gian dùng thử | Gián đoạn công việc giữa gói | Đổi công cụ miễn phí tương đương; chốt trước khi bàn giao |
| Hosting/tên miền miễn phí | Băng thông, thời gian ngủ, tên miền tạm | Bản demo không truy cập được khi trình bày | Chạy cục bộ trên máy nhóm và máy dự phòng |
| Dữ liệu mẫu công khai (nếu dùng) | Giấy phép, dung lượng, điều kiện ghi nguồn | Không được phép dùng hoặc sai giấy phép | Tự sinh dữ liệu NT-01 đến NT-05; không tải bộ dữ liệu bên ngoài khi chưa rõ quyền |

**Nguyên tắc ghi nhận:** mỗi tài nguyên 0 VNĐ phải có tối thiểu bốn thông tin trong hồ sơ: (1) tên tài nguyên, (2) giới hạn/hạn mức cụ thể, (3) dấu hiệu nhận biết sắp hết quota, (4) phương án thay thế và người quyết định chuyển phương án.

---

## 6. Liên kết giữa bốn nhóm

Bốn nhóm không độc lập; thiếu hụt ở một nhóm kéo theo các nhóm còn lại:

| Quan hệ | Biểu hiện trong dự án |
| --- | --- |
| Nhân lực → Phần mềm/API | Nếu Vy chưa đủ năng lực thay Tiên ở #7, số lượt gọi API thật có thể tăng hoặc phải kéo dài thời gian thử, ảnh hưởng hạn mức 70 lượt. |
| Nhân lực → Ngân sách | Thiếu giờ công dẫn đến dùng dự phòng 15% (28,35 giờ) hoặc phải dời mốc; không thể bù bằng tiền mặt. |
| Hạ tầng → Phần mềm/API | Máy không đủ RAM hoặc mạng chập chờn làm gián đoạn phần gọi API thật; phải chuyển sang phản hồi mô phỏng và ghi rõ phần chưa nghiệm thu. |
| Hạ tầng → Ngân sách | Chạy cục bộ giữ chi phí hosting/GPU ở 0 VNĐ, nhưng nếu phải thuê VPS khi máy hỏng thì phát sinh khoản ngoài dự toán. |
| API/Dữ liệu → Ngân sách | Vượt 70 lượt hoặc tăng token đầu ra làm tăng chi phí; vượt trần phải có phê duyệt trước. |
| Dữ liệu → Nhân lực | Bộ ca NT-01 đến NT-05 chưa hoàn thiện thì Vy và Hiếu không thể chạy kiểm thử, Huyền không thể kiểm dữ liệu, làm chậm #9–#10. |

---

## 7. Đối chiếu độ bao phủ theo slide

| Nhóm RBS | Hạng mục slide yêu cầu | Hồ sơ hiện có | Trạng thái |
| --- | --- | --- | --- |
| 1. Nhân lực | Vai trò PM, BA, Dev, QA | `danhsachnhom.md`, tệp 01 | Đã chốt |
| 1. Nhân lực | Kỹ năng 1–4 (sinh viên, tối đa mức 4) | Ma trận kỹ năng tệp 01 | Dự kiến, cần thành viên xác nhận |
| 1. Nhân lực | Quỹ giờ rảnh/tuần | Bảng quỹ giờ tệp 01, tệp 03 | Đã chốt cho lịch T1–T8 |
| 1. Nhân lực | Focus Factor 0,70–0,80 | 0,75 | Đã chốt |
| 2. Hạ tầng | Máy cá nhân (CPU, RAM, GPU/VRAM) | Tệp 01, 05 | Dự kiến, cần đo thực tế |
| 2. Hạ tầng | Cloud thử nghiệm (Colab, Kaggle, VPS) | Tệp 01, 05 | Đã nêu phương án 0 giờ/0 tháng |
| 2. Hạ tầng | DBMS và lưu trữ | SQLite, dưới 50 MB | Dự kiến |
| 3. Phần mềm/API/Dữ liệu | IDE, GitHub, thư viện, framework | Tệp 01, 05 | Dự kiến |
| 3. Phần mềm/API/Dữ liệu | Hạn mức request/token, tốc độ gọi | 70 lượt, 140.000 token | Chưa kiểm chứng thực tế |
| 3. Phần mềm/API/Dữ liệu | Dataset (dung lượng, giấy phép) | 5 bộ ca tự sinh | Đã chốt nguồn, cần hoàn thiện tệp |
| 4. Ngân sách | Chi phí Cloud, API, dữ liệu, hosting | Bảng dự toán tệp 05 | Đã lập, đơn giá cần xác nhận |
| 4. Ngân sách | Quy đổi thống nhất VNĐ | Tỷ giá giả định 26.000 VNĐ/USD | Đã lập, cần xác nhận khi mua |
| 4. Ngân sách | Dự phòng | 15% cho tiền mặt và nhân công | Đã lập |
| Chung | Tài nguyên miễn phí phải ghi hạn mức và phương án thay thế | Mục 5 tài liệu này | Cần bổ sung vào từng tệp liên quan khi áp dụng thực tế |

---

## 8. Kết luận và ưu tiên hành động

**Kết luận.** Bốn nhóm RBS đã được bao phủ về mặt hồ sơ: nhóm nhân lực có vai trò, ma trận kỹ năng, quỹ giờ và Focus Factor; nhóm hạ tầng có phương án 5 máy cá nhân, SQLite cục bộ, không GPU/VPS; nhóm phần mềm–API–dữ liệu có bộ công nghệ, hạn mức 70 lượt gọi API và 5 bộ ca giả lập; nhóm ngân sách có dự toán quy về VNĐ, trần tiền mặt 115.000 VNĐ và dự phòng 15%. Điểm yếu chung không phải thiếu hạng mục mà là **nhiều nội dung mới ở mức dự kiến**: điểm kỹ năng, cấu hình máy, quyền gọi API, đơn giá thực tế và kết quả thử thay thế #7 chưa được kiểm chứng.

**Ưu tiên xử lý trước mốc nghiệm thu:**

1. **Cao — Chốt năng lực và thay thế ở #7.** Từng thành viên xác nhận điểm kỹ năng; Tiên và Vy hoàn tất bài thử ghép cặp, có minh chứng Vy tự chạy lại được luồng tích hợp. Đây là điều kiện để giảm rủi ro nhân lực và tránh tăng lượt gọi API.
2. **Cao — Kiểm chứng máy demo và máy dự phòng.** Hiếu chạy NT-01, NT-05 trên cả hai máy, ghi cấu hình và lỗi; xác nhận SQLite giữ dữ liệu sau khi khởi động lại.
3. **Cao — Xác minh OpenAI API và đơn giá.** Gọi thật một lượt trong hạn mức, kiểm tra quyền, rate limit, token thực tế và giá hiện hành; chưa có kết quả thì không ghi đạt phần tích hợp thật.
4. **Trung bình — Hoàn thiện 5 bộ ca NT-01 đến NT-05.** Có đầu vào, kết quả mong đợi và cách chạy lại; ghi rõ ca nào dùng phản hồi mô phỏng.
5. **Trung bình — Bổ sung bảng theo dõi tài nguyên miễn phí.** Mỗi tài nguyên 0 VNĐ có hạn mức, ngưỡng cảnh báo và phương án thay thế theo mẫu ở mục 5.
6. **Thấp — Rà soát giấy phép và điều kiện sử dụng công cụ.** Chỉ giữ công cụ có quyền sử dụng phù hợp, tránh phát sinh chi phí ngoài dự toán.

**Điều kiện kết luận đạt:** chỉ xác nhận một hạng mục RBS là đã đủ khi có minh chứng thực tế tương ứng; các hạng mục chưa có kết quả giữ ở trạng thái **Dự kiến** hoặc **Cần xác minh** và ghi rõ trong báo cáo nghiệm thu.
