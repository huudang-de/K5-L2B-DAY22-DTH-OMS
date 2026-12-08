# Báo cáo cá nhân Day 22 OMS — Nguyễn Văn Hùng (`2A202603295`)

## Phần việc phụ trách

- **Vai trò**: Thành viên (`hungnv0903`), ca chiều L2B (`class-b`).
- **CP1**: Thiết lập `.venv`, cài dependency, chạy `pytest` (`33 passed`) và `oms_lab preflight` (`OFFLINE_READY`), cài gói `class-b-student`, đối chiếu 4 ảnh calibration (`d22_c01`–`d22_c04`) và khởi tạo 2 task trên CVAT local (`class-b-DTH-OMS` 20 ảnh kèm `work_noisy.xml`, `class-b-DTH-Pose` 8 ảnh).
- **CP2**:
  - **OMS lần 1 (Job 2, ảnh trống)**: `d22_wb06.jpg`–`d22_wb10.jpg` (`w06`–`w10`, tổng 9 box thuộc 3 lớp `person`, `child_seat`, `item`).
  - **Pose lần 1 (Job 2, skeleton 17 điểm)**: `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` (`w08`, `w09`, `w13`, `w20`, tổng 5 skeleton).
  - Tự kiểm tra phần XML đã xuất bằng `oms_lab normalize` và `oms_lab check` trước khi bàn giao cho nhóm ghép `exports/before/`.
- **CP4**: Cập nhật `TEAM.md`, `TASK_CHECKLIST.md`, hoàn thiện báo cáo cá nhân và nộp URL fork lên LMS.

## Đóng góp và kiểm chéo

- Thực hiện kiểm tra chéo và sửa dứt điểm 2 lỗi quan trọng trên dữ liệu của mình trước khi ghép bản `before`:
  1. **Sửa thuộc tính `seat` bên phải ảnh (`S3` → `S5`)**: Chuyển đúng `seat=S5` cho người lớn và skeleton trên `d22_wb08.jpg` (`S5`), người lớn và skeleton trên `d22_wb09.jpg` (`S5`), `item` bên phải trên `d22_wb10.jpg` (`S5`), và skeleton trẻ trên `d22_wb20.jpg` (`S5`). Việc sửa này đã xử lý dứt điểm cảnh báo `R_DUP_SEAT` ở `S3` trên `d22_wb08.jpg`.
  2. **Xử lý ca khó `d22_wb13.jpg` (`seat=S3`)**: Trẻ sơ sinh nằm ngửa (chân hướng lên trên, đầu ở vùng tối phía dưới nôi). Đã đảo đúng quy ước ID chẵn bên phải ảnh / ID lẻ bên trái ảnh (`6↔7`, `12↔13`, `14↔15`, `16↔17`), đồng thời xác nhận vùng đầu tối không đủ căn cứ xác định các mốc `1–5` và 2 tay `8–11` nên đặt `outside` (`OUT_OF_SCOPE`), giữ nguyên box `person` ở OMS và ghi nhận lại cho reviewer (`Tuan-Bach`) đưa vào `review_log.csv` cùng `group_report.md`.
- Giữ độc lập dữ liệu trên các ảnh trùng gán lần hai (`w08` OMS + Pose, `w20` Pose) để phục vụ bước đối chiếu của reviewer.

## Bằng chứng

- **Ảnh phụ trách**:
  - OMS: `d22_wb06.jpg`, `d22_wb07.jpg`, `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb10.jpg`.
  - Pose: `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`.
- **Kết quả tự kiểm cục bộ (`oms_lab normalize` & `oms_lab check` trên bản xuất Job 21 và Job 25)**:
  - `n_images = 7`, `n_boxes = 9`, `n_poses = 5`, `n_error = 0`, `n_review = 1`.
  - Dòng review duy nhất là `R_PENDING` hợp lệ trên `d22_wb08.jpg` (mã box `845c2db7baf30990-b2`, `age=child`, `can_review=true`).
  - Ca pose chưa đủ scope: `d22_wb13.jpg` (`seat=S3`, mã pose `b3c031e8f6ed0651-p1`, `1–5` và `8–11` ở trạng thái `outside`).
- **Tệp liên quan**: `TEAM.md`, `TASK_CHECKLIST.md`, `qc/pack_manifest.jsonl`, `qc/review_log.csv`, `report/team/group_report.md`.
