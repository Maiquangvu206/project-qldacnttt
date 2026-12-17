# Báo cáo tính PERT theo WBS cấp 3 • Nhóm 08 • 66HTTT2

## 1. Phương pháp và quy ước

Nhóm ước lượng **189,00 giờ công** cho 10 gói trong phạm vi. Giờ công gồm cả phần hỗ trợ. Loại trừ yêu cầu thay đổi #11, đồng bộ Google Calendar và huấn luyện mô hình riêng. Xem [bảng ánh xạ WBS](../02-github-projects/02_bang_anh_xa_wbs_issues.md) và [ngân sách](./05_du_toan_chi_phi_va_ha_tang.md).

- O, M, P là số giờ thuận lợi, khả dĩ nhất và bất lợi, với 0 < O ≤ M ≤ P.
- Kỳ vọng Eᵢ = (Oᵢ + 4Mᵢ + Pᵢ)/6. Độ lệch chuẩn σᵢ = (Pᵢ − Oᵢ)/6. Phương sai Vᵢ = σᵢ² (h²). Cảnh báo khi σᵢ ≥ 2 giờ.
- Mỗi milestone và toàn dự án dùng E_tổng = ΣEᵢ và σ_tổng = √(ΣVᵢ) với giả định các gói độc lập. Nếu lỗi API ảnh hưởng đồng thời đến #7–#9, độ bất định thực tế có thể cao hơn.
- Chỉ làm tròn khi hiển thị đến hai chữ số thập phân. Trường Estimate trên [GitHub Projects](https://github.com/users/Maiquangvu206/projects/5/views/1) lấy E gần nhất theo giờ nguyên, từ 0,5 làm tròn lên. Các giá trị E mới khớp [bảng tải](./03_danh_gia_va_can_bang_nguon_luc.md). Ngày 16/12/2026, nhóm đã đọc lại 10 Estimate trên Project bằng GitHub CLI và xác nhận tổng 189 giờ.

## 2. Bảng PERT chi tiết

| Mã WBS | Issue | Tên gói công việc | Phụ trách R | O (h) | M (h) | P (h) | E (h) | σ (h) | V = σ² (h²) | Cảnh báo | Cơ sở ước lượng (Basis of Estimates) | Phi nhân lực |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---|---|---|
| 1.1.1 | [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | Viết tổng quan và mục tiêu SMART | Maiquangvu206 | 2 | 4 | 6 | 4,00 | 0,67 | 0,44 | Thường | Ví dụ trước và sau đổi lịch, ba mốc SMART, một lượt họp chốt mục tiêu | Máy cá nhân và 1 tệp Markdown |
| 1.1.2 | [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | Chốt phạm vi web demo và tiêu chí nghiệm thu | DoMinhTien21 | 3 | 5 | 7 | 5,00 | 0,67 | 0,44 | Thường | Một luồng chính, quy tắc xếp lịch, 5 ca NT và rà chéo | Máy cá nhân, 5 bộ thử |
| 1.1.3 | [#3](https://github.com/Maiquangvu206/project-qldacnttt/issues/3) | Lập cây và từ điển WBS | phanhoanglevy | 2 | 4 | 6 | 4,00 | 0,67 | 0,44 | Thường | Cây 3 cấp, từ điển 10 gói và kiểm phụ thuộc | Máy cá nhân, 1 tệp Markdown |
| 1.1.4 | [#4](https://github.com/Maiquangvu206/project-qldacnttt/issues/4) | Lập ma trận RACI | hieuhayho1204 | 1 | 3 | 5 | 3,00 | 0,67 | 0,44 | Thường | 10 dòng RACI và đối chiếu 5 người | Máy cá nhân, 1 ma trận |
| 1.1.5 | [#5](https://github.com/Maiquangvu206/project-qldacnttt/issues/5) | Soạn quy trình kiểm soát thay đổi | huyenthule | 1 | 3 | 5 | 3,00 | 0,67 | 0,44 | Thường | Mẫu phiếu, ví dụ CR-01 và một lượt rà | Máy cá nhân, 1 phiếu mẫu |
| 1.2.1 | [#6](https://github.com/Maiquangvu206/project-qldacnttt/issues/6) | Xây dựng màn hình nhập và chỉnh kế hoạch | hieuhayho1204 | 24 | 34 | 56 | 36,00 | 5,33 | 28,44 | ⚠ Cao | 1 form, kiểm tra 3 mẫu nhập, 1 màn hình sửa phiên và tích hợp giao diện | Máy cá nhân, 3 mẫu nhập |
| 1.2.2 | [#7](https://github.com/Maiquangvu206/project-qldacnttt/issues/7) | Tích hợp gợi ý AI và xếp phiên học | DoMinhTien21 | 32 | 47 | 80 | 50,00 | 8,00 | 64,00 | ⚠ Cao | 1 tích hợp GPT-5 mini qua OpenAI API, bộ kiểm cấu trúc, xếp lịch và xử lý thiếu giờ/lỗi AI | Tối đa 45 lượt LLM, 0 giờ GPU |
| 1.2.3 | [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8) | Theo dõi tiến độ và lập lại lịch | phanhoanglevy | 18 | 28 | 50 | 30,00 | 5,33 | 28,44 | ⚠ Cao | 2 luồng xác nhận, lưu tiến độ, xếp lại lịch, tích hợp và sửa lỗi | Máy cá nhân, 2 luồng thử |
| 1.3.1 | [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9) | Chạy nghiệm thu NT-01 đến NT-05 | phanhoanglevy | 18 | 29 | 46 | 30,00 | 4,67 | 21,78 | ⚠ Cao | Chuẩn bị và làm sạch dữ liệu giả lập, 5 ca NT, ghi lỗi và chạy lại | 5 bộ thử, tối đa 25 lượt LLM |
| 1.3.2 | [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10) | Tổng hợp báo cáo và hướng dẫn chạy demo | phanhoanglevy | 14 | 23 | 38 | 24,00 | 4,00 | 16,00 | Thường | 1 báo cáo, hướng dẫn chạy, chuẩn bị slide và diễn tập | Máy cá nhân, 1 báo cáo và 1 bộ slide |

Ví dụ #7 có E = (32 + 4 × 47 + 80)/6 = 50 giờ, σ = (80 − 32)/6 = 8,00 giờ và V = 8² = 64,00 h².

### Cơ sở lập lại dự toán ngày 16/12/2026

Khi lập dự toán ngày 16/12, nhóm chỉ có tài liệu Task 01–02. Ngày 17/12, #6 đã bắt đầu. Chưa có số giờ thực tế để cập nhật phần còn lại. Theo [bảng ánh xạ](../02-github-projects/02_bang_anh_xa_wbs_issues.md), #1–#5 đã có đầu ra. Giữ 19 giờ ước lượng cho phần này để so sánh toàn dự án, không coi là số giờ thực đo và không giao lại. #6–#10 còn **170 giờ** vì phải xây từ đầu. Mỗi số dưới đây là giờ công của tất cả người tham gia, kể cả người hỗ trợ.

Báo cáo đối sánh 24 nhóm ngày 16/12 nêu 85 giờ của nhóm và 247,7 giờ của nhóm 05 lớp 66HTTT1. Nhóm đối chiếu theo đầu ra của 10 Issue, không nhân theo tỷ lệ của dự án 18 gói. Giả định dùng trình duyệt, một dịch vụ AI qua API và lưu trạng thái cục bộ cho bản demo. Nhóm dự kiến dùng React, TypeScript, Vite, Node.js, Express, SQLite, OpenAI API, Vitest và Playwright.

### Công nghệ và đầu ra kiểm chứng cho từng gói WBS

#1–#5 dùng công cụ lập tài liệu và quản lý dự án. Cột cuối nêu cách đối chiếu đầu ra với phương án kỹ thuật hiện tại. #6–#10 là kế hoạch triển khai từ đầu. Các công việc kỹ thuật bên dưới cụ thể hóa số giờ M đã phân bổ, không cộng thêm lần nữa.

| WBS | Issue | Công cụ, thành phần | Đầu ra và cách kiểm tra |
|---|---|---|---|
| 1.1.1 | #1 | Markdown, Git | Đối chiếu ba mục tiêu SMART với đầu ra web. Minh họa lịch trước và sau khi thay đổi hạn. |
| 1.1.2 | #2 | Markdown, GitHub Issues | Đối chiếu 5 ca NT với đầu vào, kết quả mong đợi và tiêu chí nghiệm thu. NT-04 phải bao gồm trường hợp OpenAI API lỗi. |
| 1.1.3 | #3 | Markdown, GitHub Projects | Truy vết 10 mã WBS tới 10 Issue. Kiểm tra thứ tự bàn giao giao diện, dịch vụ xếp lịch, lưu tiến độ và nghiệm thu. |
| 1.1.4 | #4 | Ma trận RACI bằng Markdown, GitHub Assignees | Đối chiếu 10 dòng phân công của 5 người. Phân biệt người chịu trách nhiệm với người hỗ trợ tích hợp và kiểm thử. |
| 1.1.5 | #5 | Markdown, nhãn GitHub Issues | Kiểm tra quyết định cho CR-01 và loại #11 khỏi dự toán. Không thêm kết nối lịch bên ngoài vào #7. |
| 1.2.1 | #6 | React, TypeScript, Vite, Vitest | Một biểu mẫu và một màn hình chỉnh phiên. Thử dữ liệu hợp lệ, thiếu hạn và giờ kết thúc trước giờ bắt đầu. Chặn phiên trùng hoặc quá hạn theo NT-05. |
| 1.2.2 | #7 | Node.js, Express, OpenAI API, TypeScript, Vitest | Dự kiến một tuyến POST /api/plan. GPT-5 mini (`gpt-5-mini`) gợi ý bước học và số phút. Máy chủ kiểm tra JSON rồi tự xếp lịch. NT-02 chỉ xếp tối đa 60 trong 120 phút, NT-04 cho phép thử lại hoặc nhập tay. |
| 1.2.3 | #8 | React, Express, SQLite, Vitest | Dự kiến ba bảng tasks, sessions và availability. Lưu trạng thái hoàn thành trong tasks. Đọc lại sau khi tải trang, đổi hạn và kiểm NT-03 để chắc chắn chỉ xếp lại việc chưa xong. |
| 1.3.1 | #9 | Vitest, Playwright, SQLite thử nghiệm | Các lượt gọi thật dùng GPT-5 mini. Vitest kiểm tra ưu tiên, thời lượng và phản hồi sai. Playwright chạy 5 ca trên trình duyệt, gồm hai biến thể cho mỗi ca NT-04 và NT-05. Lưu kết quả mong đợi, thực tế và bước tái hiện. |
| 1.3.2 | #10 | Markdown, npm, SQLite, báo cáo Playwright | Hướng dẫn cài gói, cấu hình biến môi trường, khởi tạo dữ liệu mẫu và chạy demo. Thử trên máy thứ hai, đính kèm kết quả 5 ca vào báo cáo và kịch bản bảo vệ. |

### Phân rã kịch bản khả dĩ nhất M

| Issue | Đầu việc và giờ công cấu thành | M (giờ) | Điều làm tăng lên P |
| --- | --- | ---: | --- |
| #1 | Họp chốt mục tiêu 1 giờ, viết tổng quan và SMART 2 giờ, rà ví dụ 1 giờ | 4 | Phải viết lại mục tiêu sau góp ý |
| #2 | Liệt kê chức năng và giới hạn 1 giờ, viết quy tắc và ca thử 3 giờ, rà chéo 1 giờ | 5 | Phải làm lại ca vì hiểu khác phạm vi |
| #3 | Lập cây 1 giờ, viết từ điển 2 giờ, rà phụ thuộc 1 giờ | 4 | Đổi cách chia gói và cập nhật mã |
| #4 | Chuẩn bị mã 1 giờ, lập ma trận 1 giờ, so phân công 1 giờ | 3 | Có gói chưa rõ người chịu trách nhiệm |
| #5 | Viết quy trình 1 giờ, điền CR-01 1 giờ, rà WBS/RACI 1 giờ | 3 | Phải sửa tiêu chí duyệt và đóng phiếu |
| #6 | Khởi tạo Vite và TypeScript 4, biểu mẫu React mục tiêu và giờ rảnh 8, kiểm dữ liệu 5, màn hình xem và chỉnh phiên 9, nối luồng 5, sửa lỗi 3 | 34 | Đổi cấu trúc phiên và xử lý lỗi trùng giờ |
| #7 | Cấu hình Express và OpenAI API 5, thiết kế yêu cầu và phản hồi JSON 6, kiểm dữ liệu và xử lý lỗi 8, thuật toán xếp lịch TypeScript 14, báo thiếu giờ 5, tích hợp và kiểm thử 9 | 47 | Phải sửa cả phản hồi AI lẫn thuật toán |
| #8 | Xác nhận và lưu kế hoạch vào SQLite 6, cập nhật trạng thái 5, lập lại lịch 9, nối luồng 5, sửa lỗi 3 | 28 | Lịch mới làm mất tiến độ |
| #9 | Chuẩn bị và gắn nhãn dữ liệu 5, chạy Playwright cho 5 ca và biến thể 8, tái hiện và sửa lỗi liên chức năng 8, hồi quy bằng Vitest và Playwright 5, cập nhật phiếu và tài liệu 3 | 29 | Chạy lại sau khi sửa nhiều luồng |
| #10 | Báo cáo nghiên cứu 9, hướng dẫn npm và dữ liệu SQLite mẫu 4, minh chứng 3, slide 3, kịch bản và diễn tập 4 | 23 | Bổ sung kết quả và diễn tập lại |

### Căn cứ kỹ thuật cho các khoản lớn trong M

Các suất giờ sau là giả định lập kế hoạch cho lần triển khai đầu tiên. Chúng phân rã các khoản đã có trong M. Khi có đầu ra, người phụ trách ghi giờ đã dùng và ước lượng lại phần chưa hoàn tất, giữ nguyên E gốc để so sánh.

| Gói và khoản trong M | Phân rã theo đầu ra | Cách kiểm chứng |
|---|---|---|
| #6, chỉnh phiên 9 h | Hiển thị danh sách 3 h, chỉnh giờ 3 h, báo trùng hoặc quá hạn 2 h, giữ lịch cũ khi hủy 1 h | Hai tình huống NT-05 |
| #7, thuật toán 14 h | Chuẩn hóa khoảng rảnh 2 h, sắp theo hạn và ưu tiên 2 h, phân bổ vào các khoảng 4 h, loại phiên trùng hoặc vượt hạn 3 h, xử lý biên vừa đủ và không có chỗ 3 h | NT-01 và NT-02. Không tính lại 5 h trình bày phần thiếu và 9 h tích hợp |
| #8, lập lại lịch 9 h | Tách việc đã xong 2 h, cập nhật hạn và giờ rảnh 2 h, gọi lại thuật toán #7 cho việc còn lại 3 h, ghép và kiểm tra trạng thái 2 h | NT-03 sau khi tải lại |
| #9, chạy thử 8 h | 3 ca NT-01–03 × 1 h, 4 biến thể NT-04–05 × 1 h, 1 h tổng hợp kết quả lượt đầu | 7 kết quả cho 5 mã ca. Hồi quy tính riêng |
| #10, báo cáo 9 h | 2 h tổng hợp mục tiêu, 3 h trình bày phương pháp, 3 h phân tích kết quả, 1 h rà chéo | Đối chiếu 5 mã NT với kết quả #9 |

### Căn cứ chọn hai biên O và P

Các kịch bản dưới đây là giả định lập kế hoạch có thể kiểm tra khi thực hiện. Cột cuối cho biết số giờ làm lại cộng vào M để đạt P. Cả ba kịch bản đều giữ nguyên đầu ra và tiêu chí nghiệm thu.

| Issue | Khi thuận lợi (O) | Phần phát sinh so với M khi bất lợi (P) |
|---|---|---|
| #1 | 2 giờ nếu đã thống nhất mục tiêu, chỉ cần viết và rà ví dụ | 4 + 2 = 6 giờ khi phải sửa ba mốc SMART và rà lại ví dụ |
| #2 | 3 giờ nếu dùng ngay được luồng đã chốt và mẫu ca thử | 5 + 2 = 7 giờ để sửa quy tắc ưu tiên và đối chiếu lại 5 ca |
| #3 | 2 giờ nếu danh sách 10 đầu ra và quan hệ phụ thuộc đã rõ | 4 + 2 = 6 giờ khi phải tách lại nhánh, sửa mã và kiểm tra phụ thuộc |
| #4 | 1 giờ nếu có sẵn phân công và chỉ cần đối chiếu 10 dòng | 3 + 2 = 5 giờ khi phải thống nhất lại người chịu trách nhiệm và rà chéo |
| #5 | 1 giờ nếu mẫu và luồng duyệt đã có, chỉ cần kiểm tra CR-01 | 3 + 2 = 5 giờ để sửa điều kiện duyệt, thử lại phiếu và đối chiếu WBS |
| #6 | 24 giờ nếu khung dự án chạy ngay và 3 mẫu nhập đều đúng thiết kế | 34 + 8 giờ sửa dữ liệu và biểu mẫu + 9 giờ sửa thao tác chỉnh phiên + 5 giờ thử lại = 56 giờ |
| #7 | 32 giờ nếu kết nối và định dạng ổn định, quy tắc ưu tiên chạy đúng ngay lần đầu | 47 + 10 giờ sửa kết nối + 15 giờ sửa xếp lịch + 8 giờ tích hợp lại = 80 giờ |
| #8 | 18 giờ nếu cấu trúc trạng thái phù hợp ngay cả khi đổi hạn | 28 + 10 giờ sửa khôi phục trạng thái + 7 giờ sửa lập lịch + 5 giờ thử lại = 50 giờ |
| #9 | 18 giờ nếu 5 ca đạt ngay, chỉ cần kiểm tra chéo kết quả | 29 + 9 giờ xử lý lỗi liên luồng + 8 giờ chạy lại và cập nhật phiếu = 46 giờ |
| #10 | 14 giờ nếu phiếu nghiệm thu đầy đủ, hướng dẫn chạy đúng trên máy thứ hai ngay lần đầu | 23 + 6 giờ bổ sung minh chứng + 5 giờ sửa báo cáo + 4 giờ diễn tập lại = 38 giờ |

### Sáu nhóm công việc ẩn đã tính trong M

| Công việc | Vị trí và số giờ |
|---|---|
| Họp và rà rủi ro | #1 họp 1 giờ, #5 rà phạm vi 1 giờ. Các lần trao đổi kỹ thuật định kỳ nằm trong giờ tích hợp #6–#8. |
| Thu thập, làm sạch, gắn nhãn | #9 dành 5 giờ cho 5 bộ giả lập NT-01 đến NT-05. |
| Tích hợp | #6, #7, #8 lần lượt có 5, 9 và 5 giờ nối luồng và kiểm tra. |
| Kiểm thử, sửa lỗi, cập nhật tài liệu | #9 có 24 giờ sau chuẩn bị dữ liệu. Chỉ tính lỗi liên chức năng, tránh tính lại lỗi đơn lẻ ở #6–#8. |
| Viết báo cáo NCKH | #10 dành 9 giờ cho nội dung báo cáo. |
| Slide và kịch bản bảo vệ | #10 dành 7 giờ làm slide, soạn kịch bản và diễn tập. |

## 3. Tổng hợp Bottom-Up

| WBS | Milestone | Số gói | ΣO (h) | ΣM (h) | ΣP (h) | ΣE (h) | ΣV (h²) | σ (h) | Rủi ro |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1.1 | Xác định và kiểm soát phạm vi | 5 | 9 | 19 | 29 | 19 | 2,22 | 1,49 | Đã có tài liệu |
| 1.2 | Thiết kế và xây dựng web demo | 3 | 74 | 109 | 186 | 116 | 120,89 | 10,99 | #7 chiếm 64 h² |
| 1.3 | Kiểm thử và bàn giao | 2 | 32 | 52 | 84 | 54 | 37,78 | 6,15 | Phụ thuộc bản tích hợp |
| **Toàn dự án** | **1.1–1.3** | **10** | **115** | **180** | **299** | **189** | **160,89** | **12,68** | Tổng trước dự phòng |
| **Còn lại** | **1.2–1.3** | **5** | **106** | **161** | **270** | **170** | **158,67** | **12,60** | Tính từ ngày rà soát |

| Giờ công | Toàn dự án | Chỉ #6–#10 |
|---|---:|---:|
| E cơ sở | 189,00 | 170,00 |
| Contingency Reserve (15%) | 28,35 | 25,50 |
| Tổng kế hoạch | 217,35 | 195,50 |

Hai cột là hai góc nhìn, không cộng với nhau. Chọn 15% vì 25,50 giờ xấp xỉ hai độ lệch chuẩn của phần còn lại. Mức 10% chỉ cho 17 giờ. Nếu #7 chạm 80 giờ thì riêng phần tăng 30 giờ đã vượt dự phòng còn lại 4,50 giờ.

## 4. Khoảng ước lượng và xác suất

| Mức bao phủ xấp xỉ chuẩn | Toàn dự án (giờ) | Còn lại (giờ) |
|---|---:|---:|
| E ± 1σ (68,26%) | 176,32 – 201,68 | 157,40 – 182,60 |
| E ± 2σ (95,45%) | 163,63 – 214,37 | 144,81 – 195,19 |
| E ± 3σ (99,73%) | 150,95 – 227,05 | 132,21 – 207,79 |

Với phần còn lại, Z = (195,50 − 170) / √158,67 ≈ 2,02. Xác suất một phía để tổng công nằm trong ngân sách giờ khoảng 97,85% nếu các rủi ro độc lập và tổng công gần phân phối chuẩn. Đây không phải xác suất kịp ngày 27/12. Ngay cả tổng O còn lại 106 giờ cũng vượt quỹ tối đa 55,50 giờ của hai tuần cuối.

## 5. Cảnh báo gói có σ ≥ 2 giờ

| WBS | Issue | P − O (h) | σ (h) | Nguyên nhân | Kiểm soát |
|---|---|---:|---:|---|---|
| 1.2.1 | #6 | 32 | 5,33 | Sai dữ liệu phiên | Hiếu thử 3 mẫu và kiểm trùng giờ trước khi nối lịch |
| 1.2.2 | #7 | 48 | 8,00 | Lỗi dịch vụ, xếp lịch thiếu giờ | Tiên kiểm NT-02 và NT-04 với mẫu trước khi gọi thật |
| 1.2.3 | #8 | 32 | 5,33 | Mất tiến độ | Vy kiểm NT-03 sau đổi hạn |
| 1.3.1 | #9 | 28 | 4,67 | Lỗi liên luồng | Hiếu lưu bước tái hiện và chạy hồi quy 5 ca |
| 1.3.2 | #10 | 24 | 4,00 | Thiếu minh chứng | Quang và Vy lập khung báo cáo sớm, chốt số liệu sau #9 |

## Checklist tự kiểm tra P01–P10

- [x] `P01`. Bao phủ 100% gói WBS Cấp 3 In-Scope, khớp 1-1 với GitHub Issues; không đưa Out-of-Scope vào bảng.
- [x] `P02`. Đã bao gồm đủ 6 nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ).
- [x] `P03`. 100% dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `O = M - x%`, `P = M + x%` cho toàn bảng.
- [x] `P04`. 100% dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$.
- [x] `P05`. 100% dòng có `Basis of Estimates` định lượng, kiểm chứng được.
- [x] `P06`. Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học.
- [x] `P07`. Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$ (không cộng tuyến tính $\sigma_i$).
- [x] `P08`. Tách riêng dòng `Contingency Reserve` trong khoảng `10%–20%` và giải thích căn cứ chọn tỷ lệ.
- [x] `P09`. Đánh dấu cảnh báo và đề xuất biện pháp giảm thiểu cho các gói có $\sigma$ lớn.
- [x] `P10`. Giá trị `E` sau quy tròn khớp với trường `Estimate` trên GitHub Projects và bảng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`. Xem kết quả đọc lại Project ở mục 6 tệp 03.
