# Nội dung nói cho từng slide — Phân tích 4 nhóm RBS (Nhóm 08 — 66HTTT2)

Tổng thời lượng dự kiến: **khoảng 12 phút 40** (10 slide).
Ghi chú: lời thoại viết theo văn phong nói; khi trình bày có thể rút gọn các ý trong mục “Ý chính cần nhớ”. Bản PPTX chi tiết đã được chèn các đoạn này vào Speaker Notes.

---

## Slide 1 — Mở đầu (khoảng 45 giây)

**Thời lượng gợi ý:** 0:45

### Lời thoại

Kính chào thầy/cô và các bạn. Nhóm 08 — lớp 66HTTT2 trình bày Task 03: Ước lượng và đảm bảo nguồn lực cho web app hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI. Trọng tâm của phần trình bày là phân tích 4 nhóm nguồn lực theo cơ cấu phân rã nguồn lực RBS: Nhân lực; Hạ tầng và Thiết bị; Phần mềm, API và Dữ liệu; Ngân sách và Dự phòng. Thông điệp xuyên suốt là: nhóm đã bao phủ đủ 4 nhóm hạng mục theo RBS, nhưng nhiều nội dung vẫn ở mức dự kiến, chưa có minh chứng thực tế. Vì vậy, khi đọc slide, xin lưu ý cách đọc trạng thái: màu xanh là “Đã chốt” — đã có xác nhận hoặc văn bản trong hồ sơ; màu cam là “Dự kiến” — có trong kế hoạch nhưng chưa có bằng chứng; và màu đỏ là “Cần xác minh” — còn là giả định, phải có kết quả chạy. Nguyên tắc của nhóm là mỗi hạng mục chỉ được xác nhận đạt khi có minh chứng thực tế tương ứng.

### Ý chính cần nhớ (bullet)

- Chào thầy/cô và các bạn; giới thiệu nhóm 08 — 66HTTT2, Task 03.
- Nêu sản phẩm: web app lập kế hoạch học tập cá nhân hóa bằng AI.
- Giới thiệu 4 nhóm RBS: Nhân lực; Hạ tầng & Thiết bị; Phần mềm, API & Dữ liệu; Ngân sách & Dự phòng.
- Nhấn thông điệp: đủ 4 nhóm hạng mục nhưng nhiều nội dung còn ở mức dự kiến, cần kiểm chứng thực tế.
- Giải thích 3 trạng thái: Đã chốt / Dự kiến / Cần xác minh và nguyên tắc có minh chứng mới xác nhận đạt.

**Câu chuyển:** Sau đây, xin mời theo dõi bức tranh tổng thể của cả 4 nhóm trên slide tiếp theo.

---

## Slide 2 — Tóm tắt điều hành: 4 nhóm RBS nhìn nhanh (khoảng 1 phút)

**Thời lượng gợi ý:** 1:00

### Lời thoại

Đây là bức tranh tổng thể của 4 nhóm nguồn lực. Hàng trên cùng là 4 chỉ số chính: thứ nhất, nhóm đã bao phủ 4 trên 4 nhóm hạng mục theo RBS bắt buộc; thứ hai, quỹ hữu ích của 5 người cho lịch T1–T8 là 222 giờ; thứ ba, hạn mức dự kiến cho API là 70 lượt gọi, tương đương 140.000 token; và thứ tư, tổng chi phí quy đổi tối đa của toàn dự án khoảng 16,5 triệu đồng. Bốn thẻ bên dưới lần lượt tóm tắt từng nhóm theo cấu trúc “Đã có — Cần xác minh — Ưu tiên”. Với Nhân lực, nhóm đã có 5 vai trò, khung kỹ năng thang 1–4 và quỹ giờ 27,75 giờ mỗi tuần; nhưng điểm kỹ năng chưa được xác nhận và Vy chưa chứng minh tự chạy lại được gói #7. Với Hạ tầng, nhóm có 5 máy cá nhân, SQLite cục bộ, không dùng GPU và không thuê VPS; nhưng chưa đo cấu hình thực tế và chưa chạy thử trên cả hai máy. Với Phần mềm, API và Dữ liệu, nhóm đã chọn công nghệ và 5 bộ ca tự sinh; nhưng chưa gọi API thật, chưa xác minh hạn mức, đơn giá và chưa rà giấy phép. Với Ngân sách, nhóm đã có bảng dự toán, trần tiền mặt 115.000 đồng và dự phòng 15%; nhưng trần 100.000 đồng và tỷ giá 26.000 đồng/USD vẫn là giả định, chưa có cơ chế chặn tự động khi chạm 70 lượt. Điểm yếu chung không nằm ở việc thiếu hạng mục, mà nằm ở mức độ kiểm chứng.

### Ý chính cần nhớ (bullet)

- 4 KPI: 4/4 nhóm; 5 người · 222 giờ cho T1–T8; 70 lượt · 140k token; ≈16,5 triệu VNĐ.
- Nhân lực: 5 vai trò, 6 nhóm kỹ năng thang 1–4, 27,75 giờ hữu ích/tuần — cần chốt kỹ năng và bài thử #7.
- Hạ tầng: 5 máy, SQLite cục bộ, 0 GPU, 0 VPS — cần đo cấu hình và chạy NT-01/NT-05 trên 2 máy.
- Phần mềm/API/Dữ liệu: 70 lượt, 140k token, 5 bộ ca — cần gọi thật 1 lượt, chuẩn hóa ca, rà giấy phép.
- Ngân sách: 4.095 VNĐ API, trần tiền mặt 115.000 VNĐ, dự phòng 15% — cần xác nhận đơn giá và ngưỡng cảnh báo.
- Chốt ý: đủ hạng mục theo RBS, điểm yếu là mức độ kiểm chứng — hạng mục chưa kiểm chứng giữ trạng thái “Cần xác minh”.

**Câu chuyển:** Bây giờ, xin đi vào chi tiết từng nhóm, bắt đầu với Nhân lực.

---

## Slide 3 — 1. Nhân lực (Human Resources) (khoảng 1 phút 30 giây)

**Thời lượng gợi ý:** 1:30

### Lời thoại

Nhóm có 5 thành viên với 5 vai trò: Quang phụ trách phối hợp, lịch và rủi ro; Huyền phụ trách phân tích yêu cầu và dữ liệu; Tiên phụ trách AI và backend, tích hợp API; Hiếu phụ trách frontend và kiểm thử; Vy phụ trách lưu trữ, xếp lịch và nghiệm thu. Tổng quỹ giờ rảnh là 37 giờ mỗi tuần cho cả 5 người. Nhân với Focus Factor 0,75, trong khung 0,70–0,80, nhóm có 27,75 giờ hữu ích mỗi tuần; tương ứng 111 giờ cho 4 tuần gốc và 222 giờ cho lịch đề xuất T1–T8, từ 21/12/2026 đến 14/02/2027. Phân bổ mỗi tuần lần lượt là Quang 4,5; Huyền 4,5; Tiên 7,5; Hiếu 5,25; Vy 6 giờ, đã trừ lịch học, lịch thi và nghỉ Tết. Về kỹ năng, vì là sinh viên nên nhóm chỉ dùng thang 1–4, mức 4 là trần: 1 chưa biết hoặc cần kèm nhiều; 2 hiểu cơ bản, chưa tự làm trọn vẹn; 3 làm được việc cơ bản độc lập; 4 thành thạo, xử lý vấn đề phức tạp và kèm được bạn. Đây mới là điểm dự kiến, chờ từng thành viên xác nhận. Trên cơ sở đó, nhóm tối ưu phân công theo nguyên tắc chọn người mức 4 cho việc chính: Quang phụ trách lập kế hoạch, Huyền phân tích yêu cầu, Hiếu frontend, Tiên backend/LLM và xếp lịch dữ liệu, Vy và Hiếu kiểm thử; người mức 3 nhận phần thường quy và hỗ trợ; người mức 1–2 không đứng độc lập ở việc phức tạp. Nhóm cũng bố trí 3 giờ ghép cặp, tương đương 6 giờ công: 2 giờ cho Tiên–Vy ở T2 với gói #7 và 1 giờ ở T4 với gói #8, để người mức 4 kèm người mức thấp hơn. Điểm nghẽn lớn nhất là gói #7 tích hợp LLM: Vy dự kiến 2/4 trong khi Tiên 4/4, tạo thành điểm phụ thuộc đơn. Điều kiện để chốt phương án thay thế là Vy phải tự khởi chạy dịch vụ, thử được JSON hợp lệ, thời lượng âm, hết thời gian chờ và lưu kết quả Vitest. Khoảng trống chính gồm: điểm kỹ năng chưa xác nhận; nếu giữ mốc gốc 27/12 thì cả 5 người vượt tải, thiếu tối thiểu 114,5 giờ chưa gồm dự phòng; Vy chưa chứng minh tự chạy lại #7; và lịch thi hoặc nghỉ Tết thay đổi sẽ làm giảm trực tiếp quỹ giờ của tuần đó. Hành động ưu tiên là rà và xác nhận điểm kỹ năng theo thang 1–4, với mức 3 cần minh chứng làm việc cơ bản độc lập và mức 4 cần xử lý vấn đề phức tạp cùng khả năng kèm bạn; hoàn tất bài thử thay thế #7 trước cuối T2; rà quỹ giờ đầu tuần; và nếu Vy chưa đạt thì giữ Tiên làm đầu mối #7, dùng phản hồi mô phỏng cho phần độc lập và báo Quang rà lịch trước T3.

### Ý chính cần nhớ (bullet)

- 5 vai trò: Quang–PM, Huyền–BA, Tiên–AI/backend, Hiếu–Frontend/QA, Vy–Dev/QA.
- 37 giờ rảnh/tuần × 0,75 = 27,75 giờ hữu ích/tuần; 111 giờ cho 4 tuần gốc, 222 giờ cho T1–T8 (21/12/2026–14/02/2027).
- Phân bổ/tuần: Quang 4,50 · Huyền 4,50 · Tiên 7,50 · Hiếu 5,25 · Vy 6,00 giờ hữu ích.
- Ma trận 6 nhóm kỹ năng thang 1–4 (mức 4 là trần cho sinh viên) hiện là điểm dự kiến, chờ xác nhận.
- Phân công tối ưu: chọn mức 4 cho việc chính (Quang PM, Huyền BA, Hiếu frontend, Tiên backend/LLM & xếp lịch, Vy–Hiếu kiểm thử); mức 1–2 chỉ làm dưới kèm cặp.
- Ghép cặp 3 giờ = 6 giờ công: #7 Tiên–Vy 2 giờ ở T2; #8 Tiên–Vy 1 giờ ở T4.
- Điểm nghẽn #7: Vy dự kiến 2/4, Tiên 4/4 → SPOF; điều kiện thay thế: tự khởi chạy dịch vụ, thử JSON hợp lệ, thời lượng âm, timeout, lưu kết quả Vitest.
- Khoảng trống: kỹ năng chưa xác nhận; mốc gốc 27/12 vượt tải, thiếu tối thiểu 114,5 giờ; Vy chưa chứng minh thay thế được; lịch thi/nghỉ Tết làm giảm quỹ giờ.
- Hành động: xác nhận kỹ năng thang 1–4 (mức 3 làm việc cơ bản độc lập; mức 4 xử lý phức tạp, kèm được bạn); làm bài thử #7 trước cuối T2; rà quỹ giờ đầu tuần; nếu Vy chưa đạt, giữ Tiên làm đầu mối và báo Quang rà lịch trước T3.

**Câu chuyển:** Nhân lực đã rõ, tiếp theo là nhóm Hạ tầng và Thiết bị — nơi hệ thống thực sự được chạy.

---

## Slide 4 — Điều chỉnh thang kỹ năng 1–4 & tối ưu phân công (khoảng 1 phút 15 giây)

**Thời lượng gợi ý:** 1:15

### Lời thoại

Slide này tóm tắt phần nhóm vừa điều chỉnh. Vì là sinh viên, nhóm thống nhất chỉ dùng thang kỹ năng 1–4, mức 4 là trần: mức 1 chưa biết hoặc cần hướng dẫn nhiều; mức 2 hiểu cơ bản, chưa tự làm trọn vẹn; mức 3 làm được việc cơ bản độc lập; mức 4 thành thạo, xử lý vấn đề phức tạp và kèm được bạn. Nhóm không dùng mức 5 và không kỳ vọng sinh viên đạt chuyên gia. Trên cơ sở ma trận 6 nhóm kỹ năng, nhóm tối ưu phân công theo nguyên tắc việc chính giao cho người mức 4 đúng nhóm kỹ năng: Quang phụ trách lập kế hoạch, Huyền và Quang phân tích yêu cầu, Hiếu frontend, Tiên backend/LLM và xếp lịch dữ liệu, Vy và Hiếu kiểm thử. Người mức 3 nhận việc thường quy và hỗ trợ; người mức 1–2 chỉ làm phần đơn giản dưới kèm cặp, không đứng độc lập ở việc phức tạp. Nhóm ghép cặp mức 4 kèm mức thấp hơn: 3 giờ ghép cặp tương đương 6 giờ công, gồm 2 giờ Tiên–Vy ở T2 cho gói #7 và 1 giờ ở T4 cho gói #8. Việc nặng ưu tiên người có nhiều giờ hữu ích: Tiên 7,50 giờ mỗi tuần, Vy 6,00, Hiếu 5,25, Quang và Huyền mỗi người 4,50; nhưng vẫn giữ 52 giờ dự phòng, không lấp kín 222 giờ. Nếu công việc vượt quá mức 4 của nhóm, nhóm giảm phạm vi, dùng phản hồi mô phỏng hoặc điều chỉnh lịch thay vì giả định có người mức 5.

### Ý chính cần nhớ (bullet)

- Thang 1–4, mức 4 là trần cho sinh viên; bỏ mức 5.
- Định nghĩa: 1 chưa biết/cần hướng dẫn nhiều · 2 hiểu cơ bản, chưa tự làm trọn vẹn · 3 làm việc cơ bản độc lập · 4 thành thạo, xử lý phức tạp, kèm được bạn.
- Chọn mức 4 cho việc chính: Quang PM, Huyền–Quang BA, Hiếu frontend, Tiên backend/LLM & xếp lịch, Vy–Hiếu kiểm thử.
- Mức 3 nhận việc thường quy/hỗ trợ; mức 1–2 chỉ làm dưới kèm cặp, không đứng độc lập việc phức tạp.
- Ghép cặp 4 kèm 1–2: 3 giờ = 6 giờ công (#7 Tiên–Vy 2 giờ T2; #8 Tiên–Vy 1 giờ T4).
- Cân theo giờ hữu ích: Tiên 7,50 · Vy 6,00 · Hiếu 5,25 · Quang/Huyền 4,50; giữ 52 giờ dự phòng.
- Không kỳ vọng mức 5: vượt mức 4 thì giảm phạm vi, dùng phản hồi mô phỏng hoặc điều chỉnh lịch.

**Câu chuyển:** Sau khi chốt cách phân công theo thang 1–4, xin mời xem nhóm Hạ tầng và Thiết bị.

---

## Slide 5 — 2. Hạ tầng và Thiết bị (khoảng 1 phút 15 giây)

**Thời lượng gợi ý:** 1:15

### Lời thoại

Về hạ tầng, nhóm dùng 5 máy cá nhân của các thành viên, trong đó chọn 1 máy demo chính và 1 máy dự phòng; cả hai máy sẽ chạy cùng bộ ca giả lập để kiểm tra khả năng chuyển máy. Cấu hình ban đầu được giả định là CPU 2 nhân, RAM 8 GB, đủ dung lượng trống cho Node.js và SQLite, trình duyệt hiện đại và mạng ổn định. Nhóm không dùng GPU, không thuê VPS; suy luận AI thực hiện qua OpenAI API từ máy chủ Express. Dữ liệu lưu trong SQLite cục bộ, dự trù dưới 50 MB cho 5 bộ ca, phản hồi mô phỏng và minh chứng văn bản. Khoảng trống là chưa có số đo cấu hình thực tế, chưa chạy NT-01 và NT-05 trên cả hai máy nên chưa thể khẳng định đủ RAM khi chạy đồng thời React, Express và SQLite. Nhóm cũng chưa có VPS thuê sẵn để thay thế nếu máy cá nhân lỗi; phần AI phụ thuộc mạng nên khi mất mạng hoặc API lỗi phải chuyển sang phản hồi mô phỏng và ghi rõ phần chưa nghiệm thu; SQLite chưa có kịch bản đọc lại dữ liệu sau khi khởi động lại dịch vụ. Hành động ưu tiên: Hiếu chạy NT-01 và NT-05 trên máy chính và máy dự phòng, ghi CPU, RAM, hệ điều hành, trình duyệt, lỗi và khả năng mở lại lịch; Tiên kiểm tra dữ liệu SQLite còn nguyên sau khi khởi động lại máy chủ; ghi rõ bản demo chạy cục bộ, không cam kết truy cập công khai; và chốt máy chính, máy dự phòng cùng người kiểm tra chéo trước khi bàn giao.

### Ý chính cần nhớ (bullet)

- 5 máy cá nhân; chọn 1 máy demo chính + 1 máy dự phòng; chạy cùng bộ ca giả lập.
- Cấu hình giả định: CPU 2 nhân, RAM 8 GB, đủ ổ trống cho Node.js + SQLite, trình duyệt hiện đại, mạng ổn định.
- 0 GPU, 0 VRAM, 0 tháng VPS; AI suy luận qua OpenAI API từ máy chủ Express.
- SQLite cục bộ truy cập qua Express; dữ liệu dự trù dưới 50 MB, gồm 5 bộ ca, phản hồi mô phỏng, minh chứng văn bản.
- Khoảng trống: chưa đo cấu hình thực tế; chưa chạy NT-01/NT-05 trên 2 máy; chưa có VPS thay thế; phụ thuộc mạng; SQLite chưa test đọc lại sau restart.
- Hành động: Hiếu đo cấu hình và chạy NT-01/NT-05 trên 2 máy; Tiên kiểm tra SQLite sau restart; ghi rõ demo cục bộ; chốt máy chính/dự phòng và người kiểm tra chéo.

**Câu chuyển:** Hạ tầng đã có phương án kiểm chứng; tiếp theo là nhóm Phần mềm, API và Dữ liệu.

---

## Slide 6 — 3. Phần mềm, API và Dữ liệu (khoảng 1 phút 30 giây)

**Thời lượng gợi ý:** 1:30

### Lời thoại

Về phần mềm, nhóm dùng 5 tài khoản GitHub, IDE và trình duyệt sẵn có. Công nghệ chính gồm React, TypeScript và Vite cho gói #6 và #8; Node.js với Express cho gói #7; TypeScript xử lý xếp lịch; SQLite cho gói #8; kiểm thử bằng Vitest và Playwright. Với AI, nhóm dự kiến dùng OpenAI API gpt-5-mini, tổng 70 lượt gọi gồm 45 lượt phát triển và 25 lượt kiểm thử; mỗi lượt 2.000 token, tức 1.000 token vào và 1.000 token ra, tổng cộng 140.000 token; mỗi lượt được ghi theo mã issue, ngày, mục đích và chế độ chạy. Nhóm có phương án lỗi là phản hồi mô phỏng đã lưu, gồm JSON hợp lệ, JSON sai cấu trúc, thời lượng âm và hết thời gian chờ. Dữ liệu là 5 bộ ca giả lập NT-01 đến NT-05 do nhóm tự viết, có đầu vào, kết quả mong đợi và cách chạy lại; không dùng hồ sơ sinh viên thật và không tải dữ liệu ngoài khi chưa rõ nguồn, giấy phép. Khóa API đặt trong biến môi trường phía máy chủ, không đưa vào mã React, commit hay ảnh chụp. Khoảng trống là nhóm chưa xác minh quyền gọi thật, hạn mức tài khoản, đơn giá hiện hành và chưa có kết quả gọi thật gpt-5-mini; chưa có rate limit, timeout hay cơ chế thử lại có giới hạn; 5 bộ ca mới ở mức đặc tả, chưa đủ tệp để người khác chạy lại; chưa rà giấy phép thư viện và chưa kiểm tra lịch sử Git hay ảnh chụp xem có lộ khóa API không. Hành động ưu tiên: Tiên gọi thật 1 lượt trong hạn mức gói #7, ghi mã lỗi, độ trễ, token thực tế và kết quả kiểm JSON; chuẩn hóa 5 bộ ca NT-01 đến NT-05; bổ sung kiểm thử timeout, JSON sai cấu trúc, thời lượng âm; theo dõi token theo mã issue và kiểm khóa API trước khi commit; rà giấy phép các thư viện chính trước khi chốt nghiệm thu.

### Ý chính cần nhớ (bullet)

- Công cụ: 5 tài khoản GitHub, IDE, trình duyệt sẵn có; React + TypeScript + Vite (#6, #8); Node.js + Express (#7); SQLite (#8); Vitest + Playwright.
- OpenAI API gpt-5-mini: 70 lượt = 45 phát triển + 25 kiểm thử; 2.000 token/lượt (1.000 vào + 1.000 ra) = 140.000 token; ghi theo mã issue, ngày, mục đích, chế độ chạy.
- Phương án lỗi: phản hồi mô phỏng đã lưu — JSON hợp lệ, JSON sai cấu trúc, thời lượng âm, hết thời gian chờ.
- Dữ liệu: 5 bộ ca NT-01…NT-05 tự sinh, có đầu vào, kết quả mong đợi, cách chạy lại; không dùng dữ liệu thật; dự trù dưới 50 MB.
- Bảo mật: khóa API trong biến môi trường phía máy chủ, không vào mã React, commit, ảnh chụp hay tài liệu bàn giao.
- Khoảng trống: chưa xác minh quyền gọi thật, hạn mức, đơn giá; chưa có kết quả gọi thật; chưa có rate limit/timeout/retry; 5 bộ ca mới ở mức đặc tả; chưa rà giấy phép, chưa kiểm tra lộ khóa.
- Hành động: Tiên gọi thật 1 lượt trong hạn mức #7; chuẩn hóa 5 bộ ca; kiểm thử timeout/JSON sai/thời lượng âm; theo dõi token theo mã issue; kiểm khóa trước commit; rà giấy phép.

**Câu chuyển:** Phần mềm, API và Dữ liệu gắn trực tiếp với chi phí — xin mời xem nhóm Ngân sách và Dự phòng.

---

## Slide 7 — 4. Ngân sách và Dự phòng (khoảng 1 phút 30 giây)

**Thời lượng gợi ý:** 1:30

### Lời thoại

Về ngân sách, chi phí API dự kiến cho 70 lượt gọi là 4.095 đồng. Cách tính dựa trên giá tham chiếu 0,25 USD cho mỗi triệu token đầu vào và 2,00 USD cho mỗi triệu token đầu ra, tỷ giá giả định 26.000 đồng/USD: 70.000 token đầu vào và 70.000 token đầu ra, làm tròn thành 4.095 đồng. Nhóm đặt trần API cơ sở 100.000 đồng, dự phòng tiền mặt 15% là 15.000 đồng, nên trần tiền mặt dự kiến là 115.000 đồng. Về nhân công, tổng 189 giờ quy đổi theo đơn giá 60.000–90.000 đồng/giờ thành 14.265.000 đồng; cộng chi phí API 4.095 đồng được 14.269.095 đồng trước dự phòng. Dự phòng nhân công 15% tương đương 28,35 giờ, tức 2.139.750 đồng; tổng nhân công có dự phòng là 16.404.750 đồng và tổng quy đổi tối đa toàn dự án là 16.519.750 đồng, lưu ý không cộng dồn hai khoản dự phòng vì đã tính trong các con số thành phần. Cần nhấn mạnh đơn giá nhân công chỉ để quy đổi phục vụ bài tập, không phải khoản chi thực tế. Khoảng trống là trần 100.000 đồng và tỷ giá 26.000 đồng/USD là giả định, chưa gồm thuế/phí thanh toán; nếu token đầu ra tăng lên 2.000 token mỗi lượt thì chi phí 70 lượt là 7.735 đồng, khoảng 1,9 lần dự toán nhưng vẫn dưới trần cơ sở; nhóm chưa có cơ chế chặn tự động khi chạm 70 lượt. Hành động ưu tiên: xác nhận hạn mức tài khoản, quyền dùng mô hình và đơn giá hiện hành trước khi gọi thật; áp dụng ngưỡng cảnh báo — dưới 50 lượt và chưa dùng 70% trần thì ưu tiên ca cần xác minh, từ 50 lượt hoặc từ 70% trần thì chuyển ca lặp sang phản hồi mẫu; chạm 70 lượt hoặc 100.000 đồng thì dừng, rà nhu cầu trước khi dùng dự phòng; ghi chi phí theo chứng từ hoặc bảng sử dụng, kể cả lượt lỗi nếu bị tính phí, tách tiền mặt và giờ công quy đổi.

### Ý chính cần nhớ (bullet)

- Chi phí API dự kiến 4.095 VNĐ: giá tham chiếu 0,25 USD/1M token vào, 2,00 USD/1M token ra, tỷ giá 26.000 VNĐ/USD.
- Trần API cơ sở 100.000 VNĐ; dự phòng tiền mặt 15% = 15.000 VNĐ; trần tiền mặt dự kiến 115.000 VNĐ.
- Nhân công cơ sở 189 giờ = 14.265.000 VNĐ; tổng trước dự phòng = 14.269.095 VNĐ.
- Dự phòng nhân công 15% = 28,35 giờ = 2.139.750 VNĐ; tổng nhân công có dự phòng = 16.404.750 VNĐ.
- Tổng quy đổi tối đa = 16.519.750 VNĐ; không cộng dồn hai khoản dự phòng; đơn giá nhân công chỉ để quy đổi.
- Kịch bản token đầu ra tăng lên 2.000/lượt: chi phí 70 lượt là 7.735 VNĐ (≈1,9 lần dự toán, vẫn dưới trần cơ sở).
- Khoảng trống: trần và tỷ giá là giả định, chưa gồm thuế/phí; chưa có cơ chế chặn tự động khi chạm 70 lượt.
- Hành động: xác nhận hạn mức/quyền dùng/đơn giá; ngưỡng 50 lượt hoặc 70% trần; chạm 70 lượt hoặc 100.000 VNĐ thì dừng; ghi chi phí theo chứng từ, gồm lượt lỗi nếu bị tính phí.

**Câu chuyển:** Ngoài các khoản có chi phí, nhóm còn dùng tài nguyên miễn phí — nhưng miễn phí không có nghĩa là không giới hạn.

---

## Slide 8 — Quy định tài nguyên miễn phí (0 VNĐ) (khoảng 1 phút 15 giây)

**Thời lượng gợi ý:** 1:15

### Lời thoại

Đây là slide nhóm bổ sung để trả lời câu hỏi: tài nguyên 0 đồng thì quản lý thế nào? Nguyên tắc của nhóm là mỗi tài nguyên miễn phí vẫn phải ghi đủ 4 nội dung: một là tên tài nguyên và gói đang dùng; hai là hạn mức cụ thể; ba là dấu hiệu sắp hết quota; bốn là phương án thay thế và người quyết định, ở đây là Quang hoặc nhóm trưởng. Bảng bên dưới liệt kê 6 nhóm tài nguyên nhóm đang dùng: Colab hoặc Kaggle GPU miễn phí, với dấu hiệu gần hết giờ phiên hoặc bị ngắt giữa lúc chạy, phương án thay thế là chạy cục bộ bằng dữ liệu mẫu và không dựa vào GPU; OpenAI API free hoặc credit, với dấu hiệu credit gần hết, lỗi 429 hoặc độ trễ tăng, thay thế bằng phản hồi mô phỏng đã lưu; GitHub miễn phí, với dấu hiệu không push được hoặc workflow dừng, thay thế bằng làm cục bộ và đồng bộ lại khi có quyền; hosting hoặc tên miền miễn phí, với dấu hiệu bản demo bị ngủ, thay thế bằng chạy trên máy nhóm và máy dự phòng; IDE hoặc trình duyệt miễn phí, với dấu hiệu hết hạn dùng thử hoặc khóa tính năng, thay thế bằng công cụ miễn phí tương đương; và dữ liệu mẫu công khai, với dấu hiệu không rõ nguồn hoặc giấy phép, thay thế bằng tự sinh NT-01 đến NT-05. Điều quan trọng là khi hết quota, nhóm phải ghi nhận thời điểm, chuyển sang phương án đã ghi trước, cập nhật rủi ro và báo Quang để điều chỉnh lịch hoặc ngân sách nếu cần.

### Ý chính cần nhớ (bullet)

- 4 nội dung bắt buộc cho mỗi tài nguyên 0 VNĐ: tên tài nguyên; hạn mức cụ thể; dấu hiệu sắp hết quota; phương án thay thế & người quyết định.
- 6 nhóm tài nguyên: Colab/Kaggle, OpenAI API free/credit, GitHub, hosting/tên miền, IDE/trình duyệt, dữ liệu mẫu công khai.
- Mỗi dòng nêu rõ hạn mức cần ghi, dấu hiệu hết quota và phương án thay thế tương ứng.
- Nguyên tắc xử lý: ghi nhận thời điểm hết quota → chuyển phương án thay thế đã ghi → cập nhật rủi ro → báo Quang điều chỉnh lịch/ngân sách nếu cần.
- Nhấn mạnh: tài nguyên 0 VNĐ không có nghĩa là không giới hạn.

**Câu chuyển:** Vậy 4 nhóm nguồn lực liên kết với nhau ra sao và có những kịch bản rủi ro nào?

---

## Slide 9 — Liên kết 4 nhóm & kịch bản rủi ro (khoảng 1 phút 20 giây)

**Thời lượng gợi ý:** 1:20

### Lời thoại

Điểm thứ nhất là 4 nhóm không tách rời nhau. Thiếu hụt ở một nhóm kéo theo các nhóm còn lại: Nhân lực ảnh hưởng đến Phần mềm/API vì Vy chưa thay được Tiên ở gói #7 thì phải tăng lượt thử API, có thể vượt hạn mức 70 lượt; Nhân lực ảnh hưởng đến Ngân sách vì thiếu giờ công thì phải dùng dự phòng 28,35 giờ hoặc dời mốc, không bù được bằng tiền mặt; Hạ tầng ảnh hưởng đến API và Ngân sách vì máy hoặc mạng yếu phải dùng phản hồi mô phỏng, còn thuê VPS ngoài sẽ phát sinh chi phí; API/Dữ liệu ảnh hưởng đến Ngân sách vì vượt 70 lượt hoặc tăng token đầu ra làm chi phí tăng và phải phê duyệt trước; Dữ liệu ảnh hưởng đến Nhân lực vì 5 bộ ca chưa hoàn thiện thì Vy, Hiếu chưa chạy được kiểm thử, Huyền chưa kiểm dữ liệu và gói #9–#10 bị chậm; Nhân lực ảnh hưởng đến Hạ tầng vì chưa chốt máy chính, máy dự phòng thì chưa thể kiểm chứng cấu hình và khả năng chuyển máy. Điểm phụ thuộc lớn nhất vẫn là gói #7 tích hợp LLM của Tiên và năng lực thay thế của Vy; nếu chưa chứng minh được thì mọi kế hoạch về API, lịch và ngân sách đều phải giữ dự phòng. Bảng bên phải tóm tắt 5 kịch bản rủi ro kèm dấu hiệu nhận biết và phương án xử lý: Vy chưa tự chạy được #7; API lỗi hoặc hết hạn mức; máy demo không đủ cấu hình; SQLite mất dữ liệu khi khởi động lại; và lịch thi hoặc nghỉ thay đổi. Nguyên tắc là mỗi rủi ro phải có dấu hiệu nhận biết, người phụ trách và bằng chứng đóng — không chỉ ghi “đã xử lý”.

### Ý chính cần nhớ (bullet)

- 6 chuỗi phụ thuộc: Nhân lực → API; Nhân lực → Ngân sách; Hạ tầng → API & Ngân sách; API/Dữ liệu → Ngân sách; Dữ liệu → Nhân lực; Nhân lực → Hạ tầng.
- Điểm phụ thuộc lớn nhất: gói #7 tích hợp LLM (Tiên) ↔ năng lực thay thế của Vy.
- 5 kịch bản rủi ro: Vy chưa tự chạy được #7; API lỗi/hết hạn mức; máy demo không đủ cấu hình; SQLite mất dữ liệu khi restart; lịch thi/nghỉ thay đổi.
- Mỗi kịch bản nêu dấu hiệu nhận biết và phương án xử lý tương ứng.
- Nguyên tắc: mỗi rủi ro phải có dấu hiệu nhận biết, người phụ trách và bằng chứng đóng — không chỉ ghi “đã xử lý”.

**Câu chuyển:** Tổng hợp lại, đâu là kết luận và những việc phải làm trước nghiệm thu?

---

## Slide 10 — Kết luận, minh chứng & ưu tiên hành động (khoảng 1 phút 20 giây)

**Thời lượng gợi ý:** 1:20

### Lời thoại

Kết luận của nhóm là: đủ 4 nhóm hạng mục theo RBS, nhưng điểm yếu chung là nhiều nội dung còn ở mức dự kiến, chưa có minh chứng thực tế. Nhóm chỉ xác nhận đạt khi có kết quả chạy tương ứng; hạng mục chưa kiểm chứng giữ trạng thái “Cần xác minh”. Minh chứng cần lưu gồm 5 loại: kết quả NT-01 đến NT-05 với đầu vào, kết quả mong đợi, cách chạy lại; nhật ký API theo mã issue gồm ngày, mục đích, token vào/ra, mã lỗi, độ trễ; mã commit và kết quả Vitest/Playwright, ảnh hoặc biên bản kiểm tra cấu hình 2 máy và SQLite sau restart; xác nhận quyền gọi API, hạn mức tài khoản, đơn giá và bảng chi phí thực tế; biên bản chốt lịch T1–T8, phân công và xác nhận điểm kỹ năng. Sáu ưu tiên trước nghiệm thu là: một, Tiên và Vy chốt năng lực cùng phương án thay thế #7, bài thử T2 phải đạt và Vy tự chạy lại NT-04; hai, Hiếu và Tiên kiểm chứng 2 máy demo cùng SQLite sau restart; ba, Tiên và Huyền xác minh quyền, giá và rate limit API bằng 1 lượt gọi thật; bốn, Huyền và Vy hoàn thiện 5 bộ ca NT-01 đến NT-05; năm, Quang lập bảng theo dõi quota tài nguyên miễn phí; sáu, Hiếu và Tiên rà giấy phép và kiểm tra khóa API trước commit. Xin kết thúc phần trình bày: nhóm đã đủ 4 nhóm hạng mục theo RBS nhưng chưa thể khẳng định đạt toàn bộ — nhóm sẽ hoàn tất 6 ưu tiên và lưu đầy đủ minh chứng trước nghiệm thu. Cảm ơn thầy/cô và các bạn đã lắng nghe, nhóm sẵn sàng nhận câu hỏi.

### Ý chính cần nhớ (bullet)

- Kết luận: đủ 4 nhóm hạng mục theo RBS nhưng chưa thể khẳng định đạt toàn bộ; nhiều nội dung còn ở mức dự kiến.
- Chỉ xác nhận đạt khi có kết quả chạy tương ứng; hạng mục chưa kiểm chứng giữ trạng thái “Cần xác minh”.
- 5 loại minh chứng: kết quả NT-01…NT-05; nhật ký API theo mã issue; commit + Vitest/Playwright + ảnh/biên bản kiểm tra 2 máy & SQLite; xác nhận quyền/hạn mức/đơn giá và bảng chi phí; biên bản chốt lịch T1–T8, phân công, xác nhận kỹ năng.
- 6 ưu tiên: (1) Tiên–Vy chốt #7 & bài thử T2; (2) Hiếu–Tiên kiểm chứng 2 máy + SQLite; (3) Tiên–Huyền xác minh quyền, giá, rate limit API; (4) Huyền–Vy hoàn thiện 5 bộ ca NT-01…NT-05; (5) Quang lập bảng theo dõi quota; (6) Hiếu–Tiên rà giấy phép & khóa API.
- Kết thúc: hoàn tất 6 ưu tiên và lưu đầy đủ minh chứng trước nghiệm thu; cảm ơn và nhận câu hỏi.

---
