# Checklist Tự Kiểm Tra Lịch Biểu (S01–S15) — Nhóm 08 (`nhom08-66httt2`)

**Người kiểm tra:** Quang (`Maiquangvu206` - PM)  
**Ngày kiểm tra:** 25/12/2026  
**Đối tượng kiểm tra:** Thư mục `04-lich-bieu-va-duong-gang/` và GitHub Project #5 (Roadmap)

---

## Nhóm A — Quy đổi Duration và Mạng phụ thuộc

- [x] **S01.** 100% gói WBS Cấp 3 In-Scope (`#1–#10`) có mặt trong bảng quy đổi Effort $\rightarrow$ Duration và bảng CPM; không chứa Out-of-Scope (`#11`).  
  *Minh chứng / Vị trí đối chiếu:* `01_quan_he_phu_thuoc_va_thoi_luong.md` — Mục 2 có đúng 10 dòng `1.1.1–1.3.2` (Issue `#1–#10`), không có `#11`; phần đầu ghi rõ `#11` (CR-01) đã đóng `out-of-scope`. `02_mang_cong_viec_va_duong_gang_cpm.md` — Mục 1 có đúng 10 dòng CPM `#1–#10`, không có `#11`.

- [x] **S02.** Công thức quy đổi Effort $E$ (Task 03) sang Duration sử dụng quỹ giờ khả dụng thực tế (`27,75 giờ/tuần` cho cả nhóm, đã nhân `Focus Factor = 0,75`), không chia cho 8h/ngày toàn thời gian.  
  *Minh chứng / Vị trí đối chiếu:* `01_quan_he_phu_thuoc_va_thoi_luong.md` — Mục 1.1 bảng quỹ giờ có tổng `37 × 0,75 = 27,75 giờ/tuần`; Mục 1.2 nêu công thức $\text{Duration (tuần)} = E_{\text{gói}} / \sum \text{Giờ khả dụng/tuần}$ và $\text{Duration (ngày)} = \lceil \text{Duration (tuần)} \times 7 \rceil$, nói rõ không chia cho `8 giờ/ngày`. Áp dụng tại Mục 2: gói `#1–#5` chia theo quỹ cá nhân, gói `#6–#10` chia cho `27,75`.

- [x] **S03.** Đã tính đến ảnh hưởng của lịch thi/tuần bận khi quy đổi Duration và xếp lịch.  
  *Minh chứng / Vị trí đối chiếu:* `01_quan_he_phu_thuoc_va_thoi_luong.md` — Mục 1.1 ghi quỹ đã trừ lịch học/thi/nghỉ Tết, nêu quy tắc giảm `2 giờ rảnh/tuần → trừ 1,50 giờ hữu ích` và phải tính lại $D$; Mục 1.1.1 nêu lịch điều chỉnh phần còn lại `21/12/2026–14/02/2027` (8 tuần). Đối chiếu nguồn: `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (quỹ 4 tuần gốc và 8 tuần T1–T8, Focus Factor 0,75). `03_bieu_do_gantt_va_toi_uu_tien_do.md` — Phần 2 dùng lịch 8 tuần cho bài toán nén tiến độ.

- [x] **S04.** Mọi quan hệ phụ thuộc (`FS/SS/FF/SF`, `Lead/Lag`) đều có giải trình lý do kỹ thuật hợp lý; mạng là DAG (không có vòng lặp, không có nút mồ côi).  
  *Minh chứng / Vị trí đối chiếu:* `01_quan_he_phu_thuoc_va_thoi_luong.md` — Mục 2 cột *Predecessors & Loại* và *Lý do phụ thuộc kỹ thuật* giải trình từng cạnh `FS`, `SS + Lag`, `FF + Lag`; Mục 2.1 kết luận đủ 10 nút, không nút mồ côi, mọi cạnh đi theo thứ tự tô-pô nên không có vòng lặp; Mục 2.2 giải thích 3 cặp chạy song song (`#6↔#7`, `#7↔#8`, `#9↔#10`); sơ đồ Mermaid Mục 2.1 thể hiện đúng các cạnh.

## Nhóm B — Độ chính xác của CPM và PERT–CPM

- [x] **S05.** Duyệt xuôi ($ES, EF$) tính đúng 100% cho toàn bộ các gói công việc (`#1–#10`).  
  *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` — Mục 1 bảng CPM đủ 10 dòng; đã kiểm lại ngày 25/12: `#1 0–7`, `#2 7–12`, `#3 12–17`, `#4 17–21`, `#5 21–26`, `#6 12–22`, `#7 15–28`, `#8 19–27`, `#9 28–36`, `#10 31–38`. Các nút biên `#7`, `#8`, `#10` được giải thích ngay dưới bảng (Mục 1, *Kiểm tra tính hợp lệ*).

- [x] **S06.** Duyệt ngược ($LS, LF$) tính đúng 100% cho toàn bộ các gói công việc (`#1–#10`).  
  *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` — Mục 1 bảng CPM đủ 10 dòng; đã kiểm lại ngày 25/12 từ $LF_{10}=38$: `#10 31–38`, `#9 28–36`, `#8 20–28`, `#7 15–28`, `#6 12–22`, `#5 33–38`, `#4 29–33`, `#3 24–29`, `#2 7–12`, `#1 0–7`; khớp cột $LS$, $LF$.

- [x] **S07.** Tính đúng Total Float ($TF$) và Free Float ($FF$), đảm bảo $FF_i \le TF_i$ ở mọi gói.  
  *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` — Mục 1 cột $TF$, $FF$ và gạch đầu dòng *Điều kiện $FF_i \le TF_i$*: `#1,#2,#6,#7,#9,#10: 0 ≤ 0`; `#3,#4: 0 ≤ 12`; `#5: 12 ≤ 12`; `#8: 1 ≤ 1`. Đạt 10/10 gói.

- [x] **S08.** Xác định đúng chuỗi Đường găng ($TF = 0$: `#1 → #2 → #6 → #7 → #9 → #10`) liên tục từ đầu đến cuối dự án và tô nổi bật trên sơ đồ Mermaid PDM.  
  *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` — Mục 1 kết luận đường găng `#1 → #2 → #6 → #7 → #9 → #10`, $D_{\text{CP}} = 38$ ngày; Mục 2 sơ đồ Mermaid có `class N1,N2,N6,N7,N9,N10 critical` tô đỏ các nút và `linkStyle` tô đỏ các cạnh tương ứng; các gói còn lại dùng `class ... normal`.

- [x] **S09.** Tính đúng $D_{\text{CP}}$, $\sigma_{\text{CP}} = \sqrt{\sum \sigma^2_{D,i}}$ và xác suất hoàn thành đúng hạn $P(X \le T)$ qua Z-score.  
  *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` — Mục 3.1 bảng quy đổi $\sigma_i$ sang ngày cho 6 gói găng: $\sigma_{\text{CP}} = 3,12$ ngày (toàn dự án, $\sum\sigma^2 = 9,7488$) và $\sigma_{\text{CP, còn lại}} = 2,88$ ngày (8,2862); Mục 3.2 tính $Z$ và $P$ cho 3 kịch bản: mốc `27/12` toàn dự án $Z \approx -3,20$, $P \approx 0,07\%$; phần còn lại $Z \approx -6,60$, $P \approx 0,00\%$; lịch 8 tuần $T=56$, $Z \approx +10,42$, $P > 99,99\%$; Mục 3.3 chỉ ra gói găng ưu tiên nén là `#7`, tiếp theo `#6`, `#9`.

## Nhóm C — Biểu đồ Gantt và Nén tiến độ

- [x] **S10.** Biểu đồ Gantt (Mermaid) khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM.  
  *Minh chứng / Vị trí đối chiếu:* `03_bieu_do_gantt_va_toi_uu_tien_do.md` — Phần 1.1 bảng ánh xạ đủ 10 gói với `Start Date = 2026-11-30 + ES` và `Duration = D` khớp bảng CPM (`#1 7d`, `#2 5d`, `#3 5d`, `#4 4d`, `#5 5d`, `#6 10d`, `#7 13d`, `#8 8d`, `#9 8d`, `#10 7d`); Phần 1.2 Mermaid `gantt` có đủ 3 section, 10 dòng, đánh dấu `crit` đúng `#1, #2, #6, #7, #9, #10`.

- [x] **S11.** Phương án nén tiến độ (`Fast Tracking` & `Crashing` khi gói `#7` trễ 7 ngày) tác động đúng vào gói trên đường găng, có phân tích rủi ro rework, tải nguồn lực và kiểm tra đường găng mới.  
  *Minh chứng / Vị trí đối chiếu:* `03_bieu_do_gantt_va_toi_uu_tien_do.md` — Phần 2.1 giả định `#7` trễ 7 ngày, $D_{CP}$ tăng `38 → 45` ngày; Phần 2.2 Fast Tracking trên `#7→#9` và `#9→#10` rút 5 ngày, nêu rủi ro rework và nguy cơ `#8` đồng găng; Phần 2.3 Crashing tăng quỹ `27,75 → 36,00 h/tuần`, rút 7 ngày về 38 ngày, nêu burnout/SPOF và kiểm tra đường găng mới (`#8` thành găng nếu $EF_7 < 27$); Phần 2.4 bảng so sánh đủ 6 cột và quyết định chọn kết hợp có chọn lọc.

- [x] **S12.** Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp với các mốc Milestone.  
  *Minh chứng / Vị trí đối chiếu:* `03_bieu_do_gantt_va_toi_uu_tien_do.md` — Phần 3.1 chốt Schedule Baseline `30/11/2026–07/01/2027` ($D_{CP}=38$ ngày), nằm trong lịch 8 tuần đề xuất `21/12/2026–14/02/2027` (xem thêm `02_mang_cong_viec_va_duong_gang_cpm.md` Mục 3.2–3.3, $P>99,99\%$). Due Date 3 Milestone đã cập nhật khớp EF gói cuối: `1.1 = 2026-12-26` (`#5`, EF 26), `1.2 = 2026-12-28` (`#7`, EF 28), `1.3 = 2027-01-07` (`#10`, EF 38); mọi Target Date của `#1–#10` đều không vượt Due Date Milestone tương ứng.

## Nhóm D — Đồng bộ GitHub Projects và Kỷ luật Git

- [x] **S13.** 100% Issues trên GitHub Projects khớp `Start Date`, `Target Date` với Schedule Baseline; các gói găng (`#1, #2, #6, #7, #9, #10`) đã gắn label `critical-path` (`#B60205`); có ảnh `images/roadmap_baseline.png`.  
  *Minh chứng / Vị trí đối chiếu:* Đối chiếu qua GitHub API ngày `25/12/2026`: Project #5 có `Start Date`/`Target Date` của `#1–#10` lần lượt khớp bảng tại `03_bieu_do_gantt_va_toi_uu_tien_do.md` Phần 3.1/3.2 (`#1 30/11–07/12`, `#2 07/12–12/12`, `#3 12/12–17/12`, `#4 17/12–21/12`, `#5 21/12–26/12`, `#6 12/12–22/12`, `#7 15/12–28/12`, `#8 19/12–27/12`, `#9 28/12–05/01/2027`, `#10 31/12–07/01/2027`). Label `critical-path` màu `#B60205` đã tạo và gắn đúng 6 Issue `#1, #2, #6, #7, #9, #10`; các Issue `#3, #4, #5, #8` và `#11` không gắn label này. Ảnh Roadmap View `images/roadmap_baseline.png` chụp ngày `25/12/2026` thể hiện đủ 10 thanh từ `30/11/2026` đến `07/01/2027` và được nhúng tại Phần 3.3.

- [x] **S14.** 100% thành viên (Quang, Huyền, Tiên, Hiếu, Vy) tự tham gia xây dựng/rá soát phần lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]` từ tài khoản GitHub cá nhân.  
  *Minh chứng / Vị trí đối chiếu:* Lịch sử commit nhánh `nhom08-66httt2` (`git log --grep='\[task04\]'`): Quang (`Maiquangvu206`) — `a9a49af`, `04c416f`; Huyền (`huyenthule`) — `5e7d738`; Tiên (`DoMinhTien21`) — `e51d60a`; Hiếu (`hieuhayho1204`) — `f6548d4`; Vy (`phanhoanglevy`) — `282b526`. Cả 5/5 thành viên có tối thiểu 1 commit `[task04]`; commit của Quang hoàn thiện checklist và ảnh roadmap được ghi nhận ngay sau `282b526`.

- [x] **S15.** Không commit vào `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác.  
  *Minh chứng / Vị trí đối chiếu:* Nhánh làm việc `nhom08-66httt2`; `main` và `origin/main` giữ nguyên tại commit khởi tạo `c295a41`, không chứa commit `[task04]` nào. Các commit Task 04 chỉ nằm trên `nhom08-66httt2`. Không chỉnh sửa upstream `oanhcuongdo/project-qldacnttt`; commit của Quang chỉ thêm checklist, ảnh `images/roadmap_baseline.png` và cập nhật tài liệu Task 04/đồng bộ cấu hình (không đưa tệp nháp, ảnh tạm hay hướng dẫn nội bộ vào lịch sử commit).

---

## Tổng hợp kết quả

| Nhóm | Số tiêu chí | Đạt | Ghi chú |
|---|---:|---:|---|
| A — Quy đổi Duration và mạng phụ thuộc | 4 | 4/4 | S01–S04 |
| B — CPM và PERT–CPM | 5 | 5/5 | S05–S09 |
| C — Gantt và nén tiến độ | 3 | 3/3 | S10–S12 |
| D — GitHub Projects và Git | 3 | 3/3 | S13–S15 |
| **Tổng** | **15** | **15/15** | Đã đối chiếu ngày 25/12/2026 |

**Ghi chú đồng bộ GitHub:** ngày 25/12/2026, Quang đã tạo/gắn label `critical-path` (`#B60205`) cho `#1, #2, #6, #7, #9, #10`; cập nhật Due Date 3 Milestone thành `26/12/2026`, `28/12/2026`, `07/01/2027`; cập nhật `Start Date`/`Target Date` của `#1–#10` trên Project #5 theo CPM baseline và chụp `images/roadmap_baseline.png`.
