# Day 22 OMS — Checklist công việc theo từng thành viên (Nhóm 4 người)

- **Repo**: `https://github.com/huudang-de/K5-L2B-DAY22-DTH-OMS.git`
- **Thành viên**: `huudang-de` (Trưởng nhóm), `hungnv0903`, `hungvu208`, `Tuan-Bach`
- **Tài liệu tham khảo**: [STUDENT_LAB.md](STUDENT_LAB.md) · [CHECKPOINTS.md](CHECKPOINTS.md) · [SUBMISSION.md](SUBMISSION.md) · [TEAM.md](TEAM.md)

---

## Làm chung cả nhóm (0–30 phút)

- [ ] **Calibration (không nộp)**: Cả 4 người tự xem 4 ảnh `d22_c01`–`d22_c04`, đối chiếu [docs/GUIDELINE.md](docs/GUIDELINE.md) và [config/seat_maps/zoe_rear.json](config/seat_maps/zoe_rear.json) để thống nhất cách gán box, thuộc tính ghế, belt, pose và các ca cần review.

---

## 1. `huudang-de` — Nguyễn Hữu Đăng (`2A202603300`)
> **Vai trò**: Trưởng nhóm · Setup repo & CVAT · Ảnh trống `w01`–`w05` · Pose Job 1 · Nộp bài

### CP1 — Setup repo, môi trường & CVAT
- [x] Kiểm tra repo GitHub ở chế độ **Public** (`K5-L2B-DAY22-DTH-OMS`).
- [x] Gửi lời mời collaborator cho `hungvu208`, `Tuan-Bach` và `hungnv0903` trên GitHub (**Settings → Collaborators** — nhắc các bạn accept).
- [x] Tạo `.venv`, cài dependency và chạy preflight (`33 passed`, `OFFLINE_READY`):
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  python -m pip install -r requirements.txt
  python -m pytest -q
  python -m oms_lab preflight --config config/lab.yaml
  ```
- [x] Cài gói ảnh đúng ca (`class-b-student` cho ca chiều — đã cài 20 ảnh `d22_wb01`–`d22_wb20` và tạo `qc/pack_manifest.jsonl`):
  ```powershell
  python -m oms_lab install-pack --pack "../class-b-student"
  ```
- [ ] Tạo task **OMS** trên CVAT (20 ảnh bài làm, nhãn từ `config/cvat_oms_labels.json`, Segment size = 5, Overlap = 0), upload `data/prelabels/work_noisy.xml` và kiểm tra thử ảnh `w11`.
- [ ] Tạo task **Pose** trên CVAT (8 ảnh `w01, w03, w04, w05, w08, w09, w13, w20`, nhãn từ `config/cvat_pose_labels.json`, Segment size = 4, Overlap = 0).
- [ ] Tạo task CVAT riêng cho `Tuan-Bach` gán độc lập lần 2 để không trùng/lộ với bản gán lần 1.
- [ ] Kiểm tra quyền sửa job và quyền export task của cả 4 thành viên.

### CP2 — Gán lần 1 (Job 1 OMS & Job 1 Pose)
- [ ] **OMS (Job 1, `w01`–`w05`, ảnh trống)**:
  - [ ] `w01` (có pose)
  - [ ] `w02` (chỉ OMS)
  - [ ] `w03` (có pose)
  - [ ] `w04` (có pose)
  - [ ] `w05` (có pose)
- [ ] **Pose (Job 1, đủ 17 điểm, `seat` khớp box `person`)**:
  - [ ] `w01`
  - [ ] `w03`
  - [ ] `w04`
  - [ ] `w05`

### CP4 — Báo cáo, kiểm tra cuối & nộp bài
- [ ] Hoàn tất [TEAM.md](TEAM.md) (điền đủ 4 thành viên, giữ trống hàng 5, giữ nguyên cột bảng).
- [ ] Hoàn thành báo cáo nhóm [report/team/group_report.md](report/team/group_report.md) (đủ 4 mục, bằng chứng, lệnh chạy lại).
- [ ] Hoàn thành báo cáo cá nhân [report/team/2A202603300_NguyenHuuDang.md](report/team/2A202603300_NguyenHuuDang.md).
- [ ] Chạy làm sạch metadata và kiểm tra bài nộp:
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

## 2. `hungnv0903`
> **Vai trò**: Ảnh trống `w06`–`w10` (Job 2 OMS) · Pose Job 2 · Kiểm tra đủ số lượng trước export

### CP2 — Gán lần 1 (Job 2 OMS & Job 2 Pose)
- [ ] **OMS (Job 2, `w06`–`w10`, ảnh trống)**:
  - [ ] `w06` (chỉ OMS)
  - [ ] `w07` (chỉ OMS)
  - [ ] `w08` (có pose)
  - [ ] `w09` (có pose)
  - [ ] `w10` (chỉ OMS)
- [ ] **Pose (Job 2, đủ 17 điểm, `seat` khớp box `person`)**:
  - [ ] `w08`
  - [ ] `w09`
  - [ ] `w13`
  - [ ] `w20`
- [ ] Rà soát nhanh đảm bảo đủ 20 ảnh OMS và 8 ảnh Pose (mỗi skeleton đủ 17 ID) trước khi `hungvu208` export `exports/before/`.

### CP4 — Báo cáo cá nhân & nộp LMS
- [ ] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` (khớp MSSV với `TEAM.md`).
- [ ] Nộp URL fork công khai của nhóm lên LMS đúng hạn.

---

## 3. `hungvu208`
> **Vai trò**: Sửa prelabel nhiễu `w11`–`w20` (Jobs 3–4 OMS) · Export `before` & chạy checker `oms_lab`

### CP2 — Gán lần 1 (sửa prelabel `work_noisy.xml`)
- [ ] **OMS (Jobs 3–4, `w11`–`w20` — sửa box và thuộc tính từ `work_noisy.xml`)**:
  - [ ] `w11` (chỉ OMS)
  - [ ] `w12` (chỉ OMS)
  - [ ] `w13` (OMS + Pose)
  - [ ] `w14` (chỉ OMS)
  - [ ] `w15` (chỉ OMS)
  - [ ] `w16` (chỉ OMS)
  - [ ] `w17` (chỉ OMS)
  - [ ] `w18` (chỉ OMS)
  - [ ] `w19` (chỉ OMS)
  - [ ] `w20` (OMS + Pose)

### CP2–CP3 — Export & chạy checker `oms_lab`
- [ ] Export bản gán lần 1 từ CVAT (**Actions → Export task dataset → CVAT for images 1.1**, tắt **Save images**) vào:
  - [ ] `exports/before/oms.xml` (đủ 20 ảnh)
  - [ ] `exports/before/pose.xml` (đủ 8 ảnh)
- [ ] Chạy checker trên bản `before`:
  ```powershell
  python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
  python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
  ```
- [ ] Sau khi `Tuan-Bach` hoàn tất review & sửa trên CVAT, chạy checker và so sánh trên bản `after`:
  ```powershell
  python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
  python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
  python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
  ```
- [ ] Xác nhận `exports/after` qua schema, không còn `ERROR` chưa xử lý.

### CP4 — Báo cáo cá nhân & nộp LMS
- [ ] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` (khớp MSSV với `TEAM.md`).
- [ ] Nộp URL fork công khai của nhóm lên LMS đúng hạn.

---

## 4. `Tuan-Bach`
> **Vai trò**: Gán độc lập lần 2 · Review & QC · Phiếu QC & Review Log

### CP2 — Gán độc lập lần 2
> **Lưu ý**: Không mở xem XML của bản gán lần 1 cho đến khi cả hai bên đã export xong.
- [ ] **OMS độc lập (5 ảnh)**:
  - [ ] `w08`
  - [ ] `w11`
  - [ ] `w13`
  - [ ] `w15`
  - [ ] `w17`
- [ ] **Pose độc lập (3 ảnh)**:
  - [ ] `w08`
  - [ ] `w13`
  - [ ] `w20`
- [ ] Export bản gán độc lập ra XML riêng để đối chiếu với bản `before`.

### CP3 — Review, chốt bản cuối & làm phiếu QC
- [ ] Đối chiếu bản gán lần 1 (`exports/before/`) và bản gán độc lập trên `w08, w11, w13, w15, w17` (OMS) và `w08, w13, w20` (Pose).
- [ ] Kiểm tra `reports/before/issues.csv` cùng ảnh gốc; xử lý `R_CHILD_REVIEW_FLAG` (bật `can_review` cho box trẻ đã xác nhận) và các cảnh báo `REVIEW`.
- [ ] Cập nhật bản chốt cuối vào CVAT và export ra:
  - [ ] `exports/after/oms.xml`
  - [ ] `exports/after/pose.xml`
- [ ] Điền `qc/qc_form.csv` (sao chép từ `data/templates/qc_form.csv`, trả lời đủ 8 câu QC 4 bằng `yes` / `no` / `N/A`, kèm người kiểm và bằng chứng, UTF-8).
- [ ] Điền `qc/review_log.csv` (sao chép từ `data/templates/review_log.csv`, ghi rõ `image`, `issue`, `status`, `reason`, `reviewer`).
- [ ] Chốt quyết định **Release / Hold / Rework** kèm bằng chứng cho báo cáo nhóm.

### CP4 — Báo cáo cá nhân & nộp LMS
- [ ] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` (khớp MSSV với `TEAM.md`).
- [ ] Nộp URL fork công khai của nhóm lên LMS đúng hạn.
