# Phần việc của Annotator A — Clip `g01-c1` & ảnh thật `g01-c1r`

- **Nhóm / gói dữ liệu:** `day21-g01` (`driver_id = drv-g01`)
- **Phiên bản công cụ:** `CVAT 2.74.1`, `dms_lab 1.1.0`, `guideline dms-lab-v1.1`
- **Tệp xuất từ CVAT (annotations-only, đã làm sạch `owner/username` và `owner/email` trong `annotations.xml`):**
  - `submission/exports/before/day21-g01-state-g01-c1.zip` (CVAT for video 1.1, 480 frames)
  - `submission/exports/before/day21-g01-landmark-g01-c1.zip` (CVAT for images 1.1, 4 ảnh)
  - `submission/exports/after/` chứa cùng 2 ZIP sạch đã kiểm chứng (0 blocker, 0 error; sẵn sàng cho Data Engineer gộp hoặc cập nhật lại nếu Reviewer yêu cầu chỉnh sửa sau khi gộp toàn nhóm).
- **Kết quả tự kiểm (`submission/qc/c1_self_check/`):**
  - `normalize`: `states=480`, `events=3` (2 `confirmed`, 1 `pending`), `unknown=2`, `landmarks=200`, `faces=4`, `issues=0`.
  - `check`: **0 blocker, 0 error, 1 review** (`EVENT_DURATION` mức `review` tại `468..479`, 12 frame chạm cuối clip — `partial_end=1`, `status=pending`).

## Tóm tắt nhãn `g01-c1` (State & Event)

| Khoảng frame | Số frame | Nhãn trạng thái | Event / Review |
|---|---:|---|---|
| `0..15` | 16 | `open / closed / front / road` | tất cả event `false` |
| `16..17`, `34..35` | 2 + 2 | `eye_left = eye_right = eye = half` | `eyes_closed_event = false` |
| `18..33` | 16 | `eye_left = eye_right = eye = closed` | `eyes_closed_event = true` (`confirmed`, 0.533 s ≥ 16 frame) |
| `71..109` | 39 | `mouth = talk` | `yawn_event = false` |
| `140..147` | 8 | `eye_left = closed`, `eye_right = open` | `eye = unknown`, `review_reason = asymmetric`, `can_review = true`, `eyes_closed_event = unknown` |
| `190..198` | 9 | Chớp mắt (`half` 190..192, `closed` 193..195 [3f], `half` 196..198) | `eyes_closed_event = false` |
| `230..248` | 19 | `eye_left = eye_right = eye = half` | `eyes_closed_event = false` |
| `277`, `294..296` | 1 + 3 | `eye_left = eye_right = eye = half` | `eyes_closed_event = false` |
| `278..293` | 16 | `eye_left = eye_right = eye = closed` | `eyes_closed_event = true` (`confirmed`, 0.533 s ≥ 16 frame) |
| `331..359` | 29 | `mouth = yawn` | `yawn_event = false` (ranh giới 29 frame < 30 frame = 1.0 s) |
| `468..479` | 12 | `eye_left = eye_right = eye = closed` | `eyes_closed_event = true` (`pending`), `review_reason = partial_event`, `can_review = true` |

## Tóm tắt nhãn Landmark (`day21-g01-landmark-g01-c1`)

| Ảnh | `face_uid` | `role` | `group_id` | Điểm (50 IDs / 7 cụm) |
|---|---|---|---:|---|
| `g01-c1_f00024.png` | `g01-c1-drv` | `driver` | 1 | 50 `visible` (2 mắt nhắm, mi trên/dưới trùng nhau hợp lệ) |
| `g01-c1_f00143.png` | `g01-c1-drv` | `driver` | 1 | 50 `visible` (mắt trái ảnh nhắm, mắt phải ảnh mở) |
| `g01-c1_f00292.png` | `g01-c1-drv` | `driver` | 1 | 50 `visible` (2 mắt nhắm) |
| `g01-c1r_lapa_3955689260_0.jpg` | `g01-c1r-drv` | `driver` | 1 | 46 `visible` + 4 `occluded` (`p8, p9` & `p22, p29`, `visibility_reason = pose`, mặt quay nghiêng 3/4 quanh tâm `(336, 348)`) |

## Lệnh chạy lại

```powershell
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab export --out exports/live_raw
# Làm sạch <owner>/<assignee> trong annotations.xml -> exports/before/
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```
