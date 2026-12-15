# Báo cáo cá nhân · Day 28

- MSSV: `2A202603229`
- Họ và tên: Phan Hải Đăng
- Mã nhóm và vai trò: `SONGDAI` — `P3` (Trưởng sửa nhãn, dẫn chặng T5)

## Việc đã thực hiện

- **T1 (0–10′):** Điền phân công 5 thành viên và mã nhóm `SONGDAI` trong [TEAM.md](../../TEAM.md) (commit `ad408ba`), cài phụ thuộc và kiểm tra môi trường đạt `Sẵn sàng.`.
- **T4 (45–90′):** Phân loại 8 episode được giao (`#17–#24`) trong mẫu 40 episode (`SONGDAI`), ghi bằng chứng có số liệu và cập nhật vào [ket-qua/triage.json](../../ket-qua/triage.json) (commit `8bb9d8d`); đồng thời tiếp nhận phản biện chéo từ P2 (Thiên) và gom nhánh `origin/NguyenDucAnh` hoàn thiện đủ 40/40 episode (`MDL 18, LBL 12, SNS 8, PRC 2`, các commit `07b3c48`, `da3c051`).
- **T5 (90–110′ — Dẫn chặng):** Tổng hợp các ca lỗi nhãn `LBL` từ 40 episode, kiểm chứng tọa độ, kích thước, hướng (yaw) và ID tách/gộp trên `student_pack/`, hoàn thiện 12 thao tác sửa nhãn hợp lệ (≤ 30 thao tác, 0 lỗi kiểm định) trong [ket-qua/fixes.csv](../../ket-qua/fixes.csv) (commit `f0d9882`, tag `fixes-d28`).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:**
  1. Kiểm tra `01-cls-L1434-58` (`156 pts, 34.1 m`) bằng đối chiếu liên frame trong `labels.csv`, `predictions.csv` (`v2`) và `predictions_v1.csv` (`v1`): phát hiện `track 1434` nhảy vị trí ~4.3 m từ `(5.92, -37.07)` kích thước `4.48×1.80×1.60 m` ở `f55` sang `(2.88, -34.00)` trùng lên `L1404` ở `f56–59` nhưng vẫn giữ `cls=1`, trong khi cả `v1` và `v2` (score `0.99`) đều dự đoán `cls=2` → gán `LBL` và xóa đoạn trùng `f56–59` trong `fixes.csv`.
  2. Kiểm chứng phản biện chéo cho `03-id-L1259-51`: ban đầu chỉ nhìn tại `f51` (`148 pts, 28.2 m`) nên gán `MDL`, nhưng khi kiểm lại chuỗi điểm 3 frame trước đó (`f47 = 1010 pts -> f48–50 = 0 pts -> f51 = 148 pts`) và thấy cả `v1` (`P20143->P20246`) lẫn `v2` (`P20140->P20243`) đều miss `f48–50` và đổi ID y hệt tại `f51`, đã sửa kết luận sang `SNS`.
  3. Kiểm định toàn bộ 12 dòng `ket-qua/fixes.csv` (gồm `set_class`, `delete_label`, `split` tại `f33` tạo ID `30007`/`30008`, `merge` và `set_yaw` sửa lật 180° ở `L1377@f55`, `L1132@f21`) theo đúng quy tắc `SPLIT_ID_BASE + i + 1`, đạt 0 lỗi.
- **Điều đã học:** Không bao giờ chỉ nhìn một frame đơn lẻ khi gán nguyên nhân gốc: phải kiểm chuỗi điểm LiDAR trước/sau episode, đối chiếu giữa `v1` và `v2` để tách lỗi cảm biến (`SNS` — mất điểm do che khuất/xa) khỏi lỗi mô hình (`MDL`), và khi sửa nhãn bằng `split`/`merge` phải tính đúng chỉ số dòng vì ID sinh mới phụ thuộc trực tiếp vào thứ tự dòng.
