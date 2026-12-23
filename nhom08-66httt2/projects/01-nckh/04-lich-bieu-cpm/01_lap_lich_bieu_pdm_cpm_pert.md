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

### 2.1. Liên kết logic các Task song song (PDM)
Kế thừa từ `02_bang_anh_xa_wbs_issues.md` và `03_danh_gia_va_can_bang_nguon_luc.md`, các gói việc không chạy tuần tự cứng nhắc mà **gối đầu song song có điều kiện bàn giao logic**:

- **Nhánh quản trị (`#1 → #2 → #3 → #4 → #5`):** Chạy tuần tự `FS` (Finish-to-Start), đã hoàn tất (`Done`).
- **Song song `#6` & `#7` (`SS + Lag 3 ngày`, ràng buộc `FF + Lag 2 ngày`):**
  - *Logic:* Hiếu làm form `#6` trước 3 ngày để chốt cấu trúc dữ liệu đầu vào; Tiên bắt đầu `#7` song song bằng **dữ liệu JSON mẫu** và dựng dịch vụ Express + OpenAI API. Chỉ nối luồng thật khi `#6` bàn giao 3 mẫu nhập.
- **Song song `#7` & `#8` (`SS + Lag 4 ngày`, ràng buộc `FF + Lag 2 ngày`):**
  - *Logic:* Vy dựng lưu trữ trạng thái trên **SQLite bằng lịch mẫu** song song với lúc Tiên hoàn thiện thuật toán `#7`. Chỉ kiểm tra lại tính đúng đắn của lịch mới khi `#7` bàn giao kết quả xếp lịch.
- **Song song `#9` & `#10` (`SS + Lag 2 ngày`, ràng buộc `FF + Lag 2 ngày`):**
  - *Logic:* Quang và Vy soạn khung báo cáo NCKH, hướng dẫn chạy demo và slide `#10` song song với quá trình Hiếu/Vy chạy 5 ca nghiệm thu `NT-01–NT-05` ở `#9`. Chỉ chốt kết luận đạt/chưa đạt sau khi `#9` kết thúc.

```mermaid
flowchart LR
    I1["#1 (7d)"] -->|FS| I2["#2 (5d)"]
    I2 -->|FS| I3["#3 (5d)"]
    I3 -->|FS| I4["#4 (4d)"]
    I4 -->|FS| I5["#5 (5d)"]
    I2 -->|FS| I6["#6 Frontend (10d)"]
    I6 -->|"SS + 3d (JSON mẫu)"| I7["#7 AI & Xếp lịch (13d)"]
    I7 -->|"SS + 4d (SQLite mẫu)"| I8["#8 Tiến độ (8d)"]
    I8 -->|FS| I9["#9 Nghiệm thu NT (8d)"]
    I9 -->|"SS + 2d (Khung báo cáo)"| I10["#10 Báo cáo & Slide (7d)"]
```

### 2.2. Bảng tính CPM có Task song song (Đơn vị: Ngày lịch)

| Issue | Tiền nhiệm & Liên kết PDM | $D$ | $ES$ | $EF$ | $LS$ | $LF$ | $TF$ | Đường găng |
|---|---|---:|---:|---:|---:|---:|---:|---|
| #1 | — | 7 | 0 | 7 | 0 | 7 | 0 | **Có** |
| #2 | #1 (`FS`) | 5 | 7 | 12 | 7 | 12 | 0 | **Có** |
| #3 | #2 (`FS`) | 5 | 12 | 17 | 28 | 33 | 16 | Không |
| #4 | #3 (`FS`) | 4 | 17 | 21 | 33 | 37 | 16 | Không |
| #5 | #2, #3, #4 (`FS`) | 5 | 21 | 26 | 37 | 42 | 16 | Không |
| #6 | #2 (`FS`) | 10 | 12 | 22 | 12 | 22 | 0 | **Có** |
| #7 | #6 (`SS + 3d`) | 13 | 15 | 28 | 15 | 28 | 0 | **Có** |
| #8 | #7 (`SS + 4d`) | 8 | 19 | 27 | 21 | 29 | 2 | Không |
| #9 | #7 (`FS`), #8 (`FS`) | 8 | 28 | 36 | 28 | 36 | 0 | **Có** |
| #10 | #9 (`SS + 2d`), #9 (`FF + 2d`) | 7 | 30 | 37 | 31 | 38 | 0 | **Có** |

### 2.3. Trả lời 2 câu hỏi cốt lõi
1. **Dự án cần ít nhất bao nhiêu ngày lịch?**  
   - Với mô hình có **task song song gối đầu**, toàn dự án cần tối thiểu **38 ngày lịch** (so với 58 ngày nếu làm tuần tự).  
   - Riêng phần còn lại chưa hoàn thành (`#6–#10`) cần tối thiểu **26–30 ngày lịch** (tính từ ngày `21/12/2026`).
2. **Chuỗi công việc nào không được phép trễ (Đường găng)?**  
   - Chuỗi đường găng: **`#1 → #2 → #6 → #7 → #9 → #10`** (với $TF = 0$). `#8` có $TF = 2$ ngày dự trữ nhờ chạy song song với `#7`.

---

## 3. Đánh Giá PERT–CPM (Z-score) & Phương Án Nén Tiến Độ

### 3.1. Tính xác suất hoàn thành đúng hạn (Z-score)
- Độ lệch chuẩn hợp nhất phần còn lại (`#6–#10`): $\sigma_{\text{tổng}} = \sqrt{158,67} = 12,60\text{ giờ} \approx 3,18\text{ ngày lịch}$ (quy đổi theo quỹ 27,75 h/tuần).
- **So với mốc gốc 27/12/2026 (còn 7 ngày):** Không khả thi ($26 > 7$ ngày, $Z < 0$, xác suất $\approx 0\%$).
- **So với lịch đề xuất 8 tuần (21/12/2026 – 14/02/2027 = 56 ngày):**
  $$Z = \frac{56 - 26}{3,18} \approx +9,43 \implies P(\text{đúng hạn}) > 99,9\%$$

### 3.2. Phương án Nén tiến độ (Trả lời câu hỏi cốt lõi số 3)
Nhóm đã áp dụng **Fast Tracking** (cho các gói `#6 ↔ #7`, `#7 ↔ #8`, `#9 ↔ #10` chạy gối đầu bằng dữ liệu mẫu như mục 2.1), giúp rút ngắn phần còn lại từ **46 ngày** xuống còn **26–30 ngày**.  
- **Rủi ro đánh đổi:** Nếu cấu trúc dữ liệu đầu ra của `#6` hoặc `#7` thay đổi khi tích hợp thật, `#7` và `#8` phải sửa lại mã nối luồng.

---

## 4. Đồng Bộ Schedule Baseline Lên GitHub Projects

Bảng `Start Date` và `Target Date` trên GitHub Projects (Roadmap) khớp với lịch CPM có task song song (bắt đầu từ `21/12/2026`):

| Issue | Tên gói công việc | Start Date | Target Date | Ghi chú song song |
|---|---|---|---|---|
| #1–#5 | Các gói khởi tạo & phạm vi (Done) | 30/11/2026 | 06/12/2026 | Giữ nguyên |
| #6 | Xây dựng màn hình nhập và chỉnh kế hoạch | **21/12/2026** | **30/12/2026** | Chốt form & 3 mẫu nhập |
| #7 | Tích hợp gợi ý AI và xếp phiên học | **24/12/2026** | **05/01/2027** | Gối đầu `SS + 3d` với `#6` |
| #8 | Theo dõi tiến độ và lập lại lịch | **28/12/2026** | **04/01/2027** | Gối đầu `SS + 4d` với `#7` |
| #9 | Chạy nghiệm thu NT-01 đến NT-05 | **06/01/2027** | **13/01/2027** | Chạy sau khi `#7, #8` xong |
| #10 | Tổng hợp báo cáo và hướng dẫn chạy demo | **08/01/2027** | **15/01/2027** | Gối đầu `SS + 2d` với `#9` |
