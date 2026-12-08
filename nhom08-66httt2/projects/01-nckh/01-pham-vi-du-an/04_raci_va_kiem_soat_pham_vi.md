# Ma trận RACI và kiểm soát phạm vi

## Phân công soạn tài liệu TASK01

- [01 — Tổng quan và mục tiêu](./01_tong_quan_va_muc_tieu.md) — Vũ Mai Quang
- [02 — Tuyên bố phạm vi](./02_tuyen_bo_pham_vi.md) — Đỗ Minh Tiên
- [03 — Phân rã công việc](./03_wbs_phan_ra_cong_viec.md) — Phan Hoàng Lê Vy
- [04 — RACI và kiểm soát phạm vi](./04_raci_va_kiem_soat_pham_vi.md) — Đỗ Minh Hiếu
- [05 — Kiểm soát thay đổi phạm vi](./05_kiem_soat_thay_doi_pham_vi.md) — Lê Thị Thu Huyền

## Ma trận trách nhiệm dự án

Phân công các gói xây dựng, kiểm thử và bàn giao bản demo là dự kiến.

R trực tiếp thực hiện. A chịu trách nhiệm cuối cùng. C được tham vấn. I được thông báo. A/R nghĩa là cùng một người thực hiện và chịu trách nhiệm cuối cùng.

| WBS | Vũ Mai Quang | Lê Thị Thu Huyền | Đỗ Minh Tiên | Đỗ Minh Hiếu | Phan Hoàng Lê Vy |
| --- | --- | --- | --- | --- | --- |
| 1.1.1 | A/R | C | I | I | I |
| 1.1.2 | A | C | R | C | I |
| 1.1.3 | A | C | C | C | R |
| 1.1.4 | A | C | C | R | I |
| 1.1.5 | A | R | C | C | I |
| 1.2.1 | I | C | A | R | C |
| 1.2.2 | I | C | A/R | C | I |
| 1.2.3 | I | C | A | C | R |
| 1.3.1 | I | C | C | A | R |
| 1.3.2 | A | C | C | I | R |

Các mã gói công việc tra tại [WBS và từ điển WBS](./03_wbs_phan_ra_cong_viec.md).

## Rà soát và bàn giao giữa các thành viên

1. Quang và Tiên đối chiếu mục tiêu ở tệp 01 với tiêu chí nghiệm thu ở tệp 02.
2. Vy dùng phạm vi trong tệp 02 để chia gói công việc. Nếu đổi mã WBS, Vy báo Hiếu sửa dòng tương ứng trong RACI.
3. Hiếu kiểm tra mỗi dòng có đúng một A và ít nhất một R. Quang theo dõi các thay đổi đã duyệt cho đến khi các tệp liên quan được cập nhật.

## Quy trình kiểm soát phạm vi

Thành viên ghi đề xuất thay đổi. BA làm rõ nhu cầu cùng người đề xuất. Nhóm đánh giá ảnh hưởng đến phạm vi, tiến độ, nhân lực và nghiệm thu. Nhóm trưởng ghi quyết định và lấy ý kiến giảng viên khi thay đổi ảnh hưởng đến yêu cầu học phần. Sau khi duyệt, người phụ trách cập nhật các tài liệu bị ảnh hưởng và thông báo cho cả nhóm. Xem [quy trình chi tiết](./05_kiem_soat_thay_doi_pham_vi.md).
