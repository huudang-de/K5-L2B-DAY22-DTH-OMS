# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- **Nhóm**: DTH (`K5-L2B-DAY22-DTH-OMS`)
- **Ca và mã gói đề**: Ca chiều, gói `class-b` (`d22_wb01.jpg`–`d22_wb20.jpg`, đối chiếu SHA-256 trong [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl)).
- **Seat map áp dụng**: `zoe_rear_v1` ([config/seat_maps/zoe_rear.json](../../config/seat_maps/zoe_rear.json)) — camera hàng ghế sau Renault Zoe:
  - `S3` (trái ảnh, `0.0–0.35`), `S4` (giữa, `0.35–0.65`), `S5` (phải ảnh, `0.65–1.0`): `observable`.
  - `S1`, `S2` (hàng ghế trước): `not_present` (không gán; `0` lỗi `E_SEAT_LAYOUT`).
- **Giấy phép dữ liệu**: SVIRO synthetic rear-bench camera, giấy phép `CC-BY-NC-SA-4.0` ([docs/DATA_USAGE.md](../../docs/DATA_USAGE.md)).

## Before/after và ca khó

- **Thống kê `reports/compare/compare.json`**:
  - **Before** (`exports/before/{oms,pose}.xml`): `20` ảnh, `41` box, `10` pose, `0` `ERROR`, `9` `REVIEW`.
  - **After** (`exports/after/{oms,pose}.xml`): `20` ảnh, `41` box, `10` pose, `0` `ERROR`, `8` `REVIEW` (`R_PENDING: can_review is set` trên `d22_wb04.jpg`, `d22_wb05.jpg`, `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`, `d22_wb18.jpg`, `d22_wb20.jpg`).
- **Đối chiếu độc lập 2 lượt và xử lý ca khó** (chi tiết trong [qc/review_log.csv](../../qc/review_log.csv)):
  - **Nhiễu prelabel trên `d22_wb12.jpg` (`801fe140ddf0bf3d-b2`)**: bản `before` báo `R_CHILD_REVIEW_FLAG` ở `S3`; kiểm ảnh gốc xác nhận là người lớn mặc áo len đỏ không có `child_seat` → sửa `age=adult`, `can_review=false`.
  - **Ca trẻ em bị tối/che khuất & bất đồng dây đai (`d22_wb13.jpg` `b3c031e8f6ed0651-b1`, `d22_wb17.jpg` `6ff1d6acf6ed5832-b3`)**: xác nhận trẻ trong `child_seat` ở `S3`, bật `can_review=true` và đổi `belt` từ `not_fastened` sang `unknown` do bóng tối và ghế trẻ che vùng dây đai.
  - **Bật `can_review=true` cho các ca trẻ đã xác nhận**: `d22_wb15.jpg` (`1d68e48fb28ae4c4-b3`), `d22_wb18.jpg` (`7056a4b8651142f5-b2`), `d22_wb20.jpg` (`899305b791615060-b1`), cùng giữ `confirmed` cho `d22_wb04.jpg` (`92258c17549c4aac-b1`), `d22_wb05.jpg` (`34a27eb5dca8b327-b1`), `d22_wb08.jpg` (`845c2db7baf30990-b2`).
  - **Ca Pose thiếu mốc đầu ở `before` (`d22_wb13.jpg`, skeleton `S3`)**: bản `before` đặt cả 5 điểm đầu (`k1–k5`) và tay (`k8–k11`) thành `outside=1` nên không đủ mốc đầu theo scope; bản `after` cập nhật theo bản gán độc lập (đúng quy ước chẵn = phải ảnh / lẻ = trái ảnh) với `k1–k5` ở trạng thái `occluded=1, outside=0`.

## QC và quyết định bàn giao

- **Tài liệu QC**: [qc/qc_form.csv](../../qc/qc_form.csv) và [qc/review_log.csv](../../qc/review_log.csv).
- **Kết quả QC 4**: Đạt **8/8 câu `yes`**:
  - Đối chiếu độc lập 5 ảnh OMS (`d22_wb08`, `wb11`, `wb13`, `wb15`, `wb17`) khớp `14/14` box với IoU `0.918–0.992` (trung bình `0.968`), không sót người hay trẻ em.
  - Bản `after` có `0` `ERROR`, `0` `R_CHILD_REVIEW_FLAG`, `0` `R_BELT_OCC`, `0` `R_SMALL_ITEM`, `0` `E_SEAT_LAYOUT`.
  - 8 cảnh báo `R_PENDING` còn lại đều là các box trẻ em đã kiểm ảnh gốc và bật `can_review=true` đúng guideline.
- **Quyết định cuối**: **Release** — toàn bộ 20 ảnh OMS (41 box) và 8 ảnh Pose (10 skeleton) đạt chuẩn schema, đúng seat map `zoe_rear_v1`, đã xử lý hết bất đồng giữa 2 lượt gán.

## Phân công và lệnh chạy lại

- **Danh sách thành viên và phần việc**: xem [TEAM.md](../../TEAM.md).
- **Lệnh chuẩn hóa, kiểm tra và đối chiếu**:
  ```powershell
  python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
  python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
  python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
  python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
  python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
  ```
- **Lệnh làm sạch metadata và kiểm bài nộp**:
  ```powershell
  python -m oms_lab strip-metadata
  python -m oms_lab verify-submission
  ```
