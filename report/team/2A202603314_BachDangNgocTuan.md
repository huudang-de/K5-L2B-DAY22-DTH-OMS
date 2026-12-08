# Báo cáo cá nhân Day 22 OMS — Bạch Đăng Ngọc Tuấn (`2A202603314`)

## Phần việc phụ trách

- **Vai trò**: Gán độc lập lần 2 · Review & QC · Phiếu QC & Review Log (`Tuan-Bach`)
- **CP1**: Cài gói ảnh ca chiều `class-b-student` trên máy cá nhân (`python -m oms_lab install-pack`), chạy kiểm tra `preflight` (`OFFLINE_READY`) và `pytest` (`33 passed`).
- **CP2 (Gán độc lập lần 2 — không mở xem XML lần 1 trước khi hoàn tất)**:
  - OMS độc lập (5 ảnh): `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg` (14 boxes).
  - Pose 17 độc lập (3 ảnh): `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` (4 skeletons × 17 điểm, quy ước chẵn = phải ảnh, lẻ = trái ảnh).
- **CP3**: Đối chiếu bản gán độc lập với `exports/before/{oms,pose}.xml`, xử lý lỗi & cảnh báo `reports/before/issues.csv` (bao gồm `R_CHILD_REVIEW_FLAG`), chốt `exports/after/{oms,pose}.xml`, hoàn thiện `qc/qc_form.csv`, `qc/review_log.csv` và đề xuất quyết định Release / Hold / Rework.
- **CP4**: Hoàn thiện báo cáo cá nhân và nộp URL fork công khai của nhóm lên LMS.

## Đóng góp và kiểm chéo

- Hoàn thành bộ gán độc lập lần 2 trên 5 ảnh OMS và 3 ảnh Pose, chạy tự kiểm `oms_lab normalize` và `oms_lab check` đạt `0 ERROR`, `0 R_CHILD_REVIEW_FLAG` (chỉ còn 4 `R_PENDING` tương ứng 4 box `child` đã bật `can_review=true`).
- Xử lý 3 ca dễ nhầm trong quá trình tự kiểm trước khi đối chiếu:
  - `d22_wb13.jpg` (Pose): trẻ nằm ngược đầu trong ghế sơ sinh hướng sau ở `S3` khiến 8 cặp điểm chẵn/lẻ ban đầu bị đảo trái/phải ảnh; đã hiệu chỉnh về đúng quy ước ID chẵn = phải ảnh, ID lẻ = trái ảnh (`even_x > odd_x` trên cả 8 cặp).
  - `d22_wb17.jpg` (OMS): xác nhận đối tượng trong `child_seat` ở `S3` là `age=child` kèm `can_review=true` (bên cạnh `child_seat` trống ở `S5`).
  - `d22_wb20.jpg` (Pose): sửa thuộc tính `seat` của skeleton từ mặc định `S3` sang đúng `S5` (phải ảnh).
- <!-- Bổ sung kết quả đối chiếu với exports/before/, các bất đồng đã chốt vào exports/after/ và quyết định QC sau khi hoàn thành CP3. -->

## Bằng chứng

- Kết quả tự kiểm bản gán độc lập: `n_images=6`, `n_boxes=14`, `n_poses=4`, `n_error=0`, `R_CHILD_REVIEW_FLAG=0`, `R_PENDING=4` (`d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`).
- <!-- Bổ sung dẫn chiếu exports/after/{oms,pose}.xml, qc/qc_form.csv, qc/review_log.csv và reports/compare/ sau khi hoàn thành CP3. -->
