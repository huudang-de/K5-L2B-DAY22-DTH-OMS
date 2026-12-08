# Báo cáo cá nhân Day 22 OMS — Bạch Đăng Ngọc Tuấn (`2A202603314`)

## Phần việc phụ trách

- **Vai trò**: Gán độc lập lần 2 · Review & QC · Phiếu QC & Review Log (`Tuan-Bach`)
- **CP1**: Cài gói ảnh ca chiều `class-b-student` trên máy cá nhân (`python -m oms_lab install-pack`), chạy kiểm tra `preflight` (`OFFLINE_READY`) và `pytest` (`33 passed`).
- **CP2 (Gán độc lập lần 2 — không mở xem XML lần 1 trước khi hoàn tất)**:
  - OMS độc lập (5 ảnh): `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg` (14 boxes).
  - Pose 17 độc lập (3 ảnh): `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` (4 skeletons × 17 điểm, quy ước chẵn = phải ảnh, lẻ = trái ảnh).
- **CP3**: Đối chiếu bản gán độc lập với `exports/before/{oms,pose}.xml`, kiểm tra ảnh gốc toàn bộ các ca `R_CHILD_REVIEW_FLAG`, chốt `exports/after/{oms,pose}.xml`, hoàn thiện `qc/qc_form.csv`, `qc/review_log.csv` và đề xuất quyết định **Release**.
- **CP4**: Hoàn thiện báo cáo cá nhân và nộp URL fork công khai của nhóm lên LMS.

## Đóng góp và kiểm chéo

- **Đối chiếu gán độc lập lần 2 vs `exports/before/`**:
  - **OMS (5 ảnh)**: Khớp **14/14 box** với **IoU 0.918–0.992** (trung bình **0.968**), không sót/thừa box, không lệch lớp hay mã ghế.
  - **Pose 17 (3 ảnh)**: Khớp **4/4 skeleton** (`d22_wb08` S3/S5 mean 5.5–6.0 px; `d22_wb20` S5 mean 5.5 px; `d22_wb13` S3 mean 7.3 px trên các điểm chung).
- **Các lỗi thực tế phát hiện và sửa vào `exports/after/`**:
  - `d22_wb12.jpg` (`801fe140ddf0bf3d-b2`, `S3`): Phát hiện người lớn mặc áo len đỏ không có `child_seat` bị gắn nhầm `age=child` (nhiễu sót từ `work_noisy.xml`); sửa thành `age=adult`, `can_review=false`.
  - `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`, `d22_wb18.jpg`, `d22_wb20.jpg`: Kiểm ảnh gốc xác nhận 5 trẻ ngồi trong `child_seat`, bật `can_review=true` để xóa toàn bộ 6 cảnh báo `R_CHILD_REVIEW_FLAG`; đồng thời cập nhật `belt=unknown` cho `d22_wb13.jpg` (S3) và `d22_wb17.jpg` (S3) do vùng dây đai bị tối/che khuất.
  - `d22_wb13.jpg` (Pose `S3`): Bản `before` đánh dấu toàn bộ 5 điểm đầu (`k1`–`k5`) và tay (`k8`–`k11`) là `outside=1` (thiếu mốc đầu theo điều kiện scope); thay bằng skeleton đã đối chiếu từ bản gán độc lập (đúng quy ước ID chẵn = phải ảnh, ID lẻ = trái ảnh, `k1`–`k5` đặt `occluded=1, outside=0`).
- **Quyết định QC đề xuất**: **Release** (`0 ERROR`, `0 R_CHILD_REVIEW_FLAG`, `8 R_PENDING` tương ứng đúng 8 box trẻ đã xác nhận, 8/8 mục QC 4 đạt `yes` kèm bằng chứng).

## Bằng chứng

- Bản trước/sau: `exports/before/{oms,pose}.xml` (`20 ảnh, 41 box, 10 pose, 0 ERROR, 9 REVIEW`) → `exports/after/{oms,pose}.xml` (`20 ảnh, 41 box, 10 pose, 0 ERROR, 8 REVIEW` — toàn bộ là `R_PENDING` của 8 box trẻ xác nhận).
- Phiếu QC 4 & nhật ký duyệt: `qc/qc_form.csv` (8/8 câu `yes` kèm bằng chứng), `qc/review_log.csv` (11 mục đã xác nhận/sửa).
- Lệnh tự kiểm đã chạy qua: `python -m oms_lab normalize`, `python -m oms_lab check --fail-on-confirmed-errors`, `python -m oms_lab compare`, `python -m oms_lab strip-metadata`.
