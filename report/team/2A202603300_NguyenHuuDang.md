# Báo cáo cá nhân Day 22 OMS — Nguyễn Hữu Đăng (`2A202603300`)

## Phần việc phụ trách

- **Vai trò**: Trưởng nhóm (`huudang-de`)
- **CP1 (Setup & Calibration)**:
  - Đổi tên và cấu hình repo công khai `K5-L2B-DAY22-DTH-OMS`, thêm đủ 4 thành viên (`huudang-de`, `hungnv0903`, `hungvu208`, `Tuan-Bach`), tạo [TASK_CHECKLIST.md](../../TASK_CHECKLIST.md) phân chia công việc chi tiết.
  - Tạo `.venv`, cài dependency, chạy `pytest -q` (`33 passed`), `oms_lab install-pack --pack "../class-b-student"` (cài 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg` và tạo `qc/pack_manifest.jsonl`) và `oms_lab preflight` (`OFFLINE_READY`).
- **CP2 (Gán nhãn lần 1 trên CVAT cá nhân)**:
  - **OMS (Job 1, ảnh trống)**: `d22_wb01.jpg`–`d22_wb05.jpg`.
  - **Pose (Job 1, skeleton 17 điểm)**: `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg`.
- **CP4 (Báo cáo & Kiểm tra)**:
  - Cập nhật [TEAM.md](../../TEAM.md), hoàn thành báo cáo nhóm [group_report.md](group_report.md) và báo cáo cá nhân này; chạy `oms_lab strip-metadata` và kiểm tra trước khi gắn tag nộp bài.

## Đóng góp và kiểm chéo

- **Kiểm tra và tự sửa lỗi trên phần ảnh phụ trách (`w01`–`w05`) trước khi gộp `exports/before/`**:
  - `d22_wb02.jpg`: Phát hiện và xóa 1 box `item` thừa vẽ nhầm vào phần bệ/ghế cố định của xe ở góc dưới trái.
  - `d22_wb04.jpg` & `d22_wb05.jpg`: Sửa nhãn `person` ngồi trong `child_seat` ở `S3` từ `age=adult` thành `age=child`, bật `can_review=true` (và `occluded=true` cho `d22_wb05.jpg` do quai ghế che một phần đầu/thân bé).
  - `d22_wb01.jpg` (Pose `S3`): Cập nhật từ trạng thái toàn bộ `outside` sang gán 6 điểm khớp thân trên/tay nhìn thấy (`6, 7, 8, 10, 12, 13`), các điểm tối/khuất không suy ra được giữ `outside`.
  - `d22_wb03.jpg` (Pose): Sửa `seat` của skeleton người bên phải từ `S3` thành `S5` cho khớp OMS, đặt các điểm cổ chân ngoài khung hình (`16, 17`) về `outside`.
- **Kiểm tra chéo & chạy checker toàn nhóm**: Kéo kết quả `exports/before` và `exports/after` từ `origin/main`, chạy `oms_lab normalize / check / compare` xác nhận `0 ERROR` trên cả hai lượt và kiểm tra 8 ca `R_PENDING` trong `reports/after/issues.csv`.

## Bằng chứng

- **Ảnh & mã annotation OMS phụ trách**:
  - `d22_wb04.jpg` (`92258c17549c4aac-b1`, `child` + `can_review=true` tại `S3`, ghi nhận `confirmed` trong [qc/review_log.csv](../../qc/review_log.csv)).
  - `d22_wb05.jpg` (`34a27eb5dca8b327-b1`, `child` + `can_review=true` tại `S3`, ghi nhận `confirmed` trong [qc/review_log.csv](../../qc/review_log.csv)).
  - `d22_wb01.jpg`, `d22_wb02.jpg`, `d22_wb03.jpg` (đều đạt `0 ERROR` sau khi sửa `item` thừa và Pose `S3`/`S5`).
- **Tệp log & báo cáo**: `reports/compare/compare.json` (`20` ảnh, `41` box, `10` pose, `0` ERROR), [qc/qc_form.csv](../../qc/qc_form.csv), [qc/review_log.csv](../../qc/review_log.csv), [group_report.md](group_report.md).
