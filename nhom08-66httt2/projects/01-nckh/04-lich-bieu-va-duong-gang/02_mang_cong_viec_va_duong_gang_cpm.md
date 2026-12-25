# Mạng Công Việc PDM, Đường Găng CPM & Đánh Giá Z-score (Task 04)

- **Nhóm:** `nhom08-66httt2` · **Người phụ trách:** Đỗ Minh Tiên (`DoMinhTien21` – AI / Backend)
- **Phạm vi:** 100% các gói WBS Cấp 3 In-Scope (`#1–#10`). Gói `#11` (CR-01) đã đóng (`out-of-scope`), không đưa vào mạng công việc.
- **Đầu vào kế thừa:** [Quy đổi thời lượng & PDM](./01_quan_he_phu_thuoc_va_thoi_luong.md), [Bảng PERT Task 03](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) và [Đánh giá & cân bằng nguồn lực](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md).

---

## 1. Bảng tính CPM đầy đủ (100% WBS Cấp 3 `#1–#10`)

Quy ước đơn vị: **ngày lịch** (mốc $t = 0$ tại thời điểm bắt đầu gói `#1`). Với các cạnh song song `SS + Lag` và `FF + Lag` từ [tệp 01](./01_quan_he_phu_thuoc_va_thoi_luong.md):
- **Forward Pass:** `FS` đòi hỏi $ES_B \ge EF_A$; `SS + L` đòi hỏi $ES_B \ge ES_A + L$; `FF + L` đòi hỏi $EF_B \ge EF_A + L \iff ES_B \ge EF_A + L - D_B$.
- **Backward Pass:** `FS` đòi hỏi $LF_A \le LS_B$; `SS + L` đòi hỏi $LS_A \le LS_B - L$; `FF + L` đòi hỏi $LF_A \le LF_B - L$.

| Mã WBS | Duration $D$ (ngày) | Predecessors | $ES$ | $EF$ | $LS$ | $LF$ | Total Float ($TF$) | Free Float ($FF$) | Găng ($TF = 0$)? |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| 1.1.1 (`#1`) | 7 | — | 0 | 7 | 0 | 7 | 0 | 0 | **Có** |
| 1.1.2 (`#2`) | 5 | `#1 (FS)` | 7 | 12 | 7 | 12 | 0 | 0 | **Có** |
| 1.1.3 (`#3`) | 5 | `#2 (FS)` | 12 | 17 | 24 | 29 | 12 | 0 | Không |
| 1.1.4 (`#4`) | 4 | `#3 (FS)` | 17 | 21 | 29 | 33 | 12 | 0 | Không |
| 1.1.5 (`#5`) | 5 | `#2 (FS), #3 (FS), #4 (FS)` | 21 | 26 | 33 | 38 | 12 | 12 | Không |
| 1.2.1 (`#6`) | 10 | `#2 (FS)` | 12 | 22 | 12 | 22 | 0 | 0 | **Có** |
| 1.2.2 (`#7`) | 13 | `#2 (FS), #6 (SS + 3d), #6 (FF + 2d)` | 15 | 28 | 15 | 28 | 0 | 0 | **Có** |
| 1.2.3 (`#8`) | 8 | `#7 (SS + 4d)` | 19 | 27 | 20 | 28 | 1 | 1 | Không |
| 1.3.1 (`#9`) | 8 | `#6 (FS), #7 (FS), #8 (FS)` | 28 | 36 | 28 | 36 | 0 | 0 | **Có** |
| 1.3.2 (`#10`) | 7 | `#9 (SS + 2d), #9 (FF + 2d)` | 31 | 38 | 31 | 38 | 0 | 0 | **Có** |

### Kiểm tra tính hợp lệ và giải thích các nút biên
- **Điều kiện $FF_i \le TF_i$:** Đạt cho **10/10 gói** (`#1, #2, #6, #7, #9, #10`: $0 \le 0$; `#3, #4`: $0 \le 12$; `#5`: $12 \le 12$; `#8`: $1 \le 1$).
- **Gói `#7` (`ES = 15, EF = 28`):** Ràng buộc `#2 (FS)` cho $ES \ge 12$, `#6 (SS + 3d)` cho $ES \ge 12 + 3 = 15$, `#6 (FF + 2d)` cho $EF \ge 22 + 2 = 24 \implies ES \ge 24 - 13 = 11$. Do đó $ES_7 = \max(12, 15, 11) = 15$ và $EF_7 = 28$.
- **Gói `#8` (`ES = 19, EF = 27`, $TF = 1, FF = 1$):** Khởi động sau `#7` 4 ngày ($ES_8 = 15 + 4 = 19$) và kết thúc ở ngày 27, sớm hơn `#7` (`EF = 28`) 1 ngày trước khi hội tụ vào `#9` ($ES_9 = \max(22, 28, 27) = 28$). Vì vậy `#8` có 1 ngày dự trữ toàn phần và tự do, không nằm trên đường găng.
- **Gói `#10` (`ES = 31, EF = 38`):** Ràng buộc `#9 (SS + 2d)` cho $ES \ge 28 + 2 = 30$, còn `#9 (FF + 2d)` đòi hỏi $EF \ge 36 + 2 = 38 \implies ES \ge 38 - 7 = 31$. Do đó $ES_{10} = 31$ và $EF_{10} = 38$.
- **Kết luận đường găng:** Chuỗi công việc găng ($TF = 0$) là **`#1 → #2 → #6 → #7 → #9 → #10`** với tổng thời lượng toàn dự án $D_{\text{CP}} = \mathbf{38}$ **ngày lịch** (riêng phần chưa hoàn thành `#6–#10` tính từ ngày 12 đến ngày 38 là **`26` ngày lịch**).

---

## 2. Sơ đồ mạng công việc PDM

Các nút màu đỏ và mũi tên đỏ biểu diễn **Đường găng** (`#1 → #2 → #6 → #7 → #9 → #10`); các nút màu xám là các gói có dự trữ (`#3, #4, #5` với $TF = 12$ ngày và `#8` với $TF = 1$ ngày).

```mermaid
flowchart LR
    N1["#1 · 7d<br/>SMART (ES:0 EF:7)"] -->|FS| N2["#2 · 5d<br/>Phạm vi (ES:7 EF:12)"]
    N2 -->|FS| N3["#3 · 5d<br/>WBS (TF:12)"]
    N3 -->|FS| N4["#4 · 4d<br/>RACI (TF:12)"]
    N2 -->|FS| N5["#5 · 5d<br/>CR-01 (TF:12)"]
    N3 -->|FS| N5
    N4 -->|FS| N5
    N2 -->|FS| N6["#6 · 10d<br/>Nhập/chỉnh (ES:12 EF:22)"]
    N2 -->|FS| N7["#7 · 13d<br/>AI &amp; Lịch (ES:15 EF:28)"]
    N6 -->|"SS + 3d / FF + 2d"| N7
    N7 -->|"SS + 4d"| N8["#8 · 8d<br/>SQLite (TF:1)"]
    N6 -->|FS| N9["#9 · 8d<br/>NT-01..05 (ES:28 EF:36)"]
    N7 -->|FS| N9
    N8 -->|FS| N9
    N9 -->|"SS + 2d / FF + 2d"| N10["#10 · 7d<br/>Báo cáo (ES:31 EF:38)"]

    classDef critical fill:#fee2e2,stroke:#dc2626,stroke-width:2.5px,color:#7f1d1d;
    classDef normal fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a;
    class N1,N2,N6,N7,N9,N10 critical;
    class N3,N4,N5,N8 normal;

    linkStyle 0,6,8,11,13 stroke:#dc2626,stroke-width:2.5px;
```

---

## 3. Tính xác suất hoàn thành đúng hạn (PERT–CPM Z-score)

### 3.1. Độ lệch chuẩn hợp nhất trên đường găng ($\sigma_{\text{CP}}$)
Quy đổi độ lệch chuẩn giờ công $\sigma_i = (P_i - O_i)/6$ (từ [Bảng PERT](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)) sang đơn vị **ngày lịch** theo đúng quỹ khả dụng/tuần $Q_i$ của từng gói:

$$\sigma_{D,i} = \frac{\sigma_i}{Q_i} \times 7, \qquad \sigma_{\text{CP}} = \sqrt{\sum_{i \in \text{CP}} \sigma^2_{D,i}}$$

| Gói trên đường găng | $O$ (h) | $P$ (h) | $\sigma_i$ (h) | Quỹ $Q_i$ (h/tuần) | $\sigma_{D,i}$ (ngày) | $\sigma^2_{D,i}$ ($\text{ngày}^2$) | Tỷ trọng phương sai (phần còn lại) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `#1` (Đã `Done`) | 2 | 6 | 0,67 | 4,50 | 1,04 | 1,08 | — |
| `#2` (Đã `Done`) | 3 | 7 | 0,67 | 7,50 | 0,62 | 0,39 | — |
| `#6` (In Progress) | 24 | 56 | 5,33 | 27,75 | 1,35 | 1,81 | 21,84% |
| `#7` (Todo) | 32 | 80 | 8,00 | 27,75 | **2,02** | **4,07** | **49,15%** |
| `#9` (Todo) | 18 | 46 | 4,67 | 27,75 | 1,18 | 1,39 | 16,72% |
| `#10` (Todo) | 14 | 38 | 4,00 | 27,75 | 1,01 | 1,02 | 12,29% |
| **Toàn đường găng (`#1,#2,#6,#7,#9,#10`)** | | | | | **$\sigma_{\text{CP}} = 3,12$** | **9,75** | — |
| **Nhánh găng còn lại (`#6,#7,#9,#10`)** | | | | | **$\sigma_{\text{CP, còn lại}} = 2,88$** | **8,29** | **100,00%** |

*(Ghi chú làm tròn: tính bằng giá trị đầy đủ $\sum \sigma^2_{D,i} = 9,7488 \implies \sigma_{\text{CP}} = 3,1223\text{ ngày}$; riêng phần còn lại $\sum \sigma^2_{D,i} = 8,2862 \implies \sigma_{\text{CP, còn lại}} = 2,8786\text{ ngày}$.)*

### 3.2. Tính $Z$-score và đánh giá mức tin cậy $P(X \le T_{\text{mục tiêu}})$

| Kịch bản đối chiếu | $T_{\text{mục tiêu}}$ (ngày lịch) | $D_{\text{CP}}$ (ngày) | $\sigma_{\text{CP}}$ (ngày) | Công thức $Z = (T_{\text{mục tiêu}} - D_{\text{CP}})/\sigma_{\text{CP}}$ | Xác suất $P(X \le T_{\text{mục tiêu}})$ | Đánh giá ngưỡng $\ge 85\%$ |
|---|---:|---:|---:|---:|---:|---|
| **Mốc gốc 27/12/2026** (toàn dự án `30/11–27/12`) | 28 | 38 | 3,12 | $(28 - 38) / 3,12 \approx \mathbf{-3,20}$ | **0,07%** | **Không đạt** ($< 85\%$) |
| **Mốc gốc 27/12/2026** (phần còn lại `21/12–27/12`) | 7 | 26 | 2,88 | $(7 - 26) / 2,88 \approx \mathbf{-6,60}$ | **$\approx 0,00\%$** | **Không đạt** ($< 85\%$) |
| **Lịch đề xuất 8 tuần** (phần còn lại `21/12–14/02/2027`) | 56 | 26 | 2,88 | $(56 - 26) / 2,88 \approx \mathbf{+10,42}$ | **$> 99,99\%$** | **Đạt rất cao** ($\ge 85\%$) |

### 3.3. Nhận xét và chỉ ra gói găng cần xử lý ở Bước 3
1. **Tại mốc gốc `27/12/2026`:** Ngay cả khi đã áp dụng song song hóa (`SS + 3d`, `SS + 4d`, `SS + 2d`) và huy động đủ `27,75 giờ/tuần` cho cả 5 thành viên, đường găng vẫn cần **38 ngày toàn dự án** (**26 ngày cho phần còn lại `#6–#10`**), nên $P(X \le T_{\text{mục tiêu}}) < 85\%$ ($Z = -3,20$ toàn dự án / $-6,60$ phần còn lại). Không thể đáp ứng mốc `27/12` nếu không nén thêm hoặc dời hạn.
2. **Các gói găng ưu tiên kiểm soát / nén ở Bước 3:**
   - **Trọng tâm số 1 — Gói `#7` (`D = 13` ngày, $\sigma_D = 2,02$ ngày, chiếm `49,15%` phương sai đường găng còn lại):** Là gói có thời lượng dài nhất và độ bất định lớn nhất. Ở Bước 3 cần ưu tiên **Crashing** (bảo toàn giờ của Tiên và Vy ghép cặp từ sớm, tách thuật toán xếp lịch chạy trên JSON giả lập trước khi nối OpenAI API thật) để chặn trượt biên `EF = 28`.
   - **Trọng tâm số 2 — Gói `#6` (`D = 10` ngày, `21,84%` phương sai) và `#9` (`D = 8` ngày, `16,72%` phương sai):** Giữ đúng mốc bàn giao schema/3 mẫu nhập ở ngày thứ 3 của `#6` để `#7` không bị trễ nhịp `SS + 3d`, và chuẩn bị sẵn 5 bộ ca `NT-01–NT-05` trước khi `#9` bắt đầu.
3. **Khi áp dụng lịch đề xuất 8 tuần (`21/12/2026 – 14/02/2027`, $T = 56$ ngày):** Với $D_{\text{CP, còn lại}} = 26$ ngày và $Z = +10,42$, xác suất hoàn thành đúng hạn đạt **$> 99,99\%$**, đảm bảo dư địa an toàn ngay cả khi phát sinh trễ ở một số đầu việc hoặc vướng tuần thi.
