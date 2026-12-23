# Báo Cáo Điều Chỉnh Lịch Biểu Dự Án (Task 04: PDM, CPM, PERT & GitHub Roadmap)

**Nhóm:** `nhom08-66httt2`  
**Dự án:** Web app hỗ trợ lập kế hoạch học tập cá nhân hóa bằng AI  
**Cơ sở kế thừa:** Task 01 (`01-pham-vi-du-an`), Task 02 (`02-github-projects/02_bang_anh_xa_wbs_issues.md`), Task 03 (`03-uoc-luong-nguon-luc/01–03`).

---

## 1. Quy Đổi Nỗ Lực ($E$) Sang Thời Lượng ($D$)

### 1.1. Quỹ giờ khả dụng thực tế (kế thừa Task 03)
Áp dụng hệ số tập trung $\text{Focus Factor} = 0,75$ sau khi trừ lịch học, lịch thi và việc cá nhân:
- **Quang (PM):** 4,50 giờ/tuần | **Huyền (BA):** 4,50 giờ/tuần | **Tiên (AI/BE):** 7,50 giờ/tuần | **Hiếu (FE/QA):** 5,25 giờ/tuần | **Vy (Dev/QA):** 6,00 giờ/tuần.
- **Tổng quỹ hữu ích cả nhóm:** $\sum = 27,75$ giờ/tuần.

### 1.2. Bảng quy đổi Effort $\rightarrow$ Duration
Công thức áp dụng:
$$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum (\text{Giờ hữu ích/tuần của các TV tham gia})}, \qquad \text{Duration (ngày)} = \lceil \text{Duration (tuần)} \times 7 \rceil$$

| Mã WBS | Issue | Tên gói công việc | Trạng thái 17/12 | $E$ (giờ) | $\sigma$ (giờ) | Quỹ giờ nhóm tham gia (h/tuần) | Duration (tuần) | Duration $D$ (ngày lịch) |
|---|---|---|---|---:|---:|---:|---:|---:|
| 1.1.1 | #1 | Viết tổng quan và mục tiêu SMART | Done | 4,00 | 0,67 | 4,50 (Quang) | 0,89 | **7** |
| 1.1.2 | #2 | Chốt phạm vi web demo và tiêu chí nghiệm thu | Done | 5,00 | 0,67 | 7,50 (Tiên) | 0,67 | **5** |
| 1.1.3 | #3 | Lập cây và từ điển WBS | Done | 4,00 | 0,67 | 6,00 (Vy) | 0,67 | **5** |
| 1.1.4 | #4 | Lập ma trận RACI | Done | 3,00 | 0,67 | 5,25 (Hiếu) | 0,57 | **4** |
| 1.1.5 | #5 | Soạn quy trình kiểm soát thay đổi | Done | 3,00 | 0,67 | 4,50 (Huyền) | 0,67 | **5** |
| 1.2.1 | #6 | Xây dựng màn hình nhập và chỉnh kế hoạch | In Progress | 36,00 | 5,33 | 27,75 (Cả 5 TV) | 1,30 | **10** |
| 1.2.2 | #7 | Tích hợp gợi ý AI và xếp phiên học | Todo | 50,00 | 8,00 | 27,75 (Cả 5 TV) | 1,80 | **13** |
| 1.2.3 | #8 | Theo dõi tiến độ và lập lại lịch | Todo | 30,00 | 5,33 | 27,75 (Cả 5 TV) | 1,08 | **8** |
| 1.3.1 | #9 | Chạy nghiệm thu NT-01 đến NT-05 | Todo | 30,00 | 4,67 | 27,75 (Cả 5 TV) | 1,08 | **8** |
| 1.3.2 | #10 | Tổng hợp báo cáo và hướng dẫn chạy demo | Todo | 24,00 | 4,00 | 27,75 (Cả 5 TV) | 0,86 | **7** |

> **Lưu ý:** Không tự ý xóa gói WBS In-Scope và không chia $E$ cho 8 giờ/ngày. Nếu tuần thực hiện trùng lịch thi làm giảm quỹ giờ cá nhân, thời lượng $D$ phải được giãn thêm tương ứng.

---

## 2. Sơ Đồ Mạng PDM & Bảng Tính Đường Găng (CPM)

### 2.1. Quan hệ phụ thuộc (PDM)
Kế thừa trực tiếp từ cột `Depends on` trong `02_bang_anh_xa_wbs_issues.md` (mặc định quan hệ **FS — Finish-to-Start**):
- `#1` $\rightarrow$ `#2`
- `#2` $\rightarrow$ `#3` $\rightarrow$ `#4` $\rightarrow$ `#5` (nhánh tài liệu quản trị)
- `#2` $\rightarrow$ `#6` $\rightarrow$ `#7` $\rightarrow$ `#8` $\rightarrow$ `#9` $\rightarrow$ `#10` (nhánh phát triển & nghiệm thu sản phẩm)

### 2.2. Bảng tính CPM (Đơn vị: Ngày lịch)

| Issue | Tiền nhiệm (FS) | $D$ | $ES$ | $EF$ | $LS$ | $LF$ | $TF$ | $FF$ | Đường găng |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| #1 | — | 7 | 0 | 7 | 0 | 7 | 0 | 0 | **Có** |
| #2 | #1 | 5 | 7 | 12 | 7 | 12 | 0 | 0 | **Có** |
| #3 | #2 | 5 | 12 | 17 | 44 | 49 | 32 | 0 | Không |
| #4 | #3 | 4 | 17 | 21 | 49 | 53 | 32 | 0 | Không |
| #5 | #2, #3, #4 | 5 | 21 | 26 | 53 | 58 | 32 | 32 | Không |
| #6 | #2 | 10 | 12 | 22 | 12 | 22 | 0 | 0 | **Có** |
| #7 | #2, #6 | 13 | 22 | 35 | 22 | 35 | 0 | 0 | **Có** |
| #8 | #6, #7 | 8 | 35 | 43 | 35 | 43 | 0 | 0 | **Có** |
| #9 | #6, #7, #8 | 8 | 43 | 51 | 43 | 51 | 0 | 0 | **Có** |
| #10 | #9 | 7 | 51 | 58 | 51 | 58 | 0 | 0 | **Có** |

### 2.3. Trả lời 2 câu hỏi cốt lõi
1. **Dự án cần ít nhất bao nhiêu ngày lịch?**  
   - Toàn dự án cần tối thiểu **58 ngày lịch**.  
   - Riêng phần còn lại chưa hoàn thành (`#6–#10`) cần tối thiểu **46 ngày lịch** (tính từ ngày bắt đầu lại `21/12/2026`).
2. **Chuỗi công việc nào không được phép trễ (Đường găng)?**  
   - Chuỗi đường găng: **`#1 → #2 → #6 → #7 → #8 → #9 → #10`** (với $TF = 0$). Bất kỳ sự chậm trễ nào ở `#6, #7, #8, #9, #10` đều đẩy ngày kết thúc dự án lùi tương ứng.

---

## 3. Đánh Giá PERT–CPM (Z-score) & Phương Án Nén Tiến Độ

### 3.1. Tính xác suất hoàn thành đúng hạn (Z-score)
- Độ lệch chuẩn hợp nhất phần còn lại (`#6–#10`): $\sigma_{\text{tổng}} = \sqrt{158,67} = 12,60\text{ giờ} \approx 3,18\text{ ngày lịch}$ (quy đổi theo quỹ 27,75 h/tuần).
- **So với mốc gốc 27/12/2026 (còn 7 ngày):** Không khả thi ($46 > 7$ ngày, $Z < 0$, xác suất $\approx 0\%$).
- **So với lịch đề xuất 8 tuần (21/12/2026 – 14/02/2027 = 56 ngày):**
  $$Z = \frac{56 - 46}{3,18} \approx +3,14 \implies P(\text{đúng hạn}) > 99,9\%$$

### 3.2. Phương án Nén tiến độ (Trả lời câu hỏi cốt lõi số 3)
Khi cần rút ngắn tiến độ mà **không xóa gói WBS**, nhóm áp dụng **Fast Tracking** (cho các gói trên đường găng chạy gối đầu bằng dữ liệu mẫu):
1. **`#6` & `#7` (SS + Lag 3 ngày):** Tiên dựng dịch vụ Express + OpenAI API bằng dữ liệu JSON mẫu song song lúc Hiếu hoàn thiện form `#6` $\rightarrow$ rút ngắn **~7 ngày**.
2. **`#7` & `#8` (SS + Lag 4 ngày):** Vy dựng lưu trạng thái SQLite bằng lịch mẫu song song lúc Tiên hoàn thiện thuật toán `#7` $\rightarrow$ rút ngắn **~4 ngày**.
3. **`#9` & `#10` (SS + Lag 2 ngày):** Quang và Vy soạn khung báo cáo và slide song song lúc chạy nghiệm thu `#9` $\rightarrow$ rút ngắn **~5 ngày**.
- **Kết quả sau nén:** Phần còn lại `#6–#10` rút từ **46 ngày** xuống còn **~30 ngày** (toàn dự án còn **~42 ngày**).  
- **Rủi ro đánh đổi:** Nếu cấu trúc dữ liệu đầu ra của `#6` hoặc `#7` thay đổi khi tích hợp thật, `#7` và `#8` phải sửa lại mã nối luồng.

---

## 4. Đồng Bộ Schedule Baseline Lên GitHub Projects

Để đảm bảo nguyên tắc **"Mọi ngày Start Date / Target Date trên GitHub Projects phải khớp với bảng tính CPM"**, nhóm cập nhật lại ngày cho 5 Issue còn lại (`#6–#10`, tính từ `21/12/2026` theo lịch CPM chuẩn không nén):

| Issue | Tên gói công việc | Start Date mới | Target Date mới | Duration ($D$) |
|---|---|---|---|---:|
| #1–#5 | Các gói khởi tạo & phạm vi (Done) | 30/11/2026 | 06/12/2026 | Giữ nguyên |
| #6 | Xây dựng màn hình nhập và chỉnh kế hoạch | **21/12/2026** | **30/12/2026** | 10 ngày |
| #7 | Tích hợp gợi ý AI và xếp phiên học | **31/12/2026** | **12/01/2027** | 13 ngày |
| #8 | Theo dõi tiến độ và lập lại lịch | **13/01/2027** | **20/01/2027** | 8 ngày |
| #9 | Chạy nghiệm thu NT-01 đến NT-05 | **21/01/2027** | **28/01/2027** | 8 ngày |
| #10 | Tổng hợp báo cáo và hướng dẫn chạy demo | **29/01/2027** | **04/02/2027** | 7 ngày |

> **Việc cần làm ngay trên GitHub Projects:** Vào Project #5 (View Roadmap), cập nhật `Start Date` và `Target Date` của `#6–#10` khớp đúng bảng trên, sau đó chụp ảnh Roadmap lưu vào thư mục `04-lich-bieu-cpm/images/` để hoàn tất minh chứng.
