# Day 22 OMS — Checklist công việc theo từng thành viên (Nhóm 4 người)

- **Repo**: `https://github.com/huudang-de/K5-L2B-DAY22-DTH-OMS.git`
- **Thành viên**: `huudang-de` (Trưởng nhóm), `hungnv0903`, `hungvu208`, `Tuan-Bach`
- **Gói ảnh**: `class-b` (`d22_wb01.jpg`–`d22_wb20.jpg`)
- **Cách làm CVAT**: Mỗi thành viên tự tải `class-b-student.zip`, tự tạo task trên CVAT cá nhân cho đúng phần ảnh được chia (dùng `config/cvat_oms_labels.json` / `config/cvat_pose_labels.json`), gán nhãn rồi export XML (`CVAT for images 1.1`, tắt `Save images`) để gộp vào repo.
- **Tài liệu tham khảo**: [STUDENT_LAB.md](STUDENT_LAB.md) · [CHECKPOINTS.md](CHECKPOINTS.md) · [SUBMISSION.md](SUBMISSION.md) · [TEAM.md](TEAM.md)

---

## Làm chung cả nhóm (0–30 phút)

- [ ] **Calibration (không nộp)**: Cả 4 người tự xem 4 ảnh `d22_c01`–`d22_c04` trong repo, đối chiếu [docs/GUIDELINE.md](docs/GUIDELINE.md) và [config/seat_maps/zoe_rear.json](config/seat_maps/zoe_rear.json) để thống nhất cách gán box, thuộc tính ghế, belt, pose và các ca cần review.

---

## 1. `huudang-de` — Nguyễn Hữu Đăng (`2A202603300`)

> **Vai trò**: Trưởng nhóm · Setup repo · Ảnh trống `w01`–`w05` · Pose `w01, w03, w04, w05` · Nộp bài

### CP1 — Setup repo & môi trường

- [X] Kiểm tra repo GitHub ở chế độ **Public** (`K5-L2B-DAY22-DTH-OMS`).
- [X] Gửi lời mời collaborator cho `hungvu208`, `Tuan-Bach` và `hungnv0903` trên GitHub (**Settings → Collaborators** — nhắc các bạn accept).
- [X] Tạo `.venv`, cài dependency và chạy preflight (`33 passed`, `OFFLINE_READY`).
- [X] Cài gói ảnh ca chiều (`class-b-student` — 20 ảnh `d22_wb01`–`d22_wb20` và tạo `qc/pack_manifest.jsonl`).

### CP2 — Tự tạo CVAT cá nhân & gán lần 1

- [X] Tự tạo task **OMS** trên CVAT cá nhân với 5 ảnh `d22_wb01`–`d22_wb05` (dán nhãn từ `config/cvat_oms_labels.json`).
- [X] Tự tạo task **Pose** trên CVAT cá nhân với 4 ảnh `d22_wb01, d22_wb03, d22_wb04, d22_wb05` (dán nhãn từ `config/cvat_pose_labels.json`).
- [X] Gán **OMS** (`w01`–`w05`, ảnh trống):
  - [X] `d22_wb01.jpg` (có pose)
  - [X] `d22_wb02.jpg` (chỉ OMS)
  - [X] `d22_wb03.jpg` (có pose)
  - [X] `d22_wb04.jpg` (có pose)
  - [X] `d22_wb05.jpg` (có pose)
- [X] Gán **Pose** (đủ 17 điểm, `seat` khớp box `person`):
  - [X] `d22_wb01.jpg`
  - [X] `d22_wb03.jpg`
  - [X] `d22_wb04.jpg`
  - [X] `d22_wb05.jpg`
- [X] Export 2 file XML (`CVAT for images 1.1`, tắt `Save images`) gửi lại cho `hungvu208` gộp vào `exports/before/`.

### CP4 — Báo cáo, kiểm tra cuối & nộp bài

- [ ] Hoàn tất [TEAM.md](TEAM.md) (điền đủ 4 thành viên, giữ trống hàng 5, giữ nguyên cột bảng — còn chờ hàng 3 của `hungvu208`).
- [X] Hoàn thành báo cáo nhóm [report/team/group_report.md](report/team/group_report.md) (đủ 4 mục, bằng chứng, lệnh chạy lại).
- [X] Hoàn thành báo cáo cá nhân [report/team/2A202603300_NguyenHuuDang.md](report/team/2A202603300_NguyenHuuDang.md).
- [ ] Chạy làm sạch metadata (`strip-metadata` đã sạch) và kiểm tra bài nộp (`verify-submission` chờ `TEAM.md` hàng 3):
  ```powershell
  python -m oms_lab strip-metadata
  python -m oms_lab verify-submission
  ```
- [ ] Kiểm tra `git status --short` (không commit JPEG của gói lớp, file ZIP, prelabel, thông tin đăng nhập).
- [ ] Commit, push lên `origin/main`, gắn tag và push tag nộp bài:
  ```powershell
  git tag day22-submission
  git push origin refs/tags/day22-submission
  ```
- [ ] Mở fork ở tab ẩn danh để xác nhận tag `day22-submission` và đủ tệp, lấy SHA (`git rev-parse day22-submission`) và nộp URL fork lên LMS.

---

## 2. `hungnv0903` — Nguyễn Văn Hùng (`2A202603295`)
> **Vai trò**: Ảnh trống `w06`–`w10` · Pose `w08, w09, w13, w20`

### CP1–CP2 — Tự tải data, tạo CVAT cá nhân & gán lần 1
- [x] Tải `class-b-student.zip`, giải nén lấy bộ ảnh `d22_wb01`–`d22_wb20`.
- [x] Tự tạo task **OMS** trên CVAT cá nhân với 5 ảnh `d22_wb06`–`d22_wb10` (dán nhãn từ `config/cvat_oms_labels.json`).
- [x] Tự tạo task **Pose** trên CVAT cá nhân với 4 ảnh `d22_wb08, d22_wb09, d22_wb13, d22_wb20` (dán nhãn từ `config/cvat_pose_labels.json`).
- [x] Gán **OMS** (`w06`–`w10`, ảnh trống):
  - [x] `d22_wb06.jpg` (chỉ OMS)
  - [x] `d22_wb07.jpg` (chỉ OMS)
  - [x] `d22_wb08.jpg` (có pose)
  - [x] `d22_wb09.jpg` (có pose)
  - [x] `d22_wb10.jpg` (chỉ OMS)
- [x] Gán **Pose** (đủ 17 điểm, `seat` khớp box `person`):
  - [x] `d22_wb08.jpg`
  - [x] `d22_wb09.jpg`
  - [x] `d22_wb13.jpg`
  - [x] `d22_wb20.jpg`
- [x] Export 2 file XML (`CVAT for images 1.1`, tắt `Save images`) gửi lại cho `hungvu208` gộp vào `exports/before/`.

### CP4 — Báo cáo cá nhân & nộp LMS
- [x] Viết báo cáo cá nhân `report/team/2A202603295_NguyenVanHung.md` (khớp MSSV với `TEAM.md`).
- [ ] Nộp URL fork công khai của nhóm lên LMS đúng hạn.

---

## 3. `hungvu208` — Vu Huu Hung (`2A202603306`)

> **Vai trò**: Sửa prelabel nhiễu `w11`–`w20` · Gộp XML `before` & chạy checker `oms_lab`

### CP1–CP2 — Tự tải data, tạo CVAT cá nhân & gán lần 1

- [x] Tải `class-b-student.zip`, giải nén lấy bộ ảnh `d22_wb01`–`d22_wb20`.
- [x] Tự tạo task **OMS** trên CVAT cá nhân với 10 ảnh `d22_wb11`–`d22_wb20` (nhãn từ `config/cvat_oms_labels.json`), upload `data/prelabels/work_noisy.xml` (**Actions → Upload annotations → CVAT 1.1**).
- [x] Sửa box và thuộc tính từ `work_noisy.xml` trên `w11`–`w20`:
  - [x] `d22_wb11.jpg` (chỉ OMS)
  - [x] `d22_wb12.jpg` (chỉ OMS)
  - [x] `d22_wb13.jpg` (OMS + Pose)
  - [x] `d22_wb14.jpg` (chỉ OMS)
  - [x] `d22_wb15.jpg` (chỉ OMS)
  - [x] `d22_wb16.jpg` (chỉ OMS)
  - [x] `d22_wb17.jpg` (chỉ OMS)
  - [x] `d22_wb18.jpg` (chỉ OMS)
  - [x] `d22_wb19.jpg` (chỉ OMS)
  - [x] `d22_wb20.jpg` (OMS + Pose)

### CP2–CP3 — Gộp XML & chạy checker `oms_lab`

- [x] Gộp XML lần 1 của 3 người (`huudang-de` + `hungnv0903` + `hungvu208`) thành:
  - [x] `exports/before/oms.xml` (đủ 20 ảnh `d22_wb01`–`d22_wb20`)
  - [x] `exports/before/pose.xml` (đủ 8 ảnh `w01, w03, w04, w05, w08, w09, w13, w20`)
- [x] Chạy checker trên bản `before`:
  ```powershell
  python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
  python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
  ```
- [x] Sau khi `Tuan-Bach` hoàn tất review & chốt bản cuối, chạy checker và so sánh trên bản `after`:
  ```powershell
  python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
  python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
  python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
  ```
- [x] Xác nhận `exports/after` qua schema, không còn `ERROR` chưa xử lý.

### CP4 — Báo cáo cá nhân & nộp LMS

- [x] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` (khớp MSSV với `TEAM.md`).
- [ ] Nộp URL fork công khai của nhóm lên LMS đúng hạn.

---

## 4. `Tuan-Bach`

> **Vai trò**: Gán độc lập lần 2 · Review & QC · Phiếu QC & Review Log

### CP1–CP2 — Tự tải data, tạo CVAT cá nhân & gán độc lập lần 2

> **Lưu ý**: Gán trực tiếp từ ảnh trên CVAT cá nhân, **không mở xem XML lần 1** cho đến khi cả hai bên đã export xong.

- [ ] Tải `class-b-student.zip`, giải nén lấy bộ ảnh `d22_wb01`–`d22_wb20`.
- [ ] Tự tạo task **OMS độc lập** trên CVAT cá nhân cho 5 ảnh (`config/cvat_oms_labels.json`):
  - [ ] `d22_wb08.jpg`
  - [ ] `d22_wb11.jpg`
  - [ ] `d22_wb13.jpg`
  - [ ] `d22_wb15.jpg`
  - [ ] `d22_wb17.jpg`
- [ ] Tự tạo task **Pose độc lập** trên CVAT cá nhân cho 3 ảnh (`config/cvat_pose_labels.json`):
  - [ ] `d22_wb08.jpg`
  - [ ] `d22_wb13.jpg`
  - [ ] `d22_wb20.jpg`
- [ ] Export XML độc lập ra file riêng để đối chiếu với `exports/before/`.

### CP3 — Review, chốt bản cuối & làm phiếu QC

- [ ] Đối chiếu bản gán lần 1 (`exports/before/`) và bản gán độc lập trên `w08, w11, w13, w15, w17` (OMS) và `w08, w13, w20` (Pose).
- [ ] Kiểm tra `reports/before/issues.csv` cùng ảnh gốc; xử lý `R_CHILD_REVIEW_FLAG` (bật `can_review` cho box trẻ đã xác nhận) và các cảnh báo `REVIEW`.
- [ ] Chốt và lưu bản cuối vào:
  - [ ] `exports/after/oms.xml`
  - [ ] `exports/after/pose.xml`
- [ ] Điền `qc/qc_form.csv` (sao chép từ `data/templates/qc_form.csv`, trả lời đủ 8 câu QC 4 bằng `yes` / `no` / `N/A`, kèm người kiểm và bằng chứng, UTF-8).
- [ ] Điền `qc/review_log.csv` (sao chép từ `data/templates/review_log.csv`, ghi rõ `image`, `issue`, `status`, `reason`, `reviewer`).
- [ ] Chốt quyết định **Release / Hold / Rework** kèm bằng chứng cho báo cáo nhóm.

### CP4 — Báo cáo cá nhân & nộp LMS

- [ ] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` (khớp MSSV với `TEAM.md`).
- [ ] Nộp URL fork công khai của nhóm lên LMS đúng hạn.
