# Biểu Đồ Gantt Chuẩn Hóa & Tối Ưu Nén Tiến Độ (Task 04)

- **Nhóm:** `nhom08-66httt2` · **Người phụ trách (Phần 1 & Phần 2):** Đỗ Minh Hiếu (`hieuhayho1204` – Frontend / QA)
- **Phạm vi:** 100% các gói WBS Cấp 3 In-Scope (`#1–#10`). Gói `#11` (`CR-01` đồng bộ Google Calendar) đã đóng (`out-of-scope`), không đưa vào biểu đồ Gantt.
- **Đầu vào kế thừa:** [Quy đổi thời lượng & PDM](./01_quan_he_phu_thuoc_va_thoi_luong.md), [Mạng công việc & CPM](./02_mang_cong_viec_va_duong_gang_cpm.md), [Bảng PERT](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), [Đánh giá & cân bằng nguồn lực](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) và [Dự toán chi phí & hạ tầng](../03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md).

---

## Phần 1 — Biểu đồ Gantt chuẩn hóa (`mermaid gantt`)

### 1.1. Bảng ánh xạ mốc thời gian từ kết quả CPM

Quy ước trục thời gian chuẩn hóa: mốc khởi đầu dự án $t = 0$ tại ngày **`2026-11-30`** (kế hoạch gốc). Mỗi gói lấy đúng **`ES`** (Start Date $= \text{2026-11-30} + ES$) và **Duration $D$** (ngày lịch) từ [bảng tính CPM](./02_mang_cong_viec_va_duong_gang_cpm.md). Tổng chiều dài đường găng là **$D_{\text{CP}} = 38$ ngày lịch** (kết thúc tại `2027-01-07`).

| WBS | Issue | Tên gói công việc | Phụ trách (R) | $ES$–$EF$ (CPM) | Start Date | Duration | $TF$ (ngày) | Đường găng (`crit`) |
|---|---|---|---|---:|---|---:|---:|---|
| 1.1.1 | `#1` | Viết tổng quan và mục tiêu SMART | Quang | `0 – 7` | `2026-11-30` | `7d` | 0 | **Có (`crit`)** |
| 1.1.2 | `#2` | Chốt phạm vi web demo và tiêu chí nghiệm thu | Tiên | `7 – 12` | `2026-12-07` | `5d` | 0 | **Có (`crit`)** |
| 1.1.3 | `#3` | Lập cây và từ điển WBS | Vy | `12 – 17` | `2026-12-12` | `5d` | 12 | Không |
| 1.1.4 | `#4` | Lập ma trận RACI | Hiếu | `17 – 21` | `2026-12-17` | `4d` | 12 | Không |
| 1.1.5 | `#5` | Soạn quy trình kiểm soát thay đổi | Huyền | `21 – 26` | `2026-12-21` | `5d` | 12 | Không |
| 1.2.1 | `#6` | Xây dựng màn hình nhập và chỉnh kế hoạch | Hiếu | `12 – 22` | `2026-12-12` | `10d` | 0 | **Có (`crit`)** |
| 1.2.2 | `#7` | Tích hợp gợi ý AI và xếp phiên học | Tiên | `15 – 28` | `2026-12-15` | `13d` | 0 | **Có (`crit`)** |
| 1.2.3 | `#8` | Theo dõi tiến độ và lập lại lịch | Vy | `19 – 27` | `2026-12-19` | `8d` | 1 | Không |
| 1.3.1 | `#9` | Chạy nghiệm thu NT-01 đến NT-05 | Vy | `28 – 36` | `2026-12-28` | `8d` | 0 | **Có (`crit`)** |
| 1.3.2 | `#10` | Tổng hợp báo cáo và hướng dẫn chạy demo | Vy | `31 – 38` | `2026-12-31` | `7d` | 0 | **Có (`crit`)** |

> **Liên hệ với phương án 8 tuần (`21/12/2026 – 14/02/2027`):** Gói `#1–#5` đã hoàn tất đầu ra. Phần còn lại `#6–#10` có tổng chiều dài CPM là **`26` ngày lịch** (từ $t = 12$ đến $t = 38$). Nếu dời điểm khởi động phần còn lại sang `21/12/2026` theo [lịch đề xuất Task 03](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) có tính hệ số giãn tuần, toàn bộ `#6–#10` vẫn nằm gọn trong quỹ 56 ngày (`T1–T8`, $Z = +10,42$).

### 1.2. Biểu đồ Gantt chuẩn hóa

```mermaid
gantt
    title Bieu do Gantt chuan hoa CPM - Nhom 08 (t = 0 tai 2026-11-30, D_CP = 38 ngay)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section 1.1 Xac dinh va kiem soat pham vi
    1.1.1 (#1) Tong quan va muc tieu SMART         :crit, t1, 2026-11-30, 7d
    1.1.2 (#2) Pham vi web demo va tieu chi NT     :crit, t2, 2026-12-07, 5d
    1.1.3 (#3) Cay va tu dien WBS                  :t3, 2026-12-12, 5d
    1.1.4 (#4) Ma tran RACI                        :t4, 2026-12-17, 4d
    1.1.5 (#5) Quy trinh kiem soat thay doi CR-01  :t5, 2026-12-21, 5d

    section 1.2 Thiet ke va xay dung web demo
    1.2.1 (#6) Man hinh nhap va chinh ke hoach     :crit, t6, 2026-12-12, 10d
    1.2.2 (#7) Tich hop goi y AI va xep phien hoc  :crit, t7, 2026-12-15, 13d
    1.2.3 (#8) Theo doi tien do va lap lai lich    :t8, 2026-12-19, 8d

    section 1.3 Kiem thu va ban giao
    1.3.1 (#9) Chay nghiem thu NT-01 den NT-05     :crit, t9, 2026-12-28, 8d
    1.3.2 (#10) Tong hop bao cao va huong dan demo :crit, t10, 2026-12-31, 7d
```

---

## Phần 2 — Bài toán giả lập nén tiến độ (Schedule Compression Scenario)

### 2.1. Giả định sự cố và tác động lên đường găng

- **Gói găng giả lập trễ:** Gói **`#7` (1.2.2 — Tích hợp gợi ý AI và xếp phiên học)** là gói kỹ thuật có độ bất định cao nhất trên đường găng ($\sigma = 8,00\text{ giờ công}$, $\sigma_D = 2,02\text{ ngày lịch}$, chiếm `49,15%` phương sai nhánh găng còn lại).
- **Kịch bản trễ:** Giả định `#7` bị **trễ 7 ngày** (do xử lý lỗi phản hồi JSON của `gpt-5-mini` và tinh chỉnh thuật toán xếp lịch cho trường hợp thiếu giờ `NT-02` / hết thời gian chờ `NT-04`), làm mốc hoàn thành sớm `EF_7` dịch từ ngày `28` sang ngày **`35`** (`D_7'` tăng từ `13` lên `20` ngày với `ES_7 = 15`).
- **Hệ quả lan truyền trên mạng CPM:**
  - `#8` (`1.2.3`, phụ thuộc `#7 (SS + 4d)`): `ES_8 = 19, EF_8 = 27` không đổi (hoặc nếu trễ khởi đầu 7 ngày thì `ES_8 = 26, EF_8 = 34`, vẫn `< 35`).
  - `#9` (`1.3.1`, phụ thuộc `FS` từ `#6, #7, #8`): bị đẩy `ES_9` từ `28` lên `max(22, 35, 27) = 35` $\implies EF_9' = 35 + 8 = \mathbf{43}$.
  - `#10` (`1.3.2`, phụ thuộc `SS + 2d` và `FF + 2d` từ `#9`): `ES_10' = max(35 + 2, 43 + 2 - 7) = 38` $\implies EF_10' = 38 + 7 = \mathbf{45}$.
  - **Tổng thời lượng dự án tăng từ $38$ ngày lên $45$ ngày** (**trễ 7 ngày**; nhánh `#6–#10` tăng từ `26` lên `33` ngày). Mục tiêu nén tiến độ là thu hồi tối đa `7` ngày bị trễ này.

---

### 2.2. Thiết kế Phương án 1 — Fast Tracking (Chồng lấn song song có kiểm soát)

- **Nguyên tắc:** Không tăng tổng giờ công hay chi phí thuê ngoài, điều chỉnh quan hệ phụ thuộc trên các gói găng phía sau (`#7 → #9 → #10`) từ tuần tự `FS` sang gối đầu có kiểm soát:
  1. **Gối đầu `#7 ↔ #9` (rút 4 ngày):** Thay vì đợi `#7` đóng hoàn toàn (`EF_7' = 35`) mới bắt đầu `#9` (`FS`), chuyển cạnh `#7 → #9` sang **`SS + 16d` kèm `FF + 2d`** (tức `#9` khởi động tại `t = 31`, sớm hơn `4 ngày` so với `t = 35`). Trong `4` ngày cuối của `#7`, Vy và Hiếu dùng dữ liệu chuẩn `NT-01..05` viết sẵn bộ kiểm thử Vitest/Playwright và chạy trước các ca giao diện `#6` + lưu trữ SQLite `#8`; sau khi `#7` chốt bản tích hợp tại `t = 35`, `#9` cần thêm tối thiểu `2 ngày` (`FF + 2d`) và hoàn tất đúng `D_9 = 8d` tại **`EF_9 = 31 + 8 = 39`**.
  2. **Rút ngắn độ trễ kết thúc `#9 ↔ #10` (rút 1 ngày):** Giữ `SS + 2d` (`ES_10 = 33`), nhưng nén ràng buộc `FF + 2d` xuống **`FF + 1d`** (Huyền và Quang hoàn thành trước 100% khung báo cáo NCKH, hướng dẫn cài đặt `npm`/SQLite và slide tĩnh khi `#9` đang chạy hồi quy; ngày cuối cùng sau khi `#9` đóng chỉ điền bảng kết quả 5 ca `NT` và diễn tập bàn giao). Khi đó `EF_10 = max(33 + 7, 39 + 1) = 40`.
- **Kết quả thời gian:** Tổng $D_{\text{CP}}$ giảm từ `45` ngày xuống **`40` ngày** (**rút ngắn 5 ngày**; vẫn còn lệch `+2` ngày so với mốc `38` ngày).
- **Lý do giới hạn ở 5 ngày:** Nếu kéo `#9` vào sớm hơn `t = 31` (khi `#7` chưa ổn định cấu trúc JSON đầu ra) hoặc hạ `#9 → #10` xuống `FF + 0d`, tỷ lệ phải viết lại ca kiểm thử và sửa kết luận báo cáo sẽ tăng mạnh.
- **Ảnh hưởng Utilization / Chi phí:**
  - **Chi phí tiền mặt:** **0 VNĐ** tăng thêm (giữ trong trần `100.000 VNĐ` API / `115.000 VNĐ` gồm dự phòng).
  - **Utilization:** Tổng công toàn dự án giữ nguyên `189 giờ`, nhưng **dồn tải cục bộ** trong giai đoạn `t = 31..39` khi `#7, #8, #9, #10` cùng mở; tải tuần của Vy (`6,00 h/w`) và Hiếu (`5,25 h/w`) có thể chạm ngưỡng **95%–100%+**.
- **Rủi ro phát sinh:**
  - **Rework:** Nếu `#7` thay đổi schema JSON trả về hoặc quy tắc ưu tiên trong `4` ngày cuối (`t = 31..35`), bộ test Playwright viết trước của `#9` phải sửa lại và tiêu tốn thêm lượt gọi API trong định mức `25` lượt kiểm thử.
  - **Đường găng:** Nhánh `#8` (`EF_8 = 27` hoặc `34`) chưa vượt `EF_7' = 35`, nhưng nếu xảy ra xung đột đồng bộ giữa `#8` (SQLite) và `#9` khi chạy song song sớm thì cặp `#8 → #9` có nguy cơ trở thành nút nghẽn đồng găng.

---

### 2.3. Thiết kế Phương án 2 — Crashing (Bổ sung giờ rảnh & giải ngân dự phòng)

- **Nguyên tắc:** Giữ nguyên cấu trúc phụ thuộc an toàn của mạng CPM, bơm thêm năng lực giờ công hữu ích mỗi tuần và nguồn lực kỹ thuật vào các gói găng **`#7`, `#9`, `#10`** để rút ngắn trực tiếp Duration $D$:
  1. **Tăng giờ rảnh nhóm trong 2 tuần cao điểm xử lý `#7` và `#9`:** Huy động cả 5 thành viên tăng từ `37 giờ rảnh/tuần` (`27,75 h hữu ích/tuần`) lên **`48 giờ rảnh/tuần`** (`48 × 0,75 = 36,00 h hữu ích/tuần`, tăng **`+29,73%`** công suất tuần). Phân bổ tăng thêm `+11 h rảnh/tuần` (`+8,25 h hữu ích/tuần`) gồm: Tiên `+3h` (`10 → 13h`), Vy `+3h` (`8 → 11h`), Hiếu `+2h` (`7 → 9h`), Quang `+1,5h` (`6 → 7,5h`), Huyền `+1,5h` (`6 → 7,5h`).
  2. **Chia tách kỹ thuật tại `#7` và giải ngân dự phòng API:** Giao Vy (đã được ghép cặp từ tuần T2) phụ trách độc lập module thuật toán xếp lịch TypeScript để Tiên tập trung 100% vào Express + OpenAI API (`gpt-5-mini`). Đồng thời giải ngân khoản dự phòng tiền mặt `15%` (`15.000 VNĐ`, nâng trần khả dụng lên `115.000 VNĐ`) để chạy test API thật liên tục mà không phải chờ gom lượt.
  3. **Tính lại Duration theo công suất mới `36,00 h/w`:**
     - **Gói `#7`:** Rút phần trễ từ `20 ngày` xuống **`15 ngày`** (**rút 5 ngày**, đưa `EF_7` từ `35` về `30` — nhờ tăng công suất tuần `+29,73%` tương đương thu hồi ~`23%` thời lượng lịch và tách song song thuật toán/API).
     - **Gói `#9` ($E_9 = 30\text{h}$):** $D_9' = \lceil 30 / 36,00 \times 7 \rceil = \lceil 5,83 \rceil = \mathbf{6\text{ ngày}}$ (giảm từ `8` xuống `6` ngày → **rút 2 ngày**, `ES_9 = 30, EF_9 = 36`).
     - **Gói `#10` ($E_{10} = 24\text{h}$):** $D_{10}' = \lceil 24 / 36,00 \times 7 \rceil = \lceil 4,67 \rceil = \mathbf{5\text{ ngày}}$, giữ nguyên ràng buộc `FF + 2d` với `#9` để đảm bảo chất lượng rà soát: `ES_10 = 33, EF_10 = 36 + 2 = 38`.
- **Kết quả thời gian:** Tổng $D_{\text{CP}}$ giảm từ `45` ngày về đúng **`38` ngày** (**rút ngắn 7 ngày**, thu hồi toàn bộ độ trễ).
- **Ảnh hưởng Utilization / Chi phí:**
  - **Utilization:** Tỷ lệ sử dụng so với quỹ chuẩn (`27,75 h/w`) vọt lên **`36,00 / 27,75 = 129,73%`** (**quá tải +29,73%** trong 2 tuần cao điểm, đánh đổi thời gian cá nhân của cả 5 sinh viên).
  - **Chi phí:** Giải ngân phần **dự phòng giờ công 15%** (`28,35 giờ`) và **dự phòng tiền mặt API 15%** (`15.000 VNĐ`, trong trần `115.000 VNĐ`); nếu phát sinh vượt `70` lượt LLM do sửa lỗi lặp, cần phê duyệt bổ sung tối đa `50.000 VNĐ` hạn mức API.
- **Rủi ro phát sinh:**
  - **Giảm hiệu suất / kiệt sức (Burnout & Brook's Law):** Ép nhóm sinh viên làm vượt `129%` quỹ rảnh trong tuần học/thi dễ làm Focus Factor tụt từ `0,75` xuống `~0,60`, khiến năng suất thực tế không đạt kỳ vọng. Ngoài ra `#7` có điểm nghẽn kỹ năng đơn điểm (chỉ Tiên đạt mức 4 LLM), việc dồn thêm người không chuyên sâu API vào code lõi sẽ tốn thêm thời gian kèm cặp.
  - **Xuất hiện đường găng mới:** Nếu nén `#7` mạnh hơn nữa để `EF_7 < 27` (ví dụ `D_7' = 10d ⇒ EF_7 = 25`) trong khi `#8` vẫn giữ `ES_8 = 19, D_8 = 8d ⇒ EF_8 = 27`, thì `#8` (`1.2.3`) mất toàn bộ `TF = 1` và **trở thành đường găng mới** (`#1 → #2 → #6 → #7 → #8 → #9 → #10`).

---

### 2.4. Bảng so sánh các phương án nén tiến độ & Quyết định lựa chọn

| Phương án | Gói găng tác động | Số ngày rút ngắn | Ảnh hưởng Utilization / Chi phí | Rủi ro phát sinh (Rework / Đường găng mới) | Quyết định chọn |
|---|---|---:|---|---|---|
| **Phương án 1: Fast Tracking** (Chồng lấn `#7 ↔ #9` và rút `FF` `#9 ↔ #10`) | `#7, #9, #10` | **5 ngày** (`45d → 40d`) | **Chi phí tiền mặt:** `+0 VNĐ`.<br/>**Utilization:** Không tăng tổng giờ `189h`, nhưng tải đỉnh dồn cuối giai đoạn khiến Vy và Hiếu tiệm cận `95%–100%+`. | **Rework cao** nếu JSON đầu ra của `#7` đổi trong 4 ngày cuối, làm hỏng kịch bản test `#9`; nếu `#8` trễ đồng bộ khi `#9` chạy sớm thì `#8 → #9` có nguy cơ đồng găng. | **Không chọn đơn lẻ** vì chưa bù đủ 7 ngày và rủi ro rework cao nếu `#7` chưa khóa JSON. |
| **Phương án 2: Crashing** (Tăng quỹ tuần lên `36,00 h/w` + giải ngân dự phòng API) | `#7, #9, #10` | **7 ngày** (`45d → 38d`) | **Chi phí tiền mặt:** Giải ngân dự phòng `+15.000 VNĐ` (trong trần `115.000 VNĐ`, có thể cần thêm tối đa `50.000 VNĐ` nếu quá 70 lượt).<br/>**Utilization:** Vọt lên **`129,73%`** trong 2 tuần cao điểm. | **Burnout / SPOF** tại `#7` (tụt Focus Factor nếu đụng tuần thi; không thể thay thế ngang vai trò LLM của Tiên). Nếu ép `EF_7 < 27` thì **`#8` trở thành đường găng mới** (`TF_8 = 0`). | **Không chọn cực đoan** vì tải `129,73%` thiếu khả thi với sinh viên đang học và thi. |
| **Phương án đề xuất: Kết hợp Fast Tracking + Crashing có chọn lọc** | `#7, #9, #10` | **7 ngày** (`45d → 38d`) | **Chi phí tiền mặt:** Tối đa `+15.000 VNĐ` từ quỹ dự phòng sẵn có.<br/>**Utilization:** Tăng nhẹ có kiểm soát lên **`~105%–110%`** trong 1 tuần chuyển giao (chỉ tăng giờ Vy/Tiên/Hiếu `+5–6h hữu ích/tuần`). | **Giảm thiểu Rework:** Chỉ cho `#9` chạy trước phần dữ liệu mẫu & UI/SQLite (`#6, #8`), chỉ nối API sau khi `#7` khóa schema. Giữ `EF_7 ≥ 28` nên **không tạo đường găng mới tại `#8`**. | **CHỌN** — Cân bằng tốt nhất giữa mục tiêu bù đủ 7 ngày, ngân sách và sức chịu tải của nhóm. |

#### Kết luận triển khai quyết định nén tiến độ
1. **Ưu tiên Fast Tracking ít rủi ro (`-4 đến -5 ngày`, `0 VNĐ`):** Chạy sớm `#9` ở phần chuẩn bị 5 bộ dữ liệu giả lập + test UI/SQLite (`#6`, `#8`) song song `3–4` ngày cuối của `#7`; đồng thời dựng sẵn khung báo cáo và slide ở `#10` song song với `#9` (chỉ chừa `1 ngày` cuối điền số liệu thật).
2. **Bổ sung Crashing cục bộ (`-2 đến -3 ngày`):** Giải ngân quỹ dự phòng `15%` để tách Vy gánh phần thuật toán TypeScript của `#7` và Hiếu gánh phần kiểm thử hồi quy của `#9`, giữ Utilization ở ngưỡng chấp nhận được (`≤ 110%` cục bộ) và tránh làm `#8` biến thành đường găng mới.
3. **Liên hệ mốc quản trị:** Trên khung gốc `27/12/2026` vốn đã thiếu nguồn lực ($Z = -3,20$), nén tiến độ vẫn không đưa dự án về kịp `27/12`; do đó nhóm vẫn giữ đề xuất áp dụng **lịch 8 tuần (`21/12/2026 – 14/02/2027`)** đã chứng minh mức tin cậy $P > 99,99\%$ ở [tệp 02](./02_mang_cong_viec_va_duong_gang_cpm.md).

---

## Phần 3 — Schedule Baseline & Đối chiếu GitHub Projects Roadmap

> **Cập nhật đồng bộ ngày `25/12/2026` (Quang – PM):** Due Date 3 Milestone và trường `Start Date` / `Target Date` của 10 Issue trên GitHub Project #5 đã được chốt lại theo đúng **CPM baseline** (`ES`/`EF`, mốc $t = 0$ tại `2026-11-30`). Đây là mốc điều phối chính thức của Task 04; toàn bộ nằm trong lịch 8 tuần đề xuất `21/12/2026 – 14/02/2027`.

### 3.1. Bảng Schedule Baseline cuối & Đối chiếu Deadline 3 Milestone

Áp dụng phương án được chọn ở Phần 2 (**Kết hợp Fast Tracking + Crashing có chọn lọc**, tổng $D_{\text{CP}} = 38$ ngày tính từ mốc chuẩn hóa $t = 0$ tại `2026-11-30`, kết thúc `2027-01-07`). Quy tắc cập nhật Due Date Milestone: lấy **EF của gói có EF lớn nhất trong Milestone** — `1.1`: EF `#5` = 26 → `2026-12-26`; `1.2`: EF `#7` = 28 (muộn nhất, `#8` EF 27) → `2026-12-28`; `1.3`: EF `#10` = 38 → `2027-01-07`.

| WBS | Issue | Milestone (Due Date mới) | Start Date | Target Date | Đối chiếu với Milestone |
|---|---|---|---|---|---|
| 1.1.1 | `#1` | `1.1` (`2026-12-26`) | `2026-11-30` | `2026-12-07` | Trong hạn Milestone `1.1` |
| 1.1.2 | `#2` | `1.1` (`2026-12-26`) | `2026-12-07` | `2026-12-12` | Trong hạn Milestone `1.1` |
| 1.1.3 | `#3` | `1.1` (`2026-12-26`) | `2026-12-12` | `2026-12-17` | Trong hạn Milestone `1.1` |
| 1.1.4 | `#4` | `1.1` (`2026-12-26`) | `2026-12-17` | `2026-12-21` | Trong hạn Milestone `1.1` |
| 1.1.5 | `#5` | `1.1` (`2026-12-26`) | `2026-12-21` | `2026-12-26` | Đúng bằng hạn Milestone `1.1` (EF cuối = 26) |
| 1.2.1 | `#6` | `1.2` (`2026-12-28`) | `2026-12-12` | `2026-12-22` | Trong hạn Milestone `1.2` |
| 1.2.2 | `#7` | `1.2` (`2026-12-28`) | `2026-12-15` | `2026-12-28` | Đúng bằng hạn Milestone `1.2` (EF cuối = 28) |
| 1.2.3 | `#8` | `1.2` (`2026-12-28`) | `2026-12-19` | `2026-12-27` | Trong hạn Milestone `1.2` (EF 27) |
| 1.3.1 | `#9` | `1.3` (`2027-01-07`) | `2026-12-28` | `2027-01-05` | Trong hạn Milestone `1.3` |
| 1.3.2 | `#10` | `1.3` (`2027-01-07`) | `2026-12-31` | `2027-01-07` | Đúng bằng hạn Milestone `1.3` (EF cuối = 38) |

*Ghi chú lịch sử:* trước cập nhật, 3 Milestone tạm giữ Due Date theo kế hoạch Task 02 (`1.1`: `2026-12-06`, `1.2`: `2026-12-20`, `1.3`: `2026-12-27`). Các mốc này không khớp EF CPM nên đã được thay bằng bảng trên; lịch 8 tuần `21/12/2026 – 14/02/2027` vẫn là khung thời gian cho phép đang áp dụng.

### 3.2. Đối chiếu đồng bộ GitHub Project #5 (`Issues #1–#10`)

Đối chiếu trực tiếp qua GitHub API ngày `25/12/2026`: cả 10 Issue đều khớp `Start Date` và `Target Date` với bảng 3.1; không có Issue nào ngoài `#1–#10` mang nhãn `critical-path` (CR-01 `#11` giữ `out-of-scope`, không có ngày triển khai).

- [x] `#1` (`1.1.1`) — Start `2026-11-30`, Target `2026-12-07`; label `critical-path` (đường găng)
- [x] `#2` (`1.1.2`) — Start `2026-12-07`, Target `2026-12-12`; label `critical-path` (đường găng)
- [x] `#3` (`1.1.3`) — Start `2026-12-12`, Target `2026-12-17`; không gắn `critical-path` (TF = 12)
- [x] `#4` (`1.1.4`) — Start `2026-12-17`, Target `2026-12-21`; không gắn `critical-path` (TF = 12)
- [x] `#5` (`1.1.5`) — Start `2026-12-21`, Target `2026-12-26`; không gắn `critical-path` (TF = 12)
- [x] `#6` (`1.2.1`) — Start `2026-12-12`, Target `2026-12-22`; label `critical-path` (đường găng)
- [x] `#7` (`1.2.2`) — Start `2026-12-15`, Target `2026-12-28`; label `critical-path` (đường găng)
- [x] `#8` (`1.2.3`) — Start `2026-12-19`, Target `2026-12-27`; không gắn `critical-path` (TF = 1)
- [x] `#9` (`1.3.1`) — Start `2026-12-28`, Target `2027-01-05`; label `critical-path` (đường găng)
- [x] `#10` (`1.3.2`) — Start `2026-12-31`, Target `2027-01-07`; label `critical-path` (đường găng)

### 3.3. Minh chứng GitHub Projects Roadmap

Ảnh chụp Roadmap View ngày `25/12/2026` sau khi đồng bộ: đủ 10 thanh từ `30/11/2026` đến `07/01/2027`; CR-01 `#11` không có thanh lịch. Ảnh lưu tại `images/roadmap_baseline.png`.

![GitHub Projects Roadmap Baseline](./images/roadmap_baseline.png)
