# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603209
- **Họ và tên:** Nguyễn Đức Anh
- **Mã nhóm và vai trò:** SONGDAI (nhóm SongDai) — P5 · Điều phối

## Việc đã thực hiện

- **Điều phối và bảo mật:** Theo dõi các mốc công việc, kiểm tra quy định lưu trữ dữ liệu và chỉ giữ hồ sơ chi tiết trong repo nội bộ.
- **T4 — Phân loại episode:** Tạo mẫu cố định 40 episode cho mã `SONGDAI` bằng `evalkit`, xác nhận mẫu gồm 40/1009 episode. Ghi kết quả và bằng chứng định lượng cho phần được giao, episode #33–#40, trong `ket-qua/triage.json`.
- **Hồ sơ cá nhân:** Lập báo cáo này theo mẫu tại `templates/individual_report.md`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Mẫu `SONGDAI` có 40 episode trên tổng 1009 episode và phân bố 18 `id`, 11 `miss`, 5 `fp`, 2 `cls`, 2 `size`, 2 `yaw`. Đối chiếu danh sách mẫu với thuật toán lấy mẫu cố định trong `evalkit`; các episode #33–#40 được lưu kèm số frame, điểm LiDAR, cự ly hoặc mức độ biến thiên liên quan trong `ket-qua/triage.json`.
- **Điều đã học:** Mẫu cố định giúp các thành viên chia phần việc nhất quán, nhưng một loại lỗi chưa đủ để xác định nguyên nhân gốc. Cần đối chiếu bằng chứng theo frame và giữ các giả thuyết cạnh tranh khi chưa có phép đo phân biệt; các kết quả chi tiết chỉ nên lưu trong repo nội bộ theo quy định dữ liệu.
