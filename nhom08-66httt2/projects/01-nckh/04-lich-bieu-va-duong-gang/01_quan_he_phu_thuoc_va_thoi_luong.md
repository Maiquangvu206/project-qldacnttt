# Quy Đổi Thời Lượng và Quan Hệ Phụ Thuộc PDM (Task 04)

- **Nhóm:** `nhom08-66httt2` · **Người phụ trách:** Lê Thị Thu Huyền (`huyenthule` – BA)
- **Phạm vi:** 100% các gói WBS Cấp 3 In-Scope (`#1–#10`). Gói `#11` (CR-01 đồng bộ Google Calendar) đã đóng với trạng thái `Not planned` ngày 13/12/2026 (`out-of-scope`), không đưa vào lịch biểu thực thi.
- **Cơ sở đối chiếu:** [WBS và Từ điển WBS](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [RACI](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md), [Ma trận WBS–Issues](../02-github-projects/02_bang_anh_xa_wbs_issues.md), [Cơ cấu & Quỹ giờ](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md), [Bảng PERT](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) và [Cân bằng nguồn lực](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md).

---

## 1. Quy ước lịch làm việc & Công thức quy đổi

### 1.1. Mốc thời gian và quỹ giờ hữu ích thực tế
- **Ngày bắt đầu dự án (kế hoạch gốc):** `30/11/2026` (khung gốc 4 tuần đến `27/12/2026`, tổng quỹ `111,00` giờ hữu ích; nhánh `#1–#5` đã hoàn tất).
- **Giai đoạn điều chỉnh phần còn lại (`#6–#10`):** bắt đầu từ `21/12/2026` (phương án 8 tuần `T1–T8` đến `14/02/2027`, tổng quỹ `222,00` giờ hữu ích).
- **Hệ số tập trung ($\text{Focus Factor}$):** `0,75` (trừ `25%` thời gian cho gián đoạn và chuyển ngữ cảnh giữa các đầu việc).

| Thành viên | Tài khoản GitHub | Vai trò chính | Giờ rảnh/tuần (h/w) | Focus Factor | Quỹ khả dụng/tuần (h/w) | Quỹ 4 tuần gốc (h) | Quỹ 8 tuần T1–T8 (h) |
|---|---|---|---:|---:|---:|---:|---:|
| Vũ Mai Quang | `Maiquangvu206` | PM | 6 | 0,75 | **4,50** | 18,00 | 36,00 |
| Lê Thị Thu Huyền | `huyenthule` | BA | 6 | 0,75 | **4,50** | 18,00 | 36,00 |
| Đỗ Minh Tiên | `DoMinhTien21` | AI / Backend | 10 | 0,75 | **7,50** | 30,00 | 60,00 |
| Đỗ Minh Hiếu | `hieuhayho1204` | Frontend / QA | 7 | 0,75 | **5,25** | 21,00 | 42,00 |
| Phan Hoàng Lê Vy | `phanhoanglevy` | Dev / QA | 8 | 0,75 | **6,00** | 24,00 | 48,00 |
| **Tổng cả nhóm** | | **5 thành viên** | **37** | **0,75** | **27,75** | **111,00** | **222,00** |

> **Lưu ý tuần thi và biến động lịch cá nhân:** Theo quy ước tại Task 03, ngày `17/12/2026` cả 5 thành viên đã xác nhận giữ được tổng quỹ `27,75 giờ/tuần` cho 8 tuần `T1–T8` sau khi trừ lịch học, thi và nghỉ Tết. Nếu trong tuần thi có thành viên giảm `2` giờ rảnh, quỹ hữu ích tuần đó giảm tương ứng `1,50` giờ (`2 × 0,75`) và thời lượng $D$ của gói đang chạy phải được tính lại và giãn mốc kịp thời.

### 1.2. Công thức quy đổi chuẩn Effort $\rightarrow$ Duration
Không chia $E$ cho chuẩn hành chính `8 giờ/ngày` vì nhóm làm việc bán thời gian song song với lịch học. Áp dụng công thức chuẩn dựa trên quỹ giờ khả dụng thực tế:

$$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum (\text{Giờ khả dụng/tuần của các TV tham gia})}, \qquad \text{Duration (ngày)} = \lceil \text{Duration (tuần)} \times 7 \rceil$$

- Các gói **1.1.1–1.1.5 (`#1–#5`)**: do từng cá nhân phụ trách chính đảm nhiệm, mẫu số là quỹ khả dụng/tuần của đúng thành viên đó.
- Các gói **1.2.1–1.3.2 (`#6–#10`)**: thực hiện theo cơ chế phối hợp hỗ trợ của cả 5 thành viên (theo bảng RACI điều chỉnh ngày `17/12/2026` và phân bổ Task 03), mẫu số là tổng quỹ khả dụng cả nhóm `27,75 giờ/tuần`.

---

## 2. Bảng ánh xạ đầy đủ 100% gói WBS Cấp 3 In-Scope (`#1–#10`)

| Mã WBS | Issue | Tên gói công việc | Phụ trách (R) | Effort E (h) | Quỹ khả dụng/tuần (h/w) | Duration D (ngày) | Predecessors & Loại (FS/SS/FF, Lag) | Lý do phụ thuộc kỹ thuật |
|---|---|---|---|---:|---:|---:|---|---|
| 1.1.1 | [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | Viết tổng quan và mục tiêu SMART | Quang (`Maiquangvu206`) | 4,00 | 4,50 | **7** | — | Gói khởi đầu dự án (`4,00 / 4,50 × 7 = 6,22 → 7d`); chốt bài toán sinh viên mất giờ rảnh và 3 mốc SMART làm đầu vào cho toàn bộ các gói sau. |
| 1.1.2 | [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | Chốt phạm vi web demo và tiêu chí nghiệm thu | Tiên (`DoMinhTien21`) | 5,00 | 7,50 | **5** | `#1 (FS)` | Cần mục tiêu SMART và tình huống nghiệp vụ từ `#1` hoàn tất (`FS`) để khóa phạm vi web demo và định nghĩa 5 ca `NT-01–NT-05` (`5,00 / 7,50 × 7 = 4,67 → 5d`). |
| 1.1.3 | [#3](https://github.com/Maiquangvu206/project-qldacnttt/issues/3) | Lập cây và từ điển WBS | Vy (`phanhoanglevy`) | 4,00 | 6,00 | **5** | `#2 (FS)` | Chỉ phân rã đầy đủ 3 cấp và mô tả đầu ra 10 gói sau khi `#2` chốt ranh giới In-Scope/Out-of-Scope (`4,00 / 6,00 × 7 = 4,67 → 5d`). |
| 1.1.4 | [#4](https://github.com/Maiquangvu206/project-qldacnttt/issues/4) | Lập ma trận RACI | Hiếu (`hieuhayho1204`) | 3,00 | 5,25 | **4** | `#3 (FS)` | Cần danh sách 10 mã WBS cấp 3 chuẩn hóa từ `#3` để phân vai `R/A/C/I` cho 5 thành viên (`3,00 / 5,25 × 7 = 4,00 → 4d`). |
| 1.1.5 | [#5](https://github.com/Maiquangvu206/project-qldacnttt/issues/5) | Soạn quy trình kiểm soát thay đổi | Huyền (`huyenthule`) | 3,00 | 4,50 | **5** | `#2 (FS), #3 (FS), #4 (FS)` | Phiếu thay đổi (CR-01) cần tham chiếu phạm vi/tiêu chí `#2`, mã WBS chịu tác động ở `#3` và người duyệt theo RACI ở `#4` (`3,00 / 4,50 × 7 = 4,67 → 5d`). |
| 1.2.1 | [#6](https://github.com/Maiquangvu206/project-qldacnttt/issues/6) | Xây dựng màn hình nhập và chỉnh kế hoạch | Hiếu (`hieuhayho1204`) | 36,00 | 27,75 | **10** | `#2 (FS)` | Giao diện React/Vite nhập mục tiêu, hạn, ưu tiên, giờ rảnh và sửa phiên chỉ khởi tạo theo đúng luồng chính và giới hạn đã chốt tại `#2` (`36,00 / 27,75 × 7 = 9,08 → 10d`). |
| 1.2.2 | [#7](https://github.com/Maiquangvu206/project-qldacnttt/issues/7) | Tích hợp gợi ý AI và xếp phiên học | Tiên (`DoMinhTien21`) | 50,00 | 27,75 | **13** | `#2 (FS), #6 (SS + 3d), #6 (FF + 2d)` | Tuân thủ quy tắc xếp lịch/`NT-02`/`NT-04` từ `#2`; khởi động Express + OpenAI API (`gpt-5-mini`) bằng JSON mẫu sau `#6` 3 ngày (`SS + 3d`) và chỉ đóng khi nối xong 3 mẫu nhập thật từ `#6` (`FF + 2d`) (`50,00 / 27,75 × 7 = 12,61 → 13d`). |
| 1.2.3 | [#8](https://github.com/Maiquangvu206/project-qldacnttt/issues/8) | Theo dõi tiến độ và lập lại lịch | Vy (`phanhoanglevy`) | 30,00 | 27,75 | **8** | `#7 (SS + 4d)` | Dựng bảng `tasks`, `sessions`, `availability` trên SQLite bằng lịch giả lập sau `#7` 4 ngày (`SS + 4d`); phần kiểm tra tích hợp cuối phụ thuộc kết quả xếp lịch từ `#7` để đảm bảo `NT-03` không ghi đè việc đã xong (`30,00 / 27,75 × 7 = 7,57 → 8d`). |
| 1.3.1 | [#9](https://github.com/Maiquangvu206/project-qldacnttt/issues/9) | Chạy nghiệm thu NT-01 đến NT-05 | Vy (`phanhoanglevy`) | 30,00 | 27,75 | **8** | `#6 (FS), #7 (FS), #8 (FS)` | Kiểm thử tích hợp toàn luồng bằng Vitest và Playwright trên 5 ca `NT-01–NT-05` chỉ chốt kết quả sau khi `#6` (UI), `#7` (AI + xếp lịch) và `#8` (lưu tiến độ) hoàn tất (`FS`) (`30,00 / 27,75 × 7 = 7,57 → 8d`). |
| 1.3.2 | [#10](https://github.com/Maiquangvu206/project-qldacnttt/issues/10) | Tổng hợp báo cáo và hướng dẫn chạy demo | Vy (`phanhoanglevy`) | 24,00 | 27,75 | **7** | `#9 (SS + 2d), #9 (FF + 2d)` | Dựng khung báo cáo, hướng dẫn cài đặt `npm`/SQLite và slide song song sau `#9` 2 ngày (`SS + 2d`); chỉ chốt kết luận và diễn tập bàn giao sau khi `#9` có phiếu nghiệm thu đầy đủ (`FF + 2d`) (`24,00 / 27,75 × 7 = 6,05 → 7d`). |

### 2.1. Kiểm tra tính toàn vẹn đồ thị phụ thuộc (DAG)
- **Không có nút mồ côi (No Orphan Nodes):** `#1` là nút gốc khởi đầu; mọi gói từ `#2` đến `#10` đều có ít nhất một tiền nhiệm trực tiếp; nhánh quản trị phạm vi hội tụ tại `#5` (đã hoàn tất ngày `06/12/2026`), nhánh phát triển và kiểm thử hội tụ tại `#10`.
- **Không có vòng lặp (Strict DAG):** Mọi cạnh phụ thuộc đều có hướng tăng dần theo thứ tự tô-pô (`#1 → #2 → #3 → #4 → #5` và `#2 → #6 → #7 → #8 → #9 → #10`), đảm bảo đồ thị không chu trình để tính toán lịch biểu CPM.

```mermaid
flowchart LR
    I1["#1 (7d)"] -->|FS| I2["#2 (5d)"]
    I2 -->|FS| I3["#3 (5d)"]
    I3 -->|FS| I4["#4 (4d)"]
    I2 -->|FS| I5["#5 (5d)"]
    I3 -->|FS| I5
    I4 -->|FS| I5
    I2 -->|FS| I6["#6 (10d)"]
    I2 -->|FS| I7["#7 (13d)"]
    I6 -->|"SS + 3d / FF + 2d"| I7
    I7 -->|"SS + 4d"| I8["#8 (8d)"]
    I6 -->|FS| I9["#9 (8d)"]
    I7 -->|FS| I9
    I8 -->|FS| I9
    I9 -->|"SS + 2d / FF + 2d"| I10["#10 (7d)"]
```

### 2.2. Giải trình kỹ thuật các cặp chạy song song (Fast Tracking)
1. **Cặp `#6 ↔ #7` (`SS + 3d`, kèm ràng buộc `FF + 2d`):**
   - Trong `3` ngày đầu của `#6`, Hiếu chốt cấu trúc trường dữ liệu đầu vào (mục tiêu, hạn, mức ưu tiên, khung giờ rảnh) và dựng form React.
   - Từ ngày thứ 4 (`SS + 3d`), Tiên khởi động `#7` bằng bộ **JSON đầu vào mẫu** và phản hồi mô phỏng `gpt-5-mini` để thiết kế tuyến `POST /api/plan` trên Express và thuật toán xếp lịch TypeScript mà không phải chờ hoàn thiện toàn bộ UI.
   - Ràng buộc `FF + 2d` đảm bảo `#7` chỉ kết thúc sau khi `#6` hoàn thành và bàn giao đủ **3 mẫu nhập** (hợp lệ, thiếu hạn, sai khung giờ) để nối luồng thật.
2. **Cặp `#7 ↔ #8` (`SS + 4d`):**
   - Sau khi `#7` chạy được `4` ngày để ổn định cấu trúc đối tượng phiên học (mã nhiệm vụ, thời gian bắt đầu/kết thúc, danh sách việc chưa xếp), Vy bắt đầu `#8` (`SS + 4d`) bằng **lịch giả lập** để dựng 3 bảng SQLite (`tasks`, `sessions`, `availability`), lưu trạng thái hoàn thành và thử nghiệm logic lập lại lịch cho phần việc chưa xong (`NT-03`).
   - Khi `#7` xuất ra kết quả xếp lịch thật, `#8` tiếp nhận để ghép nối đầu cuối trước khi bàn giao sang `#9`.
3. **Cặp `#9 ↔ #10` (`SS + 2d`, kèm ràng buộc `FF + 2d`):**
   - Sau `2` ngày đầu `#9` chuẩn bị và gắn nhãn 5 bộ dữ liệu thử (`NT-01–NT-05`) và chạy lượt đầu, nhóm soạn sẵn khung báo cáo NCKH, tài liệu cài đặt `npm`/SQLite và khung slide ở `#10` (`SS + 2d`).
   - Ràng buộc `FF + 2d` giữ cho `#10` chỉ được chốt số liệu kết luận `Đạt/Chưa đạt`, cập nhật ảnh/log lỗi và diễn tập chạy demo trên máy thứ hai sau khi `#9` kết thúc toàn bộ kiểm thử hồi quy.
